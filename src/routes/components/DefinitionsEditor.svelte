<script lang="ts">
  import { Input, Label, Button, Select } from "flowbite-svelte";
  import type { CmsDefinitions, CmsMedia, CmsMediaKind } from "$lib/cms";

  let { definitions }: { definitions: CmsDefinitions } = $props();

  function addEntry(map: Record<string, string>) {
    map[""] = "";
  }

  function removeEntry(map: Record<string, string>, key: string) {
    delete map[key];
  }

  function addMedia() {
    definitions.media[""] = { kind: "image", source: "bundled", ref: "" };
  }

  function removeMedia(key: string) {
    delete definitions.media[key];
  }
</script>

<section class="space-y-6">
  <h2 class="text-xl font-semibold">Definitions</h2>

  <!-- Tokens -->
  <div class="space-y-2">
    <div class="flex items-center gap-2">
      <h3 class="font-medium">tokens</h3>
      <Button size="xs" onclick={() => addEntry(definitions.tokens)}>Add</Button>
    </div>
    {#each Object.entries(definitions.tokens) as [key, value], i}
      <div class="flex items-center gap-2">
        <Input placeholder="key" value={key} oninput={(e) => {
          const newKey = (e.target as HTMLInputElement).value;
          definitions.tokens[newKey] = definitions.tokens[key];
          if (newKey !== key) delete definitions.tokens[key];
        }} />
        <Input placeholder="value" bind:value={definitions.tokens[key]} />
        <Button size="xs" color="red" onclick={() => removeEntry(definitions.tokens, key)}>×</Button>
      </div>
    {/each}
  </div>

  <!-- i18n -->
  <div class="space-y-2">
    <div class="flex items-center gap-2">
      <h3 class="font-medium">i18n</h3>
      <Button size="xs" onclick={() => addEntry(definitions.i18n)}>Add</Button>
    </div>
    {#each Object.entries(definitions.i18n) as [key, value], i}
      <div class="flex items-center gap-2">
        <Input placeholder="key" value={key} oninput={(e) => {
          const newKey = (e.target as HTMLInputElement).value;
          definitions.i18n[newKey] = definitions.i18n[key];
          if (newKey !== key) delete definitions.i18n[key];
        }} />
        <Input placeholder="value" bind:value={definitions.i18n[key]} />
        <Button size="xs" color="red" onclick={() => removeEntry(definitions.i18n, key)}>×</Button>
      </div>
    {/each}
  </div>

  <!-- styleClasses -->
  <div class="space-y-2">
    <div class="flex items-center gap-2">
      <h3 class="font-medium">styleClasses</h3>
      <Button size="xs" onclick={() => addEntry(definitions.styleClasses)}>Add</Button>
    </div>
    {#each Object.entries(definitions.styleClasses) as [key, value], i}
      <div class="flex items-center gap-2">
        <Input placeholder="key" value={key} oninput={(e) => {
          const newKey = (e.target as HTMLInputElement).value;
          definitions.styleClasses[newKey] = definitions.styleClasses[key];
          if (newKey !== key) delete definitions.styleClasses[key];
        }} />
        <Input placeholder="value" bind:value={definitions.styleClasses[key]} />
        <Button size="xs" color="red" onclick={() => removeEntry(definitions.styleClasses, key)}>×</Button>
      </div>
    {/each}
  </div>

  <!-- Media -->
  <div class="space-y-2">
    <div class="flex items-center gap-2">
      <h3 class="font-medium">media</h3>
      <Button size="xs" onclick={addMedia}>Add</Button>
    </div>
    {#each Object.entries(definitions.media) as [key, media], i}
      <div class="flex items-center gap-2">
        <Input placeholder="key" value={key} oninput={(e) => {
          const newKey = (e.target as HTMLInputElement).value;
          definitions.media[newKey] = definitions.media[key];
          if (newKey !== key) delete definitions.media[key];
        }} />
        <Select bind:value={media.kind}>
          <option value="image">image</option>
          <option value="icon">icon</option>
        </Select>
        <Select bind:value={media.source}>
          <option value="bundled">bundled</option>
          <option value="remote">remote</option>
        </Select>
        <Input placeholder="ref" bind:value={media.ref} />
        <Button size="xs" color="red" onclick={() => removeMedia(key)}>×</Button>
      </div>
    {/each}
  </div>
</section>
