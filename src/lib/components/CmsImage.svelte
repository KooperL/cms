<script lang="ts">
  import { Img } from "flowbite-svelte";

  let {
    src = "",
    alt = "",
    class: className = "",
  }: {
    src?: string;
    alt?: string;
    class?: string;
  } = $props();
</script>

<Img {src} {alt} class={className} />
