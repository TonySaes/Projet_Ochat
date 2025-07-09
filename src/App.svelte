<script>
    // import
    import { onMount, tick } from "svelte";
    import Markdown from "svelte-exmarkdown";
    import Icon from '@iconify/svelte';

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
    let menuAsideLogin;
    let menuAsideConv;
    let dialogContainer;
    let loading = $state(false)

    // Déclaration fonctions

    //Déclarations fonctions de gestion du DOM + évènements
    function revealAsideLogin() {
        menuAsideLogin.classList.remove("hidden");
    };

    function revealAsideConv() {
        menuAsideConv.classList.remove("hidden");
    };

    function closeAsideLogin() {
        menuAsideLogin.classList.add("hidden");
    };

    function closeAsideConv() {
        menuAsideConv.classList.add("hidden");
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
    function handleTokenSubmit(event) {
        event.preventDefault();
        if (!token) {
            alert("Veuillez saisir la clé API");
            return;
        }
        localStorage.setItem("token", token);
        closeAsideLogin();
        token = localStorage.getItem("token");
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
        closeAsideConv();
    };

    onMount(async () => {
        await  getDialogsFromPocketbase();
    });
</script>

<aside class="navbar-container hidden" bind:this={menuAsideConv}>
    <div class="navbar-header">
        <h2 class="navbar-title">Mes conversations</h2>
        <button
            type="button"
            class="close-button"
            aria-label="Fermer le menu"
            onclick={closeAsideConv}
        >
            <Icon icon="mage:tag-cross-fill" width="24" height="24" />
        </button>
    </div>
    <form action="" class="navbar-addItems__form" onsubmit={createConversation}>
        <input
            type="text"
            name="navbar-addItem__input"
            id="navbar-addItem__input"
            placeholder="Nouvelle conversation"
            bind:value={newDialogTitle}
        />
        <button
            type="submit"
            class="navbar-addItems__button"
            aria-label="Ajouter une nouvelle conversation"
        >
            <Icon icon="fluent:chat-add-48-filled" width="48" height="48"/>
        </button>
    </form>

    <div class="navbar-items__container">
        {#each allDialogs as dialog}
            <div class="item-bloc">
                <button
                    type="button"
                    aria-label="Sélectionner la conversation" 
                    onclick={() => selectConversation(dialog.id)}
                    class="item-bloc__item { selectedDialogId === dialog.id ? 'selected' : '' }"
                >
                    {dialog.title}
                </button>
                <button
                type="button"
                class="item-bloc__delete"
                aria-label="Supprimer la conversation" onclick={() => deleteConversation(dialog.id)}>
                    <Icon icon="mage:box-cross-fill" width="24" height="24" />
                </button>
            </div>
        {/each}
    </div>
</aside>
<main class="app-main__container">
    <header class="header-container">
        <div class="header-menu">
            <button
            type="button"
            class="header-menu__conversation"
            aria-label="Ouvrir le menu conversation"
            onclick={revealAsideConv}>
                <Icon icon="material-symbols:menu-rounded" width="24" height="24" />
            </button>
            <button
            type="button"
            class="header-menu__login"
            aria-label="Ouvrir le menu Login"
            onclick={revealAsideLogin}>
                <Icon icon="streamline-ultimate:login-key" width="24" height="24" />
            </button>
        </div>
        <h1 class="header-title">O'chat - Posez votre question :</h1>
    </header>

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
<aside class="login-container hidden" bind:this={menuAsideLogin}>
    <button
        type="button"
        class="close-button"
        aria-label="Fermer le menu Login"
        onclick={closeAsideLogin}>
        <Icon icon="mage:tag-cross-fill" width="24" height="24" />
    </button>
    <form action="" class="login-form" onsubmit={handleTokenSubmit}>
        <label for="apiKey">Clé API</label>
        <input type="text" name="apiKey" id="apiKey" bind:value={token} />
        <button
            type="submit"
            class="login-button"
            aria-label="Valider la saisie">Valider</button
        >
        {#if !token}
            <p class="message-logoff">Vous êtes déconnecté.</p>
        {/if}
    </form>
    <button
        type="button"
        class="logoff-button"
        aria-label="Déconnexion"
        onclick={handleLogoffButton}
    >
        <Icon icon="ri:logout-box-r-line" width="24" height="24" />
    </button>
</aside>

<style>
    /* Gestion header */
    .header-container {
        display: flex;
        flex-direction: column;
        align-items: center;
        padding: 1rem;
        z-index: 1;
        width: 100%;
    }
    .header-title {
        width: 90%;
        text-align: center;
        text-transform: uppercase;
    }
    .header-menu {
        width: 100%;
        display: flex;
        justify-content: space-between;
    }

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

    /* Gestion aside conversation */
    .navbar-container {
        display: flex;
        flex-direction: column;
        justify-content: flex-start;
        height: 100vh;
        width: 80%;
        gap: 1rem;
        padding: 1rem;
        background-color: #434141c6;
        z-index: 2;
        position: absolute;
    }
    .navbar-title {
        text-align: center;
    }
    .navbar-addItems__form {
        display: flex;
        width: 100%;
    }
    #navbar-addItem__input {
        width: 100%;
        text-align: center;
        border-radius: 5px 0 0 5px;
    }
    .navbar-addItems__button {
        border-radius: 0 5px 5px 0;
    }
    .navbar-items__container {
        display: flex;
        flex-direction: column;
        gap: 1rem;
        width: 100%;
        overflow-y: auto;
    }
    .item-bloc {
        display: flex;
        gap: 1rem;
        width: 90%;
        align-self: center;
    }
    .item-bloc__item {
        width: 90%;
    }
    .item-bloc__delete {
        background-color: rgb(224, 60, 60);
    }
    .item-bloc__delete:hover {
        background-color: rgb(135, 35, 35);
    }
    .navbar-header {
        display: flex;
        justify-content: space-between;
    }
    /* Gestion aside Login */

    .login-container {
        padding: 1rem;
        background-color: #434141c6;
        height: 20%;
        width: 100%;
        padding: 1rem;
        z-index: 2;
        position: absolute;
        display: flex;
        justify-content: space-between;
    }
    .login-form {
        display: flex;
        flex-direction: column;
        gap: 1rem;
        width: 70%;
        align-items: center;
    }
    .logoff-button {
        background-color: rgb(224, 60, 60);
        height: 2rem;
        padding: 0.5rem;
        display: flex;
        justify-content: center;
        align-items: center;
    }
    .logoff-button:hover {
        background-color: rgb(135, 35, 35);
    }
    .message-logoff {
        text-shadow: rgb(224, 60, 60) 1px 0 10px;
    }
    /* Gestion features asides*/
    .hidden {
        display: none;
    }
    .close-button {
        background-color: rgb(224, 60, 60);
        height: 2rem;
        width: 2rem;
        display: flex;
        justify-content: center;
        align-items: center;
    }
    .close-button:hover {
        background-color: rgb(135, 35, 35);
    }
    .selected {
        border: 2px solid white;
    }
</style>
