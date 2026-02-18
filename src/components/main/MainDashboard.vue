<script setup lang="ts">
import { ref, computed } from 'vue'
import TimelineView from './TimelineView.vue'

const emit = defineEmits(['logout'])

const targetBudget = ref(350000)
const currentView = ref<'items' | 'notes'>('items')

const essentialKit = ref([
  { id: 1, room: 'Kitchen', name: '冷蔵庫 (150L以上)', url: '', price: null },
  { id: 2, room: 'Kitchen', name: '電子レンジ', url: '', price: null },
  { id: 3, room: 'Kitchen', name: '電気ケトル', url: '', price: null },
  { id: 4, room: 'Sanitary', name: '全自動洗濯機', url: '', price: null },
  { id: 5, room: 'Sanitary', name: 'ドライヤー', url: '', price: null },
  { id: 6, room: 'Sanitary', name: 'コードレス掃除機', url: '', price: null },
  { id: 7, room: 'Living', name: 'マットレス / 寝具一式', url: '', price: null },
  { id: 8, room: 'Living', name: 'ワークデスク & チェア', url: '', price: null },
  { id: 9, room: 'Living', name: 'カーテン (遮光)', url: '', price: null },
  { id: 10, room: 'Infra', name: 'Wi-Fiルーター', url: '', price: null },
  { id: 11, room: 'Infra', name: '電源タップ (延長コード)', url: '', price: null },
  { id: 12, room: 'Infra', name: 'シーリングライト', url: '', price: null },
])

const projectNotes = ref([
  { id: 1, content: 'ペット可物件の条件を再確認する', date: '2026-02-18' },
])

const totalBudget = computed(() => {
  return essentialKit.value.reduce((sum, item) => sum + (Number(item.price) || 0), 0)
})
const remaining = computed(() => targetBudget.value - totalBudget.value)
const isOver = computed(() => remaining.value < 0)
const progress = computed(() => Math.min((totalBudget.value / targetBudget.value) * 100, 100))

const isNoteModal = ref(false)
const newNote = ref('')

const addNote = () => {
  if (!newNote.value) return
  projectNotes.value.unshift({
    id: Date.now(),
    content: newNote.value,
    date: new Date().toISOString().slice(0, 10)
  })
  newNote.value = ''
  isNoteModal.value = false
}
</script>

<template>
  <div class="fixed inset-0 flex flex-col bg-[#F8FAFC] font-sans text-slate-900 z-50">
    
    <header class="flex-none bg-white border-b border-slate-100 px-8 pt-12 pb-8">
      <div class="text-center mb-8">
        <p class="text-[10px] font-bold text-slate-400 uppercase tracking-[0.4em] mb-2">REMAINING</p>
        <p class="text-[36px] font-light leading-none tracking-tight text-slate-900">
          <span class="text-[24px] mr-1">¥</span>{{ Math.abs(remaining).toLocaleString() }}
        </p>
      </div>
      
      <div class="relative h-1 bg-slate-100 rounded-full overflow-hidden mb-6">
        <div class="h-full transition-all duration-700" 
          :style="{ width: progress + '%' }" 
          :class="isOver ? 'bg-red-500' : 'bg-slate-900'"></div>
      </div>

      <div class="flex justify-between items-end">
        <div>
          <h1 class="text-[10px] font-bold text-slate-400 uppercase tracking-widest mb-1">TARGET BUDGET</h1>
          <div class="flex items-center text-slate-900">
            <span class="text-xs mr-1 font-medium">¥</span>
            <input type="number" v-model="targetBudget" 
              class="bg-transparent border-b border-slate-100 w-28 outline-none focus:border-slate-400 transition-colors text-[18px] font-light tracking-wide">
          </div>
        </div>
        <div class="text-right">
          <span class="text-[11px] font-medium text-slate-500 tracking-wider">{{ progress.toFixed(1) }}%</span>
        </div>
      </div>
    </header>

    <main class="flex-1 overflow-y-auto no-scrollbar">
      <div class="w-full pt-8 pb-32 px-8">
        <template v-if="currentView === 'items'">
          <TimelineView :items="essentialKit" />
        </template>

        <template v-else>
          <div class="space-y-4">
            <div v-for="note in projectNotes" :key="note.id" class="bg-white border border-slate-50 rounded-[1.5rem] p-6 shadow-sm">
              <p class="text-[14px] text-slate-600 leading-relaxed mb-3">{{ note.content }}</p>
              <span class="text-[10px] font-medium text-slate-300 uppercase tracking-widest">{{ note.date }}</span>
            </div>
            <button @click="isNoteModal = true" class="w-full border-2 border-dashed border-slate-100 rounded-[1.5rem] py-10 flex flex-col items-center justify-center text-slate-300">
              <i class="ri-edit-line text-xl mb-1"></i>
              <span class="text-[10px] font-bold uppercase tracking-widest">New Note</span>
            </button>
          </div>
        </template>
      </div>
    </main>

    <nav class="fixed bottom-0 left-0 right-0 bg-white border-t border-slate-50 px-8 pb-6 pt-3 z-[60]">
      <div class="flex justify-between items-center w-full max-w-lg mx-auto">
        <button @click="currentView = 'items'" class="flex-1 flex flex-col items-center gap-0.5">
          <i class="ri-archive-line text-[20px]" :class="currentView === 'items' ? 'text-slate-900' : 'text-slate-200'"></i>
          <span class="text-[9px] font-bold tracking-tighter uppercase" :class="currentView === 'items' ? 'text-slate-900' : 'text-slate-200'">Inventory</span>
        </button>
        <button @click="currentView = 'notes'" class="flex-1 flex flex-col items-center gap-0.5">
          <i class="ri-sticky-note-line text-[20px]" :class="currentView === 'notes' ? 'text-slate-900' : 'text-slate-200'"></i>
          <span class="text-[9px] font-bold tracking-tighter uppercase" :class="currentView === 'notes' ? 'text-slate-900' : 'text-slate-200'">Notes</span>
        </button>
        <button @click="emit('logout')" class="flex-1 flex flex-col items-center gap-0.5 text-slate-200 active:text-red-400">
          <i class="ri-logout-circle-line text-[20px]"></i>
          <span class="text-[9px] font-bold tracking-tighter uppercase">Exit</span>
        </button>
      </div>
    </nav>

    <div v-if="isNoteModal" class="fixed inset-0 bg-black/20 flex items-center justify-center z-[100]">
      <div class="bg-white w-[90%] max-w-md rounded-2xl p-6 shadow-xl">
        <h2 class="text-sm font-bold mb-4">New Note</h2>
        <textarea v-model="newNote" rows="4" class="w-full border border-slate-200 rounded-lg p-3 outline-none focus:border-slate-900" placeholder="メモを入力" />
        <div class="flex justify-end gap-3 mt-4">
          <button @click="isNoteModal = false" class="text-slate-400 text-sm">Cancel</button>
          <button @click="addNote" class="bg-slate-900 text-white text-sm px-4 py-2 rounded-lg">Save</button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.no-scrollbar::-webkit-scrollbar { display: none; }
</style>