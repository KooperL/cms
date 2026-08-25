<script>
  import { Button, Input, Label } from "flowbite-svelte";

  let props = $props();
  let { container } = props;
  let pendingNode = $state({
    id: "",
    type: "",
    props: {},
    styling: "",
    events: [],
    children: [],
    repeat: {},
    gate: {},
  });
</script>

<div id="node">
  <div id="node-heading">Add new node</div>
  <div class="mb-6">
    <Label for="small-input" class="mb-2 block">id</Label>
    <Input
      id="small-input"
      size="sm"
      placeholder="Small input"
      bind:value={pendingNode.id}
    />
  </div>
  <Button
    onclick={() => {
      container.push(pendingNode);
    }}>Add</Button
  >
</div>
