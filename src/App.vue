<template>
  <div
    class="min-h-screen bg-[#0f172a] text-slate-200 p-4 md:p-8 font-sans selection:bg-yellow-500/30"
  >
    <AuthOverlay v-if="!isLoggedIn" @login-success="onLogin" />

    <div v-else class="max-w-6xl mx-auto">
      <PrizePool
        :pool="pool"
        :username="username"
        :balance="balance"
        :liability="totalLiability"
        @logout="handleLogout"
      />

      <transition name="board-fade">
        <ResultDashboard
          v-if="showResultsBoard"
          :top3="results.top3"
          :specials="results.specials"
          :consolations="results.consolations"
          @close="showResultsBoard = false"
        />
      </transition>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
        <div class="lg:col-span-4">
          <TicketForm
            :balance="balance"
            :pool="pool"
            :activeTickets="tickets"
            :currentLiability="totalLiability"
            @purchase="addTicket"
          />
        </div>

        <div class="lg:col-span-8">
          <div
            class="bg-slate-800/30 p-8 rounded-[2rem] border border-slate-700/50"
          >
            <div class="flex justify-between items-center mb-8">
              <h3 class="text-xl font-black tracking-tight uppercase">
                Active Tickets
              </h3>
              <button
                @click="draw"
                class="bg-red-600 hover:bg-red-500 text-white px-6 py-2 rounded-xl font-black text-xs uppercase transition-all shadow-lg shadow-red-500/20 active:scale-95"
              >
                Check Result
              </button>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div
                v-for="(t, i) in tickets"
                :key="i"
                :class="[
                  'p-6 rounded-2xl border-2 transition-all relative overflow-hidden',
                  t.won
                    ? 'bg-green-500/10 border-green-500 scale-105 shadow-xl'
                    : 'bg-slate-900 border-slate-800 shadow-lg',
                ]"
              >
                <div
                  class="absolute top-0 right-0 px-3 py-1 text-[8px] font-black tracking-widest uppercase rounded-bl-lg"
                  :class="
                    t.type === 'BIG'
                      ? 'bg-blue-600 text-white'
                      : 'bg-orange-500 text-white'
                  "
                >
                  {{ t.type }}
                </div>

                <div class="flex flex-col mb-4">
                  <span
                    class="text-4xl font-black tracking-tighter text-white font-mono"
                    >{{ t.number }}</span
                  >
                  <span
                    class="text-[10px] text-slate-500 font-bold uppercase tracking-widest mt-1"
                  >
                    QTY: {{ t.qty }} TICKETS
                  </span>
                </div>

                <div
                  class="flex justify-between items-center border-t border-slate-800 pt-4"
                >
                  <div>
                    <p class="text-[9px] text-slate-500 uppercase font-bold">
                      Payout Multiplier
                    </p>
                    <p class="text-sm font-black text-yellow-500">
                      x{{
                        (t.qty * (t.type === "BIG" ? 10 : 1)).toLocaleString()
                      }}
                    </p>
                  </div>
                  <div class="text-right">
                    <p class="text-[9px] text-slate-500 uppercase font-bold">
                      Potential 1st Prize
                    </p>
                    <p class="text-sm font-black text-green-400">
                      RM
                      {{
                        (
                          t.qty *
                          (t.type === "BIG" ? 10 : 1) *
                          5000
                        ).toLocaleString()
                      }}
                    </p>
                  </div>
                </div>

                <div
                  v-if="t.won"
                  class="absolute inset-0 bg-green-500/20 backdrop-blur-[2px] flex items-center justify-center"
                >
                  <div
                    class="bg-green-500 text-slate-900 px-4 py-1 rounded-full font-black text-xs rotate-[-5deg] shadow-lg"
                  >
                    WINNER! +RM {{ t.finalWin.toLocaleString() }}
                  </div>
                </div>
              </div>
            </div>

            <div
              v-if="tickets.length === 0"
              class="py-20 text-center text-slate-600 italic border-2 border-dashed border-slate-800 rounded-3xl"
            >
              No active bets. Let's hit that pool!
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted, watch, computed } from "vue";
import AuthOverlay from "./components/AuthOverlay.vue";
import PrizePool from "./components/PrizePool.vue";
import TicketForm from "./components/TicketForm.vue";
import ResultDashboard from "./components/ResultDashboard.vue";

