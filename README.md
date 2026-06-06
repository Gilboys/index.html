# index.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gil & Beena | Wedding Invitation</title>

<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;600&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
}

html{
scroll-behavior:smooth;
}

body{
font-family:'Inter',sans-serif;
background:#ffffff;
color:#222;
line-height:1.7;
overflow-x:hidden;
}

section{
padding:80px 24px;
text-align:center;
}

.hero{
height:100vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
background:linear-gradient(to bottom,#fff,#f7f7f7);
}

.hero h1{
font-family:'Cormorant Garamond',serif;
font-size:4rem;
font-weight:600;
}

.hero p{
font-size:1rem;
letter-spacing:2px;
margin-top:10px;
}

.hero-date{
margin-top:20px;
font-size:1.1rem;
}

.scroll{
margin-top:50px;
animation:bounce 2s infinite;
}

@keyframes bounce{
0%,100%{transform:translateY(0);}
50%{transform:translateY(10px);}
}

.section-title{
font-family:'Cormorant Garamond',serif;
font-size:2.5rem;
margin-bottom:20px;
}

.story{
max-width:700px;
margin:auto;
font-size:1.05rem;
}

.countdown{
display:flex;
justify-content:center;
gap:15px;
flex-wrap:wrap;
margin-top:30px;
}

.box{
background:#fafafa;
padding:20px;
border-radius:12px;
min-width:90px;
box-shadow:0 5px 20px rgba(0,0,0,.05);
}

.box span{
display:block;
font-size:2rem;
font-weight:bold;
}

.card{
max-width:700px;
margin:20px auto;
padding:25px;
border-radius:16px;
background:#fafafa;
box-shadow:0 8px 25px rgba(0,0,0,.06);
}

.btn{
display:inline-block;
padding:14px 24px;
background:#222;
color:white;
text-decoration:none;
border-radius:50px;
margin-top:15px;
}

.gallery{
display:grid;
grid-template-columns:1fr 1fr;
gap:15px;
max-width:800px;
margin:auto;
}

.photo{
height:220px;
background:#efefef;
border-radius:14px;
display:flex;
align-items:center;
justify-content:center;
color:#777;
}

form{
max-width:500px;
margin:auto;
display:flex;
flex-direction:column;
gap:12px;
}

input,select{
padding:14px;
border:1px solid #ddd;
border-radius:10px;
font-size:1rem;
}

button{
padding:14px;
border:none;
border-radius:10px;
background:#222;
color:white;
font-size:1rem;
cursor:pointer;
}

.footer{
background:#fafafa;
}

.fade{
opacity:0;
transform:translateY(40px);
transition:all .8s ease;
}

.fade.show{
opacity:1;
transform:translateY(0);
}

.whatsapp{
position:fixed;
bottom:20px;
right:20px;
background:#25D366;
color:white;
padding:14px 18px;
border-radius:50px;
text-decoration:none;
font-weight:bold;
z-index:999;
}

@media(max-width:768px){

.hero h1{
font-size:3rem;
}

.gallery{
grid-template-columns:1fr;
}

.photo{
height:180px;
}
}
</style>
</head>

<body>

<a class="whatsapp"
href="https://wa.me/?text=You're invited to our wedding!"
target="_blank">
Share
</a>

<section class="hero">

<h1>Gil & Beena</h1>

<p>TOGETHER WITH THEIR FAMILIES</p>

<div class="hero-date">
11 July 2026 • 4:00 PM
</div>

<div class="scroll">
↓ Scroll ↓
</div>

</section>

<section class="fade">

<h2 class="section-title">Our Story</h2>

<div class="story">
What began as simple conversations between colleagues
grew into friendship, trust, laughter, and love.

On 21 May 2023, our journey officially began.

Today, with grateful hearts and endless happiness,
we invite you to celebrate the beginning of our forever.
</div>

</section>

<section class="fade">

<h2 class="section-title">
Counting Down To Forever
</h2>

<div class="countdown">

<div class="box">
<span id="days">0</span>
Days
</div>

<div class="box">
<span id="hours">0</span>
Hours
</div>

<div class="box">
<span id="minutes">0</span>
Minutes
</div>

<div class="box">
<span id="seconds">0</span>
Seconds
</div>

</div>

</section>

<section class="fade">

<h2 class="section-title">
Wedding Ceremony
</h2>

<div class="card">

<h3>St. Fathima Church</h3>

<p>Gandhipuram, Coimbatore</p>

<p>
11 July 2026<br>
4:00 PM – 6:00 PM
</p>

<a
class="btn"
href="https://maps.google.com"
target="_blank">
View Location
</a>

</div>

</section>

<section class="fade">

<h2 class="section-title">
Reception & Dinner
</h2>

<div class="card">

<h3>Golden Jubilee Hall</h3>

<p>St. Fathima Church Campus</p>

<p>
6:00 PM Onwards
</p>

</div>

</section>

<section class="fade">

<h2 class="section-title">
Gallery
</h2>

<div class="gallery">

<div class="photo">Photo 1</div>
<div class="photo">Photo 2</div>
<div class="photo">Photo 3</div>
<div class="photo">Photo 4</div>

</div>

</section>

<section class="fade">

<h2 class="section-title">
RSVP
</h2>

<form
action="https://formsubmit.co/gilgabright@gmail.com"
method="POST">

<input type="hidden" name="_subject" value="Wedding RSVP">

<input type="hidden" name="_captcha" value="false">

<input
type="text"
name="Name"
placeholder="Your Name"
required>

<input
type="tel"
name="Phone"
placeholder="Phone Number"
required>

<input
type="number"
name="Guests"
placeholder="Number of Guests"
required>

<select name="Attendance" required>
<option value="">Will you attend?</option>
<option>Yes, I'll be there</option>
<option>Sorry, I can't attend</option>
</select>

<button type="submit">
Submit RSVP
</button>

</form>

</section>

<section class="footer fade">

<h2 class="section-title">
We Can't Wait To Celebrate With You
</h2>

<p>
11 July 2026
</p>

<br>

<h3>Gil ❤️ Beena</h3>

<br>

<p>
"The missing piece of our lives became each other."
</p>

</section>

<script>

const weddingDate =
new Date("July 11, 2026 16:00:00").getTime();

setInterval(() => {

const now = new Date().getTime();

const gap = weddingDate - now;

const days =
Math.floor(gap/(1000*60*60*24));

const hours =
Math.floor(
(gap%(1000*60*60*24))
/
(1000*60*60)
);

const minutes =
Math.floor(
(gap%(1000*60*60))
/
(1000*60)
);

const seconds =
Math.floor(
(gap%(1000*60))
/
1000
);

document.getElementById("days").innerText = days;
document.getElementById("hours").innerText = hours;
document.getElementById("minutes").innerText = minutes;
document.getElementById("seconds").innerText = seconds;

},1000);

const observer =
new IntersectionObserver(entries=>{

entries.forEach(entry=>{

if(entry.isIntersecting){
entry.target.classList.add("show");
}

});

});

document
.querySelectorAll(".fade")
.forEach(el=>observer.observe(el));

</script>

</body>
</html>
