<script>
  import { Button, Card, Input, Label } from "flowbite-svelte";
  import NodePreview from "./NodePreview.svelte";
  import NodeCreate from "./NodeCreate.svelte";

  let props = $props();
  let { container, node } = props;
</script>

<Card>
  <h5
    class="mb-2 text-2xl font-bold tracking-tight text-gray-900 dark:text-white"
  >
    {node?.page?.title}
  </h5>
  <p class="leading-tight font-normal text-gray-700 dark:text-gray-400">
    {node?.page?.description}
  </p>

  <Card class="pl-16">
    <NodeCreate container={node.children} />
    <div id="node-list">
      {#each node.children as childNode}
        <NodePreview container={node.children} node={childNode} />
      {/each}
    </div>
  </Card>
</Card>
