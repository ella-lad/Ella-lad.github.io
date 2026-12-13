<!DOCTYPE html>
<html lang="en" data-theme="sunlit">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Warm Studio — Art Portfolio</title>

  <!-- Cozy Serif & Clean Sans Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;1,500&family=DM+Sans:wght@400;500;600&display=swap" rel="stylesheet">

  <style>
    /* =========================================
       COLOR THEMES (Sunlit Studio & Candlelight)
    ========================================= */
    :root,
    [data-theme="sunlit"] {
      --bg: #F4EDE2;
      --bg-glow: rgba(235, 195, 138, 0.35);
      --surface: #FAF6EE;
      --frame-mat: #FFFDF8;
      --text: #2F261F;
      --muted: #766658;
      --accent: #B85D3B;        /* Terracotta */
      --accent-soft: #E8D5C4;
      --sage: #6A7D65;          /* Muted Sage */
      --border: #E2D5C3;
      --shadow: 0 10px 28px rgba(64, 46, 30, 0.08);
      --shadow-hover: 0 16px 36px rgba(64, 46, 30, 0.14);
      --overlay: rgba(34, 26, 20, 0.88);
    }

    [data-theme="candlelight"] {
      --bg: #1B1714;
      --bg-glow: rgba(217, 130, 91, 0.14);
      --surface: #251F1B;
      --frame-mat: #2E2722;
      --text: #F2E8DC;
      --muted: #B09F8E;
      --accent: #D9825B;
      --accent-soft: #3D2E25;
      --sage: #8FA689;
      --border: #3B322B;
      --shadow: 0 12px 30px rgba(0, 0, 0, 0.35);
      --shadow-hover: 0 18px 40px rgba(0, 0, 0, 0.5);
      --overlay: rgba(12, 10, 8, 0.94);
    }

    /* =========================================
       BASE & PAPER TEXTURE
    ========================================= */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'DM Sans', system-ui, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      min-height: 100vh;
      transition: background-color 0.35s ease, color 0.35s ease;
      position: relative;
      overflow-x: hidden;
    }

    /* Ambient warm light glow */
    body::before {
      content: "";
      position: fixed;
      inset: 0;
      background: radial-gradient(circle at 15% 10%, var(--bg-glow), transparent 48%),
                  radial-gradient(circle at 85% 80%, var(--bg-glow), transparent 45%);
      pointer-events: none;
      z-index: -2;
    }

    /* Subtle paper grain overlay */
    body::after {
      content: "";
      position: fixed;
      inset: 0;
      opacity: 0.04;
      pointer-events: none;
      z-index: -1;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.8' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
    }

    h1, h2, h3, .serif {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-weight: 600;
      line-height: 1.15;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    button {
      font-family: inherit;
      cursor: pointer;
      border: none;
      background: none;
      color: inherit;
    }

    .container {
      width: min(1160px, 92%);
      margin: 0 auto;
    }

    /* =========================================
       HEADER & NAVIGATION
    ========================================= */
    header {
      position: sticky;
      top: 0;
      z-index: 40;
      backdrop-filter: blur(12px);
      background-color: color-mix(in srgb, var(--bg) 82%, transparent);
      border-bottom: 1px solid var(--border);
    }

    .nav-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 1rem 0;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .brand {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-size: 1.65rem;
      font-weight: 600;
      letter-spacing: 0.01em;
    }

    .brand span {
      color: var(--accent);
      font-style: italic;
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 1.5rem;
      font-size: 0.95rem;
      color: var(--muted);
    }

    .nav-links a:hover {
      color: var(--text);
    }

    .nav-actions {
      display: flex;
      align-items: center;
      gap: 0.65rem;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      padding: 0.55rem 1rem;
      border-radius: 999px;
      font-size: 0.88rem;
      font-weight: 500;
      transition: transform 0.2s ease, background-color 0.2s ease, border-color 0.2s ease;
    }

    .btn:hover {
      transform: translateY(-1px);
    }

    .btn-outline {
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
    }

    .btn-outline:hover {
      border-color: var(--accent);
    }

    .btn-accent {
      background: var(--accent);
      color: #FFFDF8;
    }

    .btn-accent:hover {
      filter: brightness(1.06);
    }

    /* =========================================
       HERO SECTION
    ========================================= */
    .hero {
      padding: 4.5rem 0 2.5rem;
      max-width: 720px;
    }

    .eyebrow {
      display: inline-block;
      font-size: 0.82rem;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      color: var(--sage);
      font-weight: 600;
      margin-bottom: 0.85rem;
    }

    .hero h1 {
      font-size: clamp(2.6rem, 5.5vw, 4.1rem);
      margin-bottom: 1rem;
    }

    .hero h1 em {
      color: var(--accent);
      font-style: italic;
    }

    .hero p {
      color: var(--muted);
      font-size: 1.08rem;
      max-width: 58ch;
    }

    /* =========================================
       FILTER BAR & GALLERY GRID
    ========================================= */
    .gallery-controls {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 1rem;
      margin: 2rem 0 1.75rem;
      padding-bottom: 1rem;
      border-bottom: 1px solid var(--border);
    }

    .filter-group {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .filter-btn {
      padding: 0.45rem 1rem;
      border-radius: 999px;
      font-size: 0.88rem;
      color: var(--muted);
      border: 1px solid transparent;
      transition: all 0.2s ease;
    }

    .filter-btn:hover {
      color: var(--text);
      background: var(--surface);
    }

    .filter-btn.active {
      background: var(--text);
      color: var(--bg);
    }

    .piece-count {
      font-size: 0.88rem;
      color: var(--muted);
    }

    .gallery-grid {
      columns: 3 300px;
      column-gap: 1.75rem;
    }

    /* Matted Picture-Frame Card */
    .art-card {
      break-inside: avoid;
      margin-bottom: 1.75rem;
      background: var(--frame-mat);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 14px 14px 16px;
      box-shadow: var(--shadow);
      cursor: pointer;
      transition: transform 0.28s ease, box-shadow 0.28s ease;
      position: relative;
    }

    .art-card:hover {
      transform: translateY(-4px);
      box-shadow: var(--shadow-hover);
    }

    .art-frame {
      width: 100%;
      border-radius: 5px;
      overflow: hidden;
      background: var(--surface);
      border: 1px solid rgba(0, 0, 0, 0.06);
      display: block;
    }

    .art-frame img,
    .art-frame svg {
      width: 100%;
      height: auto;
      display: block;
      transition: transform 0.45s ease;
    }

    .art-card:hover .art-frame img,
    .art-card:hover .art-frame svg {
      transform: scale(1.025);
    }

    .art-meta {
      padding-top: 0.9rem;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 0.75rem;
    }

    .art-title {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-size: 1.32rem;
      font-weight: 600;
      margin-bottom: 0.15rem;
    }

    .art-sub {
      font-size: 0.82rem;
      color: var(--muted);
    }

    .art-tag {
      font-size: 0.74rem;
      padding: 0.22rem 0.6rem;
      border-radius: 999px;
      background: var(--surface);
      border: 1px solid var(--border);
      color: var(--muted);
      white-space: nowrap;
    }

    .remove-btn {
      position: absolute;
      top: 22px;
      right: 22px;
      background: rgba(34, 26, 20, 0.8);
      color: #FFFDF8;
      font-size: 0.75rem;
      padding: 0.28rem 0.65rem;
      border-radius: 999px;
      z-index: 2;
    }

    .remove-btn:hover {
      background: #A93E2B;
    }

    /* =========================================
       ABOUT & CONNECT SECTIONS
    ========================================= */
    .section {
      padding: 4.5rem 0;
      border-top: 1px solid var(--border);
      margin-top: 3rem;
    }

    .two-col {
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 3rem;
      align-items: start;
    }

    .section h2 {
      font-size: clamp(2rem, 3.8vw, 2.8rem);
      margin-bottom: 1rem;
    }

    .section p {
      color: var(--muted);
      margin-bottom: 1rem;
    }

    .studio-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.75rem;
      box-shadow: var(--shadow);
    }

    .studio-card h3 {
      font-size: 1.5rem;
      margin-bottom: 0.9rem;
    }

    .pill-list {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .pill {
      padding: 0.35rem 0.8rem;
      border-radius: 999px;
      font-size: 0.84rem;
      background: var(--bg);
      border: 1px solid var(--border);
      color: var(--text);
    }

    /* Guestbook / Say Hello Form */
    .note-form {
      display: flex;
      flex-direction: column;
      gap: 0.9rem;
    }

    .note-form label {
      font-size: 0.85rem;
      font-weight: 500;
      display: block;
      margin-bottom: 0.3rem;
    }

    .note-form input,
    .note-form textarea {
      width: 100%;
      padding: 0.7rem 0.85rem;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      font-family: inherit;
      font-size: 0.95rem;
    }

    .note-form input:focus,
    .note-form textarea:focus {
      outline: none;
      border-color: var(--accent);
    }

    .form-status {
      font-size: 0.9rem;
      color: var(--sage);
      min-height: 1.2rem;
    }

    footer {
      border-top: 1px solid var(--border);
      padding: 2rem 0 3rem;
      text-align: center;
      color: var(--muted);
      font-size: 0.88rem;
    }

    /* =========================================
       LIGHTBOX VIEWER
    ========================================= */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: var(--overlay);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 1.5rem;
      z-index: 100;
      backdrop-filter: blur(6px);
    }

    .modal-backdrop.open {
      display: flex;
    }

    .lightbox-shell {
      width: min(1060px, 96vw);
      max-height: 92vh;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      overflow: hidden;
      display: grid;
      grid-template-columns: 1.35fr 0.65fr;
      position: relative;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.45);
    }

    /* Wall View hides sidebar so art takes center stage */
    .lightbox-shell.wall-view {
      grid-template-columns: 1fr;
      width: min(920px, 94vw);
    }

    .lightbox-shell.wall-view .lightbox-info {
      display: none;
    }

    .lightbox-stage {
      background: var(--bg);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 2rem;
      position: relative;
      min-height: 360px;
      max-height: 90vh;
    }

    .lightbox-artwork {
      background: var(--frame-mat);
      padding: 14px;
      border-radius: 6px;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.22);
      max-width: 100%;
      max-height: 78vh;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .lightbox-artwork img,
    .lightbox-artwork svg {
      max-width: 100%;
      max-height: 72vh;
      width: auto;
      height: auto;
      display: block;
      border-radius: 3px;
    }

    .lightbox-info {
      padding: 2rem 1.75rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      border-left: 1px solid var(--border);
      overflow-y: auto;
    }

    .lightbox-info h3 {
      font-size: 2rem;
      margin-bottom: 0.35rem;
    }

    .lightbox-details {
      font-size: 0.88rem;
      color: var(--accent);
      margin-bottom: 1.25rem;
    }

    .lightbox-desc {
      color: var(--muted);
      font-size: 0.96rem;
      margin-bottom: 1.5rem;
    }

    .lightbox-toolbar {
      position: absolute;
      top: 1rem;
      right: 1rem;
      display: flex;
      gap: 0.5rem;
      z-index: 5;
    }

    .icon-pill {
      padding: 0.4rem 0.8rem;
      border-radius: 999px;
      font-size: 0.82rem;
      background: var(--surface);
      border: 1px solid var(--border);
      color: var(--text);
    }

    .icon-pill:hover {
      border-color: var(--accent);
    }

    .nav-arrow {
      position: absolute;
      top: 50%;
      transform: translateY(-50%);
      width: 40px;
      height: 40px;
      border-radius: 50%;
      background: var(--surface);
      border: 1px solid var(--border);
      font-size: 1.2rem;
      display: grid;
      place-items: center;
      color: var(--text);
    }

    .nav-arrow:hover {
      border-color: var(--accent);
    }

    .nav-prev { left: 0.9rem; }
    .nav-next { right: 0.9rem; }

    /* =========================================
       PREVIEW UPLOAD MODAL
    ========================================= */
    .upload-dialog {
      width: min(480px, 94vw);
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 1.75rem;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.4);
    }

    .upload-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 1rem;
    }

    .dropzone {
      border: 2px dashed var(--border);
      border-radius: 10px;
      padding: 1.75rem 1rem;
      text-align: center;
      background: var(--bg);
      color: var(--muted);
      margin-bottom: 1rem;
      cursor: pointer;
      transition: border-color 0.2s ease;
    }

    .dropzone.dragover {
      border-color: var(--accent);
    }

    .upload-fields {
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
    }

    .upload-fields input,
    .upload-fields select,
    .upload-fields textarea {
      width: 100%;
      padding: 0.65rem 0.8rem;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      font-family: inherit;
    }

    @media (max-width: 820px) {
      .two-col,
      .lightbox-shell {
        grid-template-columns: 1fr;
      }

      .lightbox-info {
        border-left: none;
        border-top: 1px solid var(--border);
      }

      .nav-links {
        display: none;
      }
    }
  </style>
