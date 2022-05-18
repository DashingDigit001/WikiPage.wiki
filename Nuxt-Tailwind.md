# Nuxt3 + Tailwind 3

## 簡介

Nuxt3 中快速加入 Tailwind 3 

## 步驟


1. 安裝 nuxtjs/tailwindcss

   ```bash
   yarn add --dev @nuxtjs/tailwindcss
   ```

2. 修改 nuxt.config

   ```ts
   export default {
     modules: ['@nuxtjs/tailwindcss']
   }
   ```

3. 加入 tailwind.config.js

   ```bash
   npx tailwindcss init
   ```

4. 建立 assets/css/tailwind.css

   ```css
   @tailwind base;
   @tailwind components;
   @tailwind utilities;
   ```

   