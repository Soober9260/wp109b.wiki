# 函式

內建函式=>系統預設的
```html
alert("hi");
```
函釋的基礎=>自己設的
```html
function test()		
{ 
    alert("hi"); //函式本體
}
test(); //呼叫函式
```
其他寫法
```html
function test2(message/*參數的名稱*/)
{
    alert(message);
}
test2("hello"); //傳入函式的參數資料
```
整合範例
```html
function getsum(max)
{
    var sum=0;
    var n=1;
    while(n<=max)
    {
        sum+=n;
	n++
    }
    alert(sum);
}
getsum(50);
```
函式創造新的名稱空間
```html
var x=3; //全域空間，全域變數
function test()
{
    var y=5; //區域空間，區域變數
    var x=9;
    alert(x+y);
}
test();=>14
alert(x+y);=>error //外部的程式碼不能用內部的變數
```
