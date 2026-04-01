<template>
  <div
    class="fixed inset-0 bg-slate-950/90 backdrop-blur-md flex items-center justify-center z-50 p-4"
  >
    <div
      class="bg-slate-900 border border-slate-800 p-8 rounded-3xl w-full max-w-sm shadow-2xl"
    >
      <div
        class="w-16 h-16 bg-yellow-500 rounded-full mx-auto mb-6 flex items-center justify-center shadow-lg shadow-yellow-500/20"
      >
        <span class="text-slate-900 text-2xl font-black italic">4D</span>
      </div>

      <h2 class="text-2xl font-black text-center mb-2 tracking-tight uppercase">
        {{ isSignUp ? "Create Account" : "Member Login" }}
      </h2>
      <p class="text-slate-500 text-sm text-center mb-8">
        {{
          isSignUp
            ? "Join the pool and start winning"
            : "Enter your credentials to start betting"
        }}
      </p>

      <div class="space-y-4">
        <input
          v-model="form.username"
          type="text"
          placeholder="Username"
          class="w-full bg-slate-800 border-none p-4 rounded-xl focus:ring-2 ring-yellow-500 outline-none transition"
        />
        <input
          v-model="form.password"
          type="password"
          placeholder="Password"
          class="w-full bg-slate-800 border-none p-4 rounded-xl focus:ring-2 ring-yellow-500 outline-none transition"
        />
        <button
          @click="handleSubmit"
          class="w-full bg-yellow-500 hover:bg-yellow-400 text-slate-900 py-4 rounded-xl font-black uppercase tracking-widest transition-all shadow-lg shadow-yellow-500/20"
        >
          {{ isSignUp ? "Sign Up" : "Login" }}
        </button>
      </div>

      <p v-if="error" class="text-red-400 text-xs mt-4 text-center font-medium">
        {{ error }}
      </p>

      <div class="mt-6 text-center">
        <button
          @click="
            isSignUp = !isSignUp;
            error = '';
          "
          class="text-slate-400 text-xs hover:text-yellow-500 transition underline"
        >
          {{
            isSignUp
              ? "Already have an account? Login"
              : "Don’t have an account? Sign Up"
          }}
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from "vue";

const emit = defineEmits(["login-success"]);
const isSignUp = ref(false);
const error = ref("");
const form = reactive({ username: "", password: "" });

const USER_DB = [{ user: "admin", pass: "admin88", balance: 10000 }];

const handleSubmit = () => {
  error.value = "";
  const savedUsers = JSON.parse(
    localStorage.getItem("toto_registered_users") || "[]",
  );
  const allUsers = [...USER_DB, ...savedUsers];

  if (isSignUp.value) {
    if (allUsers.some((u) => u.user === form.username)) {
      error.value = "Username taken!";
      return;
    }
    const newUser = { user: form.username, pass: form.password, balance: 1000 };
    savedUsers.push(newUser);
    localStorage.setItem("toto_registered_users", JSON.stringify(savedUsers));
    alert("Signed up! Now please login.");
    isSignUp.value = false;
  } else {
    const found = allUsers.find(
      (u) => u.user === form.username && u.pass === form.password,
    );
    if (found) emit("login-success", found);
    else error.value = "Invalid credentials!";
  }
};
</script>
