<script lang="ts">
  import { Table, TableBody, TableBodyRow, TableBodyCell } from "flowbite-svelte";

  let {
    columns = [],
    data = {},
    class: className = "",
  }: {
    columns?: string[];
    data?: Record<string, string>;
    class?: string;
  } = $props();
</script>

<Table striped class={className}>
  <TableBody>
    <TableBodyRow>
      {#each columns as col}
        <TableBodyCell>{data[col] ?? ""}</TableBodyCell>
      {/each}
    </TableBodyRow>
  </TableBody>
</Table>
