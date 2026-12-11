# probable-octo-spork
My Personal Portfolio Website | Frontend Developer | HTML, CSS &amp; JavaScript
<!DOCTYPE html>  <html lang="hi">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1">  
<title>अमित कुमार | फ्रंटएंड डेवलपर और वेब डिज़ाइनर</title>  
<meta name="description" content="अमित कुमार का पोर्टफोलियो: आधुनिक, तेज़ और रिस्पॉन्सिव वेबसाइटें बनाने वाला फ्रंटएंड डेवलपर।">  
<meta name="theme-color" content="#0B1020">  
<meta property="og:title" content="अमित कुमार | फ्रंटएंड डेवलपर">  
<meta property="og:description" content="आधुनिक, तेज़ और सुंदर वेबसाइटें।">  
<meta property="og:type" content="website">  
<script type="application/ld+json">  
{"@context":"https://schema.org","@type":"Person","name":"अमित कुमार","jobTitle":"Frontend Developer","address":{"@type":"PostalAddress","addressLocality":"Bhagalpur","addressRegion":"Bihar","addressCountry":"IN"}}  
</script>  
<style>  
:root{  
  --bg:#0B1020;--surface:#121A2F;--surface2:#161F33;--border:rgba(255,255,255,.08);  
  --text:#E8ECF6;--muted:#9AA6C3;  
  --g1:#7C5CFF;--g2:#00D1FF;--g3:#FF4ECD;  
  --grad:linear-gradient(135deg,var(--g1),var(--g2));  
  --radius:18px;  
  --font:system-ui,-apple-system,"Segoe UI",Roboto,"Noto Sans Devanagari","Noto Sans",sans-serif;  
}  
*{box-sizing:border-box;margin:0;padding:0}  
html{scroll-behavior:smooth;scroll-padding-top:80px}  
body{font-family:var(--font);background:var(--bg);color:var(--text);line-height:1.7;overflow-x:hidden;  
  background-image:radial-gradient(circle at 15% 10%,rgba(124,92,255,.18),transparent 40%),  
  radial-gradient(circle at 85% 30%,rgba(0,209,255,.12),transparent 40%);background-attachment:fixed}  
img,svg{max-width:100%;display:block}  
a{color:inherit;text-decoration:none}  
.container{width:min(1120px,92%);margin-inline:auto}  
section{padding:90px 0}  
h1,h2,h3{line-height:1.2;letter-spacing:-.02em}  
h2{font-size:clamp(1.8rem,5vw,2.6rem);margin-bottom:12px}  
.eyebrow{display:inline-block;color:var(--g2);font-size:.85rem;letter-spacing:.15em;text-transform:uppercase;margin-bottom:10px}  
.lead{color:var(--muted);max-width:60ch}  
.grad-text{background:linear-gradient(90deg,var(--g1),var(--g2),var(--g3));-webkit-background-clip:text;background-clip:text;color:transparent;background-size:200% auto;animation:shine 6s linear infinite}  
@keyframes shine{to{background-position:200% center}}  /* Progress bar */
#progress{position:fixed;top:0;left:0;height:3px;width:0;background:var(--grad);z-index:200}

/* Nav */
header{position:fixed;inset:0 0 auto 0;z-index:100;backdrop-filter:blur(14px);background:rgba(11,16,32,.65);border-bottom:1px solid var(--border)}
nav{display:flex;align-items:center;justify-content:space-between;height:68px}
.logo{font-weight:800;font-size:1.25rem}
.logo span{background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent}
.nav-links{display:flex;gap:28px;list-style:none}
.nav-links a{color:var(--muted);font-size:.95rem;position:relative;transition:color .3s}
.nav-links a::after{content:"";position:absolute;left:0;bottom:-4px;height:2px;width:0;background:var(--grad);transition:width .3s}
.nav-links a:hover,.nav-links a.active{color:var(--text)}
.nav-links a:hover::after,.nav-links a.active::after{width:100%}
.burger{display:none;background:none;border:0;cursor:pointer;width:44px;height:44px;position:relative}
.burger span,.burger span::before,.burger span::after{position:absolute;left:10px;width:24px;height:2px;background:var(--text);content:"";transition:.3s}
.burger span{top:21px}.burger span::before{top:-7px;left:0}.burger span::after{top:7px;left:0}
.burger.open span{background:transparent}
.burger.open span::before{transform:translateY(7px) rotate(45deg)}
.burger.open span::after{transform:translateY(-7px) rotate(-45deg)}

