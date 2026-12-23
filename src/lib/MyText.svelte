<script lang="ts">
    import { marked } from 'marked';
    let value = $state(`Movable Type`);
</script>

<svelte:options customElement="my-text" />

<textarea bind:value={value}></textarea>
<p>本文の入力</p>
<div>{@html marked.parse(value, { async: false })}</div>

<style>
  textarea { width: 100%; height: 200px; }
</style>
