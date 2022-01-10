# 專案名稱 Horizontal Gsap ScrollTrigger

# 簡介

### 語言 : JavaScript

### 主旨 :

- 實作水平卷軸
- 實作水平卷軸的 ScrollTrigger

# 快速開始

## 環境建立

- VS Code
- Yarn 

## 專案建立

- Vite 專案

### Horizontal Scroll

1. ```javascript
   import { onMounted, ref } from "vue";
   import gsap from "gsap";
   ```

2. 加入滾輪事件

   ```javascript
   const container = ref();
   onMounted(() => {
     container.value.addEventListener("wheel", (e: any) => {
       
       e.preventDefault(); //取消原本預設的滾輪事件
       //透過 gsap 將 scroll 向右邊移動，數值為預設滾輪移動距離*2
       gsap.to(container.value, {
         scrollLeft: container.value.scrollLeft + e.deltaY * 2,
       });
     });
   });
   ```

3. 1. html 加入

   ```html
   <!-- 
     container 這層 div 作為scroll-container 將底下元素包起來，
     h-screen 是為了讓這層 div 固定為 100vh，不隨著子元素變化，
     flex-col 是讓子元素垂直排序，
     flex-wrap 是當一行不夠裝下所有子元素時就會自動換行，
     加入 overflow-scroll 即可監聽 wheel 事件。
     每個子元素皆為 100vh，每個子元素都佔滿整個畫面，父元素的 flex-col 強制子元素垂直排序，
     當第一個元素佔滿整個畫面後，flex-wrap 會將第二個元素往下排，
     但是父元素的高為100vh，導致子元素會向右排序，達到我們要的水平卷軸效果。
   -->
   <div ref="container" class="flex flex-col flex-wrap h-screen overflow-scroll">
       <div class="sec1 w-[500px] h-screen">section a</div>
       <div class="w-[500px] h-screen">section b</div>
       <div class="w-[500px] h-screen">section c</div>
   </div>
   ```

### Scrolltrigger Horizontal Scroll

1. ```javascript
   import ScrollTrigger from "gsap/ScrollTrigger";
   gsap.registerPlugin(ScrollTrigger);
   
   ScrollTrigger.create({
       scroller: container.value,
       trigger: ".sec1",
       horizontal: true,
       markers: true,
       onEnter: () => console.log("onEnter"),
       onLeave: () => console.log("onLeave"),
   });
   ```

   