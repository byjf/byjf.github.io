---
layout: default
title: Joefel Bolo | Gallery
---

<style>
  .gallery-header {
    margin: 0 auto;
    padding: 48px 0 8px;
  }

  .gallery-header h1 {
    font-size: clamp(1.75rem, 3vw, 2.5rem);
    font-weight: 500;
    letter-spacing: -0.02em;
    margin: 0 0 8px;
  }

  .gallery-header p {
    font-size: 0.95rem;
    opacity: 0.65;
    margin: 0;
  }

  .wall {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    column-gap: 20px;
    row-gap: 76px;
    margin: 0 auto;
    padding: 36px 0 96px;
    align-items: start;
  }

  .art-card {
    margin: 0;
  }

  .art-card img {
    width: 100%;
    aspect-ratio: 3/4;
    object-fit: cover;
    object-position: top;
    display: block;
    box-shadow: 4px 6px 14px rgba(0, 0, 0, 0.18);
    user-select: none;
    -webkit-user-select: none;
    -webkit-touch-callout: none;
    transition: transform 0.35s ease, box-shadow 0.35s ease;
  }

  /* Slight zoom on desktop hover */
  @media (hover: hover) {
    .art-card:hover img {
      transform: scale(1.03);
      box-shadow: 6px 10px 22px rgba(0, 0, 0, 0.24);
    }
  }

  /* Minimal gallery placard title below each image */
  .art-card figcaption {
    margin-top: 12px;
    font-size: 0.92rem;
    font-weight: 500;
    line-height: 1.3;
    letter-spacing: 0.01em;
  }

  .art-card figcaption span {
    display: block;
    font-size: 0.8rem;
    font-weight: 400;
    opacity: 0.6;
    margin-top: 3px;
  }

  /* Desktop ONLY: Full-screen breakout + 3 staggered columns */
  @media (min-width: 700px) {
    .gallery-header,
    .wall {
      width: 96vw;
      max-width: none;
      margin-left: 50%;
      transform: translateX(-50%);
    }

    .art-card:nth-child(3n+1) { margin-top: 0px; }
    .art-card:nth-child(3n+2) { margin-top: 56px; }
    .art-card:nth-child(3n+3) { margin-top: 24px; }
  }

  /* Tablet: 2 staggered columns */
  @media (max-width: 899px) and (min-width: 550px) {
    .gallery-header,
    .wall {
      max-width: 680px;
    }
    .wall {
      grid-template-columns: repeat(2, 1fr);
      column-gap: 28px;
      row-gap: 56px;
    }
    .art-card:nth-child(even) {
      margin-top: 36px;
    }
  }

  /* Mobile: Single clean column */
  @media (max-width: 549px) {
    .gallery-header,
    .wall {
      max-width: 360px;
    }
    .wall {
      grid-template-columns: 1fr;
      row-gap: 44px;
    }
  }
</style>

<header class="gallery-header">
  <h1>Gallery</h1>
  <p>work-in-progress</p>
</header>

<div class="wall" oncontextmenu="return false;">
  <figure class="art-card">
    <img src="/gallery/image1.webp" alt="Artwork Title 1" fetchpriority="high" decoding="async" draggable="false">
    <figcaption>The Center <span>digital</span></figcaption>
  </figure>

  <figure class="art-card">
    <img src="/gallery/image2.webp" alt="Artwork Title 2" fetchpriority="high" decoding="async" draggable="false">
    <figcaption>Tilapia <span>digital</span></figcaption>
  </figure>

  <figure class="art-card">
    <img src="/gallery/image3.webp" alt="Artwork Title 3" fetchpriority="high" decoding="async" draggable="false">
    <figcaption>Rattan <span>digital</span></figcaption>
  </figure>

  <figure class="art-card">
    <img src="/gallery/image4.webp" alt="Artwork Title 3" loading="lazy" decoding="async" draggable="false">
    <figcaption>Green Spot <span>ecoprinting on paper</span></figcaption>
  </figure>

  <figure class="art-card">
    <img src="/gallery/image5.webp" alt="Artwork Title 3" loading="lazy" decoding="async" draggable="false">
    <figcaption>In The Dream In Which I Am The Dress with Tails <span>ink and watercolor</span></figcaption>
  </figure>

  <figure class="art-card">
    <img src="/gallery/image6.webp" alt="Artwork Title 3" loading="lazy" decoding="async" draggable="false">
    <figcaption>New Creatures <span>watercolor</span></figcaption>
  </figure>
</div>
