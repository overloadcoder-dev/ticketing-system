<template>
  <div
    class="bg-slate-800/50 backdrop-blur-sm p-8 rounded-[2rem] border border-slate-700/50 shadow-xl relative"
  >
    <button
      @click="showInfo = !showInfo"
      class="absolute top-6 right-6 w-6 h-6 rounded-full border border-slate-600 flex items-center justify-center text-slate-500 hover:text-yellow-400 hover:border-yellow-400 transition-all font-serif italic text-sm cursor-pointer"
    >
      !
    </button>

    <div
      v-if="showInfo"
      class="absolute inset-0 z-20 bg-slate-900/95 p-8 rounded-[2rem] flex flex-col justify-center"
    >
      <h4
        class="font-black text-yellow-500 mb-4 uppercase italic tracking-wider"
      >
        Payout Rules
      </h4>
      <ul class="text-xs space-y-3 text-slate-300 font-mono">
        <li class="flex justify-between">
          <span>BIG (RM 2)</span>
          <span class="text-green-400 font-bold">WIN x10</span>
        </li>
        <li class="flex justify-between">
          <span>SMALL (RM 1)</span>
          <span class="text-green-400 font-bold">WIN x1</span>
        </li>
        <li class="pt-4 text-[10px] text-slate-500 italic leading-relaxed">
          * Liability capped at First Prize potential.
        </li>
      </ul>
      <button
        @click="showInfo = false"
        class="mt-8 text-slate-500 underline text-xs cursor-pointer"
      >
        Close
      </button>
    </div>

    <h3 class="text-xl font-black mb-8 tracking-tight uppercase italic">
      Place Your Bet
    </h3>

    <div class="space-y-6">
      <div class="flex justify-between gap-2">
        <input
          v-for="i in 4"
          :key="i"
          :id="'n' + i"
          v-model="numArray[i - 1]"
          type="text"
          inputmode="numeric"
          maxlength="1"
          @input="enforceNumeric($event, i)"
          @keydown.backspace="handleBack($event, i)"
          class="w-14 h-20 bg-slate-900 border-2 border-slate-700 rounded-2xl text-4xl font-black text-center text-yellow-400 outline-none focus:border-yellow-500 shadow-inner"
        />
      </div>

      <div class="flex gap-2 p-1 bg-slate-900 rounded-2xl">
        <button
          v-for="opt in ['BIG', 'SMALL']"
          :key="opt"
          @click="betType = opt"
          :class="[
            'flex-1 py-3 rounded-xl font-black text-xs transition-all cursor-pointer',
            betType === opt
              ? 'bg-slate-700 text-yellow-400 shadow-lg'
              : 'text-slate-500',
          ]"
        >
          {{ opt }} {{ opt === "BIG" ? "(RM2)" : "(RM1)" }}
        </button>
      </div>

      <div class="space-y-2">
        <div class="flex justify-between items-center px-1">
          <label
            class="text-[10px] uppercase tracking-widest text-slate-500 font-bold"
            >Ticket Quantity</label
          >
          <span class="text-xs text-slate-400 font-mono font-bold"
            >Cost: RM {{ (betType === "BIG" ? 2 : 1) * qty }}</span
          >
        </div>
        <div
          class="flex items-center justify-between bg-slate-900 rounded-2xl border border-slate-700 p-2"
        >
          <button
            @click="qty > 1 ? qty-- : null"
            class="w-12 h-12 flex items-center justify-center bg-slate-800 hover:bg-slate-700 rounded-xl text-2xl font-bold transition-colors cursor-pointer"
          >
            -
          </button>
          <input
            v-model.number="qty"
            type="number"
            class="bg-transparent text-center text-2xl font-black text-white outline-none w-20"
          />
          <button
            @click="qty++"
            class="w-12 h-12 flex items-center justify-center bg-slate-800 hover:bg-slate-700 rounded-xl text-2xl font-bold transition-colors cursor-pointer"
          >
            +
          </button>
        </div>
      </div>

      <div class="bg-slate-900/50 p-4 rounded-2xl border border-slate-700/30">
        <div class="flex justify-between items-center mb-2">
          <span class="text-[9px] uppercase font-black text-slate-500"
            >Remaining House Capacity</span
          >
          <span class="text-xs font-black text-slate-300"
            >RM {{ (pool - currentLiability).toLocaleString() }}</span
          >
        </div>
        <div
          class="pt-2 border-t border-slate-800 flex justify-between items-center"
        >
          <span class="text-[9px] uppercase font-black text-yellow-600"
            >This Bet Risk</span
          >
          <span class="text-[10px] font-black text-yellow-500"
            >+RM
            {{
              (qty * (betType === "BIG" ? 10 : 1) * 5000).toLocaleString()
            }}</span
          >
        </div>
      </div>

      <button
        @click="handleBuy"
        class="w-full bg-yellow-500 hover:bg-yellow-400 text-slate-900 py-4 rounded-xl font-black uppercase tracking-widest transition-all shadow-lg shadow-yellow-500/20 active:scale-95 cursor-pointer"
      >
        Buy Tickets
      </button>

      <div class="h-4">
        <p
          v-if="error"
          class="text-red-400 text-[10px] text-center font-bold uppercase tracking-tighter animate-pulse"
        >
          {{ error }}
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
const props = defineProps([
  "balance",
  "pool",
  "activeTickets",
  "currentLiability",
]);
const emit = defineEmits(["purchase"]);

const numArray = ref(["", "", "", ""]);
const betType = ref("BIG");
const qty = ref(1);
const showInfo = ref(false);
const error = ref("");

const enforceNumeric = (e, i) => {
  const val = e.target.value.replace(/\D/g, "");
  numArray.value[i - 1] = val;
  if (val && i < 4) {
    const nextInput = document.getElementById(`n${i + 1}`);
    if (nextInput) nextInput.focus();
  }
};

const handleBack = (e, i) => {
  if (e.key === "Backspace" && !numArray.value[i - 1] && i > 1) {
    const prevInput = document.getElementById(`n${i - 1}`);
    if (prevInput) prevInput.focus();
  }
};

const handleBuy = () => {
  error.value = "";
  const num = numArray.value.join("");
  const pricePerTicket = betType.value === "BIG" ? 2 : 1;
  const totalCost = pricePerTicket * qty.value;

  const newMultiplier = qty.value * (betType.value === "BIG" ? 10 : 1);
  const newPotentialWin = 5000 * newMultiplier;

  if (num.length < 4) {
    error.value = "Enter 4 digits!";
    return;
  }
  if (props.balance < totalCost) {
    error.value = "Insufficient Balance!";
    return;
  }

  const totalFutureLiability = props.currentLiability + newPotentialWin;

  if (totalFutureLiability > props.pool) {
    const gap = totalFutureLiability - props.pool;
    error.value = `RISK LIMIT! Over pool by RM ${gap.toLocaleString()}.`;
    return;
  }

  emit("purchase", {
    number: num,
    amount: pricePerTicket,
    qty: qty.value,
    type: betType.value,
  });
  numArray.value = ["", "", "", ""];
  qty.value = 1;
};
</script>
