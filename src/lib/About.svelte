<script lang="ts">
  let visible = $state(false);
  let sectionEl = $state<HTMLElement | undefined>(undefined);

  const techStack = [
    "Java",
    "Spring Boot",
    "Svelte",
    "TypeScript",
    "C#",
    ".NET",
    "Python",
    "PHP",
    "SQL",
    "Docker",
    "Kubernetes",
    "AWS",
    "Azure",
    "Git",
    "JUnit",
    "Vitest",
    "REST APIs",
    "Zod",
  ];

  $effect(() => {
    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) visible = true;
      },
      { threshold: 0.1 },
    );
    if (sectionEl) observer.observe(sectionEl);
    return () => observer.disconnect();
  });
</script>

<section
  id="about"
  class="relative py-24 sm:py-32 retro-grid"
  bind:this={sectionEl}
>
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <!-- Section Header -->
    <div class="text-center mb-16 {visible ? 'animate-slide-up' : 'opacity-0'}">
      <p
        class="font-body text-neon-blue text-sm tracking-[0.3em] uppercase mb-3"
      >
        Get to know me
      </p>
      <h2 class="font-display text-4xl sm:text-5xl font-bold">
        <span
          class="bg-gradient-to-r from-neon-pink to-neon-blue bg-clip-text text-transparent"
          >About Me</span
        >
      </h2>
      <div
        class="mt-4 mx-auto w-20 h-0.5 bg-gradient-to-r from-neon-pink to-neon-blue rounded-full"
      ></div>
    </div>

    <!-- Intro -->
    <div class="grid lg:grid-cols-5 gap-12">
      <div
        class="lg:col-span-3 space-y-6 {visible
          ? 'animate-slide-up'
          : 'opacity-0'}"
        style="animation-delay: 0.1s;"
      >
        <p class="text-gray-300 text-lg leading-relaxed">
          I'm <span class="text-white font-semibold">Joey Alvizo</span>, a
          software engineer based in
          <span class="text-neon-blue">Central Texas</span> with over a decade
          of experience building and modernizing enterprise software. I've had
          the privilege of working at companies like
          <span class="text-neon-pink font-semibold">Microsoft</span>,
          <span class="text-neon-blue font-semibold">IBM</span>, and most
          recently as
          <span class="text-electric-purple font-semibold"
            >Lead Software Engineer</span
          > at the Bexar County Sheriff's Office.
        </p>
        <p class="text-gray-300 text-lg leading-relaxed">
          My passion lies in taking aging legacy systems and transforming them
          into modern, scalable architectures. I'm a huge fan of <span
            class="text-neon-pink">Svelte</span
          >
          for front-end development and
          <span class="text-neon-blue">Java / Spring Boot</span> for robust backends.
          I love the challenge of bridging old and new technologies to create seamless,
          high-performance solutions.
        </p>
        <p class="text-gray-300 text-lg leading-relaxed">
          I hold a <span class="text-white font-medium"
            >B.S. in Computer Science</span
          >
          from UT San Antonio with concentrations in Software Engineering and Computer
          Security, plus a
          <span class="text-white font-medium">C# .NET Core Certificate</span> from
          the University of Washington.
        </p>
        <p class="text-gray-300 text-lg leading-relaxed">
          Want to get in touch? Email me at
          <a
            href="mailto:contact@joeyalvizo.com"
            class="text-neon-blue font-semibold underline underline-offset-4 decoration-neon-blue/40 hover:text-neon-pink hover:decoration-neon-pink transition-colors"
            >contact@joeyalvizo.com</a
          >.
        </p>
      </div>

      <!-- Tech Stack Cloud -->
      <div
        class="lg:col-span-2 {visible ? 'animate-slide-up' : 'opacity-0'}"
        style="animation-delay: 0.2s;"
      >
        <div class="gradient-border p-6 bg-dark-card rounded-2xl">
          <h3
            class="font-display text-sm uppercase tracking-widest text-neon-pink mb-4"
          >
            Tech Stack
          </h3>
          <div class="flex flex-wrap gap-2">
            {#each techStack as tech, i}
              <span
                class="px-3 py-1.5 rounded-full text-xs font-medium border transition-all duration-300 hover:scale-105 cursor-default
                  {i % 3 === 0
                  ? 'border-neon-pink/30 text-neon-pink bg-neon-pink/5 hover:bg-neon-pink/15 hover:shadow-[0_0_12px_rgba(255,45,149,0.2)]'
                  : i % 3 === 1
                    ? 'border-neon-blue/30 text-neon-blue bg-neon-blue/5 hover:bg-neon-blue/15 hover:shadow-[0_0_12px_rgba(0,212,255,0.2)]'
                    : 'border-electric-purple/30 text-electric-purple bg-electric-purple/5 hover:bg-electric-purple/15 hover:shadow-[0_0_12px_rgba(155,48,255,0.2)]'}"
              >
                {tech}
              </span>
            {/each}
          </div>
        </div>
      </div>
    </div>
  </div>
</section>
