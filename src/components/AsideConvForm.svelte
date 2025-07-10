<script>
import Icon from "@iconify/svelte";
let { createConversation, newDialogTitle=$bindable() } =$props();
</script>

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

<style>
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
</style>