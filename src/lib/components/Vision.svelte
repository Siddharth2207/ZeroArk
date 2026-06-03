<script>
  import { motion } from '@humanspeak/svelte-motion'
</script>

<section class="section" id="vision">
  <div class="container">
    <div class="vision-card">
      <motion.div
        initial={{ opacity: 0, y: 32 }}
        whileInView={{ opacity: 1, y: 0 }}
        viewport={{ once: true, amount: 0.3 }}
        transition={{ duration: 0.8, ease: [0.16, 1, 0.3, 1] }}
      >
        <p class="wordmark">Zero<span>Ark</span></p>

        <blockquote>
          <p>
            "Financial systems should be composable, programmable, and globally
            accessible."
          </p>
        </blockquote>

        <div class="manifesto">
          <p>
            We believe the next generation of financial markets will be built on
            first principles — not inherited infrastructure. ZeroArk exists to
            engineer the layer between real economic exposure and the structured
            products that institutions, funds, and individuals will trade tomorrow.
          </p>
          <p>
            Our work sits at the intersection of quantitative finance, systems
            engineering, and market design. We build the primitives. Our partners
            build the strategies. The markets evolve.
          </p>
          <p>
            Blockchain is an implementation detail — a settlement and verification
            layer among many. The product is financial engineering: synthetic
            assets, structured payoffs, and programmable market infrastructure
            that works anywhere capital needs to move with precision.
          </p>
        </div>
      </motion.div>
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
    max-width: 720px;
    margin: 0 auto;
  }

  .vision-card {
    text-align: center;
  }

  .wordmark {
    font-family: var(--font-display);
    font-size: clamp(1.75rem, 4vw, 2.25rem);
    font-weight: 600;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--white);
    margin: 0 auto 3rem;
  }

  .wordmark span {
    color: var(--red);
  }

  blockquote p {
    font-family: var(--font-display);
    font-size: clamp(1.375rem, 3vw, 1.75rem);
    line-height: 1.45;
    font-weight: 500;
    letter-spacing: -0.025em;
    color: var(--text);
    margin-bottom: 3rem;
  }

  .manifesto {
    text-align: left;
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
  }

  .manifesto p {
    font-size: 1rem;
    line-height: 1.75;
    color: var(--text-muted);
  }
</style>
