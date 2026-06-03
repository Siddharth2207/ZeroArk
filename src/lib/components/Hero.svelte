<script>
  import { motion } from '@humanspeak/svelte-motion'
  import LoadingDots from './LoadingDots.svelte'
  import HeroBackground from './HeroBackground.svelte'
  import LogoMark from './LogoMark.svelte'

  const headlines = [
    'Financial Products Built From First Principles',
    'Synthetic Markets. Real Exposure.',
    'Structured Finance For A Programmable World.',
    'Build. Structure. Trade.',
    'Financial Engineering Without Borders.',
  ]

  let index = $state(0)

  $effect(() => {
    const id = setInterval(() => {
      index = (index + 1) % headlines.length
    }, 5000)
    return () => clearInterval(id)
  })
</script>

<section class="hero" id="top">
  <HeroBackground />

  <div class="hero-inner">
    <div class="loader">
      <motion.div
        initial={{ opacity: 0 }}
        animate={{ opacity: 1 }}
        transition={{ duration: 0.8, delay: 0.2 }}
      >
        <LoadingDots />
      </motion.div>
    </div>

    <div class="logo-wrap">
      <motion.div
        initial={{ opacity: 0, y: 16 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 0.9, delay: 0.3, ease: [0.16, 1, 0.3, 1] }}
      >
        <LogoMark />
        <p class="wordmark">Zero<span>Ark</span></p>
      </motion.div>
    </div>

    <div class="headline-wrap">
      {#key index}
        <div class="headline">
          <motion.div
            initial={{ opacity: 0, y: 12 }}
            animate={{ opacity: 1, y: 0 }}
            transition={{ duration: 0.5, ease: [0.16, 1, 0.3, 1] }}
          >
            <h1>{headlines[index]}</h1>
          </motion.div>
        </div>
      {/key}
    </div>

    <p class="subheadline">
      <motion.span
        initial={{ opacity: 0, y: 12 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 0.8, delay: 0.5, ease: [0.16, 1, 0.3, 1] }}
        style="display: block;"
      >
        ZeroArk transforms underlying assets into programmable financial products,
        enabling synthetic exposure, structured strategies, and next-generation
        market infrastructure.
      </motion.span>
    </p>

    <div class="actions">
      <motion.div
        initial={{ opacity: 0, y: 12 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 0.8, delay: 0.65, ease: [0.16, 1, 0.3, 1] }}
        style="display: flex; gap: 0.75rem; flex-wrap: wrap; justify-content: center;"
      >
        <a href="#access" class="btn btn-primary">Get Early Access</a>
        <a href="#vision" class="btn btn-secondary">Read the Thesis</a>
      </motion.div>
    </div>
  </div>
</section>

<style>
  .hero {
    position: relative;
    min-height: 100svh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 7rem 1.5rem 5rem;
    overflow: hidden;
  }

  .hero-inner {
    position: relative;
    z-index: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    max-width: 720px;
  }

  .loader {
    margin-bottom: 2rem;
  }

  .logo-wrap {
    margin-bottom: 2.5rem;
  }

  .logo-wrap :global(.logo-mark) {
    width: min(120px, 28vw);
    margin: 0 auto 1.25rem;
  }

  .wordmark {
    font-family: var(--font-display);
    font-size: clamp(1.5rem, 4vw, 2rem);
    font-weight: 600;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--white);
  }

  .wordmark span {
    color: var(--red);
  }

  .headline h1 {
    font-size: clamp(1.75rem, 4vw, 2.75rem);
    line-height: 1.15;
    font-weight: 500;
    letter-spacing: -0.035em;
    color: var(--text);
    max-width: 640px;
  }

  .subheadline {
    font-size: clamp(1rem, 2vw, 1.125rem);
    line-height: 1.7;
    color: var(--text-muted);
    max-width: 560px;
    margin-bottom: 2.25rem;
  }

  .actions {
    display: flex;
    gap: 0.75rem;
    flex-wrap: wrap;
    justify-content: center;
  }

  .btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 0.875rem;
    font-weight: 500;
    padding: 0.75rem 1.5rem;
    border-radius: 8px;
    transition: all 0.25s var(--ease-out);
  }

  .btn-primary {
    background: var(--red);
    color: var(--white);
  }

  .btn-primary:hover {
    background: #e62828;
    transform: translateY(-1px);
  }

  .headline-wrap {
    min-height: 3.2em;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 1.25rem;
  }

  .btn-secondary {
    background: transparent;
    color: var(--white);
    border: 1px solid var(--border);
  }

  .btn-secondary:hover {
    border-color: var(--gray);
    background: rgba(255, 255, 255, 0.04);
    transform: translateY(-1px);
  }
</style>
