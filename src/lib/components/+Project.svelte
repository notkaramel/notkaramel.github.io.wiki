<script lang='ts'>
  import { onMount } from 'svelte';
  let items: any[] = [];

  onMount(async () => {
    const res = await fetch('src/lib/data/testdata.json');
    const data = await res.json();
    items = data.items;
  });
</script>

<ul>
  {#each items as item}
    <li>{item.name}</li>
  {/each}
</ul>