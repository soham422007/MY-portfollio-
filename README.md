# MY-portfollio-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Soham Baseshankar — Editor's Cut</title>
<style>
  :root{
    --bg: #121319;
    --panel: #1B1D25;
    --panel-2: #22252F;
    --line: #33374A;
    --text: #E9E6DE;
    --muted: #8B8FA3;
    --teal: #2FA8A0;
    --amber: #E8A33D;
    --red: #C0503F;
    --mono: 'IBM Plex Mono', 'Courier New', monospace;
    --grotesk: 'Space Grotesk', 'Arial Narrow', sans-serif;
  }

  @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500;600&display=swap');

  *{ box-sizing:border-box; }
  html{ scroll-behavior:smooth; }
  body{
    margin:0;
    background:var(--bg);
    color:var(--text);
    font-family:var(--grotesk);
    -webkit-font-smoothing:antialiased;
  }
  @media (prefers-reduced-motion: reduce){
    html{ scroll-behavior:auto; }
    *{ animation-duration:0.01ms !important; transition-duration:0.01ms !important; }
  }

  a{ color:inherit; }

  /* ---------- TIMELINE NAV (signature element) ---------- */
  .timeline-nav{
    position:sticky; top:0; z-index:50;
    background:rgba(18,19,25,0.92);
    backdrop-filter:blur(6px);
    border-bottom:1px solid var(--line);
  }
  .tc-strip{
    display:flex; align-items:center; justify-content:space-between;
    padding:10px 24px;
    font-family:var(--mono);
    font-size:12px;
    color:var(--muted);
    letter-spacing:0.05em;
    border-bottom:1px solid var(--line);
  }
  .tc-strip .rec{ color:var(--red); }
  .rec::before{
    content:'●'; margin-right:6px;
    animation: blink 1.6s steps(2,end) infinite;
  }
  @keyframes blink{ 50%{opacity:0.15;} }

  .track{
    position:relative;
    display:flex;
    overflow-x:auto;
    scrollbar-width:none;
  }
  .track::-webkit-scrollbar{ display:none; }
  .clip{
    flex:0 0 auto;
    padding:14px 22px;
    font-family:var(--mono);
    font-size:13px;
    color:var(--muted);
    text-decoration:none;
    white-space:nowrap;
    border-right:1px solid var(--line);
    position:relative;
    transition:color 0.2s ease, background 0.2s ease;
  }
  .clip:hover, .clip:focus-visible{
    color:var(--text);
    background:var(--panel-2);
    outline:none;
  }
  .clip .num{ color:var(--teal); margin-right:8px; }
  .playhead{
    position:absolute; top:0; bottom:0; width:2px;
    background:var(--amber);
    left:0;
    pointer-events:none;
    transition:left 0.35s cubic-bezier(.4,0,.2,1);
  }
  .playhead::after{
    content:''; position:absolute; top:-1px; left:-4px;
    width:10px; height:10px;
    background:var(--amber);
    clip-path:polygon(0 0,100% 0,50% 100%);
  }

  /* ---------- HERO ---------- */
  .hero{
    padding:90px 24px 70px;
    max-width:900px;
    margin:0 auto;
  }
  .eyebrow{
    font-family:var(--mono);
    font-size:12px;
    color:var(--teal);
    letter-spacing:0.12em;
    text-transform:uppercase;
    margin-bottom:18px;
  }
  h1{
    font-size:clamp(2.4rem, 6vw, 4.2rem);
    line-height:1.05;
    margin:0 0 22px;
    font-weight:700;
    letter-spacing:-0.01em;
  }
  h1 span{ color:var(--muted); font-weight:500; }
  .hero p.lede{
    font-size:1.15rem;
    color:var(--muted);
    max-width:56ch;
    line-height:1.6;
    margin:0 0 34px;
  }
  .hero-actions{ display:flex; gap:14px; flex-wrap:wrap; }
  .btn{
    font-family:var(--mono);
    font-size:13px;
    padding:12px 22px;
    border-radius:2px;
    text-decoration:none;
    letter-spacing:0.03em;
    display:inline-flex; align-items:center; gap:8px;
    border:1px solid var(--line);
    transition:border-color 0.2s ease, background 0.2s ease;
  }
  .btn.primary{ background:var(--teal); color:#0E1116; border-color:var(--teal); font-weight:600; }
  .btn.primary:hover{ background:#3FC0B7; }
  .btn.ghost:hover{ border-color:var(--muted); background:var(--panel); }

  /* waveform divider */
  .waveform{
    max-width:900px; margin:0 auto; padding:0 24px 10px;
    display:flex; align-items:flex-end; gap:2px; height:34px; opacity:0.55;
  }
  .waveform span{
    flex:1; background:var(--line); border-radius:1px;
  }

  section{ max-width:900px; margin:0 auto; padding:70px 24px; border-top:1px solid var(--line); }
  .section-head{ display:flex; align-items:baseline; gap:14px; margin-bottom:36px; }
  .section-head .idx{ font-family:var(--mono); color:var(--teal); font-size:13px; }
  .section-head h2{ font-size:1.7rem; margin:0; font-weight:600; }

  /* ---------- ABOUT / EDUCATION ---------- */
  .about-grid{ display:grid; grid-template-columns: 1.3fr 1fr; gap:48px; }
  @media (max-width:720px){ .about-grid{ grid-template-columns:1fr; } }
  .about-grid p{ color:var(--muted); line-height:1.75; font-size:1.02rem; }
  .about-grid p strong{ color:var(--text); }

  .meta-card{
    background:var(--panel);
    border:1px solid var(--line);
    padding:22px;
    font-family:var(--mono);
    font-size:13px;
  }
  .meta-row{ display:flex; justify-content:space-between; padding:9px 0; border-bottom:1px dashed var(--line); }
  .meta-row:last-child{ border-bottom:none; }
  .meta-row .k{ color:var(--muted); }
  .meta-row .v{ color:var(--text); text-align:right; }

  /* ---------- SKILLS AS TRACKS ---------- */
  .skill-track{ margin-bottom:22px; }
  .skill-top{ display:flex; justify-content:space-between; align-items:baseline; margin-bottom:8px; font-family:var(--mono); font-size:13px; }
  .skill-top .lvl{ color:var(--amber); }
  .skill-bar{ height:10px; background:var(--panel); border:1px solid var(--line); position:relative; overflow:hidden; }
  .skill-bar i{ position:absolute; inset:0; width:var(--pct); background:linear-gradient(90deg, var(--teal), #61CFC7); }
  .skill-bar i::after{
    content:''; position:absolute; inset:0;
    background:repeating-linear-gradient(90deg, rgba(0,0,0,0.18) 0 2px, transparent 2px 10px);
  }

  .tool-grid{ display:grid; grid-template-columns:repeat(auto-fit,minmax(190px,1fr)); gap:16px; margin-top:36px; }
  .tool-card{
    background:var(--panel); border:1px solid var(--line); padding:18px;
  }
  .tool-card .tname{ font-weight:600; margin-bottom:6px; }
  .tool-card .ttag{ font-family:var(--mono); font-size:11px; color:var(--teal); letter-spacing:0.05em; text-transform:uppercase; margin-bottom:10px; display:block; }
  .tool-card p{ color:var(--muted); font-size:0.92rem; line-height:1.55; margin:0; }

  /* ---------- PROJECTS AS CLIPS ---------- */
  .clip-reel{ display:grid; gap:18px; }
  .clip-card{
    border:1px solid var(--line);
    background:var(--panel);
    display:grid; grid-template-columns:120px 1fr;
    align-items:stretch;
  }
  @media (max-width:600px){ .clip-card{ grid-template-columns:1fr; } }
  .clip-thumb{
    background:
      repeating-linear-gradient(45deg, var(--panel-2) 0 8px, #262a36 8px 16px);
    display:flex; align-items:center; justify-content:center;
    font-family:var(--mono); font-size:11px; color:var(--muted);
    border-right:1px solid var(--line);
    min-height:100px;
  }
  .clip-body{ padding:20px 22px; }
  .clip-body .ctitle{ font-weight:600; font-size:1.05rem; margin-bottom:6px; }
  .clip-body .ctc{ font-family:var(--mono); font-size:11px; color:var(--amber); margin-bottom:10px; letter-spacing:0.04em;}
  .clip-body p{ color:var(--muted); font-size:0.94rem; line-height:1.6; margin:0 0 12px; }
  .tag-row{ display:flex; gap:8px; flex-wrap:wrap; }
  .tag{ font-family:var(--mono); font-size:10.5px; padding:3px 8px; border:1px solid var(--line); color:var(--muted); text-transform:uppercase; letter-spacing:0.04em; }

  .note{
    margin-top:22px; font-family:var(--mono); font-size:12px; color:var(--muted);
    border-left:2px solid var(--amber); padding:10px 14px; background:var(--panel);
  }

  /* ---------- CONTACT ---------- */
  .contact-grid{ display:flex; flex-wrap:wrap; gap:14px; }
  .contact-card{
    flex:1 1 220px;
    border:1px solid var(--line); background:var(--panel);
    padding:20px; text-decoration:none;
    transition:border-color .2s ease, transform .2s ease;
  }
  .contact-card:hover{ border-color:var(--teal); transform:translateY(-2px); }
  .contact-card .clabel{ font-family:var(--mono); font-size:11px; color:var(--teal); text-transform:uppercase; letter-spacing:0.05em; margin-bottom:8px; display:block; }
  .contact-card .cvalue{ font-weight:600; }

  footer{
    max-width:900px; margin:0 auto; padding:36px 24px 60px;
    display:flex; justify-content:space-between; align-items:center;
    font-family:var(--mono); font-size:11px; color:var(--muted);
    flex-wrap:wrap; gap:10px;
  }
</style>
</head>
<body>

<nav class="timeline-nav">
  <div class="tc-strip">
    <span class="rec">REC <span id="tc">00:00:00:00</span></span>
    <span>PROJECT: SOHAM_BASESHANKAR.PRPROJ</span>
  </div>
  <div class="track" id="track">
    <div class="playhead" id="playhead"></div>
    <a href="#home" class="clip" data-idx="0"><span class="num">01</span>Home</a>
    <a href="#about" class="clip" data-idx="1"><span class="num">02</span>About</a>
    <a href="#skills" class="clip" data-idx="2"><span class="num">03</span>Skills</a>
    <a href="#work" class="clip" data-idx="3"><span class="num">04</span>Work</a>
    <a href="#contact" class="clip" data-idx="4"><span class="num">05</span>Contact</a>
  </div>
</nav>

<header class="hero" id="home">
  <div class="eyebrow">Showreel / Portfolio — Cut 01</div>
  <h1>Soham Baseshankar<br><span>edits stories, frame by frame.</span></h1>
  <p class="lede">Electronics Engineering student at GHRCEN, Nagpur, who spends the hours outside the classroom
  in the timeline — color grading, cutting on the beat, and building a reel in DaVinci Resolve and
  Adobe Premiere Pro.</p>
  <div class="hero-actions">
    <a href="#work" class="btn primary">▶ Watch the reel</a>
    <a href="#contact" class="btn ghost">Get in touch</a>
  </div>
</header>

<div class="waveform" id="waveform"></div>

<section id="about">
  <div class="section-head"><span class="idx">02 / SEQ</span><h2>About</h2></div>
  <div class="about-grid">
    <p>
      I'm an <strong>Electronics Engineering student at GHRCEN, Nagpur</strong>, but most of my late nights
      go into a second timeline — one made of clips, cuts, and color. What started as trimming friends'
      trip footage turned into a real interest in how editing shapes a story: pacing a scene, matching
      color across shots, and finding the beat a cut should land on.
    </p>
    <p>
      I work primarily in <strong>DaVinci Resolve</strong> for color grading and finishing, and
      <strong>Adobe Premiere Pro</strong> for editorial and fast turnarounds. I like the technical side of
      editing as much as the creative side — a mindset I think comes straight from studying electronics.
    </p>
    <div class="meta-card">
      <div class="meta-row"><span class="k">Name</span><span class="v">Soham Baseshankar</span></div>
      <div class="meta-row"><span class="k">Based in</span><span class="v">Nagpur, India</span></div>
      <div class="meta-row"><span class="k">Education</span><span class="v">B.E. Electronics Engineering</span></div>
      <div class="meta-row"><span class="k">Institute</span><span class="v">GHRCEN</span></div>
      <div class="meta-row"><span class="k">Editing suite</span><span class="v">Resolve / Premiere Pro</span></div>
      <div class="meta-row"><span class="k">Status</span><span class="v">Open to edits</span></div>
    </div>
  </div>
</section>

<section id="skills">
  <div class="section-head"><span class="idx">03 / SEQ</span><h2>Skills</h2></div>

  <div class="skill-track">
    <div class="skill-top"><span>Adobe Premiere Pro — Editorial &amp; Assembly</span><span class="lvl">Proficient</span></div>
    <div class="skill-bar"><i style="--pct:88%"></i></div>
  </div>
  <div class="skill-track">
    <div class="skill-top"><span>DaVinci Resolve — Color Grading &amp; Finishing</span><span class="lvl">Proficient</span></div>
    <div class="skill-bar"><i style="--pct:82%"></i></div>
  </div>
  <div class="skill-track">
    <div class="skill-top"><span>Sound Sync &amp; Basic Mixing</span><span class="lvl">Working knowledge</span></div>
    <div class="skill-bar"><i style="--pct:65%"></i></div>
  </div>
  <div class="skill-track">
    <div class="skill-top"><span>Technical / Electronics Foundation</span><span class="lvl">Core discipline</span></div>
    <div class="skill-bar"><i style="--pct:75%"></i></div>
  </div>

  <div class="tool-grid">
    <div class="tool-card">
      <span class="ttag">Editorial</span>
      <div class="tname">Adobe Premiere Pro</div>
      <p>Multi-cam assembly, cutting on rhythm, transitions, and quick-turnaround exports for reels and shorts.</p>
    </div>
    <div class="tool-card">
      <span class="ttag">Color</span>
      <div class="tname">DaVinci Resolve</div>
      <p>Primary and secondary color correction, look development, and delivering consistent grades across a project.</p>
    </div>
    <div class="tool-card">
      <span class="ttag">Foundation</span>
      <div class="tname">Electronics Engineering</div>
      <p>A technical grounding from GHRCEN that shapes how I think about signal, timing, and precision in editing.</p>
    </div>
  </div>
</section>

<section id="work">
  <div class="section-head"><span class="idx">04 / SEQ</span><h2>Work</h2></div>
  <div class="clip-reel">
    <div class="clip-card">
      <div class="clip-thumb">00:00:12:04</div>
      <div class="clip-body">
        <div class="ctitle">Project title — add your edit</div>
        <div class="ctc">DAVINCI RESOLVE · COLOR GRADE</div>
        <p>Swap this card for a real cut — a short film, travel edit, or event highlight — with a line on what you did: grading, pacing, sound sync.</p>
        <div class="tag-row"><span class="tag">Color</span><span class="tag">Finishing</span></div>
      </div>
    </div>
    <div class="clip-card">
      <div class="clip-thumb">00:00:08:19</div>
      <div class="clip-body">
        <div class="ctitle">Project title — add your edit</div>
        <div class="ctc">PREMIERE PRO · ASSEMBLY CUT</div>
        <p>Swap this card for a real cut — a short film, travel edit, or event highlight — with a line on what you did: grading, pacing, sound sync.</p>
        <div class="tag-row"><span class="tag">Editorial</span><span class="tag">Sound</span></div>
      </div>
    </div>
  </div>
  <div class="note">Note — these are placeholder clips. Link them to your actual reel on YouTube/Drive and swap the timecodes for real durations once you add footage.</div>
</section>

<section id="contact">
  <div class="section-head"><span class="idx">05 / SEQ</span><h2>Contact</h2></div>
  <div class="contact-grid">
    <a class="contact-card" href="mailto:youremail@example.com">
      <span class="clabel">Email</span>
      <span class="cvalue">youremail@example.com</span>
    </a>
    <a class="contact-card" href="#">
      <span class="clabel">Instagram</span>
      <span class="cvalue">@yourhandle</span>
    </a>
    <a class="contact-card" href="#">
      <span class="clabel">YouTube / Reel</span>
      <span class="cvalue">Watch full reel</span>
    </a>
  </div>
  <div class="note">Replace the placeholders above with your real email and links before publishing.</div>
</section>

<footer>
  <span>© 2026 Soham Baseshankar</span>
  <span>Nagpur, India — Cut on Resolve &amp; Premiere Pro</span>
</footer>

<script>
  // Timecode ticker
  (function(){
    var f = 0, s = 0, m = 0, h = 0;
    var tc = document.getElementById('tc');
    setInterval(function(){
      f++;
      if(f > 23){ f = 0; s++; }
      if(s > 59){ s = 0; m++; }
      if(m > 59){ m = 0; h++; }
      function pad(n){ return n.toString().padStart(2,'0'); }
      tc.textContent = pad(h)+':'+pad(m)+':'+pad(s)+':'+pad(f);
    }, 1000/24);
  })();

  // Waveform generator
  (function(){
    var wf = document.getElementById('waveform');
    var bars = 90;
    for(var i=0;i<bars;i++){
      var d = document.createElement('span');
      var h = Math.abs(Math.sin(i*0.4)) * 60 + Math.random()*40;
      d.style.height = Math.max(6, Math.min(34,h)) + 'px';
      wf.appendChild(d);
    }
  })();

  // Playhead follows active section
  (function(){
    var clips = Array.from(document.querySelectorAll('.clip'));
    var sections = clips.map(function(c){ return document.querySelector(c.getAttribute('href')); });
    var playhead = document.getElementById('playhead');

    function setPlayhead(idx){
      var el = clips[idx];
      if(!el) return;
      playhead.style.left = el.offsetLeft + 'px';
    }
    setPlayhead(0);

    function onScroll(){
      var pos = window.scrollY + 140;
      var current = 0;
      sections.forEach(function(sec, i){
        if(sec && sec.offsetTop <= pos) current = i;
      });
      setPlayhead(current);
    }
    window.addEventListener('scroll', onScroll, { passive:true });
    window.addEventListener('resize', function(){ onScroll(); });
  })();
</script>

</body>
</html>
