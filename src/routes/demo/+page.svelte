<script lang="ts">
  import { resolveDocument } from "#lib/parser";
  import type { CmsDocumentObject } from "#lib/cms";
  import NodeRenderer from "./NodeRenderer.svelte";
  import demoData from "./demo.json";
  import type { FunctionRegistry } from "#lib/events";

  // Stable (non-reactive) variables — computed once at module init
  const randomNumber = Math.floor(Math.random() * 100);
  const tableOfNumbersAndTheirSquares = [
    { number: 1, square: 1 },
    { number: 2, square: 4 },
    { number: 3, square: 9 },
    { number: 4, square: 16 },
    { number: 5, square: 25 },
  ];

  // Reactive state for variables that can be updated by CMS events
  let jsDemoBoundInputValue = $state("Initial value");

  // Variables object that gets passed to the resolver.
  // $derived re-runs resolveDocument whenever reactive state changes.
  const variables = $derived({
    randomNumber,
    tableOfNumbersAndTheirSquares,
    jsDemoBoundInputValue,
  });

  // Re-resolve document whenever variables change
  const resolved = $derived(
    resolveDocument(demoData as CmsDocumentObject, variables),
  );

  // Function registry: maps CMS event names to handler implementations
  const functions: FunctionRegistry = {
    updateStateOnTextChange: ({ newValue }) => {
      jsDemoBoundInputValue = newValue;
    },
  };
</script>

<div class="max-w-4xl mx-auto p-8 space-y-8">
  {#each resolved.pages as page}
    <section class="border rounded-lg p-6 space-y-4">
      <header class="border-b pb-4">
        <h1 class="text-3xl font-bold">{page.page.title}</h1>
        <p class="text-gray-600 mt-2">{page.page.description}</p>
      </header>

      <div class="space-y-4">
        {#each page.children as child}
          <NodeRenderer node={child} {functions} />
        {/each}
      </div>
    </section>
  {/each}
</div>
