<script>
  const services = [
    {
      num: '01',
      title: 'Fortification',
      desc: 'Hardened infrastructure designed to withstand the unexpected. Every layer audited, every vector mapped.',
    },
    {
      num: '02',
      title: 'Intelligence',
      desc: 'Threat detection that never sleeps. We read the shadows before they move against you.',
    },
    {
      num: '03',
      title: 'Continuity',
      desc: 'When systems fail, yours endure. Disaster recovery engineered with zero tolerance for loss.',
    },
  ]

  const stats = [
    { value: '99.99%', label: 'Uptime guaranteed' },
    { value: '24/7', label: 'Silent vigilance' },
    { value: '0', label: 'Compromises tolerated' },
  ]

  let scrolled = $state(false)

  function handleScroll() {
    scrolled = window.scrollY > 40
  }
</script>

<svelte:window onscroll={handleScroll} />

<div class="page" id="top">
  <div class="grain" aria-hidden="true"></div>
  <div class="blinds" aria-hidden="true"></div>

  <header class="nav" class:scrolled>
    <a href="#top" class="logo">Zero<span>Ark</span></a>
    <nav>
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero">
    <div class="hero-fog" aria-hidden="true"></div>
    <div class="hero-content">
      <p class="eyebrow">Est. in the shadows</p>
      <h1>Zero<span>Ark</span></h1>
      <p class="tagline">
        Built where others look away.<br />
        Engineered to protect what cannot be replaced.
      </p>
      <div class="hero-actions">
        <a href="#contact" class="btn btn-primary">Begin the inquiry</a>
        <a href="#about" class="btn btn-ghost">Learn more</a>
      </div>
    </div>
    <div class="hero-line" aria-hidden="true"></div>
  </section>

  <section id="about" class="about">
    <div class="about-grid">
      <div class="about-text">
        <p class="section-label">The Mission</p>
        <h2>In a world of uncertainty,<br />we are the constant.</h2>
        <p class="body">
          ZeroArk operates at the intersection of security, resilience, and
          precision engineering. We don't chase trends — we eliminate
          vulnerabilities before they surface. Our clients trust us with their
          most critical assets because we treat every engagement as if our own
          survival depends on it.
        </p>
        <p class="body italic">
          "The best defense is the one no one sees coming."
        </p>
      </div>
      <div class="about-stats">
        {#each stats as stat}
          <div class="stat">
            <span class="stat-value">{stat.value}</span>
            <span class="stat-label">{stat.label}</span>
          </div>
        {/each}
      </div>
    </div>
  </section>

  <section id="services" class="services">
    <p class="section-label">What We Do</p>
    <h2>Three disciplines.<br />One unwavering standard.</h2>
    <div class="services-grid">
      {#each services as service}
        <article class="service-card">
          <span class="service-num">{service.num}</span>
          <h3>{service.title}</h3>
          <p>{service.desc}</p>
          <div class="card-line" aria-hidden="true"></div>
        </article>
      {/each}
    </div>
  </section>

  <section class="quote">
    <blockquote>
      <p>
        "They arrived when others had already left. They saw what no one else
        could see. By morning, everything was secure."
      </p>
      <cite>— Confidential client testimony</cite>
    </blockquote>
  </section>

  <section id="contact" class="contact">
    <div class="contact-inner">
      <p class="section-label">The Inquiry</p>
      <h2>Ready to disappear<br />into safety?</h2>
      <p class="body">
        Discretion is our first protocol. Reach out — we'll find you in the
        dark.
      </p>
      <a href="mailto:contact@zeroark.com" class="btn btn-primary">
        contact@zeroark.com
      </a>
    </div>
  </section>

  <footer class="footer">
    <span class="logo small">Zero<span>Ark</span></span>
    <p>&copy; {new Date().getFullYear()} ZeroArk. All rights reserved.</p>
  </footer>
</div>

<style>
  .page {
    position: relative;
    min-height: 100svh;
  }

  /* Film grain overlay */
  .grain {
    position: fixed;
    inset: 0;
    z-index: 1000;
    pointer-events: none;
    opacity: 0.04;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
    background-size: 180px;
  }

  /* Venetian blind shadows */
  .blinds {
    position: fixed;
    inset: 0;
    z-index: 0;
    pointer-events: none;
    background: repeating-linear-gradient(
      108deg,
      transparent,
      transparent 28px,
      rgba(0, 0, 0, 0.18) 28px,
      rgba(0, 0, 0, 0.18) 32px
    );
  }

  /* Navigation */
  .nav {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 1.5rem 3rem;
    transition: background 0.4s, border-color 0.4s, backdrop-filter 0.4s;
    border-bottom: 1px solid transparent;
  }

  .nav.scrolled {
    background: rgba(10, 10, 10, 0.85);
    backdrop-filter: blur(12px);
    border-bottom-color: var(--ash);
  }

  .logo {
    font-family: var(--font-display);
    font-size: 1.25rem;
    font-weight: 700;
    color: var(--ivory);
    letter-spacing: 0.12em;
    text-transform: uppercase;
  }

  .logo span {
    color: var(--gold);
  }

  .logo.small {
    font-size: 1rem;
  }

  .nav nav {
    display: flex;
    gap: 2.5rem;
  }

  .nav nav a {
    font-family: var(--font-display);
    font-size: 0.75rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--mist);
    transition: color 0.3s;
  }

  .nav nav a:hover {
    color: var(--gold);
  }

  /* Hero */
  .hero {
    position: relative;
    min-height: 100svh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 6rem 2rem 4rem;
    overflow: hidden;
  }

  .hero-fog {
    position: absolute;
    bottom: 0;
    left: 50%;
    transform: translateX(-50%);
    width: 120%;
    height: 60%;
    background: radial-gradient(
      ellipse at 50% 100%,
      rgba(139, 0, 0, 0.08) 0%,
      transparent 70%
    );
    pointer-events: none;
  }

  .hero-content {
    position: relative;
    z-index: 1;
    text-align: center;
    max-width: 720px;
    animation: fadeUp 1.2s ease both;
  }

  @keyframes fadeUp {
    from {
      opacity: 0;
      transform: translateY(30px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  .eyebrow {
    font-family: var(--font-display);
    font-size: 0.7rem;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1.5rem;
  }

  .hero h1 {
    font-size: clamp(3.5rem, 10vw, 7rem);
    font-weight: 700;
    letter-spacing: 0.08em;
    line-height: 1;
    margin-bottom: 1.5rem;
    text-shadow: 0 0 80px rgba(201, 169, 98, 0.15);
  }

  .hero h1 span {
    color: var(--gold);
  }

  .tagline {
    font-size: clamp(1.1rem, 2.5vw, 1.4rem);
    color: var(--fog);
    line-height: 1.7;
    margin-bottom: 2.5rem;
    font-style: italic;
  }

  .hero-actions {
    display: flex;
    gap: 1rem;
    justify-content: center;
    flex-wrap: wrap;
  }

  .hero-line {
    position: absolute;
    bottom: 0;
    left: 50%;
    transform: translateX(-50%);
    width: 1px;
    height: 80px;
    background: linear-gradient(to bottom, transparent, var(--gold), transparent);
    opacity: 0.4;
  }

  /* Buttons */
  .btn {
    display: inline-block;
    font-family: var(--font-display);
    font-size: 0.75rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    padding: 1rem 2rem;
    transition: all 0.3s;
  }

  .btn-primary {
    background: var(--crimson);
    color: var(--ivory);
    border: 1px solid var(--crimson);
  }

  .btn-primary:hover {
    background: var(--crimson-glow);
    border-color: var(--crimson-glow);
    box-shadow: 0 0 30px rgba(196, 30, 58, 0.3);
  }

  .btn-ghost {
    color: var(--fog);
    border: 1px solid var(--ash);
  }

  .btn-ghost:hover {
    color: var(--gold);
    border-color: var(--gold);
  }

  /* Shared section styles */
  .section-label {
    font-family: var(--font-display);
    font-size: 0.7rem;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    color: var(--crimson-glow);
    margin-bottom: 1rem;
  }

  .body {
    font-size: 1.15rem;
    line-height: 1.8;
    color: var(--fog);
    margin-top: 1.5rem;
  }

  .body.italic {
    font-style: italic;
    color: var(--mist);
    margin-top: 2rem;
    padding-left: 1.5rem;
    border-left: 2px solid var(--gold);
  }

  /* About */
  .about {
    position: relative;
    z-index: 1;
    padding: 8rem 3rem;
    max-width: 1100px;
    margin: 0 auto;
  }

  .about-grid {
    display: grid;
    grid-template-columns: 1.4fr 1fr;
    gap: 4rem;
    align-items: start;
  }

  .about h2 {
    font-size: clamp(1.8rem, 4vw, 2.8rem);
    line-height: 1.3;
  }

  .about-stats {
    display: flex;
    flex-direction: column;
    gap: 2.5rem;
    padding-top: 2rem;
  }

  .stat {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
    padding-bottom: 2rem;
    border-bottom: 1px solid var(--ash);
  }

  .stat:last-child {
    border-bottom: none;
  }

  .stat-value {
    font-family: var(--font-display);
    font-size: 2.5rem;
    font-weight: 700;
    color: var(--gold);
    letter-spacing: 0.05em;
  }

  .stat-label {
    font-size: 0.85rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--mist);
    font-family: var(--font-display);
  }

  /* Services */
  .services {
    position: relative;
    z-index: 1;
    padding: 6rem 3rem 8rem;
    max-width: 1100px;
    margin: 0 auto;
    border-top: 1px solid var(--ash);
  }

  .services h2 {
    font-size: clamp(1.8rem, 4vw, 2.8rem);
    line-height: 1.3;
    margin-bottom: 4rem;
  }

  .services-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2rem;
  }

  .service-card {
    position: relative;
    padding: 2.5rem 2rem;
    background: var(--charcoal);
    border: 1px solid var(--ash);
    transition: border-color 0.4s, transform 0.4s;
  }

  .service-card:hover {
    border-color: var(--gold);
    transform: translateY(-4px);
  }

  .service-num {
    font-family: var(--font-display);
    font-size: 0.7rem;
    letter-spacing: 0.2em;
    color: var(--crimson-glow);
    display: block;
    margin-bottom: 1.5rem;
  }

  .service-card h3 {
    font-size: 1.3rem;
    margin-bottom: 1rem;
  }

  .service-card p {
    font-size: 1.05rem;
    line-height: 1.7;
    color: var(--mist);
  }

  .card-line {
    position: absolute;
    bottom: 0;
    left: 2rem;
    right: 2rem;
    height: 2px;
    background: linear-gradient(90deg, var(--gold), transparent);
    opacity: 0;
    transition: opacity 0.4s;
  }

  .service-card:hover .card-line {
    opacity: 1;
  }

  /* Quote */
  .quote {
    position: relative;
    z-index: 1;
    padding: 6rem 3rem;
    text-align: center;
    background: linear-gradient(
      180deg,
      transparent,
      rgba(139, 0, 0, 0.05),
      transparent
    );
  }

  .quote blockquote p {
    font-size: clamp(1.2rem, 3vw, 1.6rem);
    font-style: italic;
    color: var(--cream);
    line-height: 1.8;
    max-width: 680px;
    margin: 0 auto 1.5rem;
  }

  .quote cite {
    font-family: var(--font-display);
    font-size: 0.75rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--mist);
    font-style: normal;
  }

  /* Contact */
  .contact {
    position: relative;
    z-index: 1;
    padding: 8rem 3rem;
    border-top: 1px solid var(--ash);
  }

  .contact-inner {
    max-width: 600px;
    margin: 0 auto;
    text-align: center;
  }

  .contact h2 {
    font-size: clamp(1.8rem, 4vw, 2.8rem);
    line-height: 1.3;
    margin-bottom: 0.5rem;
  }

  .contact .body {
    margin-bottom: 2.5rem;
  }

  /* Footer */
  .footer {
    position: relative;
    z-index: 1;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 2rem 3rem;
    border-top: 1px solid var(--ash);
    font-size: 0.85rem;
    color: var(--mist);
  }

  /* Responsive */
  @media (max-width: 768px) {
    .nav {
      padding: 1rem 1.5rem;
    }

    .nav nav {
      gap: 1.25rem;
    }

    .nav nav a {
      font-size: 0.65rem;
    }

    .about-grid {
      grid-template-columns: 1fr;
      gap: 2rem;
    }

    .about-stats {
      flex-direction: row;
      flex-wrap: wrap;
      gap: 1.5rem;
    }

    .stat {
      flex: 1 1 calc(50% - 1rem);
      padding-bottom: 1rem;
    }

    .services-grid {
      grid-template-columns: 1fr;
    }

    .about,
    .services,
    .quote,
    .contact {
      padding-left: 1.5rem;
      padding-right: 1.5rem;
    }

    .footer {
      flex-direction: column;
      gap: 0.75rem;
      text-align: center;
      padding: 1.5rem;
    }
  }
</style>
