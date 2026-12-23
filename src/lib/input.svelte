<script lang="ts">
    let { person = $bindable('valueInChild') }: { person?: string } = $props()

    $effect(() => {
       if (person) {
          $host().dispatchEvent(new CustomEvent('personChange', { detail: { person } }))
       }
    })
</script>
<svelte:options customElement="text-input" />
<textarea bind:value={person}></textarea>

<style>
  textarea { width: 100%; height: 200px; }
</style>
