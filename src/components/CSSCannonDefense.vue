<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue';
import { 
  Target, Zap, Crosshair, ArrowLeft, Star, Medal, RefreshCw 
} from 'lucide-vue-next';

// --- 遊戲資料 ---
const TARGETS = [
  { id: 1, x: 'center', y: 'center', label: '中心氣球', hint: 'justify-content: center; align-items: center;' },
  { id: 2, x: 'flex-end', y: 'center', label: '右側氣球', hint: 'justify-content: flex-end; align-items: center;' },
  { id: 3, x: 'flex-start', y: 'flex-end', label: '左下角氣球', hint: 'justify-content: flex-start; align-items: flex-end;' },
  { id: 4, x: 'space-between', y: 'flex-start', label: '雙子氣球', hint: 'justify-content: space-between', isBonus: true }
];

// --- 響應式狀態 (State) ---
const currentLevel = ref(0);
const score = ref(0);
const userCode = ref(`.cannon-container {
  display: flex;
  /* 控制飛機位置 */
  justify-content: flex-start;
  align-items: flex-start;
}`);
const isLockedOn = ref(false);
const isFiring = ref(false);
const gameWon = ref(false);

// --- Refs (對應 DOM 元素) ---
const containerRef = ref(null);
const cannonRef = ref(null);
const targetRef = ref(null);

// --- 計算屬性 (Computed) ---
const target = computed(() => TARGETS[currentLevel.value]);

// 解析使用者輸入的 CSS 並轉換為 Style 物件
const containerStyle = computed(() => {
  const style = { display: 'flex', width: '100%', height: '100%', position: 'relative' };
  try {
    // 簡單的 CSS 解析邏輯
    const lines = userCode.value.split('\n');
    lines.forEach(line => {
      const parts = line.split(':');
      if (parts.length === 2) {
        const prop = parts[0].trim();
        const val = parts[1].trim().replace(';', '');
        
        if (prop === 'justify-content') style.justifyContent = val;
        if (prop === 'align-items') style.alignItems = val;
        if (prop === 'flex-direction') style.flexDirection = val;
      }
    });
  } catch (e) {
    console.error("CSS Parsing Error", e);
  }
  return style;
});

// 計算氣球的位置樣式 (為了避免被切邊，我們保留一點 padding)
const SAFE_PADDING = '3rem';
const targetStyle = computed(() => {
  const t = target.value;
  return {
    top: t.y === 'flex-start' ? SAFE_PADDING : t.y === 'center' ? '50%' : 'auto',
    bottom: t.y === 'flex-end' ? SAFE_PADDING : 'auto',
    left: t.x === 'flex-start' ? SAFE_PADDING : t.x === 'center' ? '50%' : 'auto',
    right: t.x === 'flex-end' ? SAFE_PADDING : 'auto',
    transform: `translate(${t.x === 'center' ? '-50%' : '0'}, ${t.y === 'center' ? '-50%' : '0'})`
  };
});

// --- 遊戲邏輯 ---

// 檢查對齊 (碰撞偵測)
let checkInterval = null;

const checkAlignment = () => {
  if (!cannonRef.value || !targetRef.value) return;

  const cRect = cannonRef.value.getBoundingClientRect();
  const tRect = targetRef.value.getBoundingClientRect();

  const cCenter = { x: cRect.left + cRect.width / 2, y: cRect.top + cRect.height / 2 };
  const tCenter = { x: tRect.left + tRect.width / 2, y: tRect.top + tRect.height / 2 };

  const distance = Math.sqrt(
    Math.pow(cCenter.x - tCenter.x, 2) + 
    Math.pow(cCenter.y - tCenter.y, 2)
  );

  // 距離小於 60px 視為鎖定
  isLockedOn.value = distance < 60;
};

// 生命週期：掛載時啟動偵測 loop
onMounted(() => {
  checkInterval = setInterval(checkAlignment, 200);
});

// 生命週期：卸載時清除 loop
onUnmounted(() => {
  if (checkInterval) clearInterval(checkInterval);
});

