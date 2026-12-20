<script>
	import Theme from '#lib/components/Theme.svelte';
	import 'bootstrap/dist/css/bootstrap.min.css';
	// import '@fortawesome/fontawesome-free/css/all.min.css';

	let { children } = $props();
</script>

<Theme />

{@render children?.()}
