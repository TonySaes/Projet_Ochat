<script>
import Markdown from "svelte-exmarkdown";
import Icon from "@iconify/svelte";
let { dialogContainer=$bindable(), selectedDialogId, dialogs, loading }=$props();
</script>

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

<style>
    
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
</style>