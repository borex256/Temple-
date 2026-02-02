# Temple
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Kim C — Official Site</title>
<meta name="viewport" content="width=device-width,initial-scale=1.0">

<style>

/* 🔥 Global Styles */
body {
 background: #000;
 color: #fff;
 font-family: Arial, sans-serif;
 margin:0;
 padding:0;
}
header { background: #111; padding:20px; text-align:center; border-bottom:3px solid #c00;}
h1 { color:#e7b400; font-size:3rem; }
a { color:#e7b400; text-decoration:none; }
a:hover { color:#fff; }
.section {padding:40px;}
.container { max-width:1100px; margin:0 auto;}

/* 🛍 Store Grid */
.store-grid {
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
 gap:20px;
 padding:20px 0;
}
.card {
 background: #111;
 border:2px solid #333;
 border-radius:8px;
 padding:15px;
}
.card h3 { color:#c00; }
.card p { font-size:0.9rem; }
.btn-pay {
 background:#e7b400;
 color:#000;
 padding:10px;
 text-align:center;
 display:block;
 border-radius:6px;
 margin-top:10px;
 font-weight:bold;
 cursor:pointer;
}

/* 🎵 Player */
.player {
 background:#111;
 text-align:center;
 padding:20px;
 border-radius:8px;
}

/* 🍿 Gallery */
.gallery-grid {
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(160px,1fr));
 gap:10px;
 margin-top:15px;
}
.gallery-grid img {
 width:100%;
 border-radius:6px;
 border:2px solid #222;
}

/* 🎤 Forms */
form input, form textarea {
 width:100%; padding:10px;
 margin:5px 0; border-radius:6px;
 border:1px solid #444; background:#000; color:#fff;
}
form button {
 background:#e7b400; border:none; padding:12px;
 font-size:1rem; font-weight:bold; cursor:pointer;
 border-radius:6px;
 margin-top:10px;
}

/* Cookie popup */
.cookie-banner {
 position:fixed; bottom:20px; left:20px; right:20px;
 background:#222; padding:15px; border:2px solid #444;
 display:flex; justify-content:space-between;
 align-items:center; border-radius:8px;
}
.cookie-banner button {
 background:#e7b400; color:#000; padding:8px 12px;
 border:none; border-radius:6px; cursor:pointer;
 font-weight:bold;
}

</style>
</head>

<body>

<header>
 <h1>Kim C | Sound Box Records</h1>
 <p>Artist • Producer • Mentor • Vocal Trainer</p>
</header>

<div class="container">

<!-- 🎧 About -->
<section class="section" id="about">
 <h2>About Kim C</h2>
 <p><strong>Kamoga Hakim</strong>, known as <em>Kim C</em>, is a Ugandan musician, songwriter, and producer based in Kibuli, Kampala. He runs <strong>Sound Box Records</strong> and offers music production, vocal training, mentorship, and songwriting services.</p>
 <p><strong>Students: </strong>Temperature Touch, True Ice Pro, Rapking Pan The Beat, and more.</p>
</section>

<!-- 🛍 Store -->
<section class="section" id="store">
 <h2>Store</h2>
 <div class="store-grid">

 <!-- BEATS -->
 <div class="card">
   <h3>Beat — Reggae Vibes</h3><p>Genre: Reggae • Price: $5 (≈18,000 UGX)</p>
   <div class="btn-pay">Buy Now</div>
 </div>

 <div class="card">
   <h3>Beat — Dancehall Blaze</h3><p>Genre: Dancehall • Price: $12 (≈44,000 UGX)</p>
   <div class="btn-pay">Buy Now</div>
 </div>

 <div class="card">
   <h3>Beat — Afrobeats Gold</h3><p>Genre: Afrobeat • Price: $20 (≈73,000 UGX)</p>
   <div class="btn-pay">Buy Now</div>
 </div>

 <!-- SONGS -->
 <div class="card">
   <h3>Song — Kandye Ezange (MP3)</h3><p>Price: 150,000 UGX</p>
   <div class="btn-pay">Buy Now</div>
 </div>
 <div class="card">
   <h3>Song — [Another Track]</h3><p>Price: 700,000 UGX</p>
   <div class="btn-pay">Buy Now</div>
 </div>

 </div>
</section>

<!-- 🎵 Player -->
<section class="section" id="music">
 <h2>Listen</h2>
 <div class="player">
   <audio controls style="width:100%;">
     <source src="song1.mp3" type="audio/mpeg">
     Your browser does not support audio.
   </audio>
   <p>Released Songs: Kandye Ezange, [Track 2], [Track 3]</p>
 </div>
</section>

<!-- 🎤 Services -->
<section class="section" id="services">
 <h2>Services</h2>
 <ul>
   <li>Music Production</li>
   <li>Vocal Training</li>
   <li>Song Writing</li>
   <li>Music Mentorship</li>
   <li>Beat Licensing</li>
 </ul>
</section>

<!-- 📩 Booking -->
<section class="section" id="booking">
 <h2>Book Studio / Services</h2>
 <form>
   <input type="text" placeholder="Your Name">
   <input type="email" placeholder="Email">
   <textarea placeholder="Details (Date, Time, Service)"></textarea>
   <button>Submit Booking</button>
 </form>
</section>

<!-- 📸 Gallery -->
<section class="section" id="gallery">
 <h2>Gallery</h2>
 <div class="gallery-grid">
   <img src="kimc1.jpg" alt="Kim C Photo 1">
   <img src="kimc2.jpg" alt="Kim C Photo 2">
   <img src="studio.jpg" alt="Sound Box Records">
 </div>
</section>

<!-- 🧠 Lyrics AI Generator -->
<section class="section" id="lyrics-ai">
 <h2>AI Lyrics Generator</h2>
 <p>Get perfect lyrics in any style. <strong>Free trial available!</strong></p>
 <form>
   <input type="text" placeholder="Style (e.g Dancehall, Afrobeat)">
   <textarea placeholder="Theme / Topic"></textarea>
   <button>Generate Lyrics</button>
 </form>
</section>

<!-- 📞 Contact -->
<section class="section" id="contact">
 <h2>Contact</h2>
 <p>Studio: Sound Box Records — Kibuli, Kampala, Uganda</p>
 <p>Call / WhatsApp: <strong>+256757289272</strong></p>
 <p>Produced by: Kingsley Techub</p>
</section>

</div>

<!-- 🍪 Cookie Popup -->
<div class="cookie-banner" id="cookieBanner">
 <span>We use cookies to enhance your experience. Accept?</span>
 <button onclick="acceptCookies()">Accept</button>
</div>

<script>
function acceptCookies(){
 document.getElementById('cookieBanner').style.display='none';
}
</script>

</body>
</html>
