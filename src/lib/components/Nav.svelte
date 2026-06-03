<script>
  import logo from '../../assets/ark_logo_only.png'

  let { scrolled = false } = $props()
</script>

<header class="nav" class:scrolled>
  <a href="#top" class="brand">
    <img src={logo} alt="" class="brand-icon" />
    <span class="brand-text">Zero<span>Ark</span></span>
  </a>
  <nav>
    <a href="#products">Products</a>
    <a href="#why">Why ZeroArk</a>
    <a href="#architecture">Architecture</a>
    <a href="#vision">Vision</a>
  </nav>
  <a href="#access" class="nav-cta">Get Early Access</a>
</header>

<style>
  .nav {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 1rem 2.5rem;
    transition: background 0.4s var(--ease-out), border-color 0.4s, opacity 0.6s var(--ease-out), transform 0.6s var(--ease-out);
    border-bottom: 1px solid transparent;
    animation: nav-in 0.6s var(--ease-out) both;
  }

  @keyframes nav-in {
    from {
      opacity: 0;
      transform: translateY(-20px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  .nav.scrolled {
    background: rgba(255, 255, 255, 0.82);
    backdrop-filter: blur(16px);
    border-bottom-color: var(--gray-200);
  }

  .brand {
    display: flex;
    align-items: center;
    gap: 0.6rem;
  }

  .brand-icon {
    width: 28px;
    height: auto;
  }

  .brand-text {
    font-family: var(--font-display);
    font-size: 0.95rem;
    font-weight: 600;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: var(--black);
  }

  .brand-text span {
    color: var(--red);
  }

  nav {
    display: flex;
    gap: 2rem;
  }

  nav a {
    font-size: 0.8125rem;
    font-weight: 500;
    color: var(--gray-600);
    transition: color 0.25s;
  }

  nav a:hover {
    color: var(--black);
  }

  .nav-cta {
    font-size: 0.8125rem;
    font-weight: 500;
    padding: 0.5rem 1rem;
    background: var(--black);
    color: var(--white);
    border-radius: 6px;
    transition: background 0.25s, transform 0.25s;
  }

  .nav-cta:hover {
    background: #1a1a1a;
  }

  @media (max-width: 768px) {
    .nav {
      padding: 0.875rem 1.25rem;
    }

    nav {
      display: none;
    }

    .nav-cta {
      font-size: 0.75rem;
      padding: 0.45rem 0.75rem;
    }
  }
</style>
