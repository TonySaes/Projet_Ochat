<script>
    // imports
    import { onMount, tick } from "svelte";
    import HeaderApp from "./components/HeaderApp.svelte";
    import AsideLogin from "./components/AsideLogin.svelte";
    import UserInputQuestion from "./components/UserInputQuestion.svelte";
    import CurrentDialog from "./components/CurrentDialog.svelte";
    import AsideConvHeader from "./components/AsideConvHeader.svelte";
    import AsideConvForm from "./components/AsideConvForm.svelte";
    import AsideConvList from "./components/AsideConvList.svelte";

    // Décalaration Etat et Variables

    //Déclaration état pour gestion APIKey Mistral
    let token = $state(localStorage.getItem("token"));

    //Déclaration états pour gestion des conversations
    let allDialogs = $state([]);
    let selectedDialogId = $state(null);
    let newDialogTitle = $state('Nouvelle conversation');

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
    let showAsideConv;
    let dialogContainer = $state(null);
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
        showAsideConv.classList.remove('hidden');
    };
    function closeAsideConv() {
        showAsideConv.classList.add('hidden')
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

    //Fonction de local storage du submittoken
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

    // Fonctions de gestion APIMistral et Pocketbase
    async function getDataFromAI(event) {
        event.preventDefault();
        loading = true;
        // 1. Condition d'attachement à une conversation
        if (!selectedDialogId) {
            // 1a. Appel de la fonction de génération de titre
            const generatedTitle= await generateTitleFromAI(userInputQuestion.text);
            // 1b. Création dans Pocketbase
            const response = await fetch('http://127.0.0.1:8090/api/collections/dialogs_api/records', {
                method:'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({title: generatedTitle})
            });
            //  1c. Récupération de la réponse, création de la conversation
            const newConv = await response.json();
            selectedDialogId = newConv.id;
            await getDialogsFromPocketbase();
            newDialogTitle='Nouvelle conversation';
        };
        // 2.Vérifications pour update de titre (pocketbase)
        const pbResponse = await fetch(`http://127.0.0.1:8090/api/collections/posts_api/records?filter=(conversation="${selectedDialogId}")`);
        const pbData = await pbResponse.json();
        const selectedDialog = allDialogs.find((d) => d.id === selectedDialogId);
        if (pbData.items.length === 0 || selectedDialog.title === "Nouvelle conversation") {
            const generatedTitle = await generateTitleFromAI(userInputQuestion.text);
            await updateConversationTitle(selectedDialogId, generatedTitle);
            await getDialogsFromPocketbase();
            newDialogTitle='Nouvelle conversation';
        };
        // 3. Création d'une variable intégrant l'historique des messages envoyés
        const messages = [
            { role: "system", content: "Tu es un assistant pour un étudiant dans une formation de développeur web et web mobile." },
            ...dialogs.flatMap((dialog) => [
                { role: "user", content: dialog.question },
                { role: "assistant", content: dialog.answer },
            ]),
            { role: "user", content: userInputQuestion.text },
        ];
        // 4. Appel Mistral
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
        // 5. Lire la réponse
        const data = await response.json();
        console.log("Réponse Mistral:", data);
        aiAnswer.text = data.choices[0].message.content;
        // 6. Ajouter localement
        dialogs.push({
            question: userInputQuestion.text,
            answer: aiAnswer.text,
        });
        // 7. Sauvegarder dans Pocketbase
        // 8a. Question utilisateur
        await fetch("http://127.0.0.1:8090/api/collections/posts_api/records", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
                text: userInputQuestion.text,
                is_ai_response: false,
                conversation: selectedDialogId,
            }),
        });
        // 8b. Réponse IA
        await fetch("http://127.0.0.1:8090/api/collections/posts_api/records", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
                text: aiAnswer.text,
                is_ai_response: true,
                conversation: selectedDialogId,
            }),
        });
        // 9. Reset
        userInputQuestion = {
            text: "",
            is_ai_response: false,
        };
        aiAnswer = {
            text: "",
            is_ai_response: true,
        };
        // 10. Scroll
        autoScrollDialog();
    };

    async function getDialogFromPocketbase(id) {
        // 1.Appel messages conversation courante depuis pocketbase
        const response = await fetch(
            `http://127.0.0.1:8090/api/collections/posts_api/records?filter=(conversation="${id}")`,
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
            };
        };
        // 3.Ajouter localement
        dialogs = pairedDialogs;
        // 4.Attente de la MAJ interface
        await tick();
        // 5.Appel fonction scroll auto
        autoScrollDialog();
    };

    async function generateTitleFromAI(userText) {
        // 1. Prompt à envoyer à l'API pour génération de titre
        const messages = [
            {
                role: "system",
                content: `Tu es un assistant. Génére un titre court (3 à 4 mots max), clair et représentatif à partir du message utilisateur ci-dessous. Ne donne rien d'autre que le titre brut, sans guillemets. Et en Français`,
            },
            { role: "user", content: userText }
        ];
        // 2. Appel API 
        const response = await fetch("https://api.mistral.ai/v1/chat/completions", {
            method: "POST",
            headers: {
                Authorization: `Bearer ${token}`,
                "Content-Type": "application/json"
            },
            body: JSON.stringify({
                model: "mistral-tiny",
                messages
            })
        });
        // 3.Vérification
        if (!response.ok) {
            newDialogTitle = "Nouvelle conversation";
            return newDialogTitle;
        }
        // 4. Récupération de la donnée et assignation
        const data = await response.json();
        const generatedTitle = data.choices[0].message.content.trim();
        newDialogTitle=generatedTitle
        return newDialogTitle;
    };

    async function updateConversationTitle(id, newTitle) {
            await fetch(`http://127.0.0.1:8090/api/collections/dialogs_api/records/${id}`, {
            method: "PATCH",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ title: newTitle }),
        });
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
            `http://127.0.0.1:8090/api/collections/posts_api/records?filter=(conversation="${id}")`
        );
        const data = await response.json();
        // 1b. Effacer chaque message de la réponse précedente
        for (const item of data.items) {
            await fetch(`http://127.0.0.1:8090/api/collections/posts_api/records/${item.id}`, {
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

<aside class="navbar-container hidden"bind:this={showAsideConv}>
    <AsideConvHeader {closeAsideConv}/>
    <AsideConvForm {createConversation}/>
    <AsideConvList
        {allDialogs}
        {selectConversation}
        {selectedDialogId}
        {deleteConversation}
    />
</aside>

<main class="app-main__container">
    <HeaderApp 
        showConv={revealAsideConv}
        showLogin={revealAsideLogin}
    />
    <CurrentDialog
        bind:dialogContainer
        {selectedDialogId}
        {dialogs}
        {loading}
    />
   <UserInputQuestion
        {getDataFromAI}
        bind:userInputQuestion = {userInputQuestion.text}
        {token}
        {handleKeyPressOnUserInput}
    />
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

    /* Gestion Aside Conv */
    .navbar-container {
        display: flex;
        flex-direction: column;
        justify-content: flex-start;
        height: 100vh;
        width: 70%;
        gap: 1rem;
        padding: 1rem;
        background-color: #393737e0;
        z-index: 2;
        position: absolute;
    }
     .hidden {
        display: none;
    }
</style>
