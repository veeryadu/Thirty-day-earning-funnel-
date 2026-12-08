
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#07111f">
<title>Zero to Website Business | AI Academy</title>
<meta name="description" content="30 Days of live practical AI business training. Learn websites, apps, YouTube and AI agency building.">

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
font-family:Inter,sans-serif;
background:#07111f;color:#f4f7ff;
line-height:1.7;overflow-x:hidden
}
:root{
--blue:#4285ff;
--cyan:#36dfff;
--muted:#9aabc1;
--card:#101e31;
--border:#233750;
}
.container{width:90%;max-width:1150px;margin:auto}
a{text-decoration:none;color:inherit}
header{
position:sticky;top:0;z-index:100;
background:#07111feF;
backdrop-filter:blur(18px);
border-bottom:1px solid var(--border)
}
nav{
height:75px;display:flex;
align-items:center;justify-content:space-between
}
.logo{font-size:19px;font-weight:900;letter-spacing:-1px}
.logo span{color:var(--cyan)}
.navlinks{display:flex;align-items:center;gap:25px;font-size:12px;color:var(--muted)}
.navlinks a:hover{color:var(--cyan)}
.navbtn,.btn{
display:inline-block;
background:linear-gradient(100deg,#37dfff,#4285ff);
color:#061321;padding:13px 22px;
border-radius:8px;font-weight:900;
font-size:13px;border:0;cursor:pointer
}
.hero{
padding:100px 0 75px;
background:
radial-gradient(ellipse at 80% 10%,#153b68 0%,transparent 45%),
radial-gradient(ellipse at 15% 70%,#10284b 0%,transparent 40%)
}
.hero-grid{
display:grid;grid-template-columns:1.15fr .85fr;
align-items:center;gap:45px
}
.tag{
display:inline-block;padding:7px 13px;
border:1px solid #36dfff65;
border-radius:30px;color:var(--cyan);
font-size:10px;font-weight:800;letter-spacing:1px
}
h1{
font-size:clamp(39px,5.8vw,68px);
line-height:1.12;letter-spacing:-2.5px;
margin:23px 0;font-weight:900
}
.gradient{
background:linear-gradient(100deg,#36dfff,#75a6ff);
-webkit-background-clip:text;color:transparent
}
.hero p{color:var(--muted);font-size:15px;max-width:580px}
.hero-actions{display:flex;align-items:center;gap:15px;flex-wrap:wrap;margin-top:28px}
.price{font-size:34px;color:var(--cyan);font-weight:900}
.price small{font-size:12px;color:var(--muted);font-weight:500}
.hero-note{font-size:11px!important;margin-top:18px}
.hero-visual{
min-height:390px;position:relative;
border:1px solid #315078;border-radius:22px;
background:linear-gradient(145deg,#142e4b,#091526);
display:flex;align-items:center;justify-content:center;
overflow:hidden;padding:25px
}
.orb{
width:190px;height:190px;border-radius:50%;
background:radial-gradient(circle at 35% 30%,#a7f4ff,#368aff 45%,#07111f 75%);
box-shadow:0 0 80px #238bff65;
}
.float{
position:absolute;background:#152941;
border:1px solid #36516f;
padding:12px 15px;border-radius:10px;
font-size:12px;font-weight:700
}
.f1{top:35px;left:18px}
.f2{bottom:35px;right:15px}
.f3{top:50%;right:8px}
.section{padding:85px 0}
.center{text-align:center}
.heading{max-width:720px;margin:0 auto 42px;text-align:center}
.heading h2{font-size:clamp(28px,4vw,42px);line-height:1.2;font-weight:900}
.heading p{color:var(--muted);font-size:14px;margin-top:13px}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:18px}
.card{
padding:27px;background:linear-gradient(145deg,#12243a,#0c1828);
border:1px solid var(--border);border-radius:15px;
transition:.25s
}
.card:hover{transform:translateY(-5px);border-color:var(--cyan)}
.num{font-size:35px;font-weight:900;color:var(--cyan)}
.week{font-size:10px;color:var(--cyan);font-weight:800;letter-spacing:1px}
.card h3{font-size:21px;margin:9px 0}
.card p{color:var(--muted);font-size:13px}
.card ul{padding-left:19px;margin-top:14px}
.card li{font-size:12px;color:#c3d1e2;margin:6px 0}
.features{display:grid;grid-template-columns:repeat(3,1fr);gap:15px}
.feature{
background:#101e31;border:1px solid var(--border);
padding:22px;border-radius:13px
}
.feature .icon{font-size:26px}
.feature h3{font-size:14px;margin:10px 0}
.feature p{font-size:12px;color:var(--muted)}
.instructor{
display:grid;grid-template-columns:.8fr 1.2fr;
gap:35px;align-items:center;
background:linear-gradient(120deg,#142c49,#0d1929);
border:1px solid #284766;border-radius:20px;padding:30px
}
.photo{
min-height:300px;border-radius:14px;
background:linear-gradient(145deg,#19395c,#101c30);
display:flex;align-items:center;justify-content:center;
text-align:center;color:var(--muted);
padding:20px;font-size:13px
}
.instructor h2{font-size:30px;line-height:1.2;margin:14px 0}
.instructor p{color:var(--muted);font-size:13px}
.roadmap{max-width:780px;margin:auto}
.road{
display:flex;gap:20px;padding:22px 0;
border-bottom:1px solid var(--border)
}
.road b{color:var(--cyan);font-size:25px}
.road p{font-size:12px;color:var(--muted)}
.project-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}
.project{
padding:19px 8px;text-align:center;
border:1px solid var(--border);border-radius:10px;
background:#101e31
}
.project strong{display:block;color:var(--cyan);font-size:22px}
.project span{font-size:10px;color:var(--muted)}
.live{
padding:42px 25px;text-align:center;
background:linear-gradient(120deg,#13395b,#101c30);
border:1px solid #36dfff65;border-radius:18px
}
.live h2{font-size:32px}
.live-time{font-size:36px;font-weight:900;color:var(--cyan);margin:15px}
.enroll{
max-width:700px;margin:auto;padding:40px 25px;
text-align:center;border:1px solid #36dfff75;
border-radius:18px;background:linear-gradient(145deg,#142e4b,#0d1829)
}
.enroll .price{font-size:48px;margin:15px}
.faq{max-width:780px;margin:auto}
details{
background:#101e31;border:1px solid var(--border);
border-radius:10px;padding:17px;margin:10px 0
}
summary{font-size:13px;font-weight:700;cursor:pointer}
details p{font-size:12px;color:var(--muted);margin-top:12px}
footer{
border-top:1px solid var(--border);
padding:35px 0;text-align:center;color:var(--muted);font-size:11px
}
.sticky{display:none}
@media(max-width:750px){
.hero-grid,.instructor{grid-template-columns:1fr}
.hero{padding:65px 0}
.hero-visual{min-height:260px}
.navlinks{display:none}
.grid{grid-template-columns:1fr}
.features{grid-template-columns:1fr 1fr}
.project-grid{grid-template-columns:repeat(2,1fr)}
.section{padding:60px 0}
.sticky{
display:block;position:fixed;bottom:0;left:0;
width:100%;padding:10px 15px;
background:#07111ff5;border-top:1px solid var(--border);
z-index:99
}
.sticky .btn{display:block;text-align:center}
}
</style>
</head>

<body>

<header>
<div class="container">
<nav>
<div class="logo">ZERO <span>TO</span> BUSINESS</div>
<div class="navlinks">
<a href="#program">Program</a>
<a href="#teacher">Trainer</a>
<a href="#classes">Live Classes</a>
</div>
<a class="navbtn" href="#enroll">JOIN ₹499</a>
</nav>
</div>
</header>

<section class="hero">
<div class="container hero-grid">
<div>
<div class="tag">30-DAY LIVE PRACTICAL PROGRAM</div>
<h1>Learn 4 Ways to<br><span class="gradient">Earn With AI</span></h1>
<p>
AI से Websites बनाना, Apps तैयार करना,
YouTube Business चलाना और अपनी AI Company
शुरू करना सीखें। एक structured training program में
चार Digital Business Models का practical experience लें।
</p>
<div class="hero-actions">
<a href="#enroll" class="btn">EXPLORE THE PROGRAM →</a>
<div class="price">₹499 <small>/ Course Fee</small></div>
</div>
<p class="hero-note">Daily Zoom Class · 8 PM IST · Hinglish · Mobile + Laptop</p>
</div>

<div class="hero-visual">
<div class="orb"></div>
<div class="float f1">✦ AI Website Creation</div>
<div class="float f2">✦ Live Practical Learning</div>
<div class="float f3">✦ 4 Business Models</div>
</div>
</div>
</section>

<section class="section">
<div class="container">
<div class="heading">
<h2>Not Just Learning.<br><span class="gradient">Build Real Skills.</span></h2>
<p>Learn by watching demonstrations, practicing and completing projects.</p>
</div>
<div class="features">
<div class="feature"><div class="icon">💻</div><h3>Live Demonstrations</h3><p>AI tools पर वास्तविक काम करके सीखें।</p></div>
<div class="feature"><div class="icon">🛠️</div><h3>Practical Assignments</h3><p>हर Module में अभ्यास और Projects।</p></div>
<div class="feature"><div class="icon">🎯</div><h3>Business Skills</h3><p>Portfolio, Pricing और Client Communication।</p></div>
<div class="feature"><div class="icon">📱</div><h3>Mobile + Laptop</h3><p>दोनों Devices पर उपयोगी Skills।</p></div>
<div class="feature"><div class="icon">👨‍🏫</div><h3>Live Doubt Solving</h3><p>Zoom Class में अपने सवाल पूछें।</p></div>
<div class="feature"><div class="icon">🚀</div><h3>Business Roadmap</h3><p>अपना Digital Business Plan बनाएँ।</p></div>
</div>
</div>
</section>

<section class="section" id="program">
<div class="container">
<div class="heading">
<h2>Your 30-Day <span class="gradient">AI Business Roadmap</span></h2>
<p>चार सप्ताह, चार अलग-अलग Digital Business Models।</p>
</div>
<div class="grid">
<div class="card">
<div class="week">WEEK 01 · DAY 1–7</div>
<div class="num">01</div>
<h3>AI Website Business</h3>
<p>Professional Websites बनाना और Client Services देना सीखें।</p>
<ul>
<li>AI Website Creation</li>
<li>Business & Corporate Design</li>
<li>Responsive Website</li>
<li>GitHub Publishing</li>
<li>Client Finding & Pricing</li>
<li>Website Selling Practice</li>
</ul>
</div>
<div class="card">
<div class="week">WEEK 02 · DAY 8–14</div>
<div class="num">02</div>
<h3>AI App Development</h3>
<p>AI Tools से Apps बनाना और App Services देना सीखें।</p>
<ul>
<li>AI App Creation</li>
<li>App UI Design</li>
<li>Testing Basics</li>
<li>Publishing Basics</li>
<li>Client App Projects</li>
</ul>
</div>
<div class="card">
<div class="week">WEEK 03 · DAY 15–21</div>
<div class="num">03</div>
<h3>AI YouTube Business</h3>
<p>AI से Content Creation और Channel Management सीखें।</p>
<ul>
<li>Channel Setup</li>
<li>AI Script & Voice</li>
<li>Video Creation</li>
<li>Shorts & Long Videos</li>
<li>Monetization Rules</li>
</ul>
</div>
<div class="card">
<div class="week">WEEK 04 · DAY 22–30</div>
<div class="num">04</div>
<h3>Build Your AI Company</h3>
<p>AI Services और Automation के साथ Business Plan बनाएँ।</p>
<ul>
<li>AI Agency Basics</li>
<li>AI Agents</li>
<li>Business Automation</li>
<li>Service Development</li>
<li>Client Management</li>
</ul>
</div>
</div>
</div>
</section>

<section class="section" id="teacher">
<div class="container">
<div class="instructor">
<div class="photo">
<div>
<h2>YOUR PHOTO</h2>
<p>यहाँ अपनी Professional Trainer Photo लगाएँ।</p>
</div>
</div>
<div>
<div class="tag">MEET YOUR TRAINER</div>
<h2>Learn Directly With Your Trainer</h2>
<p>
इस Program में आपको Live Zoom Sessions के माध्यम से
चारों AI Business Models की Practical Training दी जाएगी।
Trainer के साथ सीखें, सवाल पूछें और अपने Projects पर काम करें।
</p>
<br>
<p><strong style="color:#36dfff">Trainer Name:</strong> [अपना नाम यहाँ लिखें]</p>
<p><strong style="color:#36dfff">Training Language:</strong> Hindi + English</p>
<p><strong style="color:#36dfff">Class:</strong> Daily Live Zoom</p>
</div>
</div>
</div>
</section>

<section class="section">
<div class="container">
<div class="heading">
<h2>20 Website <span class="gradient">Demo Projects</span></h2>
<p>तैयार Projects के जरिए Website Development का अनुभव लें।</p>
</div>
<div class="project-grid">
<div class="project"><strong>01</strong><span>Website Demo</span></div>
<div class="project"><strong>02</strong><span>Website Demo</span></div>
<div class="project"><strong>03</strong><span>Website Demo</span></div>
<div class="project"><strong>04</strong><span>Website Demo</span></div>
<div class="project"><strong>05</strong><span>Website Demo</span></div>
<div class="project"><strong>06</strong><span>Website Demo</span></div>
<div class="project"><strong>07</strong><span>Website Demo</span></div>
<div class="project"><strong>08</strong><span>Website Demo</span></div>
<div class="project"><strong>09</strong><span>Website Demo</span></div>
<div class="project"><strong>10</strong><span>Website Demo</span></div>
<div class="project"><strong>11</strong><span>Website Demo</span></div>
<div class="project"><strong>12</strong><span>Website Demo</span></div>
<div class="project"><strong>13</strong><span>Website Demo</span></div>
<div class="project"><strong>14</strong><span>Website Demo</span></div>
<div class="project"><strong>15</strong><span>Website Demo</span></div>
<div class="project"><strong>16</strong><span>Website Demo</span></div>
<div class="project"><strong>17</strong><span>Website Demo</span></div>
<div class="project"><strong>18</strong><span>Website Demo</span></div>
<div class="project"><strong>19</strong><span>Website Demo</span></div>
<div class="project"><strong>20</strong><span>Website Demo</span></div>
</div>
</div>
</section>

<section class="section" id="classes">
<div class="container">
<div class="live">
<div class="tag">LIVE TRAINING PROGRAM</div>
<h2>Learn Together. Build Together.</h2>
<div class="live-time">08:00 PM IST</div>
<p>Daily Zoom Class · Minimum 2 Hours</p>
<p>Hinglish · Live Demonstrations · Practical Work · Doubt Solving</p>
</div>
</div>
</section>

<section class="section">
<div class="container">
<div class="heading">
<h2>How Your Learning Journey Works</h2>
</div>
<div class="roadmap">
<div class="road"><b>01</b><div><strong>Days 1–7: Websites</strong><p>AI Website Creation and Client Service Skills.</p></div></div>
<div class="road"><b>02</b><div><strong>Days 8–14: Apps</strong><p>AI App Development and App Service Skills.</p></div></div>
<div class="road"><b>03</b><div><strong>Days 15–21: YouTube</strong><p>AI Content Creation and Channel Management.</p></div></div>
<div class="road"><b>04</b><div><strong>Days 22–30: AI Company</strong><p>AI Services, Automation and Business Planning.</p></div></div>
</div>
</div>
</section>

<section class="section" id="enroll">
<div class="container">
<div class="enroll">
<div class="tag">FOUNDING BATCH</div>
<h2>Take Your First Step Into AI Business</h2>
<p style="color:#9aabc1;font-size:13px;margin-top:12px">
30 Days · 4 Business Models · Live Practical Training
</p>
<div class="price">₹499</div>
<p style="font-size:12px;color:#9aabc1;margin-bottom:22px">
Course Fee · One-time payment
</p>
<a class="btn" href="YOUR_PAYMENT_LINK">ENROLL NOW — ₹499 →</a>
<p style="font-size:11px;color:#9aabc1;margin-top:17px">
Admission and WhatsApp Community details will be shared after payment verification.
</p>
</div>
</div>
</section>

<section class="section">
<div class="container">
<div class="heading"><h2>Frequently Asked Questions</h2></div>
<div class="faq">
<details><summary>क्या Beginners यह Course कर सकते हैं?</summary><p>हाँ। यह Program शुरुआती विद्यार्थियों के लिए है। Basic Mobile या Laptop Knowledge उपयोगी होगी।</p></details>
<details><summary>क्या रोज Live Class होगी?</summary><p>हाँ। रोज रात 8 बजे कम से कम 2 घंटे की Zoom Class निर्धारित है।</p></details>
<details><summary>क्या Mobile से सीख सकते हैं?</summary><p>हाँ। कई काम Mobile से हो सकते हैं। कुछ Advanced Development Tasks के लिए Laptop बेहतर रहेगा।</p></details>
<details><summary>क्या 30 दिनों में कमाई की Guarantee है?</summary><p>नहीं। यह Skill Training है। कमाई Skills, Practice, Clients और Market Opportunities पर निर्भर करेगी।</p></details>
<details><summary>Payment के बाद क्या मिलेगा?</summary><p>Payment Verification के बाद Admission Confirmation और WhatsApp Community Joining Instructions दिए जाएँगे।</p></details>
</div>
</div>
</section>

<footer>
<div class="container">
<strong>ZERO TO WEBSITE BUSINESS</strong>
<p>Learn AI. Build Skills. Create Opportunities.</p>
<p>© 2026 All Rights Reserved.</p>
<p>Course outcomes vary. No guaranteed income or employment.</p>
</div>
</footer>

<div class="sticky">
<a href="#enroll" class="btn">JOIN COURSE — ₹499</a>
</div>

</body>
</html>
