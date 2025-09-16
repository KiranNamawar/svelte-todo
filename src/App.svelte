<script>
    import { Plus, Trash } from "@lucide/svelte";
    import { crossfade } from "svelte/transition";
    import { flip } from "svelte/animate";
    import ThemeToggle from "./lib/ThemeToggle.svelte";
    import { onMount } from "svelte";

    let [send, receive] = crossfade({
        fallback: (node) => {
            return {
                duration: 600,
                css: (t) => `
                    transform: scale(${t});
                    opacity: ${t};
                `,
            };
        },
    });
    let text = $state("");
    const stored = localStorage.getItem("todos");
    let todos = $state(stored ? JSON.parse(stored) : []);
    let active = $derived.by(() => todos.filter((t) => !t.done));
    let completed = $derived.by(() => todos.filter((t) => t.done));

    function addTodo(evt) {
        evt.preventDefault();
        if (text.trim() === "") return;
        todos.push({ text, time: Date.now(), done: false });
        text = "";
    }

    function deleteTodo(todo) {
        todos = todos.filter((item) => item !== todo);
    }

    $effect(() => {
        localStorage.setItem("todos", JSON.stringify(todos));
    });
</script>

{#snippet todo(todo)}
    <div
        class={["todo", { done: todo.done }]}
        in:receive={{ key: todo.time }}
        out:send={{ key: todo.time }}
    >
        <input type="checkbox" bind:checked={todo.done} />
        <input bind:value={todo.text} />
        <button onclick={() => deleteTodo(todo)}><Trash /></button>
    </div>
{/snippet}

<header>
    <h1>TODO</h1>
    <ThemeToggle />
</header>
<main>
    <form onsubmit={addTodo}>
        <input bind:value={text} placeholder="Drink Water" />
        <button><Plus /></button>
    </form>
    <div class="lists">
        {#if active.length > 0}
            <section class="todo-list">
                <div class="header">
                    <h2>Active Tasks</h2>
                    <span>{active.length}</span>
                </div>
                {#each active as item (item)}
                    <div animate:flip>
                        {@render todo(item)}
                    </div>
                {/each}
            </section>
        {/if}
        {#if completed.length > 0}
            <section class="todo-list">
                <div class="header">
                    <h2>Completed Tasks</h2>
                    <span>{completed.length}</span>
                </div>
                {#each completed as item (item)}
                    <div animate:flip>
                        {@render todo(item)}
                    </div>
                {/each}
            </section>
        {/if}
    </div>
</main>

<style>
    header {
        display: flex;
        justify-content: space-around;
        width: 100%;
    }

    main {
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        gap: 1rem;
        margin: 1rem;
    }

    form {
        background-color: var(--surface-color);
        border-radius: 10px;
        display: flex;
        margin-bottom: 2rem;

        & > * {
            padding: 0.5rem;
        }
    }

    .lists {
        display: flex;
        gap: 1rem;

        @media (max-width: 600px) {
            flex-direction: column;
            width: 100%;
        }
    }

    .todo-list {
        display: flex;
        flex-direction: column;
        gap: 0.5rem;

        & .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 0.5rem;

            & > span {
                background-color: var(--surface-color);
                padding-inline: 0.5rem;
                border-radius: 10px;
            }
        }
    }

    .todo {
        background-color: var(--surface-color);
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 0.5rem;
        padding: 0.5rem;
        border-radius: 10px;
    }

    .done {
        opacity: 0.5;
    }
</style>
