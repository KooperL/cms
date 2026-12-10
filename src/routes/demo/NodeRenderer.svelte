<script lang="ts">
  import type { ResolvedNode } from "#lib/parser";
  import NodeRenderer from "./NodeRenderer.svelte";
  import CmsTitle from "#lib/components/CmsTitle.svelte";
  import CmsText from "#lib/components/CmsText.svelte";
  import CmsContainer from "#lib/components/CmsContainer.svelte";
  import CmsCard from "#lib/components/CmsCard.svelte";
  import CmsImage from "#lib/components/CmsImage.svelte";
  import CmsInput from "#lib/components/CmsInput.svelte";
  import CmsTable from "#lib/components/CmsTable.svelte";
  import type { FunctionRegistry } from "#lib/events";

  let {
    node,
    functions = {},
  }: {
    node: ResolvedNode;
    functions?: FunctionRegistry;
  } = $props();
</script>

{#if node.type === "title"}
  <CmsTitle value={node.props.value} class={node.styling ?? ""} />
{:else if node.type === "textarea"}
  <CmsText value={node.props.value} class={node.styling ?? ""} />
{:else if node.type === "container"}
  <CmsContainer class={node.styling ?? ""}>
    {#each node.children as child}
      <NodeRenderer node={child} {functions} />
    {/each}
  </CmsContainer>
{:else if node.type === "card"}
  <CmsCard class={node.styling ?? ""}>
    {#each node.children as child}
      <NodeRenderer node={child} {functions} />
    {/each}
  </CmsCard>
{:else if node.type === "image"}
  <CmsImage src={node.props.media} alt={node.id} class={node.styling ?? ""} />
{:else if node.type === "input"}
  <CmsInput
    value={node.props.value}
    class={node.styling ?? ""}
    events={node.events}
    {functions}
  />
{:else if node.type === "table"}
  <CmsTable
    columns={Object.keys(node.props)}
    data={node.props}
    class={node.styling ?? ""}
  />
{:else}
  <div class={node.styling ?? ""}>
    <span class="text-gray-400 text-sm">[{node.type}] {node.id}</span>
  </div>
{/if}
