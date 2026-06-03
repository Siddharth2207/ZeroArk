<script>
  import { motion } from '@humanspeak/svelte-motion'

  const steps = [
    {
      label: 'Underlying Asset',
      desc: 'Real-world equities, commodities, rates, and credit — the foundation of exposure.',
      color: '#D9D9D9',
      layer: 1,
    },
    {
      label: 'Synthetic Representation',
      desc: 'Programmatic abstraction that mirrors economic exposure without direct ownership.',
      color: '#888888',
      layer: 2,
    },
    {
      label: 'Structured Product',
      desc: 'Composed instruments with defined payoff, risk parameters, and settlement logic.',
      color: '#FF2D2D',
      layer: 3,
    },
  ]
</script>

<section class="section" id="products">
  <div class="container">
    <div class="section-header">
      <motion.div
        initial={{ opacity: 0, y: 24 }}
        whileInView={{ opacity: 1, y: 0 }}
        viewport={{ once: true, amount: 0.4 }}
        transition={{ duration: 0.7, ease: [0.16, 1, 0.3, 1] }}
      >
        <span class="label">Assets → Products</span>
        <h2>From real exposure to engineered instruments</h2>
        <p class="lead">
          ZeroArk abstracts financial reality into programmable layers — each
          transformation precise, auditable, and composable.
        </p>
      </motion.div>
    </div>

    <div class="flow">
      {#each steps as step, i}
        <div class="step">
          <motion.div
            initial={{ opacity: 0, y: 32 }}
            whileInView={{ opacity: 1, y: 0 }}
            viewport={{ once: true, amount: 0.3 }}
            transition={{ duration: 0.7, delay: i * 0.15, ease: [0.16, 1, 0.3, 1] }}
          >
            <div class="step-visual">
            <svg viewBox="0 0 120 100" fill="none" aria-hidden="true">
              <motion.path
                d="M20 80 L60 20 L100 80 Z"
                stroke={step.color}
                stroke-width="2"
                fill="none"
                stroke-linejoin="round"
                initial={{ pathLength: 0, opacity: 0.3 }}
                whileInView={{ pathLength: 1, opacity: 1 }}
                viewport={{ once: true }}
                transition={{ duration: 1.2, delay: i * 0.2, ease: [0.16, 1, 0.3, 1] }}
              />
              <text
                x="60"
                y="92"
                text-anchor="middle"
                fill={step.color}
                font-size="8"
                font-family="Inter, sans-serif"
                opacity="0.6"
              >
                L{step.layer}
              </text>
            </svg>
          </div>
          <h3>{step.label}</h3>
          <p>{step.desc}</p>
          </motion.div>
        </div>

        {#if i < steps.length - 1}
          <div class="arrow">
            <motion.div
              initial={{ opacity: 0 }}
              whileInView={{ opacity: 1 }}
              viewport={{ once: true }}
              transition={{ duration: 0.5, delay: i * 0.15 + 0.3 }}
              aria-hidden="true"
            >
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
                <path
                  d="M12 5v14M12 19l-5-5M12 19l5-5"
                  stroke="#D9D9D9"
                  stroke-width="1.5"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                />
              </svg>
            </motion.div>
          </div>
        {/if}
      {/each}
    </div>
  </div>
</section>

<style>
  .section {
    padding: 7rem 1.5rem;
    background: var(--bg-muted);
    border-top: 1px solid var(--border);
  }

  .container {
    max-width: 1080px;
    margin: 0 auto;
  }

  .section-header {
    text-align: center;
    max-width: 600px;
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
    color: var(--text-muted);
    line-height: 1.7;
  }

  .flow {
    display: flex;
    align-items: flex-start;
    justify-content: center;
    gap: 1.5rem;
  }

  .step {
    flex: 1;
    max-width: 280px;
    text-align: center;
    padding: 2rem 1.5rem;
    background: var(--bg-elevated);
    border: 1px solid var(--border);
    border-radius: 12px;
    transition: border-color 0.3s, box-shadow 0.3s;
  }

  .step:hover {
    border-color: rgba(255, 255, 255, 0.14);
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4);
  }

  .step-visual {
    width: 120px;
    height: 100px;
    margin: 0 auto 1.5rem;
  }

  .step-visual svg {
    width: 100%;
    height: 100%;
  }

  .step h3 {
    font-size: 1.0625rem;
    margin-bottom: 0.625rem;
  }

  .step p {
    font-size: 0.9375rem;
    color: var(--text-muted);
    line-height: 1.65;
  }

  .arrow {
    display: flex;
    align-items: center;
    padding-top: 4rem;
    flex-shrink: 0;
  }

  @media (max-width: 768px) {
    .flow {
      flex-direction: column;
      align-items: center;
    }

    .arrow {
      padding: 0;
      transform: rotate(0deg);
    }

    .step {
      max-width: 100%;
      width: 100%;
    }
  }
</style>
