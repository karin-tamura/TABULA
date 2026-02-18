<script setup lang="ts">
import { ref, computed } from 'vue'

interface InventoryItem {
  id: number; room: string; name: string; url: string; price: number | null;
}
const props = defineProps<{ items: InventoryItem[] }>()

const activeRoom = ref('Kitchen')
const rooms = ref(['Kitchen', 'Sanitary', 'Living', 'Infra'])

const filteredItems = computed(() => props.items.filter(i => i.room === activeRoom.value))

// --- 追加機能 ---
const isAdding = ref(false)
const newItemName = ref('')

const startAdd = () => {
  isAdding.value = true
  newItemName.value = ''
}

const submitAdd = () => {
  if (newItemName.value.trim()) {
    // eslint-disable-next-line vue/no-mutating-props
    props.items.push({ 
      id: Date.now(), 
      room: activeRoom.value, 
      name: newItemName.value, 
      url: '', 
      price: null 
    })
    cancelAdd()
  }
}

const cancelAdd = () => {
  isAdding.value = false
  newItemName.value = ''
}

const removeItem = (id: number) => {
  if (window.confirm('この項目を削除してもよろしいですか？')) {
    const index = props.items.findIndex(item => item.id === id)
    if (index !== -1) {
      // eslint-disable-next-line vue/no-mutating-props
      props.items.splice(index, 1)
    }
  }
}

const vFocus = {
  mounted: (el: HTMLElement) => el.focus()
}

// モーダル用
const isNoteModal = ref(false)
const newNote = ref('')
const addNote = () => {
  isNoteModal.value = false
  newNote.value = ''
}
</script>

<template>
  <div class="space-y-8">
    <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-2">
      <div class="flex gap-1 p-1 bg-slate-200/50 rounded-2xl border border-slate-100 shadow-inner shrink-0">
        <button v-for="room in rooms" :key="room" @click="activeRoom = room; cancelAdd()"
          class="px-6 py-3 text-[10px] tracking-widest uppercase rounded-xl font-bold transition-all"
          :class="activeRoom === room ? 'bg-white text-slate-950 shadow-sm' : 'text-slate-400'">
          {{ room }}
        </button>
      </div>
    </div>

    <div class="space-y-6">
      <div v-for="item in filteredItems" :key="item.id" class="relative bg-white border border-slate-100 rounded-[2rem] p-8 shadow-sm">
        <div class="flex justify-between items-start mb-6">
          <h3 class="text-[16px] font-black text-slate-900 tracking-tight">{{ item.name }}</h3>
          <button @click="removeItem(item.id)" class="w-8 h-8 flex items-center justify-center text-slate-300 hover:text-red-400 transition-colors">
            <i class="ri-delete-bin-line text-lg"></i>
          </button>
        </div>
        <div class="space-y-5">
          <div class="space-y-1.5">
            <label class="text-[10px] text-slate-400 font-bold ml-1 uppercase tracking-widest">URL</label>
            <input v-model="item.url" placeholder="https://..." class="w-full bg-slate-50 border border-slate-100 rounded-2xl px-5 py-4 text-[12px] outline-none">
          </div>
          <div class="space-y-1.5">
            <label class="text-[10px] text-slate-400 font-bold ml-1 uppercase tracking-widest">Price</label>
            <input type="number" v-model="item.price" placeholder="0" class="w-full bg-slate-50 border border-slate-100 rounded-2xl px-5 py-4 text-[14px] font-mono font-bold outline-none">
          </div>
        </div>
      </div>

      <div v-if="isAdding" class="bg-white border border-slate-100 rounded-[2rem] p-10 shadow-sm">
        <h3 class="text-[10px] font-bold text-slate-400 uppercase tracking-widest mb-10 text-center">Adding to {{ activeRoom }}</h3>
        
        <div class="mb-12">
          <input 
            v-model="newItemName"
            v-focus
            @keyup.enter="submitAdd"
            @keyup.esc="cancelAdd"
            placeholder="アイテム名を入力（例：ドラム式洗濯機）"
            class="w-full text-sm font-medium text-slate-900 outline-none pb-3 border-b border-slate-900 bg-transparent"
          />
        </div>

        <div class="flex justify-end gap-3">
          <button @click="cancelAdd" class="text-slate-400 text-sm">
            Cancel
          </button>
          <button @click="submitAdd" class="bg-slate-900 text-white text-sm px-4 py-2 rounded-lg">
            Add
          </button>
        </div>
      </div>

      <button v-else @click="startAdd" class="w-full border-2 border-dashed border-slate-200 rounded-[2.5rem] py-10 flex flex-col items-center justify-center text-slate-300 hover:text-slate-400 transition-all">
        <i class="ri-add-line text-2xl mb-1"></i>
        <span class="text-[10px] font-bold uppercase tracking-[0.2em]">新しい項目を {{ activeRoom }} に追加</span>
      </button>
    </div>

    <div v-if="isNoteModal" class="fixed inset-0 bg-black/20 flex items-center justify-center z-[100]">
      <div class="bg-white w-[90%] max-w-md rounded-2xl p-6">
        <h2 class="text-sm font-bold mb-4">New Note</h2>
        <textarea
          v-model="newNote"
          rows="4"
          class="w-full border border-slate-200 rounded-lg p-3 outline-none focus:border-slate-900"
          placeholder="メモを入力"
        />
        <div class="flex justify-end gap-3 mt-4">
          <button @click="isNoteModal = false" class="text-slate-400 text-sm">
            Cancel
          </button>
          <button @click="addNote" class="bg-slate-900 text-white text-sm px-4 py-2 rounded-lg">
            Save
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.no-scrollbar::-webkit-scrollbar { display: none; }
</style>