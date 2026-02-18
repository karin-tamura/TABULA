<script setup lang="ts">
defineProps<{ inventory: any }>()
// 明示的に emit を宣言
const emit = defineEmits(['exit'])

const triggerExit = () => {
  console.log('Ticket: Exit triggered') // ブラウザのコンソールで確認用
  emit('exit')
}
</script>

<template>
  <div class="relative z-10 max-w-sm mx-auto bg-white border border-slate-200 p-8 shadow-2xl space-y-8 animate-in zoom-in duration-1000">
    <div class="border-b border-slate-100 pb-6 text-center">
      <p class="text-[9px] tracking-[0.5em] uppercase text-slate-400 mb-2">Approved</p>
      <h2 class="text-2xl font-bold tracking-widest text-slate-900">TABULA TICKET</h2>
    </div>

    <div class="space-y-4">
      <div v-for="(val, label) in { Name: inventory.user.name, Destination: inventory.user.to }" :key="label">
        <p class="text-[8px] uppercase tracking-widest text-slate-400">{{ label }}</p>
        <p class="text-sm font-medium">{{ val }}</p>
      </div>
    </div>

    <div class="bg-slate-50 p-4 space-y-2">
      <p class="text-[8px] uppercase tracking-widest text-slate-400">Selected Equipment</p>
      <div v-for="item in inventory.items" :key="item.id" class="flex justify-between text-[10px]">
        <span>{{ item.name }}</span>
        <span class="font-mono">¥{{ item.price.toLocaleString() }}</span>
      </div>
    </div>

    <div class="pt-4 text-center">
      <div class="inline-block p-2 border border-slate-900">
        <div class="w-24 h-24 bg-slate-900 flex items-center justify-center text-white text-[8px] text-center leading-tight">
          SCAN TO<br>PROJECT
        </div>
      </div>
      <p class="mt-6 text-[8px] text-slate-400 italic">This is a digital record of your creation.</p>
      
      <div class="mt-10 pt-6 border-t border-slate-100">
        <button 
          @click.stop="triggerExit" 
          type="button"
          class="cursor-pointer block w-full py-4 text-[10px] uppercase tracking-[0.3em] text-slate-400 hover:text-red-500 transition-all active:scale-95"
        >
          — EXIT TO LOGIN —
        </button>
      </div>
    </div>
  </div>
</template>