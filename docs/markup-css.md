# Squelette HTML et CSS exacts

Copie mécanique d'`index.html` (tout sauf le script). Toute modification du CSS ou du HTML se reporte ici.
Explications et comportements : [interface.md](interface.md).

## En-tête du document
```html
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>NGC 4696 — Comment un trou noir se nourrit</title>
```

## CSS (contenu de `<style>`)
```css
  :root{
    --void:#05070d;
    --panel-bg: rgba(12,17,31,0.74);
    --panel-border: rgba(126,146,196,0.22);
    --hairline: rgba(140,158,199,0.30);
    --text-1:#e9edf7;
    --text-2:#9aa6c4;
    --text-3-solid:#6b7594;
    --phase-hot:#bfe3ff;
    --phase-warm:#ff9d52;
    --phase-cold:#ef4d8f;
    --jet:#b48cff;
    --accent:#5fd4c8;
    --accent-dim: rgba(95,212,200,0.32);
    --font-display: ui-serif, "Iowan Old Style", "Palatino Linotype", "URW Palladio", Georgia, serif;
    --font-body: -apple-system, BlinkMacSystemFont, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
    --font-mono: ui-monospace, "SF Mono", "JetBrains Mono", Menlo, Consolas, "Roboto Mono", monospace;
  }
  *{box-sizing:border-box;}
  html,body{
    margin:0; height:100%; width:100%; overflow:hidden;
    background:var(--void); color:var(--text-1);
    font-family:var(--font-body);
    -webkit-font-smoothing:antialiased;
    -webkit-overflow-scrolling:none;
    overscroll-behavior:none;
    touch-action:none;
  }
  #scene{position:fixed; inset:0; width:100%; height:100%; touch-action:none; cursor:grab; -webkit-touch-callout:none;}
  #scene.dragging{cursor:grabbing;}

  #fallback{
    position:fixed; inset:0; display:none; align-items:center; justify-content:center;
    padding:2rem; text-align:center; font-family:var(--font-body); color:var(--text-2);
  }
  #fallback.show{display:flex;}

  .veil{
    position:fixed; inset:0; background:var(--void); z-index:50;
    display:flex; align-items:center; justify-content:center;
    transition:opacity .6s ease;
    font-family:var(--font-mono); font-size:.72rem; letter-spacing:.14em;
    color:var(--text-3-solid); text-transform:uppercase;
  }
  .veil.hidden{opacity:0; pointer-events:none;}

  a{color:var(--accent);}

  .masthead{
    position:fixed; top:0; left:0; z-index:10;
    padding:1.1rem 1.3rem .9rem;
    max-width:min(420px, 78vw);
    pointer-events:none;
  }
  .masthead-kicker{
    font-family:var(--font-mono); font-size:.62rem; letter-spacing:.16em;
    color:var(--text-3-solid); text-transform:uppercase; margin:0 0 .35rem;
  }
  .masthead-title{
    font-family:var(--font-display); font-weight:500; font-style:italic;
    font-size:1.28rem; line-height:1.28; margin:0 0 .3rem; color:var(--text-1);
    text-wrap:balance;
    border-bottom:1px solid var(--hairline); padding-bottom:.5rem;
  }
  .masthead-sub{
    font-size:.76rem; line-height:1.5; color:var(--text-2); margin:0; max-width:36ch;
  }
  .masthead-sub b{color:var(--text-1); font-weight:600;}
  .paper-link{
    position:fixed; left:1.1rem; bottom:1rem; z-index:11;
    display:inline-block; margin:0; pointer-events:auto;
    font-family:var(--font-mono); font-size:.6rem; line-height:1.55;
    letter-spacing:.02em; color:var(--text-3-solid); text-decoration:none;
    border-bottom:1px dotted var(--hairline); padding-bottom:1px;
    transition:color .15s ease, border-color .15s ease;
    max-width:46ch;
    text-shadow:0 1px 6px rgba(0,0,0,.85);
  }
  .paper-link:hover{color:var(--accent); border-bottom-color:var(--accent);}
  .paper-link .ext{opacity:.85;}

  .console{
    position:fixed; right:1rem; bottom:1rem; z-index:10;
    width:290px; max-height:calc(100vh - 4.8rem);
    display:flex; flex-direction:column; overflow:hidden;
    background:var(--panel-bg); border:1px solid var(--panel-border);
    border-radius:10px; backdrop-filter:blur(14px) saturate(140%);
    -webkit-backdrop-filter:blur(14px) saturate(140%);
    box-shadow:0 20px 50px -20px rgba(0,0,0,.6);
  }
  .console.sheet-dragging{transition:none !important;}
  .sheet-handle{
    flex:none; display:flex; justify-content:center;
    padding:.6rem 0 .5rem; cursor:grab; touch-action:none;
  }
  .sheet-handle:active{cursor:grabbing;}
  .sheet-handle .bar{width:38px; height:4px; border-radius:2px; background:var(--hairline);}
  .sheet-handle:focus-visible{outline:2px solid var(--accent); outline-offset:-2px; border-radius:8px;}
  .console-body{overflow-y:auto; padding:.1rem .95rem 1rem; transition:opacity .25s ease;}
  .console.lowered .console-body{opacity:0; pointer-events:none; overflow:hidden;}
  .console-body::-webkit-scrollbar{width:6px;}
  .console-body::-webkit-scrollbar-thumb{background:var(--hairline); border-radius:3px;}

  .lang-row{display:flex; align-items:center; margin-bottom:.35rem;}
  .lang-chip{
    position:relative; display:inline-flex; align-items:center; gap:.4rem;
    padding:.32rem .6rem; border:1px solid var(--hairline); border-radius:999px;
    background:rgba(140,158,199,.10); cursor:pointer;
    font-family:var(--font-mono); font-size:.72rem; letter-spacing:.08em; color:var(--text-1);
  }
  .lang-chip:focus-within{outline:2px solid var(--accent); outline-offset:2px;}
  .lang-chip select{
    position:absolute; inset:0; width:100%; height:100%;
    opacity:0; cursor:pointer; appearance:none; -webkit-appearance:none; border:0; margin:0;
  }
  .lang-chip select option{background:#0c111f; color:#e9edf7;}

  .section-label{
    font-family:var(--font-mono); font-size:.62rem; letter-spacing:.14em;
    text-transform:uppercase; color:var(--text-3-solid);
    margin:.9rem 0 .5rem;
  }

  .legend-row{display:flex; align-items:center; gap:.55rem; margin:.4rem 0; font-size:.79rem; color:var(--text-2);}
  .swatch{width:9px; height:9px; border-radius:50%; flex:none;}
  .swatch.hot{background:var(--phase-hot); box-shadow:0 0 8px var(--phase-hot);}
  .swatch.warm{background:var(--phase-warm); box-shadow:0 0 8px var(--phase-warm);}
  .swatch.cold{background:var(--phase-cold); box-shadow:0 0 8px var(--phase-cold);}
  .swatch.jet{background:var(--jet); box-shadow:0 0 8px var(--jet);}
  .swatch.bh{background:#fff; box-shadow:0 0 10px #fff;}

  .grad-bar{
    height:6px; border-radius:3px; margin:.5rem 0 .3rem;
    background:linear-gradient(90deg, var(--phase-hot), var(--phase-warm) 55%, var(--phase-cold));
  }
  .grad-ticks{display:flex; justify-content:space-between; font-family:var(--font-mono); font-size:.6rem; color:var(--text-3-solid);}

  .toggle-row{
    display:flex; align-items:center; justify-content:space-between; gap:.5rem;
    margin:.42rem 0; font-size:.79rem; color:var(--text-2);
  }
  .switch{position:relative; width:30px; height:17px; flex:none; cursor:pointer;}
  .switch input{position:absolute; inset:0; opacity:0; margin:0; cursor:pointer;}
  .switch .track{
    position:absolute; inset:0; background:rgba(140,158,199,.22);
    border:1px solid var(--hairline); border-radius:20px; transition:background .15s ease, border-color .15s ease;
  }
  .switch .knob{
    position:absolute; top:2px; left:2px; width:11px; height:11px; border-radius:50%;
    background:var(--text-2); transition:transform .16s ease, background .16s ease;
  }
  .switch input:checked + .track{background:var(--accent-dim); border-color:var(--accent);}
  .switch input:checked + .track .knob{transform:translateX(13px); background:var(--accent);}
  .switch input:focus-visible + .track{outline:2px solid var(--accent); outline-offset:2px;}

  .btn-row{display:flex; gap:.4rem; margin:.5rem 0 .2rem;}
  button{
    font-family:var(--font-body); font-size:.76rem; color:var(--text-1);
    background:rgba(140,158,199,.10); border:1px solid var(--hairline);
    border-radius:6px; padding:.42rem .6rem; cursor:pointer;
    transition:background .15s ease, border-color .15s ease, color .15s ease;
  }
  button:hover{background:rgba(140,158,199,.18);}
  button:focus-visible{outline:2px solid var(--accent); outline-offset:2px;}
  button.primary{border-color:var(--accent-dim); color:var(--accent);}
  button.primary:hover{background:var(--accent-dim);}
  button.view-btn{flex:1; text-align:center;}
  button.view-btn.active{border-color:var(--accent); color:var(--accent); background:var(--accent-dim);}

  .speed-row{display:flex; align-items:center; gap:.55rem; margin:.5rem 0 .1rem;}
  .speed-row input[type=range]{flex:1; accent-color:var(--accent); height:16px;}
  .speed-val{
    font-family:var(--font-mono); font-variant-numeric:tabular-nums;
    font-size:.72rem; color:var(--text-2); width:2.6em; text-align:right;
  }

  .music-volume{display:flex; align-items:center; gap:.5rem; margin:.05rem 0 .2rem;}
  .music-volume input{min-width:0; flex:1; height:16px; accent-color:var(--accent);}
  .speed-row input[type=range],
  .music-volume input[type=range]{
    appearance:none; -webkit-appearance:none;
    background:transparent; border:0; padding:0;
  }
  .speed-row input[type=range]::-webkit-slider-runnable-track,
  .music-volume input[type=range]::-webkit-slider-runnable-track{
    height:3px; border:0; border-radius:999px;
    background:rgba(140,158,199,.22);
  }
  .speed-row input[type=range]::-webkit-slider-thumb,
  .music-volume input[type=range]::-webkit-slider-thumb{
    appearance:none; -webkit-appearance:none;
    width:10px; height:10px; margin-top:-3.5px;
    border:0; border-radius:50%; background:var(--accent);
    box-shadow:0 0 0 2px rgba(11,16,30,.82);
  }
  .speed-row input[type=range]::-moz-range-track,
  .music-volume input[type=range]::-moz-range-track{
    height:3px; border:0; border-radius:999px;
    background:rgba(140,158,199,.22);
  }
  .speed-row input[type=range]::-moz-range-progress,
  .music-volume input[type=range]::-moz-range-progress{
    height:3px; border-radius:999px; background:rgba(105,230,220,.5);
  }
  .speed-row input[type=range]::-moz-range-thumb,
  .music-volume input[type=range]::-moz-range-thumb{
    width:10px; height:10px; border:0; border-radius:50%;
    background:var(--accent); box-shadow:0 0 0 2px rgba(11,16,30,.82);
  }
  .speed-row input[type=range]:focus-visible,
  .music-volume input[type=range]:focus-visible{outline:none;}
  .speed-row input[type=range]:focus-visible::-webkit-slider-thumb,
  .music-volume input[type=range]:focus-visible::-webkit-slider-thumb{
    box-shadow:0 0 0 3px var(--accent-dim);
  }
  .speed-row input[type=range]:focus-visible::-moz-range-thumb,
  .music-volume input[type=range]:focus-visible::-moz-range-thumb{
    box-shadow:0 0 0 3px var(--accent-dim);
  }
  .music-value{
    width:3em; text-align:right; font-family:var(--font-mono);
    font-variant-numeric:tabular-nums; font-size:.65rem; color:var(--text-2);
  }

  details.info{margin-top:.9rem; border-top:1px solid var(--hairline); padding-top:.6rem;}
  details.info summary{
    font-family:var(--font-mono); font-size:.62rem; letter-spacing:.14em;
    text-transform:uppercase; color:var(--accent); cursor:pointer;
    list-style:none; display:flex; align-items:center; gap:.4rem;
  }
  details.info summary::-webkit-details-marker{display:none;}
  details.info summary::before{content:"+"; font-size:.9rem;}
  details.info[open] summary::before{content:"–";}
  details.info p{font-size:.76rem; line-height:1.55; color:var(--text-2); margin:.55rem 0;}
  details.info p b{color:var(--text-1);}
  details.info .cite{font-family:var(--font-mono); font-size:.65rem; color:var(--text-3-solid); line-height:1.6;}
  .help-block{margin:.7rem 0 .95rem; padding-bottom:.75rem; border-bottom:1px solid var(--hairline);}
  .help-block .section-label{margin:.7rem 0 .45rem;}
  .help-group-label{
    margin:.65rem 0 .4rem; font-family:var(--font-mono); font-size:.64rem;
    letter-spacing:.06em; color:var(--text-1);
  }
  .help-list{display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:.42rem; margin:0;}
  .help-item{
    min-width:0; padding:.42rem .48rem;
    border:1px solid var(--hairline); border-radius:6px;
    background:rgba(140,158,199,.055);
  }
  .help-list dt,.help-list dd{margin:0;}
  .help-list dd{margin-top:.3rem; font-size:.69rem; line-height:1.4; color:var(--text-2);}
  .help-list kbd{
    display:inline-block; max-width:100%; padding:.16rem .34rem;
    border:1px solid var(--hairline); border-bottom-color:rgba(166,181,218,.42);
    border-radius:4px; background:rgba(140,158,199,.11);
    font-family:var(--font-mono); font-size:.59rem; line-height:1.35;
    color:var(--text-1); white-space:normal;
  }
  @media(max-width:380px){.help-list{grid-template-columns:1fr;}}

  .dimmed{opacity:.32; pointer-events:none; transition:opacity .25s ease;}

  .ai-badge{
    font-family:var(--font-mono); font-size:.54rem; letter-spacing:.06em;
    color:var(--text-3-solid); opacity:.9; margin:0 0 .45rem;
    white-space:nowrap; overflow:hidden; text-overflow:ellipsis;
  }
  .ai-badge::before{content:"✦ "; color:var(--accent);}

  /* Fullscreen mode: a single tap/click on the empty scene hides every
     overlay; another tap brings them back. */
  .masthead, .console{
    transition:opacity .35s ease, visibility .35s ease, transform .3s ease;
  }
  body.fullscreen .masthead,
  body.fullscreen .console{
    opacity:0; visibility:hidden; pointer-events:none;
  }

  @media (max-width: 640px){
    .console{width:calc(100vw - 1.6rem); left:.8rem; right:.8rem; bottom:.8rem; max-height:50vh; font-size:14px;}
    .console-body{padding:.15rem 1rem 1.1rem;}
    .lang-row{
      margin-left:-1rem; margin-right:-1rem;
      padding-left:1rem; padding-right:1rem;
      touch-action:none;
    }
    .masthead{max-width:calc(100vw - 1.6rem); padding:.8rem 1rem .7rem;}
    .masthead-title{font-size:1.1rem;}
    .masthead-sub{font-size:.82rem;}
    .masthead-kicker{font-size:.68rem;}
    .paper-link{position:static; margin-top:.6rem; max-width:100%; font-size:.68rem;}
    .ai-badge{font-size:.52rem;}
    .section-label{font-size:.68rem; margin:1.1rem 0 .6rem;}
    .legend-row{font-size:.85rem; margin:.5rem 0; gap:.65rem;}
    .toggle-row{font-size:.85rem; margin:.3rem 0; min-height:36px;}
    .switch{width:42px; height:24px;}
    .switch .knob{width:16px; height:16px; top:4px; left:4px;}
    .switch input:checked + .track .knob{transform:translateX(18px);}
    .btn-row{gap:.5rem;}
    button{font-size:.85rem; padding:.6rem .65rem;}
    .lang-chip{font-size:.8rem; padding:.4rem .7rem;}
    details.info p{font-size:.82rem;}
    details.info summary{padding:.25rem 0;}
    .speed-row{gap:.65rem; margin:.6rem 0 .2rem;}
    .speed-row input[type=range]{height:32px;}
    .speed-val{font-size:.78rem;}
  }
  @media (max-width: 420px){
    .masthead-title{font-size:.95rem;}
    .masthead-sub{font-size:.76rem;}
    .console-body{padding:.1rem .85rem .85rem;}
    .lang-row{margin-left:-.85rem; margin-right:-.85rem; padding-left:.85rem; padding-right:.85rem;}
    .console{font-size:13px;}
    .legend-row{font-size:.8rem;}
    .toggle-row{font-size:.8rem;}
    button{font-size:.8rem; padding:.5rem .55rem;}
  }
  @media (prefers-reduced-motion: reduce){
    * { scroll-behavior:auto !important; }
  }
```

