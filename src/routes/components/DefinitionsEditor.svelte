<script lang="ts">
  import {
    Input,
    Button,
    Select,
    Table,
    TableHead,
    TableBody,
    TableBodyRow,
    TableHeadCell,
    TableBodyCell,
    Tabs,
    TabItem,
  } from "flowbite-svelte";
  import type { CmsDefinitions } from "#lib/cms";

  let { definitions }: { definitions: CmsDefinitions } = $props();

  function addEntry(map: Record<string, string>) {
    map[""] = "";
  }

  function removeEntry(map: Record<string, string>, key: string) {
    delete map[key];
  }

  function renameKey(
    map: Record<string, string>,
    oldKey: string,
    newKey: string,
  ) {
    if (newKey === oldKey) return;
    map[newKey] = map[oldKey];
    delete map[oldKey];
  }

  function addMedia() {
    definitions.media[""] = { kind: "image", source: "bundled", ref: "" };
  }

  function removeMedia(key: string) {
    delete definitions.media[key];
  }
</script>

<section class="space-y-4">
  <h2 class="text-xl font-semibold">Definitions</h2>

  <Tabs tabStyle="full">
    <TabItem title="tokens" open>
      <div class="space-y-2 pt-2">
        <Button size="xs" onclick={() => addEntry(definitions.tokens)}
          >Add</Button
        >
        {#if Object.keys(definitions.tokens).length > 0}
          <Table striped>
            <TableHead>
              <TableHeadCell>key</TableHeadCell>
              <TableHeadCell>value</TableHeadCell>
              <TableHeadCell class="w-10"></TableHeadCell>
            </TableHead>
            <TableBody>
              {#each Object.entries(definitions.tokens) as [key, value]}
                <TableBodyRow>
                  <TableBodyCell>
                    <Input
                      size="sm"
                      value={key}
                      oninput={(e) =>
                        renameKey(
                          definitions.tokens,
                          key,
                          (e.target as HTMLInputElement).value,
                        )}
                    />
                  </TableBodyCell>
                  <TableBodyCell>
                    <Input size="sm" bind:value={definitions.tokens[key]} />
                  </TableBodyCell>
                  <TableBodyCell>
                    <Button
                      size="xs"
                      color="red"
                      onclick={() => removeEntry(definitions.tokens, key)}
                      >×</Button
                    >
                  </TableBodyCell>
                </TableBodyRow>
              {/each}
            </TableBody>
          </Table>
        {/if}
      </div>
    </TabItem>

    <TabItem title="i18n">
      <div class="space-y-2 pt-2">
        <Button size="xs" onclick={() => addEntry(definitions.i18n)}>Add</Button
        >
        {#if Object.keys(definitions.i18n).length > 0}
          <Table striped>
            <TableHead>
              <TableHeadCell>key</TableHeadCell>
              <TableHeadCell>value</TableHeadCell>
              <TableHeadCell class="w-10"></TableHeadCell>
            </TableHead>
            <TableBody>
              {#each Object.entries(definitions.i18n) as [key, value]}
                <TableBodyRow>
                  <TableBodyCell>
                    <Input
                      size="sm"
                      value={key}
                      oninput={(e) =>
                        renameKey(
                          definitions.i18n,
                          key,
                          (e.target as HTMLInputElement).value,
                        )}
                    />
                  </TableBodyCell>
                  <TableBodyCell>
                    <Input size="sm" bind:value={definitions.i18n[key]} />
                  </TableBodyCell>
                  <TableBodyCell>
                    <Button
                      size="xs"
                      color="red"
                      onclick={() => removeEntry(definitions.i18n, key)}
                      >×</Button
                    >
                  </TableBodyCell>
                </TableBodyRow>
              {/each}
            </TableBody>
          </Table>
        {/if}
      </div>
    </TabItem>

    <TabItem title="styleClasses">
      <div class="space-y-2 pt-2">
        <Button size="xs" onclick={() => addEntry(definitions.styleClasses)}
          >Add</Button
        >
        {#if Object.keys(definitions.styleClasses).length > 0}
          <Table striped>
            <TableHead>
              <TableHeadCell>key</TableHeadCell>
              <TableHeadCell>value</TableHeadCell>
              <TableHeadCell class="w-10"></TableHeadCell>
            </TableHead>
            <TableBody>
              {#each Object.entries(definitions.styleClasses) as [key, value]}
                <TableBodyRow>
                  <TableBodyCell>
                    <Input
                      size="sm"
                      value={key}
                      oninput={(e) =>
                        renameKey(
                          definitions.styleClasses,
                          key,
                          (e.target as HTMLInputElement).value,
                        )}
                    />
                  </TableBodyCell>
                  <TableBodyCell>
                    <Input
                      size="sm"
                      bind:value={definitions.styleClasses[key]}
                    />
                  </TableBodyCell>
                  <TableBodyCell>
                    <Button
                      size="xs"
                      color="red"
                      onclick={() => removeEntry(definitions.styleClasses, key)}
                      >×</Button
                    >
                  </TableBodyCell>
                </TableBodyRow>
              {/each}
            </TableBody>
          </Table>
        {/if}
      </div>
    </TabItem>

    <TabItem title="media">
      <div class="space-y-2 pt-2">
        <Button size="xs" onclick={addMedia}>Add</Button>
        {#if Object.keys(definitions.media).length > 0}
          <Table striped>
            <TableHead>
              <TableHeadCell>key</TableHeadCell>
              <TableHeadCell>kind</TableHeadCell>
              <TableHeadCell>source</TableHeadCell>
              <TableHeadCell>ref</TableHeadCell>
              <TableHeadCell class="w-10"></TableHeadCell>
            </TableHead>
            <TableBody>
              {#each Object.entries(definitions.media) as [key, media]}
                <TableBodyRow>
                  <TableBodyCell>
                    <Input
                      size="sm"
                      value={key}
                      oninput={(e) => {
                        const newKey = (e.target as HTMLInputElement).value;
                        definitions.media[newKey] = definitions.media[key];
                        if (newKey !== key) delete definitions.media[key];
                      }}
                    />
                  </TableBodyCell>
                  <TableBodyCell>
                    <Select size="sm" bind:value={media.kind}>
                      <option value="image">image</option>
                      <option value="icon">icon</option>
                    </Select>
                  </TableBodyCell>
                  <TableBodyCell>
                    <Select size="sm" bind:value={media.source}>
                      <option value="bundled">bundled</option>
                      <option value="remote">remote</option>
                    </Select>
                  </TableBodyCell>
                  <TableBodyCell>
                    <Input size="sm" bind:value={media.ref} />
                  </TableBodyCell>
                  <TableBodyCell>
                    <Button
                      size="xs"
                      color="red"
                      onclick={() => removeMedia(key)}>×</Button
                    >
                  </TableBodyCell>
                </TableBodyRow>
              {/each}
            </TableBody>
          </Table>
        {/if}
      </div>
    </TabItem>
  </Tabs>
</section>
