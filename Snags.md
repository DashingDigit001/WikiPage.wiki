## 移除input在type="number"時的上下箭頭
用type="tel"代替。
input[type="tel"]的value值亦是number，且其沒有type="number"時的上下箭頭，故我們可以用[type="tel"]代替[type="number"]，達到一樣的效果，並通過設置maxlength = "m"限定value值得長度。