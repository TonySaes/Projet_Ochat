<script>
    // import
    import { onMount, tick } from "svelte";
    import Markdown from "svelte-exmarkdown";
    import Icon from '@iconify/svelte';
    import HeaderApp from "./components/HeaderApp.svelte";
    import AsideLogin from "./components/AsideLogin.svelte";
    import AsideConversations from "./components/AsideConversations.svelte"

    // Décalaration Etat et Variables


    //Déclaration état pour gestion APIKey Mistral
    let token = $state(localStorage.getItem("token"));

    //Déclaration états pour gestion des conversations
    let allDialogs = $state([]);
    let selectedDialogId = $state(null);
    let newDialogTitle = $state('');

    //Déclaration états pour gestion de la conversation courante 
    let dialogs = $state([]);
    let userInputQuestion = $state({
        text: "",
        is_ai_response: false,
    });
    let aiAnswer = $state({
        text: "",
        is_ai_response: true,
    });

    //Déclaration variables pour gestion du DOM + évènements
    let showAsideLogin = $state(false);
    let showAsideConv = $state(false)
    let dialogContainer;
    let loading = $state(false)

    // Déclaration fonctions

    //Déclarations fonctions de gestion du DOM + évènements
     function revealAsideLogin() {
        showAsideLogin=true;
    };
    
    function closeAsideLogin() {
        showAsideLogin=false;
    };

    function revealAsideConv() {
        showAsideConv=true;
    };

    function closeAsideConv() {
        showAsideConv=false;
    };

    function handleKeyPressOnUserInput(event) {
        if(event.key === 'Enter' && !event.shiftKey) {
        getDataFromAI(event);
        };
    };

    async function autoScrollDialog() {
        await tick();
        if (dialogContainer) {
            dialogContainer.scrollTop = dialogContainer.scrollHeight;
        }
    };

    //Fonction de local storage du submit
    function handleTokenSubmit(event,newToken) {
        event.preventDefault();
        if (!newToken) {
            alert("Veuillez saisir la clé API");
            return;
        }
        localStorage.setItem("token", newToken);
        token=newToken;
        newToken='';
        closeAsideLogin();
    };

    function handleLogoffButton() {
        localStorage.removeItem("token");
        token = "";
        dialogs = [];
    };

    // Fonctions de gestion API et Pocketbase

    async function getDataFromAI(event) {
        event.preventDefault();
        loading = true;
        //1. Condition d'attachement à une conversation
        if (!selectedDialogId) {
            alert("Sélectionne une conversation d'abord !");
            return;
        };
        
        //2. Création d'une variable intégrant l'historique des messages envoyés
        const messages = [
            { role: "system", content: "Tu es un assistant utile." },
            ...dialogs.flatMap((dialog) => [
                { role: "user", content: dialog.question },
                { role: "assistant", content: dialog.answer },
            ]),
            { role: "user", content: userInputQuestion.text },
        ];

        // 3. Appel Mistral
        const response = await fetch(
            "https://api.mistral.ai/v1/chat/completions",
            {
                method: "POST",
                headers: {
                    Authorization: `Bearer ${token}`,
                    "Content-Type": "application/json",
                },
                body: JSON.stringify({
                    model: "mistral-tiny",
                    messages,
                }),
            },
        );
        loading = false
        if (!response.ok) {
            alert(`Erreur: ${response.status}`);
            return;
        }

        // 4. Lire la réponse
        const data = await response.json();
        console.log("Réponse Mistral:", data);
        aiAnswer.text = data.choices[0].message.content;

        // 5. Ajouter localement
        dialogs.push({
            question: userInputQuestion.text,
            answer: aiAnswer.text,
        });

        // 6. Sauvegarder dans Pocketbase
        // 6a. Question utilisateur
        await fetch("http://127.0.0.1:8090/api/collections/post_AI/records", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
                text: userInputQuestion.text,
                is_ai_response: false,
                conversation: selectedDialogId,
            }),
        });

        // 6b. Réponse IA
        await fetch("http://127.0.0.1:8090/api/collections/post_AI/records", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
                text: aiAnswer.text,
                is_ai_response: true,
                conversation: selectedDialogId,
            }),
        });

        // 7. Reset
        userInputQuestion = {
            text: "",
            is_ai_response: false,
        };
        aiAnswer = {
            text: "",
            is_ai_response: true,
        };

        // 8. Scroll
        autoScrollDialog();
    };

    async function getDialogFromPocketbase(id) {
        // 1.Appel messages conversation courante depuis pocketbase
        const response = await fetch(
            `http://127.0.0.1:8090/api/collections/post_AI/records?filter=(conversation="${id}")`,
        );
        const data = await response.json();

        // 2.Association des messages en fonction de la provenance via un appairage (respect du style)
        const pairedDialogs = [];
        for (let i = 0; i < data.items.length; i += 2) {
            const userMessage = data.items[i];
            const aiMessage = data.items[i + 1];

            if (userMessage && aiMessage) {
                pairedDialogs.push({
                    question: userMessage.text,
                    answer: aiMessage.text,
                });
            }
        }

        // 3.Ajouter localement
        dialogs = pairedDialogs;

        // 4.Attente de la MAJ interface
        await tick();

        // 5.Appel fonction scroll auto
        autoScrollDialog();
    };

    async function createConversation(event) {
        event.preventDefault();
        if (!newDialogTitle) {
            return;
        };

        // 1. Sauvegarde dans pocketbase : nouvelle conversation
        await fetch("http://127.0.0.1:8090/api/collections/dialogs_api/records", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ title: newDialogTitle }),
        });

        // 2.Reset
        newDialogTitle = "";

        // 3.MAJ affichage de toutes les conversations
        await getDialogsFromPocketbase();
    };

    async function deleteConversation(id) {
        // 1. Supprimer tous les messages liés à la conversation
        // 1a.Appel des messages en fonction de l'ID de la conversation liées
        const response = await fetch(
            `http://127.0.0.1:8090/api/collections/post_AI/records?filter=(conversation="${id}")`
        );
        const data = await response.json();

        // 1b. Effacer chaque message de la réponse précedente
        for (const item of data.items) {
            await fetch(`http://127.0.0.1:8090/api/collections/post_AI/records/${item.id}`, {
                method: "DELETE",
            });
        }

        // 2. Supprimer la conversation elle-même
        await fetch(`http://127.0.0.1:8090/api/collections/dialogs_api/records/${id}`, {
            method: "DELETE",
        });

        // 3. Ajouter localement avec un tri en fonction de l'ID
        allDialogs = allDialogs.filter((conv) => conv.id !== id);
        if (selectedDialogId === id) {
            dialogs = [];
            selectedDialogId = null;
        }
    };


    async function getDialogsFromPocketbase() {
        // 1. Récupérer toutes les conversations depuis pocketbase
        const response = await fetch("http://127.0.0.1:8090/api/collections/dialogs_api/records");
        const data = await response.json();

        // 2.Ajouter localement
        allDialogs = data.items;
    };

    async function selectConversation(id) {
        selectedDialogId = id;
        await getDialogFromPocketbase(id);
    };

    onMount(async () => {
        await  getDialogsFromPocketbase();
    });
    
