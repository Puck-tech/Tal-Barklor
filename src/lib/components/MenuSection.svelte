<script lang="ts">
  interface MenuItem {
    name: string;
    description: string;
    price: string;
  }

  interface MenuCategory {
    title: string;
    items: MenuItem[];
  }

  const categories: MenuCategory[] = [
    {
      title: 'Antipasti',
      items: [
        { name: 'Beef Arancini', description: 'Crispy saffron rice balls with slow-braised beef and peas.', price: '€9.50' },
        { name: 'Burrata e Pomodoro', description: 'Creamy burrata, heirloom tomatoes, basil oil and sea salt.', price: '€12.00' },
        { name: 'Cozze alla Marinara', description: 'Fresh mussels steamed in white wine, garlic and parsley.', price: '€11.50' }
      ]
    },
    {
      title: 'Primi',
      items: [
        { name: 'Gnocchi delight', description: 'Hand-rolled potato gnocchi with butter, sage and aged pecorino.', price: '€16.00' },
        { name: 'Linguine alle Vongole', description: 'Linguine with clams, chilli, white wine and a touch of lemon.', price: '€18.50' },
        { name: 'Risotto ai Frutti di Mare', description: 'Creamy seafood risotto with catch of the day.', price: '€22.00' }
      ]
    },
    {
      title: 'Secondi',
      items: [
        { name: 'Pesca di corte', description: 'Pan-seared catch of the day with caponata and fresh herbs.', price: '€26.00' },
        { name: 'Branzino in Crosta di Sale', description: 'Whole sea bass baked in a salt crust, filleted at the table.', price: '€28.50' },
        { name: 'Agnello alla Griglia', description: 'Grilled lamb cutlets marinated in rosemary and garlic.', price: '€24.00' }
      ]
    },
    {
      title: 'Dolci',
      items: [
        { name: 'Cannolo Scomposto', description: 'Deconstructed cannolo with ricotta, pistachio and chocolate.', price: '€8.50' },
        { name: 'Torta Caprese', description: 'Flourless almond and chocolate cake with vanilla cream.', price: '€8.00' },
        { name: 'Gelato Artigianale', description: 'Three scoops of house-made gelato.', price: '€7.00' }
      ]
    }
  ];
</script>

<section id="menu" class="menu-section">
  <div class="container">
    <header class="section-header">
      <h2>Our Menu</h2>
      <p class="section-lead">Seasonal plates inspired by the Mediterranean, served steps from the water.</p>
    </header>

    <div class="menu-grid">
      {#each categories as category}
        <article class="menu-card">
          <h3 class="menu-card-title">{category.title}</h3>
          <ul class="menu-list">
            {#each category.items as item}
              <li class="menu-item">
                <div class="menu-item-header">
                  <span class="menu-item-name">{item.name}</span>
                  <span class="menu-item-line" aria-hidden="true"></span>
                  <span class="menu-item-price">{item.price}</span>
                </div>
                <p class="menu-item-description">{item.description}</p>
              </li>
            {/each}
          </ul>
        </article>
      {/each}
    </div>
  </div>
</section>

<style>
  .menu-section {
    padding: 4rem 1rem;
    background-color: var(--tal-white);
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

  .menu-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 1.5rem;
  }

  .menu-card {
    background: linear-gradient(180deg, var(--tal-cream) 0%, var(--tal-white) 100%);
    border: 2px solid var(--tal-yellow);
    border-radius: 12px;
    padding: 1.5rem;
    box-shadow: 0 4px 16px var(--tal-shadow);
    transition: transform 0.2s ease;
  }

  .menu-card:hover {
    transform: translateY(-4px);
  }

  .menu-card-title {
    font-size: 1.4rem;
    color: var(--tal-navy);
    border-bottom: 2px solid var(--tal-cyan);
    padding-bottom: 0.5rem;
    margin-bottom: 1rem;
  }

  .menu-list {
    list-style: none;
    margin: 0;
    padding: 0;
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .menu-item-header {
    display: flex;
    align-items: baseline;
    gap: 0.5rem;
    font-weight: 700;
  }

  .menu-item-name {
    font-family: var(--font-display);
    color: var(--tal-navy);
    white-space: nowrap;
  }

  .menu-item-line {
    flex: 1;
    border-bottom: 1px dashed var(--tal-cyan);
    height: 0.6em;
  }

  .menu-item-price {
    color: var(--tal-deep-blue);
    font-family: var(--font-display);
    white-space: nowrap;
  }

  .menu-item-description {
    font-size: 0.95rem;
    color: var(--tal-deep-blue);
    margin: 0.35rem 0 0;
  }

  @media (min-width: 900px) {
    .menu-grid {
      grid-template-columns: repeat(2, 1fr);
    }
  }
</style>
