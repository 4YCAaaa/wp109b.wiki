# 網頁設計第四週練習筆記-2
## CSS Transition Property & Transition + Transformation
```
<!DOCTYPE html>
<html>
<head>
<style>
button {
  background-color: #f44336; /*紅*/
  border: none;
  color: white;
  padding: 15px 30px;
  text-align: center;
  text-decoration: none;
  display: inline-block;
  font-size: 16px;
  margin: 4px 2px;
  cursor: pointer;
  border-radius: 10px;
}

.button2 {background-color: #FFFFFF;border: 2px solid #FF8000;color: black;} /*橘*/
.button3 {background-color: #FFFF37;} /*黃*/
.button4 {background-color: #FFFFFF;border: 2px solid #9AFF02; color: black;} /*綠*/ 
.button5 {background-color: #0080FF;} /*藍*/
/*長條奔跑*/
.A {
  width: 50px;
  height: 50px;
  background:#DCB5FF;
  transition: width 2s, height 3s;
}

.A:hover {
  width: 200px;
  height: 50px;
}
/*旋轉轉轉轉*/
.B {
  width: 50px;
  height: 50px;
  background:#DCB5FF;
  transition: width 2s, height 2s, transform 2s;
}

.B:hover {
  width: 100px;
  height: 100px;
  transform: rotate(180deg);
}
</style>
</head>
<body>


<button class="button">Red</button>
<button class="button button2">Orange</button>
<button class="button button3">Yellow</button>
<button class="button button4">Green</button>
<button class="button button5">Blue</button>
<div class="A"></div>
<br>
<div class="B"></div>



</body>
</html>
```

---
[參考閱讀筆記: w3schools.com](https://www.w3schools.com/css/default.asp)