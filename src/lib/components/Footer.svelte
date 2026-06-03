<script>
  import LogoMark from './LogoMark.svelte'
</script>

<footer class="footer">
  <div class="inner">
    <a href="#top" class="brand">
      <LogoMark />
      <span>Zero<span>Ark</span></span>
    </a>
    <p class="copy">&copy; {new Date().getFullYear()} ZeroArk. All rights reserved.</p>
    <div class="links">
      <a href="mailto:contact@zeroark.com">Contact</a>
      <a href="#vision">Thesis</a>
    </div>
  </div>
</footer>

<style>
  .footer {
    padding: 2rem 1.5rem;
    background: var(--bg);
    border-top: 1px solid var(--border);
  }

  .inner {
    max-width: 1080px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    flex-wrap: wrap;
  }

  .brand {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    font-family: var(--font-display);
    font-size: 0.875rem;
    font-weight: 600;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: var(--white);
  }

  .brand span span {
    color: var(--red);
  }

  .brand :global(.logo-mark) {
    width: 22px;
  }

  .copy {
    font-size: 0.8125rem;
    color: var(--text-subtle);
  }

  .links {
    display: flex;
    gap: 1.5rem;
  }

  .links a {
    font-size: 0.8125rem;
    font-weight: 500;
    color: var(--text-subtle);
    transition: color 0.25s;
  }

  .links a:hover {
    color: var(--white);
  }

  @media (max-width: 640px) {
    .inner {
      flex-direction: column;
      text-align: center;
    }
  }
</style>
