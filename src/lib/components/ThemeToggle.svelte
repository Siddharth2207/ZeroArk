<script>
  import { applyTheme, getTheme } from '../theme.js'

  let active = $state('light')

  $effect(() => {
    active = getTheme()
  })

  function select(theme) {
    active = theme
    applyTheme(theme)
  }
</script>

<div class="theme-toggle" role="group" aria-label="Color theme">
  <button
    type="button"
    class:active={active === 'light'}
    aria-pressed={active === 'light'}
    onclick={() => select('light')}
  >
    Light
  </button>
  <button
    type="button"
    class:active={active === 'dark'}
    aria-pressed={active === 'dark'}
    onclick={() => select('dark')}
  >
    Dark
  </button>
</div>

<style>
  .theme-toggle {
    display: flex;
    padding: 3px;
    border: 1px solid var(--border);
    border-radius: 8px;
    background: var(--bg-subtle);
    gap: 2px;
  }

  .theme-toggle button {
    font-size: 0.75rem;
    font-weight: 500;
    padding: 0.35rem 0.65rem;
    border-radius: 5px;
    color: var(--fg-muted);
    transition:
      background 0.2s var(--ease-out),
      color 0.2s var(--ease-out);
  }

  .theme-toggle button:hover {
    color: var(--fg);
  }

  .theme-toggle button.active {
    background: var(--bg-elevated);
    color: var(--fg);
    box-shadow: 0 1px 2px rgba(0, 0, 0, 0.06);
  }

  :global([data-theme='dark']) .theme-toggle button.active {
    box-shadow: 0 1px 2px rgba(0, 0, 0, 0.35);
  }
</style>
