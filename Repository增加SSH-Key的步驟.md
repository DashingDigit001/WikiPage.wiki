1. 進入bash
2. 輸入```ssh-keygen -t rsa -b 4096 -C "<Github帳號>@gmail.com"```  
(如果此電腦被人使用，則需要進一步passphrase的保護，如不需要跳過此步驟)

3. 到預設位置取得id_rsa.pub (e.g. C:\Users\<當前使用者>\.ssh)
4. 到github setting裡面的SSH & GPG KEY選擇new SSH Key
5. 完整貼上id_rsa.pub的內容

- 如果是第一次使用SSH，要在bash中輸入
ssh-keyscan github.com >> ~/.ssh/known_hosts

## 目的
2021/8 後無法使用帳號密碼來進行倉庫的push和pull, 必須使用SSH Key進行身分驗證。