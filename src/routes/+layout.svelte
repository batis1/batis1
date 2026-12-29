<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';
	import publicSans from '$lib/assets/public-sans-latin.woff2';
	import pagellaBold from '$lib/assets/pagella-bold.woff2';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<link rel="preload" href={publicSans} as="font" type="font/woff2" crossorigin="anonymous" />
	<link rel="preload" href={pagellaBold} as="font" type="font/woff2" crossorigin="anonymous" />
</svelte:head>

{@render children()}

<style>
	@font-face {
		font-family: 'Public Sans';
		font-style: normal;
		font-weight: 400 700;
		font-display: swap;
		src: url('../lib/assets/public-sans-latin.woff2') format('woff2');
	}
	@font-face {
		font-family: Pagella;
		font-style: normal;
		font-weight: 700;
		font-display: swap;
		src: url('../lib/assets/pagella-bold.woff2') format('woff2');
	}
	@font-face {
		font-family: Pagella;
		font-style: normal;
		font-weight: 400;
		font-display: swap;
		src: url('../lib/assets/pagella-regular.woff2') format('woff2');
	}
	@font-face {
		font-family: Pagella;
		font-style: italic;
		font-weight: 400;
		font-display: swap;
		src: url('../lib/assets/pagella-italic.woff2') format('woff2');
	}
</style>
