<script lang="ts">
    import { onMount } from "svelte";

    let anchorElements : (HTMLAnchorElement | null)[] = [];

    function updateActiveStatus() {
        anchorElements.forEach(anchor => {
            let navChildDiv = anchor?.firstElementChild;
            if (anchor && navChildDiv) {
                navChildDiv.classList.toggle("active", document.location.pathname.split("/")[1] === anchor.pathname.split("/")[1])
            }
        });
    }

    onMount(() => {
        document.addEventListener("astro:page-load", updateActiveStatus)

        return () => {
            document.removeEventListener("astro:page-load", updateActiveStatus);
        }
    })
</script>
<style>

    .navBar {
        position: absolute;
        top: 0;
        left: 0;
        width: 100vw;
        background: #000000bb;
        border-bottom: 2px solid;
        display: grid;
        grid-template-columns: auto auto auto auto auto auto;
        animation: colourChange 2s infinite;
    }

    .navBarChild {
        padding: 10px;
        color: #ff00ff;
        border-left: 1px solid;
        border-right: 1px solid;
        font-size: 20px;
        display: flex;
        align-items: center;
        justify-content: center;
        transition: color 0.2s, background-color 0.2s;
    }

    .navBarChild:hover {
        background-color: #ffffff;
        color: #00ffff;
        transition: color 0.2s, background-color 0.2s;
    }
</style>

<nav class="navBar">
    <a bind:this={anchorElements[0]} href="/"><div class="navBarChild"><span class="material-symbols-rounded">home</span></div></a>
    <a bind:this={anchorElements[1]} href="/me"><div class="navBarChild"><span class="material-symbols-rounded">person</span></div></a>
    <a bind:this={anchorElements[2]} href="/personal"><div class="navBarChild"><span class="material-symbols-rounded">code_xml</span></div></a>
    <a bind:this={anchorElements[3]} href="/past"><div class="navBarChild"><span class="material-symbols-rounded">work_history</span></div></a>
    <a bind:this={anchorElements[4]} href="/cat"><div class="navBarChild"><span class="material-symbols-rounded">pets</span></div></a>
    <a bind:this={anchorElements[5]} href="/contact"><div class="navBarChild"><span class="material-symbols-rounded">person_add</span></div></a>
</nav>
