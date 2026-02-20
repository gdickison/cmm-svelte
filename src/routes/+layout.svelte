<script>
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<style>
  nav {
    background-color: #f8f8f8;
    padding: 1rem;
  }

  nav a {
    margin-right: 1rem;
    text-decoration: none;
    color: #333;
  }
</style>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<nav>
  <a href="/">Home</a>
  <a href="/about">About</a>
</nav>

{@render children?.()}
