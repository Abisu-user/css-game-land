<script setup>
import { ref, computed, watch } from 'vue';
import { Layout, ArrowLeft, Check, Lock } from 'lucide-vue-next';

const emit = defineEmits(['exit']);

const LEVELS = [
  { 
    id: 1, 
    title: "第一關：搭建木橋", 
    desc: "小兔子需要過河去吃紅蘿蔔！使用 grid-column 建立一座橫跨第 2 到第 5 條線的木橋。",
    gridSize: 6, 
    obstacles: [{c: 2, r: 3}, {c: 3, r: 3}, {c: 4, r: 3}], // River
    start: {c: 1, r: 3},
    end: {c: 6, r: 3},
    initialCode: `.bridge {
  background: #d97706;
  grid-row: 3;
  /* 橋要多長？ grid-column: start / end */
  grid-column: 1;
}`
  },
  { 
    id: 2, 
    title: "第二關：鋪野餐墊", 
    desc: "要在草地上野餐了！請部署一個 2x2 的區域來覆蓋標記位置 (從第 3 列第 2 行開始)。",
    gridSize: 6,
    obstacles: [],
    targets: [{c: 3, r: 2}, {c: 4, r: 2}, {c: 3, r: 3}, {c: 4, r: 3}], 
    initialCode: `.picnic-mat {
  background: #f472b6;
  opacity: 0.9;
  /* 設定 grid-column 和 grid-row */
  grid-column: 1;
  grid-row: 1;
}`
  }
];

const levelIdx = ref(0);
const userCode = ref(LEVELS[0].initialCode);
const isSuccess = ref(false);
const gameWon = ref(false);

const level = computed(() => LEVELS[levelIdx.value]);

// 檢查勝利條件
watch(userCode, (newCode) => {
  if (level.value.id === 1) {
    // 檢查是否包含 grid-column: 2 / 5 (允許空白)
    isSuccess.value = /grid-column:\s*2\s*\/\s*5/.test(newCode);
  } else if (level.value.id === 2) {
    const colMatch = /grid-column:\s*3\s*\/\s*5/.test(newCode);
    const rowMatch = /grid-row:\s*2\s*\/\s*4/.test(newCode);
    isSuccess.value = colMatch && rowMatch;
  }
});

const handleNext = () => {
  if (levelIdx.value < LEVELS.length - 1) {
    levelIdx.value++;
    userCode.value = LEVELS[levelIdx.value].initialCode;
    isSuccess.value = false;
  } else {
    gameWon.value = true;
  }
};

const getUserItemStyle = computed(() => {
  const style = {};
  try {
    const lines = userCode.value.split('\n');
    lines.forEach(line => {
      const parts = line.split(':');
      if (parts.length === 2) {
        const prop = parts[0].trim();
        const val = parts[1].trim().replace(';', '');
        if (prop === 'grid-column') style.gridColumn = val;
        if (prop === 'grid-row') style.gridRow = val;
        if (prop === 'background') style.background = val;
        if (prop === 'opacity') style.opacity = val;
      }
    });
  } catch (e) {}
  return style;
});
</script>

