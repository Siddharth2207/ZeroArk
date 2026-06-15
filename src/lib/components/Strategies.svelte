<script>
  import { motion } from '@humanspeak/svelte-motion'

  const strategies = [
    {
      name: 'Fixed Limit',
      tag: 'Trading',
      desc: 'Fixed price. Deposit tokens. Solvers fill when the market crosses.',
    },
    {
      name: 'Auction DCA',
      tag: 'Trading',
      desc: 'Loops auctions against a time budget. Splits size or smooths DCA.',
    },
    {
      name: 'Grid',
      tag: 'Trading',
      desc: 'Orders at fixed intervals. Optional tranche refill over time.',
    },
    {
      name: 'Dynamic Spread',
      tag: 'Market Making',
      desc: 'Two-sided spreads that narrow. Fast-exit when trends emerge.',
    },
    {
      name: 'Pyth Fixed Spread',
      tag: 'Synthetic',
      desc: 'Limit ratio tracks Pyth price times a multiplier.',
    },
    {
      name: 'Folio',
      tag: 'Portfolio',
      desc: 'Equal weight across seven assets. Rebalances past threshold.',
    },
    {
      name: 'Claims',
      tag: 'Distribution',
      desc: 'Merkle root at deploy. Claimants submit proofs for rewards.',
    },
    {
      name: 'Canary',
      tag: 'Infrastructure',
      desc: 'Solver bounties on cooldown. Keeps execution infra warm.',
    },
  ]
</script>

<section class="section" id="strategies">
  <div class="container">
    <div class="section-header">
      <motion.div
        initial={{ opacity: 0, y: 24 }}
        whileInView={{ opacity: 1, y: 0 }}
        viewport={{ once: true, amount: 0.4 }}
        transition={{ duration: 0.7, ease: [0.16, 1, 0.3, 1] }}
      >
        <span class="label">What We Build</span>
        <h2>Orders we've written</h2>
        <p class="lead">
          No off-the-shelf products. We write Rainlang to your spec.
          Below: orders we've deployed on Raindex.
        </p>
      </motion.div>
    </div>

    <div class="grid">
      {#each strategies as strategy, i}
        <article class="card">
          <motion.div
            initial={{ opacity: 0, y: 28 }}
            whileInView={{ opacity: 1, y: 0 }}
            viewport={{ once: true, amount: 0.15 }}
            transition={{ duration: 0.65, delay: (i % 4) * 0.08, ease: [0.16, 1, 0.3, 1] }}
            whileHover={{ y: -4 }}
          >
            <span class="tag">{strategy.tag}</span>
            <h3>{strategy.name}</h3>
            <p>{strategy.desc}</p>
          </motion.div>
        </article>
      {/each}
    </div>
  </div>
</section>

<style>
  .section {
    padding: 7rem 1.5rem;
    background: var(--gray-50);
    border-top: 1px solid var(--gray-200);
  }

  .container {
    max-width: 1080px;
    margin: 0 auto;
  }

  .section-header {
    text-align: center;
    max-width: 640px;
    margin: 0 auto 4rem;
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
    margin-bottom: 1rem;
  }

  .lead {
    font-size: 1.0625rem;
    color: var(--gray-600);
    line-height: 1.7;
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1.25rem;
  }

  .card {
    padding: 1.75rem;
    background: var(--card-bg);
    border: 1px solid var(--gray-200);
    border-radius: 12px;
    transition: border-color 0.3s, box-shadow 0.3s;
  }

  .card:hover {
    border-color: var(--gray);
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.04);
  }

  .tag {
    display: inline-block;
    font-size: 0.6875rem;
    font-weight: 500;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: var(--gray-400);
    margin-bottom: 0.875rem;
  }

  .card h3 {
    font-size: 1.0625rem;
    margin-bottom: 0.625rem;
  }

  .card p {
    font-size: 0.875rem;
    color: var(--gray-600);
    line-height: 1.65;
  }

  @media (max-width: 1024px) {
    .grid {
      grid-template-columns: repeat(2, 1fr);
    }
  }

  @media (max-width: 540px) {
    .grid {
      grid-template-columns: 1fr;
    }
  }
</style>
