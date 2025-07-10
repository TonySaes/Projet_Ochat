<script>
import Icon from "@iconify/svelte";
let { allDialogs, selectConversation, selectedDialogId, deleteConversation }=$props();
</script>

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

<style>
    .navbar-items__container {
        display: flex;
        flex-direction: column;
        gap: 1rem;
        width: 100%;
        overflow-y: auto;
    }
    .item-bloc {
        display: flex;
        justify-content: space-between;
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
    .selected {
        border: 2px solid white;
    }
</style>