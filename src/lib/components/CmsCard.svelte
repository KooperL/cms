<script lang="ts">
  import { Card } from "flowbite-svelte";
  import type { Snippet } from "svelte";

  let {
    children,
    class: className = "",
  }: {
    children: Snippet;
    class?: string;
  } = $props();
</script>

<Card class={className}>
  {@render children()}
</Card>
