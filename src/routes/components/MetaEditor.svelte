<script lang="ts">
  import { Input, Label } from "flowbite-svelte";
  import type { CmsMeta } from "$lib/cms";

  let { meta }: { meta: CmsMeta } = $props();
</script>

<section class="space-y-3">
  <h2 class="text-xl font-semibold">Meta</h2>
  <div class="grid grid-cols-2 gap-3">
    <div>
      <Label for="meta-id">id</Label>
      <Input id="meta-id" bind:value={meta.id} />
    </div>
    <div>
      <Label for="meta-author">author</Label>
      <Input id="meta-author" bind:value={meta.author} />
    </div>
  </div>
  <div>
    <Label for="meta-description">description</Label>
    <Input id="meta-description" bind:value={meta.description} />
  </div>
  <div class="grid grid-cols-2 gap-3">
    <div>
      <Label for="meta-major">revisions.major</Label>
      <Input id="meta-major" bind:value={meta.revisions.major} />
    </div>
    <div>
      <Label for="meta-minor">revisions.minor</Label>
      <Input id="meta-minor" bind:value={meta.revisions.minor} />
    </div>
  </div>
</section>
