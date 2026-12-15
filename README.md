# Digitalage
indexhtml
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Mount Azimbo Lodge | Makhado, Limpopo</title>
    <meta name="description" content="Escape to Mount Azimbo Lodge in the Soutpansberg Mountains, 12 km north of Makhado (Louis Trichardt) off the N1. B&B rooms, self-catering cottages, campsite, swimming pools, braai lawns, and wedding venue." />
    <meta property="og:title" content="Mount Azimbo Lodge | Makhado, Limpopo" />
    <meta property="og:description" content="Mountain lodge, self-catering cottages, reopened campsite, swimming pools, and wedding venue off the N1 in Makhado, Limpopo." />
    <meta property="og:type" content="website" />
    <meta name="twitter:card" content="summary_large_image" />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />
    <style>
      :root {
        --bg: #f8f9f7; --surface: #ffffff; --surface-muted: #f2f4f1;
        --ink: #111815; --ink-2: #3f4d46; --ink-muted: #4b5852;
        --forest: #1b4332; --forest-hover: #143326; --forest-deep: #14241d;
        --amber: #b45309; --amber-hover: #92400e; --amber-light: #fcd34d;
        --border: rgba(0, 0, 0, 0.09); --border-strong: rgba(0, 0, 0, 0.15);
        --font-display: "Playfair Display", Georgia, serif;
        --font-sans: "Plus Jakarta Sans", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      }
      *, *::before, *::after { box-sizing: border-box; }
      html { font-family: var(--font-sans); scroll-behavior: smooth; -webkit-font-smoothing: antialiased; }
      body { margin: 0; background: var(--bg); color: var(--ink); line-height: 1.5; min-height: 100vh; display: flex; flex-direction: column; }
      h1, h2, h3, .font-display { font-family: var(--font-display); margin: 0; }
      p, ul { margin: 0; }
      ul { list-style: none; padding: 0; }
      button, input, select, textarea { font: inherit; color: inherit; }
      a { color: inherit; text-decoration: none; }
      .text-balance { text-wrap: balance; }
      .tabular-nums { font-variant-numeric: tabular-nums; }
      .hidden { display: none !important; }
      .container { width: 100%; max-width: 72rem; margin: 0 auto; padding: 0 1rem; }
      @media (min-width: 640px) { .container { padding: 0 1.5rem; } }
      button:focus-visible, a:focus-visible, input:focus-visible, select:focus-visible, textarea:focus-visible { outline: 2px solid var(--forest); outline-offset: 2px; }

      .btn { display: inline-flex; align-items: center; justify-content: center; gap: 0.5rem; padding: 0.75rem 1.25rem; border-radius: 0.5rem; font-size: 0.875rem; font-weight: 600; line-height: 1.25; border: 1px solid transparent; cursor: pointer; white-space: nowrap; flex-shrink: 0; transition: background-color 160ms ease, color 160ms ease; }
      .btn-lg { padding: 0.875rem 1.5rem; }
      .btn-sm { padding: 0.55rem 1rem; }
      .btn-forest { background: var(--forest); color: #fff; }
      .btn-forest:hover { background: var(--forest-hover); }
      .btn-amber { background: var(--amber); color: #fff; }
      .btn-amber:hover { background: var(--amber-hover); }
      .btn-outline { background: transparent; border-color: var(--border-strong); color: var(--ink); }
      .btn-outline:hover { background: rgba(0, 0, 0, 0.05); }
      .btn-ghost-dark { background: rgba(255, 255, 255, 0.12); color: #fff; }
      .btn-ghost-dark:hover { background: rgba(255, 255, 255, 0.22); }

      /* Header */
      .site-header { position: sticky; top: 0; z-index: 40; background: rgba(248, 249, 247, 0.95); backdrop-filter: blur(8px); border-bottom: 1px solid var(--border); }
      .header-inner { height: 4rem; display: flex; align-items: center; justify-content: space-between; gap: 2rem; }
      .brand-wordmark { background: none; border: none; padding: 0; font-family: var(--font-display); font-size: 1.2rem; font-weight: 700; letter-spacing: -0.01em; color: var(--ink); white-space: nowrap; flex-shrink: 0; cursor: pointer; }
      .brand-wordmark:hover { color: var(--forest); }
      .desktop-nav { display: none; align-items: center; gap: 1.75rem; }
      @media (min-width: 768px) { .desktop-nav { display: flex; } }
      .nav-link { background: none; border: none; border-bottom: 2px solid transparent; padding: 0.25rem 0; font-size: 0.875rem; font-weight: 500; color: var(--ink-2); white-space: nowrap; flex-shrink: 0; cursor: pointer; }
      .nav-link:hover { color: var(--ink); border-bottom-color: rgba(0, 0, 0, 0.22); }
      .nav-link.active { color: var(--ink); border-bottom-color: var(--forest); }
      .header-actions { display: flex; align-items: center; gap: 0.5rem; flex-shrink: 0; }
      .header-cta { display: none; }
      @media (min-width: 640px) { .header-cta { display: inline-flex; } }
      .mobile-menu-btn { display: inline-flex; align-items: center; justify-content: center; width: 2.75rem; height: 2.75rem; border: none; border-radius: 0.5rem; background: transparent; cursor: pointer; }
      .mobile-menu-btn:hover { background: rgba(0, 0, 0, 0.05); }
      @media (min-width: 768px) { .mobile-menu-btn { display: none; } }
      .mobile-drawer { background: var(--bg); border-top: 1px solid var(--border); padding: 1rem; }
      @media (min-width: 768px) { .mobile-drawer { display: none !important; } }
      .mobile-drawer-link { display: block; width: 100%; text-align: left; padding: 0.75rem; border: none; border-radius: 0.5rem; background: transparent; font-size: 1rem; font-weight: 500; cursor: pointer; }
      .mobile-drawer-link.active { background: rgba(27, 67, 50, 0.1); color: var(--forest); }

      /* Image Framing & Screenshot Crops */
      .img-frame { position: relative; overflow: hidden; background: #e5eae6; width: 100%; }
      .aspect-4-3 { aspect-ratio: 4 / 3; } .aspect-3-2 { aspect-ratio: 3 / 2; }
      .aspect-3-4 { aspect-ratio: 3 / 4; } .aspect-4-5 { aspect-ratio: 4 / 5; }
      .aspect-2-3 { aspect-ratio: 2 / 3; } .aspect-1-1 { aspect-ratio: 1 / 1; }
      .img-frame img { display: block; }
      .crop-none { width: 100%; height: 100%; object-fit: cover; }
      .crop-lapa-pool-4x3 { position: absolute; left: 0; top: -122.2%; width: 100%; height: auto; max-width: none; }
      .crop-lapa-pool-3x4 { position: absolute; left: 0; top: -31.7%; width: 100%; height: auto; max-width: none; }
      .crop-chalet-3x2 { position: absolute; left: 0; top: -113.2%; width: 100%; height: auto; max-width: none; }
      .crop-wedding-lawn-4x3 { position: absolute; left: 0; top: -96.3%; width: 100%; height: auto; max-width: none; }
      .crop-wedding-lawn-4x5 { position: absolute; left: 0; top: -37.2%; width: 100%; height: auto; max-width: none; }
      .img-fallback { display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; padding: 1.5rem; color: #fff; background: linear-gradient(135deg, #1b4332 0%, #2d4f40 100%); width: 100%; height: 100%; }

      .media-btn { display: block; width: 100%; text-align: left; padding: 0; background: var(--surface); border: 1px solid var(--border); border-radius: 0.75rem; overflow: hidden; cursor: pointer; }
      .media-btn:hover { border-color: rgba(0, 0, 0, 0.25); }
      .media-btn:hover .zoom-hint { text-decoration: underline; }
      .media-cap { padding: 0.85rem 1rem; border-top: 1px solid rgba(0, 0, 0, 0.06); }

      main { flex: 1; }
      .section-pad { padding: 3.5rem 0; }
      @media (min-width: 640px) { .section-pad { padding: 4.75rem 0; } }
      .section-white { background: var(--surface); border-top: 1px solid var(--border); border-bottom: 1px solid var(--border); }
      .section-dark { background: var(--forest-deep); color: #fff; }
      .hero-section { padding: 2.5rem 0 3rem; }
      @media (min-width: 640px) { .hero-section { padding: 3.5rem 0 4rem; } }

      .grid-hero, .grid-split, .grid-5-7, .grid-7-5, .grid-collage, .grid-2, .grid-3, .snapshot-strip, .footer-grid { display: grid; grid-template-columns: 1fr; gap: 1.5rem; }
      .grid-hero { gap: 2rem; align-items: center; }
      .grid-split, .grid-5-7, .grid-7-5 { gap: 2.5rem; align-items: start; }
      .grid-collage { gap: 1rem; }
      @media (min-width: 640px) {
        .grid-2 { grid-template-columns: repeat(2, 1fr); }
        .grid-3 { grid-template-columns: repeat(2, 1fr); }
        .snapshot-strip { grid-template-columns: repeat(2, 1fr); }
        .grid-collage { grid-template-columns: 7fr 5fr; }
      }
      @media (min-width: 768px) { .footer-grid { grid-template-columns: repeat(3, 1fr); gap: 2.5rem; } }
      @media (min-width: 1024px) {
        .grid-hero { grid-template-columns: 1fr 1fr; gap: 3rem; }
        .grid-split { grid-template-columns: 1fr 1fr; }
        .grid-5-7 { grid-template-columns: 5fr 7fr; }
        .grid-7-5 { grid-template-columns: 7fr 5fr; }
        .grid-3 { grid-template-columns: repeat(3, 1fr); }
        .snapshot-strip { grid-template-columns: repeat(4, 1fr); }
      }

      .kicker { font-size: 0.8125rem; font-weight: 600; color: var(--ink-2); }
      .kicker-amber { color: var(--amber); }
      .kicker-forest { color: var(--forest); }
      .hero-title { font-size: clamp(2.1rem, 4vw, 3.15rem); font-weight: 700; line-height: 1.12; letter-spacing: -0.015em; margin-top: 0.75rem; }
      .section-title { font-size: clamp(1.75rem, 3vw, 2.35rem); font-weight: 700; line-height: 1.18; }
      .lead-text { font-size: 1.05rem; color: var(--ink-2); line-height: 1.65; margin-top: 1.15rem; }
      .cta-row { display: flex; flex-wrap: wrap; gap: 0.85rem; margin-top: 1.5rem; }
      .snapshot-strip { margin-top: 2.5rem; padding-top: 2rem; border-top: 1px solid var(--border); }
      .snapshot-label { font-size: 0.75rem; font-weight: 500; color: var(--ink-muted); }
      .snapshot-val { font-size: 1.125rem; font-weight: 700; margin-top: 0.2rem; }
      .snapshot-sub { font-size: 0.75rem; color: var(--ink-muted); margin-top: 0.2rem; }

      .card { background: var(--surface); border: 1px solid var(--border); border-radius: 0.75rem; padding: 1.25rem; }
      .card-dark { background: rgba(255, 255, 255, 0.06); border: 1px solid rgba(255, 255, 255, 0.14); border-radius: 0.75rem; padding: 1.25rem; }
      .room-card { background: var(--surface); border: 1px solid var(--border); border-radius: 0.75rem; overflow: hidden; display: flex; flex-direction: column; }
      .room-body { padding: 1.5rem; flex: 1; display: flex; flex-direction: column; justify-content: space-between; gap: 1.25rem; }
      .room-foot { padding-top: 1rem; border-top: 1px solid var(--border); display: flex; align-items: center; justify-content: space-between; }
      .list-plain { display: flex; flex-direction: column; gap: 0.4rem; font-size: 0.875rem; color: var(--ink-2); margin-top: 0.85rem; }

      .filter-bar { display: inline-flex; flex-wrap: wrap; gap: 0.25rem; padding: 0.25rem; background: var(--surface-muted); border-radius: 0.5rem; }
      .filter-tab { border: none; background: transparent; padding: 0.5rem 0.75rem; border-radius: 0.375rem; font-size: 0.75rem; font-weight: 600; color: var(--ink-muted); cursor: pointer; white-space: nowrap; }
      .filter-tab.active { background: var(--surface); color: var(--ink); box-shadow: 0 1px 2px rgba(0, 0, 0, 0.08); }

      .menu-table-wrap { border: 1px solid var(--border); border-radius: 0.75rem; overflow: hidden; background: var(--bg); }
      .menu-table { width: 100%; border-collapse: collapse; text-align: left; }
      .menu-table th { background: var(--surface); border-bottom: 1px solid var(--border); padding: 0.75rem 1rem; font-size: 0.75rem; font-weight: 600; color: var(--ink-muted); }
      .menu-table td { padding: 0.75rem 1rem; border-bottom: 1px solid rgba(0, 0, 0, 0.06); font-size: 0.875rem; }
      .menu-table tr:last-child td { border-bottom: none; }
      .price-cell { text-align: right; font-weight: 700; color: var(--forest); white-space: nowrap; }

      .site-footer { background: var(--forest-deep); color: rgba(255, 255, 255, 0.88); border-top: 1px solid rgba(255, 255, 255, 0.1); }
      .footer-grid { padding-bottom: 2.5rem; border-bottom: 1px solid rgba(255, 255, 255, 0.12); }
      .footer-link-btn { background: none; border: none; padding: 0; color: rgba(255, 255, 255, 0.78); font-size: 0.875rem; cursor: pointer; text-align: left; }
      .footer-link-btn:hover { color: #fff; }

      .modal-backdrop { position: fixed; inset: 0; z-index: 50; display: flex; align-items: center; justify-content: center; padding: 1rem; overflow-y: auto; }
      .modal-booking { background: rgba(0, 0, 0, 0.6); backdrop-filter: blur(2px); }
      .modal-lightbox { background: rgba(0, 0, 0, 0.92); }
      .booking-dialog { width: 100%; max-width: 36rem; background: var(--surface); border-radius: 0.75rem; border: 1px solid var(--border); box-shadow: 0 24px 48px rgba(0, 0, 0, 0.24); overflow: hidden; margin: auto; }
      .booking-head { display: flex; align-items: center; justify-content: space-between; padding: 1rem 1.5rem; background: var(--forest-deep); color: #fff; }
      .icon-btn-dark { width: 2.5rem; height: 2.5rem; display: inline-flex; align-items: center; justify-content: center; border: none; border-radius: 0.5rem; background: rgba(255, 255, 255, 0.12); color: #fff; cursor: pointer; flex-shrink: 0; }
      .icon-btn-dark:hover { background: rgba(255, 255, 255, 0.24); }
      .form-field { width: 100%; padding: 0.6rem 0.85rem; border-radius: 0.5rem; border: 1px solid var(--border-strong); background: #fff; font-size: 0.875rem; }
      .form-label { display: block; font-size: 0.75rem; font-weight: 600; color: var(--ink-2); margin-bottom: 0.3rem; }
      .alert-error { font-size: 0.75rem; font-weight: 500; color: #b91c1c; background: #fef2f2; border: 1px solid #fecaca; padding: 0.55rem 0.75rem; border-radius: 0.5rem; }
      @media (prefers-reduced-motion: reduce) { html { scroll-behavior: auto; } * { transition-duration: 0.01ms !important; } }
    </style>
  </head>
  <body>
    <header class="site-header">
      <div class="container header-inner">
        <button type="button" class="brand-wordmark" data-nav-page="home">Mount Azimbo Lodge</button>
        <nav class="desktop-nav" aria-label="Primary navigation">
          <button type="button" class="nav-link active" data-nav-page="home">Lodge Overview</button>
          <button type="button" class="nav-link" data-nav-page="explore" data-nav-section="rooms">Rooms &amp; Rates</button>
          <button type="button" class="nav-link" data-nav-page="explore" data-nav-section="gallery">Gallery</button>
          <button type="button" class="nav-link" data-nav-page="explore" data-nav-section="activities">Activities &amp; Menu</button>
          <button type="button" class="nav-link" data-nav-page="home" data-nav-section="location">Location</button>
        </nav>
        <div class="header-actions">
          <button type="button" class="btn btn-forest btn-sm header-cta" data-open-booking="">Book Your Stay</button>
          <button type="button" id="mobile-menu-toggle" class="mobile-menu-btn" aria-expanded="false" aria-controls="mobile-drawer" aria-label="Open navigation menu">
            <svg id="icon-menu" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="4" y1="6" x2="20" y2="6"/><line x1="4" y1="12" x2="20" y2="12"/><line x1="4" y1="18" x2="20" y2="18"/></svg>
            <svg id="icon-close" class="hidden" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
          </button>
        </div>
      </div>
      <div id="mobile-drawer" class="mobile-drawer hidden">
        <button type="button" class="mobile-drawer-link active" data-nav-page="home">Lodge Overview</button>
        <button type="button" class="mobile-drawer-link" data-nav-page="explore" data-nav-section="rooms">Rooms, Campsite &amp; Rates</button>
        <button type="button" class="mobile-drawer-link" data-nav-page="explore" data-nav-section="gallery">Photo Gallery &amp; Reception</button>
        <button type="button" class="mobile-drawer-link" data-nav-page="explore" data-nav-section="activities">Fun Activities &amp; Kids Menu</button>
        <button type="button" class="mobile-drawer-link" data-nav-page="home" data-nav-section="location">Location &amp; Directions</button>
        <div style="padding-top:0.65rem"><button type="button" class="btn btn-forest" style="width:100%" data-open-booking="">Book Your Stay</button></div>
      </div>
    </header>

    <main>
      <!-- PAGE 1: LODGE OVERVIEW -->
      <div id="page-home">
        <section class="container hero-section">
          <div class="grid-hero">
            <div>
              <p class="kicker">Makhado (Louis Trichardt), Limpopo &middot; Off the N1 North &middot; 40-Hectare Farm</p>
              <h1 class="hero-title text-balance">Unwind Beneath the Soutpansberg Cliffs This December</h1>
              <p class="lead-text">Just 12 km north of Makhado along the N1, Mount Azimbo Lodge brings together comfortable mountain rooms, self-catering family cottages, two outdoor swimming pools, shaded braai lawns, and our newly reopened bush campsite.</p>
              <div class="cta-row">
                <button type="button" class="btn btn-forest btn-lg" data-nav-page="explore" data-nav-section="rooms">Explore Rooms, Gallery &amp; Activities &rarr;</button>
                <button type="button" class="btn btn-outline btn-lg" data-open-booking="double-bb">Book December Stay</button>
              </div>
            </div>
            <div>
              <button type="button" class="media-btn" data-open-lightbox="lapa-pool" aria-label="View larger photo: Thatched Reception and Main Pool">
                <div class="img-frame aspect-4-3"><img src="images/lapa-pool.png" alt="Mount Azimbo Lodge thatched reception lapa, swimming pool, and misty Soutpansberg Mountains" class="crop-lapa-pool-4x3" referrerpolicy="no-referrer" onerror="handleImageError(this,'Thatched Reception & Main Pool')" /></div>
                <div class="media-cap" style="display:flex;justify-content:space-between;align-items:center;gap:1rem">
                  <span style="font-size:.85rem;color:var(--ink-2)">Thatched reception lapa, swimming pool &amp; Soutpansberg ridge</span>
                  <span class="zoom-hint" style="font-size:.75rem;font-weight:600;color:var(--forest);white-space:nowrap">View Photo</span>
                </div>
              </button>
            </div>
          </div>

          <div class="snapshot-strip">
            <div><p class="snapshot-label">Rooms &amp; Cottages</p><p class="snapshot-val tabular-nums">From R600 &ndash; R1,500</p><p class="snapshot-sub">Single, Double B&amp;B &amp; Self-Catering</p></div>
            <div><p class="snapshot-label">Reopened Campsite</p><p class="snapshot-val tabular-nums" style="color:var(--amber)">R350 / tent / night</p><p class="snapshot-sub">Includes 2 guests, pools &amp; braai</p></div>
            <div><p class="snapshot-label">Reception Desk</p><p class="snapshot-val tabular-nums">24-Hour Front Desk</p><p class="snapshot-sub">Check-in 14:00 &middot; Check-out 10:00</p></div>
            <div><p class="snapshot-label">On-Site Facilities</p><p class="snapshot-val">2 Pools &middot; Braai &middot; Trails</p><p class="snapshot-sub">Restaurant, bar &amp; kids jumping castle</p></div>
          </div>
        </section>

        <section class="section-white section-pad">
          <div class="container">
            <div class="grid-5-7" style="align-items:center">
              <div class="grid-collage">
                <div style="display:flex;flex-direction:column;gap:1rem">
                  <button type="button" class="media-btn" data-open-lightbox="braai-gathering" aria-label="View larger photo: Sunday and December Lawn Braais">
                    <div class="img-frame aspect-4-3"><img src="images/braai-lawn.jpg" alt="Outdoor braai on the lawn at Mount Azimbo Lodge" class="crop-none" loading="lazy" referrerpolicy="no-referrer" onerror="handleImageError(this,'Sunday & December Lawn Braais')" /></div>
                  </button>
                  <button type="button" class="media-btn" data-open-lightbox="brick-chalet" aria-label="View larger photo: Mountain Brick Chalets">
                    <div class="img-frame aspect-3-2"><img src="images/brick-chalet.png" alt="Brick guest chalets and thatched rondavel with wooden veranda" class="crop-chalet-3x2" loading="lazy" referrerpolicy="no-referrer" onerror="handleImageError(this,'Mountain Brick Chalets')" /></div>
                  </button>
                </div>
                <button type="button" class="media-btn" data-open-lightbox="campsite-flyer" aria-label="View larger flyer: Reopened Mountain Campsite">
                  <div class="img-frame aspect-2-3"><img src="images/campsite-flyer.jpg" alt="Mount Azimbo Lodge Reopened Campsite flyer - R350 per tent per night for 2 people" class="crop-none" loading="lazy" referrerpolicy="no-referrer" onerror="handleImageError(this,'Reopened Mountain Campsite')" /></div>
                  <div class="media-cap zoom-hint" style="font-size:.75rem;font-weight:600;color:var(--forest)">Tap to read Campsite Flyer</div>
                </button>
              </div>
              <div>
                <p class="kicker kicker-amber">December Holiday Escapes &middot; Couples &amp; Families</p>
                <h2 class="section-title text-balance" style="margin-top:0.5rem">Make Time for Two&mdash;or Gather the Whole Family on the Lawn</h2>
                <p class="lead-text" style="font-size:1rem">Whether you are planning a quiet mountain weekend for two or an energetic December road trip through Limpopo, everything happens steps from your door. Swim in two outdoor pools, fire up a Sunday braai beside the timber deck, hike our 40-hectare grounds, or pitch a tent at our reopened bush campsite.</p>
                <ul style="margin-top:1.25rem;border-top:1px solid var(--border);padding-top:0.75rem;display:flex;flex-direction:column;gap:0.6rem;font-size:.875rem">
                  <li style="display:flex;justify-content:space-between;gap:1rem"><span>Reopened Campsite (BYO Tent)</span><strong class="tabular-nums">R350 / night (2 guests)</strong></li>
                  <li style="display:flex;justify-content:space-between;gap:1rem"><span>Kids Jumping Castle &amp; Menu</span><strong class="tabular-nums">Meals from R10 &ndash; R250</strong></li>
                  <li style="display:flex;justify-content:space-between;gap:1rem"><span>Double Room (Incl. Breakfast)</span><strong class="tabular-nums">From R920 / night</strong></li>
                </ul>
                <div class="cta-row">
                  <button type="button" class="btn btn-amber" data-open-booking="campsite-pitch">Reserve Campsite or Room</button>
                  <button type="button" class="btn btn-outline" data-nav-page="explore" data-nav-section="activities">See Activities &amp; Kids Menu</button>
                </div>
              </div>
            </div>
          </div>
        </section>

        <section class="container section-pad">
          <div class="grid-split">
            <div>
              <p class="kicker kicker-forest">Thatched Lapa Reception &middot; Events Up to 250&ndash;300 Guests</p>
              <h2 class="section-title text-balance" style="margin-top:0.5rem">24-Hour Reception &amp; Scenic Garden Wedding Venue</h2>
              <p class="lead-text" style="font-size:1rem">Arriving late off the N1 highway? Our thatched reception desk operates 24 hours a day with secure on-site parking, free Wi-Fi in public areas, a wooden-top bar, and an &agrave; la carte restaurant. For milestone celebrations, our garden lawn beside the pool transforms into an unforgettable outdoor ceremony and banquet venue.</p>
              <div class="grid-2" style="margin-top:1.5rem">
                <div class="card">
                  <h3 style="font-size:1.1rem;font-weight:700">Reception &amp; Guest Services</h3>
                  <ul class="list-plain">
                    <li>&middot; 24-hour front desk with English-speaking staff</li>
                    <li>&middot; Check-in from 14:00 &middot; Check-out by 10:00</li>
                    <li>&middot; Thatched reception lapa, restaurant &amp; bar</li>
                    <li>&middot; Free public Wi-Fi &amp; secure private parking</li>
                    <li>&middot; Daily housekeeping &amp; laundry service</li>
                  </ul>
                </div>
                <div class="card">
                  <h3 style="font-size:1.1rem;font-weight:700">Weddings &amp; Celebrations</h3>
                  <ul class="list-plain">
                    <li>&middot; Weddings &amp; Garden Receptions</li>
                    <li>&middot; Engagements &amp; Bridal Showers</li>
                    <li>&middot; Year-End Functions &amp; Anniversaries</li>
                    <li>&middot; Corporate Conferences &amp; Retreats</li>
                  </ul>
                  <button type="button" data-open-booking="wedding-event" style="margin-top:.85rem;background:none;border:none;padding:0;font-size:.875rem;font-weight:600;color:var(--forest);cursor:pointer">Request a venue quote &rarr;</button>
                </div>
              </div>
            </div>
            <div class="grid-2">
              <button type="button" class="media-btn" data-open-lightbox="wedding-arch" aria-label="View larger photo: Garden Ceremony Lawn">
                <div class="img-frame aspect-4-3"><img src="images/wedding-lawn.png" alt="Outdoor garden wedding ceremony arch beneath the Soutpansberg cliffs" class="crop-wedding-lawn-4x3" loading="lazy" referrerpolicy="no-referrer" onerror="handleImageError(this,'Garden Ceremony Lawn')" /></div>
                <div class="media-cap"><p style="font-size:.875rem;font-weight:600">Garden Ceremony Lawn</p><p style="font-size:.75rem;color:var(--ink-muted)">Poolside arch beneath mountain cliffs</p></div>
              </button>
              <button type="button" class="media-btn" data-open-lightbox="wedding-aerial-flyer" aria-label="View larger flyer: Aerial Grounds and Wedding Venue">
                <div class="img-frame aspect-2-3"><img src="images/wedding-aerial-flyer.jpg" alt="Aerial view of Mount Azimbo Lodge pools, jumping castle, cottages, and wedding setup" class="crop-none" loading="lazy" referrerpolicy="no-referrer" onerror="handleImageError(this,'Aerial Grounds & Decor')" /></div>
                <div class="media-cap"><p style="font-size:.875rem;font-weight:600">Aerial Grounds &amp; D&eacute;cor</p><p style="font-size:.75rem;color:var(--ink-muted)">Tap to view full wedding package flyer</p></div>
              </button>
            </div>
          </div>
        </section>

        <section id="location" class="section-dark section-pad">
          <div class="container">
            <div class="grid-split">
              <div>
                <p style="font-size:.75rem;font-weight:600;color:var(--amber-light)">Easy to Find &middot; Direct N1 Highway Access</p>
                <h2 class="section-title text-balance" style="color:#fff;margin-top:.5rem">12 km North of Makhado (Louis Trichardt) on the N1</h2>
                <p style="margin-top:1.15rem;color:rgba(255,255,255,.82);line-height:1.65">Located at <strong style="color:#fff">Farm Middelfontein, N1 Highway, 0920</strong>, Mount Azimbo Lodge is effortless to reach whether you are travelling from Polokwane and Gauteng, exploring Limpopo&rsquo;s Soutpansberg trails, or stopping over en route to Kruger National Park and Musina.</p>
                <div class="cta-row">
                  <a href="https://www.google.com/maps/search/?api=1&query=Mount+Azimbo+Lodge+Makhado+Limpopo" target="_blank" rel="noopener noreferrer" class="btn btn-amber">Open Google Maps Directions</a>
                  <a href="https://wa.me/27845804762" target="_blank" rel="noopener noreferrer" class="btn btn-ghost-dark">WhatsApp Reception</a>
                </div>
              </div>
              <div class="grid-2">
                <div class="card-dark">
                  <p style="font-size:.875rem;font-weight:600;color:var(--amber-light)">Direct Lodge Contact</p>
                  <div class="tabular-nums" style="margin-top:.85rem;display:flex;flex-direction:column;gap:.6rem;font-size:.875rem">
                    <a href="tel:+27845804762">Cell: +27 84 580 4762</a>
                    <a href="tel:+27150001025">Tel: +27 15 000 1025</a>
                    <a href="mailto:mountazimbo@gmail.com" style="word-break:break-all">mountazimbo@gmail.com</a>
                    <a href="https://www.facebook.com/search/top?q=Mount%20Azimbo%20Lodge" target="_blank" rel="noopener noreferrer" style="padding-top:.25rem;font-size:.75rem;font-weight:600;color:var(--amber-light);text-decoration:underline;text-underline-offset:4px">View Mount Azimbo Lodge on Facebook &rarr;</a>
                  </div>
                </div>
                <div class="card-dark">
                  <p style="font-size:.875rem;font-weight:600;color:var(--amber-light)">Nearby Landmarks</p>
                  <ul style="margin-top:.85rem;display:flex;flex-direction:column;gap:.5rem;font-size:.875rem;color:rgba(255,255,255,.82)">
                    <li>&middot; Hanglip Hiking Trail (Soutpansberg)</li>
                    <li>&middot; Louis Trichardt Golf Course</li>
                    <li>&middot; 200+ Bird Species on 40-Hectare Farm</li>
                    <li>&middot; Gateway to Kruger (Punda Maria Gate)</li>
                  </ul>
                </div>
              </div>
            </div>
          </div>
        </section>
      </div>

      <!-- PAGE 2: ROOMS, GALLERY, ACTIVITIES & KIDS MENU -->
      <div id="page-explore" class="hidden">
        <section class="container" style="padding:2.5rem 1rem 2rem;border-bottom:1px solid var(--border)">
          <button type="button" data-nav-page="home" style="background:none;border:none;padding:0;font-size:.875rem;font-weight:500;color:var(--forest);cursor:pointer;margin-bottom:1rem">&larr; Back to Lodge Overview</button>
          <div style="display:flex;flex-wrap:wrap;align-items:flex-end;justify-content:space-between;gap:1.5rem">
            <div>
              <p class="kicker">Mount Azimbo Lodge &middot; Makhado, Limpopo &middot; Check-in 14:00 / Check-out 10:00</p>
              <h1 class="hero-title text-balance">Rooms, Original Gallery &amp; Fun Activities</h1>
            </div>
            <div style="display:flex;flex-wrap:wrap;gap:0.5rem">
              <a href="#rooms" class="btn btn-outline btn-sm" style="background:#fff">Rooms &amp; Rates</a>
              <a href="#gallery" class="btn btn-outline btn-sm" style="background:#fff">Photo Gallery</a>
              <a href="#activities" class="btn btn-outline btn-sm" style="background:#fff">Activities</a>
              <a href="#kids-menu" class="btn btn-outline btn-sm" style="background:#fff">Kids Menu</a>
            </div>
          </div>
        </section>

        <section id="rooms" class="container section-pad">
          <div style="display:flex;flex-wrap:wrap;align-items:flex-end;justify-content:space-between;gap:1rem;margin-bottom:2rem">
            <div><h2 class="section-title">Accommodation &amp; December Rates</h2><p style="font-size:.95rem;color:var(--ink-muted);margin-top:.25rem">Transparent nightly rates for couples, families, solo travellers, and bush campers.</p></div>
            <p class="tabular-nums" style="font-size:.75rem;color:var(--ink-muted)">Single rooms also available from R600 (Room Only) &middot; R690 (B&amp;B)</p>
          </div>
          <div id="rooms-grid" class="grid-2" style="gap:1.5rem"></div>
        </section>

        <section id="gallery" class="section-white section-pad">
          <div class="container">
            <div style="display:flex;flex-wrap:wrap;align-items:flex-end;justify-content:space-between;gap:1.5rem;margin-bottom:2rem">
              <div><h2 class="section-title">Original Lodge, Rooms &amp; Reception Gallery</h2><p style="font-size:.95rem;color:var(--ink-muted);margin-top:.25rem">Real photographs and official flyers from Mount Azimbo Lodge. Tap any picture to inspect full size.</p></div>
              <div class="filter-bar" role="tablist" aria-label="Filter gallery by category">
                <button type="button" class="filter-tab active" data-gallery-filter="All">All</button>
                <button type="button" class="filter-tab" data-gallery-filter="Grounds & Pool">Grounds &amp; Pool</button>
                <button type="button" class="filter-tab" data-gallery-filter="Rooms & Cottages">Rooms &amp; Cottages</button>
                <button type="button" class="filter-tab" data-gallery-filter="Reception & Events">Reception &amp; Events</button>
                <button type="button" class="filter-tab" data-gallery-filter="Camping & Flyers">Camping &amp; Flyers</button>
              </div>
            </div>
            <div id="gallery-grid" class="grid-3"></div>
          </div>
        </section>

        <section id="activities" class="container section-pad">
          <div class="grid-5-7">
            <div style="display:flex;flex-direction:column;gap:1.25rem">
              <h2 class="section-title text-balance">Fun Activities Across 40 Hectares &amp; Beyond</h2>
              <p style="font-size:.95rem;color:var(--ink-2);line-height:1.65">Whether you are checking in for a family December holiday or passing through along the N1, fill your days with sunshine, braai smoke, mountain birdlife, and nearby Limpopo adventures.</p>
              <button type="button" class="media-btn" data-open-lightbox="pool-sunshine" aria-label="View larger photo: Sunlit Outdoor Swimming Pool">
                <div class="img-frame aspect-4-3"><img src="images/swimming-pool.jpg" alt="Guest relaxing in the outdoor swimming pool at Mount Azimbo Lodge" class="crop-none" loading="lazy" referrerpolicy="no-referrer" onerror="handleImageError(this,'Sunlit Outdoor Swimming Pool')" /></div>
                <div class="media-cap"><p style="font-size:.875rem;font-weight:600">Year-Round Poolside Relaxation</p><p style="font-size:.75rem;color:var(--ink-muted)">Two outdoor swimming pools open to lodge &amp; campsite guests</p></div>
              </button>
            </div>
            <div id="activities-grid" class="grid-2"></div>
          </div>
        </section>

        <section id="kids-menu" class="section-white section-pad" style="border-bottom:none">
          <div class="container">
            <div class="grid-7-5">
              <div style="display:flex;flex-direction:column;gap:1.5rem">
                <div>
                  <p class="kicker kicker-forest">Eat &middot; Play &middot; Relax &middot; On-Site Kitchen &amp; Bar</p>
                  <h2 class="section-title" style="margin-top:.4rem">Official Azimbo Kids Menu &amp; Family Dining</h2>
                  <p style="font-size:.95rem;color:var(--ink-2);margin-top:.5rem;line-height:1.65">Alongside our adult &agrave; la carte grill plates, burgers, steaks, pap &amp; veggies, and full English breakfasts, little guests enjoy their own dedicated menu right beside the pool and jumping castle.</p>
                </div>
                <div class="menu-table-wrap">
                  <table class="menu-table">
                    <thead><tr><th>Kids Menu Item</th><th style="text-align:right">Price (ZAR)</th></tr></thead>
                    <tbody id="kids-menu-body"></tbody>
                  </table>
                </div>
                <div style="display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:1rem">
                  <p style="font-size:.75rem;color:var(--ink-muted)">Special dietary requirements &amp; group catering available via our 24-hour reception.</p>
                  <button type="button" class="btn btn-amber" data-open-booking="self-catering-cottage">Plan a Family Trip</button>
                </div>
              </div>
              <button type="button" class="media-btn" data-open-lightbox="kids-menu-flyer" aria-label="View larger flyer: Original Azimbo Kids Menu Flyer">
                <div class="img-frame aspect-2-3"><img src="images/kids-menu-flyer.jpg" alt="Mount Azimbo Lodge Azimbo Kids Menu with prices from R10 to R250" class="crop-none" loading="lazy" referrerpolicy="no-referrer" onerror="handleImageError(this,'Azimbo Kids Menu')" /></div>
                <div class="media-cap" style="display:flex;align-items:center;justify-content:space-between"><span style="font-size:.875rem;font-weight:600">Original Azimbo Kids Menu Flyer</span><span class="zoom-hint" style="font-size:.75rem;font-weight:600;color:var(--forest)">Zoom</span></div>
              </button>
            </div>
          </div>
        </section>
      </div>
    </main>

    <footer class="site-footer">
      <div class="container" style="padding-top:3.5rem;padding-bottom:2.5rem">
        <div class="footer-grid">
          <div>
            <p class="font-display" style="font-size:1.25rem;font-weight:700;color:#fff">Mount Azimbo Lodge</p>
            <p style="margin-top:.75rem;font-size:.875rem;color:rgba(255,255,255,.75);line-height:1.65;max-width:22rem">Farm Middelfontein, N1 Highway (12 km North of Louis Trichardt / Makhado). Peaceful mountain rooms, self-catering cottages, reopened campsite, and wedding lawns in Limpopo.</p>
          </div>
          <div>
            <p style="font-size:.875rem;font-weight:600;color:#fff">Explore the Lodge</p>
            <ul style="margin-top:.75rem;display:flex;flex-direction:column;gap:.5rem">
              <li><button type="button" class="footer-link-btn" data-nav-page="home">Lodge Overview &amp; December Escapes</button></li>
              <li><button type="button" class="footer-link-btn" data-nav-page="explore" data-nav-section="rooms">Rooms, Cottages &amp; Campsite Rates</button></li>
              <li><button type="button" class="footer-link-btn" data-nav-page="explore" data-nav-section="gallery">Original Lodge &amp; Reception Gallery</button></li>
              <li><button type="button" class="footer-link-btn" data-nav-page="explore" data-nav-section="activities">Fun Activities &amp; Azimbo Kids Menu</button></li>
              <li><button type="button" class="footer-link-btn" style="color:var(--amber-light)" data-open-booking="">Request a December Booking</button></li>
            </ul>
          </div>
          <div>
            <p style="font-size:.875rem;font-weight:600;color:#fff">Direct Contact &amp; Directions</p>
            <ul class="tabular-nums" style="margin-top:.75rem;display:flex;flex-direction:column;gap:.5rem;font-size:.875rem;color:rgba(255,255,255,.78)">
              <li>Cell / WhatsApp: <a href="tel:+27845804762" style="color:#fff">+27 84 580 4762</a></li>
              <li>Tel: <a href="tel:+27150001025" style="color:#fff">+27 15 000 1025</a></li>
              <li>Email: <a href="mailto:mountazimbo@gmail.com" style="color:#fff">mountazimbo@gmail.com</a></li>
              <li style="padding-top:.25rem;display:flex;flex-wrap:wrap;gap:1rem">
                <a href="https://www.google.com/maps/search/?api=1&query=Mount+Azimbo+Lodge+Makhado+Limpopo" target="_blank" rel="noopener noreferrer" style="color:var(--amber-light);text-decoration:underline;text-underline-offset:4px">Open in Google Maps</a>
                <a href="https://www.facebook.com/search/top?q=Mount%20Azimbo%20Lodge" target="_blank" rel="noopener noreferrer" style="color:var(--amber-light);text-decoration:underline;text-underline-offset:4px">Facebook Page</a>
              </li>
            </ul>
          </div>
        </div>
        <div style="padding-top:1.5rem;display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:1rem;font-size:.75rem;color:rgba(255,255,255,.6)">
          <p>&copy; <span id="footer-year">2026</span> Mount Azimbo Lodge &middot; Makhado (Louis Trichardt), Limpopo</p>
          <p>24-Hour Front Desk &middot; Check-in 14:00 &middot; Check-out 10:00</p>
        </div>
      </div>
    </footer>

    <!-- Booking Inquiry Modal -->
    <div id="booking-modal" class="modal-backdrop modal-booking hidden" role="dialog" aria-modal="true" aria-labelledby="booking-modal-title">
      <div class="booking-dialog">
        <div class="booking-head">
          <div><h2 id="booking-modal-title" style="font-size:1.25rem;font-weight:700">Plan Your Stay at Mount Azimbo</h2><p style="font-size:.75rem;color:rgba(255,255,255,.75)">24-Hour Reception &middot; Makhado (Louis Trichardt), Limpopo</p></div>
          <button type="button" id="close-booking-btn" class="icon-btn-dark" aria-label="Close booking dialog">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
          </button>
        </div>
        <form id="booking-form" style="padding:1.5rem;display:flex;flex-direction:column;gap:1rem">
          <div>
            <label for="booking-option" class="form-label" style="font-size:.875rem">Accommodation or Event Package</label>
            <select id="booking-option" class="form-field">
              <option value="double-bb">Double / Twin Room (Incl. Breakfast) &mdash; R920/night</option>
              <option value="double-room-only">Double / Twin Room (Room Only) &mdash; R800/night</option>
              <option value="single-bb">Single Room (Incl. Breakfast) &mdash; R690/night</option>
              <option value="single-room-only">Single Room (Room Only) &mdash; R600/night</option>
              <option value="self-catering-cottage">Self-Catering Family Cottage &mdash; R1,500/night</option>
              <option value="campsite-pitch">Reopened Campsite Pitch (BYO Tent) &mdash; R350/night</option>
              <option value="wedding-event">Wedding / Year-End Function / Conference &mdash; Custom Quote</option>
            </select>
            <p id="booking-option-note" style="font-size:.75rem;color:var(--ink-muted);margin-top:.25rem">2 guests sharing</p>
          </div>
          <div class="grid-2" style="gap:.75rem">
            <div><label for="check-in" class="form-label">Check-in Date</label><input id="check-in" type="date" value="2026-12-18" class="form-field tabular-nums" /></div>
            <div><label for="check-out" class="form-label">Check-out Date</label><input id="check-out" type="date" value="2026-12-20" class="form-field tabular-nums" /></div>
          </div>
          <div class="grid-2" style="gap:.75rem">
            <div><label for="guests-count" class="form-label">Guests</label><input id="guests-count" type="number" min="1" max="300" value="2" class="form-field tabular-nums" /></div>
            <div><label for="units-count" class="form-label">Rooms / Tents</label><input id="units-count" type="number" min="1" max="25" value="1" class="form-field tabular-nums" /></div>
          </div>
          <div class="grid-2" style="gap:.75rem">
            <div><label for="guest-name" class="form-label">Full Name *</label><input id="guest-name" type="text" placeholder="Thabo Mokoena" class="form-field" /></div>
            <div><label for="guest-phone" class="form-label">Phone / WhatsApp *</label><input id="guest-phone" type="tel" placeholder="+27 82 000 0000" class="form-field tabular-nums" /></div>
          </div>
          <div><label for="guest-email" class="form-label">Email Address (optional)</label><input id="guest-email" type="email" placeholder="you@example.com" class="form-field" /></div>
          <div><label for="booking-notes" class="form-label">Special Requests or December Plans</label><textarea id="booking-notes" rows="2" placeholder="Late N1 arrival, family braai request, kids menu, or wedding inquiry..." class="form-field"></textarea></div>
          <p id="booking-error" class="alert-error hidden" role="alert"></p>
          <div style="padding-top:.75rem;border-top:1px solid var(--border);display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:1rem">
            <div class="tabular-nums"><p id="booking-est-label" style="font-size:.75rem;color:var(--ink-muted)">Estimated for 2 nights</p><p id="booking-est-total" style="font-size:1.15rem;font-weight:700">R1,840</p></div>
            <button type="submit" class="btn btn-amber">Continue to Send Inquiry</button>
          </div>
        </form>
        <div id="booking-confirmation" class="hidden" style="padding:1.5rem;display:flex;flex-direction:column;gap:1rem">
          <div style="padding:1rem;border-radius:.5rem;background:rgba(27,67,50,.08);border:1px solid rgba(27,67,50,.2)">
            <h3 style="font-size:1rem;font-weight:700">Inquiry Ready to Send to Reception</h3>
            <p style="font-size:.875rem;color:var(--ink-muted);margin-top:.25rem">Send your pre-filled reservation details directly to Mount Azimbo Lodge via WhatsApp or email for immediate confirmation.</p>
          </div>
          <div id="booking-summary-box" class="tabular-nums" style="padding:1rem;border-radius:.5rem;background:var(--bg);border:1px solid var(--border);font-size:.875rem;display:flex;flex-direction:column;gap:.35rem"></div>
          <div class="grid-2" style="gap:.75rem">
            <a id="booking-whatsapp-link" href="#" target="_blank" rel="noopener noreferrer" class="btn btn-forest">Send via WhatsApp</a>
            <a id="booking-email-link" href="#" class="btn btn-outline">Send via Email</a>
          </div>
          <div class="tabular-nums" style="padding-top:.75rem;border-top:1px solid var(--border);display:flex;flex-wrap:wrap;justify-content:space-between;gap:.5rem;font-size:.75rem;color:var(--ink-muted)">
            <span>Direct Reception: +27 84 580 4762 / +27 15 000 1025</span>
            <button type="button" id="edit-booking-btn" style="background:none;border:none;color:var(--forest);font-weight:600;cursor:pointer">Edit details</button>
          </div>
        </div>
      </div>
    </div>

    <!-- Full-Screen Lightbox -->
    <div id="lightbox-modal" class="modal-backdrop modal-lightbox hidden" role="dialog" aria-modal="true" aria-label="Image preview">
      <div style="width:100%;max-width:48rem;display:flex;flex-direction:column;align-items:center">
        <div style="width:100%;display:flex;align-items:center;justify-content:space-between;color:#fff;margin-bottom:.75rem">
          <div><p id="lightbox-meta" style="font-size:.75rem;color:rgba(255,255,255,.72)"></p><h3 id="lightbox-title" style="font-size:1.15rem;font-weight:700"></h3></div>
          <button type="button" id="lightbox-close" class="icon-btn-dark" aria-label="Close image preview"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg></button>
        </div>
        <div style="width:100%;display:flex;align-items:center;justify-content:center;gap:.75rem">
          <button type="button" id="lightbox-prev" class="icon-btn-dark" aria-label="Previous photo"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><polyline points="15 18 9 12 15 6"/></svg></button>
          <div id="lightbox-stage" style="width:100%;max-width:34rem;max-height:72vh;overflow:hidden;border-radius:.75rem"></div>
          <button type="button" id="lightbox-next" class="icon-btn-dark" aria-label="Next photo"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><polyline points="9 18 15 12 9 6"/></svg></button>
        </div>
        <p id="lightbox-caption" style="margin-top:.85rem;font-size:.875rem;color:rgba(255,255,255,.82);text-align:center;max-width:34rem"></p>
      </div>
    </div>

    <script>
      (function () {
        var PHOTOS = [
          { id: 'lapa-pool', src: 'images/lapa-pool.png', alt: 'Mount Azimbo Lodge thatched reception lapa, swimming pool, and misty Soutpansberg Mountains', title: 'Thatched Reception & Main Pool', caption: 'Our thatched lapa reception, timber viewing deck, and pool framed by the misty Soutpansberg cliffs.', category: 'Reception & Events', cardCrop: 'crop-lapa-pool-4x3', cardAspect: 'aspect-4-3', lightCrop: 'crop-lapa-pool-3x4', lightAspect: 'aspect-3-4' },
          { id: 'brick-chalet', src: 'images/brick-chalet.png', alt: 'Brick guest chalets and thatched rondavel with wooden veranda at Mount Azimbo Lodge', title: 'Mountain Brick Chalets & Veranda', caption: 'Private brick guest units and thatched rondavel with shaded timber decking overlooking the gardens.', category: 'Rooms & Cottages', cardCrop: 'crop-chalet-3x2', cardAspect: 'aspect-3-2', lightCrop: 'crop-chalet-3x2', lightAspect: 'aspect-3-2' },
          { id: 'wedding-arch', src: 'images/wedding-lawn.png', alt: 'Outdoor garden wedding ceremony arch with white and teal drapes beneath the Soutpansberg cliffs', title: 'Garden Wedding Ceremony Lawn', caption: 'Outdoor ceremony lawn beside the pool with uninterrupted Soutpansberg Mountain backdrops.', category: 'Reception & Events', cardCrop: 'crop-wedding-lawn-4x3', cardAspect: 'aspect-4-3', lightCrop: 'crop-wedding-lawn-4x5', lightAspect: 'aspect-4-5' },
          { id: 'braai-gathering', src: 'images/braai-lawn.jpg', alt: 'Outdoor braai on the lawn at Mount Azimbo Lodge with swimming pool deck behind', title: 'Sunday & December Lawn Braais', caption: 'Shaded garden braai lawns steps from the timber pool deck — ideal for families and weekend groups.', category: 'Grounds & Pool', cardCrop: 'crop-none', cardAspect: 'aspect-4-3', lightCrop: 'crop-none', lightAspect: 'aspect-4-3' },
          { id: 'pool-sunshine', src: 'images/swimming-pool.jpg', alt: 'Guest relaxing in the outdoor swimming pool at Mount Azimbo Lodge', title: 'Sunlit Outdoor Swimming Pool', caption: 'Two sparkling outdoor swimming pools surrounded by stone paving and lush Limpopo greenery.', category: 'Grounds & Pool', cardCrop: 'crop-none', cardAspect: 'aspect-4-3', lightCrop: 'crop-none', lightAspect: 'aspect-4-3' },
          { id: 'december-escape-collage', src: 'images/rooms-escape-collage.jpg', alt: 'Mount Azimbo Lodge collage showing double guest bedroom, restaurant plates, mountain bridge, and camping', title: 'Rooms, Dining & Couples Getaway', caption: 'Inside our mountain-view guest bedroom with towel swans, hearty restaurant plates, and hiking trails.', category: 'Rooms & Cottages', cardCrop: 'crop-none', cardAspect: 'aspect-4-3', lightCrop: 'crop-none', lightAspect: 'aspect-1-1' },
          { id: 'wedding-aerial-flyer', src: 'images/wedding-aerial-flyer.jpg', alt: 'Aerial view of Mount Azimbo Lodge pools, jumping castle, cottages, and wedding reception setup', title: 'Aerial Grounds & Wedding Venue', caption: 'Bird’s-eye view of both swimming pools, jumping castle, reception lapa, cottages, and banquet tables.', category: 'Reception & Events', cardCrop: 'crop-none', cardAspect: 'aspect-4-3', lightCrop: 'crop-none', lightAspect: 'aspect-2-3' },
          { id: 'campsite-flyer', src: 'images/campsite-flyer.jpg', alt: 'Mount Azimbo Lodge Reopened Campsite flyer — R350 per tent per night for 2 people', title: 'Reopened Mountain Campsite', caption: 'Bring your own tent for R350 per night (2 guests) with pool, braai, hot shower, and hiking access.', category: 'Camping & Flyers', cardCrop: 'crop-none', cardAspect: 'aspect-4-3', lightCrop: 'crop-none', lightAspect: 'aspect-2-3' },
          { id: 'kids-menu-flyer', src: 'images/kids-menu-flyer.jpg', alt: 'Mount Azimbo Lodge Azimbo Kids Menu with prices from R10 to R250', title: 'Azimbo Kids Menu', caption: 'Dedicated menu for little guests from R10 Snowpies and R25 Slushes to R250 sharing platters.', category: 'Camping & Flyers', cardCrop: 'crop-none', cardAspect: 'aspect-4-3', lightCrop: 'crop-none', lightAspect: 'aspect-2-3' }
        ];

        var ROOMS = [
          { id: 'double-bb', name: 'Double / Twin Room (Bed & Breakfast)', subtitle: 'Couples & Mountain Stopovers · Up to 2 Guests', rate: 'From R920 / night', unit: '2 Guests Sharing · Breakfast Included', photoId: 'december-escape-collage', items: ['En-suite bathroom with shower', 'Air-conditioning & private entrance', 'TV, work desk & mountain-view patio', 'Full English breakfast served daily'] },
          { id: 'double-room-only', name: 'Double / Twin Room (Room Only)', subtitle: 'Flexible Self-Planned Stays · Up to 2 Guests', rate: 'From R800 / night', unit: '2 Guests Sharing · Room Only', photoId: 'brick-chalet', items: ['Single occupancy from R600 (R690 with breakfast)', 'Air-conditioning, tea/coffee station & private veranda', 'Access to both swimming pools & braai lawns', 'On-site restaurant & bar open for à la carte orders'] },
          { id: 'self-catering-cottage', name: 'Self-Catering Family Cottage', subtitle: 'Families & December Holiday Groups · 2–5 Guests', rate: 'From R1,500 / night', unit: 'First 2 Guests (Up to 5 Max)', photoId: 'brick-chalet', items: ['Equipped kitchen with fridge, stove, microwave & kettle', 'Open-plan seating area & shady wooden deck', 'Ideal base for Hanglip Trail & Kruger trips', 'Additional guest per-person rate on inquiry'] },
          { id: 'campsite-pitch', name: 'Reopened Mountain Campsite', subtitle: 'Bring Your Own Tent · Life in the Bush · 2 Guests per Tent', rate: 'R350 / night', unit: 'Per Tent · 2 People Included', photoId: 'campsite-flyer', items: ['Full access to both outdoor swimming pools', 'Dedicated braai areas & clean hot showers', 'Direct access to on-farm mountain hiking trails', 'Safe 40-hectare gated grounds off the N1'] }
        ];

        var ACTIVITIES = [
          { setting: 'Year-Round · Garden Deck & Lapa', title: '01. Two Outdoor Swimming Pools', summary: 'Cool off under the Limpopo December sun across two sparkling pools.', detail: 'Sun terraces, paved pool decks, and shaded seating right beside the thatched reception bar.' },
          { setting: 'Day Visitors & Overnight Guests', title: '02. Shaded Lawn Braai & Restaurant', summary: 'Gather around open-fire braai stands or order fresh plates from our kitchen.', detail: 'Enjoy burgers, grilled steaks, pap & seasonal veg, ice-cold drinks, and the dedicated Kids Menu.' },
          { setting: '40-Hectare Soutpansberg Reserve', title: '03. Mountain Hiking & 200+ Bird Species', summary: 'Walk scenic bushveld trails where eagles nest along the mountain cliffs.', detail: 'Minutes from the famous Hanglip Hiking Trail and home to over 200 recorded bird species.' },
          { setting: 'Family-Friendly Grounds', title: '04. Jumping Castle & Kids Play Lawns', summary: 'Wide, fenced green lawns with a jumping castle so children can play safely.', detail: 'Paired with affordable kid favourites from R10 Snowpies and R25 Slushes up to sharing platters.' },
          { setting: 'R350 / Tent / Night (2 Guests)', title: '05. Reopened Bushveld Campsite', summary: 'Pitch your tent under the Soutpansberg sky with lodge comforts close by.', detail: 'Includes full access to swimming pools, braai stands, showers, and on-site trails.' },
          { setting: 'N1 North · Makhado Corridor', title: '06. Golf & Kruger National Park Gateway', summary: 'An effortless holiday stopover close to Louis Trichardt Golf Course and Kruger.', detail: 'Ideal base before heading north toward Musina, Zimbabwe, or Kruger’s northern Punda Maria gate.' }
        ];

        var KIDS_MENU = [
          { name: 'Snowpie', price: 10 }, { name: 'Popcorn', price: 15 }, { name: 'Slush', price: 25 },
          { name: 'Russian Hot Dog', price: 35 }, { name: 'Vienna and Cheese Hot Dog', price: 40 },
          { name: 'Russian and Polony Hot Dog', price: 45 }, { name: 'Chips', price: 50 },
          { name: 'Chicken Nuggets with Chips', price: 60 }, { name: 'Chicken Strips with Chips', price: 60 },
          { name: 'Kids Chicken Pizza', price: 70 }, { name: 'Burger', price: 70 },
          { name: 'Kids Platter', desc: '4 Samosa, 4 Spring Rolls, 4 Chicken Nuggets, 4 Buffalo Wings', price: 250 }
        ];

        var BOOKING_META = {
          'double-bb': { label: 'Double / Twin Room (Incl. Breakfast)', rate: 920, note: '2 guests sharing' },
          'double-room-only': { label: 'Double / Twin Room (Room Only)', rate: 800, note: '2 guests sharing' },
          'single-bb': { label: 'Single Room (Incl. Breakfast)', rate: 690, note: '1 guest' },
          'single-room-only': { label: 'Single Room (Room Only)', rate: 600, note: '1 guest' },
          'self-catering-cottage': { label: 'Self-Catering Family Cottage', rate: 1500, note: 'From R1,500 (2 guests, up to 5 max)' },
          'campsite-pitch': { label: 'Reopened Campsite Pitch (BYO Tent)', rate: 350, note: 'Per tent, 2 guests included' },
          'wedding-event': { label: 'Wedding / Year-End Function / Conference', rate: 0, note: 'Custom quote for up to 250–300 guests' }
        };

        window.handleImageError = function (imgEl, titleText) {
          if (!imgEl.parentElement) return;
          imgEl.parentElement.innerHTML = '<div class="img-fallback"><p style="font-family:var(--font-display);font-size:1rem;font-weight:700">' + titleText + '</p><p style="font-size:.75rem;opacity:.8;margin-top:.25rem">Mount Azimbo Lodge &middot; Makhado, Limpopo</p></div>';
        };

        function findPhoto(id) { return PHOTOS.find(function (p) { return p.id === id; }) || PHOTOS[0]; }

        document.getElementById('rooms-grid').innerHTML = ROOMS.map(function (r) {
          var p = findPhoto(r.photoId);
          return '<article class="room-card">' +
            '<button type="button" data-open-lightbox="' + p.id + '" style="border:none;padding:0;background:none;cursor:pointer;display:block;width:100%" aria-label="View photo for ' + r.name + '">' +
              '<div class="img-frame aspect-3-2"><img src="' + p.src + '" alt="' + p.alt + '" class="' + (p.cardAspect === 'aspect-3-2' ? p.cardCrop : 'crop-none') + '" loading="lazy" referrerpolicy="no-referrer" onerror="handleImageError(this,\'' + r.name.replace(/'/g, "\\'") + '\')" /></div>' +
            '</button>' +
            '<div class="room-body"><div>' +
              '<div style="display:flex;justify-content:space-between;align-items:flex-start;gap:1rem">' +
                '<div><p style="font-size:.75rem;font-weight:500;color:var(--ink-muted)">' + r.subtitle + '</p><h3 style="font-size:1.25rem;font-weight:700;margin-top:.25rem">' + r.name + '</h3></div>' +
                '<p class="tabular-nums" style="font-size:1.05rem;font-weight:700;color:var(--forest);white-space:nowrap">' + r.rate + '</p>' +
              '</div>' +
              '<p style="font-size:.75rem;color:var(--ink-muted);margin-top:.25rem">' + r.unit + '</p>' +
              '<ul class="list-plain">' + r.items.map(function (it) { return '<li>&middot; ' + it + '</li>'; }).join('') + '</ul>' +
            '</div><div class="room-foot">' +
              '<button type="button" class="btn btn-forest btn-sm" data-open-booking="' + r.id + '">Book This Stay</button>' +
              '<button type="button" data-open-lightbox="' + p.id + '" style="background:none;border:none;font-size:.75rem;font-weight:600;color:var(--ink-2);cursor:pointer">Enlarge photo</button>' +
            '</div></div></article>';
        }).join('');

        document.getElementById('activities-grid').innerHTML = ACTIVITIES.map(function (a) {
          return '<div class="card" style="display:flex;flex-direction:column;justify-content:space-between;gap:.75rem">' +
            '<div><p style="font-size:.75rem;font-weight:600;color:var(--amber)">' + a.setting + '</p><h3 style="font-size:1.1rem;font-weight:700;margin-top:.25rem">' + a.title + '</h3><p style="font-size:.875rem;color:var(--ink-2);margin-top:.5rem">' + a.summary +
