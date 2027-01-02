<script lang="ts">
  const sections = [
    {
      title: 'Your photos',
      body: "Glance opens only the folders you choose. Your photos and their details, such as camera, lens and exposure settings, are read on your Mac and never sent to us or anyone else. When you copy photos, they go only to the folder you pick. Glance doesn't change your originals.",
    },
    {
      title: 'Settings',
      body: "Glance saves your preferences, such as your copy option, on your Mac. We can't see them.",
    },
    {
      title: 'Purchases',
      body: "Apple processes purchases of Glance Pro through the App Store. We don't receive your name, payment details or Apple Account information. Apple gives us sales reports that don't identify you. Apple handles your information under its own privacy policy.",
    },
    {
      title: 'Crash reports from Apple',
      body: "If you've chosen in your Mac's settings to share analytics with app developers, Apple may give us crash reports and usage statistics that don't identify you. You can turn this off at any time in System Settings, under Privacy & Security.",
    },
    {
      title: 'When you email us',
      body: "If you email us for help, we receive your email address and whatever you include in the message. We use it only to reply and fix problems, and we don't sell or share it. You can ask us to delete your messages at any time.",
    },
    {
      title: 'Changes to this policy',
      body: "If this policy changes, we'll post the new version on this page and update the date above.",
    },
  ];
</script>

<svelte:head>
  <title>Glance Privacy Policy</title>
</svelte:head>

<article class="min-h-screen max-w-3xl mx-auto px-4 sm:px-6 lg:px-8 pt-32 pb-24 sm:pt-40 text-gray-300 leading-relaxed">
  <a href="/App/Glance" class="text-neon-blue text-sm hover:text-neon-pink transition-colors">← Glance</a>

  <h1 class="font-display text-3xl sm:text-4xl font-bold text-white mt-6 mb-3">Glance Privacy Policy</h1>
  <p class="text-gray-400 text-sm mb-10">Effective January 2, 2027</p>

  <div class="space-y-4">
    <p>Glance is a Mac app made by Joey Alvizo LLC ("we", "us"). This policy covers the Glance app.</p>
    <p class="text-white font-semibold">
      We don't collect any data about you through Glance. The app has no accounts, ads, analytics or tracking.
    </p>
  </div>

  {#each sections as section}
    <h2 class="font-display text-lg font-bold text-white mt-10 mb-3">{section.title}</h2>
    <p>{section.body}</p>
  {/each}

  <h2 class="font-display text-lg font-bold text-white mt-10 mb-3">Contact</h2>
  <p>
    Joey Alvizo LLC<br />
    <a
      href="mailto:glancesupport@joeyalvizo.com"
      class="text-neon-blue underline underline-offset-4 decoration-neon-blue/40 hover:text-neon-pink hover:decoration-neon-pink transition-colors"
      >glancesupport@joeyalvizo.com</a
    >
  </p>
</article>
