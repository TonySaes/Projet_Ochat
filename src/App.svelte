<script>
    // import
    import { onMount, tick } from "svelte";
    import Markdown from "svelte-exmarkdown";

    // Décalaration Etat et Variables
    let token = $state(localStorage.getItem("token"));

    let allDialogs = $state([]);
    let selectedDialogId = $state(null);
    let newDialogTitle = $state('');

    let dialogs = $state([]);
    let userInputQuestion = $state({
        text: "",
        is_ai_response: false,
    });
    let aiAnswer = $state({
        text: "",
        is_ai_response: true,
    });

    let menuAsideLogin;
    let menuAsideConv;
    let dialogContainer;

    // Déclaration fonctions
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

    async function getDataFromAI(event) {
        event.preventDefault();
        //7. Condition d'attachement à une conversation
        if (!selectedDialogId) {
            alert("Sélectionne une conversation d'abord !");
            return;
        };
        
        const messages = [
            { role: "system", content: "Tu es un assistant utile." },
            ...dialogs.flatMap((dialog) => [
                { role: "user", content: dialog.question },
                { role: "assistant", content: dialog.answer },
            ]),
            { role: "user", content: userInputQuestion.text },
        ];
        // 1. Appel Mistral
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

        if (!response.ok) {
            alert(`Erreur: ${response.status}`);
            return;
        }

        // 2. Lire la réponse
        const data = await response.json();
        console.log("Réponse Mistral:", data);

        aiAnswer.text = data.choices[0].message.content;

        // 3. Ajouter localement
        dialogs.push({
            question: userInputQuestion.text,
            answer: aiAnswer.text,
        });

        // 4. Sauvegarder dans Pocketbase
        // 4a. Question utilisateur
        await fetch("http://127.0.0.1:8090/api/collections/post_AI/records", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
                text: userInputQuestion.text,
                is_ai_response: false,
                conversation: selectedDialogId,
            }),
        });

        // 4b. Réponse IA
        await fetch("http://127.0.0.1:8090/api/collections/post_AI/records", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
                text: aiAnswer.text,
                is_ai_response: true,
                conversation: selectedDialogId,
            }),
        });

        // 5. Reset
        userInputQuestion = {
            text: "",
            is_ai_response: false,
        };
        aiAnswer = {
            text: "",
            is_ai_response: true,
        };

        // 6. Scroll
        autoScrollDialog();

    };

    async function getDialogFromPocketbase(id) {
        const response = await fetch(
            `http://127.0.0.1:8090/api/collections/post_AI/records?filter=(conversation="${id}")`,
        );
        const data = await response.json();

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
        dialogs = pairedDialogs;
        await tick();
        autoScrollDialog();
    };

    async function createConversation(event) {
        event.preventDefault();
        if (!newDialogTitle) {
            return;
        };
        await fetch("http://127.0.0.1:8090/api/collections/dialogs_api/records", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ title: newDialogTitle }),
        });
        newDialogTitle = "";
        await getDialogsFromPocketbase();
    };

    async function deleteConversation(id) {
    // 1. Supprimer tous les messages liés à la conversation
    const response = await fetch(
        `http://127.0.0.1:8090/api/collections/post_AI/records?filter=(conversation="${id}")`
    );
    const data = await response.json();

    for (const item of data.items) {
        await fetch(`http://127.0.0.1:8090/api/collections/post_AI/records/${item.id}`, {
            method: "DELETE",
        });
    }

    // 2. Supprimer la conversation elle-même
    await fetch(`http://127.0.0.1:8090/api/collections/dialogs_api/records/${id}`, {
        method: "DELETE",
    });

    // 3. MAJ locale
    allDialogs = allDialogs.filter((conv) => conv.id !== id);
    if (selectedDialogId === id) {
        dialogs = [];
        selectedDialogId = null;
    }
};


    async function getDialogsFromPocketbase() {
        const response = await fetch("http://127.0.0.1:8090/api/collections/dialogs_api/records");
        const data = await response.json();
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
            onclick={closeAsideConv}>X</button
        >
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
            class="navbar-addItems"
            aria-label="Ajouter une nouvelle conversation">Valider</button
        >
    </form>

    <div class="navbar-items__container">
        {#each allDialogs as dialog}
            <div class="item-bloc">
                <button
                    type="button"
                    class="item-bloc__item"
                    aria-label="Sélectionner la conversation" onclick={() => selectConversation(dialog.id)}>{dialog.title}</button
                >
                <button
                    type="button"
                    class="item-bloc__delete"
                    aria-label="Supprimer la conversation" onclick={() => deleteConversation(dialog.id)}>X</button
                >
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
                onclick={revealAsideConv}>Menu</button
            >
            <button
                type="button"
                class="header-menu__login"
                aria-label="Ouvrir le menu Login"
                onclick={revealAsideLogin}>Login</button
            >
        </div>
        <h1 class="header-title">O'chat - Posez votre question :</h1>
    </header>

    <div class="dialog-container" bind:this={dialogContainer}>
        {#if selectedDialogId}
            {#each dialogs as dialog}
                <div class="dialog-userText"><Markdown md={dialog.question}/></div>
                <div class="dialog-answerText"><Markdown md={dialog.answer}/></div>
            {/each}
        {:else}
            <p class="dialog-container__error">Sélectionner une conversation pour afficher les messages</p>
        {/if}
    </div>

    <form action="" class="dialog-userQuestion__form" onsubmit={getDataFromAI}>
        <textarea
            name="userQuestion"
            id="userQuestion"
            placeholder="Poser une question"
            bind:value={userInputQuestion.text}
            disabled={!token}
            onkeypress={handleKeyPressOnUserInput}
        ></textarea>
        <button
            type="submit"
            class="dialog-userQuestion__button"
            aria-label="Envoyer la question"
            disabled={!token}>Envoyer</button
        >
    </form>
</main>
<aside class="login-container hidden" bind:this={menuAsideLogin}>
    <button
        type="button"
        class="close-button"
        aria-label="Fermer le menu Login"
        onclick={closeAsideLogin}>X</button
    >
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
        onclick={handleLogoffButton}>Déconnexion</button
    >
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
        margin-top: 10rem;
        padding: 1rem;
        text-transform: uppercase;
        background-color: rgba(237, 81, 125, 0.717);
        color: white;
        border-radius: 5px;
    }

    /* Gestion formulaire dialogue */
    .dialog-userQuestion__form {
        display: flex;
        gap: 1rem;
        width: 100%;
        padding: 1rem;
    }
    #userQuestion {
        width: 100%;
        height: 5rem;
        text-align: center;
    }

    /* Gestion aside conversation */
    .navbar-container {
        display: flex;
        flex-direction: column;
        justify-content: flex-start;
        min-height: 100vh;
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
        gap: 1rem;
    }
    #navbar-addItem__input {
        width: 100%;
        text-align: center;
    }
    .navbar-items__container {
        display: flex;
        flex-direction: column;
        gap: 1rem;
        width: 100%;
    }
    .item-bloc {
        display: flex;
        gap: 1rem;
        width: 50%;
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
</style>
