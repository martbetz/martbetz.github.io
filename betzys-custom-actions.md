---
title: Betzy’s Actions
layout: page
---

<style>
  .app-grid {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 16px;
    margin: 1.5rem auto 0 auto;
    margin-top: 50px;
    max-width: 900px;
  }
  .app-card {
    flex: 1 1 240px;
    max-width: 280px;
    display: flex;
    flex-direction: column;
    text-align: left;
    padding: 16px 18px;
    border: 1px solid #888888;
    border-radius: 8px;
    text-decoration: none;
    color: var(--text-colour);
    font-family: 'Lato', sans-serif;
    font-size: 1rem;
    font-weight: 400;
    font-style: normal;
    letter-spacing: normal;
    text-transform: none;
    background: rgba(128, 128, 128, 0.03);
    box-shadow: none;
  }
  .app-card:link,
  .app-card:visited,
  .app-card:hover,
  .app-card:focus,
  .app-card:active {
    transform: none;
    top: 0;
    box-shadow: none;
    border-color: #999;
    text-decoration: none;
    color: var(--text-colour);
  }
  .app-title {
    font-weight: 700;
    font-size: 1.5rem;
    line-height: 1.2;
    font-style: normal;
    letter-spacing: normal;
    text-transform: none;
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 8px;
  }
  .app-title > span:first-child,
  .app-title > span:first-child font {
    font-weight: 700;
    font-size: 1.5rem;
    line-height: 1.2;
    font-style: normal;
    letter-spacing: normal;
    text-transform: none;
    color: var(--link-colour);
  }
  .app-card:visited .app-title > span:first-child,
  .app-card:visited .app-title > span:first-child font {
    color: var(--link-visited-colour);
  }
  .app-card:hover .app-title > span:first-child,
  .app-card:hover .app-title > span:first-child font,
  .app-card:focus .app-title > span:first-child,
  .app-card:focus .app-title > span:first-child font {
    color: var(--link-hover-colour);
  }
  .app-card:active .app-title > span:first-child,
  .app-card:active .app-title > span:first-child font {
    color: var(--link-active-colour);
  }
  .badge-new {
    flex: 0 0 auto;
    align-self: flex-start;
    margin-top: 2px;
    width: 42px;
    height: 20px;
    display: inline-block;
    overflow: visible;
  }
  .badge-new text {
    font-family: system-ui, -apple-system, sans-serif;
    font-size: 10.5px;
    font-weight: 700;
    letter-spacing: 0.4px;
    fill: #ffffff;
  }
  .app-desc {
    margin-top: 20px;
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
    font-size: 0.5rem;
    font-weight: 600;
    font-style: normal;
    line-height: 1.3;
    letter-spacing: normal;
    text-transform: none;
    color: var(--text-colour);
    opacity: 0.85;
  }
  .app-desc font {
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
    font-size: 0.9rem;
    font-weight: 600;
    font-style: normal;
    line-height: 1.3;
    letter-spacing: normal;
    text-transform: none;
    color: var(--text-colour);
  }
  .app-blurb {
    margin-top: 9px;
    padding-top: 9px;
    border-top: 1px solid #888888;
    font-size: 0.82rem;
    font-weight: 400;
    font-style: normal;
    line-height: 1.2;
    letter-spacing: normal;
    text-transform: none;
    color: var(--text-colour);
    opacity: 0.75;
  }
  .app-blurb font {
    font-size: 0.82rem;
    font-weight: 400;
    font-style: normal;
    line-height: 1.2;
    letter-spacing: normal;
    text-transform: none;
    color: var(--text-colour);
  }

  /* Keep cards and NEW badge immune to Merriweather font mode in the layout */
  body.merriweather-font .app-card,
  body.merriweather-font .app-card * {
    font-family: 'Lato', sans-serif !important;
  }
  body.merriweather-font .app-card .app-desc,
  body.merriweather-font .app-card .app-desc font {
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace !important;
  }
  body.merriweather-font .app-card {
    font-size: 1rem !important;
    font-weight: 400 !important;
    line-height: normal !important;
  }
  body.merriweather-font .app-card .app-title,
  body.merriweather-font .app-card .app-title > span:first-child,
  body.merriweather-font .app-card .app-title > span:first-child font {
    font-size: 1.5rem !important;
    font-weight: 700 !important;
    line-height: 1.2 !important;
  }
  body.merriweather-font .app-card .app-desc,
  body.merriweather-font .app-card .app-desc font {
    font-size: 0.9rem !important;
    font-weight: 600 !important;
    line-height: 1.3 !important;
  }
  body.merriweather-font .app-card .app-blurb,
  body.merriweather-font .app-card .app-blurb font {
    font-size: 0.82rem !important;
    font-weight: 400 !important;
    line-height: 1.2 !important;
  }
  body.merriweather-font .app-card .badge-new {
    width: 42px !important;
    height: 20px !important;
  }
  body.merriweather-font .app-card .badge-new text {
    font-family: system-ui, -apple-system, sans-serif !important;
    font-size: 10.5px !important;
    font-weight: 700 !important;
    letter-spacing: 0.4px !important;
    fill: #ffffff !important;
  }
</style>

<div style="width: 100%; padding-top: 25px !important; text-align: center; box-sizing: border-box;">
  <img
    src="https://raw.githubusercontent.com/martbetz/martbetz.github.io/refs/heads/main/_includes/custom/menu.png"
    alt="Actions"
    style="display: block; width: 500px; max-width: 100%; height: auto; margin: 0 auto; padding: 0; float: none; box-sizing: border-box;"
  >
</div>

 

<!--
<img src="https://github.com/martbetz/martbetz.github.io/blob/main/_includes/custom/Dt.png?raw=true" alt="Centred Image" class="center-block"  style="max-width: 300px; width: 100%; height: auto; margin-left: auto; margin-right: auto"> -->

