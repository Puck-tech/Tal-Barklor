<script lang="ts">
  interface Slide {
    src: string;
    alt: string;
    caption: string;
  }

  const slides: Slide[] = [
    {
      src: '/food/beef-arancini.jpg',
      alt: 'Golden beef arancini on a plate',
      caption: 'Beef Arancini'
    },
    {
      src: '/food/gnocchi-delight.jpg',
      alt: 'Hand-rolled gnocchi with sage and pecorino',
      caption: 'Gnocchi delight'
    },
    {
      src: '/food/pesca-di-corte.jpg',
      alt: 'Pan-seared fresh fish with herbs',
      caption: 'Pesca di corte'
    }
  ];

  const AUTO_ROTATE_MS = 5000;

  let current = $state(0);
  let isHovered = $state(false);
  let isFocused = $state(false);
  let autoRotateInterval: ReturnType<typeof setInterval> | null = null;

  function startAutoRotate(): void {
    stopAutoRotate();
    autoRotateInterval = setInterval(advance, AUTO_ROTATE_MS);
  }

  function stopAutoRotate(): void {
    if (autoRotateInterval) {
      clearInterval(autoRotateInterval);
      autoRotateInterval = null;
    }
  }

  function advance(): void {
    current = (current + 1) % slides.length;
  }

  function next(): void {
    current = (current + 1) % slides.length;
    startAutoRotate();
  }

  function previous(): void {
    current = (current - 1 + slides.length) % slides.length;
    startAutoRotate();
  }

  function goTo(index: number): void {
    current = index;
    startAutoRotate();
  }

  function handleKeydown(event: KeyboardEvent): void {
    if (event.key === 'ArrowRight') next();
    if (event.key === 'ArrowLeft') previous();
  }

  $effect(() => {
    if (isHovered || isFocused) {
      stopAutoRotate();
    } else {
      startAutoRotate();
    }
    return () => stopAutoRotate();
  });
</script>

<svelte:window onkeydown={handleKeydown} />

<section
  id="gallery"
  class="gallery-section"
  aria-label="From the Kitchen gallery"
  onmouseenter={() => isHovered = true}
  onmouseleave={() => isHovered = false}
  onfocusin={() => isFocused = true}
  onfocusout={() => isFocused = false}
>
  <div class="container">
    <header class="section-header">
      <h2>From the Kitchen</h2>
      <p class="section-lead">A taste of the sea and the season, served in every dish.</p>
    </header>

    <div class="carousel" role="group" aria-roledescription="carousel" aria-label="Food gallery">
      <div class="carousel-viewport" aria-live="polite" aria-atomic="true">
        {#each slides as slide, index}
          <figure
            class="carousel-slide"
            class:active={index === current}
            aria-hidden={index !== current}
          >
            <img src={slide.src} alt={slide.alt} loading={index === 0 ? 'eager' : 'lazy'} />
            <figcaption class="carousel-caption">{slide.caption}</figcaption>
          </figure>
        {/each}
      </div>

      <button
        class="carousel-button carousel-button-prev"
        type="button"
        onclick={previous}
        aria-label="Previous slide"
      >
        <svg viewBox="0 0 24 24" width="28" height="28" aria-hidden="true">
          <path d="M15 4l-8 8 8 8" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" />
        </svg>
      </button>

      <button
        class="carousel-button carousel-button-next"
        type="button"
        onclick={next}
        aria-label="Next slide"
      >
        <svg viewBox="0 0 24 24" width="28" height="28" aria-hidden="true">
          <path d="M9 4l8 8-8 8" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" />
        </svg>
      </button>
    </div>

    <div class="carousel-dots">
      {#each slides as _, index}
        <button
          class="carousel-dot"
          class:active={index === current}
          type="button"
          onclick={() => goTo(index)}
          aria-label={`Go to slide ${index + 1}`}
          aria-current={index === current ? 'true' : undefined}
        ></button>
      {/each}
    </div>
  </div>
</section>

<style>
  .gallery-section {
    padding: 4rem 1rem;
    background: linear-gradient(180deg, var(--tal-cream) 0%, var(--tal-white) 100%);
    outline: none;
  }

  .section-header {
    text-align: center;
    margin-bottom: 2rem;
  }

  .section-header h2 {
    font-size: clamp(1.75rem, 5vw, 2.5rem);
    color: var(--tal-navy);
  }

  .section-lead {
    max-width: 560px;
    margin: 0 auto;
    color: var(--tal-deep-blue);
    font-size: 1.05rem;
  }

  .carousel {
    position: relative;
    max-width: 800px;
    margin: 0 auto;
    border-radius: 16px;
    overflow: hidden;
    box-shadow: 0 8px 30px var(--tal-shadow);
    border: 4px solid var(--tal-yellow);
  }

  .carousel-viewport {
    position: relative;
    aspect-ratio: 16 / 10;
    background-color: var(--tal-navy);
  }

  .carousel-slide {
    position: absolute;
    inset: 0;
    margin: 0;
    opacity: 0;
    transition: opacity 0.5s ease-in-out;
  }

  .carousel-slide.active {
    opacity: 1;
    z-index: 1;
  }

  .carousel-slide img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  .carousel-caption {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    padding: 1rem;
    background: linear-gradient(0deg, rgba(21, 67, 96, 0.8) 0%, transparent 100%);
    color: var(--tal-white);
    font-family: var(--font-display);
    font-size: 1.25rem;
    text-align: center;
    text-shadow: 0 1px 3px rgba(0, 0, 0, 0.4);
  }

  .carousel-button {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    z-index: 2;
    width: 44px;
    height: 44px;
    display: flex;
    align-items: center;
    justify-content: center;
    border: none;
    border-radius: 50%;
    background-color: var(--tal-yellow);
    color: var(--tal-navy);
    cursor: pointer;
    box-shadow: 0 2px 8px var(--tal-shadow);
    transition:
      background-color 0.2s ease,
      transform 0.2s ease;
  }

  .carousel-button:hover,
  .carousel-button:focus {
    background-color: var(--tal-gold);
    transform: translateY(-50%) scale(1.05);
    outline: none;
  }

  .carousel-button-prev {
    left: 0.75rem;
  }

  .carousel-button-next {
    right: 0.75rem;
  }

  .carousel-dots {
    display: flex;
    justify-content: center;
    gap: 0.75rem;
    margin-top: 1.25rem;
  }

  .carousel-dot {
    width: 12px;
    height: 12px;
    border-radius: 50%;
    border: 2px solid var(--tal-navy);
    background-color: transparent;
    cursor: pointer;
    transition:
      background-color 0.2s ease,
      transform 0.2s ease;
  }

  .carousel-dot.active {
    background-color: var(--tal-navy);
    transform: scale(1.2);
  }

  .carousel-dot:hover,
  .carousel-dot:focus {
    background-color: var(--tal-cyan);
    outline: none;
  }
</style>