/* Buttons */
.btn{display:inline-flex;align-items:center;gap:8px;padding:14px 28px;border-radius:999px;font-weight:600;border:1px solid transparent;cursor:pointer;font-size:1rem;font-family:inherit;transition:transform .25s,box-shadow .25s,background .25s}
.btn-primary{background:var(--grad);color:#fff;box-shadow:0 10px 30px -8px rgba(124,92,255,.7)}
.btn-primary:hover{transform:translateY(-3px);box-shadow:0 16px 36px -8px rgba(0,209,255,.6)}
.btn-ghost{border-color:var(--border);background:rgba(255,255,255,.04);color:var(--text)}
.btn-ghost:hover{transform:translateY(-3px);border-color:var(--g2)}
:focus-visible{outline:2px solid var(--g2);outline-offset:3px}

/* Hero */
.hero{min-height:100vh;display:flex;align-items:center;padding-top:110px;position:relative}
.hero-grid{display:grid;gap:50px;align-items:center}
.badge{display:inline-flex;align-items:center;gap:8px;padding:6px 14px;border:1px solid var(--border);border-radius:999px;background:rgba(255,255,255,.04);font-size:.85rem;color:var(--muted);margin-bottom:22px}
.dot{width:8px;height:8px;border-radius:50%;background:#2BE38B;box-shadow:0 0 0 0 rgba(43,227,139,.7);animation:pulse 2s infinite}
@keyframes pulse{70%{box-shadow:0 0 0 10px rgba(43,227,139,0)}100%{box-shadow:0 0 0 0 rgba(43,227,139,0)}}
.hero h1{font-size:clamp(2.4rem,8vw,4.6rem);margin-bottom:18px}
.typed{color:var(--g2);min-height:1.7em;font-size:clamp(1.1rem,3vw,1.5rem);margin-bottom:14px}
.typed::after{content:"|";animation:blink 1s steps(1) infinite}
@keyframes blink{50%{opacity:0}}
.cta{display:flex;flex-wrap:wrap;gap:14px;margin-top:30px}
.stats{display:flex;gap:34px;margin-top:44px;flex-wrap:wrap}
.stats strong{display:block;font-size:2rem;background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent}
.stats span{color:var(--muted);font-size:.9rem}
.hero-visual{display:flex;justify-content:center}
.orb{width:min(320px,75vw);aspect-ratio:1;border-radius:50%;background:conic-gradient(from 0deg,var(--g1),var(--g2),var(--g3),var(--g1));filter:blur(2px);position:relative;animation:spin 14s linear infinite;box-shadow:0 0 90px rgba(124,92,255,.5)}
.orb::after{content:"";position:absolute;inset:14px;border-radius:50%;background:var(--bg)}
.orb-wrap{position:relative;animation:float 6s ease-in-out infinite}
.orb-wrap .code{position:absolute;inset:0;display:grid;place-items:center;font-family:ui-monospace,Consolas,monospace;font-size:clamp(2.2rem,8vw,3.4rem);font-weight:700;z-index:2}
@keyframes spin{to{transform:rotate(360deg)}}
@keyframes float{50%{transform:translateY(-16px)}}

/* Cards */
.card{background:linear-gradient(180deg,var(--surface2),var(--surface));border:1px solid var(--border);border-radius:var(--radius);padding:28px;transition:transform .35s,border-color .35s,box-shadow .35s}
.card:hover{transform:translateY(-6px);border-color:rgba(0,209,255,.4);box-shadow:0 20px 50px -20px rgba(124,92,255,.5)}

/* About */
.about-grid{display:grid;gap:30px;margin-top:34px}
.info-list{list-style:none;display:grid;gap:12px}
.info-list li{display:flex;justify-content:space-between;gap:12px;border-bottom:1px solid var(--border);padding-bottom:10px;color:var(--muted)}
.info-list b{color:var(--text);font-weight:600}

/* Skills */
.skills-grid{display:grid;gap:20px;margin-top:34px}
.skill-head{display:flex;justify-content:space-between;margin-bottom:8px;font-weight:600}
.bar{height:8px;background:rgba(255,255,255,.08);border-radius:99px;overflow:hidden}
.bar i{display:block;height:100%;width:0;background:var(--grad);border-radius:99px;transition:width 1.4s cubic-bezier(.2,.8,.2,1)}
.tags{display:flex;flex-wrap:wrap;gap:10px;margin-top:30px}
.tag{padding:8px 16px;border:1px solid var(--border);border-radius:999px;font-size:.88rem;color:var(--muted);background:rgba(255,255,255,.03)}

/* Projects */
.filters{display:flex;gap:10px;flex-wrap:wrap;margin:26px 0}
.filter{padding:8px 18px;border-radius:999px;border:1px solid var(--border);background:transparent;color:var(--muted);cursor:pointer;font-family:inherit;transition:.3s}
.filter.active,.filter:hover{background:var(--grad);color:#fff;border-color:transparent}
.projects{display:grid;gap:22px}
.project .thumb{height:170px;border-radius:12px;margin-bottom:18px;display:grid;place-items:center;font-size:2.6rem}
.project h3{margin-bottom:6px}
.project p{color:var(--muted);font-size:.95rem}
.meta{display:flex;gap:8px;flex-wrap:wrap;margin-top:14px}
.meta span{font-size:.78rem;padding:4px 10px;border-radius:99px;background:rgba(124,92,255,.15);color:#C9BEFF}
.project a.link{display:inline-block;margin-top:16px;color:var(--g2);font-weight:600}
.project.hide{display:none}

/* Contact */
.contact-grid{display:grid;gap:30px;margin-top:34px}
form{display:grid;gap:16px}
.field{position:relative}
input,textarea{width:100%;padding:15px 16px;background:var(--surface);border:1px solid var(--border);border-radius:12px;color:var(--text);font:inherit;transition:border-color .3s,box-shadow .3s}
textarea{min-height:140px;resize:vertical}
input:focus,textarea:focus{outline:0;border-color:var(--g1);box-shadow:0 0 0 4px rgba(124,92,255,.2)}
.error{color:#FF7A90;font-size:.82rem;min-height:1.1em;display:block}
#status{font-weight:600;min-height:1.5em}
.contact-info p{margin-bottom:14px;color:var(--muted)}
.contact-info b{color:var(--text)}

footer{border-top:1px solid var(--border);padding:30px 0;text-align:center;color:var(--muted);font-size:.9rem}
#top{position:fixed;right:20px;bottom:20px;width:46px;height:46px;border-radius:50%;border:0;background:var(--grad);color:#fff;font-size:1.2rem;cursor:pointer;opacity:0;pointer-events:none;transition:.3s;z-index:90}
#top.show{opacity:1;pointer-events:auto}

/* Reveal */
.reveal{opacity:0;transform:translateY(34px);transition:opacity .8s,transform .8s}
.reveal.in{opacity:1;transform:none}

/* Responsive (mobile-first) /
@media(max-width:767px){
.burger{display:block}
.nav-links{position:fixed;top:68px;left:0;right:0;flex-direction:column;gap:0;background:rgba(11,16,32,.97);padding:10px 5%;transform:translateY(-130%);transition:transform .4s;border-bottom:1px solid var(--border)}
.nav-links.open{transform:none}
.nav-links a{display:block;padding:14px 0}
section{padding:70px 0}
}
@media(min-width:768px){
.hero-grid{grid-template-columns:1.2fr .8fr}
.about-grid{grid-template-columns:1fr 1fr}
.skills-grid{grid-template-columns:1fr 1fr;gap:26px 50px}
.projects{grid-template-columns:repeat(2,1fr)}
.contact-grid{grid-template-columns:1fr 1.2fr}
}
@media(min-width:1024px){.projects{grid-template-columns:repeat(3,1fr)}}
@media(prefers-reduced-motion:reduce){{animation:none!important;transition:none!important}html{scroll-behavior:auto}.reveal{opacity:1;transform:none}}
</style>

</head>  
<body>  
<div id="progress"></div>  <header>  
  <nav class="container" aria-label="मुख्य नेविगेशन">  
    <a href="#home" class="logo">अमित<span>.dev</span></a>  
    <button class="burger" id="burger" aria-label="मेन्यू खोलें" aria-expanded="false"><span></span></button>  
    <ul class="nav-links" id="links">  
      <li><a href="#home" class="active">होम</a></li>  
      <li><a href="#about">मेरे बारे में</a></li>  
      <li><a href="#skills">स्किल्स</a></li>  
      <li><a href="#projects">प्रोजेक्ट्स</a></li>  
      <li><a href="#contact">संपर्क</a></li>  
    </ul>  
  </nav>  
</header>  <main>  
<section class="hero" id="home">  
  <div class="container hero-grid">  
    <div>  
      <span class="badge"><i class="dot"></i> नए प्रोजेक्ट्स के लिए उपलब्ध</span>  
      <h1>नमस्ते, मैं <span class="grad-text">अमित कुमार</span></h1>  
      <p class="typed" id="typed" aria-live="off"></p>  
      <p class="lead">मैं तेज़, सुंदर और उपयोग में आसान वेबसाइटें बनाता हूँ, जो आपके ब्रांड को ऑनलाइन अलग पहचान दें।</p>  
      <div class="cta">  
        <a href="#projects" class="btn btn-primary">मेरे काम देखें →</a>  
        <a href="#contact" class="btn btn-ghost">संपर्क करें</a>  
      </div>  
      <div class="stats">  
        <div><strong data-count="40">0</strong><span>प्रोजेक्ट्स</span></div>  
        <div><strong data-count="5">0</strong><span>साल का अनुभव</span></div>  
        <div><strong data-count="25">0</strong><span>खुश क्लाइंट</span></div>  
      </div>  
    </div>  
    <div class="hero-visual" aria-hidden="true">  
      <div class="orb-wrap"><div class="orb"></div><div class="code">&lt;/&gt;</div></div>  
    </div>  
  </div>  
</section>  <section id="about">  
  <div class="container">  
    <span class="eyebrow reveal">मेरे बारे में</span>  
    <h2 class="reveal">डिज़ाइन और कोड का <span class="grad-text">संगम</span></h2>  
    <div class="about-grid">  
      <div class="reveal">  
        <p class="lead">मैं भागलपुर, बिहार से एक फ्रंटएंड डेवलपर हूँ। मुझे साफ़ डिज़ाइन, तेज़ प्रदर्शन और ऐसे अनुभव पसंद हैं जिन्हें हर कोई आसानी से इस्तेमाल कर सके।</p>  
        <br>  
        <p class="lead">मैं छोटे व्यवसायों, स्टार्टअप और व्यक्तिगत ब्रांड के लिए मोबाइल-फर्स्ट वेबसाइटें बनाता हूँ।</p>  
      </div>  
      <div class="card reveal">  
        <ul class="info-list">  
          <li>नाम <b>अमित कुमार</b></li>  
          <li>स्थान <b>भागलपुर, बिहार</b></li>  
          <li>भूमिका <b>फ्रंटएंड डेवलपर</b></li>  
          <li>भाषाएँ <b>हिंदी, English</b></li>  
        </ul>  
      </div>  
    </div>  
  </div>  
</section>  <section id="skills">  
  <div class="container">  
    <span class="eyebrow reveal">स्किल्स</span>  
    <h2 class="reveal">मेरी <span class="grad-text">विशेषज्ञता</span></h2>  
    <div class="skills-grid">  
      <div class="reveal"><div class="skill-head"><span>HTML5 और CSS3</span><span>95%</span></div><div class="bar"><i data-w="95"></i></div></div>  
      <div class="reveal"><div class="skill-head"><span>JavaScript (ES6+)</span><span>88%</span></div><div class="bar"><i data-w="88"></i></div></div>  
      <div class="reveal"><div class="skill-head"><span>React</span><span>80%</span></div><div class="bar"><i data-w="80"></i></div></div>  
      <div class="reveal"><div class="skill-head"><span>UI/UX डिज़ाइन</span><span>85%</span></div><div class="bar"><i data-w="85"></i></div></div>  
      <div class="reveal"><div class="skill-head"><span>रिस्पॉन्सिव डिज़ाइन</span><span>92%</span></div><div class="bar"><i data-w="92"></i></div></div>  
      <div class="reveal"><div class="skill-head"><span>SEO और परफ़ॉर्मेंस</span><span>78%</span></div><div class="bar"><i data-w="78"></i></div></div>  
    </div>  
    <div class="tags reveal">  
      <span class="tag">Git</span><span class="tag">Figma</span><span class="tag">Tailwind</span><span class="tag">Node.js</span><span class="tag">Accessibility</span><span class="tag">Core Web Vitals</span>  
    </div>  
  </div>  
</section>  <section id="projects">  
  <div class="container">  
    <span class="eyebrow reveal">प्रोजेक्ट्स</span>  
    <h2 class="reveal">चुनिंदा <span class="grad-text">काम</span></h2>  
    <div class="filters reveal" role="group" aria-label="प्रोजेक्ट फ़िल्टर">  
      <button class="filter active" data-f="all">सभी</button>  
      <button class="filter" data-f="web">वेबसाइट</button>  
      <button class="filter" data-f="app">वेब ऐप</button>  
      <button class="filter" data-f="ui">UI डिज़ाइन</button>  
    </div>  
    <div class="projects">  
      <article class="card project reveal" data-c="web">  
        <div class="thumb" style="background:linear-gradient(135deg,#7C5CFF,#00D1FF)" aria-hidden="true">🛍️</div>  
        <h3>ई-कॉमर्स स्टोर</h3><p>लोकल दुकानदारों के लिए तेज़ ऑनलाइन स्टोर, जिसमें ऑर्डर 35% बढ़े।</p>  
        <div class="meta"><span>2026</span><span>HTML/CSS/JS</span></div><a href="#" class="link">विवरण देखें →</a>  
      </article>  
      <article class="card project reveal" data-c="app">  
        <div class="thumb" style="background:linear-gradient(135deg,#FF4ECD,#7C5CFF)" aria-hidden="true">📊</div>  
        <h3>एनालिटिक्स डैशबोर्ड</h3><p>रीयल-टाइम चार्ट और फ़िल्टर वाला साफ़ डैशबोर्ड।</p>  
        <div class="meta"><span>2026</span><span>React</span></div><a href="#" class="link">विवरण देखें →</a>  
      </article>  
      <article class="card project reveal" data-c="ui">  
        <div class="thumb" style="background:linear-gradient(135deg,#00D1FF,#2BE38B)" aria-hidden="true">🎨</div>  
        <h3>फिटनेस ऐप UI</h3><p>मोबाइल फिटनेस ऐप के लिए पूरा डिज़ाइन सिस्टम।</p>  
        <div class="meta"><span>2025</span><span>Figma</span></div><a href="#" class="link">विवरण देखें →</a>  
      </article>  
      <article class="card project reveal" data-c="web">  
        <div class="thumb" style="background:linear-gradient(135deg,#FFB347,#FF4ECD)" aria-hidden="true">🍽️</div>  
        <h3>रेस्टोरेंट वेबसाइट</h3><p>ऑनलाइन मेन्यू और टेबल बुकिंग वाली आकर्षक साइट।</p>  
        <div class="meta"><span>2025</span><span>SEO</span></div><a href="#" class="link">विवरण देखें →</a>  
      </article>  
      <article class="card project reveal" data-c="app">  
        <div class="thumb" style="background:linear-gradient(135deg,#7C5CFF,#FF4ECD)" aria-hidden="true">✅</div>  
        <h3>टास्क मैनेजर</h3><p>ड्रैग-एंड-ड्रॉप वाला टास्क ऐप, जो ऑफ़लाइन भी चलता है।</p>  
        <div class="meta"><span>2025</span><span>JavaScript</span></div><a href="#" class="link">विवरण देखें →</a>  
      </article>  
      <article class="card project reveal" data-c="ui">  
        <div class="thumb" style="background:linear-gradient(135deg,#2BE38B,#00D1FF)" aria-hidden="true">🏦</div>  
        <h3>बैंकिंग ऐप रीडिज़ाइन</h3><p>आसान नेविगेशन और बेहतर एक्सेसिबिलिटी वाला नया डिज़ाइन।</p>  
        <div class="meta"><span>2024</span><span>UX शोध</span></div><a href="#" class="link">विवरण देखें →</a>  
      </article>  
    </div>  
  </div>  
</section>  <section id="contact">  
  <div class="container">  
    <span class="eyebrow reveal">संपर्क</span>  
    <h2 class="reveal">आइए साथ में <span class="grad-text">कुछ बनाएँ</span></h2>  
    <div class="contact-grid">  
      <div class="contact-info reveal">  
        <p class="lead">कोई प्रोजेक्ट या सवाल है? फ़ॉर्म भरें, मैं 24 घंटे में जवाब दूँगा।</p><br>  
        <p><b>ईमेल:</b> hello@example.com</p>  
        <p><b>स्थान:</b> भागलपुर, बिहार, भारत</p>  
        <p><b>फ़ोन:</b> +91 00000 00000</p>  
      </div>  
      <form id="form" class="card reveal" novalidate>  
        <div class="field"><label for="name" class="sr" hidden>नाम</label><input id="name" name="name" placeholder="आपका नाम" autocomplete="name"><span class="error"></span></div>  
        <div class="field"><label for="email" hidden>ईमेल</label><input id="email" name="email" type="email" placeholder="आपका ईमेल" autocomplete="email"><span class="error"></span></div>  
        <div class="field"><label for="msg" hidden>संदेश</label><textarea id="msg" name="msg" placeholder="आपका संदेश"></textarea><span class="error"></span></div>  
        <button class="btn btn-primary" type="submit">संदेश भेजें ✉</button>  
        <p id="status" role="status"></p>  
      </form>  
    </div>  
  </div>  
</section>  
</main>  <footer><div class="container">© <span id="year"></span> अमित कुमार। सर्वाधिकार सुरक्षित।</div></footer>  
<button id="top" aria-label="ऊपर जाएँ">↑</button>  <script>  
const $=(s,r=document)=>r.querySelector(s),$$=(s,r=document)=>[...r.querySelectorAll(s)];  
$('#year').textContent=new Date().getFullYear();  
  
// Mobile menu  
const burger=$('#burger'),links=$('#links');  
burger.onclick=()=>{const o=links.classList.toggle('open');burger.classList.toggle('open',o);burger.setAttribute('aria-expanded',o)};  
$$('#links a').forEach(a=>a.onclick=()=>{links.classList.remove('open');burger.classList.remove('open');burger.setAttribute('aria-expanded',false)});  
  
// Typing effect  
const words=['फ्रंटएंड डेवलपर','वेब डिज़ाइनर','UI/UX प्रेमी'];let wi=0,ci=0,del=false;  
(function type(){  
  const w=words[wi],t=$('#typed');  
  t.textContent=w.slice(0,ci);  
  if(!del&&ci===w.length){del=true;return setTimeout(type,1400)}  
  if(del&&ci===0){del=false;wi=(wi+1)%words.length}  
  ci+=del?-1:1;setTimeout(type,del?45:90);  
})();  
  
// Reveal, skill bars, counters  
const io=new IntersectionObserver(es=>es.forEach(e=>{  
  if(!e.isIntersecting)return;  
  e.target.classList.add('in');  
  const b=$('.bar i',e.target);if(b)b.style.width=b.dataset.w+'%';  
  io.unobserve(e.target);  
}),{threshold:.15});  
$$('.reveal').forEach(el=>io.observe(el));  
  
const cio=new IntersectionObserver(es=>es.forEach(e=>{  
  if(!e.isIntersecting)return;  
  const el=e.target,end=+el.dataset.count;let n=0;  
  const step=()=>{n+=Math.max(1,end/50);if(n>=end){el.textContent=end+'+'}else{el.textContent=Math.floor(n);requestAnimationFrame(step)}}  
  
  
  
Mera 
