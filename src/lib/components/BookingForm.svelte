<script lang="ts">
  interface FormData {
    name: string;
    email: string;
    phone: string;
    date: string;
    time: string;
    guests: number;
    message: string;
  }

  let formData = $state<FormData>({
    name: '',
    email: '',
    phone: '',
    date: '',
    time: '',
    guests: 2,
    message: ''
  });

  let submitted = $state(false);

  const today = new Date().toISOString().split('T')[0];

  function handleSubmit(event: SubmitEvent): void {
    event.preventDefault();

    const subject = encodeURIComponent(`Table booking request from ${formData.name}`);
    const body = encodeURIComponent(
      `Hello Tal-Barklor,\n\n` +
      `I would like to book a table:\n\n` +
      `Name: ${formData.name}\n` +
      `Email: ${formData.email}\n` +
      `Phone: ${formData.phone || 'Not provided'}\n` +
      `Date: ${formData.date}\n` +
      `Time: ${formData.time}\n` +
      `Guests: ${formData.guests}\n` +
      `Special requests: ${formData.message || 'None'}\n\n` +
      `Thank you!`
    );

    window.location.href = `mailto:hello@talbarklor.mt?subject=${subject}&body=${body}`;
    submitted = true;
  }

  function handleReset(): void {
    submitted = false;
  }
</script>

<section id="contact" class="booking-section">
  <div class="container">
    <header class="section-header">
      <h2>Book a Table</h2>
      <p class="section-lead">Reserve your spot by the sea. We'll confirm your booking by email or phone.</p>
    </header>

    {#if submitted}
      <div class="booking-confirmation" role="status">
        <h3>Booking request ready</h3>
        <p>Your email client should open with the details. If it doesn't, please call us on <a href="tel:+35612345678">+356 1234 5678</a>.</p>
        <button class="booking-submit" type="button" onclick={handleReset}>Make another request</button>
      </div>
    {:else}
      <form class="booking-form" onsubmit={handleSubmit}>
        <div class="booking-row">
          <label class="booking-field">
            <span class="booking-label">Full name <span aria-hidden="true">*</span></span>
            <input type="text" name="name" required autocomplete="name" bind:value={formData.name} />
          </label>
          <label class="booking-field">
            <span class="booking-label">Email <span aria-hidden="true">*</span></span>
            <input type="email" name="email" required autocomplete="email" bind:value={formData.email} />
          </label>
        </div>
        <div class="booking-row">
          <label class="booking-field">
            <span class="booking-label">Phone</span>
            <input type="tel" name="phone" autocomplete="tel" bind:value={formData.phone} />
          </label>
          <label class="booking-field">
            <span class="booking-label">Number of guests <span aria-hidden="true">*</span></span>
            <input type="number" name="guests" min="1" max="20" required bind:value={formData.guests} />
          </label>
        </div>
        <div class="booking-row">
          <label class="booking-field">
            <span class="booking-label">Preferred date <span aria-hidden="true">*</span></span>
            <input type="date" name="date" required min={today} bind:value={formData.date} />
          </label>
          <label class="booking-field">
            <span class="booking-label">Preferred time <span aria-hidden="true">*</span></span>
            <input type="time" name="time" required bind:value={formData.time} />
          </label>
        </div>
        <label class="booking-field booking-field-full">
          <span class="booking-label">Special requests</span>
          <textarea name="message" rows="4" bind:value={formData.message}></textarea>
        </label>

        <div class="booking-submit-row">
          <button class="booking-submit" type="submit">Send Booking Request</button>
        </div>
      </form>
    {/if}
  </div>
</section>

<style>
  .booking-section {
    padding: 4rem 1rem;
    background: linear-gradient(180deg, var(--tal-cream) 0%, var(--tal-white) 100%);
  }

  .section-header {
    text-align: center;
    margin-bottom: 2.5rem;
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

  .booking-form {
    display: grid;
    gap: 1.25rem;
    max-width: 760px;
    margin: 0 auto;
  }

  .booking-row {
    display: grid;
    gap: 1.25rem;
  }

  @media (min-width: 640px) {
    .booking-row {
      grid-template-columns: 1fr 1fr;
    }
  }

  .booking-field {
    display: flex;
    flex-direction: column;
    gap: 0.4rem;
  }

  .booking-field-full {
    grid-column: 1 / -1;
  }

  .booking-label {
    font-weight: 700;
    color: var(--tal-navy);
    font-size: 0.95rem;
  }

  .booking-field input,
  .booking-field textarea {
    padding: 0.85rem 1rem;
    border: 2px solid var(--tal-cyan);
    border-radius: 8px;
    background-color: var(--tal-white);
    color: var(--tal-navy);
    font-family: var(--font-body);
    font-size: 1rem;
    transition: border-color 0.2s ease, box-shadow 0.2s ease;
  }

  .booking-field input:focus,
  .booking-field textarea:focus {
    outline: none;
    border-color: var(--tal-yellow);
    box-shadow: 0 0 0 3px rgba(244, 208, 63, 0.3);
  }

  .booking-submit-row {
    grid-column: 1 / -1;
    display: flex;
    justify-content: center;
  }

  .booking-submit {
    margin-top: 0.5rem;
    padding: 0.85rem 2rem;
    border: none;
    border-radius: 999px;
    background-color: var(--tal-yellow);
    color: var(--tal-navy);
    font-family: var(--font-display);
    font-size: 1.1rem;
    font-weight: 700;
    cursor: pointer;
    box-shadow: 0 4px 12px var(--tal-shadow);
    transition: background-color 0.2s ease, transform 0.2s ease, box-shadow 0.2s ease;
  }

  .booking-submit:hover,
  .booking-submit:focus {
    background-color: var(--tal-gold);
    transform: translateY(-2px);
    box-shadow: 0 6px 16px var(--tal-shadow);
    outline: none;
  }

  .booking-confirmation {
    max-width: 560px;
    margin: 0 auto;
    text-align: center;
    padding: 2rem;
    background-color: var(--tal-white);
    border: 2px solid var(--tal-yellow);
    border-radius: 12px;
    box-shadow: 0 4px 16px var(--tal-shadow);
  }

  .booking-confirmation h3 {
    color: var(--tal-navy);
    margin-bottom: 0.75rem;
  }

  .booking-confirmation p {
    color: var(--tal-deep-blue);
    margin-bottom: 1.5rem;
  }

  .booking-confirmation a {
    color: var(--tal-navy);
    text-decoration: underline;
  }
</style>
