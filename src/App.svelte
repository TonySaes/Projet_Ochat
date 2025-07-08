<script>
    // import
    import { tick } from 'svelte';

    // Décalaration Etat et Variables
    let token = $state("");
    let allDialogs = $state([]);
    let dialogs = $state([]);
    let userInputQuestion = $state({
        text: ''
    });
    let aiAnswer = $state({
        text: ''
    })
    let menuAsideLogin;
    let menuAsideConv;
    let dialogContainer;

    // Déclaration fonctions
    function revealAsideLogin() {
       menuAsideLogin.classList.remove('hidden'); 
    };
    function revealAsideConv() {
        menuAsideConv.classList.remove('hidden');
    };
    function closeAsideLogin() {
        menuAsideLogin.classList.add('hidden');
    };
    function closeAsideConv() {
        menuAsideConv.classList.add('hidden');
    };
    async function autoScrollDialog () {
        await tick();
        if (dialogContainer) {
            dialogContainer.scrollTop = dialogContainer.scrollHeight;
        };
    };
    async function getDataFromAI(event) {
        event.preventDefault();
        const response = await fetch("https://api.mistral.ai/v1/chat/completions", {
        method: "POST",
        headers: {
            "Authorization": `Bearer ${token}`,
            "Content-Type": "application/json"
        },
        body: JSON.stringify({
            model: "mistral-tiny",
            messages: [
            { role: "system", content: "Tu es un assistant utile." },
            { role: "user", content: userInputQuestion.text }
            ]
        })
        });
        if (response.ok) {
            const data = await response.json();
            console.log("Réponse Mistral:", data);
            aiAnswer.text = data.choices[0].message.content;
            dialogs.push({
                question: userInputQuestion.text,
                answer: aiAnswer.text
            });
            allDialogs.push(dialogs);
            userInputQuestion = {
                text:''
            };
            aiAnswer = {
                text:''
            };
            autoScrollDialog();
        } else {
            console.error("Erreur:", response.status);
        }
    };
    function handleTokenSubmit (event) {
        event.preventDefault();
        if (!token) {
            alert("Veuillez saisir la clé API");
        }
        closeAsideLogin();
    };

</script>

<aside class="navbar-container hidden" bind:this={menuAsideConv}>
    <div class="navbar-header">
        <h2 class="navbar-title">Mes conversations</h2>
        <button type="button" class="close-button" onclick={closeAsideConv}>X</button>
    </div>
    <form action="" class="navbar-addItems__form">
        <input type="text" name="navbar-addItem__input" id="navbar-addItem__input" placeholder="Nouvelle conversation">
        <button type="submit" class="navbar-addItems">Valider</button>
    </form>

    <div class="navbar-items__container">
        <div class="item-bloc">
            <button type="button" class="item-bloc__item" >Conversation 1</button>
            <button type="button" class="item-bloc__delete">X</button>
        </div>
    </div>
</aside>
<main class="app-main__container">
    <header class="header-container">
        <div class="header-menu">
            <button type="button" class="header-menu__conversation"onclick={revealAsideConv}>Menu</button>
            <button type="button" class="header-menu__login" onclick={revealAsideLogin}>Login</button>
        </div>
        <h1 class="header-title">O'chat - Posez votre question : </h1>
        
    </header>

    <div class="dialog-container" bind:this={dialogContainer}>
        {#each dialogs as dialog}
            <p class="dialog-userText">{dialog.question}</p>
            <p class="dialog-answerText">{dialog.answer}</p>
        {/each}
    </div>

    <form action="" class="dialog-userQuestion__form" onsubmit= {getDataFromAI}>
        <textarea name="userQuestion" id="userQuestion" placeholder="Poser une question"bind:value={userInputQuestion.text} disabled={!token}></textarea>
        <button type="submit" class="dialog-userQuestion__button">Envoyer</button>
    </form>
</main>
<aside class="login-container hidden" bind:this={menuAsideLogin}>
    <button type="button" class="close-button"onclick={closeAsideLogin}>X</button>
    <form action="" class="login-form" onsubmit={handleTokenSubmit}>
        <label for="apiKey">Clé API</label>
        <input type="text" name="apiKey" id="apiKey"bind:value={token}>
        <button type="submit" class="login-button">Valider</button>
    </form>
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
        align-items: flex-end;
        gap: 2rem;
        width: 100%;
    }
    .dialog-userText {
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

    /* Gestion formulaire dialogue */
    .dialog-userQuestion__form {
        display: flex;
        gap: 1rem;
        width: 100%;
        padding:1rem;
    }
    #userQuestion {
        width: 90%;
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
        justify-content: center;
    }
    .login-form {
        display: flex;
        flex-direction: column;
        gap: 1rem;
        width: 70%;
        align-items: center;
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
