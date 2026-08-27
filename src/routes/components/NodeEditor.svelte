<script lang="ts">
  import { ID_REGEX, NODE_TYPE_REGEX } from "$lib/utils";
  import {
    Input,
    Label,
    Button,
    Table,
    TableHead,
    TableBody,
    TableBodyRow,
    TableHeadCell,
    TableBodyCell,
    Radio,
  } from "flowbite-svelte";
  import type { CmsNode, CmsPage, CmsRootNode } from "$lib/cms";
  import NodeEditor from "./NodeEditor.svelte";

  let {
    root,
    path,
    node,
    onRemove,
  }: { root: CmsRootNode; path: string; node: CmsNode; onRemove: () => void } =
    $props();

  let showAdvanced = $state(false);
  let IdIsValid = $derived(ID_REGEX.test(node.id));
  let typeIsValid = $derived(NODE_TYPE_REGEX.test(node.type));
  let nodeIsValid = $derived(typeIsValid && IdIsValid);
  function addProp() {
    if (!node.props) node.props = {};
    node.props[""] = "";
  }

  function removeProp(key: string) {
    if (node.props) delete node.props[key];
  }

  function addEvent() {
    if (!node.events) node.events = [];
    node.events.push({ type: "Function", name: "" });
  }

  function removeEvent(i: number) {
    if (node.events) node.events.splice(i, 1);
  }

  function toggleRepeat() {
    if (node.repeat) {
      node.repeat = undefined;
    } else {
      node.repeat = {
        dataSource: "",
        itemKey: "",
        template: { id: "", type: "" },
      };
    }
  }

  function toggleGate() {
    if (node.gate) {
      node.gate = undefined;
    } else {
      node.gate = { allOf: [], not: [], eval: "any" };
    }
  }

  function addChild() {
    if (!node.children) node.children = [];
    node.children.push({ id: "", type: "" });
  }

  function removeChild(i: number) {
    if (node.children) node.children.splice(i, 1);
  }
</script>

<div class="border-l-2 border-gray-300 pl-3 space-y-2">
  <div class="flex items-center gap-2">
    <span class="text-sm font-medium text-gray-600">{node.id || "(no id)"}</span
    >
    <span class="text-xs text-gray-400">{node.type}</span>
    <div class="ml-auto flex gap-1">
      <Button size="xs" outline onclick={() => (showAdvanced = !showAdvanced)}>
        {showAdvanced ? "Hide" : "Show" + " Advanced"}
      </Button>
      <Button size="xs" color="red" onclick={onRemove}>×</Button>
    </div>
  </div>

  <div class="grid grid-cols-2 gap-2">
    <div>
      <Label class="text-xs">id</Label>
      <Input
        size="sm"
        bind:value={node.id}
        {...IdIsValid ? {} : { color: "red" }}
        required
      />
    </div>
    <div>
      <Label class="text-xs">type</Label>
      <Input
        size="sm"
        {...typeIsValid ? {} : { color: "red" }}
        bind:value={node.type}
      />
    </div>
  </div>

  <div>
    <Label class="text-xs">styling</Label>
    <Input size="sm" bind:value={node.styling} />
  </div>

  <!-- Props as table -->
  <div class="space-y-1">
    <div class="flex items-center gap-2">
      <span class="text-xs font-medium">props</span>
      <Button size="xs" onclick={addProp}>+</Button>
    </div>
    {#if Object.keys(node.props ?? {}).length > 0}
      <Table striped>
        <TableHead>
          <TableHeadCell>key</TableHeadCell>
          <TableHeadCell>value</TableHeadCell>
          <TableHeadCell class="w-10"></TableHeadCell>
        </TableHead>
        <TableBody>
          {#each Object.entries(node.props ?? {}) as [key, value]}
            <TableBodyRow>
              <TableBodyCell>
                <Input
                  size="sm"
                  value={key}
                  oninput={(e) => {
                    const newKey = (e.target as HTMLInputElement).value;
                    if (node.props) {
                      node.props[newKey] = node.props[key];
                      if (newKey !== key) delete node.props[key];
                    }
                  }}
                />
              </TableBodyCell>
              <TableBodyCell>
                <Input size="sm" bind:value={node.props![key]} />
              </TableBodyCell>
              <TableBodyCell>
                <Button size="xs" color="red" onclick={() => removeProp(key)}
                  >×</Button
                >
              </TableBodyCell>
            </TableBodyRow>
          {/each}
        </TableBody>
      </Table>
    {/if}
  </div>

  <!-- Children always visible -->
  <div class="space-y-1">
    <div class="flex items-center gap-2">
      <span class="text-xs font-medium">children</span>
      <Button size="xs" onclick={addChild} disabled={!nodeIsValid}>+</Button>
    </div>
    {#each node.children ?? [] as child, i}
      <NodeEditor
        {root}
        path={`${path}${node.id ?? ""}`}
        node={child}
        onRemove={() => removeChild(i)}
      />
    {/each}
  </div>

  {#if showAdvanced}
    <!-- Events as table -->
    <div class="space-y-1">
      <div class="flex items-center gap-2">
        <span class="text-xs font-medium">events</span>
        <Button size="xs" onclick={addEvent}>+</Button>
      </div>
      {#if (node.events ?? []).length > 0}
        <Table striped>
          <TableHead>
            <TableHeadCell>type</TableHeadCell>
            <TableHeadCell>name</TableHeadCell>
            <TableHeadCell class="w-10"></TableHeadCell>
          </TableHead>
          <TableBody>
            {#each node.events ?? [] as event, i}
              <TableBodyRow>
                <TableBodyCell>
                  <Input size="sm" bind:value={event.type} readonly />
                </TableBodyCell>
                <TableBodyCell>
                  <Input size="sm" bind:value={event.name} />
                </TableBodyCell>
                <TableBodyCell>
                  <Button size="xs" color="red" onclick={() => removeEvent(i)}
                    >×</Button
                  >
                </TableBodyCell>
              </TableBodyRow>
            {/each}
          </TableBody>
        </Table>
      {/if}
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
              <Input
                size="sm"
                placeholder="id"
                bind:value={node.repeat.template.id}
              />
              <Input
                size="sm"
                placeholder="type"
                bind:value={node.repeat.template.type}
              />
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
                node.gate!.allOf = val
                  ? val.split(",").map((s) => s.trim())
                  : undefined;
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
                node.gate!.not = val
                  ? val.split(",").map((s) => s.trim())
                  : undefined;
              }}
            />
          </div>
          <div>
            <Label class="text-xs">eval</Label>
            <div class="flex gap-4">
              <Radio name="gate-eval" value="any" bind:group={node.gate.eval}
                >Any</Radio
              >
              <Radio name="gate-eval" value="all" bind:group={node.gate.eval}
                >All</Radio
              >
            </div>
          </div>
        </div>
      {/if}
    </div>
  {/if}
</div>
