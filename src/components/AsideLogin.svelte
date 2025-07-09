<script>
    import Icon from "@iconify/svelte";
    let { show, onClose, handleTokenSubmit, token, handleLogoffButton } = $props()
    let localToken = $state(token ?? '');

</script>

<aside class="login-container" class:hidden={!show}>
    <button
        type="button"
        class="close-button"
        aria-label="Fermer le menu Login"
        onclick={() => onClose()}>
        <Icon icon="mage:tag-cross-fill" width="24" height="24" />
    </button>
    <form action="" class="login-form" onsubmit={(e) => handleTokenSubmit(e,localToken)}>
        <label for="apiKey">Clé API</label>
        <input type="text" name="apiKey" id="apiKey" bind:value={localToken} />
        <button
            type="submit"
            class="login-button"
            aria-label="Valider la saisie">Valider</button
        >
        {#if !token}
            <p class="message-logoff">Vous êtes déconnecté.</p>
        {/if}
    </form>
    <button
        type="button"
        class="logoff-button"
        aria-label="Déconnexion"
        onclick={handleLogoffButton}
    >
        <Icon icon="ri:logout-box-r-line" width="24" height="24" />
    </button>
</aside>


<style>
 .login-container {
        padding: 1rem;
        background-color: #434141c6;
        height: 20%;
        width: 100%;
        padding: 1rem;
        z-index: 2;
        position: absolute;
        display: flex;
        justify-content: space-between;
    }
    .login-form {
        display: flex;
        flex-direction: column;
        gap: 1rem;
        width: 70%;
        align-items: center;
    }
    .logoff-button {
        background-color: rgb(224, 60, 60);
        height: 2rem;
        padding: 0.5rem;
        display: flex;
        justify-content: center;
        align-items: center;
    }
    .logoff-button:hover {
        background-color: rgb(135, 35, 35);
    }
    .message-logoff {
        text-shadow: rgb(224, 60, 60) 1px 0 10px;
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
</style>