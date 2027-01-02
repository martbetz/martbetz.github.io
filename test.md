---
title: Test Page
layout: page
body_class: colour-test-page
---

<head>
<meta name="robots" content="noindex, nofollow, noimageindex, noarchive, nocache, nosnippet">
</head>

<style>
  :root {
    --test-border: #808080;
  }
  .swatch-list {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    margin: 20px auto 0 auto;
    width: 262px;
    padding: 16px 24px;
    border: 2px solid var(--test-border);
    box-sizing: border-box;
    text-align: left;
  }
  .swatch-row {
    display: flex;
    align-items: center;
    gap: 12px;
    width: 100%;
  }
  .swatch-box {
    width: 24px;
    height: 24px;
    flex: 0 0 24px;
    border: 1px solid var(--test-border);
    box-sizing: border-box;
  }
  .swatch-label {
    font-family: 'Lato', sans-serif;
    font-size: 0.95em;
  }
  .swatch-hex {
    font-weight: 600;
  }
  .swatch-desc {
    margin-left: 12px;
  }
  .range-box {
    width: min(calc(100vw - 80px), 400px);
    height: 50px;
    margin: 0 auto;
    border: 2px solid var(--test-border);
    box-sizing: border-box;
  }
</style>

<p style="margin-top: -0px">
  <font size="4">
    <div align="left">
      This is just a test page; there’s nothing of intetest here (not unless reading a load of nonsense and staring at random shapes floats your boat).
    </div>
  </font>
</p>

<hr>

<!-- Web Page Colours -->

