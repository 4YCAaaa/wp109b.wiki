# 網頁設計第十五週練習筆記

## Responsive Web Design (RWD)

* 只做一個版本的設計就能讓網頁適應不同大小的解析度自動調整排版
* 在製作網頁時，要注意 :
  *  不應依賴特定的視窗寬度來呈現良好的效果
  *  使用相對寬度值(ex:100%)
  *  減少網頁的水平滾動或需要縮小才可以查看整個網頁以增加良好的使用體驗

## Grid-View

* 頁面被分為多個列(網格)，使設計網頁變得容易
* 12列的響應式網格視圖，可以更好的控製網頁個元素佈局
* Media query :
  *  Add a Breakpoint : 在斷點的地方讓網頁的特定部分依照顯示螢幕尺寸有不同顯示(圖一)
  *  Hide Elements With Media Queries : 隱藏不同屏幕尺寸上的元素
  *  Orientation: Portrait / Landscap : 根據瀏覽器的方向更改頁面的佈局
  *  Change Font Size : 不同尺寸的顯示器上更改元素的字體大小

 ![](https://www.w3schools.com/css/rwd_desktop.png)![](https://www.w3schools.com/css/rwd_phone.png)![](https://www.w3schools.com/css/rwd_tablet.png) (圖一)(來源:[w3schools.RWD](https://www.w3schools.com/css/css_rwd_mediaqueries.asp))

* Images :
  * Dwidth Property : 圖像將有可適性的放大與縮小
  *  max-width Property : 圖像在必要時縮小，但永遠不會放大到大於其原始尺寸
  *  Different Images for Different Devices : 可以使用 Media query 在不同設備上顯示不同的圖像

## Grid

* Grid Layout : 帶有行和列，可以無需使用浮動和定位，通常會搭配div來做使用
* Grid Container : 由放置在列和行內的網格項組成
  *  grid-template-columns : 定義了的列數，並且可以定義每列的寬度
  *  grid-template-rows : 定義了每行的高度，每個值定義相應行的高度
  *  justify-content : 對齊容器內的整個網格
  *  align-content : 垂直對齊容器內的整個網格
* Grid Item : 指定物體位置
  *  Child Elements (Items)
  *  The grid-column Property: 定義了放置項目的列，項目的開始位置和項目的結束位置-span
  *  The grid-row Property: 定義了放置項目的行，項目的開始位置和項目的結束位置-span
  *  Naming Grid Items: 用於為網格項分配名稱
  *  The Order of the Items: 允許將項目放置於任何地方


## [Sass](https://sass-lang.com/)
*  要經過編譯，才可以轉成CSS
*  適合用在大型專案上，比較好對網站做維護或更動


***
[參考閱讀筆記: w3schools.com](https://www.w3schools.com/css/css_rwd_intro.asp)
<br>
[參考閱讀筆記: w3.org](https://www.w3.org/TR/css-grid-1/#intro)
