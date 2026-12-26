```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Mohan Mobile - 5G Smartphones Online Store</title>
  <style>
    /* =====================================================================
       THEME VARIABLES & RESET (ZERO EXTERNAL DEPENDENCIES - OFFLINE READY)
       ===================================================================== */
    :root {
      --bg-color: #f1f5f9;
      --surface-color: #ffffff;
      --surface-alt: #f8fafc;
      --text-color: #0f172a;
      --text-muted: #64748b;
      --border-color: #e2e8f0;
      --accent-color: #2874f0;
      --accent-hover: #1d4ed8;
      --accent-text: #ffffff;
      --success-color: #16a34a;
      --warning-color: #f59e0b;
      --danger-color: #dc2626;
      --shadow-sm: 0 1px 3px rgba(15, 23, 42, 0.08);
      --shadow-md: 0 8px 24px rgba(15, 23, 42, 0.12);
      --radius-sm: 8px;
      --radius-md: 14px;
      --radius-lg: 20px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg-color);
      color: var(--text-color);
      line-height: 1.45;
      min-height: 100vh;
      overflow-x: hidden;
      padding-bottom: 84px;
      transition: background-color 0.25s ease, color 0.25s ease;
    }

    button, input, select, textarea {
      font-family: inherit;
      font-size: 14px;
    }

    /* =====================================================================
       TOP PROMO & NO-COD BANNER
       ===================================================================== */
    .top-banner {
      background: linear-gradient(90deg, #0f172a 0%, #1e293b 100%);
      color: #f8fafc;
      text-align: center;
      font-size: 11px;
      font-weight: 700;
      padding: 7px 12px;
      letter-spacing: 0.3px;
    }
    .top-banner span {
      color: #fbbf24;
    }

    /* =====================================================================
       STICKY HEADER & SEARCH BAR
       ===================================================================== */
    .header {
      position: sticky;
      top: 0;
      z-index: 40;
      background-color: var(--accent-color);
      color: var(--accent-text);
      padding: 10px 14px 12px;
      box-shadow: 0 3px 12px rgba(0, 0, 0, 0.15);
    }

    .header-inner {
      max-width: 1200px;
      margin: 0 auto;
    }

    .header-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 10px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .brand-icon {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      background: rgba(255, 255, 255, 0.2);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 18px;
      font-weight: 900;
    }

    .brand-title {
      font-size: 18px;
      font-weight: 800;
      line-height: 1.1;
      letter-spacing: -0.3px;
    }

    .brand-sub {
      font-size: 10px;
      opacity: 0.9;
      font-weight: 600;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .owner-only {
      display: none !important;
    }
    body.owner-unlocked .owner-only {
      display: inline-flex !important;
    }

    .icon-btn {
      background: rgba(255, 255, 255, 0.18);
      color: var(--accent-text);
      border: 1px solid rgba(255, 255, 255, 0.28);
      border-radius: 10px;
      padding: 7px 10px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 5px;
      position: relative;
      transition: transform 0.12s ease, background 0.15s ease;
    }

    .icon-btn:active {
      transform: scale(0.96);
    }

    @media (max-width: 480px) {
      .hide-sm {
        display: none;
      }
    }

    .cart-badge {
      background: #fbbf24;
      color: #0f172a;
      font-size: 10px;
      font-weight: 900;
      min-width: 18px;
      height: 18px;
      border-radius: 99px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 0 4px;
    }

    .search-row {
      display: flex;
      gap: 8px;
    }

    .search-input {
      flex: 1;
      border: none;
      border-radius: 10px;
      padding: 10px 14px;
      background: #ffffff;
      color: #0f172a;
      font-size: 14px;
      outline: none;
      box-shadow: inset 0 1px 2px rgba(0, 0, 0, 0.08);
    }

    .sort-select {
      border: none;
      border-radius: 10px;
      padding: 0 10px;
      background: #ffffff;
      color: #0f172a;
      font-size: 12px;
      font-weight: 700;
      outline: none;
      max-width: 126px;
    }

    /* =====================================================================
       ADMIN ACTIVE BAR
       ===================================================================== */
    .admin-banner {
      display: none;
      background: #fef3c7;
      color: #78350f;
      border-bottom: 2px solid #f59e0b;
      padding: 8px 14px;
      font-size: 12px;
      font-weight: 700;
    }
    .admin-banner.active {
      display: block;
    }
    .admin-banner-inner {
      max-width: 1200px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }
    .admin-mini-btn {
      background: #0f172a;
      color: #ffffff;
      border: none;
      border-radius: 8px;
      padding: 6px 10px;
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
    }
    .admin-mini-btn.warn {
      background: #b45309;
    }
    .admin-mini-btn.danger {
      background: #dc2626;
    }

    /* =====================================================================
       BRAND FILTER CHIPS & STATS
       ===================================================================== */
    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 12px 12px 24px;
    }

    .notice-card {
      background: var(--surface-color);
      border: 1px solid var(--border-color);
      border-left: 4px solid #ef4444;
      border-radius: var(--radius-md);
      padding: 10px 14px;
      margin-bottom: 12px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      box-shadow: var(--shadow-sm);
    }

    .notice-text {
      font-size: 12px;
      font-weight: 600;
    }
    .notice-text strong {
      color: #dc2626;
    }

    .wa-chip {
      background: #16a34a;
      color: #ffffff;
      text-decoration: none;
      font-size: 11px;
      font-weight: 700;
      padding: 6px 11px;
      border-radius: 99px;
      display: inline-flex;
      align-items: center;
      gap: 4px;
    }

    .chips-scroll {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding: 4px 2px 12px;
      scrollbar-width: none;
    }
    .chips-scroll::-webkit-scrollbar {
      display: none;
    }

    .chip {
      flex: 0 0 auto;
      background: var(--surface-color);
      color: var(--text-color);
      border: 1px solid var(--border-color);
      border-radius: 99px;
      padding: 7px 14px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .chip.active {
      background: var(--accent-color);
      color: var(--accent-text);
      border-color: var(--accent-color);
      box-shadow: 0 2px 8px rgba(37, 99, 235, 0.25);
    }

    .stats-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 12px;
      color: var(--text-muted);
      margin-bottom: 10px;
      padding: 0 2px;
      font-weight: 600;
    }

    /* =====================================================================
       PRODUCT GRID & CARDS
       ===================================================================== */
    .product-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
    }

    @media (min-width: 640px) {
      .product-grid {
        grid-template-columns: repeat(3, 1fr);
        gap: 14px;
      }
    }

    @media (min-width: 1024px) {
      .product-grid {
        grid-template-columns: repeat(4, 1fr);
        gap: 16px;
      }
    }

    .product-card {
      background: var(--surface-color);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-md);
      padding: 10px;
      display: flex;
      flex-direction: column;
      position: relative;
      box-shadow: var(--shadow-sm);
      transition: transform 0.18s ease, box-shadow 0.18s ease;
    }

    .product-card:hover {
      transform: translateY(-2px);
      box-shadow: var(--shadow-md);
    }

    .badge-off {
      position: absolute;
      top: 10px;
      left: 10px;
      z-index: 2;
      background: #16a34a;
      color: #ffffff;
      font-size: 10px;
      font-weight: 800;
      padding: 3px 7px;
      border-radius: 6px;
    }

    .badge-stock {
      position: absolute;
      top: 10px;
      right: 10px;
      z-index: 2;
      background: #dc2626;
      color: #ffffff;
      font-size: 9px;
      font-weight: 800;
      padding: 3px 6px;
      border-radius: 6px;
    }

    .phone-visual {
      width: 100%;
      height: 152px;
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 10px;
      overflow: hidden;
      position: relative;
    }

    .phone-visual img {
      width: 100%;
      height: 100%;
      object-fit: contain;
      padding: 6px;
      background: #ffffff;
    }

    .phone-visual svg {
      height: 138px;
      width: auto;
      filter: drop-shadow(0 8px 14px rgba(15, 23, 42, 0.25));
    }

    .product-brand {
      font-size: 10px;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.6px;
      color: var(--accent-color);
      margin-bottom: 2px;
    }

    .product-title {
      font-size: 13px;
      font-weight: 800;
      line-height: 1.25;
      margin-bottom: 4px;
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
      min-height: 32px;
    }

    .product-specs {
      font-size: 10.5px;
      color: var(--text-muted);
      margin-bottom: 8px;
      line-height: 1.3;
      flex: 1;
    }

    .price-row {
      display: flex;
      align-items: baseline;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 8px;
    }

    .price-now {
      font-size: 16px;
      font-weight: 900;
      color: var(--text-color);
    }

    .price-mrp {
      font-size: 11px;
      color: var(--text-muted);
      text-decoration: line-through;
    }

    .add-btn {
      width: 100%;
      background: var(--accent-color);
      color: var(--accent-text);
      border: none;
      border-radius: 10px;
      padding: 10px 8px;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
      transition: background 0.15s ease, transform 0.12s ease;
    }

    .add-btn:hover {
      background: var(--accent-hover);
    }

    .add-btn:active {
      transform: scale(0.97);
    }

    .add-btn:disabled {
      background: #94a3b8;
      cursor: not-allowed;
    }

    /* Admin inline editor inside card */
    .admin-card-box {
      margin-top: 8px;
      padding: 8px;
      background: #fffbeb;
      border: 1px dashed #f59e0b;
      border-radius: 10px;
      color: #0f172a;
      display: flex;
      flex-direction: column;
      gap: 5px;
    }
    .admin-card-box input, .admin-card-box select {
      width: 100%;
      padding: 5px 7px;
      font-size: 11px;
      border: 1px solid #d1d5db;
      border-radius: 6px;
      background: #ffffff;
      color: #0f172a;
    }
    .admin-row {
      display: flex;
      gap: 4px;
    }
    .btn-xs {
      flex: 1;
      border: none;
      border-radius: 6px;
      padding: 5px 6px;
      font-size: 10px;
      font-weight: 800;
      cursor: pointer;
      text-align: center;
    }

    /* =====================================================================
       EMPTY STATE
       ===================================================================== */
    .empty-state {
      grid-column: 1 / -1;
      text-align: center;
      background: var(--surface-color);
      border: 1px dashed var(--border-color);
      border-radius: var(--radius-md);
      padding: 36px 16px;
      color: var(--text-muted);
    }

    /* =====================================================================
       MODALS & DRAWERS
       ===================================================================== */
    .overlay {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.65);
      backdrop-filter: blur(2px);
      z-index: 60;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 12px;
    }

    .overlay.open {
      display: flex;
    }

    .overlay.drawer-mode {
      justify-content: flex-end;
      padding: 0;
    }

    .modal {
      background: var(--surface-color);
      color: var(--text-color);
      width: 100%;
      max-width: 480px;
      max-height: 92vh;
      border-radius: var(--radius-lg);
      overflow-y: auto;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.35);
      display: flex;
      flex-direction: column;
    }

    .drawer {
      background: var(--surface-color);
      color: var(--text-color);
      width: 100%;
      max-width: 420px;
      height: 100vh;
      display: flex;
      flex-direction: column;
      box-shadow: -10px 0 30px rgba(0, 0, 0, 0.3);
    }

    .modal-header {
      padding: 14px 16px;
      border-bottom: 1px solid var(--border-color);
      display: flex;
      align-items: center;
      justify-content: space-between;
      position: sticky;
      top: 0;
      background: var(--surface-color);
      z-index: 2;
    }

    .modal-title {
      font-size: 16px;
      font-weight: 800;
    }

    .close-btn {
      width: 32px;
      height: 32px;
      border-radius: 50%;
      border: 1px solid var(--border-color);
      background: var(--surface-alt);
      color: var(--text-color);
      font-size: 16px;
      font-weight: 700;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .modal-body {
      padding: 16px;
      flex: 1;
      overflow-y: auto;
    }

    .modal-footer {
      padding: 14px 16px;
      border-top: 1px solid var(--border-color);
      background: var(--surface-alt);
    }

    /* Cart items */
    .cart-item {
      display: flex;
      gap: 10px;
      padding: 10px;
      border: 1px solid var(--border-color);
      border-radius: 12px;
      margin-bottom: 10px;
      background: var(--surface-alt);
      align-items: center;
    }

    .cart-thumb {
      width: 52px;
      height: 62px;
      border-radius: 8px;
      background: #e2e8f0;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      flex-shrink: 0;
    }
    .cart-thumb img, .cart-thumb svg {
      height: 54px;
      width: auto;
      object-fit: contain;
    }

    .qty-controls {
      display: flex;
      align-items: center;
      gap: 8px;
      margin-top: 6px;
    }
    .qty-btn {
      width: 26px;
      height: 26px;
      border-radius: 7px;
      border: 1px solid var(--border-color);
      background: var(--surface-color);
      color: var(--text-color);
      font-weight: 800;
      cursor: pointer;
    }

    /* Checkout Form & QR Box */
    .form-group {
      margin-bottom: 11px;
    }
    .form-label {
      display: block;
      font-size: 12px;
      font-weight: 700;
      margin-bottom: 4px;
    }
    .form-input {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid var(--border-color);
      border-radius: 10px;
      background: var(--surface-alt);
      color: var(--text-color);
      outline: none;
    }
    .form-input:focus {
      border-color: var(--accent-color);
    }

    .qr-box {
      background: #f8fafc;
      color: #0f172a;
      border: 2px solid #cbd5e1;
      border-radius: 16px;
      padding: 14px;
      text-align: center;
      margin: 12px 0;
    }

    .qr-badge {
      display: inline-block;
      background: #dcfce7;
      color: #166534;
      font-size: 10px;
      font-weight: 800;
      padding: 3px 10px;
      border-radius: 99px;
      margin-bottom: 8px;
      text-transform: uppercase;
      letter-spacing: 0.4px;
    }

    .qr-img {
      width: 200px;
      height: 200px;
      object-fit: contain;
      background: #ffffff;
      border: 1px solid #e2e8f0;
      border-radius: 12px;
      padding: 6px;
      margin: 0 auto 8px;
      display: block;
    }

    .qr-fallback {
      background: #fef2f2;
      border: 1px solid #fecaca;
      color: #991b1b;
      border-radius: 10px;
      padding: 10px;
      font-size: 11.5px;
      margin-bottom: 8px;
      display: none;
    }

    .btn-block {
      width: 100%;
      border: none;
      border-radius: 12px;
      padding: 12px 14px;
      font-size: 13.5px;
      font-weight: 800;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      text-decoration: none;
      margin-bottom: 8px;
    }

    .btn-whatsapp {
      background: #16a34a;
      color: #ffffff;
    }
    .btn-upi {
      background: #4f46e5;
      color: #ffffff;
    }
    .btn-outline {
      background: #ffffff;
      color: #0f172a;
      border: 1px solid #cbd5e1;
    }

    /* Theme Grid */
    .theme-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
      margin-bottom: 14px;
    }
    .theme-card {
      border: 2px solid var(--border-color);
      border-radius: 12px;
      padding: 12px;
      cursor: pointer;
      text-align: center;
      font-size: 12px;
      font-weight: 800;
    }
    .color-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 8px 0;
      border-bottom: 1px solid var(--border-color);
      font-size: 13px;
      font-weight: 600;
    }

    /* Toast */
    .toast {
      position: fixed;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%) translateY(90px);
      background: #0f172a;
      color: #ffffff;
      padding: 10px 18px;
      border-radius: 99px;
      font-size: 12.5px;
      font-weight: 700;
      z-index: 90;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.3);
      transition: transform 0.25s ease;
      white-space: nowrap;
      max-width: 92vw;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    .toast.show {
      transform: translateX(-50%) translateY(0);
    }

    /* Floating Cart Bar (Mobile) */
    .floating-cart {
      position: fixed;
      bottom: 14px;
      left: 50%;
      transform: translateX(-50%);
      width: calc(100% - 24px);
      max-width: 480px;
      background: #0f172a;
      color: #ffffff;
      border-radius: 14px;
      padding: 10px 14px;
      display: none;
      align-items: center;
      justify-content: space-between;
      box-shadow: 0 10px 28px rgba(0, 0, 0, 0.35);
      z-index: 35;
      cursor: pointer;
    }
    .floating-cart.show {
      display: flex;
    }

    footer {
      text-align: center;
      font-size: 11.5px;
      color: var(--text-muted);
      padding: 20px 12px 10px;
      border-top: 1px solid var(--border-color);
      margin-top: 24px;
    }
  </style>
</head>
<body>

  <!-- Top Online Payment Only Banner -->
  <div class="top-banner">
    💳 <span>ONLINE PAYMENT ONLY</span> (NO CASH ON DELIVERY / NO COD) &nbsp;•&nbsp; Fast WhatsApp Order Confirmation
  </div>

  <!-- Sticky Header -->
  <header class="header">
    <div class="header-inner">
      <div class="header-top">
        <div class="brand" id="brandSecretTrigger" style="cursor:pointer; user-select:none;">
          <div class="brand-icon">📱</div>
          <div>
            <div class="brand-title" id="uiShopName">Mohan Mobile</div>
            <div class="brand-sub">WhatsApp: <span id="uiWhatsapp">+1 (973) 750-4491</span></div>
          </div>
        </div>
        <div class="header-actions">
          <button class="icon-btn owner-only" onclick="openModal('themeModal')" title="Change Theme">🎨 <span class="hide-sm">Theme</span></button>
          <button class="icon-btn owner-only" onclick="toggleAdminAuth()" title="Admin Mode">⚙️ <span class="hide-sm">Admin</span></button>
          <button class="icon-btn" onclick="openModal('cartModal')" title="Cart">
            🛒 <span class="cart-badge" id="cartCount">0</span>
          </button>
        </div>
      </div>

      <div class="search-row">
        <input type="search" id="searchInput" class="search-input" placeholder="Search 50 phones (iPhone, Samsung, 5G...)" oninput="renderProducts()" />
        <select id="sortSelect" class="sort-select" onchange="renderProducts()">
          <option value="featured">Featured</option>
          <option value="low">Price: Low-High</option>
          <option value="high">Price: High-Low</option>
        </select>
      </div>
    </div>
  </header>

  <!-- Admin Mode Control Bar -->
  <div class="admin-banner" id="adminBanner">
    <div class="admin-banner-inner">
      <span>🛠️ ADMIN MODE ON — Edit rates, photos, names &amp; stock below.</span>
      <div style="display:flex; gap:6px; flex-wrap:wrap;">
        <button class="admin-mini-btn" onclick="openSettingsModal()">Shop / UPI / QR Settings</button>
        <button class="admin-mini-btn warn" onclick="resetToDefaults()">Reset Defaults</button>
        <button class="admin-mini-btn danger" onclick="exitAdminMode()">Exit Admin</button>
      </div>
    </div>
  </div>

  <!-- Main Content -->
  <main class="container">
    <!-- Online Payment Notice -->
    <div class="notice-card">
      <div class="notice-text">
        <strong>No Cash on Delivery (No COD):</strong> Scan QR &amp; pay online first, then send your order on WhatsApp.
      </div>
      <a id="topWaLink" class="wa-chip" href="https://wa.me/19737504491" target="_blank" rel="noopener">
        💬 Chat: +1 (973) 750-4491
      </a>
    </div>

    <!-- Brand Filter Chips -->
    <div class="chips-scroll" id="brandChips"></div>

    <!-- Stats Bar -->
    <div class="stats-bar">
      <span id="productCountText">Showing 50 Smartphones</span>
      <span>100% Original • Sealed Pack</span>
    </div>

    <!-- Product Grid -->
    <div class="product-grid" id="productGrid"></div>

    <footer>
      <strong id="footerShopName">Mohan Mobile</strong> • Official Online Mobile Store<br />
      WhatsApp Orders: <span id="footerWhatsapp">+1 (973) 750-4491</span> • <strong>Online Payment Only (No COD)</strong><br />
      <span style="opacity:0.75;">Made for GitHub Pages &amp; Acode Android App</span>
    </footer>
  </main>

  <!-- Floating Mobile Cart Bar -->
  <div class="floating-cart" id="floatingCart" onclick="openModal('cartModal')">
    <div>
      <div style="font-size:12px; opacity:0.85;"><span id="floatCount">0</span> item(s) in cart</div>
      <div style="font-size:16px; font-weight:900;" id="floatTotal">₹0</div>
    </div>
    <div style="background:var(--accent-color); color:#fff; padding:8px 14px; border-radius:10px; font-size:12.5px; font-weight:800;">
      View Cart →
    </div>
  </div>

  <!-- =====================================================================
       CART DRAWER
       ===================================================================== -->
  <div class="overlay drawer-mode" id="cartModal">
    <div class="drawer">
      <div class="modal-header">
        <div class="modal-title">🛒 Your Shopping Cart</div>
        <button class="close-btn" onclick="closeModal('cartModal')">✕</button>
      </div>
      <div class="modal-body" id="cartItemsContainer"></div>
      <div class="modal-footer">
        <div style="display:flex; justify-content:space-between; font-size:16px; font-weight:900; margin-bottom:10px;">
          <span>Total Payable</span>
          <span id="cartSubtotal">₹0</span>
        </div>
        <button class="btn-block" style="background:var(--accent-color); color:var(--accent-text); margin-bottom:0;" onclick="proceedToCheckout()">
          Proceed to Online Checkout →
        </button>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       ONLINE-ONLY CHECKOUT MODAL (WITH 1000018759.jpg QR SCANNER)
       ===================================================================== -->
  <div class="overlay" id="checkoutModal">
    <div class="modal">
      <div class="modal-header">
        <div class="modal-title">💳 Online Payment Checkout</div>
        <button class="close-btn" onclick="closeModal('checkoutModal')">✕</button>
      </div>
      <div class="modal-body">
        <div style="background:#fef2f2; color:#991b1b; border:1px solid #fecaca; border-radius:10px; padding:8px 10px; font-size:11.5px; font-weight:700; text-align:center; margin-bottom:12px;">
          ⚠️ ONLINE PAYMENT ONLY — Cash on Delivery (COD) is NOT available
        </div>

        <div style="display:flex; justify-content:space-between; background:var(--surface-alt); border:1px solid var(--border-color); border-radius:10px; padding:10px 12px; margin-bottom:12px;">
          <span style="font-size:13px; font-weight:700;">Total Amount to Pay</span>
          <span style="font-size:17px; font-weight:900; color:var(--accent-color);" id="checkoutTotal">₹0</span>
        </div>

        <!-- Customer Details -->
        <div class="form-group">
          <label class="form-label">Full Name *</label>
          <input type="text" id="custName" class="form-input" placeholder="Apna poora naam likhein" />
        </div>
        <div class="form-group">
          <label class="form-label">Mobile / WhatsApp Number *</label>
          <input type="tel" id="custPhone" class="form-input" placeholder="10-digit mobile number" />
        </div>
        <div class="form-group">
          <label class="form-label">Full Delivery Address *</label>
          <textarea id="custAddress" class="form-input" rows="2" placeholder="House no., Street, City, Pincode"></textarea>
        </div>
        <div class="form-group">
          <label class="form-label">Payment Reference / UTR Note (Optional)</label>
          <input type="text" id="custUtr" class="form-input" placeholder="UTR / Transaction ID after payment" />
        </div>

        <!-- Payment QR Scanner Box -->
        <div class="qr-box">
          <div class="qr-badge">Mohan Mobile Official Payment QR</div>
          <img id="checkoutQrImg" class="qr-img" src="1000018759.jpg" alt="Mohan Mobile Payment QR" onerror="handleQrLoadError(this)" />
          <div id="qrFallbackMsg" class="qr-fallback">
            <strong>QR image (1000018759.jpg) is folder mein nahi mili.</strong><br />
            Please place <code>1000018759.jpg</code> in the same folder as <code>index.html</code> on GitHub Pages / Acode, or upload a QR image inside <strong>Admin → Settings</strong>.
          </div>
          <p style="font-size:11.5px; color:#475569; margin-bottom:8px; font-weight:600;">
            Scan using PhonePe, Google Pay, Paytm, or any UPI app &amp; pay <strong id="qrPayAmount">₹0</strong>
          </p>
          <a id="downloadQrBtn" href="1000018759.jpg" download="Mohan-Mobile-Payment-QR.jpg" class="btn-block btn-outline" style="padding:8px 12px; font-size:12px; margin-bottom:0;">
            ⬇️ Download / Save QR
          </a>
        </div>

        <!-- Pay via UPI App Deep-link -->
        <a id="upiDeepLinkBtn" href="#" class="btn-block btn-upi">
          📲 Pay via UPI App (PhonePe / GPay / Paytm)
        </a>

        <!-- Send Order on WhatsApp -->
        <button class="btn-block btn-whatsapp" onclick="sendOrderOnWhatsApp()">
          💬 Confirm &amp; Send Order on WhatsApp
        </button>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       ADMIN PIN MODAL
       ===================================================================== -->
  <div class="overlay" id="pinModal">
    <div class="modal" style="max-width:340px;">
      <div class="modal-header">
        <div class="modal-title">🔒 Admin Mode Login</div>
        <button class="close-btn" onclick="closeModal('pinModal')">✕</button>
      </div>
      <div class="modal-body">
        <p style="font-size:12.5px; color:var(--text-muted); margin-bottom:10px;">
          Enter your Admin PIN to edit prices, photos, stock &amp; QR scanner.
        </p>
        <input type="password" id="pinInput" class="form-input" placeholder="Enter PIN" maxlength="8" style="text-align:center; font-size:18px; letter-spacing:4px; margin-bottom:12px;" />
        <button class="btn-block" style="background:var(--accent-color); color:#fff; margin-bottom:0;" onclick="verifyAdminPin()">
          Unlock Admin Mode
        </button>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       SHOP / UPI / QR SETTINGS MODAL
       ===================================================================== -->
  <div class="overlay" id="settingsModal">
    <div class="modal">
      <div class="modal-header">
        <div class="modal-title">⚙️ Shop, UPI &amp; QR Settings</div>
        <button class="close-btn" onclick="closeModal('settingsModal')">✕</button>
      </div>
      <div class="modal-body">
        <div class="form-group">
          <label class="form-label">Shop Name</label>
          <input type="text" id="setShopName" class="form-input" />
        </div>
        <div class="form-group">
          <label class="form-label">WhatsApp Number (with country code, no +)</label>
          <input type="text" id="setWhatsapp" class="form-input" placeholder="19737504491" />
        </div>
        <div class="form-group">
          <label class="form-label">UPI ID (for dynamic upi://pay link)</label>
          <input type="text" id="setUpiId" class="form-input" placeholder="yourname@okaxis / shop@upi" />
        </div>
        <div class="form-group">
          <label class="form-label">Admin PIN</label>
          <input type="text" id="setAdminPin" class="form-input" maxlength="8" />
        </div>

        <div class="form-group" style="padding:10px; background:var(--surface-alt); border:1px solid var(--border-color); border-radius:12px;">
          <label class="form-label">📷 Replace Payment QR Scanner Image</label>
          <div style="display:flex; align-items:center; gap:10px; margin-top:6px;">
            <img id="setQrPreview" src="1000018759.jpg" alt="QR Preview" style="width:68px; height:68px; object-fit:contain; background:#fff; border:1px solid #cbd5e1; border-radius:8px;" onerror="this.style.opacity='0.3'" />
            <div style="flex:1; display:flex; flex-direction:column; gap:6px;">
              <label class="btn-xs" style="background:#4f46e5; color:#fff; padding:8px; font-size:11.5px; display:block;">
                Upload New QR Photo
                <input type="file" accept="image/*" style="display:none;" onchange="handleQrUpload(event)" />
              </label>
              <button type="button" class="btn-xs" style="background:#fee2e2; color:#991b1b; padding:6px;" onclick="resetQrToDefaultFile()">
                Use Default (1000018759.jpg)
              </button>
            </div>
          </div>
        </div>

        <button class="btn-block" style="background:var(--accent-color); color:#fff; margin-bottom:0;" onclick="saveSettings()">
          💾 Save to Browser (localStorage)
        </button>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       THEME & BACKGROUND CUSTOMIZER MODAL
       ===================================================================== -->
  <div class="overlay" id="themeModal">
    <div class="modal" style="max-width:380px;">
      <div class="modal-header">
        <div class="modal-title">🎨 Theme &amp; Background</div>
        <button class="close-btn" onclick="closeModal('themeModal')">✕</button>
      </div>
      <div class="modal-body">
        <div class="theme-grid">
          <div class="theme-card" style="background:#f1f5f9; color:#0f172a; border-color:#2874f0;" onclick="applyPresetTheme('light')">
            ☀️ Clean Light
          </div>
          <div class="theme-card" style="background:#0f172a; color:#f8fafc; border-color:#38bdf8;" onclick="applyPresetTheme('dark')">
            🌙 Midnight Dark
          </div>
          <div class="theme-card" style="background:#eff6ff; color:#1e3a8a; border-color:#1d4ed8;" onclick="applyPresetTheme('royal')">
            👑 Royal Blue
          </div>
          <div class="theme-card" style="background:#fffbeb; color:#78350f; border-color:#d97706;" onclick="applyPresetTheme('sunset')">
            🌅 Sunset Gold
          </div>
        </div>

        <div class="color-row">
          <span>Custom Background Color</span>
          <input type="color" id="customBgPicker" value="#f1f5f9" onchange="applyCustomColors()" />
        </div>
        <div class="color-row">
          <span>Primary Accent / Button Color</span>
          <input type="color" id="customAccentPicker" value="#2874f0" onchange="applyCustomColors()" />
        </div>
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div class="toast" id="toast"></div>

  <script>
    // =========================================================================
    // 1. PERMANENT DEFAULT CONFIGURATION (MOHAN MOBILE)
    // =========================================================================
    const DEFAULT_CONFIG = {
      shopName: "Mohan Mobile",
      whatsappNumber: "19737504491",
      whatsappDisplay: "+1 (973) 750-4491",
      upiId: "mohanmobile@upi",
      adminPin: "1234",
      customQrDataUrl: "" // When empty, uses 1000018759.jpg directly
    };

    const DEFAULT_THEME = {
      preset: "light",
      bg: "#f1f5f9",
      surface: "#ffffff",
      surfaceAlt: "#f8fafc",
      text: "#0f172a",
      muted: "#64748b",
      border: "#e2e8f0",
      accent: "#2874f0",
      accentHover: "#1d4ed8"
    };

    // =========================================================================
    // 2. 50 REALISTIC SMARTPHONES CATALOG
    // =========================================================================
    const DEFAULT_PRODUCTS = [
      // Apple (6)
      { id: 1,  brand: "Apple",    name: "iPhone 16 Pro Max (256GB)",     price: 134900, mrp: 144900, specs: "6.9\" OLED • A18 Pro • 48MP Pro Cam",     color: "#7c7267", stock: true },
      { id: 2,  brand: "Apple",    name: "iPhone 16 Pro (128GB)",         price: 112900, mrp: 119900, specs: "6.3\" OLED • A18 Pro • 5x Telephoto",     color: "#475569", stock: true },
      { id: 3,  brand: "Apple",    name: "iPhone 16 (128GB)",             price: 73900,  mrp: 79900,  specs: "6.1\" OLED • A18 • Action Button",        color: "#2563eb", stock: true },
      { id: 4,  brand: "Apple",    name: "iPhone 15 Plus (128GB)",        price: 68900,  mrp: 79900,  specs: "6.7\" OLED • A16 Bionic • 48MP",          color: "#0f766e", stock: true },
      { id: 5,  brand: "Apple",    name: "iPhone 15 (128GB)",             price: 59900,  mrp: 69900,  specs: "6.1\" OLED • Dynamic Island • USB-C",     color: "#1e293b", stock: true },
      { id: 6,  brand: "Apple",    name: "iPhone 14 (128GB)",             price: 51900,  mrp: 59900,  specs: "6.1\" Super Retina • A15 Bionic",         color: "#6d28d9", stock: true },

      // Samsung (6)
      { id: 7,  brand: "Samsung",  name: "Galaxy S24 Ultra 5G (12/256)",  price: 114999, mrp: 129999, specs: "6.8\" QHD+ • SD 8 Gen 3 • 200MP S-Pen",   color: "#57534e", stock: true },
      { id: 8,  brand: "Samsung",  name: "Galaxy S24+ 5G (12/256)",       price: 89999,  mrp: 99999,  specs: "6.7\" AMOLED • 120Hz • 4900mAh",          color: "#334155", stock: true },
      { id: 9,  brand: "Samsung",  name: "Galaxy S24 FE 5G (8/128)",      price: 54999,  mrp: 59999,  specs: "6.7\" AMOLED • Exynos 2400e • Galaxy AI", color: "#0284c7", stock: true },
      { id: 10, brand: "Samsung",  name: "Galaxy A55 5G (8/256)",         price: 36999,  mrp: 42999,  specs: "6.6\" sAMOLED • Metal Frame • 50MP OIS",  color: "#1d4ed8", stock: true },
      { id: 11, brand: "Samsung",  name: "Galaxy A35 5G (8/128)",         price: 26999,  mrp: 30999,  specs: "6.6\" 120Hz • IP67 • 5000mAh",            color: "#0ea5e9", stock: true },
      { id: 12, brand: "Samsung",  name: "Galaxy M35 5G (6/128)",         price: 16999,  mrp: 19999,  specs: "6.6\" sAMOLED • 6000mAh • 120Hz",         color: "#1e3a8a", stock: true },

      // OnePlus (5)
      { id: 13, brand: "OnePlus",  name: "OnePlus 13 5G (12/256)",        price: 69999,  mrp: 74999,  specs: "6.8\" LTPO • SD 8 Elite • 6000mAh",       color: "#0f172a", stock: true },
      { id: 14, brand: "OnePlus",  name: "OnePlus 12 5G (12/256)",        price: 57999,  mrp: 64999,  specs: "6.8\" 2K • SD 8 Gen 3 • Hasselblad",      color: "#166534", stock: true },
      { id: 15, brand: "OnePlus",  name: "OnePlus 12R 5G (8/256)",        price: 38999,  mrp: 42999,  specs: "6.78\" 120Hz • SD 8 Gen 2 • 100W",        color: "#0369a1", stock: true },
      { id: 16, brand: "OnePlus",  name: "OnePlus Nord 4 5G (8/256)",     price: 28999,  mrp: 32999,  specs: "Metal Unibody • SD 7+ Gen 3 • 5500mAh",   color: "#475569", stock: true },
      { id: 17, brand: "OnePlus",  name: "OnePlus Nord CE4 Lite (8/128)", price: 18499,  mrp: 20999,  specs: "120Hz AMOLED • 5500mAh • 80W",            color: "#0d9488", stock: true },

      // Vivo (5)
      { id: 18, brand: "Vivo",     name: "Vivo X200 Pro 5G (16/512)",     price: 94999,  mrp: 99999,  specs: "ZEISS 200MP • Dimensity 9400 • 6000mAh",  color: "#1e293b", stock: true },
      { id: 19, brand: "Vivo",     name: "Vivo V40 Pro 5G (8/256)",       price: 46999,  mrp: 54999,  specs: "ZEISS Portrait • IP68 • 5500mAh",         color: "#1d4ed8", stock: true },
      { id: 20, brand: "Vivo",     name: "Vivo V40 5G (8/128)",           price: 33999,  mrp: 39999,  specs: "6.78\" Curved • SD 7 Gen 3 • 80W",        color: "#6b21a8", stock: true },
      { id: 21, brand: "Vivo",     name: "Vivo T3 Pro 5G (8/128)",        price: 22999,  mrp: 29999,  specs: "Curved AMOLED • SD 7 Gen 3 • 5500mAh",    color: "#c2410c", stock: true },
      { id: 22, brand: "Vivo",     name: "Vivo T3x 5G (6/128)",           price: 13499,  mrp: 17499,  specs: "SD 6 Gen 1 • 6000mAh • 120Hz",            color: "#b91c1c", stock: true },

      // Oppo (4)
      { id: 23, brand: "Oppo",     name: "Oppo Find X8 5G (12/256)",      price: 69999,  mrp: 79999,  specs: "Hasselblad • Dimensity 9400 • 80W",       color: "#334155", stock: true },
      { id: 24, brand: "Oppo",     name: "Oppo Reno 12 Pro 5G (12/256)",  price: 34999,  mrp: 39999,  specs: "AI Portrait • 120Hz Curved • 80W",        color: "#7c3aed", stock: true },
      { id: 25, brand: "Oppo",     name: "Oppo F27 Pro+ 5G (8/128)",      price: 25999,  mrp: 32999,  specs: "IP69 Waterproof • Curved AMOLED",         color: "#0e7490", stock: true },
      { id: 26, brand: "Oppo",     name: "Oppo K12x 5G (6/128)",          price: 12999,  mrp: 16999,  specs: "MIL-STD Tough • 5100mAh • 45W",           color: "#047857", stock: true },

      // Realme (5)
      { id: 27, brand: "Realme",   name: "Realme GT 7 Pro 5G (12/256)",   price: 59999,  mrp: 69999,  specs: "SD 8 Elite • 120W • 5800mAh",             color: "#ea580c", stock: true },
      { id: 28, brand: "Realme",   name: "Realme GT 6T 5G (8/256)",       price: 29999,  mrp: 35999,  specs: "SD 7+ Gen 3 • 6000 nits • 120W",          color: "#15803d", stock: true },
      { id: 29, brand: "Realme",   name: "Realme 13 Pro+ 5G (8/256)",     price: 31999,  mrp: 36999,  specs: "Sony LYT-600 Periscope • Curved",         color: "#b45309", stock: true },
      { id: 30, brand: "Realme",   name: "Realme P2 Pro 5G (8/128)",      price: 20999,  mrp: 25999,  specs: "120Hz Curved • SD 7s Gen 2 • 80W",        color: "#0f766e", stock: true },
      { id: 31, brand: "Realme",   name: "Realme Narzo 70x 5G (6/128)",   price: 12499,  mrp: 17999,  specs: "120Hz • 5000mAh • 45W SuperVOOC",         color: "#0284c7", stock: true },

      // Motorola (4)
      { id: 32, brand: "Motorola", name: "Edge 50 Ultra 5G (12/512)",     price: 49999,  mrp: 64999,  specs: "SD 8s Gen 3 • 125W • Wooden Finish",      color: "#78350f", stock: true },
      { id: 33, brand: "Motorola", name: "Edge 50 Pro 5G (8/256)",        price: 29999,  mrp: 36999,  specs: "144Hz pOLED • 68W • Pantone Cam",         color: "#5b21b6", stock: true },
      { id: 34, brand: "Motorola", name: "Edge 50 Fusion 5G (8/128)",     price: 21999,  mrp: 25999,  specs: "144Hz Curved • IP68 • SD 7s Gen 2",       color: "#0369a1", stock: true },
      { id: 35, brand: "Motorola", name: "Moto G85 5G (8/128)",           price: 16999,  mrp: 20999,  specs: "pOLED Curved • 50MP OIS • 5000mAh",       color: "#047857", stock: true },

      // Nothing (3)
      { id: 36, brand: "Nothing",  name: "Nothing Phone (2) 5G (12/256)", price: 36999,  mrp: 49999,  specs: "Glyph LED • SD 8+ Gen 1 • LTPO",          color: "#334155", stock: true },
      { id: 37, brand: "Nothing",  name: "Nothing Phone (2a) Plus (8/256)",price: 25999, mrp: 29999,  specs: "Dimensity 7350 Pro • 50MP Dual",          color: "#475569", stock: true },
      { id: 38, brand: "Nothing",  name: "Nothing Phone (2a) 5G (8/128)", price: 21999,  mrp: 25999,  specs: "120Hz AMOLED • Clean OS • 5000mAh",       color: "#1e293b", stock: true },

      // iQOO (4)
      { id: 39, brand: "iQOO",     name: "iQOO 13 5G (12/256)",           price: 54999,  mrp: 61999,  specs: "SD 8 Elite • 144Hz 2K • 6000mAh",         color: "#0f172a", stock: true },
      { id: 40, brand: "iQOO",     name: "iQOO Neo 9 Pro 5G (8/256)",     price: 35999,  mrp: 41999,  specs: "SD 8 Gen 2 • 120W • Gaming Chip",         color: "#b91c1c", stock: true },
      { id: 41, brand: "iQOO",     name: "iQOO Z9s Pro 5G (8/128)",       price: 23999,  mrp: 29999,  specs: "Curved AMOLED • SD 7 Gen 3 • 5500mAh",    color: "#d97706", stock: true },
      { id: 42, brand: "iQOO",     name: "iQOO Z9 5G (8/128)",            price: 18499,  mrp: 24999,  specs: "Dimensity 7200 • Sony OIS • 120Hz",       color: "#16a34a", stock: true },

      // Poco (4)
      { id: 43, brand: "Poco",     name: "Poco F6 5G (8/256)",            price: 26999,  mrp: 33999,  specs: "SD 8s Gen 3 • 1.5K AMOLED • 90W",         color: "#334155", stock: true },
      { id: 44, brand: "Poco",     name: "Poco X6 Pro 5G (8/256)",        price: 22999,  mrp: 30999,  specs: "Dimensity 8300U • 120Hz • 67W",           color: "#ca8a04", stock: true },
      { id: 45, brand: "Poco",     name: "Poco X6 5G (8/256)",            price: 18499,  mrp: 24999,  specs: "SD 7s Gen 2 • 64MP OIS • 5100mAh",        color: "#0284c7", stock: true },
      { id: 46, brand: "Poco",     name: "Poco M6 Pro 5G (6/128)",        price: 10999,  mrp: 16999,  specs: "SD 4 Gen 2 • 90Hz • Glass Back",          color: "#0f766e", stock: true },

      // Redmi (4)
      { id: 47, brand: "Redmi",    name: "Redmi Note 14 Pro+ 5G (8/256)", price: 30999,  mrp: 34999,  specs: "IP68/69 • Curved 1.5K • 6200mAh",         color: "#0f172a", stock: true },
      { id: 48, brand: "Redmi",    name: "Redmi Note 14 Pro 5G (8/128)",  price: 24999,  mrp: 28999,  specs: "1.5K AMOLED • 50MP OIS • 5500mAh",        color: "#4338ca", stock: true },
      { id: 49, brand: "Redmi",    name: "Redmi Note 13 5G (6/128)",      price: 15999,  mrp: 20999,  specs: "108MP Cam • 120Hz AMOLED • 33W",          color: "#0369a1", stock: true },
      { id: 50, brand: "Redmi",    name: "Redmi 13C 5G (6/128)",          price: 10499,  mrp: 15999,  specs: "90Hz Display • 50MP AI • 5000mAh",        color: "#059669", stock: true }
    ];

    // =========================================================================
    // 3. STATE & SAFE LOCALSTORAGE HELPERS
    // =========================================================================
    function loadJson(key, fallback) {
      try {
        const raw = localStorage.getItem(key);
        return raw ? JSON.parse(raw) : JSON.parse(JSON.stringify(fallback));
      } catch (e) {
        return JSON.parse(JSON.stringify(fallback));
      }
    }

    function saveJson(key, value) {
      try {
        localStorage.setItem(key, JSON.stringify(value));
        return true;
      } catch (e) {
        showToast("Storage full! Chhoti image ya URL use karein.");
        return false;
      }
    }

    let STORE_CONFIG = Object.assign({}, DEFAULT_CONFIG, loadJson("mm_config_v1", {}));
    let products = loadJson("mm_products_v1", DEFAULT_PRODUCTS);
    let activeTheme = Object.assign({}, DEFAULT_THEME, loadJson("mm_theme_v1", {}));
    let cart = loadJson("mm_cart_v1", []);
    let selectedBrand = "All";
    let isAdminMode = false;

    function formatINR(num) {
      return "₹" + Number(num || 0).toLocaleString("en-IN");
    }

    function showToast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg;
      t.classList.add("show");
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => t.classList.remove("show"), 2600);
    }

    // =========================================================================
    // 4. BRAND-ACCURATE INLINE SVG SMARTPHONE RENDERER
    // =========================================================================
    function buildPhoneSvg(p) {
      const c = p.color || "#1e293b";
      const b = p.brand;
      const uid = "g" + p.id;
      let cam = "";

      if (b === "Apple") {
        const isPro = p.name.toLowerCase().includes("pro");
        cam = `
          <rect x="26" y="18" width="32" height="32" rx="8" fill="${c}" stroke="#ffffff55" stroke-width="1"/>
          <circle cx="35" cy="27" r="5.5" fill="#0f172a" stroke="#94a3b8" stroke-width="1"/>
          <circle cx="35" cy="27" r="2.2" fill="#38bdf8"/>
          <circle cx="35" cy="41" r="5.5" fill="#0f172a" stroke="#94a3b8" stroke-width="1"/>
          <circle cx="35" cy="41" r="2.2" fill="#38bdf8"/>
          ${isPro ? `<circle cx="49" cy="34" r="5.5" fill="#0f172a" stroke="#94a3b8" stroke-width="1"/><circle cx="49" cy="34" r="2.2" fill="#60a5fa"/>` : ""}
          <circle cx="49" cy="23" r="1.8" fill="#fef08a"/>
        `;
      } else if (b === "Samsung") {
        const isUltra = p.name.toLowerCase().includes("ultra");
        cam = `
          <circle cx="35" cy="25" r="5.2" fill="#0f172a" stroke="#94a3b8" stroke-width="1.2"/>
          <circle cx="35" cy="25" r="2" fill="#38bdf8"/>
          <circle cx="35" cy="38" r="5.2" fill="#0f172a" stroke="#94a3b8" stroke-width="1.2"/>
          <circle cx="35" cy="38" r="2" fill="#60a5fa"/>
          <circle cx="35" cy="51" r="5.2" fill="#0f172a" stroke="#94a3b8" stroke-width="1.2"/>
          <circle cx="35" cy="51" r="2" fill="#38bdf8"/>
          <circle cx="48" cy="31" r="2" fill="#fef08a"/>
          ${isUltra ? `<circle cx="48" cy="44" r="3.6" fill="#0f172a" stroke="#94a3b8" stroke-width="1"/>` : ""}
        `;
      } else if (b === "OnePlus" || b === "Vivo" || b === "Realme") {
        cam = `
          <circle cx="60" cy="42" r="18" fill="#0f172a" stroke="#94a3b8" stroke-width="2"/>
          <circle cx="60" cy="42" r="14" fill="#1e293b" stroke="#475569" stroke-width="1"/>
          <circle cx="53" cy="36" r="4.3" fill="#020617" stroke="#64748b" stroke-width="0.9"/>
          <circle cx="53" cy="36" r="1.8" fill="#38bdf8"/>
          <circle cx="67" cy="36" r="4.3" fill="#020617" stroke="#64748b" stroke-width="0.9"/>
          <circle cx="67" cy="36" r="1.8" fill="#818cf8"/>
          <circle cx="53" cy="48" r="4.3" fill="#020617" stroke="#64748b" stroke-width="0.9"/>
          <circle cx="53" cy="48" r="1.8" fill="#38bdf8"/>
          <circle cx="67" cy="48" r="2.2" fill="#fef08a"/>
        `;
      } else if (b === "Nothing") {
        cam = `
          <rect x="26" y="18" width="22" height="36" rx="11" fill="#111827" stroke="#e5e7eb" stroke-width="1.4"/>
          <circle cx="37" cy="29" r="4.8" fill="#020617" stroke="#9ca3af" stroke-width="1"/>
          <circle cx="37" cy="29" r="2" fill="#38bdf8"/>
          <circle cx="37" cy="43" r="4.8" fill="#020617" stroke="#9ca3af" stroke-width="1"/>
          <circle cx="37" cy="43" r="2" fill="#38bdf8"/>
          <circle cx="60" cy="88" r="15" fill="none" stroke="#ffffff" stroke-width="2.4" stroke-dasharray="16 8"/>
          <line x1="60" y1="112" x2="60" y2="138" stroke="#ffffff" stroke-width="2.4" stroke-linecap="round"/>
        `;
      } else {
        cam = `
          <rect x="26" y="18" width="28" height="44" rx="8" fill="#0f172a" stroke="#ffffff33" stroke-width="1.2"/>
          <circle cx="40" cy="30" r="6" fill="#020617" stroke="#94a3b8" stroke-width="1"/>
          <circle cx="40" cy="30" r="2.3" fill="#38bdf8"/>
          <circle cx="40" cy="47" r="5.2" fill="#020617" stroke="#94a3b8" stroke-width="1"/>
          <circle cx="40" cy="47" r="2" fill="#60a5fa"/>
          <circle cx="49" cy="23" r="1.8" fill="#fef08a"/>
        `;
      }

      return `
        <svg viewBox="0 0 120 180" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="${uid}" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="${c}"/>
              <stop offset="100%" stop-color="#0f172a"/>
            </linearGradient>
          </defs>
          <rect x="20" y="8" width="80" height="164" rx="16" fill="url(#${uid})" stroke="#ffffff66" stroke-width="2"/>
          <rect x="100" y="42" width="2.5" height="22" rx="1" fill="#94a3b8"/>
          <rect x="100" y="72" width="2.5" height="14" rx="1" fill="#94a3b8"/>
          ${cam}
          <text x="60" y="142" text-anchor="middle" fill="#ffffffdd" font-size="9" font-weight="800" letter-spacing="1.2" font-family="sans-serif">${b.toUpperCase()}</text>
          <text x="60" y="153" text-anchor="middle" fill="#ffffff88" font-size="6.5" font-weight="600" font-family="sans-serif">5G SMARTPHONE</text>
        </svg>
      `;
    }

    // =========================================================================
    // 5. UI RENDERING
    // =========================================================================
    function applyConfigToUI() {
      document.title = STORE_CONFIG.shopName + " - 5G Smartphones Online Store";
      document.getElementById("uiShopName").textContent = STORE_CONFIG.shopName;
      document.getElementById("footerShopName").textContent = STORE_CONFIG.shopName;
      const waDisp = STORE_CONFIG.whatsappDisplay || "+" + STORE_CONFIG.whatsappNumber;
      document.getElementById("uiWhatsapp").textContent = waDisp;
      document.getElementById("footerWhatsapp").textContent = waDisp;
      document.getElementById("topWaLink").href = `https://wa.me/${STORE_CONFIG.whatsappNumber}`;
      document.getElementById("topWaLink").textContent = `💬 Chat: ${waDisp}`;
    }

    function renderBrandChips() {
      const brands = ["All", ...new Set(products.map(p => p.brand))];
      const el = document.getElementById("brandChips");
      el.innerHTML = brands.map(b => `
        <button class="chip ${selectedBrand === b ? "active" : ""}" onclick="selectBrand('${b}')">${b}</button>
      `).join("");
    }

    function selectBrand(brand) {
      selectedBrand = brand;
      renderBrandChips();
      renderProducts();
    }

    function renderProducts() {
      const query = document.getElementById("searchInput").value.trim().toLowerCase();
      const sort = document.getElementById("sortSelect").value;

      let list = products.filter(p => {
        const matchBrand = selectedBrand === "All" || p.brand === selectedBrand;
        const matchQuery = !query || (p.name + " " + p.brand + " " + p.specs).toLowerCase().includes(query);
        return matchBrand && matchQuery;
      });

      if (sort === "low") list.sort((a, b) => a.price - b.price);
      if (sort === "high") list.sort((a, b) => b.price - a.price);

      document.getElementById("productCountText").textContent = `Showing ${list.length} Smartphone${list.length === 1 ? "" : "s"}`;

      const grid = document.getElementById("productGrid");
      if (!list.length) {
        grid.innerHTML = `<div class="empty-state">Koi mobile phone nahi mila. Search clear karke dekhein.</div>`;
        return;
      }

      grid.innerHTML = list.map(p => {
        const off = p.mrp > p.price ? Math.round(((p.mrp - p.price) / p.mrp) * 100) : 0;
        const inStock = p.stock !== false;
        const visualHtml = p.image
          ? `<img src="${p.image}" alt="${p.name}" />`
          : buildPhoneSvg(p);

        return `
          <div class="product-card">
            ${off > 0 ? `<div class="badge-off">${off}% OFF</div>` : ""}
            ${!inStock ? `<div class="badge-stock">OUT OF STOCK</div>` : ""}
            <div class="phone-visual" style="background: linear-gradient(135deg, ${p.color}22 0%, ${p.color}44 100%);">
              ${visualHtml}
            </div>
            <div class="product-brand">${p.brand}</div>
            <div class="product-title">${p.name}</div>
            <div class="product-specs">${p.specs}</div>
            <div class="price-row">
              <span class="price-now">${formatINR(p.price)}</span>
              ${p.mrp > p.price ? `<span class="price-mrp">${formatINR(p.mrp)}</span>` : ""}
            </div>
            <button class="add-btn" ${!inStock ? "disabled" : ""} onclick="addToCart(${p.id})">
              ${inStock ? "Add to Cart" : "Out of Stock"}
            </button>

            ${isAdminMode ? `
              <div class="admin-card-box">
                <input type="text" id="ed-name-${p.id}" value="${p.name.replace(/"/g, "&quot;")}" placeholder="Phone Name" />
                <div class="admin-row">
                  <input type="number" id="ed-price-${p.id}" value="${p.price}" placeholder="Price" />
                  <select id="ed-stock-${p.id}">
                    <option value="true" ${inStock ? "selected" : ""}>In Stock</option>
                    <option value="false" ${!inStock ? "selected" : ""}>Out</option>
                  </select>
                </div>
                <button class="btn-xs" style="background:#f59e0b; color:#0f172a;" onclick="saveProductQuick(${p.id})">Save Changes</button>
                <input type="text" id="ed-url-${p.id}" value="${p.image && !p.image.startsWith("data:") ? p.image : ""}" placeholder="Paste Photo URL..." />
                <div class="admin-row">
                  <label class="btn-xs" style="background:#4f46e5; color:#fff;">
                    📷 Upload
                    <input type="file" accept="image/*" style="display:none;" onchange="handleProductPhoto(event, ${p.id})" />
                  </label>
                  <button class="btn-xs" style="background:#16a34a; color:#fff;" onclick="saveProductUrl(${p.id})">Set URL</button>
                  ${p.image ? `<button class="btn-xs" style="background:#fee2e2; color:#991b1b; flex:0 0 28px;" onclick="resetProductPhoto(${p.id})">✕</button>` : ""}
                </div>
              </div>
            ` : ""}
          </div>
        `;
      }).join("");
    }

    // =========================================================================
    // 6. CART LOGIC
    // =========================================================================
    function addToCart(id) {
      const p = products.find(x => x.id === id);
      if (!p || p.stock === false) return;
      const existing = cart.find(x => x.id === id);
      if (existing) existing.qty += 1;
      else cart.push({ id: p.id, qty: 1 });
      saveJson("mm_cart_v1", cart);
      updateCartUI();
      showToast(`${p.name} added to cart!`);
    }

    function changeQty(id, delta) {
      const item = cart.find(x => x.id === id);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) cart = cart.filter(x => x.id !== id);
      saveJson("mm_cart_v1", cart);
      updateCartUI();
    }

    function getCartDetails() {
      let count = 0;
      let total = 0;
      const items = [];
      cart.forEach(entry => {
        const p = products.find(x => x.id === entry.id);
        if (p) {
          count += entry.qty;
          total += p.price * entry.qty;
          items.push({ ...p, qty: entry.qty });
        }
      });
      return { count, total, items };
    }

    function updateCartUI() {
      const { count, total, items } = getCartDetails();
      document.getElementById("cartCount").textContent = count;
      document.getElementById("floatCount").textContent = count;
      document.getElementById("floatTotal").textContent = formatINR(total);
      document.getElementById("cartSubtotal").textContent = formatINR(total);

      const fc = document.getElementById("floatingCart");
      if (count > 0) fc.classList.add("show");
      else fc.classList.remove("show");

      const container = document.getElementById("cartItemsContainer");
      if (!items.length) {
        container.innerHTML = `<div style="text-align:center; padding:40px 10px; color:var(--text-muted);">Aapka cart khali hai.<br/>Pasandida mobile phone add karein!</div>`;
        return;
      }

      container.innerHTML = items.map(item => `
        <div class="cart-item">
          <div class="cart-thumb">${item.image ? `<img src="${item.image}" alt="${item.name}" />` : buildPhoneSvg(item)}</div>
          <div style="flex:1; min-width:0;">
            <div style="font-size:12.5px; font-weight:800; white-space:nowrap; overflow:hidden; text-overflow:ellipsis;">${item.name}</div>
            <div style="font-size:13px; font-weight:900; color:var(--accent-color);">${formatINR(item.price)}</div>
            <div class="qty-controls">
              <button class="qty-btn" onclick="changeQty(${item.id}, -1)">−</button>
              <span style="font-size:12.5px; font-weight:800;">${item.qty}</span>
              <button class="qty-btn" onclick="changeQty(${item.id}, 1)">+</button>
            </div>
          </div>
          <div style="font-size:13px; font-weight:900;">${formatINR(item.price * item.qty)}</div>
        </div>
      `).join("");
    }

    // =========================================================================
    // 7. CHECKOUT, QR SCANNER & WHATSAPP ORDER
    // =========================================================================
    function handleQrLoadError(imgEl) {
      imgEl.style.display = "none";
      document.getElementById("qrFallbackMsg").style.display = "block";
    }

    function proceedToCheckout() {
      const { count, total } = getCartDetails();
      if (count === 0) {
        showToast("Pehle cart mein phone add karein!");
        return;
      }
      closeModal("cartModal");

      document.getElementById("checkoutTotal").textContent = formatINR(total);
      document.getElementById("qrPayAmount").textContent = formatINR(total);

      // Build UPI deep-link
      const upiUri = `upi://pay?pa=${encodeURIComponent(STORE_CONFIG.upiId)}&pn=${encodeURIComponent(STORE_CONFIG.shopName)}&am=${total}&cu=INR&tn=${encodeURIComponent("Mohan Mobile Order")}`;
      document.getElementById("upiDeepLinkBtn").href = upiUri;

      // Primary QR: Admin uploaded custom QR, otherwise 1000018759.jpg
      const qrImg = document.getElementById("checkoutQrImg");
      const qrFallback = document.getElementById("qrFallbackMsg");
      const dlBtn = document.getElementById("downloadQrBtn");
      const qrSrc = STORE_CONFIG.customQrDataUrl || "1000018759.jpg";

      qrImg.style.display = "block";
      qrFallback.style.display = "none";
      qrImg.src = qrSrc;
      dlBtn.href = qrSrc;

      openModal("checkoutModal");
    }

    function sendOrderOnWhatsApp() {
      const name = document.getElementById("custName").value.trim();
      const phone = document.getElementById("custPhone").value.trim();
      const address = document.getElementById("custAddress").value.trim();
      const utr = document.getElementById("custUtr").value.trim();

      if (!name || !phone || !address) {
        showToast("Name, Phone aur Delivery Address zaroori hai!");
        return;
      }

      const { items, total } = getCartDetails();
      const lines = items.map((i, idx) => `${idx + 1}. ${i.name} x${i.qty} = ${formatINR(i.price * i.qty)}`).join("\n");

      const msg = [
        `*New Online Order — ${STORE_CONFIG.shopName}*`,
        `------------------------`,
        lines,
        `------------------------`,
        `*Total Amount:* ${formatINR(total)}`,
        `*Payment Mode:* ONLINE PAYMENT ONLY (No COD)`,
        utr ? `*Payment UTR/Ref:* ${utr}` : `*Payment Status:* Paid / Screenshot Attached`,
        ``,
        `*Customer Details:*`,
        `Name: ${name}`,
        `Phone: ${phone}`,
        `Address: ${address}`
      ].join("\n");

      const waUrl = `https://wa.me/${STORE_CONFIG.whatsappNumber}?text=${encodeURIComponent(msg)}`;
      window.open(waUrl, "_blank");
      showToast("WhatsApp khul raha hai — Order bhej dein!");
    }

    // =========================================================================
    // 8. ADMIN MODE (DEFAULT PIN: 1234)
    // =========================================================================
    function toggleAdminAuth() {
      if (isAdminMode) {
        exitAdminMode();
      } else {
        document.getElementById("pinInput").value = "";
        openModal("pinModal");
      }
    }

    function verifyAdminPin() {
      const entered = document.getElementById("pinInput").value.trim();
      if (entered === String(STORE_CONFIG.adminPin)) {
        isAdminMode = true;
        closeModal("pinModal");
        document.getElementById("adminBanner").classList.add("active");
        renderProducts();
        showToast("Admin Mode Activated! 🛠️");
      } else {
        showToast("Galat PIN!");
      }
    }

    function exitAdminMode() {
      isAdminMode = false;
      document.getElementById("adminBanner").classList.remove("active");
      renderProducts();
      showToast("Admin Mode Closed");
    }

    function saveProductQuick(id) {
      const p = products.find(x => x.id === id);
      if (!p) return;
      const newName = document.getElementById(`ed-name-${id}`).value.trim();
      const newPrice = parseInt(document.getElementById(`ed-price-${id}`).value, 10);
      const newStock = document.getElementById(`ed-stock-${id}`).value === "true";

      if (!newName || isNaN(newPrice) || newPrice <= 0) {
        showToast("Valid Name aur Price daalein!");
        return;
      }
      p.name = newName;
      p.price = newPrice;
      p.stock = newStock;
      saveJson("mm_products_v1", products);
      updateCartUI();
      renderProducts();
      showToast(`${p.name} updated! ✅`);
    }

    function compressImage(file, maxW, quality, cb) {
      const reader = new FileReader();
      reader.onload = function (e) {
        const img = new Image();
        img.onload = function () {
          const canvas = document.createElement("canvas");
          let w = img.width, h = img.height;
          if (w > maxW) {
            h = Math.round((h * maxW) / w);
            w = maxW;
          }
          canvas.width = w;
          canvas.height = h;
          canvas.getContext("2d").drawImage(img, 0, 0, w, h);
          cb(canvas.toDataURL("image/jpeg", quality));
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(file);
    }

    function handleProductPhoto(event, id) {
      const file = event.target.files[0];
      if (!file) return;
      compressImage(file, 320, 0.78, dataUrl => {
        const p = products.find(x => x.id === id);
        if (!p) return;
        p.image = dataUrl;
        if (saveJson("mm_products_v1", products)) {
          renderProducts();
          showToast("Phone photo saved! 📷");
        }
      });
    }

    function saveProductUrl(id) {
      const url = document.getElementById(`ed-url-${id}`).value.trim();
      const p = products.find(x => x.id === id);
      if (!p || !url) return;
      p.image = url;
      saveJson("mm_products_v1", products);
      renderProducts();
      showToast("Photo URL set! ✅");
    }

    function resetProductPhoto(id) {
      const p = products.find(x => x.id === id);
      if (!p) return;
      delete p.image;
      saveJson("mm_products_v1", products);
      renderProducts();
      showToast("Default SVG photo restored.");
    }

    function openSettingsModal() {
      document.getElementById("setShopName").value = STORE_CONFIG.shopName;
      document.getElementById("setWhatsapp").value = STORE_CONFIG.whatsappNumber;
      document.getElementById("setUpiId").value = STORE_CONFIG.upiId;
      document.getElementById("setAdminPin").value = STORE_CONFIG.adminPin;
      document.getElementById("setQrPreview").src = STORE_CONFIG.customQrDataUrl || "1000018759.jpg";
      openModal("settingsModal");
    }

    function saveSettings() {
      STORE_CONFIG.shopName = document.getElementById("setShopName").value.trim() || "Mohan Mobile";
      const wa = document.getElementById("setWhatsapp").value.replace(/\D/g, "") || "19737504491";
      STORE_CONFIG.whatsappNumber = wa;
      STORE_CONFIG.whatsappDisplay = wa === "19737504491" ? "+1 (973) 750-4491" : "+" + wa;
      STORE_CONFIG.upiId = document.getElementById("setUpiId").value.trim() || "mohanmobile@upi";
      STORE_CONFIG.adminPin = document.getElementById("setAdminPin").value.trim() || "1234";
      saveJson("mm_config_v1", STORE_CONFIG);
      applyConfigToUI();
      closeModal("settingsModal");
      showToast("Settings saved! ✅");
    }

    function handleQrUpload(event) {
      const file = event.target.files[0];
      if (!file) return;
      compressImage(file, 480, 0.85, dataUrl => {
        STORE_CONFIG.customQrDataUrl = dataUrl;
        if (saveJson("mm_config_v1", STORE_CONFIG)) {
          document.getElementById("setQrPreview").src = dataUrl;
          showToast("New QR Scanner uploaded! ✅");
        }
      });
    }

    function resetQrToDefaultFile() {
      STORE_CONFIG.customQrDataUrl = "";
      saveJson("mm_config_v1", STORE_CONFIG);
      document.getElementById("setQrPreview").src = "1000018759.jpg";
      showToast("QR reset to 1000018759.jpg");
    }

    function resetToDefaults() {
      localStorage.removeItem("mm_products_v1");
      localStorage.removeItem("mm_config_v1");
      localStorage.removeItem("mm_theme_v1");
      STORE_CONFIG = JSON.parse(JSON.stringify(DEFAULT_CONFIG));
      products = JSON.parse(JSON.stringify(DEFAULT_PRODUCTS));
      activeTheme = JSON.parse(JSON.stringify(DEFAULT_THEME));
      applyTheme(activeTheme);
      applyConfigToUI();
      renderBrandChips();
      renderProducts();
      showToast("All settings & 50 phones reset to default!");
    }

    // =========================================================================
    // 9. THEME & BACKGROUND CUSTOMIZER
    // =========================================================================
    const PRESET_THEMES = {
      light:  { bg: "#f1f5f9", surface: "#ffffff", surfaceAlt: "#f8fafc", text: "#0f172a", muted: "#64748b", border: "#e2e8f0", accent: "#2874f0", accentHover: "#1d4ed8" },
      dark:   { bg: "#0f172a", surface: "#1e293b", surfaceAlt: "#0f172a", text: "#f8fafc", muted: "#94a3b8", border: "#334155", accent: "#38bdf8", accentHover: "#0284c7" },
      royal:  { bg: "#eff6ff", surface: "#ffffff", surfaceAlt: "#dbeafe", text: "#1e3a8a", muted: "#3b82f6", border: "#bfdbfe", accent: "#1d4ed8", accentHover: "#1e40af" },
      sunset: { bg: "#fffbeb", surface: "#ffffff", surfaceAlt: "#fef3c7", text: "#78350f", muted: "#b45309", border: "#fde68a", accent: "#d97706", accentHover: "#b45309" }
    };

    function applyTheme(t) {
      const r = document.documentElement.style;
      r.setProperty("--bg-color", t.bg);
      r.setProperty("--surface-color", t.surface);
      r.setProperty("--surface-alt", t.surfaceAlt);
      r.setProperty("--text-color", t.text);
      r.setProperty("--text-muted", t.muted);
      r.setProperty("--border-color", t.border);
      r.setProperty("--accent-color", t.accent);
      r.setProperty("--accent-hover", t.accentHover || t.accent);
      document.getElementById("customBgPicker").value = t.bg;
      document.getElementById("customAccentPicker").value = t.accent;
    }

    function applyPresetTheme(name) {
      activeTheme = { ...PRESET_THEMES[name], preset: name };
      applyTheme(activeTheme);
      saveJson("mm_theme_v1", activeTheme);
      showToast(`Theme changed to ${name.toUpperCase()}!`);
    }

    function applyCustomColors() {
      activeTheme.bg = document.getElementById("customBgPicker").value;
      activeTheme.accent = document.getElementById("customAccentPicker").value;
      activeTheme.accentHover = activeTheme.accent;
      applyTheme(activeTheme);
      saveJson("mm_theme_v1", activeTheme);
    }

    // =========================================================================
    // 10. MODAL HELPERS & INIT
    // =========================================================================
    // 10. MODAL HELPERS, OWNER SECRET UNLOCK & INIT
    // =========================================================================
    let ownerTapCount = 0;
    let ownerTapTimer = null;

    function unlockOwnerControls(showMsg = true) {
      if (!document.body.classList.contains("owner-unlocked")) {
        document.body.classList.add("owner-unlocked");
        if (showMsg) showToast("Owner mode unlocked");
      }
    }

    function initOwnerSecret() {
      try {
        const params = new URLSearchParams(window.location.search);
        if (params.get("owner") === "1") {
          unlockOwnerControls(true);
        }
      } catch (e) {}

      const trigger = document.getElementById("brandSecretTrigger");
      if (trigger) {
        trigger.addEventListener("click", () => {
          ownerTapCount += 1;
          clearTimeout(ownerTapTimer);
          if (ownerTapCount >= 5) {
            ownerTapCount = 0;
            unlockOwnerControls(true);
          } else {
            ownerTapTimer = setTimeout(() => {
              ownerTapCount = 0;
            }, 3000);
          }
        });
      }
    }

    function openModal(id) {
      document.getElementById(id).classList.add("open");
    }

    function closeModal(id) {
      document.getElementById(id).classList.remove("open");
    }

    // Close modal when clicking outside content
    document.querySelectorAll(".overlay").forEach(ov => {
      ov.addEventListener("click", e => {
        if (e.target === ov) ov.classList.remove("open");
      });
    });

    // Initialize Store
    window.addEventListener("DOMContentLoaded", () => {
      applyTheme(activeTheme);
      applyConfigToUI();
      renderBrandChips();
      renderProducts();
      updateCartUI();
      initOwnerSecret();
    });
  </script>
</body>
</html>
```
