<script>
import Icon from "@iconify/svelte";
let { createConversation } =$props();
</script>

        <button
            type="submit"
            class="navbar-addItems__button"
            aria-label="Ajouter une nouvelle conversation"
            onclick={createConversation}
        >Nouvelle Conversation<Icon icon="fluent:chat-add-48-filled" width="48" height="48"/>
        </button>


<style>
    .navbar-addItems__button {
        border-radius: 5px;
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 0.5rem 1.5rem;
        background-color: blueviolet;
        width: 90%;
        align-self: center;
    }
</style>