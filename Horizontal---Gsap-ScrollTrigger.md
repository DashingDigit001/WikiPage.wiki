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
       console.log(
         container.value.offsetLeft,
         container.value.scrollWidth,
         container.value.scrollLeft
       );
       e.preventDefault();
       gsap.to(container.value, {
         scrollLeft: container.value.scrollLeft + e.deltaY * 2,
       });
     });
   });
   ```

3. html 加入

   ```html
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

   