// 開火功能
const handleFire = () => {
  if (!isLockedOn.value || isFiring.value) return;

  isFiring.value = true;
  
  // 模擬發射動畫延遲
  setTimeout(() => {
    isFiring.value = false;
    score.value += 100;

    if (currentLevel.value < TARGETS.length - 1) {
      currentLevel.value++;
      // 重置代碼提示，讓玩家知道目標變了
      userCode.value = userCode.value.replace(/\/\*.*?\*\//, '/* 氣球飛走了！追上去 */');
    } else {
      gameWon.value = true;
    }
  }, 800);
};

// 重新開始
const resetGame = () => {
  currentLevel.value = 0;
  score.value = 0;
  gameWon.value = false;
  userCode.value = `.cannon-container {
  display: flex;
  /* 控制飛機位置 */
  justify-content: flex-start;
  align-items: flex-start;
}`;
};

// 定義 emit，讓父組件可以處理「離開」
const emit = defineEmits(['exit']);
</script>

<template>
  <!-- 勝利畫面 -->
  <div v-if="gameWon" class="h-full flex flex-col items-center justify-center bg-gradient-to-b from-sky-300 to-blue-200 text-slate-800 p-4 min-h-screen">
    <div class="bg-white/90 backdrop-blur-md p-12 rounded-[2rem] shadow-2xl text-center border-b-8 border-blue-200 max-w-md w-full transform hover:scale-105 transition-transform">
      <div class="w-24 h-24 bg-yellow-400 rounded-full flex items-center justify-center mx-auto mb-6 shadow-inner">
        <Medal class="w-12 h-12 text-white" />
      </div>
      <h2 class="text-4xl font-black mb-2 text-blue-600 tracking-tight">天空霸主！</h2>
      <p class="text-slate-500 mb-8 font-medium">所有的氣球都被你打破了，Flexbox 技巧滿分。</p>
      <div class="space-y-4">
        <button @click="resetGame" class="w-full py-4 bg-yellow-400 text-yellow-900 rounded-2xl font-black text-xl shadow-[0_4px_0_rgb(202,138,4)] hover:shadow-[0_2px_0_rgb(202,138,4)] hover:translate-y-1 transition-all flex items-center justify-center">
          <RefreshCw class="w-5 h-5 mr-2" /> 再玩一次
        </button>
        <button @click="$emit('exit')" class="w-full py-4 bg-blue-500 text-white rounded-2xl font-black text-xl shadow-[0_4px_0_rgb(29,78,216)] hover:shadow-[0_2px_0_rgb(29,78,216)] hover:translate-y-1 transition-all">
          返回大廳
        </button>
      </div>
    </div>
  </div>

  <!-- 遊戲主畫面 -->
  <div v-else class="flex h-screen flex-col md:flex-row bg-[#e0f2fe] font-sans text-slate-600 overflow-hidden">
    
    <!-- 左側控制面板 -->
    <div class="w-full md:w-96 bg-white border-r-4 border-blue-100 flex flex-col p-6 shadow-lg z-10 relative">
      <div class="absolute top-0 left-0 w-full h-2 bg-gradient-to-r from-cyan-400 to-blue-500"></div>
      
      <div class="flex items-center justify-between mb-6">
        <div class="flex items-center text-blue-600 font-black text-2xl tracking-tight">
          <div class="bg-blue-100 p-2 rounded-lg mr-2 rotate-3">
            <Target class="w-6 h-6" />
          </div>
          Flex 飛行隊
        </div>
        <button @click="$emit('exit')" class="text-xs font-bold text-slate-400 hover:text-blue-500 flex items-center bg-slate-100 px-4 py-2 rounded-full transition-colors cursor-pointer">
          <ArrowLeft class="w-3 h-3 mr-1"/> 離開
        </button>
      </div>
      
      <div class="bg-gradient-to-br from-blue-50 to-indigo-50 p-5 rounded-2xl mb-6 border-2 border-blue-100 shadow-sm relative overflow-hidden">
        <div class="absolute -right-4 -top-4 w-16 h-16 bg-blue-200 rounded-full opacity-20"></div>
        <div class="text-xs text-blue-500 font-extrabold mb-1 uppercase tracking-wider flex items-center">
          <Star class="w-3 h-3 mr-1 fill-current" /> 任務目標
        </div>
        <div class="text-slate-800 font-black text-xl mb-2">{{ target.label }}</div>
        <div class="text-sm font-medium text-slate-600 bg-white/60 p-3 rounded-xl border border-blue-100 flex items-start backdrop-blur-sm">
          <div class="mr-2 text-blue-500">💡</div>
          {{ target.hint }}
        </div>
      </div>

      <div class="flex-1 flex flex-col mb-4">
        <label class="text-xs font-black text-slate-400 mb-2 pl-1 uppercase tracking-wider">CSS 控制台</label>
        <!-- Vue 的核心：v-model 雙向綁定 -->
        <textarea 
          v-model="userCode"
          class="flex-1 bg-slate-50 border-2 border-slate-200 p-4 text-sm rounded-2xl text-slate-700 focus:outline-none focus:border-blue-400 focus:bg-white focus:ring-4 focus:ring-blue-100 font-mono resize-none transition-all shadow-inner"
          spellcheck="false"
        ></textarea>
      </div>

      <button 
        @click="handleFire" 
        :disabled="!isLockedOn || isFiring"
        :class="[
          'py-4 rounded-2xl font-black text-lg flex items-center justify-center transition-all shadow-[0_4px_0_rgba(0,0,0,0.1)] active:translate-y-1 active:shadow-none',
          isLockedOn 
            ? 'bg-gradient-to-r from-blue-500 to-cyan-500 text-white hover:brightness-110 shadow-[0_4px_0_#0ea5e9] cursor-pointer' 
            : 'bg-slate-200 text-slate-400 cursor-not-allowed'
        ]"
      >
        <Zap v-if="isFiring" class="w-6 h-6 animate-spin mr-2"/>
        <Crosshair v-else :class="['w-6 h-6 mr-2', isLockedOn ? 'animate-spin' : '']"/>
        {{ isLockedOn ? '發射捕捉！' : '正在瞄準...' }}
      </button>
    </div>

    <!-- 右側遊戲畫面 (天空主題) -->
    <div class="flex-1 relative bg-gradient-to-b from-sky-300 via-sky-200 to-blue-100 overflow-hidden p-8 flex flex-col justify-center items-center">
      <!-- 雲朵裝飾 (SVG) -->
      <div class="absolute top-10 left-20 text-white/40 w-24 h-24">
        <svg viewBox="0 0 24 24" fill="currentColor"><path d="M17.5,19c-3.037,0-5.5-2.463-5.5-5.5c0-0.41,0.046-0.809,0.133-1.194C11.523,12.115,10.78,12,10,12c-2.761,0-5,2.239-5,5s2.239,5,5,5h7.5c2.485,0,4.5-2.015,4.5-4.5S19.985,13,17.5,13c-0.293,0-0.58,0.029-0.857,0.083C16.294,15.352,16.5,17.151,17.5,19z"/></svg>
      </div>
      <div class="absolute top-40 right-40 text-white/30 w-32 h-32 scale-150">
        <svg viewBox="0 0 24 24" fill="currentColor"><path d="M17.5,19c-3.037,0-5.5-2.463-5.5-5.5c0-0.41,0.046-0.809,0.133-1.194C11.523,12.115,10.78,12,10,12c-2.761,0-5,2.239-5,5s2.239,5,5,5h7.5c2.485,0,4.5-2.015,4.5-4.5S19.985,13,17.5,13c-0.293,0-0.58,0.029-0.857,0.083C16.294,15.352,16.5,17.151,17.5,19z"/></svg>
      </div>
      
      <!-- 遊戲容器 -->
      <div 
        ref="containerRef"
        class="relative w-full max-w-4xl h-full max-h-[600px] border-[6px] border-white bg-white/20 backdrop-blur-sm rounded-[2rem] shadow-2xl overflow-hidden p-12 transition-all duration-300"
        :style="containerStyle"
      >
        
        <!-- 玩家飛機 -->
        <div 
          ref="cannonRef"
          class="w-24 h-24 relative flex items-center justify-center transition-all duration-500 cubic-bezier(0.34, 1.56, 0.64, 1)"
          :class="isFiring ? 'scale-110' : 'scale-100'"
        >
          <!-- 飛機圖形 -->
          <div class="relative z-20 transition-transform duration-300" :class="isLockedOn ? 'rotate-0' : 'rotate-6'">
            <div class="w-20 h-12 bg-white rounded-full shadow-lg border-b-4 border-slate-200 relative flex items-center justify-center">
              <div class="absolute -right-2 top-3 w-8 h-2 bg-slate-300 rounded-full"></div> <!-- 機翼 -->
              <div class="absolute -left-4 top-2 w-8 h-8 bg-blue-500 rounded-full border-4 border-white"></div> <!-- 引擎 -->
              <div 
                class="absolute -left-6 top-0 w-2 h-12 bg-white/50 rounded-full animate-spin transition-opacity duration-300"
                :class="isLockedOn ? 'opacity-100' : 'opacity-0'"
              ></div> <!-- 螺旋槳轉動 -->
              <div class="w-6 h-4 bg-sky-200 rounded-t-full border-2 border-sky-300 ml-4 mt-[-10px]"></div> <!-- 駕駛艙 -->
            </div>
          </div>
           
          <!-- 虛線瞄準線 -->
          <div v-if="isLockedOn">
            <div class="absolute top-1/2 left-1/2 w-[200vw] border-t-4 border-dotted border-white/60 -translate-y-1/2 pointer-events-none z-10"></div>
            <div class="absolute top-1/2 left-1/2 h-[200vh] border-l-4 border-dotted border-white/60 -translate-x-1/2 pointer-events-none z-10"></div>
          </div>
        </div>

        <!-- 目標氣球 -->
        <div 
          ref="targetRef"
          class="absolute w-28 h-28 flex items-center justify-center z-10 transition-all duration-1000 ease-in-out"
          :style="targetStyle"
        >
          <div class="relative" :class="isFiring ? 'scale-150 opacity-0' : 'animate-bounce-slow'">
             <!-- 氣球本體 -->
             <div class="w-16 h-20 bg-gradient-to-br from-rose-400 to-rose-500 rounded-t-full rounded-b-[40px] shadow-lg border-b-4 border-rose-600 relative overflow-hidden">
               <div class="absolute top-4 left-4 w-4 h-8 bg-white/20 rounded-full -rotate-12"></div>
             </div>
             <!-- 繩子 -->
             <div class="w-0.5 h-12 bg-white/60 mx-auto"></div>
          </div>
        </div>

      </div>
      
      <div class="mt-6 bg-white/30 backdrop-blur px-6 py-2 rounded-full text-blue-800 font-bold text-sm border border-white/40 shadow-sm">
         ✨ 即時預覽：天空飛行場 ✨
      </div>
    </div>
  </div>
</template>

<style scoped>
.animate-bounce-slow {
  animation: bounce 3s infinite ease-in-out;
}
@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-20px); }
}
</style>