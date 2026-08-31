<script lang="ts">
  let {
    value = "",
    class: className = "",
  }: {
    value?: string;
    class?: string;
  } = $props();
</script>

<div class="whitespace-pre-wrap {className}">
  {value}
</div>
