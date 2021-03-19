# 網頁設計第二週練習筆記
## HTML Styles & Forms 
```
<!-- These paragraphs is a simple questionnaire -->
<!DOCTYPE html>
<html>
<body>
<h2>Questionnaire</h2><br>

<body style="background-color:#A6FFFF;">
<body style="font-family:Georgia;">


<form action="/action_page.php">
  <label for="fname">First name:</label><br>
  <input type="text" id="fname" name="fname" value=""><br>
  <label for="lname">Last name:</label><br>
  <input type="text" id="lname" name="lname" value=""><br><br><br>
  
  <label for="fname">Gender:</label><br>
  <input type="radio" id="male" name="gender" value="male">
  <label for="male">Male</label><br>
  <input type="radio" id="female" name="gender" value="female">
  <label for="female">Female</label><br>
  <input type="radio" id="other" name="gender" value="other">
  <label for="other">Other</label><br><br>
  
  <label for="fname">Interest:</label><br>
  <input type="checkbox" id="vehicle1" name="vehicle1" value="Fish">
  <label for="vehicle1"> Fishing</label><br>
  <input type="checkbox" id="vehicle2" name="vehicle2" value="Book">
  <label for="vehicle2"> Reading</label><br>
  <input type="checkbox" id="vehicle3" name="vehicle3" value="Cook">
  <label for="vehicle3"> Cooking</label><br>
  <input type="checkbox" id="vehicle4" name="vehicle4" value="Mountain">
  <label for="vehicle1"> Mountain climbing</label><br>
  <input type="checkbox" id="vehicle5" name="vehicle5" value="Other">
  <label for="vehicle1"> Other</label><br><br><br>
  
   
  <input type="submit" value="Submit">
  
  </form> 


</body>
</html>
```

---
[參考閱讀筆記: w3schools.com](https://www.w3schools.com/html/default.asp)