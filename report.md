### 參考資料
https://zhuanlan.zhihu.com/p/25650026
### 玩家出拳
```html
do
{user = parseInt( window.prompt("請出拳：0--石頭；1--剪刀；2--布") );} 
```
### 電腦產生0、1、2的隨機數
```html
while ( !(user==0||user==1||user==2) );
computer = (parseInt(Math.random()*10))%3
```
輸入非 0,1,2，會要求重新輸入
### 判斷玩家出什麼拳
```html
switch ( user )
{
    case 0 : oBox1.innerHTML = ("你出的是:石头</br>");
    break;
    case 1 : oBox1.innerHTML = ("你出的是:剪刀</br>");
    break;
    case 2 : oBox1.innerHTML = ("你出的是:布</br>");
    break;
}
```
### 判斷電腦隨機出的拳
```html
switch ( computer )
{
    case 0 : oBox2.innerHTML = ("電腦出的是:石頭</br>");
    break;
    case 1 : oBox2.innerHTML = ("電腦出的是:剪刀</br>");
    break;
    case 2 : oBox2.innerHTML = ("電腦出的是:布</br>");
    break;
}
```
### 判斷輸贏
```html
res = user - computer;
switch ( res )
{
    case 0 : oBox3.innerHTML = ("勝負：和</br>");
    break;
    case -1 :
    case 2 : oBox3.innerHTML = ("勝負：勝</br>");
    break;
    case 1 :
    case -2 : oBox3.innerHTML = ("勝負：負</br>");
    break;
}
```


