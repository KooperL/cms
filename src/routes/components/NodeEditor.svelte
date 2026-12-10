<script lang="ts">
  import { ID_REGEX, NODE_TYPE_REGEX } from "#lib/utils";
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
    Select,
    Textarea,
  } from "flowbite-svelte";
  import type {
    CmsDefinitions,
    CmsNode,
    CmsPage,
    CmsRootNode,
    CmsEvent,
  } from "#lib/cms";
  import NodeEditor from "./NodeEditor.svelte";

  let {
    root,
    definitions,
    path,
    node,
    onRemove,
  }: {
    root: CmsRootNode;
    path: string;
    definitions: CmsDefinitions;
    node: CmsNode;
    onRemove: () => void;
  } = $props();

  let showAdvanced = $state(false);
  let IdIsValid = $derived(ID_REGEX.test(node.id));
  let typeIsValid = $derived(NODE_TYPE_REGEX.test(node.type));
  let nodeIsValid = $derived(typeIsValid && IdIsValid);

  // --- Binding helpers ---
  type PropBinding = "none" | "i18n" | "media";

  function getBindingType(value: string): PropBinding {
    if (value.startsWith("@i18n:")) return "i18n";
    if (value.startsWith("@media:")) return "media";
    return "none";
  }

  function getI18nKey(value: string): string {
    return value.replace(/^@i18n:/, "");
  }

  function getMediaKey(value: string): string {
    return value.replace(/^@media:/, "");
  }

  function i18nKeyForProp(propName: string): string {
    return `${path}.${node.id}.${propName}`;
  }

  function setPropBinding(propName: string, binding: PropBinding) {
    if (!node.props) return;
    const currentValue = node.props[propName];
    const currentBinding = getBindingType(currentValue);
    if (binding === currentBinding) return;

    // Extract the plain text value from the current binding and clean up old references
    let plainText = currentValue;
    if (currentBinding === "i18n") {
      const key = getI18nKey(currentValue);
      plainText = definitions.i18n[key] ?? "";
      delete definitions.i18n[key];
    } else if (currentBinding === "media") {
      plainText = "";
    }

    if (binding === "i18n") {
      const i18nKey = i18nKeyForProp(propName);
      definitions.i18n[i18nKey] = plainText;
      node.props[propName] = `@i18n:${i18nKey}`;
    } else if (binding === "media") {
      node.props[propName] = "@media:";
    } else {
      node.props[propName] = plainText;
    }
  }

  function setPropMediaKey(propName: string, mediaKey: string) {
    if (!node.props) return;
    node.props[propName] = `@media:${mediaKey}`;
  }

  // --- Styling helpers ---
  function getStylingClassKey(): string {
    if (!node.styling) return "";
    const prefix = `@styling:${node.type}.`;
    if (node.styling.startsWith(prefix)) {
      return node.styling.slice(prefix.length);
    }
    return "";
  }

  function setStylingClassKey(key: string) {
    if (!key) {
      node.styling = undefined;
    } else {
      node.styling = `@styling:${node.type}.${key}`;
    }
  }

  // --- Prop management ---
  function addProp() {
    if (!node.props) node.props = {};
    node.props[""] = "";
  }

  function removeProp(key: string) {
    if (node.props) {
      // Clean up i18n entry if bound
      if (getBindingType(node.props[key]) === "i18n") {
        delete definitions.i18n[getI18nKey(node.props[key])];
      }
      delete node.props[key];
    }
  }

  function renameProp(oldKey: string, newKey: string) {
    if (newKey === oldKey || !node.props) return;
    // If the new key already exists, abort to avoid collision
    if (newKey in node.props && newKey !== oldKey) return;

    const value = node.props[oldKey];

    // Rebuild the props object preserving insertion order with the new key in place
    const rebuilt: Record<string, string> = {};
    for (const [k, v] of Object.entries(node.props)) {
      if (k === oldKey) {
        rebuilt[newKey] = v;
      } else {
        rebuilt[k] = v;
      }
    }
    node.props = rebuilt;

    // If i18n bound, update the i18n key to match the new prop name
    if (getBindingType(value) === "i18n") {
      const oldI18nKey = getI18nKey(value);
      const text = definitions.i18n[oldI18nKey] ?? "";
      delete definitions.i18n[oldI18nKey];
      const newI18nKey = i18nKeyForProp(newKey);
      definitions.i18n[newI18nKey] = text;
      node.props[newKey] = `@i18n:${newI18nKey}`;
    }
  }

  function addEvent() {
    if (!node.events) node.events = [];
    node.events.push({ type: "Function", name: "" });
  }

  function removeEvent(i: number) {
    if (node.events) node.events.splice(i, 1);
  }

  function addEventParam(event: CmsEvent) {
    if (!event.params) event.params = {};
    event.params[""] = "";
  }

  function removeEventParam(event: CmsEvent, key: string) {
    if (event.params) delete event.params[key];
  }

  function renameEventParam(event: CmsEvent, oldKey: string, newKey: string) {
    if (!event.params || newKey === oldKey) return;
    if (newKey in event.params && newKey !== oldKey) return;

    // Rebuild preserving insertion order
    const rebuilt: Record<string, string> = {};
    for (const [k, v] of Object.entries(event.params)) {
      if (k === oldKey) {
        rebuilt[newKey] = v;
      } else {
        rebuilt[k] = v;
      }
    }
    event.params = rebuilt;
  }

  function toggleRepeat() {
    if (node.repeat) {
      node.repeat = undefined;
    } else {
      node.repeat = {
        dataSource: "",
        itemKey: "",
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

  <!-- Styling: always a reference to styleClasses -->
  <div>
    <Label class="text-xs">styling</Label>
    <Select
      size="sm"
      value={getStylingClassKey()}
      onchange={(e) =>
        setStylingClassKey((e.target as HTMLSelectElement).value)}
    >
      <option value="">-- none --</option>
      {#each Object.keys(definitions.styleClasses) as key}
        {#if key !== ""}
          <option value={key}>{key}</option>
        {/if}
      {/each}
    </Select>
  </div>

  <!-- Props as table with binding support -->
  <div class="space-y-1">
    <div class="flex items-center gap-2">
      <span class="text-xs font-medium">props</span>
      <Button size="xs" onclick={addProp}>+</Button>
    </div>
    {#if Object.keys(node.props ?? {}).length > 0}
      <Table striped>
        <TableHead>
          <TableHeadCell>key</TableHeadCell>
          <TableHeadCell>binding</TableHeadCell>
          <TableHeadCell>value</TableHeadCell>
          <TableHeadCell class="w-10"></TableHeadCell>
        </TableHead>
        <TableBody>
          {#each Object.entries(node.props ?? {}) as [key, value]}
            {@const binding = getBindingType(value)}
            <TableBodyRow>
              <TableBodyCell>
                <Input
                  size="sm"
                  value={key}
                  oninput={(e) => {
                    renameProp(key, (e.target as HTMLInputElement).value);
                  }}
                />
              </TableBodyCell>
              <TableBodyCell>
                <Select
                  size="sm"
                  value={binding}
                  onchange={(e) =>
                    setPropBinding(
                      key,
                      (e.target as HTMLSelectElement).value as PropBinding,
                    )}
                >
                  <option value="none">none</option>
                  <option value="i18n">i18n</option>
                  <option value="media">media</option>
                </Select>
              </TableBodyCell>
              <TableBodyCell>
                {#if binding === "i18n"}
                  <Textarea
                    rows={2}
                    bind:value={definitions.i18n[getI18nKey(value)]}
                  />
                {:else if binding === "media"}
                  <Select
                    size="sm"
                    value={getMediaKey(value)}
                    onchange={(e) =>
                      setPropMediaKey(
                        key,
                        (e.target as HTMLSelectElement).value,
                      )}
                  >
                    <option value="">-- select media --</option>
                    {#each Object.keys(definitions.media) as mediaKey}
                      {#if mediaKey !== ""}
                        <option value={mediaKey}>{mediaKey}</option>
                      {/if}
                    {/each}
                  </Select>
                {:else}
                  <Input size="sm" bind:value={node.props![key]} />
                {/if}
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
        path={`${path}.${node.id ?? ""}`}
        {definitions}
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
            <TableHeadCell>params</TableHeadCell>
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
                  <div class="space-y-1">
                    <Button size="xs" onclick={() => addEventParam(event)}
                      >+</Button
                    >
                    {#if Object.keys(event.params ?? {}).length > 0}
                      <div class="pl-2 space-y-1 border-l">
                        {#each Object.entries(event.params ?? {}) as [paramKey, paramValue]}
                          <div class="flex gap-1 items-center">
                            <Input
                              size="sm"
                              value={paramKey}
                              oninput={(e) => {
                                renameEventParam(
                                  event,
                                  paramKey,
                                  (e.target as HTMLInputElement).value,
                                );
                              }}
                            />
                            <Input
                              size="sm"
                              bind:value={event.params![paramKey]}
                            />
                            <Button
                              size="xs"
                              color="red"
                              onclick={() => removeEventParam(event, paramKey)}
                              >×</Button
                            >
                          </div>
                        {/each}
                      </div>
                    {/if}
                  </div>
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
