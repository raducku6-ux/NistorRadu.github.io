# NistorRadu.github.io[Uploading kinetoterapie_website.html…]()
<!DOCTYPE html>
<html lang="ro">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>KinetoAcademy — Cursuri de Kinetoterapie Online</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet" />
<style>
  :root {
    --cream: #F5F0E8;
    --dark: #1A1A14;
    --olive: #5C6B3A;
    --olive-light: #8A9E5C;
    --warm: #C4A882;
    --warm-light: #E8D5B7;
    --white: #FDFAF5;
    --text-muted: #6B6B5A;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--cream);
    color: var(--dark);
    font-family: 'DM Sans', sans-serif;
    font-weight: 300;
    overflow-x: hidden;
  }

  /* NAV */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    display: flex; align-items: center; justify-content: space-between;
    padding: 1.25rem 4rem;
    background: rgba(245,240,232,0.92);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(92,107,58,0.12);
  }
  .nav-logo {
    font-family: 'Playfair Display', serif;
    font-size: 1.25rem;
    color: var(--olive);
    letter-spacing: -0.01em;
  }
  .nav-logo span { color: var(--dark); }
  .nav-links { display: flex; gap: 2.5rem; list-style: none; }
  .nav-links a {
    font-size: 0.875rem; font-weight: 400; color: var(--text-muted);
    text-decoration: none; letter-spacing: 0.02em;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--olive); }
  .nav-cta {
    background: var(--olive); color: var(--white);
    padding: 0.6rem 1.5rem; border-radius: 2rem;
    font-size: 0.875rem; font-weight: 400;
    text-decoration: none; transition: background 0.2s;
  }
  .nav-cta:hover { background: var(--dark); }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: grid;
    grid-template-columns: 1fr 1fr;
    padding-top: 80px;
    overflow: hidden;
  }
  .hero-left {
    display: flex; flex-direction: column; justify-content: center;
    padding: 5rem 4rem 5rem 4rem;
  }
  .hero-eyebrow {
    font-size: 0.75rem; font-weight: 500; letter-spacing: 0.12em;
    color: var(--olive); text-transform: uppercase;
    margin-bottom: 1.5rem;
    display: flex; align-items: center; gap: 0.75rem;
  }
  .hero-eyebrow::before {
    content: '';
    width: 2rem; height: 1px;
    background: var(--olive);
    display: inline-block;
  }
  .hero-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2.5rem, 4vw, 3.75rem);
    line-height: 1.12;
    letter-spacing: -0.02em;
    color: var(--dark);
    margin-bottom: 1.5rem;
  }
  .hero-title em {
    font-style: italic;
    color: var(--olive);
  }
  .hero-desc {
    font-size: 1.0625rem; line-height: 1.75;
    color: var(--text-muted);
    max-width: 440px;
    margin-bottom: 2.5rem;
  }
  .hero-actions { display: flex; gap: 1rem; align-items: center; }
  .btn-primary {
    background: var(--dark); color: var(--white);
    padding: 0.875rem 2rem; border-radius: 2rem;
    font-size: 0.9375rem; font-weight: 400;
    text-decoration: none;
    transition: background 0.2s, transform 0.15s;
    display: inline-block;
  }
  .btn-primary:hover { background: var(--olive); transform: translateY(-1px); }
  .btn-secondary {
    color: var(--dark); font-size: 0.9375rem;
    text-decoration: none; font-weight: 400;
    display: flex; align-items: center; gap: 0.5rem;
    border-bottom: 1px solid rgba(26,26,20,0.3);
    padding-bottom: 1px;
    transition: color 0.2s;
  }
  .btn-secondary:hover { color: var(--olive); }

  .hero-right {
    position: relative;
    background: var(--olive);
    overflow: hidden;
    display: flex; align-items: center; justify-content: center;
  }
  .hero-visual {
    width: 100%; height: 100%;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    padding: 4rem 3rem;
    position: relative;
  }
  /* decorative circles */
  .circle-dec {
    position: absolute;
    border-radius: 50%;
    border: 1px solid rgba(255,255,255,0.12);
  }
  .c1 { width: 500px; height: 500px; top: -100px; right: -100px; }
  .c2 { width: 300px; height: 300px; bottom: -50px; left: -50px; }
  .c3 { width: 180px; height: 180px; top: 40%; left: 20%; }

  .stat-cards {
    position: relative; z-index: 2;
    display: grid; grid-template-columns: 1fr 1fr; gap: 1rem;
    width: 100%; max-width: 380px;
  }
  .stat-card {
    background: rgba(253,250,245,0.1);
    border: 1px solid rgba(253,250,245,0.2);
    border-radius: 1rem;
    padding: 1.25rem;
    backdrop-filter: blur(8px);
  }
  .stat-card.wide { grid-column: span 2; }
  .stat-num {
    font-family: 'Playfair Display', serif;
    font-size: 2.25rem; color: var(--white);
    line-height: 1; margin-bottom: 0.25rem;
  }
  .stat-label { font-size: 0.8125rem; color: rgba(253,250,245,0.65); }
  .stat-bar { height: 3px; background: rgba(255,255,255,0.15); border-radius: 2px; margin-top: 0.75rem; }
  .stat-fill { height: 100%; border-radius: 2px; background: var(--warm-light); }

  /* TRUST BAR */
  .trust-bar {
    background: var(--dark);
    padding: 1.25rem 4rem;
    display: flex; align-items: center; justify-content: center; gap: 4rem;
  }
  .trust-item {
    display: flex; align-items: center; gap: 0.75rem;
    color: rgba(253,250,245,0.6); font-size: 0.875rem;
  }
  .trust-dot {
    width: 6px; height: 6px; border-radius: 50%;
    background: var(--olive-light);
  }

  /* CURSURI */
  .section { padding: 6rem 4rem; }
  .section-header { margin-bottom: 3.5rem; }
  .section-tag {
    font-size: 0.75rem; font-weight: 500; letter-spacing: 0.12em;
    color: var(--olive); text-transform: uppercase;
    margin-bottom: 1rem; display: block;
  }
  .section-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(1.75rem, 3vw, 2.5rem);
    line-height: 1.2; letter-spacing: -0.02em;
  }
  .section-title em { font-style: italic; color: var(--olive); }

  .courses-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
  }
  .course-card {
    background: var(--white);
    border: 1px solid rgba(92,107,58,0.12);
    border-radius: 1.25rem;
    overflow: hidden;
    transition: transform 0.2s, box-shadow 0.2s;
    cursor: pointer;
  }
  .course-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 20px 60px rgba(26,26,20,0.1);
  }
  .course-card.featured {
    border-color: var(--olive);
    position: relative;
  }
  .featured-badge {
    position: absolute; top: 1rem; right: 1rem;
    background: var(--olive); color: var(--white);
    font-size: 0.6875rem; font-weight: 500;
    padding: 0.25rem 0.75rem; border-radius: 2rem;
    letter-spacing: 0.04em;
  }
  .course-thumb {
    height: 160px;
    display: flex; align-items: center; justify-content: center;
    font-size: 3rem; position: relative; overflow: hidden;
  }
  .course-thumb-1 { background: linear-gradient(135deg, #E8D5B7, #C4A882); }
  .course-thumb-2 { background: linear-gradient(135deg, #D4E5C0, #8A9E5C); }
  .course-thumb-3 { background: linear-gradient(135deg, #C0D4E5, #5C7A8A); }
  .course-thumb-icon {
    width: 56px; height: 56px;
    background: rgba(255,255,255,0.5);
    border-radius: 50%; display: flex; align-items: center; justify-content: center;
    font-size: 1.5rem;
  }
  .course-body { padding: 1.5rem; }
  .course-level {
    font-size: 0.6875rem; font-weight: 500; letter-spacing: 0.08em;
    text-transform: uppercase; color: var(--text-muted);
    margin-bottom: 0.5rem;
  }
  .course-name {
    font-family: 'Playfair Display', serif;
    font-size: 1.1875rem; line-height: 1.3;
    margin-bottom: 0.75rem;
  }
  .course-desc {
    font-size: 0.875rem; color: var(--text-muted);
    line-height: 1.65; margin-bottom: 1.25rem;
  }
  .course-meta {
    display: flex; justify-content: space-between; align-items: center;
    padding-top: 1rem; border-top: 1px solid rgba(92,107,58,0.1);
  }
  .course-price {
    font-family: 'Playfair Display', serif;
    font-size: 1.375rem; color: var(--dark);
  }
  .course-price .old {
    font-family: 'DM Sans', sans-serif;
    font-size: 0.875rem; color: var(--text-muted);
    text-decoration: line-through; margin-right: 0.5rem;
    font-style: normal;
  }
  .course-lessons {
    font-size: 0.8125rem; color: var(--text-muted);
  }
  .course-btn {
    width: 100%; margin-top: 1rem;
    background: var(--dark); color: var(--white);
    border: none; border-radius: 2rem;
    padding: 0.75rem; font-size: 0.9rem;
    font-family: 'DM Sans', sans-serif;
    cursor: pointer; transition: background 0.2s;
  }
  .course-btn:hover { background: var(--olive); }
  .course-btn.outline {
    background: transparent; color: var(--dark);
    border: 1px solid rgba(26,26,20,0.2);
  }
  .course-btn.outline:hover { background: var(--dark); color: var(--white); }

  /* DE CE NOI */
  .why-section {
    background: var(--dark);
    padding: 6rem 4rem;
    color: var(--white);
  }
  .why-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 4rem;
    align-items: center;
  }
  .why-left .section-title { color: var(--white); }
  .why-left .section-title em { color: var(--olive-light); }
  .why-left p {
    color: rgba(253,250,245,0.65);
    font-size: 1rem; line-height: 1.75;
    margin-top: 1.25rem;
  }
  .why-items { display: flex; flex-direction: column; gap: 1.25rem; margin-top: 2.5rem; }
  .why-item {
    display: flex; gap: 1rem; align-items: flex-start;
    padding: 1.25rem;
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,255,255,0.08);
    border-radius: 0.875rem;
  }
  .why-icon {
    width: 40px; height: 40px; border-radius: 50%;
    background: rgba(138,158,92,0.2);
    display: flex; align-items: center; justify-content: center;
    font-size: 1rem; flex-shrink: 0;
  }
  .why-text strong { display: block; color: var(--white); font-weight: 500; margin-bottom: 0.25rem; }
  .why-text span { font-size: 0.875rem; color: rgba(253,250,245,0.5); }

  /* TESTIMONIALE */
  .testimonials { padding: 6rem 4rem; background: var(--warm-light); }
  .test-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.5rem; margin-top: 3rem; }
  .test-card {
    background: var(--white); border-radius: 1.25rem;
    padding: 1.75rem;
    border: 1px solid rgba(92,107,58,0.1);
  }
  .stars { color: var(--olive); font-size: 0.875rem; margin-bottom: 1rem; letter-spacing: 0.1em; }
  .test-text {
    font-family: 'Playfair Display', serif;
    font-size: 1rem; line-height: 1.65;
    font-style: italic; color: var(--dark);
    margin-bottom: 1.25rem;
  }
  .test-author { display: flex; align-items: center; gap: 0.75rem; }
  .test-avatar {
    width: 36px; height: 36px; border-radius: 50%;
    background: var(--olive); color: var(--white);
    display: flex; align-items: center; justify-content: center;
    font-size: 0.75rem; font-weight: 500;
  }
  .test-name { font-size: 0.875rem; font-weight: 500; }
  .test-role { font-size: 0.75rem; color: var(--text-muted); }

  /* CTA FINAL */
  .cta-section {
    padding: 6rem 4rem;
    text-align: center;
    position: relative; overflow: hidden;
  }
  .cta-bg {
    position: absolute; inset: 0;
    background: radial-gradient(ellipse at center, rgba(92,107,58,0.08) 0%, transparent 70%);
    pointer-events: none;
  }
  .cta-section .section-title { font-size: clamp(2rem, 3.5vw, 3rem); margin-bottom: 1rem; }
  .cta-section p { color: var(--text-muted); font-size: 1.0625rem; margin-bottom: 2rem; }
  .cta-pair { display: flex; gap: 1rem; justify-content: center; align-items: center; }

  /* FOOTER */
  footer {
    background: var(--dark); color: rgba(253,250,245,0.5);
    padding: 2rem 4rem;
    display: flex; justify-content: space-between; align-items: center;
    font-size: 0.875rem;
  }
  .footer-logo {
    font-family: 'Playfair Display', serif;
    color: var(--white); font-size: 1rem;
  }

  /* ANIMATIONS */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .fade-up { animation: fadeUp 0.7s ease forwards; }
  .fade-up-2 { animation: fadeUp 0.7s 0.15s ease forwards; opacity: 0; }
  .fade-up-3 { animation: fadeUp 0.7s 0.3s ease forwards; opacity: 0; }
  .fade-up-4 { animation: fadeUp 0.7s 0.45s ease forwards; opacity: 0; }

  /* MODAL */
  .modal-overlay {
    display: none; position: fixed; inset: 0; z-index: 200;
    background: rgba(26,26,20,0.6); backdrop-filter: blur(4px);
    align-items: center; justify-content: center;
  }
  .modal-overlay.open { display: flex; }
  .modal {
    background: var(--white); border-radius: 1.5rem;
    padding: 2.5rem; max-width: 480px; width: 90%;
    position: relative;
  }
  .modal-close {
    position: absolute; top: 1.25rem; right: 1.25rem;
    background: none; border: none; font-size: 1.25rem;
    cursor: pointer; color: var(--text-muted);
  }
  .modal h3 {
    font-family: 'Playfair Display', serif;
    font-size: 1.5rem; margin-bottom: 0.5rem;
  }
  .modal p { color: var(--text-muted); font-size: 0.9375rem; margin-bottom: 1.5rem; }
  .form-group { margin-bottom: 1rem; }
  .form-group label { display: block; font-size: 0.8125rem; font-weight: 500; margin-bottom: 0.375rem; }
  .form-group input {
    width: 100%; padding: 0.75rem 1rem;
    border: 1px solid rgba(92,107,58,0.25);
    border-radius: 0.625rem; font-size: 0.9375rem;
    font-family: 'DM Sans', sans-serif;
    background: var(--cream); outline: none;
    transition: border-color 0.2s;
  }
  .form-group input:focus { border-color: var(--olive); }
  .modal-submit {
    width: 100%; background: var(--olive); color: var(--white);
    border: none; border-radius: 2rem; padding: 0.875rem;
    font-size: 1rem; font-family: 'DM Sans', sans-serif;
    cursor: pointer; transition: background 0.2s;
  }
  .modal-submit:hover { background: var(--dark); }
  .success-msg {
    display: none; text-align: center; padding: 1rem 0;
  }
  .success-msg .check {
    width: 56px; height: 56px; border-radius: 50%;
    background: rgba(92,107,58,0.15); margin: 0 auto 1rem;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.5rem;
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-logo">Kineo<span>Academy</span></div>
  <ul class="nav-links">
    <li><a href="#cursuri">Cursuri</a></li>
    <li><a href="#despre">Despre</a></li>
    <li><a href="#testimoniale">Recenzii</a></li>
  </ul>
  <a href="#cursuri" class="nav-cta">Începe acum</a>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-left">
    <div class="hero-eyebrow fade-up">Educație în mișcare</div>
    <h1 class="hero-title fade-up-2">
      Recuperează-te <em>corect,</em><br>
      mișcă-te fără durere
    </h1>
    <p class="hero-desc fade-up-3">
      Cursuri de kinetoterapie create de un specialist — pentru cei cu dureri cronice, recuperare post-accidentare sau care vor să se miște mai bine în fiecare zi.
    </p>
    <div class="hero-actions fade-up-4">
      <a href="#cursuri" class="btn-primary">Vezi cursurile</a>
      <a href="#despre" class="btn-secondary">Despre instructor →</a>
    </div>
  </div>
  <div class="hero-right">
    <div class="hero-visual">
      <div class="circle-dec c1"></div>
      <div class="circle-dec c2"></div>
      <div class="circle-dec c3"></div>
      <div class="stat-cards">
        <div class="stat-card">
          <div class="stat-num">1.2K</div>
          <div class="stat-label">Studenți activi</div>
          <div class="stat-bar"><div class="stat-fill" style="width:78%"></div></div>
        </div>
        <div class="stat-card">
          <div class="stat-num">4.9</div>
          <div class="stat-label">Rating mediu</div>
          <div class="stat-bar"><div class="stat-fill" style="width:98%"></div></div>
        </div>
        <div class="stat-card wide">
          <div class="stat-num">3</div>
          <div class="stat-label">Cursuri specializate — coloana, genunchi, postura</div>
          <div class="stat-bar"><div class="stat-fill" style="width:100%"></div></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- TRUST BAR -->
<div class="trust-bar">
  <div class="trust-item"><div class="trust-dot"></div>Certificate de absolvire incluse</div>
  <div class="trust-item"><div class="trust-dot"></div>Acces pe viață la materiale</div>
  <div class="trust-item"><div class="trust-dot"></div>Garanție 30 de zile</div>
  <div class="trust-item"><div class="trust-dot"></div>Suport direct cu instructorul</div>
</div>

<!-- CURSURI -->
<section class="section" id="cursuri">
  <div class="section-header">
    <span class="section-tag">Cursurile noastre</span>
    <h2 class="section-title">Alege programul<br><em>potrivit pentru tine</em></h2>
  </div>
  <div class="courses-grid">

    <div class="course-card" onclick="openModal('30 de zile fără dureri de spate', '79€', 'Program complet pentru coloana vertebrală — 24 de lecții video + ghid PDF')">
      <div class="course-thumb course-thumb-1">
        <div class="course-thumb-icon">🦴</div>
      </div>
      <div class="course-body">
        <div class="course-level">Nivel începător</div>
        <div class="course-name">30 de zile fără dureri de spate</div>
        <p class="course-desc">Un program progresiv pentru coloana vertebrală — de la evaluare inițială la exerciții de stabilizare și prevenire pe termen lung.</p>
        <div class="course-meta">
          <div class="course-price"><span class="old">99€</span>79€</div>
          <div class="course-lessons">24 lecții · 6h</div>
        </div>
        <button class="course-btn outline">Înscrie-te acum</button>
      </div>
    </div>

    <div class="course-card featured" onclick="openModal('Recuperare genunchi & șold', '119€', 'Protocol de recuperare post-accidentare sau post-operator pentru genunchi și șold')">
      <div class="featured-badge">Cel mai popular</div>
      <div class="course-thumb course-thumb-2">
        <div class="course-thumb-icon">🦵</div>
      </div>
      <div class="course-body">
        <div class="course-level">Nivel intermediar</div>
        <div class="course-name">Recuperare genunchi & șold</div>
        <p class="course-desc">Protocol complet de recuperare post-accidentare. De la reducerea inflamației la reintegrarea în activitate sportivă sau zilnică.</p>
        <div class="course-meta">
          <div class="course-price"><span class="old">149€</span>119€</div>
          <div class="course-lessons">36 lecții · 9h</div>
        </div>
        <button class="course-btn">Înscrie-te acum</button>
      </div>
    </div>

    <div class="course-card" onclick="openModal('Postură & mobilitate funcțională', '59€', 'Corectarea posturii și îmbunătățirea mobilității pentru birou și viața de zi cu zi')">
      <div class="course-thumb course-thumb-3">
        <div class="course-thumb-icon">🧘</div>
      </div>
      <div class="course-body">
        <div class="course-level">Toate nivelurile</div>
        <div class="course-name">Postură & mobilitate funcțională</div>
        <p class="course-desc">Pentru cei care stau mult la birou sau în fața ecranelor. Corectăm postura, eliminăm tensiunile și redăm mobilitatea naturală.</p>
        <div class="course-meta">
          <div class="course-price"><span class="old">79€</span>59€</div>
          <div class="course-lessons">18 lecții · 4.5h</div>
        </div>
        <button class="course-btn outline">Înscrie-te acum</button>
      </div>
    </div>

  </div>
</section>

<!-- DE CE NOI -->
<section class="why-section" id="despre">
  <div class="why-grid">
    <div class="why-left">
      <span class="section-tag" style="color:var(--olive-light);">De ce KineoAcademy</span>
      <h2 class="section-title">Nu fitness.<br><em>Știință aplicată.</em></h2>
      <p>Cursurile sunt create de un kinetoterapeut licențiat, bazate pe protocoale validate clinic — nu pe rutine copiate de pe YouTube.</p>
    </div>
    <div class="why-items">
      <div class="why-item">
        <div class="why-icon">🎓</div>
        <div class="why-text">
          <strong>Instructor cu diplomă</strong>
          <span>Absolvent de kinetoterapie, cu experiență clinică reală — nu un influencer de fitness.</span>
        </div>
      </div>
      <div class="why-item">
        <div class="why-icon">📋</div>
        <div class="why-text">
          <strong>Programe personalizate</strong>
          <span>Fiecare curs include evaluare inițială și adaptare la nivelul tău de mobilitate.</span>
        </div>
      </div>
      <div class="why-item">
        <div class="why-icon">💬</div>
        <div class="why-text">
          <strong>Suport direct</strong>
          <span>Ai acces la instructor prin comunitate privată — întrebi, primești răspuns.</span>
        </div>
      </div>
      <div class="why-item">
        <div class="why-icon">♾️</div>
        <div class="why-text">
          <strong>Acces pe viață</strong>
          <span>Plătești o singură dată, revii oricând la materiale fără costuri suplimentare.</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- TESTIMONIALE -->
<section class="testimonials" id="testimoniale">
  <div class="section-header">
    <span class="section-tag">Recenzii</span>
    <h2 class="section-title">Ce spun <em>studenții noștri</em></h2>
  </div>
  <div class="test-grid">
    <div class="test-card">
      <div class="stars">★★★★★</div>
      <p class="test-text">„După 3 ani de dureri de spate și zeci de vizite la medic, programul acesta mi-a arătat că exercițiul corect face diferența. În 6 săptămâni, durerea a scăzut cu 80%."</p>
      <div class="test-author">
        <div class="test-avatar">AM</div>
        <div>
          <div class="test-name">Andreea M.</div>
          <div class="test-role">Profesoară, 38 ani</div>
        </div>
      </div>
    </div>
    <div class="test-card">
      <div class="stars">★★★★★</div>
      <p class="test-text">„Am cumpărat cursul de genunchi după operație. Fizioterapeutul meu de la clinică era surprins de progresul rapid. Recomand oricui trece printr-o recuperare."</p>
      <div class="test-author">
        <div class="test-avatar">CR</div>
        <div>
          <div class="test-name">Cristian R.</div>
          <div class="test-role">Fotbalist amator, 29 ani</div>
        </div>
      </div>
    </div>
    <div class="test-card">
      <div class="stars">★★★★★</div>
      <p class="test-text">„Stau 9 ore pe zi la birou și aveam dureri de gât și umeri constante. După cursul de postură, am înțeles în sfârșit de ce apăreau și cum să le rezolv."</p>
      <div class="test-author">
        <div class="test-avatar">IP</div>
        <div>
          <div class="test-name">Ioana P.</div>
          <div class="test-role">Developer, 31 ani</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CTA -->
<section class="cta-section">
  <div class="cta-bg"></div>
  <span class="section-tag">Începe azi</span>
  <h2 class="section-title">Prima ta zi<br><em>fără durere</em> începe acum</h2>
  <p>Garanție 30 de zile. Dacă nu ești mulțumit, îți returnăm banii — fără întrebări.</p>
  <div class="cta-pair">
    <a href="#cursuri" class="btn-primary">Vezi toate cursurile</a>
    <a href="#" class="btn-secondary" onclick="openModal('Consultație gratuită', '0€', 'Vorbește 15 minute cu instructorul înainte să te decizi')">Consultație gratuită →</a>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">KineoAcademy</div>
  <div>© 2025 KineoAcademy. Toate drepturile rezervate.</div>
  <div>contact@kineoacademy.ro</div>
</footer>

<!-- MODAL -->
<div class="modal-overlay" id="modal">
  <div class="modal">
    <button class="modal-close" onclick="closeModal()">✕</button>
    <div id="modal-content">
      <h3 id="modal-title">Înscrie-te</h3>
      <p id="modal-desc">Completează datele de mai jos pentru a accesa cursul.</p>
      <div class="form-group">
        <label>Nume complet</label>
        <input type="text" placeholder="Ex: Ana Ionescu" id="f-name" />
      </div>
      <div class="form-group">
        <label>Email</label>
        <input type="email" placeholder="email@exemplu.ro" id="f-email" />
      </div>
      <div class="form-group">
        <label>Telefon (opțional)</label>
        <input type="tel" placeholder="07xx xxx xxx" />
      </div>
      <button class="modal-submit" onclick="submitForm()">Finalizează înscrierea — <span id="modal-price">79€</span></button>
    </div>
    <div class="success-msg" id="success-msg">
      <div class="check">✓</div>
      <h3 style="font-family:'Playfair Display',serif; margin-bottom:0.5rem;">Felicitări!</h3>
      <p style="color:var(--text-muted); font-size:0.9375rem;">Vei primi un email cu detaliile de acces în câteva minute.</p>
    </div>
  </div>
</div>

<script>
function openModal(title, price, desc) {
  document.getElementById('modal-title').textContent = title;
  document.getElementById('modal-price').textContent = price;
  document.getElementById('modal-desc').textContent = desc;
  document.getElementById('modal').classList.add('open');
  document.getElementById('modal-content').style.display = 'block';
  document.getElementById('success-msg').style.display = 'none';
}
function closeModal() {
  document.getElementById('modal').classList.remove('open');
}
function submitForm() {
  const name = document.getElementById('f-name').value;
  const email = document.getElementById('f-email').value;
  if (!name || !email) { alert('Te rugăm completează numele și emailul.'); return; }
  document.getElementById('modal-content').style.display = 'none';
  document.getElementById('success-msg').style.display = 'block';
  setTimeout(closeModal, 3000);
}
document.getElementById('modal').addEventListener('click', function(e) {
  if (e.target === this) closeModal();
});
</script>
</body>
</html>
