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
            <p class="dialog-container__error">Commencer par vous connecter puis profitez!!</p>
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
        max-width: 50%;
        background-color: #2e7d32;
        padding: 0.75rem 1rem;
        border-radius: 12px;
        box-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
        transition: transform 0.2s ease, opacity 0.2s ease;
    }
    .dialog-userText:hover {
        transform: scale(1.02);
        opacity: 0.95;
    }
    .dialog-answerText {
        max-width: 75%;
        background-color: #1565c0;
        padding:0.75rem 1rem;
        border-radius: 12px;
        box-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
        transition: transform 0.2s ease, opacity 0.2s ease;
    }
    .dialog-answerText:hover {
        transform: scale(1.02);
        opacity: 0.95;
    }
    .dialog-container__error {
        align-self: center;
        text-align: center;
        margin-top: 10rem;
        text-transform: uppercase;
        background-color: #2e7d32;
        padding: 0.75rem 1rem;
        border-radius: 12px;
        box-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
       
    }
    .loading-indicator {
        align-self: center;
        padding: 0.5rem;
    }
</style>