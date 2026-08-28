<script lang="ts">
  import type { CmsDocumentObject } from "$lib/cms";
  import MetaEditor from "./components/MetaEditor.svelte";
  import DefinitionsEditor from "./components/DefinitionsEditor.svelte";
  import RootNodeEditor from "./components/RootNodeEditor.svelte";
  import { Button } from "flowbite-svelte";

  let json = $state<CmsDocumentObject>({
    _meta: {
      id: "",
      author: "",
      description: "",
      revisions: { major: "0", minor: "0" },
    },
    _definitions: {
      tokens: {},
      i18n: {},
      media: {},
      styleClasses: {},
    },
    root: [],
  });

  let jsonAsText = $derived(JSON.stringify(json, null, 2));
</script>

<div class="flex h-screen overflow-hidden">
  <!-- Left panel: visual editor -->
  <div class="flex-1 overflow-auto p-6 space-y-8">
    <h1 class="text-2xl font-bold">CMS Editor</h1>

    <MetaEditor meta={json._meta} />

    <DefinitionsEditor definitions={json._definitions} />

    <section class="space-y-4">
      <div class="flex items-center gap-4">
        <h2 class="text-xl font-semibold">Pages</h2>
        <Button
          size="xs"
          onclick={() => {
            json.root.push({
              page: { slug: "", id: "", title: "", description: "" },
              children: [],
            });
          }}
        >
          Add page
        </Button>
      </div>

      {#each json.root as rootNode, i}
        <RootNodeEditor
          node={rootNode}
          definitions={json._definitions}
          onRemove={() => json.root.splice(i, 1)}
        />
      {/each}
    </section>
  </div>

  <!-- Right panel: JSON preview -->
  <div class="w-[480px] shrink-0 border-l flex flex-col">
    <div class="px-4 py-3 border-b font-semibold text-sm">Raw JSON</div>
    <div class="flex-1 overflow-auto p-4">
      <textarea
        class="h-full w-full font-mono text-xs p-2 border rounded bg-gray-50 resize-none"
        readonly
        value={jsonAsText}
      ></textarea>
    </div>
  </div>
</div>
