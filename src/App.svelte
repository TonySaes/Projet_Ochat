<script>
</script>

<aside class="navbar-container hidden">
    <h2 class="navbar-title">Mes conversations</h2>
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
            <button type="button" class="header-menu__conversation">Menu</button>
            <button type="button" class="header-menu__login">Login</button>
        </div>
        <h1 class="header-title">O'chat - Posez votre question : </h1>
        
    </header>

    <div class="dialog-container">
        <p class="dialog-userText">Lorem ipsum dolor, sit amet consectetur adipisicing elit. Nihil dolor labore quisquam, quibusdam earum sed officia magni dicta nisi blanditiis. Dolorem odio reprehenderit nostrum corporis porro iste, explicabo accusantium tempora?</p>
        <p class="dialog-answerText">Lorem ipsum dolor, sit amet consectetur adipisicing elit. Eligendi ducimus sunt architecto consequatur velit pariatur minima, a optio, temporibus corporis, cupiditate eaque amet error corrupti asperiores dolores repellendus voluptatum cum.</p>
        <p class="dialog-userText">Lorem ipsum dolor, sit amet consectetur adipisicing elit. Nihil dolor labore quisquam, quibusdam earum sed officia magni dicta nisi blanditiis. Dolorem odio reprehenderit nostrum corporis porro iste, explicabo accusantium tempora?</p>
        <p class="dialog-answerText">Lorem ipsum dolor, sit amet consectetur adipisicing elit. Eligendi ducimus sunt architecto consequatur velit pariatur minima, a optio, temporibus corporis, cupiditate eaque amet error corrupti asperiores dolores repellendus voluptatum cum.</p><p class="dialog-userText">Lorem ipsum dolor, sit amet consectetur adipisicing elit. Nihil dolor labore quisquam, quibusdam earum sed officia magni dicta nisi blanditiis. Dolorem odio reprehenderit nostrum corporis porro iste, explicabo accusantium tempora?</p>
        <p class="dialog-answerText">Lorem ipsum dolor, sit amet consectetur adipisicing elit. Eligendi ducimus sunt architecto consequatur velit pariatur minima, a optio, temporibus corporis, cupiditate eaque amet error corrupti asperiores dolores repellendus voluptatum cum.</p>
    </div>

    <form action="" class="dialog-userQuestion__form">
        <textarea name="userQuestion" id="userQuestion" placeholder="Poser une question"></textarea>
        <button type="submit" class="dialog-userQuestion__button">Envoyer</button>
    </form>
</main>
<aside class="login-container hidden">
    <form action="" class="login-form">
        <label for="apiKey">Clé API</label>
        <input type="text" name="apiKey" id="apiKey">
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
        padding: 0;
        overflow: hidden;
    }
    .dialog-container {
        flex: 1 1 auto;
        overflow-y: auto;
        padding: 1rem;
        display: flex;
        flex-direction: column;
        align-items: flex-end;
        gap: 2rem;
    }
    .dialog-userText {
        width: 50%;
        background-color: rgb(237, 81, 125);
        padding: 1rem;
        border-radius: 5px;
    }
    .dialog-answerText {
        width: 100%;
        background-color: rgb(49, 49, 231);
        padding: 1rem;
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
        gap: 1rem;
        padding: 1rem;
        background-color: #434141;
        z-index: 2;
        position: absolute;
    }
    .navbar-title {
        text-align: center;
    }
    .navbar-addItems__form {
        display: flex;
        gap: 1rem;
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
        width: 100%;
    }
    .item-bloc__item {
        width: 90%;
    }
    
    /* Gestion aside Login */

    .login-container {
        padding: 1rem;
        background-color: #434141;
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
    .hidden {
    display: none;
    }
</style>