## Corps HTML (avant `<script>`)
```html
<body>

<canvas id="scene" aria-label="NGC 4696"></canvas>

<div class="veil" id="veil">…</div>

<div id="fallback">
  <div>
    <p><b id="fb-title">WebGL indisponible.</b></p>
    <p id="fb-body">Ce navigateur ne semble pas supporter WebGL, nécessaire à cette visualisation 3D.</p>
  </div>
</div>

<header class="masthead" id="masthead">
  <p class="ai-badge" id="credit"></p>
  <p class="masthead-kicker" id="m-kicker"></p>
  <h1 class="masthead-title" id="m-title"></h1>
  <p class="masthead-sub" id="m-sub"></p>
  <a class="paper-link" id="paper-link" href="https://iopscience.iop.org/article/10.3847/2041-8213/ae81ae" target="_blank" rel="noopener"><span id="src-label"></span> Hlavacek-Larrondo, J. et al. (2026), &quot;JWST reveals how black holes are fed&quot;, ApJL · doi:10.3847/2041-8213/ae81ae <span class="ext">↗</span></a>
</header>

<div class="console" id="console">
  <div class="sheet-handle" id="sheet-handle" role="button" tabindex="0" aria-label="Toggle panel"><span class="bar"></span></div>
  <div class="console-body">
  <div class="lang-row">
    <label class="lang-chip">
      <span aria-hidden="true">🌐</span><span id="lang-code">EN</span>
      <select id="lang-select" aria-label="Language">
        <option value="en">English</option>
        <option value="fr">Français</option>
        <option value="es">Español</option>
        <option value="pt">Português</option>
        <option value="de">Deutsch</option>
        <option value="ru">Русский</option>
        <option value="zh">中文</option>
        <option value="ja">日本語</option>
        <option value="ar">العربية</option>
        <option value="hi">हिन्दी</option>
      </select>
    </label>
  </div>

  <p class="section-label" id="lbl-render"></p>
  <div class="btn-row">
    <button class="view-btn active" id="mode-schema"></button>
    <button class="view-btn" id="mode-art"></button>
  </div>
  <div class="toggle-row"><span id="lb-camview"></span>
    <label class="switch"><input type="checkbox" id="tg-camview" checked><span class="track"><span class="knob"></span></span></label>
  </div>

  <div id="legend-section">
  <p class="section-label" id="lbl-legend"></p>
  <div class="legend-row"><span class="swatch hot"></span><span id="ph-hot"></span></div>
  <div class="legend-row"><span class="swatch warm"></span><span id="ph-warm"></span></div>
  <div class="legend-row"><span class="swatch cold"></span><span id="ph-cold"></span></div>
  <div class="legend-row"><span class="swatch jet"></span><span id="ph-jet"></span></div>
  <div class="legend-row"><span class="swatch bh"></span><span id="ph-bh"></span></div>
  <div class="grad-bar" aria-hidden="true"></div>
  <div class="grad-ticks"><span>~10⁸ K</span><span>~10³–10⁴ K</span><span>~10–100 K</span></div>
  </div>

  <p class="section-label" id="lbl-layers"></p>
  <div class="toggle-row"><span id="lb-atmo"></span>
    <label class="switch"><input type="checkbox" id="tg-atmo" checked><span class="track"><span class="knob"></span></span></label>
  </div>
  <div class="toggle-row"><span id="lb-fil"></span>
    <label class="switch"><input type="checkbox" id="tg-fil" checked><span class="track"><span class="knob"></span></span></label>
  </div>
  <div class="toggle-row" id="row-disk"><span id="lb-disk"></span>
    <label class="switch"><input type="checkbox" id="tg-disk" checked><span class="track"><span class="knob"></span></span></label>
  </div>
  <div class="toggle-row"><span id="lb-jet"></span>
    <label class="switch"><input type="checkbox" id="tg-jet" checked><span class="track"><span class="knob"></span></span></label>
  </div>
  <div class="toggle-row"><span id="lb-gal"></span>
    <label class="switch"><input type="checkbox" id="tg-gal"><span class="track"><span class="knob"></span></span></label>
  </div>
  <div class="toggle-row"><span id="lb-uni"></span>
    <label class="switch"><input type="checkbox" id="tg-uni"><span class="track"><span class="knob"></span></span></label>
  </div>

  <p class="section-label" id="lbl-anim"></p>
  <div class="btn-row">
    <button class="primary" id="btn-play" style="flex:1;"></button>
    <button id="btn-reset" style="flex:1;"></button>
  </div>
  <div class="speed-row">
    <input type="range" id="speed" min="0.01" max="3" step="0.01" value="0.8" aria-label="Speed">
    <span class="speed-val" id="speed-val">0.8×</span>
  </div>
  <div class="toggle-row"><span id="lb-auto"></span>
    <label class="switch"><input type="checkbox" id="tg-auto" checked><span class="track"><span class="knob"></span></span></label>
  </div>
  <div id="music-controls">
    <div class="music-volume">
      <input id="music-volume" type="range" min="0" max="100" step="1" value="35">
      <output class="music-value" id="music-value" for="music-volume">35%</output>
    </div>
    <div class="toggle-row">
      <span id="music-label"></span>
      <label class="switch"><input type="checkbox" id="music-toggle" checked><span class="track"><span class="knob"></span></span></label>
    </div>
  </div>
  <audio id="background-music" src="assets/orbite-secrete.mp3" preload="auto" loop></audio>

  <p class="section-label" id="lbl-views"></p>
  <div class="btn-row">
    <button class="view-btn" id="view-univ"></button>
    <button class="view-btn active" id="view-wide"></button>
    <button class="view-btn" id="view-disk"></button>
  </div>

  <details class="info">
    <summary id="about-summary"></summary>
    <div class="help-block">
      <p class="section-label" id="help-title"></p>
      <p class="help-group-label" id="help-keyboard-label"></p>
      <dl class="help-list" id="help-keyboard"></dl>
      <p class="help-group-label" id="help-gestures-label"></p>
      <dl class="help-list" id="help-gestures"></dl>
    </div>
    <p class="section-label" id="about-reconstruction-label"></p>
    <p id="about-1"></p>
    <p id="about-2"></p>
    <p id="about-3"></p>
    <p style="margin:.9rem 0 .5rem; font-family:var(--font-mono); font-size:.62rem; letter-spacing:.14em; text-transform:uppercase; color:var(--accent);" id="about-gratitude-label"></p>
    <p id="about-4"></p>
    <p class="cite">Hlavacek-Larrondo, J. et al. (2026), <a href="https://iopscience.iop.org/article/10.3847/2041-8213/ae81ae" target="_blank" rel="noopener">"JWST reveals how black holes are fed"</a>, ApJL. doi:<a href="https://doi.org/10.3847/2041-8213/ae81ae" target="_blank" rel="noopener">10.3847/2041-8213/ae81ae</a> — NGC 1275 (Perseus): similar structure.</p>
  </details>
  </div>
</div>
```
