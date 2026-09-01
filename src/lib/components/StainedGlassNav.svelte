<script lang="ts">
  import LuzzuLogo from './LuzzuLogo.svelte';

  const links = [
    { href: '#home', label: 'Home' },
    { href: '#menu', label: 'Menu' },
    { href: '#gallery', label: 'Gallery' },
    { href: '#contact', label: 'Contact' }
  ];
</script>

<header class="stained-glass-header">
  <div class="nav-background" aria-hidden="true">
    <div class="nav-accent"></div>
  </div>

  <nav class="nav-content container">
    <a class="brand" href="#home">
      <LuzzuLogo size={52} />
      <span class="brand-name">Tal-Barklor</span>
    </a>

    <ul class="nav-links">
      {#each links as link}
        <li>
          <a href={link.href}>{link.label}</a>
        </li>
      {/each}
    </ul>
  </nav>
</header>

<style>
  .stained-glass-header {
    position: relative;
    height: 90px;
    display: flex;
    align-items: flex-end;
    color: var(--tal-white);
    background: var(--tal-navy);
    border-bottom: 3px solid var(--tal-yellow);
    box-shadow: 0 4px 12px var(--tal-shadow);
  }

  .nav-background {
    position: absolute;
    inset: 0;
    z-index: 0;
    background:
      linear-gradient(
        135deg,
        rgba(27, 79, 114, 0.95) 0%,
        rgba(21, 67, 96, 0.98) 100%
      );
  }

  .nav-accent {
    position: absolute;
    inset: 0;
    background:
      repeating-linear-gradient(
        90deg,
        transparent 0,
        transparent 40px,
        rgba(244, 208, 63, 0.12) 40px,
        rgba(244, 208, 63, 0.12) 42px,
        transparent 42px,
        transparent 80px
      );
    opacity: 0.6;
  }

  .nav-content {
    position: relative;
    z-index: 1;
    width: 100%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0.5rem 1rem 0.75rem;
  }

  .brand {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    color: var(--tal-white);
  }

  .brand-name {
    font-family: var(--font-display);
    font-size: clamp(1.25rem, 3.5vw, 1.75rem);
    font-weight: 700;
    letter-spacing: 0.05em;
    text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.4);
  }

  .nav-links {
    display: flex;
    gap: clamp(1rem, 3vw, 2rem);
    list-style: none;
    margin: 0;
    padding: 0;
  }

  .nav-links a {
    font-family: var(--font-display);
    color: var(--tal-white);
    font-size: 0.95rem;
    letter-spacing: 0.04em;
    padding: 0.35rem 0.5rem;
    border-radius: 4px;
    transition:
      background-color 0.2s ease,
      color 0.2s ease;
  }

  .nav-links a:hover,
  .nav-links a:focus {
    background-color: rgba(244, 208, 63, 0.9);
    color: var(--tal-navy);
    outline: none;
  }

  @media (max-width: 640px) {
    .stained-glass-header {
      height: auto;
    }

    .nav-content {
      flex-direction: column;
      align-items: center;
      gap: 0.5rem;
      padding-top: 0.75rem;
    }

    .nav-links {
      gap: 0.75rem;
      flex-wrap: wrap;
      justify-content: center;
    }
  }
</style>
