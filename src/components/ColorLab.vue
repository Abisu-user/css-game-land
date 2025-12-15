<script setup>
import { ref, computed, watch } from 'vue';
import { Palette, ArrowLeft, Beaker, Check, RefreshCw } from 'lucide-vue-next';

const emit = defineEmits(['exit']);

// 關卡資料
const LEVELS = [
  {
    id: 1,
    title: "基礎色調：森林偽裝",
    desc: "變色龍躲在樹葉裡！使用英文關鍵字將它變成綠色。",
    hint: "background-color: green;",
    targetColor: 'green', 
    targetCode: 'green', // 用於比對
    bgClass: 'bg-green-600'
  },
  {
    id: 2,
    title: "精準調色：薰衣草花田",
    desc: "變色龍跑到了花田！請使用 Hex 代碼 (十六進位) 來模仿這個紫色。",
    hint: "background-color: #8b5cf6;",
    targetColor: '#8b5cf6',
    targetCode: '#8b5cf6',
    bgClass: 'bg-violet-500'
  },
  {
    id: 3,
    title: "光影魔術：RGB 模式",
    desc: "進入實驗室深處！使用 rgb() 函式調配出這個橘色。",
    hint: "background-color: rgb(249, 115, 22);",
    targetColor: 'rgb(249, 115, 22)',
    targetCode: 'rgb(249, 115, 22)',
    bgClass: 'bg-orange-500'
  }
];

const levelIdx = ref(0);
const userCode = ref(`.chameleon {
  /* 在此輸入顏色代碼 */
  background-color: white;
  transition: all 0.5s ease;
}`);
const isSuccess = ref(false);
const gameWon = ref(false);

const level = computed(() => LEVELS[levelIdx.value]);

// 簡單的顏色正規化與檢查
const checkWin = (code) => {
  // 移除所有空白與換行，轉小寫
  const cleanCode = code.toLowerCase().replace(/\s/g, '');
  
  if (level.value.id === 1) {
    return cleanCode.includes('background-color:green') || cleanCode.includes('background:green');
  } 
  else if (level.value.id === 2) {
    // 檢查 Hex (允許簡寫或完整寫法)
    return cleanCode.includes('#8b5cf6');
  } 
  else if (level.value.id === 3) {
    // 檢查 RGB
    return cleanCode.includes('rgb(249,115,22)');
  }
  return false;
};

// 監聽輸入
watch(userCode, (newVal) => {
  isSuccess.value = checkWin(newVal);
});

// 解析用戶輸入的樣式給變色龍用
const chameleonStyle = computed(() => {
  let style = { backgroundColor: 'white' };
  try {
    const lines = userCode.value.split('\n');
    lines.forEach(line => {
      if (line.includes('background-color') || line.includes('background')) {
        const parts = line.split(':');
        if (parts.length > 1) {
          style.backgroundColor = parts[1].replace(';', '').trim();
        }
      }
    });
  } catch(e) {}
  return style;
});

const handleNext = () => {
  if (levelIdx.value < LEVELS.length - 1) {
    levelIdx.value++;
    // 重置代碼
    userCode.value = `.chameleon {
  /* Level ${levelIdx.value + 1}: ${level.value.title} */
  background-color: white; 
  transition: all 0.5s ease;
}`;
    isSuccess.value = false;
  } else {
    gameWon.value = true;
  }
};
</script>

