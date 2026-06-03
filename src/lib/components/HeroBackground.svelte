<script>
  import { motion } from '@humanspeak/svelte-motion'

  const layers = [
    { stroke: '#D9D9D9', opacity: 0.22, x: -80, y: 20, duration: 28 },
    { stroke: '#737373', opacity: 0.16, x: 0, y: 0, duration: 22 },
    { stroke: '#FF2D2D', opacity: 0.14, x: 80, y: -20, duration: 18 },
  ]
</script>

<div class="hero-bg" aria-hidden="true">
  <svg class="triangles" viewBox="0 0 800 600" fill="none" xmlns="http://www.w3.org/2000/svg">
    {#each layers as layer, i}
      <motion.g
        animate={{
          x: [layer.x, layer.x + 12, layer.x - 8, layer.x],
          y: [layer.y, layer.y - 10, layer.y + 6, layer.y],
        }}
        transition={{
          duration: layer.duration,
          repeat: Infinity,
          ease: 'linear',
        }}
      >
        <motion.path
          d="M280 420 L520 300 L280 180 Z"
          stroke={layer.stroke}
          stroke-width="1.5"
          fill="none"
          stroke-linejoin="round"
          animate={{ opacity: [layer.opacity * 0.7, layer.opacity, layer.opacity * 0.7] }}
          transition={{ duration: layer.duration * 0.8, repeat: Infinity, ease: 'easeInOut' }}
        />
        <motion.path
          d="M180 420 L420 300 L180 180 Z"
          stroke={layer.stroke}
          stroke-width="1.5"
          fill="none"
          stroke-linejoin="round"
          opacity={layer.opacity * 0.6}
          animate={{ opacity: [layer.opacity * 0.4, layer.opacity * 0.6, layer.opacity * 0.4] }}
          transition={{ duration: layer.duration, repeat: Infinity, ease: 'easeInOut' }}
        />
        <motion.path
          d="M380 420 L620 300 L380 180 Z"
          stroke={layer.stroke}
          stroke-width="1.5"
          fill="none"
          stroke-linejoin="round"
          opacity={layer.opacity * 0.5}
          animate={{ opacity: [layer.opacity * 0.3, layer.opacity * 0.5, layer.opacity * 0.3] }}
          transition={{ duration: layer.duration * 1.1, repeat: Infinity, ease: 'easeInOut' }}
        />
      </motion.g>
    {/each}
  </svg>
  <div class="grid"></div>
</div>

<style>
  .hero-bg {
    position: absolute;
    inset: 0;
    overflow: hidden;
    pointer-events: none;
  }

  .triangles {
    position: absolute;
    top: 50%;
    left: 50%;
    width: min(1200px, 140vw);
    height: auto;
    transform: translate(-50%, -55%);
  }

  .grid {
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(255, 255, 255, 0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(255, 255, 255, 0.04) 1px, transparent 1px);
    background-size: 64px 64px;
    mask-image: radial-gradient(ellipse 70% 60% at 50% 40%, black 20%, transparent 70%);
    opacity: 0.8;
  }
</style>
