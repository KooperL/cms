<script lang="ts">
  import { Input, Label, Button, Textarea } from "flowbite-svelte";
  import type { CmsNode, CmsEvent, CmsRepeat, CmsGate } from "$lib/cms";
  import NodeEditor from "./NodeEditor.svelte";

  let { node, onRemove }: { node: CmsNode; onRemove: () => void } = $props();

  let showAdvanced = $state(false);

  function ensureProps() {
    if (!node.props) node.props = {};
  }

  function addProp() {
    ensureProps();
    node.props![""] = "";
  }

  function removeProp(key: string) {
    if (node.props) delete node.props[key];
  }

  function addEvent() {
    if (!node.events) node.events = [];
    node.events.push({ type: "", action: "" });
  }

  function removeEvent(i: number) {
    if (node.events) node.events.splice(i, 1);
  }

  function toggleRepeat() {
    if (node.repeat) {
      node.repeat = undefined;
    } else {
      node.repeat = { dataSource: "", itemKey: "", template: { id: "", type: "" } };
    }
  }

  function toggleGate() {
    if (node.gate) {
      node.gate = undefined;
    } else {
      node.gate = {};
    }
  }
</script>

<div class="border-l-2 border-gray-300 pl-3 space-y-2">
  <div class="flex items-center gap-2">
    <span class="text-sm font-medium text-gray-600">{node.id || "(no id)"}</span>
    <span class="text-xs text-gray-400">{node.type}</span>
    <div class="ml-auto flex gap-1">
      <Button size="xs" outline onclick={() => showAdvanced = !showAdvanced}>
        {showAdvanced ? "Hide" : "Advanced"}
      </Button>
      <Button size="xs" color="red" onclick={onRemove}>×</Button>
    </div>
  </div>

  <div class="grid grid-cols-2 gap-2">
    <div>
      <Label class="text-xs">id</Label>
      <Input size="sm" bind:value={node.id} />
    </div>
    <div>
      <Label class="text-xs">type</Label>
      <Input size="sm" bind:value={node.type} />
    </div>
  </div>

  <div>
    <Label class="text-xs">styling</Label>
    <Input size="sm" bind:value={node.styling} />
  </div>

  <!-- Props -->
  <div class="space-y-1">
    <div class="flex items-center gap-2">
      <span class="text-xs font-medium">props</span>
      <Button size="xs" onclick={addProp}>+</Button>
    </div>
    {#each Object.entries(node.props ?? {}) as [key, value]}
      <div class="flex items-center gap-1">
        <Input
          size="sm"
          placeholder="key"
          value={key}
          oninput={(e) => {
            const newKey = (e.target as HTMLInputElement).value;
            if (node.props) {
              node.props[newKey] = node.props[key];
              if (newKey !== key) delete node.props[key];
            }
          }}
        />
        <Input size="sm" placeholder="value" bind:value={node.props![key]} />
        <Button size="xs" color="red" onclick={() => removeProp(key)}>×</Button>
      </div>
    {/each}
  </div>

  {#if showAdvanced}
    <!-- Events -->
    <div class="space-y-1">
      <div class="flex items-center gap-2">
        <span class="text-xs font-medium">events</span>
        <Button size="xs" onclick={addEvent}>+</Button>
      </div>
      {#each node.events ?? [] as event, i}
        <div class="flex items-center gap-1">
          <Input size="sm" placeholder="type" bind:value={event.type} />
          <Input size="sm" placeholder="action" bind:value={event.action} />
          <Input size="sm" placeholder="name" bind:value={event.name} />
          <Button size="xs" color="red" onclick={() => removeEvent(i)}>×</Button>
        </div>
      {/each}
    </div>

    <!-- Repeat -->
    <div class="space-y-1">
      <div class="flex items-center gap-2">
        <span class="text-xs font-medium">repeat</span>
        <Button size="xs" onclick={toggleRepeat}>
          {node.repeat ? "Remove" : "Add"}
        </Button>
      </div>
      {#if node.repeat}
        <div class="pl-2 space-y-1 border-l">
          <div>
            <Label class="text-xs">dataSource</Label>
            <Input size="sm" bind:value={node.repeat.dataSource} />
          </div>
          <div>
            <Label class="text-xs">itemKey</Label>
            <Input size="sm" bind:value={node.repeat.itemKey} />
          </div>
          <div>
            <Label class="text-xs">template</Label>
            <div class="grid grid-cols-2 gap-1">
              <Input size="sm" placeholder="id" bind:value={node.repeat.template.id} />
              <Input size="sm" placeholder="type" bind:value={node.repeat.template.type} />
            </div>
          </div>
        </div>
      {/if}
    </div>

    <!-- Gate -->
    <div class="space-y-1">
      <div class="flex items-center gap-2">
        <span class="text-xs font-medium">gate</span>
        <Button size="xs" onclick={toggleGate}>
          {node.gate ? "Remove" : "Add"}
        </Button>
      </div>
      {#if node.gate}
        <div class="pl-2 space-y-1 border-l">
          <div>
            <Label class="text-xs">allOf (comma-separated)</Label>
            <Input
              size="sm"
              value={node.gate.allOf?.join(", ") ?? ""}
              oninput={(e) => {
                const val = (e.target as HTMLInputElement).value;
                node.gate!.allOf = val ? val.split(",").map(s => s.trim()) : undefined;
              }}
            />
          </div>
          <div>
            <Label class="text-xs">not (comma-separated)</Label>
            <Input
              size="sm"
              value={node.gate.not?.join(", ") ?? ""}
              oninput={(e) => {
                const val = (e.target as HTMLInputElement).value;
                node.gate!.not = val ? val.split(",").map(s => s.trim()) : undefined;
              }}
            />
          </div>
          <div>
            <Label class="text-xs">eval</Label>
            <Input size="sm" bind:value={node.gate.eval} />
          </div>
        </div>
      {/if}
    </div>

    <!-- Children -->
    <div class="space-y-1">
      <div class="flex items-center gap-2">
        <span class="text-xs font-medium">children</span>
        <Button
          size="xs"
          onclick={() => {
            if (!node.children) node.children = [];
            node.children.push({ id: "", type: "" });
          }}
        >
          +
        </Button>
      </div>
      {#each node.children ?? [] as child, i}
        <NodeEditor
          node={child}
          onRemove={() => node.children!.splice(i, 1)}
        />
      {/each}
    </div>
  {/if}
</div>
