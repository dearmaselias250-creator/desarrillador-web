<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Desarrollador Web — Páginas que venden</title>
  <meta name="description" content="Desarrollador web con +15 años, formado en Le Wagon. Presupuestos sin cargo. Diseño, e-commerce, SEO y más." />
  <style>
    :root{--bg:#0b0f16;--card:#0f1720;--muted:#9aa4b2;--accent1:#7c3aed;--accent2:#06b6d4;--glass:rgba(255,255,255,0.04)}
    *{box-sizing:border-box}
    html,body{height:100%}
    body{margin:0;font-family:Inter,system-ui,-apple-system,'Segoe UI',Roboto,Arial;background:linear-gradient(180deg,var(--bg),#071020);color:#e6eef6;-webkit-font-smoothing:antialiased}
    .container{max-width:1100px;margin:36px auto;padding:24px}

    header{display:flex;align-items:center;justify-content:space-between;gap:16px}
    .brand{display:flex;align-items:center;gap:14px}
    .logo{width:64px;height:64px;border-radius:14px;background:linear-gradient(135deg,var(--accent1),var(--accent2));display:flex;align-items:center;justify-content:center;font-weight:800;color:white;font-size:20px;box-shadow:0 8px 30px rgba(20,20,40,0.6)}
    h1{margin:0;font-size:26px}
    p.lead{margin:6px 0 0;color:var(--muted)}

    .hero{display:grid;grid-template-columns:1fr 360px;gap:20px;margin-top:24px}
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent); border:1px solid rgba(255,255,255,0.04); padding:20px;border-radius:14px;box-shadow:0 6px 30px rgba(2,6,23,0.6)}

    .services{display:flex;flex-wrap:wrap;gap:10px;margin-top:12px}
    .chip{padding:8px 12px;border-radius:999px;background:var(--glass);color:#cfeaf6;font-weight:700;font-size:13px}

    .stats{display:flex;gap:10px;margin-top:14px}
    .stat{background:rgba(255,255,255,0.02);padding:10px;border-radius:10px;text-align:center;min-width:100px}

    .portfolio{margin-top:28px}
    .works{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
    .work-item{border-radius:12px;overflow:hidden;background:linear-gradient(180deg,rgba(255,255,255,0.02),transparent);transition:transform .35s ease,box-shadow .35s ease;cursor:default}
    .work-item:hover{transform:translateY(-6px);box-shadow:0 14px 40px rgba(2,6,23,0.6)}
    .work-item img{width:100%;height:180px;object-fit:cover;display:block}
    .work-meta{padding:12px}
    .work-meta h4{margin:0 0 6px;color:#fff}
    .work-meta p{margin:0;color:var(--muted);font-size:13px}

    footer{margin-top:36px;text-align:center;color:var(--muted);font-size:13px}

    /* Floating controls */
    .floating-lang{position:fixed;right:18px;bottom:18px;z-index:120}
    .lang-btn{width:56px;height:56px;border-radius:50%;background:linear-gradient(135deg,var(--accent1),var(--accent2));display:flex;align-items:center;justify-content:center;color:white;font-weight:700;box-shadow:0 10px 30px rgba(0,0,0,0.6);cursor:pointer;border:none}
    .lang-list{position:relative;display:flex;flex-direction:column;align-items:center;gap:10px;margin-bottom:12px;transform-origin:bottom right}
    .flag-btn{width:46px;height:46px;border-radius:50%;background:var(--glass);display:flex;align-items:center;justify-content:center;border:1px solid rgba(255,255,255,0.03);cursor:pointer;font-size:20px}

    .whatsapp-fab{position:fixed;left:18px;bottom:18px;z-index:120;background:#25d366;border-radius:999px;padding:14px 16px;color:white;font-weight:800;display:flex;align-items:center;gap:10px;text-decoration:none;box-shadow:0 10px 30px rgba(0,0,0,0.5)}
    .whatsapp-fab span{font-size:15px}

    /* Animations */
    .fade-up{opacity:0;transform:translateY(18px);transition:opacity .6s ease,transform .6s cubic-bezier(.2,.9,.3,1)}
    .in-view{opacity:1;transform:none}

    /* Responsive */
    @media (max-width:980px){.hero{grid-template-columns:1fr}.works{grid-template-columns:repeat(2,1fr)}}
    @media (max-width:560px){.works{grid-template-columns:1fr}.logo{width:52px;height:52px}}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">DW</div>
        <div>
          <h1 id="title">Desarrollador Web — Páginas que Venden</h1>
          <p class="lead" id="subtitle">Presupuestos sin cargo • +15 años • Formado en Le Wagon</p>
        </div>
      </div>
      <nav>
        <button class="chip" id="nav-trabajos">Trabajos</button>
      </nav>
    </header>

    <section class="hero">
      <div>
        <div class="card fade-up" data-anim>
          <h2 id="heroHeading">Hola — Soy desarrollador web</h2>
          <p id="heroText">Diseño y construyo páginas y tiendas online que convierten clientes. Estrategia, diseño y desarrollo, todo en uno.</p>

          <div class="services">
            <div class="chip">Diseño & UX</div>
            <div class="chip">E‑commerce</div>
            <div class="chip">SEO técnico</div>
            <div class="chip">Integraciones (WhatsApp)</div>
            <div class="chip">Landing pages</div>
          </div>

          <div class="stats">
            <div class="stat"><div style="font-weight:800">+15</div><div style="font-size:12px;color:var(--muted)">Años</div></div>
            <div class="stat"><div style="font-weight:800">Le Wagon</div><div style="font-size:12px;color:var(--muted)">Formación</div></div>
            <div class="stat"><div style="font-weight:800">0 $</div><div style="font-size:12px;color:var(--muted)">Presupuestos</div></div>
          </div>

          <div style="margin-top:14px;display:flex;gap:10px;flex-wrap:wrap">
            <a id="cta-whats" class="chip" href="https://wa.me/541126886178" target="_blank">WhatsApp — Pedir presupuesto</a>
            <a class="chip" href="#trabajos" id="ver-trabajos">Ver trabajos</a>
          </div>
        </div>
      </div>

      <aside>
        <div class="card fade-up" data-anim style="display:flex;flex-direction:column;gap:12px;align-items:center">
          <!-- ilustracion persona con lentes y barba -->
          <img id="portrait" src="https://images.unsplash.com/photo-1527980965255-d3b416303d12?q=80&w=600&auto=format&fit=crop&ixlib=rb-4.0.3&s=6f9f6a0f7b8c8b6a1f2a" alt="Desarrollador con lentes y barba" style="width:220px;height:220px;object-fit:cover;border-radius:18px;border:4px solid rgba(255,255,255,0.03)" />
          <div style="text-align:center">
            <div style="font-weight:800" id="asideName">Desarrollador Web — Elias</div>
            <div style="color:var(--muted);font-size:13px" id="asideBio">+15 años • Formado en Le Wagon • Presupuestos sin cargo</div>
          </div>
        </div>

        <div class="card fade-up" data-anim style="margin-top:14px;text-align:center">
          <div style="font-weight:800" id="ofertaTitle">Oferta</div>
          <div style="color:var(--muted);margin-top:8px" id="ofertaText">Presupuestos sin cargo — propuesta con plan y tiempos.</div>
        </div>
      </aside>
    </section>

    <section id="trabajos" class="portfolio">
      <h2 id="worksTitle">Ejemplos de Trabajos Realizados</h2>
      <div class="works" id="worksGrid">

        <article class="work-item fade-up" data-anim>
          <img src="https://images.unsplash.com/photo-1517841905240-472988babdf9?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=6a3b" alt="Tienda de mascotas" />
          <div class="work-meta">
            <h4 class="work-title">Tienda de Mascotas</h4>
            <p class="work-desc">E‑commerce con catálogo, pagos y atención vía WhatsApp.</p>
          </div>
        </article>

        <article class="work-item fade-up" data-anim>
          <img src="https://images.unsplash.com/photo-1503676260728-1c00da094a0b?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=3f8b" alt="Colegio bilingüe" />
          <div class="work-meta">
            <h4 class="work-title">Colegio Bilingüe</h4>
            <p class="work-desc">Página informativa con galería y sistema de inscripción.</p>
          </div>
        </article>

        <article class="work-item fade-up" data-anim>
          <img src="https://images.unsplash.com/photo-1526256262350-7da7584cf5eb?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=9c7a" alt="Clínica dental" />
          <div class="work-meta">
            <h4 class="work-title">Clínica Dental</h4>
            <p class="work-desc">Turnos online, ficha de servicios y optimización local.</p>
          </div>
        </article>

        <article class="work-item fade-up" data-anim>
          <img src="https://images.unsplash.com/photo-1544025162-d76694265947?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=4e1a" alt="Restaurante" />
          <div class="work-meta">
            <h4 class="work-title">Restaurante</h4>
            <p class="work-desc">Carta interactiva, reservas y pedidos online.</p>
          </div>
        </article>

        <article class="work-item fade-up" data-anim>
          <img src="https://images.unsplash.com/photo-1521334884684-d80222895322?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=0c2f" alt="Tienda de ropa" />
          <div class="work-meta">
            <h4 class="work-title">Tienda de Ropa</h4>
            <p class="work-desc">E‑commerce visual, recomendador de talles y pasarelas integradas.</p>
          </div>
        </article>

      </div>
    </section>

    <footer>
      <div id="footerText">© Desarrollador Web — Presupuestos sin cargo • Formado en Le Wagon</div>
    </footer>
  </div>

  <!-- Floating WhatsApp -->
  <a class="whatsapp-fab" href="https://wa.me/541126886178" target="_blank" aria-label="Contactar por WhatsApp">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" style="filter:drop-shadow(0 2px 4px rgba(0,0,0,0.3))"><path d="M20.52 3.48A11.9 11.9 0 0012 0C5.373 0 .001 5.373.001 12c0 2.12.555 4.14 1.61 5.94L0 24l6.27-1.64A11.944 11.944 0 0012 24c6.627 0 12-5.373 12-12 0-3.2-1.21-6.17-3.48-8.52z" fill="#25D366"/><path d="M17.3 14.3c-.4-.2-2.34-1.15-2.7-1.29-.36-.13-.62-.2-.88.2-.26.38-1 1.29-1.22 1.55-.23.27-.45.3-.83.1-.37-.2-1.56-.57-3-1.86-1.11-1.03-1.85-2.3-2.07-2.68-.22-.37-.02-.57.16-.75.17-.17.37-.45.56-.67.18-.2.24-.34.37-.57.12-.22.06-.42-.03-.59-.08-.16-.88-2.12-1.21-2.9-.32-.78-.65-.67-.88-.68-.23-.01-.5-.01-.78-.01-.28 0-.58.08-.88.38-.3.29-1.14 1.12-1.14 2.72 0 1.6 1.17 3.14 1.33 3.36.16.22 2.29 3.5 5.55 4.78 3.26 1.29 3.26.86 3.85.81.59-.05 1.92-.78 2.19-1.53.27-.75.27-1.39.19-1.52-.09-.13-.33-.2-.73-.39z" fill="#fff"/></svg>
    <span>WhatsApp</span>
  </a>

  <!-- Floating Language -->
  <div class="floating-lang" aria-hidden="false">
    <div class="lang-list" id="langList" style="display:none"></div>
    <button class="lang-btn" id="langToggle" aria-label="Cambiar idioma">🌐</button>
  </div>

  <script>
    // Translations (tone adapted)
    const translations = {
      es: {
        title: 'Desarrollador Web — Páginas que Venden',
        subtitle: 'Presupuestos sin cargo • +15 años • Formado en Le Wagon',
        heroHeading: 'Hola — Soy desarrollador web',
        heroText: 'Diseño y construyo páginas y tiendas online que convierten clientes. Estrategia, diseño y desarrollo, todo en uno.',
        verTrabajos: 'Ver trabajos',
        ofertaTitle: 'Oferta',
        ofertaText: 'Presupuestos sin cargo — propuesta con plan y tiempos.',
        worksTitle: 'Ejemplos de Trabajos Realizados',
        whatsappCTA: 'WhatsApp — Pedir presupuesto',
        footer: '© Desarrollador Web — Presupuestos sin cargo • Formado en Le Wagon'
      },
      pt: {
        title: 'Desenvolvedor Web — Sites que Vendem',
        subtitle: 'Orçamentos sem custo • +15 anos • Formado em Le Wagon',
        heroHeading: 'Olá — Sou desenvolvedor web',
        heroText: 'Crio sites e lojas online que convertem visitantes em clientes. Design, estratégia e desenvolvimento integrados.',
        verTrabajos: 'Ver trabalhos',
        ofertaTitle: 'Oferta',
        ofertaText: 'Orçamentos gratuitos — proposta com plano e prazos.',
        worksTitle: 'Exemplos de Trabalhos Realizados',
        whatsappCTA: 'WhatsApp — Pedir orçamento',
        footer: '© Desenvolvedor Web — Orçamentos sem custo • Formado em Le Wagon'
      },
      en: {
        title: 'Web Developer — Sites that Sell',
        subtitle: 'Free quotes • 15+ years • Trained at Le Wagon',
        heroHeading: 'Hi — I’m a web developer',
        heroText: 'I design and build websites and online stores that turn visitors into customers. Strategy, design and development in one.',
        verTrabajos: 'See work',
        ofertaTitle: 'Offer',
        ofertaText: 'Free quotes — I deliver a proposal with plan and timelines.',
        worksTitle: 'Examples of Completed Work',
        whatsappCTA: 'WhatsApp — Request quote',
        footer: '© Web Developer — Free quotes • Trained at Le Wagon'
      },
      fr: {
        title: 'Développeur Web — Sites qui Vendent',
        subtitle: 'Devis gratuits • +15 ans • Formé à Le Wagon',
        heroHeading: 'Bonjour — Je suis développeur web',
        heroText: 'Je conçois et crée des sites et boutiques en ligne qui convertissent les visiteurs en clients. Stratégie, design et développement réunis.',
        verTrabajos: 'Voir les travaux',
        ofertaTitle: 'Offre',
        ofertaText: 'Devis gratuits — proposition avec plan et délais.',
        worksTitle: 'Exemples de Réalisations',
        whatsappCTA: 'WhatsApp — Demander un devis',
        footer: '© Développeur Web — Devis gratuits • Formé à Le Wagon'
      },
      de: {
        title: 'Webentwickler — Webseiten die verkaufen',
        subtitle: 'Kostenlose Angebote • 15+ Jahre • Ausbildung bei Le Wagon',
        heroHeading: 'Hallo — Ich bin Webentwickler',
        heroText: 'Ich entwerfe und erstelle Websites und Onlineshops, die Besucher in Kunden verwandeln. Strategie, Design und Entwicklung aus einer Hand.',
        verTrabajos: 'Projekte ansehen',
        ofertaTitle: 'Angebot',
        ofertaText: 'Kostenlose Angebote — Vorschlag mit Plan und Zeitrahmen.',
        worksTitle: 'Beispiele abgeschlossener Projekte',
        whatsappCTA: 'WhatsApp — Angebot anfragen',
        footer: '© Webentwickler — Kostenlose Angebote • Ausbildung bei Le Wagon'
      }
    };

    // Supported languages and flags
    const supported = [
      {code:'es', flag:'🇪🇸'},
      {code:'pt', flag:'🇧🇷'},
      {code:'de', flag:'🇩🇪'},
      {code:'fr', flag:'🇫🇷'},
      {code:'en', flag:'🇬🇧'}
    ];

    // Elements to translate
    const els = {
      title: document.getElementById('title'),
      subtitle: document.getElementById('subtitle'),
      heroHeading: document.getElementById('heroHeading'),
      heroText: document.getElementById('heroText'),
      verTrabajos: document.getElementById('ver-trabajos'),
      ofertaTitle: document.getElementById('ofertaTitle'),
      ofertaText: document.getElementById('ofertaText'),
      worksTitle: document.getElementById('worksTitle'),
      ctaWhats: document.getElementById('cta-whats'),
      footer: document.getElementById('footerText')
    };

    function applyLang(code){
      const t = translations[code] || translations['es'];
      els.title.textContent = t.title;
      els.subtitle.textContent = t.subtitle;
      els.heroHeading.textContent = t.heroHeading;
      els.heroText.textContent = t.heroText;
      els.verTrabajos.textContent = t.verTrabajos;
      els.ofertaTitle.textContent = t.ofertaTitle;
      els.ofertaText.textContent = t.ofertaText;
      els.worksTitle.textContent = t.worksTitle;
      els.ctaWhats.textContent = t.whatsappCTA;
      els.footer.textContent = t.footer;
      // set lang attribute on html
      document.documentElement.lang = code;
      // save choice
      localStorage.setItem('preferred_lang', code);
    }

    // Detect browser language
    function detectLanguage(){
      const saved = localStorage.getItem('preferred_lang');
      if(saved && translations[saved]) return saved;
      const nav = navigator.languages && navigator.languages.length ? navigator.languages[0] : navigator.language || 'es';
      const short = nav.split('-')[0];
      if(translations[short]) return short;
      return 'es';
    }

    // Build lang selector
    const langList = document.getElementById('langList');
    supported.forEach(s =>{
      const btn = document.createElement('button');
      btn.className = 'flag-btn';
      btn.innerText = s.flag;
      btn.title = s.code;
      btn.addEventListener('click', ()=>{ applyLang(s.code); toggleLangList(false); });
      langList.appendChild(btn);
    });

    const langToggle = document.getElementById('langToggle');
    function toggleLangList(show){
      if(show===undefined) show = langList.style.display === 'none';
      langList.style.display = show ? 'flex' : 'none';
      if(show){
        // animate
        Array.from(langList.children).forEach((c,i)=>{ c.style.transform = 'translateY(12px) scale(0.9)'; c.style.opacity=0; setTimeout(()=>{ c.style.transition='transform .28s cubic-bezier(.2,.9,.3,1),opacity .28s'; c.style.transform='translateY(0) scale(1)'; c.style.opacity=1 }, i*60) });
      }
    }
    langToggle.addEventListener('click', ()=> toggleLangList());

    // Initialize language
    const initial = detectLanguage();
    applyLang(initial);

    // Close selector on outside click
    document.addEventListener('click', (e)=>{
      const path = e.composedPath ? e.composedPath() : (e.path || []);
      if(!path.includes(langToggle) && !path.includes(langList)){
        langList.style.display = 'none';
      }
    });

    // Smooth scroll to trabajos
    document.getElementById('nav-trabajos').addEventListener('click', ()=> document.getElementById('trabajos').scrollIntoView({behavior:'smooth'}));

    // IntersectionObserver for animations
    const obs = new IntersectionObserver((entries)=>{
      entries.forEach(e=>{
        if(e.isIntersecting){ e.target.classList.add('in-view'); obs.unobserve(e.target); }
      });
    },{threshold:0.12});
    document.querySelectorAll('[data-anim]').forEach(el=>obs.observe(el));

    // small polite delay for hero intro
    window.addEventListener('load', ()=> setTimeout(()=>{
      document.querySelectorAll('.fade-up').forEach((el, i)=> setTimeout(()=> el.classList.add('in-view'), i*120));
    },120));

    // Ensure langList hidden initially
    langList.style.display = 'none';
  </script>
</body>
</html>