const BASE_PRIZES = {
  first: 5000,
  second: 2000,
  third: 1000,
  special: 200,
  consolation: 20,
};

const pool = ref(10000000);
const tickets = ref([]);
const balance = ref(100000);
const isLoggedIn = ref(false);
const username = ref("");
const showResultsBoard = ref(false);

const results = reactive({
  top3: { first: "", second: "", third: "" },
  specials: Array(10).fill("----"),
  consolations: Array(10).fill("----"),
});

const onLogin = (userData) => {
  username.value = userData.user;
  balance.value = userData.balance || 100000;
  isLoggedIn.value = true;
};

const addTicket = (data) => {
  if (showResultsBoard.value) showResultsBoard.value = false;
  tickets.value.unshift({ ...data, won: false, finalWin: 0 });
  const totalCost = data.amount * data.qty;
  pool.value += totalCost;
  balance.value -= totalCost;
};

const generate4D = () => Math.floor(1000 + Math.random() * 9000).toString();

const draw = () => {
  if (showResultsBoard.value) showResultsBoard.value = false;

  results.top3.first = generate4D();
  results.top3.second = generate4D();
  results.top3.third = generate4D();
  results.specials = Array.from({ length: 10 }, () => generate4D());
  results.consolations = Array.from({ length: 10 }, () => generate4D());

  const allWinning = [
    results.top3.first,
    results.top3.second,
    results.top3.third,
    ...results.specials,
    ...results.consolations,
  ];

  tickets.value.forEach((t) => {
    if (t.won) return;

    let baseWin = 0;
    const betMultiplier = t.qty * (t.type === "BIG" ? 10 : 1);

    if (t.number === results.top3.first) baseWin = BASE_PRIZES.first;
    else if (t.number === results.top3.second) baseWin = BASE_PRIZES.second;
    else if (t.number === results.top3.third) baseWin = BASE_PRIZES.third;
    else if (t.type === "BIG") {
      if (results.specials.includes(t.number)) baseWin = BASE_PRIZES.special;
      else if (results.consolations.includes(t.number))
        baseWin = BASE_PRIZES.consolation;
    }

    if (baseWin > 0) {
      const totalPayout = baseWin * betMultiplier;
      pool.value -= totalPayout;
      balance.value += totalPayout;
      t.won = true;
      t.finalWin = totalPayout;
    }
  });

  showResultsBoard.value = true;
};

const totalLiability = computed(() => {
  return tickets.value.reduce((acc, t) => {
    const multiplier = t.qty * (t.type === "BIG" ? 10 : 1);
    return acc + multiplier * 5000;
  }, 0);
});

const handleLogout = () => {
  if (confirm("Are you sure you want to log out?")) {
    isLoggedIn.value = false;
    showResultsBoard.value = false;
    username.value = "";
    const saved = JSON.parse(localStorage.getItem("toto_10M_save") || "{}");
    saved.username = "";
    localStorage.setItem("toto_10M_save", JSON.stringify(saved));
  }
};

onMounted(() => {
  const saved = localStorage.getItem("toto_10M_save");
  if (saved) {
    const d = JSON.parse(saved);
    pool.value = d.pool !== undefined ? d.pool : 10000000;
    tickets.value = d.tickets;
    username.value = d.username;
    balance.value = d.balance;
    if (d.username) isLoggedIn.value = true;
  }
});

watch(
  [pool, tickets, username, balance],
  () => {
    localStorage.setItem(
      "toto_10M_save",
      JSON.stringify({
        pool: pool.value,
        tickets: tickets.value,
        username: username.value,
        balance: balance.value,
      }),
    );
  },
  { deep: true },
);
</script>

<style scoped>
.board-fade-enter-active,
.board-fade-leave-active {
  transition: all 0.3s ease;
}
.board-fade-enter-from,
.board-fade-leave-to {
  opacity: 0;
  transform: translateY(-20px);
}
</style>
