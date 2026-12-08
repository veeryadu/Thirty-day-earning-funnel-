
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080b16">
<title>Zero to Website Business | AI Business Academy</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#080b16;--panel:#111a30;--white:#f5f7ff;--muted:#a3aec5;--cyan:#54e8ff;--purple:#9b83ff;--line:#ffffff19}
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--white);font-family:'DM Sans',sans-serif}
a{text-decoration:none;color:inherit}
.container{width:min(1150px,91%);margin:auto}
.gradient{background:linear-gradient(100deg,var(--cyan),var(--purple));-webkit-background-clip:text;color:transparent}
nav{position:sticky;top:0;z-index:20;background:#080b16ed;backdrop-filter:blur(15px);border-bottom:1px solid var(--line)}
.nav{height:75px;display:flex;justify-content:space-between;align-items:center}
.logo{font:700 21px 'Space Grotesk'}
.logo span{color:var(--cyan)}
.links{display:flex;gap:24px;font-size:13px;color:var(--muted)}
.links a:hover{color:white}
.btn{display:inline-block;background:linear-gradient(100deg,var(--cyan),#a9f4ff);color:#07101a;font-weight:800;padding:14px 22px;border-radius:12px;border:0;cursor:pointer}
.btn:hover{transform:translateY(-3px);box-shadow:0 10px 30px #54e8ff35}
.hero{padding:100px 0 85px;position:relative;overflow:hidden}
.hero:before{content:"";position:absolute;width:500px;height:500px;right:-150px;top:-150px;background:#6555ff22;filter:blur(100px);border-radius:50%}
.hero-grid{display:grid;grid-template-columns:1.1fr .9fr;gap:45px;align-items:center;position:relative}
.tag{display:inline-block;color:var(--cyan);border:1px solid #54e8ff45;background:#54e8ff0c;padding:9px 14px;border-radius:30px;font-size:11px;letter-spacing:2px;font-weight:800;margin-bottom:25px}
h1{font:700 clamp(42px,6vw,72px)/1.05 'Space Grotesk';letter-spacing:-3px;margin-bottom:23px}
.hero p{color:var(--muted);font-size:17px;line-height:1.8;max-width:570px}
.actions{display:flex;gap:13px;flex-wrap:wrap;margin:30px 0}
.secondary{border:1px solid var(--line);padding:14px 20px;border-radius:12px;font-weight:700}
.visual{min-height:390px;display:grid;place-items:center;position:relative}
.orbit{width:300px;height:300px;border:1px solid #54e8ff55;border-radius:50%;display:grid;place-items:center;box-shadow:0 0 80px #6655ff25,inset 0 0 60px #54e8ff12;animation:float 5s infinite ease-in-out}
.orbit:before{content:"";position:absolute;width:240px;height:240px;border:1px solid #9b83ff55;border-radius:50%}
.core{width:120px;height:120px;border-radius:32px;display:grid;place-items:center;background:linear-gradient(135deg,var(--cyan),#7161ff);color:#07101a;font:700 45px 'Space Grotesk';box-shadow:0 0 65px #54e8ff55;transform:rotate(-8deg)}
.float{position:absolute;background:#17213a;border:1px solid var(--line);padding:15px;border-radius:14px;font-size:13px}
.float strong{display:block;margin-bottom:5px}
.float small{color:var(--muted)}
.f1{top:40px;right:0}.f2{bottom:40px;left:0}
@keyframes float{50%{transform:translateY(-12px)}}
.stats{border-block:1px solid var(--line);padding:27px 0;background:#ffffff04}
.stat-grid{display:grid;grid-template-columns:repeat(4,1fr);text-align:center;gap:20px}
.stat strong{display:block;font:700 26px 'Space Grotesk'}
.stat span{font-size:12px;color:var(--muted)}
section{padding:85px 0}
.heading{text-align:center;max-width:700px;margin:0 auto 45px}
.kicker{color:var(--cyan);font-size:12px;font-weight:800;letter-spacing:2px}
h2{font:700 clamp(30px,4vw,45px)/1.15 'Space Grotesk';margin:13px 0}
.heading p{color:var(--muted);line-height:1.8}
.modules{display:grid;grid-template-columns:repeat(4,1fr);gap:15px}
.module{background:linear-gradient(145deg,#17213a,#0d1426);border:1px solid var(--line);padding:24px;border-radius:19px;transition:.3s}
.module:hover{transform:translateY(-7px);border-color:#54e8ff80}
.num{font-size:12px;color:var(--cyan);font-weight:800;letter-spacing:2px}
.module-icon{font-size:30px;margin:20px 0}
.module h3{font:700 19px 'Space Grotesk';margin-bottom:12px}
.module p,.week p{color:var(--muted);font-size:13px;line-height:1.8}
.days{display:block;color:var(--cyan);font-size:11px;font-weight:800;margin-top:18px}
.dark-section{background:#ffffff04;border-block:1px solid var(--line)}
.two-col{display:grid;grid-template-columns:1fr 1fr;gap:40px;align-items:center}
.two-col p{color:var(--muted);line-height:1.9;margin-top:15px}
.features{display:grid;gap:15px;margin-top:25px}
.feature{font-size:14px}.feature b{color:var(--cyan);margin-right:10px}
.preview{background:linear-gradient(145deg,#17213a,#0d1426);padding:25px;border:1px solid var(--line);border-radius:20px}
.preview-window{padding:24px;background:#080d1a;border-radius:14px;border:1px solid var(--line);margin-top:20px}
.dots{display:flex;gap:6px;margin-bottom:28px}
.dots i{width:8px;height:8px;background:#73809b;border-radius:50%}
.bar{height:9px;background:#293650;border-radius:10px;margin:13px 0}
.bar.short{width:55%}.bar.mid{width:75%}
.highlight{padding:18px;background:#54e8ff10;border:1px solid #54e8ff35;border-radius:12px;color:var(--cyan);font-size:13px;line-height:1.7;margin-top:25px}
.roadmap{display:grid;grid-template-columns:repeat(4,1fr);gap:14px}
.week{padding:23px;border:1px solid var(--line);background:#ffffff05;border-radius:16px}
.week small{color:var(--cyan);font-weight:800}
.week h3{font:700 19px 'Space Grotesk';margin:14px 0}
.week b{display:block;font-size:12px;margin-top:17px}
.projects{display:grid;grid-template-columns:repeat(5,1fr);gap:12px}
.project{aspect-ratio:1.1;padding:16px;border:1px solid var(--line);border-radius:14px;background:linear-gradient(145deg,#192541,#0d1426);display:flex;flex-direction:column;justify-content:space-between;transition:.25s}
.project:hover{border-color:var(--cyan);transform:translateY(-4px)}
.project span{font-size:24px}
.project strong{font-size:12px}
.project small{font-size:10px;color:var(--muted)}
.note{text-align:center;color:var(--muted);font-size:12px;margin-top:18px}
.schedule{display:grid;grid-template-columns:1fr 1fr;gap:17px}
.schedule-card{border:1px solid var(--line);background:#ffffff05;padding:25px;border-radius:17px}
.schedule-card h3{font:700 20px 'Space Grotesk'}
.schedule-card p{font-size:14px;color:var(--muted);line-height:1.8}
.time{font:700 30px 'Space Grotesk';color:var(--cyan);margin:15px 0}
.trainer{display:grid;grid-template-columns:.7fr 1.3fr;gap:30px;align-items:center;padding:28px;border:1px solid var(--line);background:linear-gradient(120deg,#17213a,#0d1426);border-radius:22px}
.photo{min-height:250px;border-radius:15px;background:#26395a;display:grid;place-items:center;text-align:center;padding:20px;color:var(--muted);font-size:13px}
.trainer h3{font:700 27px 'Space Grotesk';margin:12px 0}
.trainer p{color:var(--muted);font-size:14px;line-height:1.8}
.price-section{background:radial-gradient(ellipse at center,#4d44a01c,transparent 65%)}
.price-card{max-width:550px;margin:auto;text-align:center;padding:35px;border:1px solid #54e8ff60;border-radius:23px;background:linear-gradient(145deg,#17213a,#0d1426)}
.price{font:700 60px 'Space Grotesk';margin:17px 0}
.price small{font-size:14px;color:var(--muted);font-weight:400}
.price-card p{font-size:13px;color:var(--muted);line-height:1.8}
.price-card ul{text-align:left;list-style:none;display:grid;gap:13px;margin:25px 0}
.price-card li{font-size:14px}
.price-card li:before{content:"✓";color:var(--cyan);margin-right:10px}
.price-card button{width:100%}
.faq{max-width:760px;margin:auto;display:grid;gap:10px}
details{padding:18px;border:1px solid var(--line);border-radius:13px;background:#ffffff04}
summary{font-weight:700;cursor:pointer}
details p{color:var(--muted);font-size:13px;line-height:1.8;margin-top:13px}
footer{border-top:1px solid var(--line);padding:35px 0;color:var(--muted);font-size:12px}
footer p{line-height:1.8;margin-top:15px;max-width:750px}
.reveal{opacity:0;transform:translateY(20px);transition:.7s}
.reveal.show{opacity:1;transform:translateY(0)}
.mobile-cta{display:none}
@media(max-width:850px){
 .hero-grid,.two-col,.trainer{grid-template-columns:1fr}
 .modules,.roadmap{grid-template-columns:repeat(2,1fr)}
 .projects{grid-template-columns:repeat(3,1fr)}
 .links{display:none}
 .stat-grid{grid-template-columns:repeat(2,1fr);row-gap:25px}
}
@media(max-width:520px){
 section{padding:65px 0}
 .hero{padding-top:65px}
 h1{letter-spacing:-2px}
 .hero p{font-size:15px}
 .orbit{width:255px;height:255px}
 .core{width:100px;height:100px;font-size:36px}
 .modules,.roadmap,.schedule{grid-template-columns:1fr}
 .projects{grid-template-columns:repeat(2,1fr)}
 .price-card{padding:25px 19px}
 .mobile-cta{display:block;position:fixed;bottom:0;left:0;width:100%;padding:12px 5%;background:#080b16ed;border-top:1px solid var(--line);z-index:30}
 .mobile-cta a{display:block;text-align:center}
 footer{padding-bottom:90px}
}
</style>
</head>
<body>

<nav>
<div class="container nav">
<a class="logo" href="#">ZERO<span>.</span> BUSINESS</a>
<div class="links">
<a href="#program">Program</a><a href="#roadmap">Roadmap</a><a href="#projects">Projects</a><a href="#trainer">Trainer</a><a href="#faq">FAQ</a>
</div>
<a class="btn" href="#enroll">Explore Program ↗</a>
</div>
</nav>

<header class="hero">
<div class="container hero-grid">
<div>
<div class="tag">30-DAY LIVE AI BUSINESS PROGRAM</div>
<h1>Don't Just Learn AI.<br><span class="gradient">Build With It.</span></h1>
<p>Learn to create websites, apps, YouTube content and AI-powered business systems through practical, live training.</p>
<div class="actions">
<a class="btn" href="#program">Explore The Program ↗</a>
<a class="secondary" href="#roadmap">View 30-Day Roadmap</a>
</div>
<p style="font-size:12px">30 days of structured learning · Live Zoom classes · Practical demonstrations</p>
</div>
<div class="visual">
<div class="orbit"><div class="core">AI</div></div>
<div class="float f1"><strong>4 AI Skill Paths</strong><small>One structured program</small></div>
<div class="float f2"><strong>30 Days</strong><small>Learn by building</small></div>
</div>
</div>
</header>

<div class="stats"><div class="container stat-grid">
<div class="stat"><strong>30</strong><span>Days of learning</span></div>
<div class="stat"><strong>04</strong><span>Learning paths</span></div>
<div class="stat"><strong>8 PM</strong><span>Daily live class</span></div>
<div class="stat"><strong>20</strong><span>Website demo projects</span></div>
</div></div>

<section id="program"><div class="container">
<div class="heading reveal"><span class="kicker">THE LEARNING SYSTEM</span><h2>Four skills. <span class="gradient">One direction.</span></h2><p>A step-by-step introduction to practical AI tools, creation workflows and digital services.</p></div>
<div class="modules">
<article class="module reveal"><div class="num">01 / WEEK ONE</div><div class="module-icon">◈</div><h3>AI Website Business</h3><p>Website planning, AI-assisted design, building and presenting website projects.</p><span class="days">DAYS 01–07</span></article>
<article class="module reveal"><div class="num">02 / WEEK TWO</div><div class="module-icon">▣</div><h3>AI App Creation</h3><p>Explore app ideas, AI-assisted development, testing and project demonstrations.</p><span class="days">DAYS 08–14</span></article>
<article class="module reveal"><div class="num">03 / WEEK THREE</div><div class="module-icon">▷</div><h3>AI YouTube System</h3><p>Topic research, script writing, content planning and AI video workflows.</p><span class="days">DAYS 15–21</span></article>
<article class="module reveal"><div class="num">04 / WEEK FOUR</div><div class="module-icon">⌘</div><h3>AI Agency & Automation</h3><p>AI services, agents, automation concepts and digital business planning.</p><span class="days">DAYS 22–30</span></article>
</div></div></section>

<section class="dark-section"><div class="container two-col">
<div class="reveal"><span class="kicker">BEYOND THEORY</span><h2>Learn it.<br><span class="gradient">Build it. Understand it.</span></h2><p>This program focuses on guided demonstrations and practical exercises. Explore how digital projects are planned, created and presented.</p>
<div class="features"><div class="feature"><b>✓</b> Live step-by-step demonstrations</div><div class="feature"><b>✓</b> Practical assignments</div><div class="feature"><b>✓</b> WhatsApp learning community</div><div class="feature"><b>✓</b> Four structured learning paths</div></div>
</div>
<div class="preview reveal"><strong>LEARNING PREVIEW</strong><div class="preview-window"><div class="dots"><i></i><i></i><i></i></div><h3>Your next idea starts here.</h3><div class="bar mid"></div><div class="bar"></div><div class="bar short"></div><div class="highlight">BUILD / TEST / IMPROVE<br>Understand the process behind creating useful digital projects with AI tools.</div></div></div>
</div></section>

<section id="roadmap"><div class="container">
<div class="heading reveal"><span class="kicker">YOUR 30-DAY JOURNEY</span><h2>A clear path from <span class="gradient">idea to execution.</span></h2><p>Each stage introduces a new skill and time to explore it through guided practice.</p></div>
<div class="roadmap">
<article class="week reveal"><small>WEEK 01 · DAYS 1–7</small><h3>Website Creation</h3><p>Website structure, design basics, AI tools, responsive pages and project presentation.</p><b>Website project practice</b></article>
<article class="week reveal"><small>WEEK 02 · DAYS 8–14</small><h3>App Creation</h3><p>App planning, AI-assisted building, basic testing and presenting an app concept.</p><b>App prototype practice</b></article>
<article class="week reveal"><small>WEEK 03 · DAYS 15–21</small><h3>YouTube Workflow</h3><p>Research, scripts, content calendars, visuals and AI-assisted production.</p><b>Content workflow practice</b></article>
<article class="week reveal"><small>WEEK 04 · DAYS 22–30</small><h3>AI Business Systems</h3><p>Service ideas, automation concepts, AI agents and digital business planning.</p><b>Business plan practice</b></article>
</div></div></section>

<section id="projects" class="dark-section"><div class="container">
<div class="heading reveal"><span class="kicker">PROJECT SHOWCASE</span><h2>Explore the <span class="gradient">20-project collection.</span></h2><p>A showcase area for website projects created for demonstrations and learning.</p></div>
<div class="projects" id="projectGrid"></div>
<p class="note">Replace these demo slots with your actual project screenshots and live links.</p>
</div></section>

<section><div class="container">
<div class="heading reveal"><span class="kicker">LIVE LEARNING</span><h2>Learn together. <span class="gradient">Build consistently.</span></h2></div>
<div class="schedule">
<div class="schedule-card reveal"><h3>Daily Live Zoom Class</h3><div class="time">08:00 PM</div><p>Daily live learning session planned for at least two hours. Meeting details will be shared with enrolled participants.</p></div>
<div class="schedule-card reveal"><h3>WhatsApp Community</h3><div class="time">Learn + Discuss</div><p>Community for announcements, class updates, questions and sharing practice work.</p></div>
</div></div></section>

<section id="trainer"><div class="container">
<div class="heading reveal"><span class="kicker">MEET YOUR INSTRUCTOR</span><h2>Learn with a <span class="gradient">real person.</span></h2></div>
<div class="trainer reveal">
<div class="photo">ADD YOUR REAL PHOTO HERE</div>
<div><span class="kicker">PROGRAM INSTRUCTOR</span><h3>[Ranjeet Yadav Sir]</h3><p>Introduce yourself here. Explain your real experience with websites, AI tools and the projects you have built. Tell learners what they can expect from your classes.</p></div>
</div></div></section>

<section class="price-section" id="enroll"><div class="container">
<div class="heading reveal"><span class="kicker">PROGRAM ENROLLMENT</span><h2>Start your <span class="gradient">learning journey.</span></h2><p>One structured 30-day program covering four practical AI learning paths.</p></div>
<div class="price-card reveal">
<div class="kicker">30-DAY PROGRAM</div><div class="price">₹499 <small>/ one-time fee</small></div>
<p>Review the course details, schedule and policies before enrolling.</p>
<ul><li>Four AI learning modules</li><li>Daily live Zoom class at 8 PM</li><li>Practical demonstrations</li><li>WhatsApp learning community</li><li>30-day structured roadmap</li></ul>
<button class="btn" id="enrollBtn">Enrollment link coming soon</button>
<p style="margin-top:14px;font-size:11px">Payment will be enabled after official payment and contact details are configured.</p>
</div></div></section>

<section id="faq"><div class="container">
<div class="heading reveal"><span class="kicker">QUESTIONS & ANSWERS</span><h2>Before you <span class="gradient">get started.</span></h2></div>
<div class="faq">
<details><summary>What will I learn in 30 days?</summary><p>The program introduces website creation, app creation, AI YouTube workflows and AI business/automation concepts through guided lessons and practice.</p></details>
<details><summary>Are classes live?</summary><p>Daily live Zoom classes are planned for 8 PM, with a minimum planned duration of two hours. Schedule updates will be shared with enrolled learners.</p></details>
<details><summary>Do I need coding experience?</summary><p>Beginners can join. The course explains tools and concepts step by step, but learners need to practise regularly.</p></details>
<details><summary>Will I definitely earn money?</summary><p>No. Income is not guaranteed. Results depend on your skills, practice, effort, market demand and ability to find clients or build an audience.</p></details>
<details><summary>How do I join?</summary><p>Verified enrollment and payment details will be published here once the official process is ready.</p></details>
</div></div></section>

<footer><div class="container">
<div class="logo">ZERO<span>.</span> BUSINESS</div>
<p>© 2026 Zero to Website Business<br>Educational program. Participation does not guarantee employment, clients or income. Confirm instructor identity, schedule, support details and refund policy before payment.</p>
</div></footer>

<div class="mobile-cta"><a href="#enroll" class="btn">Explore Enrollment — ₹499</a></div>

<script>
const projects=[
"Business Website","Restaurant Website","Portfolio Website","Agency Website",
"Corporate Website","Education Website","Travel Website","Real Estate Website",
"Fitness Website","Technology Website","Fashion Website","Grocery Website",
"Photography Website","Interior Website","Consulting Website","Event Website",
"Medical Website","Automobile Website","Product Website","Landing Page"
];
const icons=["◈","▣","⌘","✦","◇"];
const grid=document.getElementById("projectGrid");
projects.forEach((name,i)=>{
 const card=document.createElement("div");
 card.className="project reveal";
 const span=document.createElement("span");
 span.textContent=icons[i%icons.length];
 const strong=document.createElement("strong");
 strong.textContent=String(i+1).padStart(2,"0")+" / "+name;
 const small=document.createElement("small");
 small.textContent="PROJECT DEMO SLOT";
 card.append(span,strong,small);
 grid.appendChild(card);
});
const observer=new IntersectionObserver(entries=>{
 entries.forEach(entry=>{
  if(entry.isIntersecting){
   entry.target.classList.add("show");
   observer.unobserve(entry.target);
  }
 });
},{threshold:.12});
document.querySelectorAll(".reveal").forEach(el=>observer.observe(el));
document.getElementById("enrollBtn").addEventListener("click",()=>{
 alert("Official enrollment and payment details will be added here soon.");
});
</script>
</body>
</html>
