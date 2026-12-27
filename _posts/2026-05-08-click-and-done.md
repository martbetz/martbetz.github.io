---
title: Click and Done
layout: post
categories: computing photography
---

<p>
  I really do like a simple life. I needed an easy way of converting a single image file directly to JPEG XL without having to load up an image editor or play around in the terminal&nbsp;— so I went away and created one.
</p>

<p>
  In my case, I'm running LXQt on Arch (which means the menu entries are handled by PCManFM-qt, the lifting is done by cjxl and ffmpeg, and the output is displayed in Qterminal).
</p>

<p>
  Firstly, I created the custom action file as follows:
</p>

<p>
<style>
  pre, code {
    white-space: pre-wrap !important;
    word-break: break-all;
  }
</style>

<pre><code>mkdir -p ~/.local/share/file-manager/actions &amp;&amp; \
cat &lt;&lt; 'EOF' &gt; ~/.local/share/file-manager/actions/conv-to-jxl.desktop</code></pre>
</p>
<p>
  Then I added <a href="https://raw.githubusercontent.com/martbetz/Custom-Actions/refs/heads/main/conv_to_jxl.desktop">the code</a> to convert both still images (including .tiff) and animations (including .apng).
</p>

<p>
  Given the logistics of my current health journey, I needed something to pass the time; as such, I've created a few more <a href="https://martbetz.github.io/betzys-custom-actions.html">right-click wonders</a> (see if you can guess what each of them does&nbsp;😉).
</p>

<p>
  I've also created a 'tools menu' with various bash scripts and other useful delights that I'll share the details of shortly.
</p>
