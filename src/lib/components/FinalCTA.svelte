<script>
  import { motion } from '@humanspeak/svelte-motion'
</script>

<section class="section" id="access">
  <div class="container">
    <div class="cta-card">
      <motion.div
        initial={{ opacity: 0, y: 24 }}
        whileInView={{ opacity: 1, y: 0 }}
        viewport={{ once: true, amount: 0.4 }}
        transition={{ duration: 0.7, ease: [0.16, 1, 0.3, 1] }}
      >
        <h2>Have a strategy?</h2>
        <p class="cta-lead">Tell us what to build. We write Rainlang and deploy on Raindex.</p>
        <a href="mailto:contact@zeroark.com" class="btn">Start a Project</a>
      </motion.div>
    </div>
  </div>
</section>

<style>
  .section {
    padding: 5rem 1.5rem 7rem;
    background: var(--gray-50);
    border-top: 1px solid var(--gray-200);
  }

  .container {
    max-width: 640px;
    margin: 0 auto;
  }

  .cta-card {
    text-align: center;
    padding: 3.5rem 2rem;
    background: var(--card-bg);
    border: 1px solid var(--gray-200);
    border-radius: 16px;
  }

  .cta-card h2 {
    font-size: clamp(1.375rem, 3vw, 1.75rem);
    line-height: 1.35;
    margin-bottom: 1rem;
  }

  .cta-lead {
    font-size: 1rem;
    color: var(--gray-600);
    line-height: 1.65;
    margin-bottom: 2rem;
  }

  .btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 0.875rem;
    font-weight: 500;
    padding: 0.875rem 2rem;
    background: var(--red);
    color: var(--white);
    border-radius: 8px;
    transition: background 0.25s var(--ease-out), transform 0.25s;
  }

  .btn:hover {
    background: #e62828;
    transform: translateY(-1px);
  }
</style>
