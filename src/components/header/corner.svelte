<script lang="ts">
    import type { SVGAttributes } from "svelte/elements";

    interface CornerProps extends SVGAttributes<SVGSVGElement> {
        "data-position"?: string
    };

    let props: CornerProps = $props();
</script>

<svg
    width="24"
    height="24"
    viewBox="0 0 24 24"
    fill="currentColor"
    aria-hidden="true"
    xmlns="http://www.w3.org/2000/svg"
    {...props}
>
    <path d="M0 24C18 24 24 14.4 24 0V24H0Z" />
</svg>

<style>
    [data-position~="top"] {top: 0}
    [data-position~="bottom"] {bottom: 0}
    [data-position~="right"] {right: 0}
    [data-position~="left"] {left: 0}
</style>