<div style="text-align:center;">

  <h3 style="text-align:center;margin-top:50px;margin-bottom:30px;"><u>Page Colours</u></h3>

  <!-- Light Mode -->
  <h4 style="text-align:center;margin-top:20px;margin-bottom:16px;">Light Mode</h4>

  <div style="width:210px;margin:0 auto;padding:24px;background:#E8E8D8;color:#333333;text-align:center;border:2px solid var(--test-border);">
    <b>This combination provides a <strong>warm off-white (cream) background</strong> with <strong>near-black (charcoal) text</strong>, rather than the harsher combination of pure white and pure black.</b>
  </div>

  <br>

  <!-- Colour Swatches -->
  <div class="swatch-list">
    <div class="swatch-row">
      <span class="swatch-box" style="background:#E8E8D8;"></span>
      <span class="swatch-label"><span class="swatch-hex">#E8E8D8</span><span class="swatch-desc">(cream)</span></span>
    </div>
    <div class="swatch-row">
      <span class="swatch-box" style="background:#333333;"></span>
      <span class="swatch-label"><span class="swatch-hex">#333333</span><span class="swatch-desc">(charcoal)</span></span>
    </div>
  </div>

  <br>

  <!-- Hyperlink Colours -->

  <div style="width:210px;margin:0 auto;margin-top:20px;padding:24px;background:#E8E8D8;color:#333333;text-align:center;border:2px solid var(--test-border);">
    <b>Links are dark
    <span style="color:#B000B0;">magenta</span>,
    hovered-over links are dark
    <span style="color:#008B8B;">cyan</span>,
    and inline/block code is dark
    <span style="color:#937500;">yellow</span>.</b>
  </div>

  <br>

  <!-- Colour Swatches -->
  <div class="swatch-list">
    <div class="swatch-row">
      <span class="swatch-box" style="background:#B000B0;"></span>
      <span class="swatch-label"><span class="swatch-hex">#B000B0</span><span class="swatch-desc">(magenta)</span></span>
    </div>
    <div class="swatch-row">
      <span class="swatch-box" style="background:#008B8B;"></span>
      <span class="swatch-label"><span class="swatch-hex">#008B8B</span><span class="swatch-desc">(cyan)</span></span>
    </div>
    <div class="swatch-row">
      <span class="swatch-box" style="background:#937500;"></span>
      <span class="swatch-label"><span class="swatch-hex">#937500</span><span class="swatch-desc">(yellow)</span></span>
    </div>
  </div>

  <br><br>

  <!-- Dark Mode -->
  <h4 style="text-align:center;margin-top:20px;margin-bottom:16px;">Dark Mode</h4>

  <div style="width:210px;margin:0 auto;padding:24px;background:#404040;color:#F2F2F2;text-align:center;border:2px solid var(--test-border);">
    <b>This combination provides a <strong>dark grey background</strong> with <strong>light grey text</strong>, rather than the harsher combination of pure black and pure white.</b>
  </div>

  <br>

  <!-- Colour Swatches -->
  <div class="swatch-list">
    <div class="swatch-row">
      <span class="swatch-box" style="background:#404040;"></span>
      <span class="swatch-label"><span class="swatch-hex">#404040</span><span class="swatch-desc">(dark grey)</span></span>
    </div>
    <div class="swatch-row">
      <span class="swatch-box" style="background:#F2F2F2;"></span>
      <span class="swatch-label"><span class="swatch-hex">#F2F2F2</span><span class="swatch-desc">(light grey)</span></span>
    </div>
  </div>

  <br>

  <!-- Hyperlink Colours -->

  <div style="width:210px;margin:0 auto;margin-top:20px;padding:24px;background:#404040;color:#F2F2F2;text-align:center;border:2px solid var(--test-border);">
    <b>Links are
    <span style="color:#00CCCC;">cyan</span>,
    hovered-over links are
    <span style="color:#F55FFF;">magenta</span>,
    and inline/block code text is
    <span style="color:#ECC33E;">yellow</span>.</b>
  </div>

  <br>

  <!-- Colour Swatches -->
  <div class="swatch-list">
    <div class="swatch-row">
      <span class="swatch-box" style="background:#00CCCC;"></span>
      <span class="swatch-label"><span class="swatch-hex">#00CCCC</span><span class="swatch-desc">(cyan)</span></span>
    </div>
    <div class="swatch-row">
      <span class="swatch-box" style="background:#F55FFF;"></span>
      <span class="swatch-label"><span class="swatch-hex">#F55FFF</span><span class="swatch-desc">(magenta)</span></span>
    </div>
    <div class="swatch-row">
      <span class="swatch-box" style="background:#ECC33E;"></span>
      <span class="swatch-label"><span class="swatch-hex">#ECC33E</span><span class="swatch-desc">(yellow)</span></span>
    </div>
  </div>

  <br><br>

  <!-- Favicon (Logo) Colours -->

  <h3 style="text-align:center;margin-top:20px;margin-bottom:20px;"><u>Favicon Colours</u></h3>

  <div style="width:128px;height:128px;position:relative;background:transparent;margin:0 auto;">
    <!-- Grey -->
    <div style="position:absolute;left:16px;top:16px;width:40px;height:40px;background:#595959;"></div>
    <!-- Deep Cyan -->
    <div style="position:absolute;left:56px;top:16px;width:40px;height:40px;background:#00B0B0;"></div>
    <!-- Deep Magenta -->
    <div style="position:absolute;left:16px;top:56px;width:40px;height:40px;background:#CB00CB;"></div>
    <!-- Deep Yellow -->
    <div style="position:absolute;left:72px;top:72px;width:40px;height:40px;background:#ECC33E;"></div>
  </div>

  <!-- Colour Swatches -->
  <div class="swatch-list">
    <div class="swatch-row">
      <span class="swatch-box" style="background:#00B0B0;"></span>
      <span class="swatch-label"><span class="swatch-hex">#00B0B0</span><span class="swatch-desc">(cyan)</span></span>
    </div>
    <div class="swatch-row">
      <span class="swatch-box" style="background:#CB00CB;"></span>
      <span class="swatch-label"><span class="swatch-hex">#CB00CB</span><span class="swatch-desc">(magenta)</span></span>
    </div>
    <div class="swatch-row">
      <span class="swatch-box" style="background:#ECC33E;"></span>
      <span class="swatch-label"><span class="swatch-hex">#ECC33E</span><span class="swatch-desc">(yellow)</span></span>
    </div>
    <div class="swatch-row">
      <span class="swatch-box" style="background:#595959;"></span>
      <span class="swatch-label"><span class="swatch-hex">#595959</span><span class="swatch-desc">(grey)</span></span>
    </div>
  </div>

  <br><br>

  <hr>

  <br><br>

  <!-- Image Ratio Set -->

  <h3 style="text-align:center;margin-top:20px;margin-bottom:30px;"><u>Image Ratio Set</u></h3>

  <!-- 2:3 Portrait (max-height: 500px => max-width: 333.33px) -->
  <div style="
    width:min(calc((100vw - 80px) * 2 / 3), 333.33px);
    max-height:500px;
    aspect-ratio:2/3;
    margin:0 auto;
    background:#777777;
    color:#FFFFFF;
    display:flex;
    align-items:center;
    justify-content:center;">
    <b>Vertical (2:3)</b>
  </div>

  <br>

  <!-- 3:2 Landscape (max-width: 500px) -->
  <div style="
    width:min(calc(100vw - 80px), 500px);
    aspect-ratio:3/2;
    margin:0 auto;
    margin-top:20px;
    background:#777777;
    color:#FFFFFF;
    display:flex;
    align-items:center;
    justify-content:center;">
    <b>Horizontal (3:2)</b>
  </div>

  <br>

  <!-- 4:3 Landscape (max-width: 500px) -->
  <div style="
    width:min(calc(100vw - 80px), 500px);
    aspect-ratio:4/3;
    margin:0 auto;
    margin-top:20px;
    background:#777777;
    color:#FFFFFF;
    display:flex;
    align-items:center;
    justify-content:center;">
    <b>Panoramic Vertical (4:3)</b>
  </div>

  <br>

  <!-- 6:2 Landscape (max-width: 500px) -->
  <div style="
    width:min(calc(100vw - 80px), 500px);
    aspect-ratio:6/2;
    margin:0 auto;
    margin-top:20px;
    background:#777777;
    color:#FFFFFF;
    display:flex;
    align-items:center;
    justify-content:center;">
    <b>Panoramic Horizontal (3:1)</b>
  </div>

  <br>

  <!-- 9:2 Landscape (max-width: 500px) -->
  <div style="
    width:min(calc(100vw - 80px), 500px);
    aspect-ratio:9/2;
    margin:0 auto;
    margin-top:20px;
    background:#777777;
    color:#FFFFFF;
    display:flex;
    align-items:center;
    justify-content:center;">
    <b>Panoramic Horizontal (9:2)</b>
  </div>

  <br><br>

  <h3 style="text-align:center;margin-top:20px;margin-bottom:30px;"><u>Image Text Placement</u></h3>

  <figure style="margin:0;">
    <div style="
      width:min(calc(100vw - 80px), 500px);
      aspect-ratio:3/2;
      margin:0 auto;
      margin-top:20px;
      background:#777777;
      color:#FFFFFF;
      display:flex;
      align-items:center;
      justify-content:center;">
      <b>Horizontal (3:2)</b>
    </div>

    <div style="font-size:160px;">
    </div>

    <figcaption style="margin-top:7px;text-align:center;">
      Main Image Title
      <small style="display:block;margin-top:2px;">(optional subtext)</small>
    </figcaption>
  </figure>

  <br><br>

  <hr>

  <br><br>

  <!-- Reference Colours -->

  <h3 style="text-align:center;margin-top:20px;margin-bottom:30px;"><u>Reference Colours</u></h3>

  <div class="swatch-list">
    <div class="swatch-row">
      <span class="swatch-box" style="background:#FF0000;"></span>
      <span class="swatch-label"><span class="swatch-hex">#FF0000</span><span class="swatch-desc">(red)</span></span>
    </div>
    <div class="swatch-row">
      <span class="swatch-box" style="background:#00FF00;"></span>
      <span class="swatch-label"><span class="swatch-hex">#00FF00</span><span class="swatch-desc">(green)</span></span>
    </div>
    <div class="swatch-row">
      <span class="swatch-box" style="background:#0000FF;"></span>
      <span class="swatch-label"><span class="swatch-hex">#0000FF</span><span class="swatch-desc">(blue)</span></span>
    </div>
    <div class="swatch-row">
      <span class="swatch-box" style="background:#00FFFF;"></span>
      <span class="swatch-label"><span class="swatch-hex">#00FFFF</span><span class="swatch-desc">(cyan)</span></span>
    </div>
    <div class="swatch-row">
      <span class="swatch-box" style="background:#FF00FF;"></span>
      <span class="swatch-label"><span class="swatch-hex">#FF00FF</span><span class="swatch-desc">(magenta)</span></span>
    </div>
    <div class="swatch-row">
      <span class="swatch-box" style="background:#FFFF00;"></span>
      <span class="swatch-label"><span class="swatch-hex">#FFFF00</span><span class="swatch-desc">(yellow)</span></span>
    </div>
    <div class="swatch-row">
      <span class="swatch-box" style="background:#000000;"></span>
      <span class="swatch-label"><span class="swatch-hex">#000000</span><span class="swatch-desc">(black)</span></span>
    </div>
    <div class="swatch-row">
      <span class="swatch-box" style="background:#FFFFFF;"></span>
      <span class="swatch-label"><span class="swatch-hex">#FFFFFF</span><span class="swatch-desc">(white)</span></span>
    </div>
  </div>

  <br><br>

  <!-- Full Colour Range -->

  <h3 style="text-align:center;margin-top:20px;margin-bottom:30px;"><u>Full Colour Range</u></h3>

  <div class="range-box" style="
    background:linear-gradient(
      to right,
      #FF0000 0%,
      #FFFF00 16.67%,
      #00FF00 33.33%,
      #00FFFF 50%,
      #0000FF 66.67%,
      #FF00FF 83.33%,
      #FF0000 100%
    );">
  </div>

  <div style="
    width:min(calc(100vw - 80px), 400px);
    margin:7px auto 0 auto;
    display:flex;
    justify-content:space-between;
    font-size:small;">
    <span>Red</span>
    <span>Yellow</span>
    <span>Green</span>
    <span>Cyan</span>
    <span>Blue</span>
    <span>Magenta</span>
    <span>Red</span>
  </div>

  <br><br>

  <!-- Full Greyscale Range -->

  <h3 style="text-align:center;margin-top:20px;margin-bottom:30px;"><u>Full Greyscale Range</u></h3>

  <div class="range-box" style="
    background:linear-gradient(
      to right,
      #000000 0%,
      #FFFFFF 100%
    );">
  </div>

  <div style="
    width:min(calc(100vw - 80px), 400px);
    margin:7px auto 0 auto;
    display:flex;
    justify-content:space-between;
    font-size:small;">
    <span>Black</span>
    <span>Dark Grey</span>
    <span>Grey</span>
    <span>Light Grey</span>
    <span>White</span>
  </div>

  <br><br>

  <!-- Super 8 Presgrip Title Section -->

  <h3 style="text-align:center;margin-top:20px;margin-bottom:30px;"><u>Visuals</u></h3>

  <style>
  .presgrip-frame{
      position:relative;
      width:100%;
      aspect-ratio:4/3;
      margin:0 auto;
      background:#4b0d0d;
      border-radius: 16px;
      border: none;
      box-shadow: 
          0 0 25px rgba(220, 80, 50, 0.3),
          0 0 60px rgba(180, 40, 20, 0.15),
          inset 0 0 35px rgba(0, 0, 0, 0.65);
      box-sizing:border-box;
      overflow:hidden;
      will-change: transform;
      -webkit-mask-image: linear-gradient(to right, transparent, black 7px, black calc(100% - 7px), transparent),
                          linear-gradient(to bottom, transparent, black 7px, black calc(100% - 7px), transparent);
      -webkit-mask-composite: intersect;
      mask-image: linear-gradient(to right, transparent, black 7px, black calc(100% - 7px), transparent),
                  linear-gradient(to bottom, transparent, black 7px, black calc(100% - 7px), transparent);
      mask-composite: intersect;
  }

  .presgrip-screen{
      position:absolute;
      inset:0;
      background:#4b0d0d;
      overflow: hidden;
      animation: presgrip-flicker .35s infinite;
  }

  .presgrip-viewport {
      position: absolute;
      inset: -10px;
      overflow: hidden;
      will-change: transform;
  }

  .presgrip-screen::before{
      content:"";
      position:absolute;
      inset:0;
      background: linear-gradient(rgba(255,220,150,.04), rgba(255,220,150,.02));
      mix-blend-mode:screen;
  }

  .presgrip-screen::after{
      content:"";
      position:absolute;
      inset:0;
      background: radial-gradient(ellipse at center, transparent 55%, rgba(0,0,0,.15) 75%, rgba(0,0,0,.45) 100%);
      pointer-events:none;
      z-index: 2;
  }

  .presgrip-title{
      position:absolute;
      inset:0;
      display:flex;
      flex-direction:column;
      justify-content:center;
      align-items:center;
      text-align:center;
      color:#efe6c8;
      font-family: "Arial Narrow", "Helvetica Neue", Arial, sans-serif;
      text-transform:uppercase;
      animation: presgrip-focus-pulse 2.8s infinite ease-in-out;
  }

  .presgrip-main{
      font-size:32px;
      font-weight:500;
      letter-spacing:.22em;
      line-height:1.15;
      text-shadow:
          -0.6px 0 0.5px rgba(255, 40, 0, 0.45),
           0.6px 0 0.5px rgba(0, 200, 255, 0.35),
           0 0 2px rgba(255, 255, 220, 0.4);
      transform:rotate(-0.15deg);
  }

  .presgrip-grain{
      position:absolute;
      inset:-20px;
      opacity:.14;
      background-image: repeating-radial-gradient(circle, rgba(255,255,255,.15) 0, rgba(255,255,255,.15) .5px, transparent 1.5px, transparent 4px);
      animation:presgrip-grain .25s infinite;
  }

  .presgrip-pop-overlay {
      position: absolute;
      inset: 0;
      pointer-events: none;
      z-index: 3;
  }

  .dust-pop {
      position: absolute;
      background: rgba(255, 255, 240, 0.55);
      border-radius: 50%;
      pointer-events: none;
  }

  .dust-hair {
      position: absolute;
      background: rgba(10, 10, 10, 0.4);
      border-radius: 2px;
      pointer-events: none;
  }

  @keyframes presgrip-focus-pulse {
      0%   { filter: blur(0.65px); }
      35%  { filter: blur(0.50px); }
      60%  { filter: blur(0.75px); }
      85%  { filter: blur(0.55px); }
      100% { filter: blur(0.65px); }
  }

  @keyframes presgrip-flicker{
      0%   { filter:brightness(1.00); }
      10%  { filter:brightness(1.05); }
      15%  { filter:brightness(.97); }
      22%  { filter:brightness(1.03); }
      31%  { filter:brightness(.95); }
      46%  { filter:brightness(1.06); }
      58%  { filter:brightness(.98); }
      65%  { filter:brightness(1.04); }
      79%  { filter:brightness(.96); }
      89%  { filter:brightness(1.07); }
      100% { filter:brightness(1.00); }
  }

  @keyframes presgrip-grain{
      0%{ transform:translate(0,0); }
      25%{ transform:translate(3px,-2px); }
      50%{ transform:translate(-2px,2px); }
      75%{ transform:translate(2px,-1px); }
      100%{ transform:translate(0,0); }
  }
  </style>

  <!-- Responsive wrapper with 20px left/right margins and no mobile overflow -->
  <div style="
      width: min(calc(100% - 40px), 400px);
      margin: 20px auto;
      box-sizing: border-box;
  ">
      <div class="presgrip-frame" id="projectorFrame">
          <div class="presgrip-screen">
              <div class="presgrip-pop-overlay" id="dustOverlay"></div>
              <div class="presgrip-viewport" id="projectorViewport">
                  <div class="presgrip-title">
                      <div class="presgrip-main">THE</div>
                      <div class="presgrip-main">PRESGRIP</div>
                      <div class="presgrip-main">PROJECT</div>
                  </div>
                  <div class="presgrip-grain"></div>
              </div>
          </div>
      </div>
  </div>

  <script>
  (function() {
      const frame = document.getElementById('projectorFrame');
      const viewport = document.getElementById('projectorViewport');
      const overlay = document.getElementById('dustOverlay');
      if (!frame || !viewport || !overlay) return;

      let frameX = 0, frameY = 0, frameRot = 0;
      let targetFrameX = 0, targetFrameY = 0, targetFrameRot = 0;

      let viewX = 0, viewY = 0, viewRot = 0;
      let targetViewX = 0, targetViewY = 0, targetViewRot = 0;

      function updateWobbleTargets() {
          targetFrameX = (Math.random() - 0.5) * 1.2;
          targetFrameY = (Math.random() - 0.5) * 1.4;
          targetFrameRot = (Math.random() - 0.5) * 0.08;

          targetViewX = (Math.random() - 0.5) * 1.0;
          targetViewY = (Math.random() - 0.5) * 1.2;
          targetViewRot = (Math.random() - 0.5) * 0.06;

          const nextInterval = Math.random() * 120 + 80;
          setTimeout(updateWobbleTargets, nextInterval);
      }

      function animateWobble() {
          frameX += (targetFrameX - frameX) * 0.2;
          frameY += (targetFrameY - frameY) * 0.2;
          frameRot += (targetFrameRot - frameRot) * 0.2;

          viewX += (targetViewX - viewX) * 0.15;
          viewY += (targetViewY - viewY) * 0.15;
          viewRot += (targetViewRot - viewRot) * 0.15;

          frame.style.transform = `translate(${frameX}px, ${frameY}px) rotate(${frameRot}deg)`;
          viewport.style.transform = `translate(${viewX}px, ${viewY}px) rotate(${viewRot}deg)`;

          requestAnimationFrame(animateWobble);
      }

      updateWobbleTargets();
      requestAnimationFrame(animateWobble);

      function spawnContaminationPop() {
          const isHair = Math.random() > 0.8;
          const pop = document.createElement('div');

          if (isHair) {
              pop.className = 'dust-hair';
              const width = Math.random() * 8 + 4;
              const height = Math.random() * 1.5 + 0.8;
              pop.style.width = width + 'px';
              pop.style.height = height + 'px';
              pop.style.transform = `rotate(${Math.random() * 360}deg)`;
          } else {
              pop.className = 'dust-pop';
              const size = Math.random() * 2 + 1;
              pop.style.width = size + 'px';
              pop.style.height = size + 'px';
              if (Math.random() > 0.5) {
                  pop.style.background = 'rgba(15, 15, 15, 0.45)';
              }
          }

          pop.style.left = (Math.random() * 90 + 5) + '%';
          pop.style.top = (Math.random() * 90 + 5) + '%';

          overlay.appendChild(pop);

          const duration = Math.random() * 50 + 40;
          setTimeout(() => {
              pop.remove();
          }, duration);

          const nextDelay = Math.random() * 750 + 150;
          setTimeout(spawnContaminationPop, nextDelay);
      }

      spawnContaminationPop();
  })();
  </script>

  <br>

  <style>
  :root {
      --frame-colour: #333333;
  }

  body.dark {
      --frame-colour: #D8D8D8
  }
  </style>

  <div style="
      width:min(calc(100% - 40px), 600px);
      margin:20px auto;
  ">

      <div style="
          background-color:var(--frame-colour);
          padding:3.19%;
          box-sizing:border-box;
      ">

          <img
              src='https://raw.githubusercontent.com/martbetz/martbetz.github.io/refs/heads/main/_includes/custom/01testimage.jpg'
              alt=''
              style='
                  display:block;
                  width:100%;
                  height:auto;
              '
          >

      </div>

  </div>

  <br>

</div>
