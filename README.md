
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>کافه دایان | منوی دیجیتال</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 background:#111;
 color:#fff;
 font-family:Tahoma,sans-serif;
}
header{
 text-align:center;
 padding:35px 15px;
 background:#191919;
 border-bottom:2px solid #c9a34b;
}
h1{color:#d8b15b;font-size:32px}
header p{color:#d8b15b}
.hero{
 text-align:center;
 padding:35px 15px;
}
.hero h2{color:#d8b15b}
.categories{
 display:grid;
 grid-template-columns:repeat(2,1fr);
 gap:12px;
 padding:15px;
}
.category{
 background:#202020;
 border:1px solid #b99548;
 border-radius:12px;
 padding:20px 10px;
 text-align:center;
 color:#e4c36e;
 cursor:pointer;
}
.products{padding:15px}
.product{
 display:flex;
 justify-content:space-between;
 align-items:center;
 background:#202020;
 border-radius:10px;
 padding:15px;
 margin-bottom:10px;
 border-right:3px solid #c9a34b;
}
.price{color:#e4c36e}
h2{color:#d8b15b}
.qr{
 text-align:center;
 padding:25px;
 margin:20px;
 background:#202020;
 border:1px solid #c9a34b;
 border-radius:15px;
}
.qr img{
 width:190px;
 height:190px;
 background:white;
 padding:8px;
 border-radius:8px;
}
footer{
 text-align:center;
 padding:25px;
 color:#d8b15b;
}
button{
 background:#c9a34b;
 border:0;
 border-radius:8px;
 padding:10px 20px;
 cursor:pointer;
}
</style>
</head>
<body>

<header>
<h1>☕ کافه دایان</h1>
<p>DIAN CAFE</p>
</header>

<section class="hero">
<h2>به کافه دایان خوش آمدید</h2>
<p>طعم خوب، لحظه‌های خاص</p>
</section>

<h2 style="text-align:center">دسته‌بندی منو</h2>

<div class="categories">
<div class="category" onclick="showMenu('hot')">☕ قهوه گرم</div>
<div class="category" onclick="showMenu('cold')">🧋 نوشیدنی سرد</div>
<div class="category" onclick="showMenu('cake')">🍰 کیک و دسر</div>
<div class="category" onclick="showMenu('shake')">🥤 شیک</div>
</div>

<section class="products">
<h2 id="menuTitle">منوی قهوه گرم</h2>
<div id="menuItems"></div>
</section>

<section class="qr">
<h2>QR CODE کافه دایان</h2>
<p>برای مشاهده منو، دوربین گوشی را روی بارکد بگیرید.</p>
<img id="qrImage" alt="QR Code منوی کافه">
<p id="qrStatus">پس از انتشار سایت، QR Code فعال می‌شود.</p>
</section>

<footer>
<p>☕ کافه دایان</p>
<p>منتظر دیدار شما هستیم</p>
</footer>

<script>
const menus={
hot:[
["اسپرسو","قیمت را وارد کنید"],
["آمریکانو","قیمت را وارد کنید"],
["کاپوچینو","قیمت را وارد کنید"],
["لاته","قیمت را وارد کنید"]
],
cold:[
["آیس لاته","قیمت را وارد کنید"],
["آیس آمریکانو","قیمت را وارد کنید"],
["آیس موکا","قیمت را وارد کنید"]
],
cake:[
["کیک شکلاتی","قیمت را وارد کنید"],
["چیزکیک","قیمت را وارد کنید"]
],
shake:[
["شیک شکلات","قیمت را وارد کنید"],
["شیک وانیل","قیمت را وارد کنید"]
]
};

function showMenu(type){
 const titles={
 hot:"منوی قهوه گرم",
 cold:"منوی نوشیدنی سرد",
 cake:"منوی کیک و دسر",
 shake:"منوی شیک"
 };
 document.getElementById("menuTitle").textContent=titles[type];
 document.getElementById("menuItems").innerHTML=
 menus[type].map(item=>`
 <div class="product">
 <strong>${item[0]}</strong>
 <span class="price">${item[1]}</span>
 </div>
 `).join("");
}
showMenu("hot");

// QR Code پس از انتشار سایت
if(location.protocol==="https:" || location.protocol==="http:"){
 const address=location.href.split("#")[0];
 document.getElementById("qrImage").src=
 "https://quickchart.io/qr?size=250&text="+
 encodeURIComponent(address);
 document.getElementById("qrStatus").textContent=
 "این کد، آدرس منوی کافه دایان را باز می‌کند.";
}
</script>

</body>
</html>
