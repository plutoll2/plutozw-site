<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>PLUTO ZW | IT & ICT Services</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
scroll-behavior:smooth;
}

body{
font-family:Arial,sans-serif;
color:white;

background:
linear-gradient(
rgba(0,0,0,0.30),
rgba(0,0,0,0.45)),
url('background.jpg');

background-size:cover;
background-position:center 20%;
background-repeat:no-repeat;
background-attachment:fixed;

overflow-x:hidden;
}

.hero{
min-height:100vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
padding:40px 20px;

background:rgba(0,0,0,0.18);
backdrop-filter:blur(1px);
}

/* TITLE */

.hero h1{
font-size:90px;
font-weight:900;
letter-spacing:5px;
margin-bottom:15px;

text-shadow:
0 0 10px #00ffee,
0 0 25px #00ffee,
0 0 45px #00ffee;
}

.tagline{
font-size:26px;
font-weight:bold;
color:#00ffee;
margin-bottom:20px;

text-shadow:
0 0 10px #00ffee;
}

/* DESCRIPTION */

.hero p{
max-width:950px;
font-size:22px;
line-height:1.9;
color:#f1f1f1;
margin-top:10px;

text-shadow:0 0 10px black;
}

/* STATS */

.stats{
margin-top:40px;

display:flex;
gap:25px;
flex-wrap:wrap;
justify-content:center;
}

.stat-box{
background:rgba(0,0,0,0.45);
padding:25px;
border-radius:20px;
width:260px;

border:1px solid rgba(0,255,238,0.25);

box-shadow:
0 0 15px rgba(0,255,238,0.12);
}

.stat-box h2{
font-size:38px;
color:#00ffee;

text-shadow:
0 0 10px #00ffee;
}

.stat-box p{
font-size:17px;
margin-top:10px;
line-height:1.8;
}

/* SERVICES */

.services{
margin-top:50px;

display:flex;
gap:25px;
flex-wrap:wrap;
justify-content:center;
}

.service-box{
background:rgba(0,0,0,0.50);
padding:30px;
border-radius:20px;
width:320px;

border:1px solid rgba(0,255,238,0.25);

box-shadow:
0 0 15px rgba(0,255,238,0.12);
}

.service-box h3{
margin-bottom:15px;
font-size:24px;
color:#00ffee;

text-shadow:
0 0 10px #00ffee;
}

.service-box p{
font-size:17px;
line-height:1.9;
}

/* PRICING */

.pricing{
margin-top:55px;

display:flex;
gap:25px;
flex-wrap:wrap;
justify-content:center;
}

.price-box{
background:rgba(0,0,0,0.50);
padding:30px;
border-radius:20px;
width:330px;

border:1px solid rgba(0,255,238,0.25);

box-shadow:
0 0 15px rgba(0,255,238,0.12);
}

.price-box h3{
margin-bottom:15px;
font-size:24px;
color:#00ffee;

text-shadow:
0 0 10px #00ffee;
}

.price-box p{
line-height:1.9;
font-size:17px;
}

/* REVIEWS */

.reviews-title{
margin-top:60px;
font-size:32px;
font-weight:bold;
color:#00ffee;

text-shadow:
0 0 10px #00ffee;
}

.rating{
margin-top:15px;
font-size:24px;
font-weight:bold;
color:gold;

text-shadow:
0 0 10px gold;
}

.reviews{
margin-top:40px;

display:flex;
gap:25px;
flex-wrap:wrap;
justify-content:center;
}

.review-box{
background:rgba(0,0,0,0.50);

padding:25px;
border-radius:20px;
width:320px;

border:1px solid rgba(0,255,238,0.25);

box-shadow:
0 0 15px rgba(0,255,238,0.12);
}

.review-box p{
font-size:16px;
line-height:1.8;
color:#f1f1f1;
}

.review-box h4{
margin-top:18px;
color:#00ffee;
}

/* BUTTONS */

.buttons{
margin-top:40px;
}

.btn{
padding:16px 38px;
margin:12px;

border:none;
border-radius:40px;

background:#00ffee;
color:black;

font-size:16px;
font-weight:bold;

cursor:pointer;
transition:0.35s;
}

.btn:hover{
transform:translateY(-4px) scale(1.05);

box-shadow:
0 0 15px #00ffee,
0 0 35px #00ffee;
}

a{
text-decoration:none;
}

/* LEADERSHIP */

.founder{
margin-top:40px;
font-size:24px;
font-weight:bold;
color:#00ffee;

text-shadow:
0 0 10px #00ffee,
0 0 20px #00ffee;
}

/* CONTACT */

.contact{
margin-top:30px;
font-size:19px;
line-height:1.8;

text-shadow:0 0 10px black;
}

/* FOOTER */

.footer{
margin-top:50px;
font-size:14px;
color:#ddd;

text-shadow:0 0 8px black;
}

/* MOBILE */

@media(max-width:768px){

body{
background-position:center top;
}

.hero h1{
font-size:55px;
}

.tagline{
font-size:20px;
}

.hero p{
font-size:18px;
}

.founder{
font-size:20px;
}

.btn{
width:90%;
max-width:320px;
}

}

</style>
</head>

<body>

<section class="hero">

<h1>PLUTO ZW</h1>

<div class="tagline">
Innovating Digital Excellence Since 2024
</div>

<p>
PLUTO ZW is a trusted IT & ICT solutions brand focused on
delivering modern digital services for businesses,
startups, creators, and individuals across the world.
</p>

