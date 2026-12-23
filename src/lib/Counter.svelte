<script lang="ts">
    let count: number = $state(0)
    const increment = () => {
        count += 1
    }
</script>

<svelte:options customElement="mt-counter" />
<button class="btn btn-success" onclick={increment}>
    カウントアップ: {count}
</button>
