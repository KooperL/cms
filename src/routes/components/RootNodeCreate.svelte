<script>
  import { Button, Input, Label } from "flowbite-svelte";

  let props = $props();
  let { container } = props;
  let pendingNode = $state({
    page: {
      title: "",
      description: "",
      slug: "",
    },
    children: [],
  });
</script>

<div id="root-node">
  <div id="root-node-heading">Add new page</div>
  <div class="mb-6">
    <Label for="small-input" class="mb-2 block">Title</Label>
    <Input
      id="small-input"
      size="sm"
      placeholder="Small input"
      bind:value={pendingNode.page.title}
    />
  </div>
  <Button
    onclick={() => {
      container.push(pendingNode);
    }}>Add</Button
  >
</div>
