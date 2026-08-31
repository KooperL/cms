<script lang="ts">
  import { ID_REGEX, SLUG_REGEX } from "$lib/utils";
  import { Input, Label, Button, Textarea } from "flowbite-svelte";
  import type { CmsDefinitions, CmsRootNode } from "$lib/cms";
  import NodeEditor from "./NodeEditor.svelte";

  let {
    node,
    definitions,
    onRemove,
  }: { node: CmsRootNode; definitions: CmsDefinitions; onRemove: () => void } =
    $props();
  const IdIsValid = $derived(ID_REGEX.test(node.page.id));
  const slugIsValid = $derived(SLUG_REGEX.test(node.page.slug));
  const nodeIsValid = $derived(IdIsValid);
</script>

<div class="border rounded-lg p-4 space-y-3">
  <div class="flex items-center justify-between">
    <h3 class="font-semibold">Page</h3>
    <Button size="xs" color="red" onclick={onRemove}>Remove page</Button>
  </div>

  <div class="grid grid-cols-2 gap-3">
    <div>
      <Label>slug</Label>
      <Input
        bind:value={node.page.slug}
        {...slugIsValid || node.page.slug.length === 0 ? {} : { color: "red" }}
      />
    </div>
    <div>
      <Label>id</Label>
      <Input
        bind:value={node.page.id}
        {...IdIsValid ? {} : { color: "red" }}
        required
      />
    </div>
    <div>
      <Label>title</Label>
      <Input bind:value={node.page.title} />
    </div>
  </div>
  <div>
    <Label>description</Label>
    <Input bind:value={node.page.description} />
  </div>

  <div class="space-y-2 pt-2 border-t">
    <div class="flex items-center gap-2">
      <h4 class="font-medium text-sm">Children</h4>
      <Button
        disabled={!nodeIsValid}
        size="xs"
        onclick={() => {
          node.children.push({ id: "", type: "" });
        }}
      >
        Add node
      </Button>
    </div>

    {#each node.children as child, i}
      <NodeEditor
        root={node}
        path={`${node.page?.id ?? ""}`}
        {definitions}
        node={child}
        onRemove={() => node.children.splice(i, 1)}
      />
    {/each}
  </div>
</div>
