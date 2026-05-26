# barbiedoll
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Barbiedoll ❤️</title>

<style>

body{
margin:0;
font-family:Arial;
background:linear-gradient(135deg,#ff4d88,#6a5cff,#00bfff);
color:white;
text-align:center;
overflow-x:hidden;
}

section{
padding:60px 20px;
}

h1{
font-size:50px;
}

h2{
font-size:35px;
margin-bottom:30px;
}

.gallery img{
width:250px;
height:320px;
object-fit:cover;
margin:10px;
border-radius:20px;
box-shadow:0 0 20px rgba(255,255,255,0.5);
}

video{
width:300px;
border-radius:20px;
margin:15px;
box-shadow:0 0 20px rgba(255,255,255,0.4);
}

.letter{
max-width:800px;
margin:auto;
font-size:20px;
line-height:1.8;
background:rgba(255,255,255,0.1);
padding:30px;
border-radius:20px;
}

button{
padding:15px 30px;
border:none;
border-radius:40px;
font-size:18px;
background:white;
color:#ff2e7a;
font-weight:bold;
cursor:pointer;
}

</style>

</head>

<body>

<section>

<h1>Happy Birthday Barbiedoll ❤️</h1>

<p>
Made with love by Himanshu ✨
</p>

<button onclick="playMusic()">🎵 Play Music</button>

<audio id="music">
<source src="song.mp3" type="audio/mp3">
</audio>

</section>

<section>

<h2>Our Cute Memories 📸</h2>

<div class="gallery">

<img src="photo1.jpg">
<img src="photo2.jpg">
<img src="photo3.jpg">
<img src="photo4.jpg">

</div>

</section>

<section>

<h2>Special Videos 🎥</h2>

<video controls>
<source src="video1.mp4" type="video/mp4">
</video>

<video controls>
<source src="video2.mp4" type="video/mp4">
</video>

</section>

<section>

<h2>Letter For You 💌</h2>

<div class="letter">

Dear Barbiedoll ❤️

You are the most beautiful part of my life.
Every moment with you feels magical.

Thank you for your love,
your care,
your smile,
and your presence.

I made this little world only for you.

Happy Birthday my love ❤️

Forever Yours,
Himanshu ✨

</div>

</section>

<script>

function playMusic(){
document.getElementById("music").play();
}

</script>

</body>
</html>