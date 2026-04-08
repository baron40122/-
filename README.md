# 個人主頁開發
## 內容簡介
### <head> 設定網頁頭部資料
1.用`meta`標籤寫入關鍵字搜索和描述
```html
<meta name="keywords" content="外掛大帝"/>
<meta name="description" content="大帝聯絡資訊" />
```
2.創建網站標題
```html
<title>大帝聯絡資訊</title>
```
3.用`link`標籤連結外部 CSS
```html
<link rel="stylesheet" href="css/main.css">
```
### `<body>`網頁主體內容
1.用`<audio>`屬性搭配js產生當鼠標被點擊後自動播放音樂，並內置style設置背景圖片
```html
<audio id="background-music" src="https://link.appstoretw.com/6fbecfe6544707b.mp3" preload="auto" loop></audio>
<script src="play-music.js"></script>
<style>
    body {
      background: url("https://i.imgur.com/ujvv7Vi.jpeg");
    }
</style>    
```
2.使用`h1`和`img`設置主標題、頭像、台灣國旗圖片
```html    
 <div class="panel-main__inner panel-inverted">
 <div class="panel-main__content">    
<img src="https://i.imgur.com/kJU6FPG.jpeg" width="150" alt="LOGO" class="panel-cover__logo logo">
<h1 class="panel-cover__title panel-title">大帝
<img src="https://i.imgur.com/XyenWff.png" alt="Icon" style="height: 1em; vertical-align: middle;">
</h1>
 <span class="panel-cover__subtitle panel-subtitle">
<hr class="panel-cover__divider">
<p class="panel-cover__description">IOS DEVELOPER</p>
<hr class="panel-cover__divider"> 
<p class="panel-cover__description">ImGui::Text("hack for life");</p>
  <p class="footer">Copyright © 2024 大帝 </p>  
```          
3.用hr分隔行距，並創建兩行座右銘以及頁角copyright
  ```html    
 <div class="panel-cover__subtitle panel-subtitle">
  <hr class="panel-cover__divider">
  <p class="panel-cover__description">IOS DEVELOPER</p>
  
  <hr class="panel-cover__divider"> 
  <p class="panel-cover__description">ImGui::Text("hack for life");</p>
  
  <p class="footer">Copyright © 2024 大帝</p> 
</div> 
  ```    
4.使用ul與li建立清單，並用CSS美化超連結的背景樣式，
 ```html      
         <li class="navigation__item">
    <a href="https://t.me/fuckav666" style="display: flex; align-items: center;">
        <img src="https://i.imgur.com/aWiEwmQ.png" alt="Icon" style="width: 24px; height: 24px; border-radius: 50%; margin-right: 8px;">
        <i class="fab fa-facebook-messenger"></i>
        <span>telegram</span>
    </a>
</li>

<li class="navigation__item">
    <a href="https://www.facebook.com/profile.php?id=100071983112467" style="display: flex; align-items: center;">
        <img src="https://i.imgur.com/2HmvQxx.png" alt="Icon" style="width: 24px; height: 24px; border-radius: 50%; margin-right: 8px;">
        <i class="fab fa-facebook-messenger"></i>
        <span>facebook</span>
    </a>
</li>
```
``` CSS
 /* 讓按鈕水平橫向排列 */    
.navigation__item {
  display: inline-block;
  margin: 5px 1px 0 0;
  line-height: 1em; }
  /* 膠囊型按鈕與動態懸停準備 */  
  .navigation__item a {
    display: block;
    position: relative;
    border-color: #FFF;
    color: #FFF;
    opacity: .8;
    transition:all .3s }
     /* 鼠標懸停(Hover)時填滿藍色 */
    .navigation__item a:hover {
      color: #FFF;
      background:#6699CC;
      border-color: #6699CC;
      opacity: 1;
      transition:all .3s; }
 ```    
5.使用兩種CSS樣式達到霧化背景圖效果
``` CSS 
 /*讓遮罩層覆蓋整個畫面*/    
.panel-cover--overlay {
  display: block;
  position: absolute;
  z-index: 0;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
}
/*使用 RGBA 半透明與線性漸層到背景霧化效果 */   
.cover-slate {
  background-color: rgba(60, 91, 147, 0.6);
  background-image: -webkit-linear-gradient(-410deg, rgba(61, 66, 96, 0.0) 20%, rgba(21, 23, 34, 0.8));
  background-image: linear-gradient(140deg,rgba(61, 66, 96, 0.0) 20%, rgba(21, 23, 34, 0.8)); }
```
