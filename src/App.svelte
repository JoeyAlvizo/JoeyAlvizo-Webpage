<script lang="ts">
  import { onMount, type Component } from 'svelte';
  import Navbar from './lib/Navbar.svelte';
  import Footer from './lib/Footer.svelte';
  import Home from './pages/Home.svelte';
  import Glance from './pages/Glance.svelte';
  import GlancePrivacyPolicy from './pages/GlancePrivacyPolicy.svelte';
  import NotFound from './pages/NotFound.svelte';

  // Keys are lowercase: paths match regardless of case or trailing slash.
  const routes = new Map<string, Component>([
    ['/', Home],
    ['/app/glance', Glance],
    ['/app/glance/privacypolicy', GlancePrivacyPolicy],
  ]);

  const path = window.location.pathname.toLowerCase().replace(/\/+$/, '') || '/';
  const Page = routes.get(path) ?? NotFound;

  // Sections don't exist until mount, so links like /#apps need a scroll here.
  onMount(() => {
    const id = window.location.hash.slice(1);
    if (id) document.getElementById(id)?.scrollIntoView();
  });
</script>

<Navbar />

<main>
  <Page />
</main>

<Footer />
