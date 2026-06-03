<script>
  import { motion } from '@humanspeak/svelte-motion'

  const cards = [
    {
      title: 'Financial Engineering',
      desc: 'Create new financial instruments from existing assets. Model payoffs, structure risk, and compose exposure with mathematical precision.',
      num: '01',
    },
    {
      title: 'Programmable Markets',
      desc: 'Markets that adapt, settle, and operate automatically. Infrastructure designed for continuous operation and deterministic execution.',
      num: '02',
    },
    {
      title: 'Global Access',
      desc: 'Financial products available beyond traditional boundaries. Structured exposure without the constraints of legacy market infrastructure.',
      num: '03',
    },
  ]
</script>

<section class="section" id="why">
  <div class="container">
    <div class="section-header">
      <motion.div
        initial={{ opacity: 0, y: 24 }}
        whileInView={{ opacity: 1, y: 0 }}
        viewport={{ once: true, amount: 0.4 }}
        transition={{ duration: 0.7, ease: [0.16, 1, 0.3, 1] }}
      >
        <span class="label">Why ZeroArk</span>
        <h2>Financial infrastructure for the next era</h2>
      </motion.div>
    </div>

    <div class="grid">
      {#each cards as card, i}
        <article class="card">
          <motion.div
            initial={{ opacity: 0, y: 28 }}
            whileInView={{ opacity: 1, y: 0 }}
            viewport={{ once: true, amount: 0.2 }}
            transition={{ duration: 0.65, delay: i * 0.1, ease: [0.16, 1, 0.3, 1] }}
            whileHover={{ y: -4 }}
          >
            <span class="num">{card.num}</span>
            <h3>{card.title}</h3>
            <p>{card.desc}</p>
          </motion.div>
        </article>
      {/each}
    </div>
  </div>
</section>

<style>
  .section {
    padding: 7rem 1.5rem;
    background: var(--bg);
    border-top: 1px solid var(--border);
  }

  .container {
    max-width: 1080px;
    margin: 0 auto;
  }

  .section-header {
    margin-bottom: 3.5rem;
  }

  .label {
    display: inline-block;
    font-size: 0.75rem;
    font-weight: 500;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--red);
    margin-bottom: 1rem;
  }

  .section-header h2 {
    font-size: clamp(1.75rem, 3.5vw, 2.25rem);
    line-height: 1.2;
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.25rem;
  }

  .card {
    padding: 2rem;
    background: var(--bg-elevated);
    border: 1px solid var(--border);
    border-radius: 12px;
    transition: border-color 0.3s, box-shadow 0.3s;
  }

  .card:hover {
    border-color: rgba(255, 255, 255, 0.14);
    box-shadow: 0 12px 40px rgba(0, 0, 0, 0.35);
  }

  .num {
    display: block;
    font-family: var(--font-display);
    font-size: 0.75rem;
    font-weight: 500;
    color: var(--red);
    letter-spacing: 0.06em;
    margin-bottom: 1.25rem;
  }

  .card h3 {
    font-size: 1.125rem;
    margin-bottom: 0.75rem;
  }

  .card p {
    font-size: 0.9375rem;
    color: var(--text-muted);
    line-height: 1.65;
  }

  @media (max-width: 768px) {
    .grid {
      grid-template-columns: 1fr;
    }
  }
</style>