<font size="4">
<div align="left">

<p style="margin-top: 40px !important;">
Here’s a list of my custom ‘right-click’ desktop actions that I use with Qterminal and PCManFM-qt as part of the LXQt desktop (I’ve also noted any required dependencies). All action files should be made executable and copied to the following location:</p>
</div>
</font>

<style>
      pre, code {
        white-space: pre-wrap !important;
        word-break: break-all;
      }
    </style>

/.local/share/file-manager/actions

<font size="4">
<div align="left">

<p style="margin-top: -0px;">
All of the executable scripting is contained within the action files; however, there may be situations in the future where (should complexity demand it) seperate scripts will be used.
</p>
</div>
</font>


---

<div class="app-grid">
  <a class="app-card" href="https://raw.githubusercontent.com/martbetz/Custom-Actions/refs/heads/main/calc_sha.desktop">
    <div class="app-title">
      <span><font size="5">calc_sha.desktop</font></span>
      <!-- <svg class="badge-new" viewBox="0 0 42 20" role="img" aria-label="NEW">
        <rect x="0" y="0" width="42" height="20" rx="10" fill="red" />
        <text x="21" y="13.5" text-anchor="middle" fill="white" font-family="system-ui, -apple-system, sans-serif" font-size="10.5" font-weight="700" letter-spacing="0.4">NEW</text>
      </svg> -->
    </div>
    <div class="app-desc"><font size="3">coreutils (sha256sum)</font></div>
    <div class="app-blurb"><font size="2">Calculates the SHA checksum of a selected file and displays the result in the terminal&nbsp;— a simple and convenient way to quickly validate or share the checksum of any downloaded/uploaded file.</font></div>
  </a>

  <a class="app-card" href="https://raw.githubusercontent.com/martbetz/Custom-Actions/refs/heads/main/conv_to_jxl.desktop">
    <div class="app-title">
      <span><font size="5">conv_to_jxl.desktop</font></span>
      <!-- <svg class="badge-new" viewBox="0 0 42 20" role="img" aria-label="NEW">
        <rect x="0" y="0" width="42" height="20" rx="10" fill="red" />
        <text x="21" y="13.5" text-anchor="middle" fill="white" font-family="system-ui, -apple-system, sans-serif" font-size="10.5" font-weight="700" letter-spacing="0.4">NEW</text>
      </svg> -->
    </div>
    <div class="app-desc"><font size="3">libjxl (cjxl); FFmpeg</font></div>
    <div class="app-blurb"><font size="2">Converts a selected still or animated image to JPEG XL (.jpx) format&nbsp;— very useful for getting the job done on the fly without having to spin up an image editor or delve into the command line.</font></div>
  </a>

  <a class="app-card" href="https://raw.githubusercontent.com/martbetz/Custom-Actions/refs/heads/main/copy_path.desktop">
    <div class="app-title">
      <span><font size="5">copy_path.desktop</font></span>
      <!-- <svg class="badge-new" viewBox="0 0 42 20" role="img" aria-label="NEW">
        <rect x="0" y="0" width="42" height="20" rx="10" fill="red" />
        <text x="21" y="13.5" text-anchor="middle" fill="white" font-family="system-ui, -apple-system, sans-serif" font-size="10.5" font-weight="700" letter-spacing="0.4">NEW</text>
      </svg> -->
    </div>
    <div class="app-desc"><font size="3">xclip</font></div>
    <div class="app-blurb"><font size="2">Copies the full path of a selected file to the clipboard&nbsp;— an insanely useful solution that pretty much speaks for itself.</font></div>
  </a>

  <a class="app-card" href="https://raw.githubusercontent.com/martbetz/Custom-Actions/refs/heads/main/edit_as_root.desktop">
    <div class="app-title">
      <span><font size="5">edit_as_root.desktop</font></span>
      <!-- <svg class="badge-new" viewBox="0 0 42 20" role="img" aria-label="NEW">
        <rect x="0" y="0" width="42" height="20" rx="10" fill="red" />
        <text x="21" y="13.5" text-anchor="middle" fill="white" font-family="system-ui, -apple-system, sans-serif" font-size="10.5" font-weight="700" letter-spacing="0.4">NEW</text>
      </svg> -->
    </div>
    <div class="app-desc"><font size="3">sudo</font></div>
    <div class="app-blurb"><font size="2">Enables a specific file to be edited as Root&nbsp;— a much simpler way to quickly edit files as Root without having to jump into the terminal.</font></div>
  </a>

  <a class="app-card" href="https://raw.githubusercontent.com/martbetz/Custom-Actions/refs/heads/main/view_exif.desktop">
    <div class="app-title">
      <span><font size="5">view_exif.desktop</font></span>
      <!-- <svg class="badge-new" viewBox="0 0 42 20" role="img" aria-label="NEW">
        <rect x="0" y="0" width="42" height="20" rx="10" fill="red" />
        <text x="21" y="13.5" text-anchor="middle" fill="white" font-family="system-ui, -apple-system, sans-serif" font-size="10.5" font-weight="700" letter-spacing="0.4">NEW</text>
      </svg> -->
    </div>
    <div class="app-desc"><font size="3">ExifTool</font></div>
    <div class="app-blurb"><font size="2">Displays the exif data of a selected image in the terminal&nbsp;— a quick and light way to view the full EXIF data of any image file right there and then (works great alongside a lightweight image viewer such as FEH).</font></div>
  </a>
</div>

<br>

<p style="padding-top: 0px;">
<a class="github-button" href="https://github.com/martbetz/Custom-Actions/tree/main" data-size="large" aria-label="View Repo">View Repo</a>

</p>
