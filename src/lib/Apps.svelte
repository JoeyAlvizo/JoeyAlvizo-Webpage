<script lang="ts">
  import AppCard from './AppCard.svelte';
  import glanceIcon from '../assets/apps/glance.png';

  let visible = $state(false);
  let sectionEl = $state<HTMLElement | undefined>(undefined);

  // Each app also needs its page(s) registered in App.svelte.
  const apps = [
    {
      name: 'Glance',
      description: 'A Simple Photo Culling App',
      icon: glanceIcon,
      href: '/App/Glance',
    },
  ];

  $effect(() => {
    const observer = new IntersectionObserver(
      ([entry]) => { if (entry.isIntersecting) visible = true; },
      { threshold: 0.1 }
    );
    if (sectionEl) observer.observe(sectionEl);
    return () => observer.disconnect();
  });
</script>

<section id="apps" class="relative py-24 sm:py-32" bind:this={sectionEl}>
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <!-- Section Header -->
    <div class="text-center mb-16 {visible ? 'animate-slide-up' : 'opacity-0'}">
      <p class="font-body text-neon-blue text-sm tracking-[0.3em] uppercase mb-3">What I've built</p>
      <h2 class="font-display text-4xl sm:text-5xl font-bold">
        <span class="bg-gradient-to-r from-neon-pink to-neon-blue bg-clip-text text-transparent">Apps</span>
      </h2>
      <div class="mt-4 mx-auto w-20 h-0.5 bg-gradient-to-r from-neon-pink to-neon-blue rounded-full"></div>
    </div>

    <!-- App Cards -->
    <div class="flex flex-wrap justify-center gap-8 max-w-5xl mx-auto">
      {#each apps as app, i (app.href)}
        <div
          class="w-full max-w-md {visible ? 'animate-slide-up' : 'opacity-0'}"
          style="animation-delay: {i * 0.2 + 0.2}s;"
        >
          <AppCard {...app} />
        </div>
      {/each}
    </div>
  </div>
</section>
