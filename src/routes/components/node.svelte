<script>
  let props = $props();
  let { json } = props;
  let pendingNode = $state({
    id: "",
    type: "",
    props: {},
    styling: "",
    events: [],
    children: [],
    repeat: {},
    gate: {},
  });
</script>

<div id="node">
  <div id="node-heading">Add new node</div>
  <div></div>
</div>
