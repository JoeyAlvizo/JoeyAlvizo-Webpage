<script lang="ts">
  import glanceIcon from '../assets/apps/glance.png';

  const features = [
    {
      title: 'Quick',
      description: 'Glance can quickly flip throw even raw photos which makes selection more convenient.',
    },
    {
      title: 'Shot Details',
      description: 'Glance reads the camera, lens and exposure settings saved with your photos.',
    },
    {
      title: 'Copy your Pixs',
      description: 'When you are finished selecting you photos you can copy them over to any folder you want with Glance Pro.',
    },
    {
      title: 'Private by design',
      description: 'This app is simple and I don\'t send any data out. Check the Glance\'s Privacy Policy below',
    },
  ];
</script>

<svelte:head>
  <title>Glance - Photo Culling for Mac</title>
</svelte:head>

<section class="relative min-h-screen pt-32 pb-24 sm:pt-40 retro-grid">
  <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
    <!-- App Header -->
    <div class="flex flex-col md:flex-row items-center gap-10 md:gap-14 mb-16 animate-slide-up">
      <img src={glanceIcon} alt="Glance app icon" width="288" height="288" class="w-56 h-56 md:w-72 md:h-72 shrink-0" />

      <div class="text-center md:text-left">
        <p class="font-body text-neon-blue text-sm tracking-[0.3em] uppercase mb-3">Mac App</p>
        <h1 class="font-display text-4xl sm:text-5xl font-bold mb-4">
          <span class="bg-gradient-to-r from-neon-pink to-neon-blue bg-clip-text text-transparent">Glance</span>
        </h1>
        <p class="text-white text-xl mb-4">A Simple Photo Culling App</p>
        <p class="text-gray-300 text-lg leading-relaxed">
          This app was built because a friend of mine bought a mac after I recommended it to him. Well finder was a bit to slow to view his raw
          photos off his Sony DSLR and other apps where just to big for the simple task of slecting and moving the photos he wanted to keep. So
          whipped up Glance and now want to share it with the world.
        </p>
      </div>
    </div>

    <!-- Features -->
    <div class="grid sm:grid-cols-2 gap-6 mb-16">
      {#each features as feature}
        <div class="gradient-border bg-dark-card rounded-2xl p-6">
          <h2 class="font-display text-lg font-bold text-white mb-3">{feature.title}</h2>
          <p class="text-gray-400 text-sm leading-relaxed">{feature.description}</p>
        </div>
      {/each}
    </div>

    <!-- Links -->
    <div class="flex flex-col sm:flex-row items-center justify-center gap-4 sm:gap-10">
      <a
        href="/App/Glance/PrivacyPolicy"
        class="text-neon-blue font-semibold underline underline-offset-4 decoration-neon-blue/40 hover:text-neon-pink hover:decoration-neon-pink transition-colors"
      >
        Privacy Policy
      </a>
      <a
        href="mailto:glancesupport@joeyalvizo.com"
        class="text-neon-blue font-semibold underline underline-offset-4 decoration-neon-blue/40 hover:text-neon-pink hover:decoration-neon-pink transition-colors"
      >
        Support
      </a>
    </div>
  </div>
</section>
