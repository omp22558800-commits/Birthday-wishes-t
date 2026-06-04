<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday My Love ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: Arial, sans-serif;
}

body{
    background: linear-gradient(135deg,#ff4e8a,#6a00ff);
    color:white;
    overflow-x:hidden;
}

/* Floating Hearts */
.hearts{
    position:fixed;
    width:100%;
    height:100%;
    top:0;
    left:0;
    overflow:hidden;
    z-index:-1;
}

.hearts span{
    position:absolute;
    bottom:-50px;
    color:white;
    font-size:25px;
    animation:float 10s linear infinite;
}

@keyframes float{
    0%{
        transform:translateY(0) scale(0);
        opacity:1;
    }
    100%{
        transform:translateY(-120vh) scale(1.5);
        opacity:0;
    }
}

.container{
    width:90%;
    max-width:900px;
    margin:auto;
    text-align:center;
    padding:30px 0;
}

/* Hero Section */
.hero{
    padding:50px 20px;
}

.hero img{
    width:220px;
    height:220px;
    object-fit:cover;
    border-radius:50%;
    border:6px solid white;
    box-shadow:0 0 20px rgba(255,255,255,0.5);
}

.hero h1{
    font-size:42px;
    margin-top:20px;
}

.hero p{
    margin-top:15px;
    font-size:20px;
    line-height:1.6;
}

/* Gallery */
.gallery{
    margin-top:50px;
}

.gallery h2{
    margin-bottom:20px;
    font-size:32px;
}

.photos{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
    gap:15px;
}

.photos img{
    width:100%;
    border-radius:20px;
    height:250px;
    object-fit:cover;
    transition:0.3s;
}

.photos img:hover{
    transform:scale(1.05);
}

/* Video Section */
.video-section{
    margin-top:60px;
}

video{
    width:100%;
    border-radius:20px;
    margin-top:20px;
}

/* Button */
button{
    margin-top:30px;
    padding:15px 30px;
    border:none;
    border-radius:40px;
    background:white;
    color:#ff2d75;
    font-size:20px;
    cursor:pointer;
    transition:0.3s;
}

button:hover{
    transform:scale(1.1);
}

#surprise{
    display:none;
    margin-top:25px;
    font-size:24px;
    color:#fff;
}

/* Footer */
.footer{
    margin:60px 0 30px;
    font-size:18px;
}

</style>
</head>

<body>

<!-- Floating Hearts -->
<div class="hearts">
    <span style="left:10%; animation-duration:8s;">❤️</span>
    <span style="left:25%; animation-duration:12s;">💕</span>
    <span style="left:40%; animation-duration:10s;">💖</span>
    <span style="left:55%; animation-duration:9s;">❤️</span>
    <span style="left:70%; animation-duration:11s;">💘</span>
    <span style="left:85%; animation-duration:7s;">💕</span>
</div>

<div class="container">

    <!-- Main Photo -->
    <section class="hero">
        <img src="mainphoto.jpg" alt="Her Photo">

        <h1>Happy Birthday My Love ❤️</h1>

        <p>
            Every moment with you is magical.<br>
            Thank you for bringing happiness into my life.<br>
            I wish you endless smiles, love, and success forever.
        </p>

        <button onclick="showSurprise()">Tap for Surprise 🎁</button>

        <div id="surprise">
            I Love You More Than Anything ❤️
        </div>
    </section>

    <!-- Photo Gallery -->
    <section class="gallery">
        <h2>Our Beautiful Memories 📸</h2>

        <div class="photos">
            <img src="photo1.jpg">
            <img src="photo2.jpg">
            <img src="photo3.jpg">
            <img src="photo4.jpg">
        </div>
    </section>

    <!-- Video Section -->
    <section class="video-section">
        <h2>Special Video For You 🎥</h2>

        <video controls>
            <source src="birthdayvideo.mp4" type="video/mp4">
        </video>
    </section>

    <!-- Footer -->
    <div class="footer">
        Made with ❤️ by Your Name
    </div>

</div>

<!-- Background Music -->
<audio autoplay loop>
    <source src="music.mp3" type="audio/mp3">
</audio>

<script>
function showSurprise(){
    document.getElementById("surprise").style.display = "block";
}
</script>

</body>
</html># Birthday-wishes-t
