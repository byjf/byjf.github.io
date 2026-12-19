---
layout: default
title: Joefel Bolo | Gallery
---

<style>
  .wall {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    column-gap: 32px;
    row-gap: 48px;
    max-width: 1520px;
    width: 94%;
    margin: 0 auto;
    padding: 40px 0 96px;
    align-items: start;
  }

  .wall img {
    width: 100%;
    aspect-ratio: 3/4;
    object-fit: cover;
    object-position: top;
    display: block;
    box-shadow: 4px 6px 14px rgba(0, 0, 0, 0.18);
    pointer-events: none;
    user-select: none;
    -webkit-user-select: none;
    -webkit-touch-callout: none;
  }

  /* Desktop: Staggered gallery wall using real margin-top (zero overlap possible) */
  @media (min-width: 900px) {
    .wall img:nth-child(4n+1) { margin-top: 0px; }
    .wall img:nth-child(4n+2) { margin-top: 28px; }
    .wall img:nth-child(4n+3) { margin-top: 56px; }
    .wall img:nth-child(4n+4) { margin-top: 14px; }
  }

  /* Tablet: 2 staggered columns */
  @media (max-width: 899px) and (min-width: 550px) {
    .wall {
      grid-template-columns: repeat(2, 1fr);
      max-width: 600px;
      column-gap: 32px;
      row-gap: 40px;
    }
    .wall img:nth-child(even) {
      margin-top: 36px;
    }
  }

  /* Mobile: Single clean column */
  @media (max-width: 549px) {
    .wall {
      grid-template-columns: 1fr;
      max-width: 320px;
      row-gap: 36px;
    }
  }
</style>

<div class="wall" oncontextmenu="return false;">
  <img src="gallery/image1.webp" alt="Image 1" fetchpriority="high" decoding="async" draggable="false">
  <img src="gallery/image2.webp" alt="Image 2" fetchpriority="high" decoding="async" draggable="false">
  <img src="gallery/image3.webp" alt="Image 3" fetchpriority="high" decoding="async" draggable="false">
  <img src="gallery/image4.webp" alt="Image 4" fetchpriority="high" decoding="async" draggable="false">
  <img src="gallery/image5.webp" alt="Image 5" loading="lazy" decoding="async" draggable="false">
  <img src="gallery/image6.webp" alt="Image 6" loading="lazy" decoding="async" draggable="false">
  <img src="gallery/image7.webp" alt="Image 7" loading="lazy" decoding="async" draggable="false">
  <img src="gallery/image8.webp" alt="Image 8" loading="lazy" decoding="async" draggable="false">
</div>
