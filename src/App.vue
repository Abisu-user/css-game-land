<script setup>
import { ref } from 'vue';
// 引用組件
import GameLobby from './components/GameLobby.vue'; 
import CSSCannonDefense from './components/CSSCannonDefense.vue';
import GridGarden from './components/GridGarden.vue';
import ColorLab from './components/ColorLab.vue';

// 狀態管理
const currentView = ref('lobby');

// 進入遊戲
const handleGameSelect = (gameId) => {
  console.log('🚀 進入遊戲:', gameId);
  currentView.value = gameId;
};

// 返回大廳
const backToLobby = () => {
  console.log('🏠 執行 backToLobby，準備返回大廳');
  currentView.value = 'lobby';
};
</script>

<template>
  <div class="app-container">
    <Transition name="fade" mode="out-in">
      <GameLobby 
        v-if="currentView === 'lobby'" 
        @select-game="handleGameSelect" 
      />

      <CSSCannonDefense 
        v-else-if="currentView === 'cannon'" 
        @exit="backToLobby" 
      />

      <GridGarden 
        v-else-if="currentView === 'grid'" 
        @exit="backToLobby" 
      />
    
      <ColorLab
        v-else-if="currentView === 'color'"
        key="color"
        @exit="backToLobby"
      />
    </Transition>
  </div>
</template>

<style>
/* 全局樣式 */
body, html, #app {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
  overflow: 100%;
  background-color: #f8fafc;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-form,
.fade-leave-to {
  opacity: 0;
}
</style>