<script>
  const frames = [
    [true, false, false],
    [true, true, false],
    [true, true, true],
    [false, true, true],
    [false, false, true],
  ]

  let frame = $state(0)

  $effect(() => {
    const id = setInterval(() => {
      frame = (frame + 1) % frames.length
    }, 480)
    return () => clearInterval(id)
  })
</script>

<div class="dots" aria-label="System initializing" role="status">
  {#each frames[frame] as active, i}
    <span class="dot" class:active></span>
  {/each}
</div>

<style>
  .dots {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    height: 12px;
  }

  .dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    border: 1.5px solid var(--red);
    background: transparent;
    transition: background 0.35s var(--ease-in-out);
  }

  .dot.active {
    background: var(--red);
  }
</style>
