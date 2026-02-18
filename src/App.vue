<script setup lang="ts">
import { ref, reactive } from 'vue'
// インポートパスをディレクトリ構造に合わせて修正
import SetupForm from './components/setup/SetupForm.vue'
import LoginPad from './components/auth/LoginPad.vue'
import MainDashboard from './components/main/MainDashboard.vue'
import DigitalTicket from './components/output/DigitalTicket.vue'

// --- フェーズ管理 ---
// 最初は必ず 'setup' から始まるように設定します
type Phase = 'setup' | 'login' | 'main' | 'output'
const currentPhase = ref<Phase>('setup') 

// --- 統合データ管理 ---
const inventory = reactive({
  user: { name: '', from: '五島', to: '', passcode: '' }, // 最初は空の状態
  targetBudget: 500000,
  items: [
    { id: 1, room: 'Kitchen', name: '冷蔵庫 (150L以上)', url: '', price: null },
    { id: 4, room: 'Sanitary', name: '全自動洗濯機', url: '', price: null },
    { id: 7, room: 'Living', name: 'マットレス / 寝具一式', url: '', price: null },
  ],
  notes: [
    { id: 1, content: 'ペット可物件の条件を再確認する', date: '2026-02-18' },
  ]
})

// --- 遷移ロジック ---
const goToPhase = (phase: Phase) => {
  currentPhase.value = phase
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const handleExit = () => {
  // Exitが押されたらログイン画面へ戻す
  goToPhase('login')
}
</script>

<template>
  <div class="min-h-screen bg-[#FDFDFD] text-[#1A1A1A] antialiased">
    <main class="max-w-3xl mx-auto px-6 py-12">
      <transition name="fade-slide" mode="out-in">
        <div :key="currentPhase">
          
          <SetupForm 
            v-if="currentPhase === 'setup'" 
            :inventory="inventory" 
            @submit="goToPhase('login')" 
          />

          <LoginPad 
            v-else-if="currentPhase === 'login'" 
            :correct-passcode="inventory.user.passcode" 
            @success="goToPhase('main')" 
          />

          <MainDashboard 
            v-else-if="currentPhase === 'main'" 
            :inventory="inventory" 
            @finish="goToPhase('output')" 
            @logout="handleExit" 
          />

          <DigitalTicket 
            v-else-if="currentPhase === 'output'" 
            :inventory="inventory" 
            @exit="handleExit"
          />
          
        </div>
      </transition>
    </main>
  </div>
</template>

<style>
/* 画面切り替えのアニメーション */
.fade-slide-enter-active, .fade-slide-leave-active {
  transition: all 0.4s ease;
}
.fade-slide-enter-from { 
  opacity: 0; 
  transform: translateY(10px); 
}
.fade-slide-leave-to { 
  opacity: 0; 
  transform: translateY(-10px); 
}

/* 全体的なスクロールバーの非表示（デザイン維持のため） */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
</style>