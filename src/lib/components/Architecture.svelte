<script>
  import { motion } from '@humanspeak/svelte-motion'

  const layers = [
    {
      num: 'Layer 1',
      title: 'Underlying Assets',
      desc: 'Equities, fixed income, commodities, and derivatives — the economic reality that anchors every instrument.',
      stroke: '#D9D9D9',
    },
    {
      num: 'Layer 2',
      title: 'Synthetic Assets',
      desc: 'Programmatic representations that track exposure, enable fractional access, and abstract away operational complexity.',
      stroke: '#888888',
    },
    {
      num: 'Layer 3',
      title: 'Structured Products',
      desc: 'Composed financial instruments with defined payoff structures, risk parameters, and automated lifecycle management.',
      stroke: '#FF2D2D',
    },
  ]
</script>

<section class="section" id="architecture">
  <div class="container">
    <div class="layout">
      <div class="copy">
        <motion.div
          initial={{ opacity: 0, x: -24 }}
          whileInView={{ opacity: 1, x: 0 }}
          viewport={{ once: true, amount: 0.3 }}
          transition={{ duration: 0.8, ease: [0.16, 1, 0.3, 1] }}
        >
          <span class="label">The Architecture</span>
          <h2>Three layers of financial abstraction</h2>
          <p class="lead">
            Inspired by the geometry of our mark — each layer builds upon the
            last, transforming raw exposure into engineered financial products.
          </p>
        </motion.div>
      </div>

      <div class="diagram">
        <motion.div
          initial={{ opacity: 0, scale: 0.96 }}
          whileInView={{ opacity: 1, scale: 1 }}
          viewport={{ once: true, amount: 0.3 }}
          transition={{ duration: 0.9, ease: [0.16, 1, 0.3, 1] }}
        >
          <div class="diagram-mark" aria-hidden="true">
            <svg viewBox="0 0 120 80" fill="none">
              <path d="M10 70 L40 10 L70 70 Z" stroke="#D9D9D9" stroke-width="2" fill="none" stroke-linejoin="round" />
              <path d="M35 70 L65 10 L95 70 Z" stroke="#888888" stroke-width="2" fill="none" stroke-linejoin="round" />
              <path d="M55 70 L85 10 L115 70 Z" stroke="#FF2D2D" stroke-width="2" fill="none" stroke-linejoin="round" />
            </svg>
          </div>
          <div class="layer-list">
            {#each layers as layer, i}
              <div class="layer-item">
                <motion.div
                  initial={{ opacity: 0, x: 20 }}
                  whileInView={{ opacity: 1, x: 0 }}
                  viewport={{ once: true }}
                  transition={{ duration: 0.6, delay: i * 0.12, ease: [0.16, 1, 0.3, 1] }}
                  style="display: flex; gap: 1.25rem; align-items: flex-start; width: 100%;"
                >
              <div class="layer-marker" style:--stroke={layer.stroke}>
                <svg viewBox="0 0 40 34" fill="none" aria-hidden="true">
                  <path
                    d="M4 30 L20 4 L36 30 Z"
                    stroke={layer.stroke}
                    stroke-width="2"
                    fill="none"
                    stroke-linejoin="round"
                  />
                </svg>
              </div>
              <div class="layer-text">
                <span class="layer-num">{layer.num}</span>
                <h3>{layer.title}</h3>
                <p>{layer.desc}</p>
              </div>
                </motion.div>
              </div>
            {/each}
          </div>
        </motion.div>
      </div>
    </div>
  </div>
</section>

<style>
  .section {
    padding: 7rem 1.5rem;
    background: var(--bg-elevated);
    color: var(--white);
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
  }

  .container {
    max-width: 1080px;
    margin: 0 auto;
  }

  .layout {
    display: grid;
    grid-template-columns: 1fr 1.2fr;
    gap: 4rem;
    align-items: center;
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

  .copy h2 {
    font-size: clamp(1.75rem, 3.5vw, 2.25rem);
    line-height: 1.2;
    color: var(--white);
    margin-bottom: 1rem;
  }

  .lead {
    font-size: 1.0625rem;
    color: var(--gray-400);
    line-height: 1.7;
  }

  .diagram {
    position: relative;
  }

  .diagram-mark {
    width: 140px;
    margin-bottom: 2.5rem;
  }

  .diagram-mark svg {
    width: 100%;
    height: auto;
  }

  .layer-list {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
  }

  .layer-item {
    display: flex;
    gap: 1.25rem;
    align-items: flex-start;
    padding: 1.25rem;
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 10px;
    transition: border-color 0.3s;
  }

  .layer-item:hover {
    border-color: rgba(255, 255, 255, 0.16);
  }

  .layer-marker {
    flex-shrink: 0;
    width: 40px;
  }

  .layer-marker svg {
    width: 100%;
    height: auto;
  }

  .layer-num {
    display: block;
    font-size: 0.6875rem;
    font-weight: 500;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--gray-400);
    margin-bottom: 0.25rem;
  }

  .layer-text h3 {
    font-size: 1rem;
    color: var(--white);
    margin-bottom: 0.375rem;
  }

  .layer-text p {
    font-size: 0.875rem;
    color: var(--gray-400);
    line-height: 1.6;
  }

  @media (max-width: 768px) {
    .layout {
      grid-template-columns: 1fr;
      gap: 2.5rem;
    }

    .diagram-mark {
      width: 120px;
    }
  }
</style>
