# javascript 變數與運算子

## 1.資料
<p> javascript 有多種資料<p/> 
<p>分別為:<p/>
<p>數字:15; 15.2;<p/> 
<p>字串:"你好";<p/> 
<p>布林值:true;  false;<p/> 

## 2.變數
資料放進變數前，需先宣告變數

```html

var x; //變數x目前是沒有資料存取
var x=3; //將3存入x中

```

## 3.運算子
<p>廣義來說，對程式有動作都算運算<p/>

```html

var result=15*15;
alert(result); //result=255

result+1; //result++;
alert(result); //result=256

result=4>3;
alert(result); //true

result=4<3;
alert(result); //false

result=4==3;
alert(result); //false

```

## 範例

輸入:prompt(提示語，預設值)->程式運算->輸出 alert(資料);

```html

var n1=prompt("請輸入數字","");
var n2=prompt("請輸入數字","");
var result=n1*n2;
alert(result);

```