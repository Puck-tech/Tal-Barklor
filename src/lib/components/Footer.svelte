<script lang="ts">
  import LuzzuLogo from './LuzzuLogo.svelte';
</script>

<footer id="contact" class="site-footer">
  <div class="container footer-content">
    <div class="footer-brand">
      <LuzzuLogo size={48} />
      <div class="footer-brand-text">
        <span class="footer-name">Tal-Barklor</span>
        <span class="footer-tagline">By the sea, on Senglea's promenade</span>
      </div>
    </div>

    <address class="footer-contact">
      <p>Senglea Promenade, Senglea, Malta</p>
      <p>
        <a href="tel:+35612345678">+356 1234 5678</a>
      </p>
      <p>
        <a href="mailto:hello@talbarklor.mt">hello@talbarklor.mt</a>
      </p>
    </address>

    <p class="footer-copy">© {new Date().getFullYear()} Tal-Barklor. All rights reserved.</p>
  </div>
</footer>

<style>
  .site-footer {
    background: linear-gradient(180deg, var(--tal-deep-blue) 0%, var(--tal-navy) 100%);
    color: var(--tal-white);
    padding: 2.5rem 1rem;
    border-top: 6px solid var(--tal-yellow);
  }

  .footer-content {
    display: grid;
    gap: 1.5rem;
    justify-items: center;
    text-align: center;
  }

  .footer-brand {
    display: flex;
    align-items: center;
    gap: 0.75rem;
  }

  .footer-brand-text {
    display: flex;
    flex-direction: column;
    text-align: left;
  }

  .footer-name {
    font-family: var(--font-display);
    font-size: 1.25rem;
    font-weight: 700;
  }

  .footer-tagline {
    font-size: 0.85rem;
    opacity: 0.9;
  }

  .footer-contact {
    font-style: normal;
    line-height: 1.8;
  }

  .footer-contact p {
    margin: 0;
  }

  .footer-contact a {
    color: var(--tal-cyan);
    transition: color 0.2s ease;
  }

  .footer-contact a:hover,
  .footer-contact a:focus {
    color: var(--tal-yellow);
    outline: none;
  }

  .footer-copy {
    font-size: 0.85rem;
    opacity: 0.8;
    margin-top: 0.5rem;
  }

  @media (min-width: 640px) {
    .footer-content {
      grid-template-columns: 1fr 1fr;
      align-items: center;
      text-align: left;
    }

    .footer-copy {
      grid-column: 1 / -1;
      text-align: center;
    }

    .footer-brand-text {
      text-align: left;
    }

    .footer-contact {
      justify-self: end;
      text-align: right;
    }
  }
</style>
