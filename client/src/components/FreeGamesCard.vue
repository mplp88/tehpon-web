<template>
  <div
    id="free-games"
    class="bg-slate-900/80 backdrop-blur-md border border-synth-purple p-6 rounded-xl shadow-neon-purple text-center"
  >
    <h2
      class="text-2xl font-bold text-synth-cyan shadow-neon-cyan mb-6 tracking-widest uppercase py-3"
    >
      Free Games
    </h2>

    <p class="text-slate-400 text-sm mb-5">
      Never miss a free game! Discover the latest giveaways from Steam and Epic Games.
    </p>

    <div class="overflow-hidden rounded-xl border border-synth-cyan/40 shadow-neon-cyan">
      <iframe
        src="https://free-games-notifier.martinponce.com.ar/embed/free-games"
        class="block w-full"
        height="520"
        style="border: none"
        title="Free Games Notifier - Free Games"
        loading="lazy"
      ></iframe>
    </div>

    <a
      href="https://free-games-notifier.martinponce.com.ar/"
      target="_blank"
      rel="noopener noreferrer"
      class="inline-block mt-5 text-synth-cyan text-sm font-semibold tracking-wide transition-all duration-300 hover:text-white hover:drop-shadow-[0_0_8px_rgba(0,255,255,0.8)]"
    >
      VISIT FREE GAMES NOTIFIER
      <i class="fas fa-external-link-alt ml-2"></i>
    </a>
  </div>
</template>
