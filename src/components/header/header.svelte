<script lang="ts">
    import Corner from "./corner.svelte";
    import Navigation from "./navigation.svelte";
    import Title from "./title.svelte";
</script>

<header>
    <Title />

    <div>
        <Corner data-position="top left" class="absolute rotate-180" />
        <Corner data-position="top right" class="absolute -scale-y-100" />
        <Corner data-position="bottom left" class="absolute -scale-x-100" />
        <Corner data-position="bottom right" class="absolute" />
    </div>

    <Navigation />
</header>

<style>
    header {
        pointer-events: none;
        position: fixed;
        display: flex;
        flex-direction: column;
        border: 12px solid var(--color-ternary-800);
        z-index: 1000;
        height: 100vh;
        width: 100vw;

        div {
            position: relative;
            flex-grow: 1;
            color: var(--color-ternary-800)
        }
    }

    @media (width >= 1024px) {
        header {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            grid-template-rows: auto 1fr;
            border-inline-width: 24px;
            border-bottom-width: 24px;

            div {
                grid-column: 1 / -1;
                grid-row-start: 2;
            }
        }
    }
</style>