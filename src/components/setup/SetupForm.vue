<script setup lang="ts">
const props = defineProps<{ inventory: any }>()
const emit = defineEmits(['submit'])

const handleSubmit = () => {
  if (props.inventory.user.name && props.inventory.user.to && props.inventory.user.passcode.length === 4) {
    emit('submit')
  }
}
</script>

<template>
  <div class="max-w-[320px] mx-auto space-y-10 animate-in pb-12">
    <header class="text-center pt-8 mb-4">
      <p class="text-[8px] tracking-[0.5em] text-slate-300 mb-6 uppercase">Initialization</p>
      
      <div class="relative inline-block px-2">
        <h2 class="text-3xl text-slate-900 leading-tight -rotate-1 select-none" 
            style="font-family: 'Marck Script', cursive !important;">
          The Journey Begins
        </h2>
        <p class="text-[10px] tracking-[0.8em] text-slate-400 mt-3 uppercase opacity-60">
          旅の計画を始めよう
        </p>
        <div class="h-[1px] w-8 bg-slate-100 mx-auto mt-6"></div>
      </div>
    </header>

    <div class="space-y-10 px-2">
      <div class="group relative">
        <label class="text-[8px] uppercase tracking-[0.3em] text-slate-400 block mb-1">Identity</label>
        <input v-model="inventory.user.name" type="text" placeholder="Your Name" autocomplete="off"
               class="custom-input w-full bg-transparent border-b border-slate-200 py-2 outline-none focus:border-black transition-all text-base font-light placeholder:text-slate-200">
      </div>

      <div class="group relative">
        <label class="text-[8px] uppercase tracking-[0.3em] text-slate-400 block mb-1">Destination</label>
        <input v-model="inventory.user.to" type="text" placeholder="Where to go?" autocomplete="off"
               class="custom-input w-full bg-transparent border-b border-slate-200 py-2 outline-none focus:border-black transition-all text-base font-light placeholder:text-slate-200">
      </div>

      <div class="group relative">
  <label class="text-[8px] uppercase tracking-[0.3em] text-slate-400 block mb-1">Security Code</label>
  <input 
    v-model="inventory.user.passcode" 
    type="password" 
    maxlength="4" 
    inputmode="numeric"
    placeholder="••••" 
    autocomplete="new-password"
    class="custom-input w-full bg-transparent border-b border-slate-100 py-1 outline-none focus:border-slate-400 transition-all text-base tracking-[1.5em] placeholder:text-slate-100"
  >
</div>
    </div>

    <div class="pt-6">
      <button @click="handleSubmit" 
              class="w-full py-5 bg-slate-950 text-white text-[10px] font-bold tracking-[0.5em] uppercase hover:bg-black transition-all active:scale-[0.98] shadow-sm">
        Sign to Archive
      </button>
      <p class="text-center text-[7px] text-slate-300 mt-4 tracking-[0.2em]">TABULA CORE ENGINE // TERMINAL-01</p>
    </div>
  </div>
</template>

<style scoped>
/* オートコンプリートの青い背景を「白」で上書きして消し去る魔法 */
.custom-input:-webkit-autofill,
.custom-input:-webkit-autofill:hover, 
.custom-input:-webkit-autofill:focus {
  -webkit-text-fill-color: #0f172a;
  -webkit-box-shadow: 0 0 0px 1000px #ffffff inset !important;
  transition: background-color 5000s ease-in-out 0s;
}

.animate-in {
  animation: fadeIn 1s ease-out forwards;
}
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>