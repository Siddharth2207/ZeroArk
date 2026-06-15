<script>
  import { motion } from '@humanspeak/svelte-motion'
  import LoadingDots from './LoadingDots.svelte'
  import HeroBackground from './HeroBackground.svelte'
  import logo from '../../assets/zero_ark_final.png'

  const headlines = [
    'We Write. We Deploy.',
    'Custom Raindex Strategies.',
    'Spec to Live Order.',
    'Rainlang. Onchain.',
    'Your Logic. Our Code.',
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
        <img src={logo} alt="ZeroArk" class="logo" />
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
        ZeroArk writes and deploys onchain strategies on Raindex.
        Describe what you need — we handle Rainlang, config, and deployment
        on Base, Polygon, and Arbitrum.
      </motion.span>
    </p>

    <div class="actions">
      <motion.div
        initial={{ opacity: 0, y: 12 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 0.8, delay: 0.65, ease: [0.16, 1, 0.3, 1] }}
        style="display: flex; gap: 0.75rem; flex-wrap: wrap; justify-content: center;"
      >
        <a href="#access" class="btn btn-primary">Start a Project</a>
        <a href="#strategies" class="btn btn-secondary">See Capabilities</a>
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

  .logo {
    width: min(280px, 70vw);
    height: auto;
    display: block;
    border-radius: 1.25rem;
  }

  .headline-wrap {
    min-height: 3.2em;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 1.25rem;
  }

  .headline h1 {
    font-size: clamp(1.75rem, 4vw, 2.75rem);
    line-height: 1.15;
    font-weight: 500;
    letter-spacing: -0.035em;
    color: var(--black);
    max-width: 640px;
  }

  .subheadline {
    font-size: clamp(1rem, 2vw, 1.125rem);
    line-height: 1.7;
    color: var(--gray-600);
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

  .btn-secondary {
    background: var(--bg-elevated);
    color: var(--fg);
    border: 1px solid var(--border-strong);
  }

  .btn-secondary:hover {
    border-color: var(--fg);
    transform: translateY(-1px);
  }
</style>