</script>
<AsideConversations
    {createConversation}
    {newDialogTitle}
    {allDialogs}
    {selectConversation}
    {selectedDialogId}
    {deleteConversation}
    show={revealAsideConv}
    onClose={closeAsideConv}
/>

<main class="app-main__container">
    <HeaderApp 
        showConv={revealAsideConv}
        showLogin={revealAsideLogin}
    />

    <div class="dialog-container" bind:this={dialogContainer}>
        {#if selectedDialogId}
            {#each dialogs as dialog}
                <div class="dialog-userText">
                    <Markdown md={dialog.question}/>
                </div>
                <div class="dialog-answerText">
                    <Markdown md={dialog.answer}/>
                </div>
            {/each}
        {:else}
            <p class="dialog-container__error">Commencer par vous connecter puis sélectionner une conversation pour afficher les messages</p>
        {/if}
    </div>
    {#if loading}
        <div class="loading-indicator">
            <Icon icon="line-md:loading-loop" width="30" height="30" />
        </div>
    {/if}
    <form action="" class="dialog-userQuestion__form" onsubmit={getDataFromAI}>
        <textarea
            name="userQuestion"
            id="userQuestion"
            placeholder="Poser une question"
            bind:value={userInputQuestion.text}
            disabled={!token}
            onkeypress={handleKeyPressOnUserInput}
        >
        </textarea>
        <button
            type="submit"
            class="dialog-userQuestion__button"
            aria-label="Envoyer la question"
            disabled={!token}>
            <Icon icon="bi:send-fill" width="26" height="26" />
        </button>
    </form>
</main>
<AsideLogin
  token={token}
  handleTokenSubmit={handleTokenSubmit}
  handleLogoffButton={handleLogoffButton}
  show={showAsideLogin}
  onClose={closeAsideLogin}
/>


<style>
    /* Gestion main */
    .app-main__container {
        display: flex;
        flex-direction: column;
        height: 100vh;
        overflow: hidden;
        width: 100%;
    }
    .dialog-container {
        flex: 1 1 auto;
        overflow-y: auto;
        padding: 1rem;
        display: flex;
        flex-direction: column;
        gap: 2rem;
        width: 100%;
    }
    .dialog-userText {
        align-self: flex-end;
        width: 50%;
        background-color: rgba(237, 81, 125, 0.717);
        padding: 1rem;
        border-radius: 5px;
    }
    .dialog-answerText {
        width: 100%;
        background-color: rgba(83, 83, 250, 0.687);
        padding: 1rem;
        border-radius: 5px;
    }
    .dialog-container__error {
        align-self: center;
        text-align: center;
        margin-top: 10rem;
        text-transform: uppercase;
        text-shadow: rgb(224, 60, 60) 1px 0 10px;
    }
    .loading-indicator {
        align-self: center;
        padding: 0.5rem;
    }
    /* Gestion formulaire dialogue */
    .dialog-userQuestion__form {
        display: flex;
        width: 100%;
        padding: 1rem;
    }
    #userQuestion {
        width: 90%;
        height: 5rem;
        text-align: center;
        border-radius: 5px 0 0 5px;
        resize: none;
    }
    .dialog-userQuestion__button {
        border-radius: 0 5px 5px 0;
        width: 10%;
        display: flex;
        justify-content: center;
        align-items: center;
    }

</style>
