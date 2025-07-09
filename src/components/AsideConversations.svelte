<script>
    import Icon from "@iconify/svelte";
    let { show, onClose, createConversation, newDialogTitle, allDialogs, selectConversation, selectedDialogId, deleteConversation } = $props()
</script>

<aside class="navbar-container" class:hidden={!show}>
    <div class="navbar-header">
        <h2 class="navbar-title">Mes conversations</h2>
        <button
            type="button"
            class="close-button"
            aria-label="Fermer le menu"
            onclick={() => onClose()}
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

<style>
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