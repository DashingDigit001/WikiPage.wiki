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

3. html 加入

   ```html
   <!-- 
     container 這層 div 作為scroll-container 將底下元素包起來，
     設定 flex-col 是讓子元素垂直排序，
     flex-wrap 是當一行不夠裝下所有子元素時就會自動換行，
     加入 overflow-scroll 即可監聽 wheel 事件     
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

   