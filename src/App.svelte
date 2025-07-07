<script>
</script>

<aside class="navbar-container">
    <h2 class="navbar-title">Mes conversations</h2>
    <form action="" class="navbar-addItems__container">
        <label for="navbar-addItem__input">Ajouter une nouvelle conversation</label>
        <input type="text" name="navbar-addItem__input" id="navbar-addItem__input">
        <button type="submit" class="navbar-addItems">Valider</button>
    </form>
    <div class="navbar-items__container">
        <button type="button" class="navbar-item" >Conversation 1</button>
        <button type="button" class="navbar-item__delete">X</button>
    </div>
</aside>
<main class="app-container">
    <header class="header-container">
        <button type="button" class="app-menu__button">Menu</button>
        <h1>O'chat - Posez votre question : </h1>
        <button type="button" class="app-login__button">Login</button>
    </header>

    <p class="app-userText">Lorem ipsum dolor, sit amet consectetur adipisicing elit. Nihil dolor labore quisquam, quibusdam earum sed officia magni dicta nisi blanditiis. Dolorem odio reprehenderit nostrum corporis porro iste, explicabo accusantium tempora?</p>

    <p class="app-answerText">Lorem ipsum dolor, sit amet consectetur adipisicing elit. Eligendi ducimus sunt architecto consequatur velit pariatur minima, a optio, temporibus corporis, cupiditate eaque amet error corrupti asperiores dolores repellendus voluptatum cum.</p>

    <form action="" class="app-userQuestion__form">
        <textarea name="userQuestion" id="userQuestion"></textarea>
        <button type="submit">Envoyer</button>
    </form>
</main>
<aside class="login-container">
    <form action="" class="login-form">
        <label for="apiKey">Clé API</label>
        <input type="text" name="apiKey" id="apiKey">
        <button type="submit" class="login-button">Valider</button>
    </form>
</aside>


<style>
    .header-container {
        display: flex;
        gap: 1rem;
    }
</style>
