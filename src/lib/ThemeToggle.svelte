<script>
    import { Sun, Moon } from "@lucide/svelte";

    const html = document.documentElement;
    const userPref = matchMedia("(prefers-color-scheme: dark)").matches
        ? "dark"
        : "light";

    // Initialize theme from localStorage or user preference
    const stored = localStorage.getItem("theme");
    let theme = $state(
        stored === "dark" || stored === "light" ? stored : userPref
    );

    function onclick() {
        theme = theme === "dark" ? "light" : "dark";
    }

    // Apply theme and save to localStorage whenever it changes
    $effect(() => {
        html.dataset.theme = theme;
        localStorage.setItem("theme", theme);
    });
</script>

<button {onclick}>
    {#if theme === "dark"}
        <Sun />
    {:else if theme === "light"}
        <Moon />
    {/if}
</button>
