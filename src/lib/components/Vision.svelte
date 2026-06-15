<script>
  import { motion } from '@humanspeak/svelte-motion'
  import nameLogo from '../../assets/zero_ark_name.png'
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
        <img src={nameLogo} alt="ZeroArk" class="name-logo" />

        <blockquote>
          <p>
            "Every strategy deserves a path from idea to onchain execution."
          </p>
        </blockquote>

        <div class="manifesto">
          <p>
            ZeroArk operates as a Raindex strategy studio. We write custom
            Rainlang — limits, auctions, oracle spreads, folios, merkle claims
            — and deploy on Base, Polygon, and Arbitrum.
          </p>
          <p>
            Raindex runs the execution layer: permissionless, non-custodial,
            perpetual until removed. We handle dotrain, scenarios, GUI, registry.
            Your strategy goes live with your parameters.
          </p>
          <p>
            Adapt a proven pattern or build anew. You define the strategy.
            We write Rainlang and deploy.
          </p>
        </div>
      </motion.div>
    </div>
  </div>
</section>

<style>
  .section {
    padding: 7rem 1.5rem;
    border-top: 1px solid var(--gray-200);
  }

  .container {
    max-width: 720px;
    margin: 0 auto;
  }

  .vision-card {
    text-align: center;
  }

  .name-logo {
    width: min(240px, 60vw);
    height: auto;
    margin: 0 auto 3rem;
    display: block;
  }

  blockquote p {
    font-family: var(--font-display);
    font-size: clamp(1.375rem, 3vw, 1.75rem);
    line-height: 1.45;
    font-weight: 500;
    letter-spacing: -0.025em;
    color: var(--black);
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
    color: var(--gray-600);
  }
</style>
