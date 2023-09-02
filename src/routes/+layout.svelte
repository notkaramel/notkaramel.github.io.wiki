<!-- This file contains the layout of the webpage with the navigate bar -->
<script lang='ts'>
	import '../app.d.ts';
	import Navbar from '$lib/components/+Navbar.svelte';
</script>

<Navbar />

<slot>
	<!-- This is where the pages go -->
</slot>

<style lang="postcss">
	:global(html) {
		background-color: theme(colors.transparent);
		font-size: 16px;
	}

	:global(h1#title) {
		font-size: 2rem;
		color: midnightblue;
		@apply font-bold font-mono;
	}

	@media (max-width: 600px) {
		:global(html) {
			font-size: 14px;
		}
	}

	
</style>