<template>
  <div v-if="gameWon" class="h-full flex flex-col items-center justify-center bg-gradient-to-br from-purple-100 to-pink-200 text-slate-800 p-4 min-h-screen">
    <div class="bg-white/90 backdrop-blur-md p-12 rounded-[2rem] shadow-2xl text-center border-b-8 border-purple-300 max-w-md w-full">
      <div class="w-24 h-24 bg-purple-500 rounded-full flex items-center justify-center mx-auto mb-6 shadow-lg animate-bounce">
        <Palette class="w-12 h-12 text-white" />
      </div>
      <h2 class="text-4xl font-black mb-2 text-purple-600">色彩大師！</h2>
      <p class="text-slate-500 mb-8 font-medium">你已經掌握了網頁色彩的奧秘。</p>
      <button @click="$emit('exit')" class="w-full py-4 bg-purple-500 text-white rounded-2xl font-black text-xl shadow-[0_4px_0_rgb(147,51,234)] hover:shadow-[0_2px_0_rgb(147,51,234)] hover:translate-y-1 transition-all">返回大廳</button>
    </div>
  </div>

  <div v-else class="flex h-screen flex-col md:flex-row font-sans text-slate-600 overflow-hidden bg-slate-50">
    
    <div class="w-full md:w-96 bg-white border-r-4 border-slate-200 flex flex-col p-6 shadow-lg z-20 relative">
      <div class="flex items-center justify-between mb-6">
        <div class="flex items-center text-purple-600 font-black text-2xl tracking-tight">
          <div class="bg-purple-100 p-2 rounded-lg mr-2">
            <Beaker class="w-6 h-6" />
          </div>
          色彩實驗室
        </div>
        <button @click="$emit('exit')" class="text-xs font-bold text-slate-400 hover:text-purple-500 flex items-center bg-slate-100 px-4 py-2 rounded-full transition-colors cursor-pointer">
          <ArrowLeft class="w-3 h-3 mr-1"/> 離開
        </button>
      </div>

      <div class="bg-gradient-to-br from-purple-50 to-pink-50 p-5 rounded-2xl mb-6 border-2 border-purple-100 shadow-sm">
        <div class="text-xs text-purple-500 font-extrabold mb-1 uppercase tracking-wider">LEVEL {{ levelIdx + 1 }}</div>
        <div class="text-slate-800 font-black text-xl mb-2">{{ level.title }}</div>
        <div class="text-sm font-medium text-slate-600 mb-3">{{ level.desc }}</div>
        <div class="bg-white/80 p-3 rounded-xl border border-purple-100 text-xs font-mono text-purple-600 flex items-center">
          <span class="mr-2">💡 提示:</span> {{ level.hint }}
        </div>
      </div>

      <div class="flex-1 flex flex-col mb-4">
        <label class="text-xs font-black text-slate-400 mb-2 pl-1 uppercase tracking-wider">CSS 編輯區</label>
        <textarea 
          v-model="userCode"
          class="flex-1 bg-slate-800 border-4 border-slate-700 p-4 text-sm rounded-2xl text-yellow-300 focus:outline-none focus:border-purple-400 font-mono resize-none transition-all shadow-inner leading-relaxed"
          spellcheck="false"
        ></textarea>
      </div>

      <button 
        @click="handleNext" 
        :disabled="!isSuccess"
        :class="[
          'py-4 rounded-2xl font-black text-lg flex items-center justify-center transition-all shadow-[0_4px_0_rgba(0,0,0,0.1)] active:translate-y-1 active:shadow-none',
          isSuccess 
            ? 'bg-gradient-to-r from-purple-500 to-pink-500 text-white hover:brightness-110 shadow-[0_4px_0_#9333ea] cursor-pointer' 
            : 'bg-slate-200 text-slate-400 cursor-not-allowed'
        ]"
      >
        <Check v-if="isSuccess" class="w-6 h-6 mr-2" />
        <RefreshCw v-else class="w-5 h-5 mr-2"/>
        {{ isSuccess ? '調色成功！下一關' : '顏色不對喔...' }}
      </button>
    </div>

    <div class="flex-1 relative flex flex-col items-center justify-center p-10 transition-colors duration-700" :class="level.bgClass">
      <div class="absolute inset-0 opacity-10 bg-[radial-gradient(circle_at_center,_var(--tw-gradient-stops))] from-white via-transparent to-transparent"></div>

      <div class="relative w-96 h-96 flex items-center justify-center">
        
        <div class="absolute w-80 h-80 rounded-full border-4 border-white/30 animate-pulse" :style="{ borderColor: level.targetColor }"></div>

        <div class="relative z-10 transition-all duration-500 ease-out transform hover:scale-105" :class="isSuccess ? 'scale-110 rotate-3' : 'scale-100'">
           <svg width="240" height="240" viewBox="0 0 24 24" stroke="currentColor" stroke-width="0" fill="none" class="drop-shadow-2xl">
              <path 
                d="M17.5 19C19.9853 19 22 16.9853 22 14.5C22 12.132 20.177 10.244 17.86 10.024C17.47 6.64 14.62 4 11.15 4C7.3 4 4.13 6.91 3.73 10.7C2.15 11.23 1 12.74 1 14.5C1 16.9853 3.01472 19 5.5 19H17.5Z" 
                :style="chameleonStyle"
                stroke="white"
                stroke-width="1.5"
              />
              <circle cx="15" cy="9" r="1.5" fill="white" />
              <path d="M7 19v2 M15 19v2" stroke="white" stroke-width="2" stroke-linecap="round"/>
           </svg>
           
           <div v-if="isSuccess" class="absolute -top-10 -right-10 text-4xl animate-bounce">💖</div>
        </div>

        <div class="absolute bottom-[-60px] bg-white/20 backdrop-blur-sm px-6 py-3 rounded-full text-white font-black border border-white/30 text-center">
          <span v-if="isSuccess">隱身成功！變色龍很開心</span>
          <span v-else>快把變色龍變成背景色！</span>
        </div>

      </div>
    </div>

  </div>
</template>