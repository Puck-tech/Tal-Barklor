<script lang="ts">
  const bannerImage = '/banner.png';
</script>

<section id="home" class="hero">
  <div class="hero-image-wrapper">
    <img
      class="hero-image"
      src={bannerImage}
      alt="Traditional Maltese luzzu boats and yachts moored beneath the historic walls of Senglea"
      width="1600"
      height="900"
    />
    <div class="hero-overlay">
      <div class="hero-text container">
        <h1 class="hero-title">Tal-Barklor</h1>
        <p class="hero-subtitle">A restaurant by the sea, on Senglea's historic promenade</p>
        <a class="hero-cta" href="#menu">View Menu</a>
      </div>
    </div>
  </div>
</section>

<style>
  .hero {
    position: relative;
  }

  .hero-image-wrapper {
    position: relative;
    width: 100%;
    height: min(70vh, 560px);
    overflow: hidden;
  }

  .hero-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: bottom;
  }

  .hero-overlay {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(
      180deg,
      rgba(21, 67, 96, 0.25) 0%,
      rgba(21, 67, 96, 0.55) 100%
    );
  }

  .hero-text {
    text-align: center;
    color: var(--tal-white);
    text-shadow: 0 2px 8px rgba(0, 0, 0, 0.35);
  }

  .hero-title {
    font-size: clamp(2.5rem, 8vw, 5rem);
    margin-bottom: 0.25em;
    letter-spacing: 0.04em;
  }

  .hero-subtitle {
    font-size: clamp(1rem, 2.5vw, 1.5rem);
    font-weight: 300;
    max-width: 600px;
    margin: 0 auto 1.5rem;
  }

  .hero-cta {
    display: inline-block;
    background-color: var(--tal-yellow);
    color: var(--tal-navy);
    font-family: var(--font-display);
    font-weight: 700;
    padding: 0.75rem 1.75rem;
    border-radius: 999px;
    box-shadow: 0 4px 12px var(--tal-shadow);
    transition:
      transform 0.2s ease,
      box-shadow 0.2s ease,
      background-color 0.2s ease;
  }

  .hero-cta:hover,
  .hero-cta:focus {
    background-color: var(--tal-gold);
    transform: translateY(-2px);
    box-shadow: 0 6px 16px var(--tal-shadow);
    outline: none;
  }
</style>
