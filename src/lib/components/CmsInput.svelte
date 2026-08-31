<script lang="ts">
  import { Input } from "flowbite-svelte";
  import type { CmsEvent } from "$lib/cms";
  import { dispatchEvents, type FunctionRegistry } from "$lib/events";

  let {
    value = "",
    class: className = "",
    events,
    functions = {},
  }: {
    value?: string;
    class?: string;
    events?: CmsEvent[];
    functions?: FunctionRegistry;
  } = $props();

  function handleInput(e: Event) {
    const target = e.target as HTMLInputElement;
    dispatchEvents(events, { event: { value: target.value } }, functions);
  }
</script>

<Input {value} class={className} oninput={handleInput} />
