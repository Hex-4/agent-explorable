<script lang="ts">
	import './layout.css';
	import favicon from '#lib/assets/favicon.svg';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
  <title>How does a coding agent work?</title>
</svelte:head>

<main class="w-5/6 md:w-1/2 mx-auto">
  {@render children()}
</main>
