<!DOCTYPE html>

<html lang="th">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>HAPPY NEW YEAR 2027</title>

<style>

body {

  margin: 0;

  background: #f5e9dc;

  font-family: Georgia, serif;

  color: #765b50;

  text-align: center;

}

.page {

  display: none;

  max-width: 430px;

  min-height: 80vh;

  margin: 30px auto;

  padding: 30px 20px;

  background: #fffaf2;

  border: 2px solid #d9bca8;

  border-radius: 20px;

}

.page.active {

  display: block;

}

h1 {

  color: #bd7e88;

}

button {

  background: #d99ca5;

  color: white;

  border: 0;

  padding: 13px 22px;

  border-radius: 25px;

  font-size: 16px;

}

</style>

</head>

<body>

<section class="page active" id="page1">

<h1>HAPPY NEW YEAR 2027 ♡</h1>

<p>ถึงปรายฟ้า 💗</p>

<p>มีของขวัญเล็ก ๆ มาให้เธอ</p>

<p>จาก NAMWAN</p>

<button onclick="showPage('page2')">เปิดของขวัญ ♡</button>

</section>

<section class="page" id="page2">

<h1>OUR LITTLE WORLD</h1>

<p>ยินดีต้อนรับเข้าสู่โลกของเรานะ 💗</p>

<button onclick="showPage('page3')">ไปต่อ ♡</button>

</section>

<section class="page" id="page3">

<h1>HAPPY NEW YEAR!</h1>

<p>ขอให้ปี 2027 เป็นปีที่ดีของเธอ</p>

<p>ขอบคุณที่เข้ามาเป็นความสุขนะ</p>

<p>รักนะ 💗</p>

<button onclick="showPage('page1')">กลับหน้าแรก</button>

</section>

<script>

function showPage(id) {

  document.querySelectorAll(".page").forEach(function(page) {

    page.classList.remove("active");

  });

  document.getElementById(id).classList.add("active");

}

</script>

</body>

</html>
