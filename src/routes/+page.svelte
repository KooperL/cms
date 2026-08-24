<script>
  import { Textarea } from "flowbite-svelte";
  let json = $state({});
  let textEditorProps = {
    id: "textArea",
    name: "textArea",
    rows: 20,
  };
  let jsonAsText = $derived(JSON.stringify(json, null, 2));
</script>

<div id="page-container">
  <div id="navbar">CMS app</div>
  <div id="visual-editor-container"></div>
  <div id="cms-editor-preview-container">
    <div id="preview-container">EMPTY</div>
    <div id="editor-container">
      <Textarea {...textEditorProps} bind:value={jsonAsText} />
    </div>
  </div>
</div>
