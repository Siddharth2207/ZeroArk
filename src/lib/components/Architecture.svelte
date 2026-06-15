<script>
  import { motion } from '@humanspeak/svelte-motion'
  import logoMark from '../../assets/ark_logo_only.png'

  const steps = [
    {
      num: 'Step 1',
      title: 'Discovery',
      desc: 'Payoff, pairs, networks, oracles, rules. We turn your requirements into a spec.',
      stroke: '#D9D9D9',
    },
    {
      num: 'Step 2',
      title: 'Development',
      desc: 'Rainlang plus dotrain — scenarios, bindings, deployments, GUI.',
      stroke: '#525252',
    },
    {
      num: 'Step 3',
      title: 'Deployment',
      desc: 'Raindex on Base, Polygon, or Arbitrum. Vaults, orders, registry. Live onchain.',
      stroke: '#FF2D2D',
    },
  ]
</script>

<section class="section" id="process">
  <div class="container">
    <div class="layout">
      <div class="copy">
        <motion.div
          initial={{ opacity: 0, x: -24 }}
          whileInView={{ opacity: 1, x: 0 }}
          viewport={{ once: true, amount: 0.3 }}
          transition={{ duration: 0.8, ease: [0.16, 1, 0.3, 1] }}
        >
          <span class="label">How It Works</span>
          <h2>Idea to live order</h2>
          <p class="lead">
            Spec. Write Rainlang. Deploy on Raindex.
            You keep custody. We do the engineering.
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
          <img src={logoMark} alt="" class="diagram-logo" aria-hidden="true" />
          <div class="layer-list">
            {#each steps as step, i}
              <div class="layer-item">
                <motion.div
                  initial={{ opacity: 0, x: 20 }}
                  whileInView={{ opacity: 1, x: 0 }}
                  viewport={{ once: true }}
                  transition={{ duration: 0.6, delay: i * 0.12, ease: [0.16, 1, 0.3, 1] }}
                  style="display: flex; gap: 1.25rem; align-items: flex-start; width: 100%;"
                >
              <div class="layer-marker" style:--stroke={step.stroke}>
                <svg viewBox="0 0 40 34" fill="none" aria-hidden="true">
                  <path
                    d="M4 30 L20 4 L36 30 Z"
                    stroke={step.stroke}
                    stroke-width="2"
                    fill="none"
                    stroke-linejoin="round"
                  />
                </svg>
              </div>
              <div class="layer-text">
                <span class="layer-num">{step.num}</span>
                <h3>{step.title}</h3>
                <p>{step.desc}</p>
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
    background: var(--inverse-bg);
    color: var(--inverse-fg);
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
    color: var(--inverse-fg);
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

  .diagram-logo {
    width: 180px;
    height: auto;
    margin-bottom: 2.5rem;
    opacity: 0.9;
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
    border: 1px solid var(--panel-border);
    border-radius: 10px;
    transition: border-color 0.3s;
  }

  .layer-item:hover {
    border-color: var(--panel-border-hover);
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
    color: var(--inverse-fg);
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

    .diagram-logo {
      width: 140px;
    }
  }
</style>
