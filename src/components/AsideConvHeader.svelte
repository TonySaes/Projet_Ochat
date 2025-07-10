<script>
import Icon from "@iconify/svelte";
let { closeAsideConv } = $props();
</script>

<div class="navbar-header">
        <h2 class="navbar-title">Mes conversations</h2>
        <button
            type="button"
            class="close-button"
            aria-label="Fermer le menu"
            onclick={closeAsideConv}
        >
            <Icon icon="mage:tag-cross-fill" width="24" height="24" />
        </button>
    </div>

<style>
    .navbar-title {
        text-align: center;
    }
    .navbar-header {
        display: flex;
        justify-content: space-between;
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