<script lang="ts">
  interface Props {
    name: string;
    description: string;
    icon: string;
    href: string;
  }

  let { name, description, icon, href }: Props = $props();
</script>

<a
  {href}
  class="group gradient-border flex h-full items-center gap-6 bg-dark-card rounded-2xl p-6 hover:bg-dark-surface transition-all duration-500 hover:-translate-y-2"
>
  <img src={icon} alt="" width="96" height="96" class="w-20 h-20 sm:w-24 sm:h-24 shrink-0" />
  <div>
    <h3 class="font-display text-xl font-bold text-white mb-2 group-hover:text-neon-blue transition-colors duration-300">
      {name}
    </h3>
    <p class="text-gray-400 text-sm leading-relaxed">{description}</p>
  </div>
</a>
