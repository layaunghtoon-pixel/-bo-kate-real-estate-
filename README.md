<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BoKate Real Estate — Homes, Condos & Land</title>
  <style>
    :root {
      --teal: #0f766e;
      --teal-dark: #115e59;
      --teal-light: #ccfbf1;
      --bg: #f6f7f9;
      --surface: #ffffff;
      --text: #16181d;
      --muted: #5c6370;
      --border: #e2e6ec;
      --danger: #dc2626;
      --purple: #7c3aed;
      --blue: #2563eb;
      --radius: 14px;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      padding-bottom: 76px;
    }

    /* Header */
    header {
      position: sticky;
      top: 0;
      z-index: 20;
      background: rgba(255, 255, 255, 0.94);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 0 16px;
    }

    .nav {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 60px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 8px;
      font-weight: 800;
      font-size: 1.15rem;
      color: var(--teal);
      text-decoration: none;
    }

    .desktop-tabs {
      display: flex;
      gap: 8px;
    }

    .tab-btn {
      background: transparent;
      border: none;
      padding: 8px 14px;
      border-radius: 10px;
      font: inherit;
      font-size: 0.92rem;
      font-weight: 600;
      color: var(--muted);
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: all 0.2s;
    }

    .tab-btn.active {
      background: var(--teal-light);
      color: var(--teal-dark);
    }

    .badge {
      background: var(--teal);
      color: #fff;
      font-size: 0.72rem;
      padding: 1px 6px;
      border-radius: 999px;
      display: none;
    }

    .badge.show { display: inline-block; }

    /* Views */
    .view { display: none; padding-top: 20px; }
    .view.active { display: block; }

    .hero { margin-bottom: 18px; }
    .hero h1 { font-size: clamp(1.5rem, 3vw, 2.1rem); letter-spacing: -0.02em; }
    .hero p { color: var(--muted); font-size: 0.95rem; margin-top: 4px; }

    /* Search & Filter Card */
    .filter-card {
      background: var(--surface);
      padding: 14px;
      border-radius: var(--radius);
      border: 1px solid var(--border);
      box-shadow: 0 4px 16px rgba(15, 23, 42, 0.04);
      display: grid;
      gap: 12px;
      margin-bottom: 16px;
    }

    .search-box {
      position: relative;
      display: flex;
      align-items: center;
    }

    .search-box input {
      width: 100%;
      padding: 11px 38px 11px 38px;
      border: 1px solid var(--border);
      border-radius: 10px;
      font: inherit;
      font-size: 0.95rem;
      outline: none;
    }

    .search-box input:focus { border-color: var(--teal); }
    .search-icon {
      position: absolute;
      left: 12px;
      color: var(--muted);
      pointer-events: none;
    }

    .clear-btn {
      position: absolute;
      right: 10px;
      background: transparent;
      border: none;
      color: var(--muted);
      cursor: pointer;
      font-size: 1rem;
      display: none;
    }

    .segmented {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      background: #eef0f4;
      padding: 4px;
      border-radius: 10px;
      gap: 4px;
    }

    .seg-btn {
      border: none;
      background: transparent;
      padding: 8px;
      border-radius: 8px;
      font: inherit;
      font-size: 0.88rem;
      font-weight: 600;
      color: var(--muted);
      cursor: pointer;
      transition: all 0.2s;
    }

    .seg-btn.active {
      background: var(--surface);
      color: var(--text);
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.06);
    }

    .chips {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding-bottom: 4px;
      margin-bottom: 18px;
    }

    .chip {
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      padding: 7px 16px;
      border-radius: 999px;
      font: inherit;
      font-size: 0.88rem;
      font-weight: 500;
      cursor: pointer;
      white-space: nowrap;
      transition: all 0.2s;
    }

    .chip.active {
      background: var(--teal);
      color: #fff;
      border-color: var(--teal);
    }

    .section-head {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      margin-bottom: 14px;
    }

    .section-head h2 { font-size: 1.15rem; }
    .meta { color: var(--muted); font-size: 0.86rem; }

    /* Cards Grid */
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(305px, 1fr));
      gap: 18px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      box-shadow: 0 3px 10px rgba(15, 23, 42, 0.03);
      transition: transform 0.15s ease;
    }

    .card:hover { transform: translateY(-2px); }

    .media {
      position: relative;
      height: 190px;
      background: linear-gradient(135deg, var(--teal-light), #e2e8f0);
      overflow: hidden;
      cursor: pointer;
    }

    .media img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .media-badges {
      position: absolute;
      top: 10px;
      left: 10px;
      display: flex;
      gap: 6px;
    }

    .tag-mode {
      background: rgba(17, 94, 89, 0.92);
      color: #fff;
      font-size: 0.72rem;
      font-weight: 700;
      padding: 4px 9px;
      border-radius: 6px;
    }

    .tag-type {
      background: rgba(255, 255, 255, 0.92);
      color: var(--teal-dark);
      font-size: 0.72rem;
      font-weight: 600;
      padding: 4px 8px;
      border-radius: 6px;
    }

    .fav-btn {
      position: absolute;
      top: 10px;
      right: 10px;
      width: 34px;
      height: 34px;
      border-radius: 50%;
      border: none;
      background: rgba(255, 255, 255, 0.95);
      color: var(--teal-dark);
      font-size: 1.05rem;
      cursor: pointer;
      display: grid;
      place-items: center;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.12);
    }

    .fav-btn.saved { color: var(--danger); }

    .card-body {
      padding: 15px;
      display: flex;
      flex-direction: column;
      gap: 6px;
      flex: 1;
    }

    .card-title {
      font-size: 1.05rem;
      font-weight: 700;
      cursor: pointer;
    }

    .price {
      font-size: 1.15rem;
      font-weight: 800;
      color: var(--teal);
    }

    .card-actions {
      display: flex;
      gap: 8px;
      margin-top: auto;
      padding-top: 10px;
    }

    .btn {
      border: none;
      border-radius: 8px;
      padding: 9px 12px;
      font: inherit;
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }

    .btn-primary {
      background: var(--teal);
      color: #fff;
      flex: 1;
    }

    .btn-primary:hover { background: var(--teal-dark); }

    .btn-viber {
      background: rgba(124, 58, 237, 0.12);
      color: var(--purple);
    }

    .btn-call {
      background: rgba(204, 251, 241, 0.75);
      color: var(--teal-dark);
    }

    .btn-messenger {
      background: rgba(37, 99, 235, 0.12);
      color: var(--blue);
    }

    .empty-state {
      text-align: center;
      padding: 48px 20px;
      background: var(--surface);
      border: 1px dashed var(--border);
      border-radius: var(--radius);
      color: var(--muted);
    }

    /* Inquiries List */
    .inquiry-item {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px 16px;
      margin-bottom: 12px;
      display: grid;
      gap: 4px;
    }

    .inquiry-item strong { font-size: 1rem; }
    .inquiry-contact { color: var(--teal); font-weight: 600; font-size: 0.9rem; }
    .inquiry-date { color: #8c93a0; font-size: 0.78rem; }

    /* Modals */
    dialog {
      border: none;
      border-radius: 16px;
      padding: 0;
      max-width: 560px;
      width: calc(100% - 24px);
      max-height: 90vh;
      overflow-y: auto;
      box-shadow: 0 24px 48px rgba(0, 0, 0, 0.22);
      margin: auto;
    }

    dialog::backdrop {
      background: rgba(15, 23, 42, 0.55);
      backdrop-filter: blur(2px);
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 14px 18px;
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
      background: var(--surface);
      z-index: 5;
    }

    .close-btn {
      background: #f1f5f9;
      border: none;
      width: 32px;
      height: 32px;
      border-radius: 50%;
      cursor: pointer;
      font-size: 1rem;
    }

    .carousel {
      position: relative;
      height: 250px;
      background: linear-gradient(135deg, var(--teal-light), #e2e8f0);
    }

    .carousel img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .carousel-btn {
      position: absolute;
      top: 50%;
      transform: translateY(-50%);
      background: rgba(0, 0, 0, 0.45);
      color: #fff;
      border: none;
      width: 34px;
      height: 34px;
      border-radius: 50%;
      cursor: pointer;
      font-size: 1.1rem;
    }

    .carousel-btn.prev { left: 10px; }
    .carousel-btn.next { right: 10px; }

    .modal-content {
      padding: 18px;
      display: grid;
      gap: 14px;
    }

    .features-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
      font-size: 0.9rem;
    }

    .contact-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    form.inquiry-form {
      display: grid;
      gap: 12px;
    }

    form.inquiry-form input,
    form.inquiry-form textarea {
      width: 100%;
      padding: 11px 12px;
      border: 1px solid var(--border);
      border-radius: 10px;
      font: inherit;
    }

    /* Mobile Bottom Tab Bar */
    .bottom-nav {
      display: none;
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      background: rgba(255, 255, 255, 0.96);
      backdrop-filter: blur(10px);
      border-top: 1px solid var(--border);
      z-index: 25;
      padding: 6px 12px 10px;
      justify-content: space-around;
    }

    .bottom-nav .tab-btn {
      flex-direction: column;
      gap: 2px;
      font-size: 0.78rem;
      padding: 6px 16px;
    }

    @media (max-width: 680px) {
      .desktop-tabs { display: none; }
      .bottom-nav { display: flex; }
      .features-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <header>
    <div class="container nav">
      <a href="#" class="brand">🏛️ BoKate Real Estate</a>
      <nav class="desktop-tabs">
        <button class="tab-btn active" data-tab="explore">Explore</button>
        <button class="tab-btn" data-tab="saved">Saved <span class="badge" id="savedBadgeDesktop">0</span></button>
        <button class="tab-btn" data-tab="inquiries">Inquiries <span class="badge" id="inqBadgeDesktop">0</span></button>
      </nav>
    </div>
  </header>

  <main class="container">
    <!-- Explore View -->
    <section id="view-explore" class="view active">
      <div class="hero">
        <h1>Find Homes, Condos &amp; Land</h1>
        <p>Discover trusted listings with BoKate Real Estate.</p>
      </div>

      <div class="filter-card">
        <div class="search-box">
          <span class="search-icon">🔍</span>
          <input id="searchInput" type="search" placeholder="Search township or title (e.g. Bahan, Mandalay)" />
          <button id="clearSearch" class="clear-btn" aria-label="Clear search">✕</button>
        </div>
        <div class="segmented" id="modeFilter">
          <button class="seg-btn active" data-mode="Sale & Rent">Sale &amp; Rent</button>
          <button class="seg-btn" data-mode="For Sale">For Sale</button>
          <button class="seg-btn" data-mode="For Rent">For Rent</button>
        </div>
      </div>

      <div class="chips" id="typeChips">
        <button class="chip active" data-type="All">All</button>
        <button class="chip" data-type="Condo">Condo</button>
        <button class="chip" data-type="House">House</button>
        <button class="chip" data-type="Land">Land</button>
      </div>

      <div class="section-head">
        <h2>Featured Properties</h2>
        <span class="meta" id="resultCount"></span>
      </div>
      <div class="grid" id="exploreGrid"></div>
    </section>

    <!-- Saved View -->
    <section id="view-saved" class="view">
      <div class="section-head">
        <h2>Saved Listings</h2>
        <span class="meta" id="savedCount"></span>
      </div>
      <div class="grid" id="savedGrid"></div>
    </section>

    <!-- Inquiries View -->
    <section id="view-inquiries" class="view">
      <div class="section-head">
        <h2>Inquiries</h2>
        <span class="meta" id="inqCount"></span>
      </div>
      <div id="inquiriesList"></div>
    </section>
  </main>

  <!-- Mobile Bottom Navigation -->
  <nav class="bottom-nav">
    <button class="tab-btn active" data-tab="explore"><span>🔍</span><span>Explore</span></button>
    <button class="tab-btn" data-tab="saved"><span>❤️</span><span>Saved <span class="badge" id="savedBadgeMobile">0</span></span></button>
    <button class="tab-btn" data-tab="inquiries"><span>💬</span><span>Inquiries <span class="badge" id="inqBadgeMobile">0</span></span></button>
  </nav>

  <!-- Property Detail Modal -->
  <dialog id="detailModal">
    <div class="modal-header">
      <strong id="detailHeaderTitle">Details</strong>
      <button class="close-btn" onclick="document.getElementById('detailModal').close()">✕</button>
    </div>
    <div class="carousel">
      <img id="detailImg" src="" alt="Property photo" />
      <button class="carousel-btn prev" id="prevPhoto">‹</button>
      <button class="carousel-btn next" id="nextPhoto">›</button>
    </div>
    <div class="modal-content" id="detailContent"></div>
  </dialog>

  <!-- Inquiry Form Modal -->
  <dialog id="inquiryModal">
    <div class="modal-header">
      <strong>Send Inquiry</strong>
      <button class="close-btn" onclick="document.getElementById('inquiryModal').close()">✕</button>
    </div>
    <div class="modal-content">
      <div>
        <div style="font-size:0.8rem;color:var(--muted);text-transform:uppercase;font-weight:700;">BoKate Real Estate Inquiry</div>
        <strong id="inqPropTitle" style="font-size:1.05rem;"></strong>
        <div class="meta" id="inqPropSub"></div>
      </div>
      <form class="inquiry-form" id="inquiryForm">
        <input id="inqName" type="text" placeholder="Your name" required />
        <input id="inqPhone" type="tel" placeholder="Phone or email" required />
        <textarea id="inqMsg" rows="3" placeholder="Message about viewing or pricing"></textarea>
        <button class="btn btn-primary" type="submit" style="padding:12px;">Submit Inquiry</button>
      </form>
    </div>
  </dialog>

  <script>
    const properties = [
      {
        id: 1,
        title: "Modern 2BR Condo",
        township: "Bahan, Yangon",
        type: "Condo",
        mode: "For Rent",
        price: "25 Lakhs / mo",
        specs: "2 Beds · 2 Baths · 1,150 sqft",
        area: "1,150 sqft",
        description: "Spacious modern condominium located near main road, shopping malls, and international schools. Ready to move in with full furniture.",
        features: ["24/7 Security", "Backup Generator", "Car Parking", "Elevator", "Swimming Pool"],
        imageURLs: [
          "https://images.unsplash.com/photo-1522708323590-d24dbb6b0267?auto=format&fit=crop&w=1200&q=80",
          "https://images.unsplash.com/photo-1502672260266-1c1ef2d93688?auto=format&fit=crop&w=1200&q=80"
        ],
        agentPhone: "09123456789",
        viberNumber: "959123456789",
        messengerUsername: "bokate.realestate"
      },
      {
        id: 2,
        title: "Corner Residential Plot",
        township: "Chanmyathazi, Mandalay",
        type: "Land",
        mode: "For Sale",
        price: "8,500 Lakhs",
        specs: "60 x 80 ft · Freehold",
        area: "4,800 sqft",
        description: "Prime corner land plot in a quiet residential neighborhood with wide paved road access. Ideal for building a luxury family home.",
        features: ["Corner Lot", "Wide Road Access", "Clear Title", "Electricity Nearby"],
        imageURLs: [
          "https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&w=1200&q=80"
        ],
        agentPhone: "09987654321",
        viberNumber: "959987654321",
        messengerUsername: "bokate.realestate"
      },
      {
        id: 3,
        title: "Two-Storey Family House",
        township: "Mayangone, Yangon",
        type: "House",
        mode: "For Sale",
        price: "12,000 Lakhs",
        specs: "4 Beds · Garden · Parking",
        area: "3,200 sqft",
        description: "Well-maintained two-storey detached house featuring a private garden, modern kitchen, and parking space for up to 3 cars.",
        features: ["Private Garden", "3-Car Parking", "Master Bedrooms", "Fully Fenced"],
        imageURLs: [
          "https://images.unsplash.com/photo-1568605114967-8130f3a36994?auto=format&fit=crop&w=1200&q=80",
          "https://images.unsplash.com/photo-1600585154340-be6161a56a0c?auto=format&fit=crop&w=1200&q=80"
        ],
        agentPhone: "09456789123",
        viberNumber: "959456789123",
        messengerUsername: "bokate.realestate"
      },
      {
        id: 4,
        title: "Luxury River View Residence",
        township: "Hlaing, Yangon",
        type: "Condo",
        mode: "For Sale",
        price: "6,200 Lakhs",
        specs: "3 Beds · 3 Baths · 1,850 sqft",
        area: "1,850 sqft",
        description: "High-floor luxury residence offering panoramic river views, premium finishes, and full condominium facilities.",
        features: ["River View", "Gym & Pool", "24/7 Security", "Smart Door Lock"],
        imageURLs: [
          "https://images.unsplash.com/photo-1512917774080-9991f1c4c750?auto=format&fit=crop&w=1200&q=80"
        ],
        agentPhone: "09789123456",
        viberNumber: "959789123456",
        messengerUsername: "bokate.realestate"
      }
    ];

    let state = {
      search: "",
      type: "All",
      mode: "Sale & Rent",
      favorites: JSON.parse(localStorage.getItem("bokate_favorite_ids") || "[]"),
      inquiries: JSON.parse(localStorage.getItem("bokate_inquiries") || "[]"),
      activeProperty: null,
      photoIndex: 0
    };

    function saveState() {
      localStorage.setItem("bokate_favorite_ids", JSON.stringify(state.favorites));
      localStorage.setItem("bokate_inquiries", JSON.stringify(state.inquiries));
    }

    function updateBadges() {
      const fCount = state.favorites.length;
      const iCount = state.inquiries.length;
      ["savedBadgeDesktop", "savedBadgeMobile"].forEach(id => {
        const el = document.getElementById(id);
        el.textContent = fCount;
        el.classList.toggle("show", fCount > 0);
      });
      ["inqBadgeDesktop", "inqBadgeMobile"].forEach(id => {
        const el = document.getElementById(id);
        el.textContent = iCount;
        el.classList.toggle("show", iCount > 0);
      });
    }

    function toggleFavorite(id, e) {
      if (e) e.stopPropagation();
      if (state.favorites.includes(id)) {
        state.favorites = state.favorites.filter(x => x !== id);
      } else {
        state.favorites.push(id);
      }
      saveState();
      renderAll();
    }

    function createCardHTML(p) {
      const isFav = state.favorites.includes(p.id);
      const img = p.imageURLs[0] || "";
      return `
        <article class="card">
          <div class="media" onclick="openDetail(${p.id})">
            <img src="${img}" alt="${p.title}" loading="lazy" />
            <div class="media-badges">
              <span class="tag-mode">${p.mode}</span>
              <span class="tag-type">${p.type}</span>
            </div>
            <button class="fav-btn ${isFav ? "saved" : ""}" onclick="toggleFavorite(${p.id}, event)" aria-label="Save property">
              ${isFav ? "❤️" : "🤍"}
            </button>
          </div>
          <div class="card-body">
            <div class="card-title" onclick="openDetail(${p.id})">${p.title}</div>
            <div class="meta">📍 ${p.township}</div>
            <div class="price">${p.price}</div>
            <div class="meta">${p.specs}</div>
            <div class="card-actions">
              <button class="btn btn-primary" onclick="openInquiry(${p.id})">Inquire Now</button>
              <a class="btn btn-viber" href="viber://chat?number=${p.viberNumber}">Viber</a>
            </div>
          </div>
        </article>
      `;
    }

    function renderExplore() {
      const q = state.search.trim().toLowerCase();
      const filtered = properties.filter(p =>
        (!q || `${p.title} ${p.township}`.toLowerCase().includes(q)) &&
        (state.type === "All" || p.type === state.type) &&
        (state.mode === "Sale & Rent" || p.mode === state.mode)
      );
      document.getElementById("resultCount").textContent = `${filtered.length} listing(s)`;
      document.getElementById("exploreGrid").innerHTML = filtered.length
        ? filtered.map(createCardHTML).join("")
        : `<div class="empty-state" style="grid-column:1/-1;">No matching properties. Try adjusting your search or filters.</div>`;
    }

    function renderSaved() {
      const saved = properties.filter(p => state.favorites.includes(p.id));
      document.getElementById("savedCount").textContent = `${saved.length} saved`;
      document.getElementById("savedGrid").innerHTML = saved.length
        ? saved.map(createCardHTML).join("")
        : `<div class="empty-state" style="grid-column:1/-1;">No saved properties yet. Tap the heart icon on any listing to save it here.</div>`;
    }

    function renderInquiries() {
      document.getElementById("inqCount").textContent = `${state.inquiries.length} record(s)`;
      document.getElementById("inquiriesList").innerHTML = state.inquiries.length
        ? state.inquiries.map(r => `
            <div class="inquiry-item">
              <strong>${r.propertyTitle}</strong>
              <div class="inquiry-contact">${r.name} · ${r.phone}</div>
              ${r.message ? `<div class="meta">${r.message}</div>` : ""}
              <div class="inquiry-date">${new Date(r.date).toLocaleString()}</div>
            </div>
          `).join("")
        : `<div class="empty-state">No inquiries yet. Submitted property inquiries will appear here.</div>`;
    }

    function renderAll() {
      updateBadges();
      renderExplore();
      renderSaved();
      renderInquiries();
    }

    function openDetail(id) {
      const p = properties.find(x => x.id === id);
      if (!p) return;
      state.activeProperty = p;
      state.photoIndex = 0;
      document.getElementById("detailHeaderTitle").textContent = p.title;
      updateDetailPhoto();
      const hasMulti = p.imageURLs.length > 1;
      document.getElementById("prevPhoto").style.display = hasMulti ? "block" : "none";
      document.getElementById("nextPhoto").style.display = hasMulti ? "block" : "none";

      document.getElementById("detailContent").innerHTML = `
        <div style="display:flex;justify-content:space-between;align-items:center;">
          <span class="tag-type" style="background:var(--teal-light);">${p.mode} · ${p.type}</span>
          <span class="meta">${p.area}</span>
        </div>
        <h2 style="font-size:1.35rem;">${p.title}</h2>
        <div class="meta">📍 ${p.township}</div>
        <div class="price" style="font-size:1.45rem;">${p.price}</div>
        <hr style="border:none;border-top:1px solid var(--border);" />
        <div>
          <strong>Description</strong>
          <p class="meta" style="margin-top:4px;font-size:0.94rem;">${p.description}</p>
        </div>
        <hr style="border:none;border-top:1px solid var(--border);" />
        <div>
          <strong>Features &amp; Amenities</strong>
          <div class="features-grid" style="margin-top:8px;">
            ${p.features.map(f => `<div>✅ ${f}</div>`).join("")}
          </div>
        </div>
        <div class="contact-row" style="margin-top:6px;">
          <a class="btn btn-call" href="tel:${p.agentPhone}">📞 Call</a>
          <a class="btn btn-viber" href="viber://chat?number=${p.viberNumber}">Viber</a>
          <a class="btn btn-messenger" href="https://m.me/${p.messengerUsername}" target="_blank" rel="noopener">Messenger</a>
        </div>
        <button class="btn btn-primary" style="padding:12px;" onclick="document.getElementById('detailModal').close();openInquiry(${p.id});">Send Inquiry Form</button>
      `;
      document.getElementById("detailModal").showModal();
    }

    function updateDetailPhoto() {
      const p = state.activeProperty;
      if (!p || !p.imageURLs.length) return;
      document.getElementById("detailImg").src = p.imageURLs[state.photoIndex];
    }

    document.getElementById("prevPhoto").onclick = () => {
      const len = state.activeProperty.imageURLs.length;
      state.photoIndex = (state.photoIndex - 1 + len) % len;
      updateDetailPhoto();
    };
    document.getElementById("nextPhoto").onclick = () => {
      const len = state.activeProperty.imageURLs.length;
      state.photoIndex = (state.photoIndex + 1) % len;
      updateDetailPhoto();
    };

    function openInquiry(id) {
      const p = properties.find(x => x.id === id);
      if (!p) return;
      state.activeProperty = p;
      document.getElementById("inqPropTitle").textContent = p.title;
      document.getElementById("inqPropSub").textContent = `${p.township} · ${p.price}`;
      document.getElementById("inquiryModal").showModal();
    }

    document.getElementById("inquiryForm").addEventListener("submit", e => {
      e.preventDefault();
      const record = {
        propertyTitle: state.activeProperty.title,
        name: document.getElementById("inqName").value.trim(),
        phone: document.getElementById("inqPhone").value.trim(),
        message: document.getElementById("inqMsg").value.trim(),
        date: new Date().toISOString()
      };
      state.inquiries.unshift(record);
      saveState();
      renderAll();
      e.target.reset();
      document.getElementById("inquiryModal").close();
      alert("Thank you for contacting BoKate Real Estate. Your inquiry is saved under Inquiries.");
    });

    // Tab switching
    document.querySelectorAll(".tab-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        const target = btn.dataset.tab;
        document.querySelectorAll(".tab-btn").forEach(b => b.classList.toggle("active", b.dataset.tab === target));
        document.querySelectorAll(".view").forEach(v => v.classList.toggle("active", v.id === `view-${target}`));
        window.scrollTo({ top: 0, behavior: "smooth" });
      });
    });

    // Search & Filters
    const searchInput = document.getElementById("searchInput");
    const clearSearch = document.getElementById("clearSearch");
    searchInput.addEventListener("input", () => {
      state.search = searchInput.value;
      clearSearch.style.display = state.search ? "block" : "none";
      renderExplore();
    });
    clearSearch.addEventListener("click", () => {
      searchInput.value = "";
      state.search = "";
      clearSearch.style.display = "none";
      renderExplore();
    });

    document.querySelectorAll("#modeFilter .seg-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll("#modeFilter .seg-btn").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        state.mode = btn.dataset.mode;
        renderExplore();
      });
    });

    document.querySelectorAll("#typeChips .chip").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll("#typeChips .chip").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        state.type = btn.dataset.type;
        renderExplore();
      });
    });

    renderAll();
  </script>
</body>
</html>