</head>
<body>

  <!-- ================= HEADER ================= -->
  <header>
    <div class="container nav-bar">
      <!-- EDIT: Put your name or studio name here -->
      <a href="#top" class="brand">Warm <span>Studio</span></a>

      <nav class="nav-links" aria-label="Primary">
        <a href="#gallery">Gallery</a>
        <a href="#about">About</a>
        <a href="#connect">Say Hello</a>
      </nav>

      <div class="nav-actions">
        <button class="btn btn-outline" id="themeToggle" type="button" aria-label="Switch theme">
          🌙 Candlelight
        </button>
        <button class="btn btn-accent" id="openUploadBtn" type="button">
          + Preview Art
        </button>
      </div>
    </div>
  </header>

  <main id="top" class="container">

    <!-- ================= HERO ================= -->
    <section class="hero">
      <span class="eyebrow">Personal Art Archive</span>
      <h1>Quiet studies, warm light, and <em>things made by hand.</em></h1>
      <p>
        A cozy corner of the internet to gather my paintings, sketches, and digital experiments—just to share and enjoy, with nothing for sale.
      </p>
    </section>

    <!-- ================= GALLERY ================= -->
    <section id="gallery" aria-label="Artwork Gallery">
      <div class="gallery-controls">
        <div class="filter-group" id="filterButtons">
          <button class="filter-btn active" data-filter="All">All</button>
          <button class="filter-btn" data-filter="Paintings">Paintings</button>
          <button class="filter-btn" data-filter="Digital">Digital</button>
          <button class="filter-btn" data-filter="Drawings">Drawings</button>
          <button class="filter-btn" data-filter="Mixed Media">Mixed Media</button>
        </div>
        <span class="piece-count" id="pieceCount">8 pieces</span>
      </div>

      <div class="gallery-grid" id="galleryGrid"></div>
    </section>

    <!-- ================= ABOUT ================= -->
    <section id="about" class="section">
      <div class="two-col">
        <div>
          <span class="eyebrow">About the Artist</span>
          <h2>A sketchbook brought to the web.</h2>
          <!-- EDIT: Replace this bio with your own story -->
          <p>
            Hi! I make art to slow down, pay attention to light and color, and explore ideas that catch my eye. Most pieces start as loose pencil sketches or quick color studies before turning into finished paintings or digital illustrations.
          </p>
          <p>
            This site is purely a personal gallery and creative archive—built as a calm space to document what I am working on over time.
          </p>
        </div>

        <div class="studio-card">
          <h3>Mediums Explored</h3>
          <div class="pill-list">
            <span class="pill">Gouache &amp; Watercolor</span>
            <span class="pill">Digital Illustration</span>
            <span class="pill">Graphite &amp; Ink</span>
            <span class="pill">Color Studies</span>
            <span class="pill">Oil Pastel</span>
            <span class="pill">Paper Collage</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ================= CONNECT ================= -->
    <section id="connect" class="section">
      <div class="two-col">
        <div>
          <span class="eyebrow">Guestbook</span>
          <h2>Say hello.</h2>
          <p>
            Have a favorite piece, want to talk about art, or just stopping by? Leave a friendly note in the studio guestbook below.
          </p>
        </div>

        <div class="studio-card">
          <form class="note-form" id="guestbookForm">
            <div>
              <label for="visitorName">Your Name</label>
              <input type="text" id="visitorName" placeholder="Alex" required />
            </div>
            <div>
              <label for="visitorNote">Your Note</label>
              <textarea id="visitorNote" rows="3" placeholder="Loved the warm colors in the autumn hills study..." required></textarea>
            </div>
            <button type="submit" class="btn btn-accent" style="align-self: flex-start;">Leave a Note</button>
            <p class="form-status" id="formStatus" role="status"></p>
          </form>
        </div>
      </div>
    </section>

  </main>

  <footer>
    <div class="container">
      <!-- EDIT: Put your name here -->
      <p>Made with care &bull; Personal Art Showcase &bull; 2026</p>
    </div>
  </footer>

  <!-- ================= LIGHTBOX MODAL ================= -->
  <div class="modal-backdrop" id="lightboxModal" role="dialog" aria-modal="true" aria-label="Artwork viewer">
    <div class="lightbox-shell" id="lightboxShell">
      <div class="lightbox-toolbar">
        <button class="icon-pill" id="wallViewBtn" type="button">Wall View</button>
        <button class="icon-pill" id="closeLightboxBtn" type="button">Close &times;</button>
      </div>

      <div class="lightbox-stage">
        <button class="nav-arrow nav-prev" id="prevArtBtn" type="button" aria-label="Previous artwork">&#8249;</button>
        <div class="lightbox-artwork" id="lightboxArtwork"></div>
        <button class="nav-arrow nav-next" id="nextArtBtn" type="button" aria-label="Next artwork">&#8250;</button>
      </div>

      <aside class="lightbox-info">
        <div>
          <h3 id="lightboxTitle">Title</h3>
          <p class="lightbox-details" id="lightboxDetails">Medium &bull; Year</p>
          <p class="lightbox-desc" id="lightboxDesc">Description</p>
        </div>
        <p class="art-sub">Tip: Use &larr; / &rarr; arrow keys to browse or Esc to close.</p>
      </aside>
    </div>
  </div>

  <!-- ================= UPLOAD PREVIEW MODAL ================= -->
  <div class="modal-backdrop" id="uploadModal" role="dialog" aria-modal="true" aria-label="Preview your own art">
    <div class="upload-dialog">
      <div class="upload-header">
        <h3 class="serif" style="font-size: 1.7rem;">Preview Your Art</h3>
        <button class="icon-pill" id="closeUploadBtn" type="button">&times;</button>
      </div>

      <p class="art-sub" style="margin-bottom: 1rem;">
        Test how your own images look in the gallery right now. (To make them permanent on GitHub, add your files to an <code>images/</code> folder and update the list in the code.)
      </p>

      <div class="dropzone" id="dropzone">
        <p id="dropzoneText">Drop an image here or click to choose a file</p>
        <input type="file" id="fileInput" accept="image/*" hidden />
      </div>

      <form class="upload-fields" id="uploadForm">
        <input type="text" id="artTitleInput" placeholder="Artwork Title" required />
        <select id="artCategoryInput">
          <option value="Paintings">Paintings</option>
          <option value="Digital">Digital</option>
          <option value="Drawings">Drawings</option>
          <option value="Mixed Media">Mixed Media</option>
        </select>
        <input type="text" id="artMediumInput" placeholder="Medium (e.g., Gouache on paper, Procreate)" />
        <textarea id="artDescInput" rows="2" placeholder="Short note about this piece..."></textarea>
        <button type="submit" class="btn btn-accent">Add to Gallery</button>
      </form>
    </div>
  </div>

  <script>
    /* ============================================================
       ARTWORK DATA
       ------------------------------------------------------------
       HOW TO ADD YOUR OWN PERMANENT ART ON GITHUB:
       1. Create a folder called "images" next to this index.html file.
       2. Put your artwork files in it (example: images/painting1.jpg).
       3. Replace or add an entry below using:
            imageUrl: "images/painting1.jpg"
       When imageUrl is provided, it displays your real image instead
       of the built-in placeholder SVG!
    ============================================================ */
    const artworks = [
      {
        id: 1,
        title: "Morning Chamomile",
        category: "Paintings",
        medium: "Gouache on cold-press paper",
        year: "2026",
        description: "A quick sunlit still life painted while waiting for tea to cool on a Sunday morning.",
        imageUrl: "", // Example: "images/morning-chamomile.jpg"
        svg: `<svg viewBox="0 0 400 480" xmlns="http://www.w3.org/2000/svg">
          <rect width="400" height="480" fill="#EFE2CE"/>
          <polygon points="0,0 260,0 130,480 0,480" fill="#F8EEDB" opacity="0.7"/>
          <rect y="330" width="400" height="150" fill="#C9A882"/>
          <ellipse cx="205" cy="365" rx="95" ry="20" fill="#A37F5C" opacity="0.45"/>
          <path d="M125 245 Q125 355 205 355 Q285 355 285 245 Z" fill="#C46A47"/>
          <ellipse cx="205" cy="245" rx="80" ry="18" fill="#8E472D"/>
          <ellipse cx="205" cy="247" rx="68" ry="12" fill="#D8A24A"/>
          <path d="M282 268 C322 268 322 325 275 325" fill="none" stroke="#C46A47" stroke-width="14" stroke-linecap="round"/>
          <path d="M175 210 Q162 175 182 145 M210 205 Q225 168 205 130 M240 212 Q255 180 238 152" fill="none" stroke="#FFFDF8" stroke-width="5" stroke-linecap="round" opacity="0.7"/>
        </svg>`
      },
      {
        id: 2,
        title: "Golden Hills at Dusk",
        category: "Paintings",
        medium: "Acrylic on wood panel",
        year: "2026",
        description: "Warm ochre fields fading into sage ridges right before the sun dips below the horizon.",
        imageUrl: "",
        svg: `<svg viewBox="0 0 460 340" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="sky1" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#E8B88A"/>
              <stop offset="100%" stop-color="#F6E1C3"/>
            </linearGradient>
          </defs>
          <rect width="460" height="340" fill="url(#sky1)"/>
          <circle cx="330" cy="115" r="42" fill="#FFF2D6"/>
          <path d="M0 205 Q120 150 240 195 T460 175 L460 340 L0 340 Z" fill="#8C997B"/>
          <path d="M0 240 Q150 185 310 245 T460 225 L460 340 L0 340 Z" fill="#C48752"/>
          <path d="M0 280 Q180 245 460 295 L460 340 L0 340 Z" fill="#7B4B33"/>
        </svg>`
      },
      {
        id: 3,
        title: "Rainy Sill & Pothos",
        category: "Digital",
        medium: "Digital Illustration",
        year: "2025",
        description: "Soft afternoon rain outside the apartment window with trailing houseplants keeping the room cozy.",
        imageUrl: "",
        svg: `<svg viewBox="0 0 400 500" xmlns="http://www.w3.org/2000/svg">
          <rect width="400" height="500" fill="#5D6E6B"/>
          <rect x="34" y="34" width="332" height="360" fill="#7B8E8A" stroke="#F4EDE2" stroke-width="16"/>
          <line x1="200" y1="34" x2="200" y2="394" stroke="#F4EDE2" stroke-width="10"/>
          <line x1="34" y1="214" x2="366" y2="214" stroke="#F4EDE2" stroke-width="10"/>
          <g stroke="#DCE5E2" stroke-width="2.5" opacity="0.6" stroke-linecap="round">
            <line x1="85" y1="70" x2="72" y2="110"/><line x1="140" y1="120" x2="128" y2="165"/>
            <line x1="265" y1="85" x2="252" y2="130"/><line x1="310" y1="150" x2="298" y2="190"/>
            <line x1="115" y1="250" x2="104" y2="292"/><line x1="280" y1="260" x2="268" y2="305"/>
          </g>
          <rect y="390" width="400" height="110" fill="#D5B996"/>
          <polygon points="150,390 250,390 236,320 164,320" fill="#B85D3B"/>
          <ellipse cx="170" cy="300" rx="28" ry="16" transform="rotate(-25 170 300)" fill="#4D6B4F"/>
          <ellipse cx="228" cy="296" rx="30" ry="16" transform="rotate(20 228 296)" fill="#638563"/>
          <ellipse cx="200" cy="276" rx="22" ry="30" fill="#739871"/>
        </svg>`
      },
      {
        id: 4,
        title: "Pressed Fern Study",
        category: "Drawings",
        medium: "Sepia fineliner on toned paper",
        year: "2026",
        description: "A slow ink study focusing on contour lines and delicate leaf symmetry.",
        imageUrl: "",
        svg: `<svg viewBox="0 0 400 460" xmlns="http://www.w3.org/2000/svg">
          <rect width="400" height="460" fill="#F2E7D5"/>
          <rect x="24" y="24" width="352" height="412" fill="none" stroke="#C8B69E" stroke-width="1.5"/>
          <path d="M200 405 Q195 240 212 75" fill="none" stroke="#4F3D2F" stroke-width="3.5" stroke-linecap="round"/>
          <g fill="#6B7F66" opacity="0.9">
            <ellipse cx="165" cy="340" rx="38" ry="11" transform="rotate(-22 165 340)"/>
            <ellipse cx="235" cy="330" rx="38" ry="11" transform="rotate(20 235 330)"/>
            <ellipse cx="162" cy="285" rx="42" ry="11" transform="rotate(-24 162 285)"/>
            <ellipse cx="238" cy="275" rx="42" ry="11" transform="rotate(22 238 275)"/>
            <ellipse cx="168" cy="230" rx="36" ry="10" transform="rotate(-26 168 230)"/>
            <ellipse cx="235" cy="220" rx="36" ry="10" transform="rotate(24 235 220)"/>
            <ellipse cx="176" cy="175" rx="30" ry="9" transform="rotate(-28 176 175)"/>
            <ellipse cx="232" cy="166" rx="30" ry="9" transform="rotate(26 232 166)"/>
            <ellipse cx="186" cy="126" rx="22" ry="7" transform="rotate(-30 186 126)"/>
            <ellipse cx="226" cy="120" rx="22" ry="7" transform="rotate(28 226 120)"/>
          </g>
        </svg>`
      },
      {
        id: 5,
        title: "Lantern Cabin",
        category: "Digital",
        medium: "Procreate brush study",
        year: "2025",
        description: "Warm amber windows glowing against a cool twilight pine forest.",
        imageUrl: "",
        svg: `<svg viewBox="0 0 460 360" xmlns="http://www.w3.org/2000/svg">
          <rect width="460" height="360" fill="#2A343B"/>
          <circle cx="95" cy="82" r="24" fill="#F4DFB6" opacity="0.9"/>
          <polygon points="45,270 95,150 145,270" fill="#1E282B"/>
          <polygon points="325,270 380,135 435,270" fill="#1E282B"/>
          <rect y="265" width="460" height="95" fill="#1D2426"/>
          <rect x="160" y="195" width="140" height="82" fill="#5A3F32"/>
          <polygon points="142,198 230,132 318,198" fill="#3B2922"/>
          <rect x="184" y="218" width="34" height="32" rx="3" fill="#F4B95F"/>
          <rect x="242" y="218" width="34" height="32" rx="3" fill="#F4B95F"/>
          <ellipse cx="230" cy="285" rx="80" ry="14" fill="#F4B95F" opacity="0.22"/>
        </svg>`
      },
      {
        id: 6,
        title: "Terracotta Arches",
        category: "Mixed Media",
        medium: "Cut paper collage & pastel",
        year: "2026",
        description: "Playing with balance, warm earth pigments, and handmade textured cardstock.",
        imageUrl: "",
        svg: `<svg viewBox="0 0 400 460" xmlns="http://www.w3.org/2000/svg">
          <rect width="400" height="460" fill="#F6ECDD"/>
          <path d="M85 410 L85 205 A115 115 0 0 1 315 205 L315 410 Z" fill="#D99B66"/>
          <path d="M135 410 L135 255 A65 65 0 0 1 265 255 L265 410 Z" fill="#B85D3B"/>
          <circle cx="290" cy="115" r="46" fill="#6A7D65"/>
          <line x1="65" y1="355" x2="335" y2="355" stroke="#2F261F" stroke-width="3"/>
        </svg>`
      },
      {
        id: 7,
        title: "Reading Corner",
        category: "Drawings",
        medium: "Colored pencil & warm ink",
        year: "2025",
        description: "Stacked paperbacks, a floor lamp, and a quiet evening corner.",
        imageUrl: "",
        svg: `<svg viewBox="0 0 420 420" xmlns="http://www.w3.org/2000/svg">
          <rect width="420" height="420" fill="#E9DCC8"/>
          <polygon points="210,120 95,380 325,380" fill="#F9E5B4" opacity="0.55"/>
          <line x1="210" y1="125" x2="210" y2="355" stroke="#4A3A2E" stroke-width="6"/>
          <polygon points="168,125 252,125 236,75 184,75" fill="#C9734B"/>
          <rect x="112" y="325" width="95" height="24" rx="4" fill="#6A7D65"/>
          <rect x="122" y="301" width="82" height="24" rx="4" fill="#B85D3B"/>
          <rect x="130" y="279" width="70" height="22" rx="4" fill="#D4A359"/>
          <rect y="350" width="420" height="70" fill="#C7AE8F"/>
        </svg>`
      },
      {
        id: 8,
        title: "Misty Pines",
        category: "Mixed Media",
        medium: "Watercolor wash & charcoal",
        year: "2026",
        description: "Layered washes capturing early fog drifting through evergreens.",
        imageUrl: "",
        svg: `<svg viewBox="0 0 460 350" xmlns="http://www.w3.org/2000/svg">
          <rect width="460" height="350" fill="#EAE5DA"/>
          <rect y="140" width="460" height="90" fill="#D5DACF" opacity="0.65"/>
          <g fill="#7A8C7B" opacity="0.55">
            <polygon points="50,280 95,115 140,280"/>
            <polygon points="145,280 198,95 250,280"/>
            <polygon points="275,280 328,120 380,280"/>
          </g>
          <g fill="#455649">
            <polygon points="85,350 140,175 195,350"/>
            <polygon points="210,350 272,155 335,350"/>
            <polygon points="325,350 385,190 445,350"/>
          </g>
          <rect y="285" width="460" height="65" fill="#EAE5DA" opacity="0.45"/>
        </svg>`
      }
    ];

    /* ============================================================
       STATE & ELEMENTS
    ============================================================ */
    let activeFilter = "All";
    let currentLightboxIndex = 0;
    let uploadedDataUrl = "";

    const galleryGrid = document.getElementById("galleryGrid");
    const pieceCount = document.getElementById("pieceCount");
    const filterButtons = document.querySelectorAll(".filter-btn");

    // Lightbox elements
    const lightboxModal = document.getElementById("lightboxModal");
    const lightboxShell = document.getElementById("lightboxShell");
    const lightboxArtwork = document.getElementById("lightboxArtwork");
    const lightboxTitle = document.getElementById("lightboxTitle");
    const lightboxDetails = document.getElementById("lightboxDetails");
    const lightboxDesc = document.getElementById("lightboxDesc");
    const wallViewBtn = document.getElementById("wallViewBtn");

    // Upload modal elements
    const uploadModal = document.getElementById("uploadModal");
    const dropzone = document.getElementById("dropzone");
    const dropzoneText = document.getElementById("dropzoneText");
    const fileInput = document.getElementById("fileInput");

    /* ============================================================
       RENDER GALLERY
    ============================================================ */
    function getFilteredArtworks() {
      if (activeFilter === "All") return artworks;
      return artworks.filter((item) => item.category === activeFilter);
    }

    function renderGallery() {
      const list = getFilteredArtworks();
      pieceCount.textContent = `${list.length} ${list.length === 1 ? "piece" : "pieces"}`;
      galleryGrid.innerHTML = "";

      list.forEach((art, index) => {
        const card = document.createElement("article");
        card.className = "art-card";
        card.tabIndex = 0;

        const mediaHtml = art.imageUrl
          ? `<img src="${art.imageUrl}" alt="${art.title}" loading="lazy" />`
          : art.svg;

        const removeHtml = art.isLocalPreview
          ? `<button class="remove-btn" type="button" data-id="${art.id}">Remove</button>`
          : "";

        card.innerHTML = `
          ${removeHtml}
          <div class="art-frame">${mediaHtml}</div>
          <div class="art-meta">
            <div>
              <h3 class="art-title">${art.title}</h3>
              <p class="art-sub">${art.medium} &bull; ${art.year}</p>
            </div>
            <span class="art-tag">${art.category}</span>
          </div>
        `;

        card.addEventListener("click", (e) => {
          if (e.target.classList.contains("remove-btn")) {
            e.stopPropagation();
            removeArtwork(art.id);
            return;
          }
          openLightbox(index);
        });

        card.addEventListener("keydown", (e) => {
          if (e.key === "Enter" || e.key === " ") {
            e.preventDefault();
            openLightbox(index);
          }
        });

        galleryGrid.appendChild(card);
      });
    }

    function removeArtwork(id) {
      const idx = artworks.findIndex((item) => item.id === id);
      if (idx !== -1) {
        artworks.splice(idx, 1);
        renderGallery();
      }
    }

    /* ============================================================
       FILTERING
    ============================================================ */
    filterButtons.forEach((btn) => {
      btn.addEventListener("click", () => {
        filterButtons.forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");
        activeFilter = btn.dataset.filter;
        renderGallery();
      });
    });

    /* ============================================================
       LIGHTBOX & WALL VIEW
    ============================================================ */
    function openLightbox(index) {
      currentLightboxIndex = index;
      updateLightbox();
      lightboxModal.classList.add("open");
      document.body.style.overflow = "hidden";
    }

    function closeLightbox() {
      lightboxModal.classList.remove("open");
      lightboxShell.classList.remove("wall-view");
      wallViewBtn.textContent = "Wall View";
      document.body.style.overflow = "";
    }

    function updateLightbox() {
      const list = getFilteredArtworks();
      const art = list[currentLightboxIndex];
      if (!art) return;

      lightboxArtwork.innerHTML = art.imageUrl
        ? `<img src="${art.imageUrl}" alt="${art.title}" />`
        : art.svg;

      lightboxTitle.textContent = art.title;
      lightboxDetails.textContent = `${art.medium} • ${art.year} • ${art.category}`;
      lightboxDesc.textContent = art.description || "Personal studio piece.";
    }

    function stepLightbox(direction) {
      const list = getFilteredArtworks();
      currentLightboxIndex = (currentLightboxIndex + direction + list.length) % list.length;
      updateLightbox();
    }

    document.getElementById("closeLightboxBtn").addEventListener("click", closeLightbox);
    document.getElementById("prevArtBtn").addEventListener("click", () => stepLightbox(-1));
    document.getElementById("nextArtBtn").addEventListener("click", () => stepLightbox(1));

    wallViewBtn.addEventListener("click", () => {
      const isWall = lightboxShell.classList.toggle("wall-view");
      wallViewBtn.textContent = isWall ? "Show Notes" : "Wall View";
    });

    lightboxModal.addEventListener("click", (e) => {
      if (e.target === lightboxModal) closeLightbox();
    });

    document.addEventListener("keydown", (e) => {
      if (!lightboxModal.classList.contains("open")) return;
      if (e.key === "Escape") closeLightbox();
      if (e.key === "ArrowRight") stepLightbox(1);
      if (e.key === "ArrowLeft") stepLightbox(-1);
    });

    /* ============================================================
       THEME TOGGLE (Sunlit Studio / Candlelight)
    ============================================================ */
    const themeToggle = document.getElementById("themeToggle");
