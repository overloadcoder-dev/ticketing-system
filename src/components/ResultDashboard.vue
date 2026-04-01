<template>
  <div
    class="bg-slate-900/80 backdrop-blur-sm rounded-2xl overflow-hidden shadow-2xl border border-slate-700 text-slate-200 mb-8 relative"
  >
    <div class="bg-red-800/80 text-white p-3 text-center font-black italic">
      TOTO 4D LIVE RESULTS
    </div>

    <div class="grid grid-cols-3 border-b border-slate-700">
      <div class="p-4 text-center border-r border-slate-700">
        <div class="text-[9px] uppercase font-bold text-slate-500">
          1st (RM 50k)
        </div>
        <div class="text-3xl font-black text-red-500">{{ top3.first }}</div>
      </div>
      <div class="p-4 text-center border-r border-slate-700">
        <div class="text-[9px] uppercase font-bold text-slate-500">
          2nd (RM 20k)
        </div>
        <div class="text-3xl font-black text-red-500">{{ top3.second }}</div>
      </div>
      <div class="p-4 text-center">
        <div class="text-[9px] uppercase font-bold text-slate-500">
          3rd (RM 10k)
        </div>
        <div class="text-3xl font-black text-red-500">{{ top3.third }}</div>
      </div>
    </div>

    <div
      class="bg-slate-800 text-center text-[10px] font-black uppercase text-slate-400 py-1.5"
    >
      Specials & Consolations (RM 2k Base)
    </div>
  </div>
</template>

<script setup>
defineProps({
  top3: Object,
  specials: Array,
  consolations: Array,
});
defineEmits(["close"]);
</script>
