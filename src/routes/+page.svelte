<script>
  import { Textarea } from "flowbite-svelte";
  import NodeCreate from "./components/NodeCreate.svelte";
  import NodePreview from "./components/NodePreview.svelte";
  import RootNodePreview from "./components/RootNodePreview.svelte";
  import RootNodeCreate from "./components/RootNodeCreate.svelte";
  let json = $state({
    _meta: {},
    _definitions: {},
    root: [],
  });
  let textEditorProps = {
    id: "textArea",
    name: "textArea",
    rows: 20,
  };
  let jsonAsText = $derived(JSON.stringify(json, null, 2));
</script>

<div id="page-container">
  <div id="navbar">CMS app</div>
  <div id="visual-editor-container">
    <RootNodeCreate container={json.root} />
    <div id="root-nodes">
      {#each json.root as childNode}
        <RootNodePreview container={json.root} node={childNode} />
      {/each}
    </div>
  </div>
  <div id="cms-editor-preview-container">
    <div id="preview-container">EMPTY</div>
    <div id="editor-container">
      <Textarea {...textEditorProps} bind:value={jsonAsText} />
    </div>
  </div>
</div>
