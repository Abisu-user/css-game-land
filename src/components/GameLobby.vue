<script setup>
import { Target, Layout, BookOpen, Play, Layers } from 'lucide-vue-next';

// 定義事件，讓父組件知道玩家選了哪個遊戲
const emit = defineEmits(['select-game']);

const selectGame = (gameId) => {
  emit('select-game', gameId);
};
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-yellow-50 via-white to-pink-50 text-slate-700 font-sans selection:bg-pink-200 overflow-y-auto">
    
    <!-- 頁首 Header -->
    <header class="px-8 py-6 flex justify-between items-center sticky top-0 z-50 bg-white/80 backdrop-blur-md border-b border-white shadow-sm">
      <div class="flex items-center space-x-3">
        <div class="w-12 h-12 bg-gradient-to-br from-purple-500 to-pink-500 rounded-2xl flex items-center justify-center shadow-lg shadow-purple-200 transform -rotate-6 transition-transform hover:rotate-0">
          <Layers class="text-white w-7 h-7" />
        </div>
        <div>
          <h1 class="text-2xl font-black tracking-tight text-slate-800">CSS 遊戲樂園</h1>
          <p class="text-sm text-slate-500 font-bold">快樂學習網頁魔法 ✨</p>
        </div>
      </div>
      <div class="hidden md:flex px-5 py-2 bg-gradient-to-r from-emerald-400 to-teal-400 text-white rounded-full text-sm font-black shadow-md items-center cursor-default hover:scale-105 transition-transform">
        <div class="w-2 h-2 bg-white rounded-full mr-2 animate-ping"></div>
        學習模式中
      </div>
    </header>

    <!-- 遊戲選擇區 Main -->
    <main class="max-w-6xl mx-auto p-8">
      
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-10">
        
        <!-- 卡片 1: Flexbox (藍色主題) -->
        <div 
          @click="selectGame('cannon')"
          class="group relative bg-white rounded-[2.5rem] p-4 cursor-pointer hover:-translate-y-2 transition-all duration-300 shadow-xl shadow-blue-100 hover:shadow-2xl hover:shadow-blue-200 border-b-8 border-blue-100 hover:border-blue-200"
        >
          <div class="h-48 bg-gradient-to-br from-cyan-400 to-blue-500 rounded-[2rem] relative overflow-hidden flex items-center justify-center mb-6 shadow-inner group-hover:brightness-105 transition-all">
             <!-- 裝飾圓圈 -->
             <div class="absolute top-4 left-4 w-12 h-12 bg-white/20 rounded-full blur-md"></div>
             <div class="absolute bottom-4 right-4 w-24 h-24 bg-blue-600/20 rounded-full blur-xl"></div>
             
             <div class="w-24 h-24 bg-white rounded-3xl shadow-lg flex items-center justify-center text-blue-500 transform group-hover:scale-110 group-hover:rotate-6 transition-transform duration-500">
               <Target class="w-12 h-12" />
             </div>
          </div>
          
          <div class="px-4 pb-4">
            <div class="flex items-center justify-between mb-3">
              <h3 class="text-2xl font-black text-slate-800">Flex 飛行隊</h3>
              <span class="text-xs font-black bg-blue-100 text-blue-600 px-3 py-1.5 rounded-xl">入門</span>
            </div>
            <p class="text-slate-500 text-base font-medium mb-6 leading-relaxed">
              駕駛飛機，學習對齊！<br/>掌握 justify-content 來捕捉氣球。
            </p>
            <div class="w-full py-3 rounded-xl bg-blue-50 group-hover:bg-blue-500 group-hover:text-white text-blue-600 font-black text-center transition-colors flex items-center justify-center">
              開始遊戲 <Play class="w-4 h-4 ml-2 fill-current" />
            </div>
          </div>
        </div>

        <!-- 卡片 2: Grid (綠色主題) -->
        <div 
          @click="selectGame('grid')"
          class="group relative bg-white rounded-[2.5rem] p-4 cursor-pointer hover:-translate-y-2 transition-all duration-300 shadow-xl shadow-green-100 hover:shadow-2xl hover:shadow-green-200 border-b-8 border-green-100 hover:border-green-200"
        >
          <div class="h-48 bg-gradient-to-br from-emerald-400 to-green-500 rounded-[2rem] relative overflow-hidden flex items-center justify-center mb-6 shadow-inner group-hover:brightness-105 transition-all">
             <div class="absolute top-[-20px] left-10 w-20 h-20 bg-yellow-300/30 rounded-full blur-xl"></div>
             
             <div class="w-24 h-24 bg-white rounded-3xl shadow-lg flex items-center justify-center text-emerald-500 transform group-hover:scale-110 group-hover:-rotate-6 transition-transform duration-500">
               <Layout class="w-12 h-12" />
             </div>
          </div>
          
          <div class="px-4 pb-4">
            <div class="flex items-center justify-between mb-3">
              <h3 class="text-2xl font-black text-slate-800">Grid 快樂農場</h3>
              <span class="text-xs font-black bg-emerald-100 text-emerald-600 px-3 py-1.5 rounded-xl">進階</span>
            </div>
            <p class="text-slate-500 text-base font-medium mb-6 leading-relaxed">
              變身園丁，規劃土地！<br/>使用二維網格來建造橋樑與花園。
            </p>
            <div class="w-full py-3 rounded-xl bg-emerald-50 group-hover:bg-emerald-500 group-hover:text-white text-emerald-600 font-black text-center transition-colors flex items-center justify-center">
              開始遊戲 <Play class="w-4 h-4 ml-2 fill-current" />
            </div>
          </div>
        </div>

        <!-- 卡片 3: 敬請期待 (灰色主題) -->
        <div 
          @click="selectGame('color')"
          class="group relative bg-white rounded-[2.5rem] p-4 cursor-pointer hover:-translate-y-2 transition-all duration-300 shadow-xl shadow-purple-100 hover:shadow-2xl hover:shadow-purple-200 border-b-8 border-purple-100 hover:border-purple-200"
        >
          <div class="h-48 bg-gradient-to-br from-purple-400 to-pink-500 rounded-[2rem] relative overflow-hidden flex items-center justify-center mb-6 shadow-inner group-hover:brightness-105 transition-all">
             <div class="absolute bottom-0 right-0 w-32 h-32 bg-white/10 rounded-full blur-2xl"></div>
             
             <div class="w-24 h-24 bg-white rounded-3xl shadow-lg flex items-center justify-center text-purple-500 transform group-hover:scale-110 group-hover:rotate-12 transition-transform duration-500">
               <BookOpen class="w-12 h-12" />
             </div>
          </div>
          
          <div class="px-4 pb-4">
            <div class="flex items-center justify-between mb-3">
              <h3 class="text-2xl font-black text-slate-800">色彩實驗室</h3>
              <span class="text-xs font-black bg-purple-100 text-purple-600 px-3 py-1.5 rounded-xl">創意</span>
            </div>
            <p class="text-slate-500 text-base font-medium mb-6 leading-relaxed">
              探索顏色的奧秘！<br/>學習 Hex, RGB 與背景變色魔法。
            </p>
            <div class="w-full py-3 rounded-xl bg-purple-50 group-hover:bg-purple-500 group-hover:text-white text-purple-600 font-black text-center transition-colors flex items-center justify-center">
              開始遊戲 <Play class="w-4 h-4 ml-2 fill-current" />
            </div>
          </div>
        </div>

      </div>

      <!-- Footer Decor -->
      <div class="mt-16 text-center">
         <p class="text-slate-400 text-sm font-bold bg-white inline-block px-6 py-2 rounded-full shadow-sm border border-slate-100 transform hover:rotate-2 transition-transform cursor-default">
           🎈 讓寫程式像玩遊戲一樣簡單
         </p>
      </div>
    </main>
  </div>
</template>