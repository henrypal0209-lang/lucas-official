<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>lucasskye</title>
<style>
/* ===== Reset dan tampilan umum ===== */
* {
margin: 0;
padding: 0;
box-sizing: border-box;
}
body {
margin: 0;
height: 100vh;
overflow: hidden;
font-family: 'Poppins', sans-serif;
color: white;
display: flex;
justify-content: center;
align-items: center;
background: #000;
}
/* ===== Video Background ===== */
.bg-video {
position: fixed;
top: 0;
left: 0;
width: 100%;
height: 100%;
object-fit: cover;
z-index: -2;
}
/* ===== Overlay gelap ===== */
.overlay {
position: fixed;
top: 0;
left: 0;
width: 100%;
height: 100%;
background: rgba(0, 0, 0, 0.4);
z-index: -1;
}
/* ===== Kontainer utama ===== */
.profile {
text-align: center;
z-index: 1;
width: 90%;
max-width: 400px;
}
/* ===== Foto profil ===== */
.profile img {
width: 120px;
height: 120px;
border-radius: 50%;
object-fit: cover;
border: 3px solid white;
margin-bottom: 20px;
}
/* ===== Nama ===== */
.profile h1 {
font-size: 32px;
margin: 0;
font-weight: 600;
letter-spacing: 1px;
}
/* ===== Lokasi ===== */
.location {
font-size: 16px;
color: #ddd;
margin: 8px 0 30px;
display: flex;
align-items: center;
justify-content: center;
gap: 8px;
}
/* ===== Card username ===== */
.card {
background: rgba(255, 255, 255, 0.1);
padding: 10px 20px;
border-radius: 12px;
display: inline-block;
margin-bottom: 20px;
backdrop-filter: blur(10px);
}
.username-info {
display: flex;
align-items: center;
gap: 12px;
}
.username-info img {
width: 45px;
height: 45px;
border-radius: 50%;
border: 2px solid white;
}
.username-text h3 {
font-size: 18px;
margin: 0;
font-weight: 500;
}
.username-text small {
font-size: 12px;
color: #ccc;
margin-top: 2px;
display: block;
}
/* ===== Ikon sosial media ===== */
.social {
display: flex;
justify-content: center;
gap: 25px;
font-size: 24px;
}
.social a {
color: white;
text-decoration: none;
transition: all 0.3s ease;
width: 50px;
height: 50px;
border-radius: 50%;
display: flex;
align-items: center;
justify-content: center;
background: rgba(255, 255, 255, 0.1);
backdrop-filter: blur(10px);
border: 1px solid rgba(255, 255, 255, 0.2);
}
.social a:hover {
background: rgba(255, 255, 255, 0.2);
transform: translateY(-3px);
}
/* Responsive */
@media (max-width: 480px) {
.profile h1 {
font-size: 28px;
}
.social {
gap: 20px;
}
.social a {
width: 45px;
height: 45px;
font-size: 20px;
}
}
</style>
<!-- Ikon FontAwesome -->
<script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script>
</head>
<body>
<!-- ===== Video Background ===== -->
<video autoplay muted loop class="bg-video">
<source src="https://r2.guns.lol/ffef798f-085f-452c-8e42-19920d6f0f42.mp4"
type="video/mp4">
</video>
<!-- ===== Overlay ===== -->
<div class="overlay"></div>
<!-- ===== Konten Utama ===== -->
<div class="profile">
<img
src="https://cdn.discordapp.com/avatars/1363167954241585345/e86ae4c88225a7a181164b97
d12f7ea4.webp" alt="profile">
<h1>lucasskye</h1>
<div class="location">
<i class="fas fa-map-marker-alt"></i>
<span>UK wetan jogja</span>
</div>
<div class="card">
<div class="username-info">
<img
src="https://cdn.discordapp.com/avatars/1363167954241585345/e86ae4c88225a7a181164b97
d12f7ea4.webp" alt="avatar">
<div class="username-text">
<h3>lucas_wah</h3>
<small>last seen 2 hours ago</small>
</div>
</div>
</div>
<div class="social">
<a href="#"><i class="fab fa-roblox"></i></a>
<a href="#"><i class="fab fa-tiktok"></i></a>
<a href="#"><i class="fab fa-spotify"></i></a>
</div>
</div>
<!-- ===== Audio Element ===== -->
<audio id="backgroundAudio" loop autoplay>
<source src="https://r2.guns.lol/c3874ae2-3604-4107-84ea-5609cc09df26.mp3"
type="audio/mp3">
Browser Anda tidak mendukung audio tag.
</audio>
<script>
// Audio langsung nyala tanpa tombol
const audio = document.getElementById('backgroundAudio');
// Set volume
audio.volume = 1;
// Auto play dengan handling error
window.addEventListener('load', function() {
const playAudio = () => {
audio.play().catch(error => {
console.log('Autoplay diblokir, mencoba lagi...');
// Coba lagi setelah interaksi user
document.addEventListener('click', function() {
audio.play();
}, { once: true });
});
};
playAudio();
});
</script>
</body>
</html>
