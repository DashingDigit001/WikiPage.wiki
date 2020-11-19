# 如何建置MDWIKI

## 簡介

### 語言 : Markdown

### 主旨 :

如何在內網IIS中建立可共享的Wikipedia

[參考網址](http://dynalon.github.io/mdwiki/#!index.md)



## 快速開始

### 環境建立

- 到MDWIKI官網下載[mdwiki release](https://github.com/Dynalon/mdwiki/releases)

### 專案建立

- 解壓縮release資料夾, 取得裡面的mdwiki.html
- 建立自己的md文件
- 將md文件與mdwiki.html放置於同一位置
- 放置於IIS位置
- 使用mdwiki.html#!<MD_NAME>.md的方式讀取網址



## 使用範例

1. 建立example.md檔案
2. 其中輸入

```markdown
# 這是範例
## 這是副標題
## 這是副標題2
### 這是副副標題
```

3. 將mdwiki.html與example.md放置到C:\inetpub\wwwroot
4. 輸入網址http://localhost/mdwiki.html#!example.md



## 佈署

將mdwiki.html與所有的md檔案放置進入IIS即可