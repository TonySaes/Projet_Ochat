<script>
    import Icon from '@iconify/svelte';
    let { showConv, showLogin } = $props();
</script>

<header class="header-container">
        <div class="header-menu">
            <button
            type="button"
            class="header-menu__conversation"
            aria-label="Ouvrir le menu conversation"
            onclick={showConv}>
                <Icon icon="material-symbols:menu-rounded" width="24" height="24" />
            </button>
            <button
            type="button"
            class="header-menu__login"
            aria-label="Ouvrir le menu Login"
            onclick={showLogin}>
                <Icon icon="streamline-ultimate:login-key" width="24" height="24" />
            </button>
        </div>
        <h1 class="header-title">O'chat - Posez votre question :</h1>
    </header>

<style>
    .header-container {
        display: flex;
        flex-direction: column;
        align-items: center;
        padding: 1rem;
        z-index: 1;
        width: 100%;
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
</style>