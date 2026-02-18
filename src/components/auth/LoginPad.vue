<script setup lang="ts">
import { ref } from 'vue'

const props = defineProps<{ 
  correctPasscode: string 
}>()

const emit = defineEmits<{
  (e: 'success'): void
}>()

const input = ref('')
const error = ref(false)

const addDigit = (num: number) => {
  if (input.value.length < 4 && !error.value) {
    input.value += num.toString()
    
    if (input.value.length === 4) {
      if (input.value === props.correctPasscode) {
        emit('success')
      } else {
        error.value = true
        setTimeout(() => {
          input.value = ''
          error.value = false
        }, 600)
      }
    }
  }
}

const backspace = () => {
  input.value = input.value.slice(0, -1)
}
</script>

<template>
  <div class="max-w-[320px] mx-auto min-h-screen flex flex-col justify-center animate-in pb-12">
    
    <header class="text-center mb-16">
      <div class="relative inline-block px-4">
        <h2 class="text-3xl text-slate-900 leading-tight -rotate-1 select-none tracking-tighter" 
            style="font-family: 'Marck Script', cursive !important;">
          Unlock the Journal
        </h2>
        
        <p class="text-[9px] tracking-[0.8em] text-slate-400 mt-3 uppercase opacity-60 ml-[0.8em]">
          パスワードを入力
        </p>

        <div class="h-[1px] w-8 bg-slate-100 mx-auto mt-8"></div>
      </div>
    </header>

    <div class="space-y-12">
      <div class="flex justify-center gap-10 py-4">
        <div v-for="i in 4" :key="i" 
          class="w-3 h-3 rounded-full border-2 transition-all duration-500"
          :class="[
            input.length >= i ? 'bg-slate-900 border-slate-900 scale-110' : 'border-slate-100',
            error ? 'bg-red-400 border-red-400 animate-shake' : ''
          ]"
        ></div>
      </div>

      <div class="grid grid-cols-3 gap-y-10 gap-x-6 place-items-center px-4">
        <button 
          v-for="n in [1, 2, 3, 4, 5, 6, 7, 8, 9]" :key="n"
          @click="addDigit(n)"
          class="h-16 w-16 flex items-center justify-center text-2xl font-extralight text-slate-400 hover:text-slate-900 transition-all active:scale-75"
        >
          {{ n }}
        </button>
        
        <div class="h-16 w-16 flex items-center justify-center">
          <div class="w-[1px] h-4 bg-slate-50"></div>
        </div>
        
        <button @click="addDigit(0)" class="h-16 w-16 flex items-center justify-center text-2xl font-extralight text-slate-400 hover:text-slate-900 transition-all active:scale-75">
          0
        </button>
        
        <button @click="backspace" class="h-16 w-16 flex items-center justify-center text-xl text-slate-300 hover:text-red-400 transition-colors active:scale-75">
          <span class="font-light">✕</span>
        </button>
      </div>
    </div>

    <div class="mt-16 text-center">
      <p class="text-[7px] text-slate-200 tracking-[0.2em] uppercase">Tabula Core Engine // Auth-02</p>
    </div>
  </div>
</template>

<style scoped>
.animate-in {
  animation: fadeIn 0.8s ease-out forwards;
}
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-shake {
  animation: shake 0.4s ease-in-out;
}
@keyframes shake {
  0%, 100% { transform: translateX(0); }
  25% { transform: translateX(4px); }
  75% { transform: translateX(-4px); }
}
</style>