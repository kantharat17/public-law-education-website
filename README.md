# public-law-education-website
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ศูนย์ความรู้กฎหมายมหาชน</title>

<style>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    background-color: #f4f6f9;
    color: #333;
}

header {
    background: #1e3a8a;
    color: white;
    padding: 20px;
    text-align: center;
}

nav {
    background: #111827;
    padding: 10px;
    text-align: center;
}

nav a {
    color: white;
    margin: 15px;
    text-decoration: none;
    font-weight: bold;
}

section {
    padding: 40px;
    max-width: 900px;
    margin: auto;
}

h2 {
    color: #1e3a8a;
}

footer {
    background: #111827;
    color: white;
    text-align: center;
    padding: 15px;
}

button {
    padding: 10px 15px;
    background: #2563eb;
    color: white;
    border: none;
    cursor: pointer;
}

button:hover {
    background: #1d4ed8;
}
</style>
</head>

<body>

<header>
    <h1>ศูนย์รวมความรู้กฎหมายมหาชน</h1>
    <p>สำหรับนักศึกษานิติศาสตร์</p>
</header>

<nav>
    <a href="#principles">หลักกฎหมายมหาชน</a>
    <a href="#power">อำนาจรัฐ</a>
    <a href="#cases">คดีสำคัญ</a>
    <a href="#quiz">แบบทดสอบ</a>
</nav>

<section id="principles">
    <h2>หลักกฎหมายมหาชน</h2>
    <p>กฎหมายมหาชนเป็นกฎหมายที่กำหนดความสัมพันธ์ระหว่างรัฐกับประชาชน 
    เน้นการใช้อำนาจรัฐอย่างชอบด้วยกฎหมายและตรวจสอบได้</p>
</section>

<section id="power">
    <h2>อำนาจและการตรวจสอบอำนาจรัฐ</h2>
    <p>อำนาจรัฐแบ่งเป็น 3 ฝ่าย ได้แก่ นิติบัญญัติ บริหาร และตุลาการ 
    ซึ่งมีระบบถ่วงดุลอำนาจ (Checks and Balances)</p>
</section>

<section id="cases">
    <h2>ตัวอย่างคดีสำคัญ</h2>
    <p>คดีปกครองเกี่ยวกับการใช้อำนาจโดยมิชอบของเจ้าหน้าที่รัฐ 
    ซึ่งศาลสามารถเพิกถอนคำสั่งทางปกครองได้</p>
</section>

<section id="quiz">
    <h2>แบบทดสอบความรู้</h2>
    <p>กฎหมายมหาชนเกี่ยวข้องกับความสัมพันธ์ระหว่างใคร?</p>
    <button onclick="showAnswer()">ดูคำตอบ</button>
    <p id="answer"></p>
</section>

<footer>
    © 2026 Public Law Education Website | Created with AI Assistance
</footer>

<script>
function showAnswer() {
    document.getElementById("answer").innerHTML = 
    "คำตอบ: ความสัมพันธ์ระหว่างรัฐกับประชาชน";
}
</script>

</body>
</html>
