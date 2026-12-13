---
layout: default
title: Joefel Bolo | Gallery
---

<style>
  .wall {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 32px 24px;
    max-width: 520px;
    margin: 0 auto;
    padding: 24px 0;
  }
  .wall img {
    width: 100%;
    aspect-ratio: 1/1;
    object-fit: cover;
    object-position: top;
    display: block;
    box-shadow: 5px 7px 15px rgba(0,0,0,.14);
    pointer-events: none;
    user-select: none;
    -webkit-user-select: none;
    -webkit-touch-callout: none;
  }
  @media (min-width: 650px) {
    .wall img:nth-child(even) { margin-top: 24px; }
  }
  @media (max-width: 649px) {
    .wall {
      max-width: 320px;
      grid-template-columns: 1fr;
    }
  }
</style>

<div class="wall" oncontextmenu="return false;">
  <img src="gallery/image1.webp" alt="Artwork 1" fetchpriority="high" decoding="async" draggable="false">
  <img src="gallery/image2.webp" alt="Artwork 2" fetchpriority="high" decoding="async" draggable="false">
  <img src="gallery/image3.webp" alt="Artwork 3" loading="lazy" decoding="async" draggable="false">
  <img src="gallery/image4.webp" alt="Artwork 4" loading="lazy" decoding="async" draggable="false">
  <img src="gallery/image5.webp" alt="Artwork 5" loading="lazy" decoding="async" draggable="false">
  <img src="gallery/image6.webp" alt="Artwork 6" loading="lazy" decoding="async" draggable="false">
  <img src="gallery/image7.webp" alt="Artwork 7" loading="lazy" decoding="async" draggable="false">
  <img src="gallery/image8.webp" alt="Artwork 8" loading="lazy" decoding="async" draggable="false">
</div>
<br>
<br>
<br>