<p>
We specialize in secure website development,
professional coding solutions, cybersecurity support,
IT troubleshooting, branding, and digital innovation
designed to help clients grow safely and confidently
in today’s technology-driven world.
</p>

<p>
Our mission is to provide reliable, affordable,
and high-quality technology solutions while building
long-term relationships based on trust,
professionalism, innovation, and client satisfaction.
</p>

<!-- STATS -->

<div class="stats">

<div class="stat-box">
<h2>3000+</h2>
<p>
Clients, users, and businesses reached through
our digital solutions, IT services, and online support.
</p>
</div>

<div class="stat-box">
<h2>2024</h2>
<p>
Founded with a vision to empower businesses
and individuals through secure and innovative technology.
</p>
</div>

<div class="stat-box">
<h2>24/7</h2>
<p>
Reliable customer support and technical assistance
available for clients whenever needed.
</p>
</div>

<div class="stat-box">
<h2>99%</h2>
<p>
Commitment to quality, client satisfaction,
professional service delivery, and secure solutions.
</p>
</div>

<div class="stat-box">
<h2>GLOBAL</h2>
<p>
Providing IT & ICT services for clients across
Africa, the UK, Europe, and international markets.
</p>
</div>

<div class="stat-box">
<h2>SECURE</h2>
<p>
Focused on privacy, cybersecurity awareness,
safe digital practices, and trusted client relationships.
</p>
</div>

</div>

<!-- SERVICES -->

<div class="services">

<div class="service-box">
<h3>🌐 Website Development</h3>

<p>
Professional websites for businesses,
brands, startups, e-commerce stores,
portfolios, and online platforms.
</p>

</div>

<div class="service-box">
<h3>🔐 Cybersecurity</h3>

<p>
Security awareness, digital protection,
website hardening, privacy consulting,
and cybersecurity guidance.
</p>

</div>

<div class="service-box">
<h3>💻 IT & Coding Solutions</h3>

<p>
Custom coding projects, troubleshooting,
technical support, automation systems,
and software solutions.
</p>

</div>

<div class="service-box">
<h3>🎨 Branding & Design</h3>

<p>
Logo design, business branding,
UI/UX design, social media setup,
and digital identity solutions.
</p>

</div>

<div class="service-box">
<h3>☁️ Hosting & Cloud Solutions</h3>

<p>
Domain setup, hosting configuration,
cloud integration, website deployment,
and server support services.
</p>

</div>

<div class="service-box">
<h3>📈 Business Growth Solutions</h3>

<p>
SEO optimization, business automation,
e-commerce development, analytics,
and digital growth strategies.
</p>

</div>

</div>

<!-- PRICING -->

<div class="pricing">

<div class="price-box">

<h3>🇬🇧 UK & EUROPE</h3>

<p>
Website Development — £120 / €140<br>
Cybersecurity Services — £80 / €95<br>
IT Support & Troubleshooting — £50 / €60<br>
Custom Coding Solutions — £100+
</p>

</div>

<div class="price-box">

<h3>🌍 AFRICA & INTERNATIONAL</h3>

<p>
Website Development — $80<br>
Cybersecurity Services — $50<br>
IT Support & Troubleshooting — $30<br>
Custom Coding Solutions — $70+
</p>

</div>

</div>

<!-- REVIEWS -->

<div class="reviews-title">
Trusted By Clients Worldwide
</div>

<div class="rating">
★★★★☆ 4.2/5 Client Satisfaction
</div>

<div class="reviews">

<div class="review-box">
<p>
“PLUTO ZW transformed our online presence with a
professional business website and reliable support.
The team was fast, responsive, and easy to work with.”
</p>

<h4>— UK Business Client 🇬🇧</h4>
</div>

<div class="review-box">
<p>
“Excellent cybersecurity guidance and strong technical skills.
We felt safe and confident throughout the entire process.”
</p>

<h4>— European Client 🇪🇺</h4>
</div>

<div class="review-box">
<p>
“Affordable professional services with impressive quality.
PLUTO ZW helped our startup grow digitally and reach more customers.”
</p>

<h4>— African Startup Founder 🌍</h4>
</div>

<div class="review-box">
<p>
“Professional communication, modern solutions,
and fast delivery. Highly recommended for businesses
looking for trusted IT & ICT services.”
</p>

<h4>— International Client 🌐</h4>
</div>

</div>

<!-- BUTTONS -->

<div class="buttons">

<a href="mailto:plutozw@gmail.com">
<button class="btn">
EMAIL US
</button>
</a>

<a href="https://wa.me/447539763638">
<button class="btn">
WHATSAPP
</button>
</a>

</div>

<!-- LEADERSHIP -->

<div class="founder">
Founder & CEO: PLUTO DROGBA ERIC<br>
aka Smurkio, The Voice
</div>

<div class="founder" style="font-size:20px; margin-top:15px;">
Managing Director: Michael Makombe
</div>

<div class="founder" style="font-size:20px; margin-top:15px;">
Executive Operations Director: Makalynn Makatendeka Ranga
</div>

<!-- CONTACT -->

<div class="contact">
+447539763638<br>
+447909533841<br>
plutozw@gmail.com
</div>

<!-- FOOTER -->

<div class="footer">
© 2026 PLUTO ZW — All Rights Reserved
</div>

</section>

</body>
</html>
