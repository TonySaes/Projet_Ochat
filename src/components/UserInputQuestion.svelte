<script>
    import Icon from "@iconify/svelte";
    let { getDataFromAI, userInputQuestion = $bindable(), token, handleKeyPressOnUserInput } =$props();
</script>

 <form action="" class="dialog-userQuestion__form" onsubmit={getDataFromAI}>
        <textarea
            name="userQuestion"
            id="userQuestion"
            placeholder="Poser une question"
            bind:value={userInputQuestion}
            disabled={!token}
            onkeypress={handleKeyPressOnUserInput}
        >
        </textarea>
        <button
            type="submit"
            class="dialog-userQuestion__button"
            aria-label="Envoyer la question"
            disabled={!token}>
            <Icon icon="bi:send-fill" width="26" height="26" />
        </button>
    </form>

<style>
     .dialog-userQuestion__form {
        display: flex;
        width: 100%;
        padding: 1rem;
    }
    #userQuestion {
        width: 90%;
        height: 5rem;
        text-align: center;
        border-radius: 5px 0 0 5px;
        resize: none;
    }
    .dialog-userQuestion__button {
        border-radius: 0 5px 5px 0;
        width: 10%;
        display: flex;
        justify-content: center;
        align-items: center;
        background-color: #9d6fd4;
    }
</style>