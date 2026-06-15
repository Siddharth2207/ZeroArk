<script>
  import { MotionConfig } from '@humanspeak/svelte-motion'
  import Nav from './lib/components/Nav.svelte'
  import Hero from './lib/components/Hero.svelte'
  import Strategies from './lib/components/Strategies.svelte'
  import WhyZeroArk from './lib/components/WhyZeroArk.svelte'
  import Architecture from './lib/components/Architecture.svelte'
  import Vision from './lib/components/Vision.svelte'
  import FinalCTA from './lib/components/FinalCTA.svelte'
  import Footer from './lib/components/Footer.svelte'

  let scrolled = $state(false)

  function handleScroll() {
    scrolled = window.scrollY > 24
  }
</script>

<svelte:window onscroll={handleScroll} />

<MotionConfig transition={{ ease: [0.16, 1, 0.3, 1] }}>
  <div class="page">
    <Nav {scrolled} />
    <main>
      <Hero />
      <Strategies />
      <WhyZeroArk />
      <Architecture />
      <Vision />
      <FinalCTA />
    </main>
    <Footer />
  </div>
</MotionConfig>

<style>
  .page {
    min-height: 100svh;
    background: var(--bg);
    color: var(--fg);
    transition:
      background 0.3s var(--ease-out),
      color 0.3s var(--ease-out);
  }
</style>
