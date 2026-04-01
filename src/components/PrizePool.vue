<template>
  <div class="flex flex-col md:flex-row gap-8 items-center mb-12">
    <div
      class="relative w-48 h-48 flex items-center justify-center cursor-help group"
      @mouseenter="isHovered = true"
      @mouseleave="isHovered = false"
    >
      <svg class="w-full h-full -rotate-90">
        <circle
          cx="96"
          cy="96"
          r="88"
          stroke="currentColor"
          stroke-width="8"
          fill="transparent"
          class="text-slate-800"
        />
        <circle
          cx="96"
          cy="96"
          r="88"
          stroke="currentColor"
          stroke-width="12"
          fill="transparent"
          stroke-dasharray="552"
          :stroke-dashoffset="552 - 552 * Math.min(pool / 20000000, 1)"
          class="text-green-500 transition-all duration-1000 ease-out drop-shadow-[0_0_12px_rgba(34,197,94,0.6)]"
        />
      </svg>

      <div
        class="absolute inset-0 flex flex-col items-center justify-center text-center px-4"
      >
        <span
          class="text-[10px] uppercase tracking-widest text-slate-500 font-bold mb-1"
        >
          {{ isHovered ? "Exact Amount" : "Prize Pool" }}
        </span>
        <div class="relative h-10 flex items-center justify-center">
          <transition name="fade-slide" mode="out-in">
            <span
              v-if="!isHovered"
              key="short"
              class="text-3xl font-black text-white tracking-tighter"
            >
              RM{{ formatShort(pool) }}
            </span>
            <span v-else key="full" class="text-xl font-black text-green-400">
              RM{{ pool.toLocaleString() }}
            </span>
          </transition>
        </div>
        <div
          class="w-8 h-1 bg-green-500 mt-2 rounded-full shadow-[0_0_8px_rgba(34,197,94,1)]"
          :class="{ 'animate-pulse': !isHovered }"
        ></div>
      </div>
    </div>

    <div class="flex-1 text-center md:text-left">
      <h1
        class="text-5xl font-black italic text-transparent bg-clip-text bg-gradient-to-r from-yellow-400 to-orange-500 tracking-tighter mb-2 uppercase"
      >
        4D Master
      </h1>

      <div
        class="flex flex-wrap items-center justify-center md:justify-start gap-4 mb-4"
      >
        <div
          class="px-4 py-1.5 bg-slate-800/80 rounded-full border border-slate-700 text-xs flex items-center gap-2 shadow-lg"
        >
          <span class="text-slate-500">Player:</span>
          <span class="text-yellow-400 font-black uppercase tracking-wider">{{
            username
          }}</span>
          <button
            @click="$emit('logout')"
            class="ml-1 p-1 hover:bg-slate-700 rounded-full text-slate-500 hover:text-red-400 transition-all cursor-pointer"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              width="14"
              height="14"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="3"
              stroke-linecap="round"
              stroke-linejoin="round"
            >
              <path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4" />
              <polyline points="16 17 21 12 16 7" />
              <line x1="21" y1="12" x2="9" y2="12" />
            </svg>
          </button>
        </div>
        <div
          class="px-4 py-1.5 bg-slate-800/80 rounded-full border border-slate-700 text-xs shadow-lg"
        >
          <span class="text-slate-500 font-bold uppercase tracking-tighter"
            >Credits:</span
          >
          <span class="text-green-400 font-black"
            >RM{{ balance.toLocaleString() }}</span
          >
        </div>
      </div>

      <div class="max-w-xs mx-auto md:mx-0">
        <div class="flex justify-between items-center mb-1.5 px-1">
          <span
            class="text-[9px] uppercase font-black text-slate-500 tracking-widest"
            >House Exposure</span
          >
          <span
            class="text-[9px] font-bold font-mono"
            :class="liability > pool ? 'text-red-500' : 'text-slate-400'"
          >
            {{ ((liability / pool) * 100).toFixed(1) }}%
          </span>
        </div>
        <div
          class="h-1.5 w-full bg-slate-800 rounded-full overflow-hidden border border-slate-700/50 shadow-inner"
        >
          <div
            class="h-full transition-all duration-700 ease-out"
            :class="[
              liability / pool > 0.8
                ? 'bg-red-500 shadow-[0_0_10px_rgba(239,68,68,0.4)]'
                : liability / pool > 0.5
                  ? 'bg-yellow-500 shadow-[0_0_10px_rgba(234,179,8,0.3)]'
                  : 'bg-blue-500',
            ]"
            :style="{ width: Math.min((liability / pool) * 100, 100) + '%' }"
          ></div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
defineProps(["pool", "username", "balance", "liability"]);
defineEmits(["logout"]);

const isHovered = ref(false);

const formatShort = (val) => {
  if (val >= 1000000) return (val / 1000000).toFixed(1) + "M";
  if (val >= 1000) return (val / 1000).toFixed(1) + "K";
  return val;
};
</script>

<style scoped>
.fade-slide-enter-active,
.fade-slide-leave-active {
  transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
}
.fade-slide-enter-from {
  opacity: 0;
  transform: translateY(10px);
}
.fade-slide-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>
