<script lang="ts">
  let { title }: { title?: string } = $props()
  const message = 'Child Value'

  function sayHello() {
    $host().dispatchEvent(new CustomEvent('sayHello', { detail: { message } }))
  }
</script>

<svelte:options customElement="text-props" />

<div>
  <button onclick={sayHello}>clickMe</button>
  Props: {title}
</div>
