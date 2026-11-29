[index-2.html](https://github.com/user-attachments/files/35586339/index-2.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Detroit Movement Initiative</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,700&family=IBM+Plex+Mono:wght@500;600&family=Public+Sans:wght@400;500;600&display=swap">
<style>
/* Layout idea: a sticky section nav over one readable column. Forest and sage for the living traditions, turmeric gold for warmth, and monospace digits on graph-paper panels for the science. */
:root{
  --paper:#F1F4EA; --card:#FBFCF6; --ink:#16301F; --muted:#4A5E4E; --line:#CCD6C0;
  --heat:#2F6B3A; --glow:#D9A21B; --cool:#1F6F6B; --screen:#10241A; --panel:#1A3526; --screen-ink:#F1F4EA; --screen-muted:#C3D2C0; --on-glow:#16301F;
  --display:"Fraunces",Georgia,"Times New Roman",serif; --body:"Public Sans",system-ui,-apple-system,"Segoe UI",sans-serif; --mono:"IBM Plex Mono",ui-monospace,Menlo,Consolas,monospace;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --paper:#0F1F16; --card:#18301F; --ink:#EEF3E6; --muted:#B4C4B2; --line:#2F4A37;
    --heat:#8FD08A; --glow:#E8B93A; --cool:#7FD1C6; --screen:#0A1710; --panel:#152A1D; --screen-ink:#F1F4EA; --screen-muted:#C3D2C0; --on-glow:#16301F; color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --paper:#0F1F16; --card:#18301F; --ink:#EEF3E6; --muted:#B4C4B2; --line:#2F4A37;
  --heat:#8FD08A; --glow:#E8B93A; --cool:#7FD1C6; --screen:#0A1710; --panel:#152A1D; --screen-ink:#F1F4EA; --screen-muted:#C3D2C0; --on-glow:#16301F; color-scheme:dark;
}
*{box-sizing:border-box}
html{-webkit-text-size-adjust:100%;scroll-behavior:smooth}
@media (prefers-reduced-motion: reduce){html{scroll-behavior:auto}}
body{margin:0;background:var(--paper);color:var(--ink);font-family:var(--body);font-size:18px;line-height:1.55}
nav{position:sticky;top:0;z-index:5;background:var(--paper);border-bottom:1.5px solid var(--line)}
.navin{max-width:900px;margin:0 auto;padding:8px 20px;display:flex;align-items:center;gap:14px}
nav .brand{font-family:var(--display);font-weight:700;font-size:16px;padding:6px 0;flex:none}
nav ul{list-style:none;margin:0;padding:0;display:flex;gap:2px;overflow-x:auto;min-width:0;scrollbar-width:none}
nav ul::-webkit-scrollbar{display:none}
nav a{display:block;white-space:nowrap;padding:6px 11px;border-radius:999px;color:var(--ink);text-decoration:none;font-weight:600;font-size:14px}
nav ul a:hover{background:var(--line)}
nav ul a[aria-current="true"]{background:var(--ink);color:var(--paper)}
@media (max-width:700px){nav .brand{display:none}}
a:focus-visible,button:focus-visible{outline:3px solid var(--cool);outline-offset:2px}
main{max-width:900px;margin:0 auto;padding:36px 20px 72px;display:flex;flex-direction:column;gap:64px}
h1,h2,h3{font-family:var(--display);text-wrap:balance;margin:0;line-height:1.08}
h1{font-size:clamp(44px,9.5vw,88px);font-weight:700;letter-spacing:-1px}
h2{font-size:clamp(30px,5vw,44px);font-weight:700}
h3{font-size:21px;font-weight:600}
p{margin:0;max-width:65ch}
section{display:flex;flex-direction:column;gap:20px;scroll-margin-top:64px}
.eyebrow{font-weight:600;letter-spacing:2px;text-transform:uppercase;font-size:14px;color:var(--heat)}
.lede{font-size:23px;line-height:1.42}
.pull{font-family:var(--display);font-weight:600;font-size:clamp(22px,3.4vw,30px);line-height:1.25;border-left:6px solid var(--glow);padding-left:18px;max-width:28ch}
.facts{display:flex;flex-wrap:wrap;gap:10px;padding:0;margin:0;list-style:none}
.facts li{border:1.5px solid var(--line);background:var(--card);border-radius:999px;padding:6px 14px;font-size:15px;font-weight:600}
.screen{background-color:var(--screen);background-image:linear-gradient(rgba(255,255,255,.045) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,.045) 1px,transparent 1px);background-size:24px 24px;color:var(--screen-ink);border-radius:18px;padding:24px;display:flex;flex-direction:column;gap:20px}
.screen p{color:var(--screen-muted)}
.hands{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:16px}
.hands figure{margin:0;display:flex;flex-direction:column;align-items:center;gap:8px}
.hands svg{width:100%;max-width:200px;height:auto}
.hands figcaption{font-weight:600}
.trace{width:100%;height:auto;display:block}
.breath{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px;font-size:15px;color:var(--screen-muted)}
.note{font-size:14px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:16px}
.card{background:var(--card);border:1.5px solid var(--line);border-radius:14px;padding:20px;display:flex;flex-direction:column;gap:6px}
.num{font-family:var(--display);font-weight:700;font-size:28px;color:var(--heat)}
.card p{color:var(--muted);font-size:16px}
.tag{font-size:13px;font-weight:600;letter-spacing:1px;text-transform:uppercase;color:var(--cool)}
.scroll{overflow-x:auto}
table{border-collapse:collapse;width:100%;min-width:520px;background:var(--card);border-radius:14px;overflow:hidden}
th,td{text-align:left;padding:12px 14px;border-bottom:1px solid var(--line);font-size:16px;vertical-align:top}
th{font-family:var(--display);font-weight:600;font-size:14px;letter-spacing:1px;text-transform:uppercase;color:var(--muted)}
td small{display:block;color:var(--muted);font-size:14px}
td.n,th.n{text-align:right;font-variant-numeric:tabular-nums;white-space:nowrap}
tr.total td{font-weight:600;border-bottom:none}
.bar{display:flex;gap:3px;height:44px;border-radius:10px;overflow:hidden}
.bar div{display:flex;align-items:center;padding-left:12px;font-weight:600;font-size:15px}
.b1{width:37.5%;background:var(--ink);color:var(--paper)}
.b2{width:33%;background:var(--glow);color:var(--on-glow)}
.b3{width:29.5%;background:var(--line);color:var(--ink)}
.legend{display:flex;flex-wrap:wrap;gap:8px 20px;font-size:15px;color:var(--muted)}
.room{background:var(--card);border:1.5px solid var(--line);border-radius:14px;padding:12px}
.room svg{width:100%;height:auto;display:block}
.room .wall{fill:none;stroke:var(--ink);stroke-width:3}
.room .box{fill:var(--paper);stroke:var(--ink);stroke-width:2}
.room .scr{fill:var(--ink)}
.room .p{fill:var(--cool)}
.room .t{fill:var(--heat)}
.room text{font-family:var(--body);font-size:15px;fill:var(--ink)}
.room text.inv{fill:var(--paper)}
ol.loop{list-style:none;margin:0;padding:0;display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:16px;counter-reset:s}
ol.loop li{counter-increment:s;background:var(--card);border:1.5px solid var(--line);border-top:6px solid var(--glow);border-radius:14px;padding:18px;display:flex;flex-direction:column;gap:6px}
ol.loop li::before{content:counter(s);font-family:var(--display);font-weight:700;font-size:26px;color:var(--heat)}
ol.loop span{color:var(--muted);font-size:16px}
ol.time{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:14px}
ol.time li{display:grid;grid-template-columns:170px 1fr;gap:16px;border-left:4px solid var(--glow);padding-left:14px}
ol.time b{font-family:var(--display);font-weight:600}
ul.plain{margin:0;padding-left:20px;display:flex;flex-direction:column;gap:6px;max-width:65ch}
.try{display:flex;flex-direction:column;gap:18px}
.steps{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:14px}
.step{background:var(--panel);border-radius:14px;padding:18px;display:flex;flex-direction:column;gap:10px;align-items:flex-start}
.step h3{color:var(--screen-ink)}
.big{font-family:var(--display);font-weight:700;font-size:40px;color:var(--glow);font-variant-numeric:tabular-nums;min-height:44px}
button{font:inherit;font-weight:600;border:none;border-radius:999px;padding:12px 20px;min-height:44px;cursor:pointer;background:var(--glow);color:var(--on-glow)}
button.ghost{background:transparent;color:var(--screen-ink);border:2px solid var(--screen-muted)}
button:disabled{opacity:.5;cursor:default}
.readouts{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:14px}
.readout{background:var(--panel);border-radius:14px;padding:18px;display:flex;flex-direction:column;gap:4px}
.readout .digits{font-family:var(--display);font-weight:700;font-size:54px;line-height:1;color:var(--glow);font-variant-numeric:tabular-nums}
.readout .unit{font-weight:600;color:var(--screen-ink)}
.readout .src{font-size:14px;color:var(--screen-muted)}
.pages{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:18px}
.jp{background:#FFFFFF;color:#111111;border:2px solid #111111;border-radius:4px;box-shadow:8px 8px 0 var(--line);aspect-ratio:5.5/8.5;padding:14px;display:flex;flex-direction:column;gap:8px;font-size:13px;line-height:1.3;overflow:hidden}
.jp .e{font-size:10px;font-weight:600;letter-spacing:1.2px;text-transform:uppercase}
.jp .t{font-family:var(--display);font-weight:700;font-size:19px;line-height:1.05}
.jp .bx{border:2px solid #111111;border-radius:5px;padding:6px;font-family:var(--display);font-weight:600;font-size:12px;flex:1}
.jp .two{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:6px;flex:2}
.jp .ln{border-bottom:1px solid #777777;height:14px}
.jp .lb{font-weight:600;font-size:11px}
.cap{font-size:15px;color:var(--muted);text-align:center;margin-top:10px}
ol.chain{list-style:none;margin:0;padding:0;display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:14px;counter-reset:c}
ol.chain li{counter-increment:c;background:var(--card);border:1.5px solid var(--line);border-left:6px solid var(--heat);border-radius:14px;padding:16px;display:flex;flex-direction:column;gap:4px}
ol.chain li::before{content:counter(c);font-family:var(--display);font-weight:700;font-size:24px;color:var(--heat)}
ol.chain span{color:var(--muted);font-size:16px}
.ready{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:16px}
.ready ul{margin:0;padding-left:20px;display:flex;flex-direction:column;gap:6px}
.short{font-weight:600;background:var(--card);border-left:6px solid var(--glow);border-radius:8px;padding:10px 14px;max-width:65ch}
dl.glance{margin:0;display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px}
dl.glance div{background:var(--card);border:1.5px solid var(--line);border-radius:12px;padding:12px 14px}
dl.glance dt{font-size:13px;font-weight:600;letter-spacing:1px;text-transform:uppercase;color:var(--heat)}
dl.glance dd{margin:2px 0 0;font-weight:600}
.sliders{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:16px}
.sliders label{display:flex;flex-direction:column;gap:6px;font-weight:600}
.sliders input{width:100%;accent-color:var(--glow)}
canvas{width:100%;height:auto;background:var(--card);border:1.5px solid var(--line);border-radius:14px;display:block}
.reach{font-family:var(--display);font-weight:700;font-size:clamp(26px,5vw,40px)}
.book{display:flex;flex-direction:column;align-items:center;gap:14px}
.paper{background:#FFFFFF;color:#111111;border:2px solid #111111;border-radius:4px;box-shadow:10px 10px 0 var(--line);width:min(100%,440px);aspect-ratio:5.5/8.5;padding:24px;display:flex;flex-direction:column;gap:10px;font-size:15px;overflow:auto}
.paper .e{font-size:11px;font-weight:600;letter-spacing:1.5px;text-transform:uppercase;color:#444}
.paper .t{font-family:var(--display);font-weight:700;font-size:24px;line-height:1.05}
.paper label{font-weight:600;font-size:13px;display:flex;flex-direction:column;gap:4px}
.paper input,.paper textarea{font:inherit;font-size:15px;color:#111;background:#FAFAFA;border:none;border-bottom:1.5px solid #777;padding:4px 2px;border-radius:0;width:100%}
.paper textarea{resize:none;flex:1;min-height:44px;border:2px solid #111;border-radius:6px;padding:6px}
.paper .two{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
.paper .bx{border:2px solid #111;border-radius:6px;padding:8px;display:flex;flex-direction:column;gap:6px}
.paper .bx b{font-family:var(--display)}
.paper .grow{flex:1;display:flex;flex-direction:column;gap:10px}
.paper .foot{margin-top:auto;display:flex;justify-content:space-between;font-size:12px;color:#444;border-top:1px solid #777;padding-top:6px}
.paper ol{margin:0;padding-left:20px;display:flex;flex-direction:column;gap:6px}
.days{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:4px}
.days button{min-height:44px;padding:0;border-radius:6px;border:2px solid #111;color:#111;background:#fff}
.days button[aria-pressed="true"]{background:#111;color:#fff}
.ctrl{display:flex;gap:10px;align-items:center;flex-wrap:wrap;justify-content:center}
button.plain{background:transparent;color:var(--ink);border:2px solid var(--ink)}
.sim{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px;align-items:center}
.sim svg{width:100%;max-width:200px;height:auto;justify-self:center}
.sim .col{display:flex;flex-direction:column;gap:12px}
.screen input[type=range]{width:100%;accent-color:var(--glow)}
ol.set{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:8px}
ol.set li{border:1.5px solid var(--line);border-radius:12px;padding:10px 14px;background:var(--card);color:var(--muted);transition:background-color .4s,color .4s,border-color .4s}
ol.set li.lit{background:var(--glow);color:var(--on-glow);border-color:var(--glow);font-weight:600}
.orbwrap{width:100%;display:flex;justify-content:center;padding:6px 0}
.orb{width:120px;height:120px;border-radius:50%;background:#5FA862;transform:scale(.55);transition:transform 4s ease-in-out,background-color 4s ease-in-out}
.orb.in{transform:scale(1);background:#E8B93A}
.orb.out{transform:scale(.55);background:#5FA862;transition-duration:6s}
@media (prefers-reduced-motion: reduce){.orb{transition:none}}
#result{font-size:19px;color:var(--screen-ink);min-height:28px}
section>h2::before{content:"";display:block;width:64px;height:6px;border-radius:3px;margin-bottom:16px;background:linear-gradient(90deg,var(--cool),var(--heat),var(--glow))}
.thermal{height:10px;border-radius:5px;background:linear-gradient(90deg,var(--cool),var(--heat) 55%,var(--glow));max-width:100%}
.cta{display:flex;flex-wrap:wrap;gap:10px}
.cta a{display:inline-flex;align-items:center;min-height:44px;padding:10px 20px;border-radius:999px;font-weight:600;text-decoration:none;background:var(--ink);color:var(--paper)}
.cta a.alt{background:transparent;color:var(--ink);border:2px solid var(--ink)}
dl.glance{grid-template-columns:repeat(3,minmax(0,1fr))}
.five{grid-template-columns:repeat(6,minmax(0,1fr))}
.five .card{grid-column:span 2}
.five .card:nth-child(-n+2){grid-column:span 3}
.four{grid-template-columns:repeat(2,minmax(0,1fr))}
.step{height:100%}
.step>button{margin-top:auto}
.sim svg{max-width:240px}
.screen>p{max-width:62ch}
@media (max-width:720px){dl.glance{grid-template-columns:repeat(2,minmax(0,1fr))}.five .card,.five .card:nth-child(-n+2){grid-column:span 6}.four{grid-template-columns:1fr}}
@media (max-width:420px){dl.glance{grid-template-columns:1fr}}
.eyebrow+h2::before{display:none}
.jwrap{display:grid;grid-template-columns:1fr;gap:24px;align-items:center}
@media (min-width:780px){.jwrap{grid-template-columns:minmax(0,440px) minmax(0,1fr);gap:36px}}
.jwrap .inside{display:flex;flex-direction:column;gap:12px}
#result:empty{display:none}
footer{border-top:1.5px solid var(--line);padding-top:20px;color:var(--muted);font-size:15px}
@media (max-width:520px){ol.time li{grid-template-columns:1fr;gap:2px}}
.big,.readout .digits,.num,td.n,.reach span,#sharev,#roundsv,#minsv{font-family:var(--mono);font-weight:600;letter-spacing:-1px}
.tag,.eyebrow,dl.glance dt,th{font-family:var(--mono);font-weight:500;letter-spacing:.5px}
ol.loop li::before,ol.chain li::before{font-family:var(--mono);font-weight:600}
nav .brand{display:flex;align-items:center;gap:8px;color:var(--ink);text-decoration:none}
nav .brand svg{width:18px;height:18px;fill:var(--heat)}
.sprig{color:var(--heat);width:min(100%,520px);height:auto;display:block}
</style>
</head>
<body>
<nav aria-label="Sections">
  <div class="navin">
    <a class="brand" href="#top"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M20 3C10 3 4 8 4 15c0 1.5.3 2.8.8 4L3 21l1.4 1.4 2-2C7.6 21 9 21.3 10.5 21.3 17 21.300 21 14 20 3zM8 17c2-4 5-7 9-9-3 3-5 6-7 10z"/></svg>Detroit Movement Initiative</a>
    <ul>
      <li><a href="#try-it">Try it</a></li>
      <li><a href="#spread">How it spreads</a></li>
      <li><a href="#idea">Why</a></li>
      <li><a href="#measure">Feeling to number</a></li>
      <li><a href="#workshops">Workshops</a></li>
      <li><a href="#journal">Journal</a></li>
      <li><a href="#ann-arbor">Ann Arbor</a></li>
      <li><a href="#ready">Where we stand</a></li>
      <li><a href="#about">About</a></li>
    </ul>
  </div>
</nav>
<main>

<section id="top">
  <div class="eyebrow">Detroit, Michigan · Run by high school students</div>
  <h1>Detroit Movement Initiative</h1>
  <p class="lede">We run free workshops in Detroit. At each one you learn a movement practice, such as tai chi, from a local teacher. Then you use sensors to see what it does to your own body, and you take home a journal to keep studying yourself.</p>
  <dl class="glance">
    <div><dt>What</dt><dd>Free movement workshops with body sensors</dd></div>
    <div><dt>Who it is for</dt><dd>Anyone. No experience needed.</dd></div>
    <div><dt>Who runs it</dt><dd>Detroit high school students, with local teachers</dd></div>
    <div><dt>Next series, planned</dt><dd>Four Fridays, late February through March 2027</dd></div>
    <div><dt>Where</dt><dd>Detroit Public Library, Main Library</dd></div>
    <div><dt>Cost</dt><dd>Free</dd></div>
  </dl>
  <div class="cta"><a href="#try-it">Try it in two minutes</a><a class="alt" href="#workshops">See the 2027 workshops</a></div>
  <div class="thermal" aria-hidden="true"></div>
</section>

<section id="try-it">
  <div class="eyebrow">Start here</div>
  <h2>Try it yourself in two minutes</h2>
  <p class="short">In short: count your pulse, breathe slowly for a minute, count again. You will see a number change. That is what our workshops do, with better tools.</p>
  <p class="lede">You are about to turn something you usually only feel into a number you can read. One action, slow breathing. One reaction, your pulse. This is everything we do, in miniature.</p>
  <p>Find your pulse on your wrist or neck, then begin.</p>
  <div class="screen try">
    <div class="steps">
      <div class="step">
        <h3>1. Baseline</h3>
        <p>Press start, then tap the button once for every heartbeat for 15 seconds.</p>
        <div class="big" id="b1" aria-live="polite">--</div>
        <button id="go1" type="button">Start baseline</button>
      </div>
      <div class="step">
        <h3>2. Move your breath</h3>
        <p>Breathe in as the circle grows and out as it shrinks, for one minute.</p>
        <div class="orbwrap"><div class="orb" id="orb" aria-hidden="true"></div></div>
        <div id="cue" aria-live="polite" style="font-weight:600">Ready</div>
        <button id="go2" type="button" class="ghost" disabled>Start breathing</button>
      </div>
      <div class="step">
        <h3>3. Measure again</h3>
        <p>Same count, same you. Tap once for every heartbeat for 15 seconds.</p>
        <div class="big" id="b2" aria-live="polite">--</div>
        <button id="go3" type="button" class="ghost" disabled>Start second count</button>
      </div>
    </div>
    <div id="result" aria-live="polite"></div>
    <p>That was an action and a reaction, measured by you. In the workshops you see the same thing down to the digit on scientific instruments. Once you can read your body this way, you can start to build your own frame for understanding it, and use that frame to create and test ideas of your own.</p>
    <p class="note">A finger count is rough, and this is for curiosity, not medical advice. In the 2027 series we plan to do this with a thermal camera and pulse sensors, a teacher, and a room full of neighbors comparing notes.</p>
  </div>
  <h3>What those two minutes open up</h3>
  <div class="grid five">
    <div class="card"><div class="tag">Access</div><h3>Instruments that read it precisely</h3><p>A finger count is rough. A fingertip sensor reads your pulse beat by beat, and a thermal camera shows the heat in your skin to the number on its display. Most people never get to hold these tools. Our workshops put them in your hands, free.</p></div>
    <div class="card"><div class="tag">Scientific individuality</div><h3>Your own way of knowing</h3><p>You asked a question, measured, acted, and measured again. That is science, and you did it on yourself. Nobody else has your data, so nobody else can reach your conclusions for you.</p></div>
    <div class="card"><div class="tag">Connection</div><h3>A room that compares notes</h3><p>Your number changed one way and your neighbor's changed another. That difference starts a conversation, and conversations like it turn a room of strangers into a community that studies itself.</p></div>
    <div class="card"><div class="tag">Culture</div><h3>Traditions met with curiosity</h3><p>The practices we measure come from living cultures. Reading what they do in your own body is a way of taking them seriously, alongside the teachers who carry them.</p></div>
    <div class="card"><div class="tag">Innovation</div><h3>A frame you can build on</h3><p>Once you can read your body, you can change one thing and see what happens. That is how people invent their own practices, and it starts with one measurement.</p></div>
  </div>
</section>

<section id="spread">
  <div class="eyebrow">See it for yourself</div>
  <h2>One workshop reaches more people than the ones in the room</h2>
  <p class="short">In short: every person who comes is asked to share what they learned with someone else. Move the sliders to see how far that can go.</p>
  <p>Here is my reasoning. A workshop teaches about 15 people. If it ended there, the effect would end there too. So we built sharing into what people take home.</p>
  <ol class="chain">
    <li><h3>Everyone gets a journal</h3><span>Sixty journals go home with sixty people across the four workshops.</span></li>
    <li><h3>Each week it asks one question</h3><span>The weekly page says: who did you share this with? It expects an answer.</span></li>
    <li><h3>The last page asks you to teach</h3><span>You write your own practice and name one person you will teach it to.</span></li>
    <li><h3>They need nothing from us</h3><span>The daily frame is three boxes. Anyone can draw it on blank paper and start.</span></li>
  </ol>
  <h3>Try the numbers</h3>
  <div class="sliders">
    <label for="share"><span>People each person shares it with: <span id="sharev">1</span></span><input type="range" id="share" min="0" max="3" step="1" value="1"></label>
    <label for="rounds"><span>Times it gets passed on: <span id="roundsv">2</span></span><input type="range" id="rounds" min="0" max="4" step="1" value="2"></label>
  </div>
  <canvas id="dots" width="960" height="340" role="img" aria-label="Dots showing how many people are reached"></canvas>
  <p class="reach" id="reach" aria-live="polite"></p>
  <p>Each dot is one person. The dark dots are the 60 people who came to a workshop. Every other color is a group of people who heard about it from someone before them.</p>
  <p>What gets passed along is a way of thinking: notice something, measure it, try something, measure again. It brings curiosity, individual creativity, awareness of your own health, and respect for the cultures the practices come from. This is a what-if you control. We will not know the real numbers until people use the journals.</p>
</section>

<section id="idea">
  <h2>Why we do this</h2>
  <p class="short">In short: science studies movement, and so do cultural traditions like tai chi. We bring the two together so people can study their own bodies.</p>
  <p>Movement is a basic property of the physical world. It is also at the center of every healing tradition we know of. Tai chi, qigong, and the practices families pass down are all careful studies of how a body moves, carried out over generations.</p>
  <p class="pull">Every person already holds real knowledge about their own body. We give that knowledge a method.</p>
  <p>Most of us are taught that science happens in a lab and that health is something experts explain to us. In these workshops the person doing the science is you. You learn a practice from someone who has lived it, you watch what it does to your own heartbeat and body heat, and you write down what you find. What you notice counts as data.</p>
  <p>Every movement is an action, and your body answers with a reaction. When you can read that reaction down to the digit on a scientific instrument, you start building your own understanding of the science inside you. That understanding becomes a frame, and a frame is what lets you create, innovate, and make sense of how you interact with the world.</p>
</section>

<section id="measure">
  <h2>How we turn a feeling into a number</h2>
  <p class="short">In short: for a feeling like "calm," we find something you can count or read, such as your pulse.</p>
  <p>Words like calm, warmth, balance, and ease sound too abstract to measure. Each one leaves a trace you can observe. Once you can observe it, you can compare it, question it, and talk about it with other people.</p>
  <div class="scroll">
  <table>
    <thead><tr><th>What people say</th><th>What you can observe</th><th>How</th></tr></thead>
    <tbody>
      <tr><td>"I feel calmer"</td><td>Your pulse, before and after</td><td>Fingertip sensor, or two fingers on your wrist</td></tr>
      <tr><td>"My hands feel warm"</td><td>Heat in your hands and face</td><td>Thermal camera</td></tr>
      <tr><td>"I feel steadier"</td><td>Seconds you can balance on one foot</td><td>A timer</td></tr>
      <tr><td>"My breathing slowed"</td><td>Breaths in one minute</td><td>Counting</td></tr>
      <tr><td>"I feel more at ease"</td><td>Your own rating from 1 to 5</td><td>Your journal</td></tr>
    </tbody>
  </table>
  </div>
  <h3>Down to the digit</h3>
  <p>In the workshops you read your own body on real instruments, to the exact number on the display. These are examples of what the screens show.</p>
  <div class="screen">
    <div class="readouts">
      <div class="readout"><div class="digits">72</div><div class="unit">beats per minute</div><div class="src">Pulse, on the fingertip sensor</div></div>
      <div class="readout"><div class="digits">98%</div><div class="unit">blood oxygen</div><div class="src">On the same fingertip sensor</div></div>
      <div class="readout"><div class="digits">91.4°</div><div class="unit">degrees Fahrenheit</div><div class="src">Skin temperature of a hand, on the thermal camera</div></div>
    </div>
    <p class="note">Example readings, not real data. Yours will be your own, and they are for curiosity, not medical advice.</p>
  </div>
  <div class="grid">
    <div class="card"><h3>From one person to a community science</h3><p>Each session ends with the room comparing notes. One reading is a single story. Fifteen readings side by side start to show a pattern, and a room of neighbors becomes a room of researchers.</p></div>
    <div class="card"><h3>A frame you carry everywhere</h3><p>Every participant takes home a journal we designed and printed ourselves. It has a daily page with three boxes: what you experienced, what you experimented with, and what you would create or change. Use it on how you sleep, how you study, or how you feel after a walk.</p></div>
  </div>
</section>

<section id="method">
  <h2>The six steps of every workshop</h2>
  <p class="short">In short: measure, do the practice, measure again, write it down.</p>
  <p>Every workshop walks the same loop. After one session you can run it on anything: a walk, a stretch, a slow breath before a test.</p>
  <ol class="loop">
    <li><h3>Notice</h3><span>How are you standing, sitting, and breathing right now?</span></li>
    <li><h3>Predict</h3><span>What do you expect this practice to change?</span></li>
    <li><h3>Measure</h3><span>Pulse, body heat, balance. Write down your baseline.</span></li>
    <li><h3>Move</h3><span>Learn the practice from someone who has lived it.</span></li>
    <li><h3>Measure again</h3><span>Same tools, same you. Compare.</span></li>
    <li><h3>Record and share</h3><span>Write what changed, compare with the room, and take the method home.</span></li>
  </ol>
</section>

<section id="see">
  <h2>What the sensors show</h2>
  <p class="short">In short: a thermal camera shows where your hands are warm or cool. A fingertip sensor shows your pulse.</p>
  <div class="screen">
    <h3>Move the slider to step through a practice</h3>
    <div class="sim">
      <svg role="img" aria-label="Simulated thermal image of a hand that changes color as the slider moves" viewBox="0 0 300 340">
        <g id="fingers"><rect x="74" y="50" width="32" height="150" rx="16"/><rect x="114" y="30" width="32" height="170" rx="16"/><rect x="154" y="40" width="32" height="160" rx="16"/><rect x="194" y="70" width="32" height="130" rx="16"/><rect x="30" y="180" width="38" height="110" rx="19" transform="rotate(-32 49 235)"/></g>
        <rect id="palm" x="70" y="160" width="160" height="160" rx="42"/>
        <circle id="core" cx="150" cy="245" r="44"/>
      </svg>
      <div class="col">
        <div class="readout"><div class="digits" id="temp">88.0°</div><div class="unit">hand temperature, °F</div><div class="src">On the thermal camera</div></div>
        <div class="readout"><div class="digits" id="bpm">78</div><div class="unit">beats per minute</div><div class="src">On the fingertip sensor</div></div>
      </div>
    </div>
    <label for="mins" style="font-weight:600">Minutes into the practice: <span id="minsv">0</span></label>
    <input type="range" id="mins" min="0" max="10" step="1" value="0">
    
    <h3>Your pulse, on the screen</h3>
    <svg class="trace" role="img" aria-label="Illustration of a heartbeat line" viewBox="0 0 900 140">
      <polyline points="0,80 50,80 60,20 70,120 80,80 120,80 130,20 140,120 150,80 190,80 200,20 210,120 220,80 260,80 270,20 280,120 290,80 330,80 340,20 350,120 360,80 440,80 450,20 460,120 470,80 550,80 560,20 570,120 580,80 660,80 670,20 680,120 690,80 770,80 780,20 790,120 800,80 900,80" fill="none" stroke="#E8B93A" stroke-width="5" stroke-linejoin="round" stroke-linecap="round"/>
    </svg>
    <div class="breath"><div>Clip a sensor on your finger</div><div>Watch your pulse on a screen as you slow your breath</div></div>
    <p class="note">The hand, the numbers, and the pulse line are a simulation with example values, not real readings. What each person sees will differ, and finding out is the point.</p>
  </div>
</section>

<section id="workshops">
  <h2>The four workshops in our 2027 series</h2>
  <p class="short">In short: four different practices, one each week. The series is called See Your Body Move.</p>
  <p>Four free workshops planned for late February through March 2027 at the Detroit Public Library, Main Library. We plan for about 15 people at each, and more are welcome. Each one stands alone, so come to one or to all four.</p>
  <div class="grid four">
    <div class="card"><div class="num">1</div><div class="tag">Everyday biomechanics</div><h3>How You Carry Yourself</h3><p>Posture, walking, and the stress your body holds through an ordinary day. Led by our student founder.</p></div>
    <div class="card"><div class="num">2</div><div class="tag">Chinese movement tradition</div><h3>Tai Chi</h3><p>Slow, continuous movement and balance, taught by a Detroit tai chi teacher.</p></div>
    <div class="card"><div class="num">3</div><div class="tag">Traditional Chinese Medicine</div><h3>Qigong and Chinese Medicine</h3><p>Breath and movement practices, and the herbs used alongside them, with a practitioner of qigong, herbal medicine, and acupuncture.</p></div>
    <div class="card"><div class="num">4</div><div class="tag">Detroit's traditions</div><h3>Movement as Medicine</h3><p>A healing movement tradition from another Detroit culture, taught by a guest. Residents share the practices they grew up with.</p></div>
  </div>
</section>

<section id="session">
  <h2>What happens at a workshop</h2>
  <p class="short">In short: 90 minutes. You measure, learn, measure again, and write.</p>
  <p>Our plan for 90 minutes with 15 people.</p>
  <div class="scroll">
  <table>
    <thead><tr><th>Time</th><th>What happens</th><th>What you use</th></tr></thead>
    <tbody>
      <tr><td class="n">0:00</td><td>Arrive, sign in, pick up your journal</td><td>Journal</td></tr>
      <tr><td class="n">0:10</td><td>Notice and predict. Then your baseline: pulse, hand heat, balance, breaths per minute, and how you feel from 1 to 5.</td><td>Pulse sensors, thermal camera, timer</td></tr>
      <tr><td class="n">0:25</td><td>The teacher leads the practice</td><td>Open floor</td></tr>
      <tr><td class="n">1:05</td><td>Measure again and compare. Watch your pulse on the screen as you slow your breath.</td><td>Thermal camera, pulse sensors</td></tr>
      <tr><td class="n">1:20</td><td>Write what changed, share with the room, choose one thing to try at home</td><td>Journal</td></tr>
      <tr><td class="n">1:30</td><td>Close</td><td></td></tr>
    </tbody>
  </table>
  </div>
  <h3>How the room is set up</h3>
  <div class="room">
    <svg role="img" aria-label="Sketch of the room from above: a screen at the front, the teacher facing fifteen participants on an open floor, a sensor station on the left, and a journal table by the door on the right" viewBox="0 0 720 430">
      <rect class="wall" x="10" y="10" width="700" height="410" rx="8"/>
      <rect class="scr" x="250" y="24" width="220" height="26" rx="4"/>
      <text class="inv" x="360" y="43" text-anchor="middle">Screen</text>
      <circle class="t" cx="360" cy="96" r="14"/>
      <text x="384" y="101">Teacher</text>
      <g class="p">
        <circle cx="220" cy="170" r="11"/><circle cx="290" cy="160" r="11"/><circle cx="360" cy="156" r="11"/><circle cx="430" cy="160" r="11"/><circle cx="500" cy="170" r="11"/>
        <circle cx="220" cy="240" r="11"/><circle cx="290" cy="232" r="11"/><circle cx="360" cy="228" r="11"/><circle cx="430" cy="232" r="11"/><circle cx="500" cy="240" r="11"/>
        <circle cx="220" cy="310" r="11"/><circle cx="290" cy="304" r="11"/><circle cx="360" cy="300" r="11"/><circle cx="430" cy="304" r="11"/><circle cx="500" cy="310" r="11"/>
      </g>
      <text x="360" y="356" text-anchor="middle">15 participants, room to move</text>
      <rect class="box" x="30" y="150" width="120" height="150" rx="6"/>
      <text x="90" y="216" text-anchor="middle">Sensor</text>
      <text x="90" y="236" text-anchor="middle">station</text>
      <rect class="box" x="570" y="270" width="120" height="100" rx="6"/>
      <text x="630" y="314" text-anchor="middle">Journals</text>
      <text x="630" y="334" text-anchor="middle">and sign-in</text>
      <text x="630" y="400" text-anchor="middle">Door</text>
    </svg>
  </div>
</section>

<section id="journal">
  <h2>The journal everyone takes home</h2>
  <p class="short">In short: a notebook we designed, with a page to fill in each day. It is finished and ready to print.</p>
  <p>Every participant takes home a journal we designed ourselves. Each page below is finished and ready for the printer: 48 pages, 5.5 by 8.5 inches.</p>
  <p>Turn the pages and type in it. This is the format we will print.</p>
  <div class="jwrap">
  <div class="book">
    <div class="paper" id="paper"></div>
    <div class="ctrl"><button id="prev" type="button" class="plain">Previous page</button><span id="pageno" aria-live="polite"></span><button id="next" type="button">Next page</button></div>
  </div>
  <div class="inside"><h3>What is inside</h3>
  <ul class="plain">
    <li>The six-step loop, and how to put a number on a feeling</li>
    <li>A page for each of the four workshops</li>
    <li>Three pages for designing an experiment of your own</li>
    <li>Thirty daily frames and four weekly reviews</li>
    <li>A page for writing your own practice, with room to revise it</li>
  </ul></div>
  </div>
</section>

<section id="ann-arbor">
  <h2>Coming to Ann Arbor</h2>
  <p class="short">In short: the Ann Arbor District Library downtown has agreed to host the same four workshops. Our Detroit teachers are open to teaching there too, and we are looking for a local guest.</p>
  <p>We are working to bring See Your Body Move to Ann Arbor in late February through March 2027: four free workshops and the same method, at the Ann Arbor District Library's Downtown Library, which has agreed to host us. Our Detroit teachers are open to teaching there too. Dates will be announced here.</p>
  <div class="grid">
    <div class="card"><h3>Why Ann Arbor</h3><p>People there walk everywhere and turn up for public events. Its 162 city parks suit practices that grew out of nature. And a university town is curious about both health science and healing traditions.</p></div>
    <div class="card"><h3>What we are looking for</h3><p>An Ann Arbor practitioner of a healing movement tradition to teach the fourth session, and final dates with the library.</p></div>
    <div class="card"><h3>What stays the same</h3><p>The workshops are free and open to anyone. You measure, you move, you measure again, and you take your journal home.</p></div>
  </div>
</section>

<section id="ready">
  <h2>Where we stand</h2>
  <p class="short">In short: the plan, the journal, the teachers, and the room are ready. We need funding for the sensors and the printing.</p>
  <div class="ready">
    <div class="card"><h3>Ready now</h3><ul>
      <li>The method, in six steps</li>
      <li>The journal, designed page by page</li>
      <li>The session plan, minute by minute</li>
      <li>The room layout</li>
      <li>Two teachers who have agreed to lead sessions</li>
      <li>A library that has told us it will host us again</li>
      <li>The equipment, chosen and priced</li>
      <li>A working demo you can try on this page</li>
    </ul></div>
    <div class="card"><h3>Still needed</h3><ul>
      <li>Funding for the sensors and for printing the journals</li>
      <li>A guest teacher for the fourth session</li>
      <li>Confirmed dates with the library</li>
    </ul></div>
  </div>
  <h3>What happens once the sensors and printing are paid for</h3>
  <p>Press the button to see the order of events.</p>
  <div><button id="fund" type="button">Show me</button></div>
  <ol class="set" id="steps">
    <li>Week 1: order the thermal camera and pulse sensors</li>
    <li>Week 1: send the journal to the printer</li>
    <li>Week 2: confirm dates with the library and teachers</li>
    <li>Week 3: post flyers across the city</li>
    <li>Late February: workshop 1, How You Carry Yourself</li>
    <li>March: workshop 2, Tai Chi</li>
    <li>March: workshop 3, Qigong and Chinese Medicine</li>
    <li>March: workshop 4, Movement as Medicine</li>
    <li>After: 60 journals in 60 homes</li>
    <li>Spring 2027: we share what participants found and plan the next series</li>
  </ol>
</section>

<section id="about">
  <h2>About us</h2>
  <p class="short">In short: a student-run group in Detroit, supervised by a parent and a teacher. Nobody is paid.</p>
  <p>The Detroit Movement Initiative is a student-run group. Our founder is a Detroit high school student who leads the weekly tai chi sessions, has taught tai chi and qigong many times, has interned in Traditional Chinese Medicine, and has done research in biophysics technology. We have 5 to 10 regular volunteers, and a parent and a teacher supervise. We are not a registered nonprofit.</p>
  <h3>What we have done so far, on a budget of $0</h3>
  <ul class="plain">
    <li>A free 90-minute public workshop at the Detroit Public Library's Main Library in September, led by our founder. Between 10 and 15 people came from Detroit and metro Detroit, from high schoolers and college students to elders.</li>
    <li>Weekly tai chi sessions at our school, plus visits from local teachers who demonstrate their traditions and teach some moves</li>
    <li>A discussion table in a city park, with the city's permission, where people read and talked about science, movement, health, and their own traditions</li>
    <li>Outreach through flyers, signs, word of mouth, and parks</li>
  </ul>
  <p>At every event people told us the same thing: the hard part is keeping a practice going at home. The journal and the method are our answer.</p>
</section>

<footer>Detroit Movement Initiative · Detroit, Michigan · Free, student-run workshops. Our measurements are for curiosity, not medical advice.</footer>

</main>
<script>
(function(){
  var go1=document.getElementById('go1'),go2=document.getElementById('go2'),go3=document.getElementById('go3');
  var b1=document.getElementById('b1'),b2=document.getElementById('b2');
  var orb=document.getElementById('orb'),cue=document.getElementById('cue'),result=document.getElementById('result');
  var first=null,second=null;
  function count(btn,out,label,done){
    var taps=0,running=false,left=15,timer=null;
    btn.addEventListener('click',function(){
      if(!running){
        running=true;taps=0;left=15;out.textContent='15s';btn.textContent='Tap each beat';
        timer=setInterval(function(){
          left-=1;
          if(left<=0){
            clearInterval(timer);running=false;
            var bpm=taps*4;out.textContent=bpm+' bpm';btn.textContent=label;done(bpm);
          }else{out.textContent=left+'s · '+taps+' beats';}
        },1000);
      }else{taps+=1;out.textContent=left+'s · '+taps+' beats';}
    });
  }
  count(go1,b1,'Count again',function(bpm){first=bpm;go2.disabled=false;go2.classList.remove('ghost');show();});
  count(go3,b2,'Count again',function(bpm){second=bpm;show();});
  go2.addEventListener('click',function(){
    go2.disabled=true;var cycles=0;
    function cycle(){
      if(cycles>=6){orb.className='orb';cue.textContent='Done. Now measure again.';go2.disabled=false;go2.textContent='Breathe again';go3.disabled=false;go3.classList.remove('ghost');return;}
      cycles+=1;orb.className='orb in';cue.textContent='Breathe in';
      setTimeout(function(){orb.className='orb out';cue.textContent='Breathe out';},4000);
      setTimeout(cycle,10000);
    }
    cycle();
  });
  function show(){
    if(first!==null&&second!==null){
      var d=second-first;
      var word=d<0?('Your count went down '+Math.abs(d)+'.'):(d>0?('Your count went up '+d+'.'):'Your count stayed the same.');
      result.textContent='Before: '+first+' bpm. After: '+second+' bpm. '+word+' Write it down: that is your first observation.';
    }else if(first!==null){
      result.textContent='Baseline recorded: '+first+' bpm. Now follow the circle.';
    }
  }
})();
</script>
<script>
(function(){
  var cv=document.getElementById('dots');if(!cv||!cv.getContext)return;
  var cx=cv.getContext('2d'),sh=document.getElementById('share'),ro=document.getElementById('rounds');
  function draw(){var s=+sh.value,r=+ro.value;document.getElementById('sharev').textContent=s;document.getElementById('roundsv').textContent=r;
    var total=60,layer=60,counts=[60];for(var i=0;i<r;i++){layer=layer*s;total+=layer;counts.push(layer);}
    var cs=getComputedStyle(document.documentElement);cx.clearRect(0,0,cv.width,cv.height);
    var cols=[cs.getPropertyValue('--ink').trim(),cs.getPropertyValue('--heat').trim(),cs.getPropertyValue('--glow').trim(),cs.getPropertyValue('--cool').trim(),cs.getPropertyValue('--muted').trim()];
    var n=Math.max(total,1),per=Math.ceil(Math.sqrt(n*cv.width/cv.height)),size=Math.min(cv.width/per,cv.height/Math.ceil(n/per)),k=0;
    counts.forEach(function(c,li){cx.fillStyle=cols[li%cols.length];for(var j=0;j<c;j++){var x=(k%per)*size+size/2,y=Math.floor(k/per)*size+size/2;cx.beginPath();cx.arc(x,y,Math.max(size*0.36,1),0,Math.PI*2);cx.fill();k++;}});
    document.getElementById('reach').textContent='60 people at the workshops could become '+total.toLocaleString()+' people reached.';}
  sh.addEventListener('input',draw);ro.addEventListener('input',draw);draw();
})();
</script>
<script>
(function(){
  var data={};
  function esc(v){return String(v||'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');}
  function f(id,label,ph){return '<label for="'+id+'">'+label+'<input id="'+id+'" value="'+esc(data[id])+'" placeholder="'+(ph||'')+'"></label>';}
  function ta(id,ph){return '<textarea id="'+id+'" aria-label="'+ph+'" placeholder="'+ph+'">'+esc(data[id])+'</textarea>';}
  var pages=[
    function(){return '<div class="e">Detroit Movement Initiative</div><div class="t" style="font-size:40px;margin-top:30px">Observation Journal</div><div>See Your Body Move</div><div class="grow"></div>'+f('j-name','This journal belongs to','Your name')+'<div class="foot"><span>Your observations are your own.</span><span></span></div>';},
    function(){return '<div class="e">How to use this journal</div><div class="t">The loop</div><ol><li><b>Notice</b> how you are standing and breathing.</li><li><b>Predict</b> what will change.</li><li><b>Measure</b> your baseline.</li><li><b>Move.</b> Do the practice.</li><li><b>Measure again</b> and compare.</li><li><b>Record and share.</b></li></ol><div class="foot"><span>Observation Journal</span><span>1</span></div>';},
    function(){return '<div class="e">Workshop page</div><div class="t">Session: Tai Chi</div>'+f('j-pred','I predict','What do you expect to change?')+'<div class="two"><div class="bx"><b>Before</b>'+f('j-b','Pulse','e.g. 78')+'</div><div class="bx"><b>After</b>'+f('j-a','Pulse','e.g. 70')+'</div></div><div id="j-diff" style="font-weight:600" aria-live="polite"></div>'+ta('j-not','What I noticed')+'<div class="foot"><span>Observation Journal</span><span>2</span></div>';},
    function(){return '<div class="e">My own science</div><div class="t">My question, my words</div>'+f('j-q','The question I want to answer','About how I move, feel, rest, or focus')+f('j-w','My word for a feeling','e.g. settled')+f('j-h','How I will notice it','e.g. breaths in one minute')+f('j-fam','A practice from my family or culture to study','')+'<div class="foot"><span>Observation Journal</span><span>3</span></div>';},
    function(){return '<div class="e">Every day · two minutes</div><div class="t">Experience and experiment</div><div class="two grow"><div class="bx"><b>Experience</b>'+ta('j-ex','What I felt or noticed')+'</div><div class="bx"><b>Experiment</b>'+ta('j-ep','What I tried and measured')+'</div></div><div class="bx" style="flex:.7"><b>Create</b>'+ta('j-cr','What I would change, invent, or pass on')+'</div><div class="foot"><span>Observation Journal</span><span>6</span></div>';},
    function(){var d='MTWTFSS'.split('').map(function(x,i){var on=data['j-d'+i]?'true':'false';return '<button type="button" data-d="j-d'+i+'" aria-pressed="'+on+'" aria-label="Day '+(i+1)+'">'+x+'</button>';}).join('');return '<div class="e">Every week · ten minutes</div><div class="t">What the week showed me</div><div style="font-weight:600;font-size:13px">Days I used the frame</div><div class="days">'+d+'</div>'+f('j-pat','A pattern I noticed','')+f('j-keep','One thing I will keep','')+f('j-chg','One thing I will change','')+f('j-who','Who I shared it with','')+'<div class="foot"><span>Observation Journal</span><span>7</span></div>';},
    function(){return '<div class="e">Create</div><div class="t">My practice, version 1</div>'+ta('j-steps','What it is, step by step')+f('j-from','Where it comes from','A teacher, a tradition, my family, my own experiments')+f('j-know','How I know it works for me','')+f('j-teach','Someone I will teach it to','')+'<div class="foot"><span>Observation Journal</span><span>8</span></div>';}
  ];
  var cur=0,paper=document.getElementById('paper');
  if(paper){
    var diff=function(){var el=document.getElementById('j-diff');if(!el)return;var b=parseFloat(data['j-b']),a=parseFloat(data['j-a']);if(isNaN(a)||isNaN(b)){el.textContent='';return;}var d=a-b;el.textContent=d===0?'No change in pulse.':('Pulse '+(d<0?'down ':'up ')+Math.abs(d)+' beats per minute.');};
    var render=function(){paper.innerHTML=pages[cur]();document.getElementById('pageno').textContent='Page '+(cur+1)+' of '+pages.length;document.getElementById('prev').disabled=cur===0;document.getElementById('next').disabled=cur===pages.length-1;diff();};
    paper.addEventListener('input',function(e){if(e.target.id){data[e.target.id]=e.target.value;diff();}});
    paper.addEventListener('click',function(e){var b=e.target.closest('button[data-d]');if(!b)return;var on=b.getAttribute('aria-pressed')!=='true';b.setAttribute('aria-pressed',on?'true':'false');data[b.dataset.d]=on;});
    document.getElementById('prev').addEventListener('click',function(){if(cur>0){cur--;render();}});
    document.getElementById('next').addEventListener('click',function(){if(cur<pages.length-1){cur++;render();}});
    render();
  }
  var mins=document.getElementById('mins');
  if(mins){
    var mix=function(a,b,t){return 'rgb('+a.map(function(v,i){return Math.round(v+(b[i]-v)*t);}).join(',')+')';};
    var sim=function(){var m=+mins.value,t=m/10;document.getElementById('minsv').textContent=m;
      document.getElementById('fingers').setAttribute('fill',mix([30,58,138],[249,115,22],t));
      document.getElementById('palm').setAttribute('fill',mix([76,42,158],[251,146,60],t));
      document.getElementById('core').setAttribute('fill',mix([109,63,196],[253,224,71],t));
      document.getElementById('temp').textContent=(88+4*t).toFixed(1)+'\u00b0';
      document.getElementById('bpm').textContent=Math.round(78-10*t);};
    mins.addEventListener('input',sim);sim();
  }
  var fund=document.getElementById('fund');
  if(fund){var steps=[].slice.call(document.querySelectorAll('#steps li'));
    fund.addEventListener('click',function(){steps.forEach(function(li){li.classList.remove('lit');});fund.disabled=true;var i=0;(function go(){if(i>=steps.length){fund.disabled=false;fund.textContent='Show me again';return;}steps[i].classList.add('lit');i++;setTimeout(go,450);})();});}
})();
</script>
<script>
(function(){
  var links=[].slice.call(document.querySelectorAll('nav ul a'));
  var map={};links.forEach(function(a){map[a.getAttribute('href').slice(1)]=a});
  if(!('IntersectionObserver' in window))return;
  var io=new IntersectionObserver(function(es){es.forEach(function(e){
    if(e.isIntersecting&&map[e.target.id]){links.forEach(function(a){a.removeAttribute('aria-current')});map[e.target.id].setAttribute('aria-current','true');}
  })},{rootMargin:'-20% 0px -70% 0px'});
  document.querySelectorAll('main section[id]').forEach(function(x){io.observe(x)});
})();
</script>
</body>
</html>
