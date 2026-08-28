<script lang="ts">
  import '../app.css';
  import StainedGlassNav from '$lib/components/StainedGlassNav.svelte';
  import Footer from '$lib/components/Footer.svelte';
</script>

<StainedGlassNav />

<main>
  <slot />
</main>

<Footer />
