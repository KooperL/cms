<script lang="ts">
  import { Heading } from "flowbite-svelte";

  let {
    value = "",
    tag = "h2",
    class: className = "",
  }: {
    value?: string;
    tag?: "h1" | "h2" | "h3" | "h4" | "h5" | "h6";
    class?: string;
  } = $props();
</script>

<Heading {tag} class={className}>
  {value}
</Heading>