<template>
  <div v-if="gameWon" class="h-full flex flex-col items-center justify-center bg-gradient-to-br from-green-100 to-emerald-200 text-slate-800 p-4 min-h-screen">
    <div class="bg-white/90 backdrop-blur-md p-12 rounded-[2rem] shadow-2xl text-center border-b-8 border-emerald-200 max-w-md w-full">
      <div class="w-24 h-24 bg-green-500 rounded-3xl rotate-6 flex items-center justify-center mx-auto mb-6 shadow-lg">
        <Layout class="w-12 h-12 text-white" />
      </div>
      <h2 class="text-4xl font-black mb-2 text-emerald-600">花園建造完成！</h2>
      <p class="text-slate-500 mb-8 font-medium">Grid 佈局就像種花一樣簡單。</p>
      <button @click="$emit('exit')" class="w-full py-4 bg-emerald-500 text-white rounded-2xl font-black text-xl shadow-[0_4px_0_rgb(5,150,105)] hover:shadow-[0_2px_0_rgb(5,150,105)] hover:translate-y-1 transition-all">返回大廳</button>
    </div>
  </div>

  <div v-else class="flex h-screen flex-col md:flex-row bg-[#f0fdf4] font-sans text-slate-600 overflow-hidden">
    
    <div class="w-full md:w-96 bg-white border-r-4 border-emerald-100 flex flex-col p-6 shadow-lg z-20 relative">
      <div class="absolute top-0 left-0 w-full h-2 bg-gradient-to-r from-green-400 to-emerald-500"></div>

      <div class="flex items-center justify-between mb-6">
        <div class="flex items-center text-emerald-600 font-black text-2xl tracking-tight">
          <div class="bg-emerald-100 p-2 rounded-lg mr-2 -rotate-3">
            <Layout class="w-6 h-6" />
          </div>
          Grid 快樂農場
        </div>
        <button @click="$emit('exit')" class="text-xs font-bold text-slate-400 hover:text-emerald-500 flex items-center bg-slate-100 px-4 py-2 rounded-full transition-colors"><ArrowLeft class="w-3 h-3 mr-1"/> 離開</button>
      </div>
      
      <div class="bg-gradient-to-br from-green-50 to-emerald-50 p-5 rounded-2xl mb-6 border-2 border-emerald-100 shadow-sm relative">
        <div class="text-xs text-emerald-500 font-extrabold mb-1 uppercase tracking-wider">LEVEL {{ levelIdx + 1 }}</div>
        <div class="text-slate-800 font-black text-xl mb-2">{{ level.title }}</div>
        <div class="text-sm font-medium text-slate-600 leading-relaxed bg-white/60 p-3 rounded-xl border border-emerald-100">{{ level.desc }}</div>
      </div>

      <div class="flex-1 flex flex-col mb-4">
        <label class="text-xs font-black text-slate-400 mb-2 pl-1 uppercase tracking-wider">CSS 藍圖</label>
        <textarea 
          v-model="userCode"
          class="flex-1 bg-slate-50 border-2 border-slate-200 p-4 text-sm rounded-2xl text-slate-700 focus:outline-none focus:border-emerald-400 focus:bg-white focus:ring-4 focus:ring-emerald-100 font-mono resize-none transition-all shadow-inner"
          spellcheck="false"
        ></textarea>
      </div>

      <button 
        @click="handleNext" 
        :disabled="!isSuccess"
        :class="[
          'py-4 rounded-2xl font-black text-lg flex items-center justify-center transition-all shadow-[0_4px_0_rgba(0,0,0,0.1)] active:translate-y-1 active:shadow-none',
          isSuccess 
            ? 'bg-gradient-to-r from-emerald-500 to-green-500 text-white hover:brightness-110 shadow-[0_4px_0_#059669]' 
            : 'bg-slate-200 text-slate-400'
        ]"
      >
        <Check v-if="isSuccess" class="w-6 h-6 mr-2" />
        <Lock v-else class="w-5 h-5 mr-2"/>
        {{ isSuccess ? '建造完成！下一關' : '等待施工...' }}
      </button>
    </div>

    <div class="flex-1 bg-emerald-50 p-8 overflow-hidden relative flex flex-col items-center justify-center">
      <div class="absolute inset-0 opacity-10" style="background-image: radial-gradient(#059669 2px, transparent 2px); background-size: 24px 24px;"></div>

      <div class="relative w-full max-w-lg aspect-square bg-emerald-100 rounded-3xl shadow-xl border-8 border-white p-4" style="display: grid; grid-template-columns: repeat(6, 1fr); grid-template-rows: repeat(6, 1fr); gap: 8px;">
        
        <div v-for="i in 36" :key="i" class="bg-white/40 rounded-xl border border-white/50"></div>

        <div class="absolute inset-0 pointer-events-none">
          <div v-for="i in 7" :key="'c'+i" class="absolute -top-8 text-sm font-black text-emerald-400 bg-white w-6 h-6 rounded-full flex items-center justify-center shadow-sm" :style="{left: `calc(${(i-1)*(100/6)}% - 12px + ${i===7?'-8px':'4px'})`}">{{i}}</div>
          <div v-for="i in 7" :key="'r'+i" class="absolute -left-8 text-sm font-black text-emerald-400 bg-white w-6 h-6 rounded-full flex items-center justify-center shadow-sm" :style="{top: `calc(${(i-1)*(100/6)}% - 12px + ${i===7?'-8px':'4px'})`}">{{i}}</div>
        </div>

        <div v-if="level.start" class="z-10 bg-white rounded-2xl flex items-center justify-center text-2xl shadow-md border-b-4 border-slate-200" :style="{gridColumn: level.start.c, gridRow: level.start.r}">🐰</div>
        <div v-if="level.end" class="z-10 bg-white rounded-2xl flex items-center justify-center text-2xl shadow-md border-b-4 border-slate-200" :style="{gridColumn: level.end.c, gridRow: level.end.r}">🥕</div>
        
        <div v-for="(o, i) in level.obstacles" :key="'obs'+i" class="z-10 bg-blue-300 rounded-2xl flex items-center justify-center text-blue-500 border-b-4 border-blue-400 shadow-sm overflow-hidden" :style="{gridColumn: o.c, gridRow: o.r}">
          <div class="w-full h-full opacity-50 bg-river-pattern"></div>
        </div>

        <div v-for="(t, i) in level.targets" :key="'tgt'+i" class="z-0 bg-pink-100 rounded-2xl border-4 border-dashed border-pink-300 flex items-center justify-center" :style="{gridColumn: t.c, gridRow: t.r}"></div>

        <div 
          class="z-20 transition-all duration-300 rounded-2xl flex items-center justify-center text-white font-black tracking-widest shadow-lg border-2 border-white/50"
          :class="isSuccess ? 'scale-100 animate-pulse' : 'opacity-90'"
          :style="getUserItemStyle"
        >
          {{ level.id === 1 ? '🪵 木橋' : '🧺 野餐墊' }}
        </div>

      </div>
      
      <div class="mt-8 bg-white px-6 py-3 rounded-full shadow-sm text-emerald-600 font-bold border-2 border-emerald-100 flex items-center">
         <Layout class="w-4 h-4 mr-2" />
         網格線 (Lines) 是從 1 開始數喔！
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 將 Data URL 移到 CSS 中，瀏覽器解析比較不會出錯 */
.bg-river-pattern {
  background-image: url("data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI4IiBoZWlnaHQ9IjgiPgo8cmVjdCB3aWR0aD0iOCIgaGVpZ2h0PSI4IiBmaWxsPSIjYmYzYWZmIj48L3JlY3Q+CjxwYXRoIGQ9Ik0wIDBMOCA4Wk04IDBMMCA4WiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSIxIj48L3BhdGg+Cjwvc3ZnPg==");
}
</style>