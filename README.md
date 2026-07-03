# birthday-gift
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>🎁 Một món quà dành cho cậu</title>

<style>
body{
    margin:0;
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:linear-gradient(135deg,#ff9a9e,#fad0c4,#fbc2eb);
    font-family:Arial,sans-serif;
    overflow:hidden;
}

.box{
    text-align:center;
}

button{
    padding:18px 40px;
    font-size:22px;
    border:none;
    border-radius:50px;
    background:#ff4d6d;
    color:white;
    cursor:pointer;
    transition:.3s;
}

button:hover{
    transform:scale(1.08);
}

.card{
    display:none;
    margin-top:25px;
    background:white;
    padding:30px;
    border-radius:20px;
    max-width:700px;
    box-shadow:0 10px 30px rgba(0,0,0,.25);
    animation:show 1s;
}

@keyframes show{
from{opacity:0;transform:translateY(30px);}
to{opacity:1;transform:translateY(0);}
}

h1{
color:#ff4d6d;
}

p{
font-size:20px;
line-height:1.8;
}
</style>
</head>

<body>

<div class="box">
<button onclick="openGift()">🎁 MỞ QUÀ</button>

<div class="card" id="gift">
<h1>🎂 Chúc mừng sinh nhật! 🎉</h1>

<p>
Hôm nay là ngày đặc biệt của cậu. Nhưng tớ không đủ can đảm để nói trực tiếp với cậu.<br><br>

Thôi thì chúc cậu sinh nhật vui vẻ bên gia đình và bạn bè. Chúc cậu tuổi mới ý nghĩa, hạnh phúc, học giỏi, đạt được những gì cậu mong muốn. Mọi thứ hoàn toàn xứng đáng với nỗ lực của cậu, hãy luôn hết mình với đam mê của mình và hãy giữ gìn sức khỏe nhé.<br><br>

Cuối cùng, chúc cậu hạnh phúc bên người cậu thương. 🥳🥳🥳
</p>

<h2>🎈 Happy Birthday! 🎈</h2>

</div>
</div>

<script>
function openGift(){
    document.querySelector("button").style.display="none";
    document.getElementById("gift").style.display="block";
}
</script>

</body>
</html>
