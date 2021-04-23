# 網頁設計第四週練習筆記(Part 1)
## CSS閱讀筆記
- CSS 用來改變的字體、顏色、字型大小、間距、拆分成多欄．．．．．．等外型，或是加入動畫和其他裝飾
- 註解 : /\*....\*/

- Internal CSS : head元素中加入style元素以定義樣式表(可指定多個規則，以;分開)

- External CSS : 可獨立成一個檔案

- 使用html link連結(herf)載入

    - import敘述:@import url("相對路徑/絕對路徑")

- 以style屬性定義的樣式，優先權最高(後出現設定覆蓋先前設定)

- 規則:h3{color:purple;} selector{property:value;} {}=declaration

- Selector(以Specificity決定實際套用樣式):

  - 元素選擇器(type Selector):html元素為選擇對象 ex:h3

  - 類別選擇器(Class Selector):html元素中可用class="類別方式"將元素設定在一個特定的類別(類別名稱可自訂)，後在CSS中可用 .類別名稱

    - 兩種選擇器可以混用:元素名稱.類別名稱

  - 識別碼選擇器(ID Selector):搭配id屬性設定識別碼  #識別碼名稱

  - 組合選擇器:以表示[後代]或[相鄰]關係的元素

    - Descendant

    - Child

    - Adjacent

  - 虛擬類別(Pseudo Class):表示某種狀態或是符合某特定條件(ex:次序)的元素  :虛擬類別名稱

- 字型屬性簡寫: font-style值 font-weight值 font-size值 font-family值 <=不可換順序

- 背景圖案指定: background-image:url(圖檔路徑)

- 背景圖案簡寫: 屬性值可自由排列，以空白(換行)隔開

- 四邊框線樣式順序:上右下左 水平垂直

- 清單樣式:
  - list-style-type:樣式

  - list-style-image:圖案(.gif也可使用)

  - list-style-position:位置
  
- CSS BOX Model(外->內)

  - margin:邊界

     - 只可設定寬度，無法設定顏色樣式

  - border:框線
  
  - padding:內距(元素內容與框線間留白部分)

     - 只可設定寬度，無法設定顏色樣式

  - content area:元素內容的文字或圖片

- 區塊元素預設為上而下依序排列[div為區塊元素]

- 行內元素由左至右排列[span為行內元素]

- 控制元素定位:

  - float屬性:製造文繞圖效果
  
  - clear屬性:限制區塊左右有無float區塊

  - position屬性:指定區塊定位方式

     - static:預設值
  
     - relative:指定相對位置(依預設方式將區塊排好位置)

         - top right bottom left

     - absolute:指定絕對位置
   
         - 區塊在載入網頁時顯示指定位置，捲動網頁內容，區塊會隨之捲動

     - fixed:區塊會固定在瀏覽器視窗畫面上

         - 捲動網頁內容時，fixed區塊仍會停留在視窗上固定位置

- 多欄版面設定

---
[網頁程式設計的16堂課](https://www.books.com.tw/products/0010711583?gclid=CjwKCAiA4rGCBhAQEiwAelVtiz2f6GdrNlTPKHHPUdN0srMgnwZImkMBiAFUyKth5RPHuYOcKZSE8xoCWboQAvD_BwE)

[CSS閱讀: w3schools.com](https://www.w3schools.com/html/default.asp)