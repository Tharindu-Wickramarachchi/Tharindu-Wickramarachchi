<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tharindu-Wickramarachchi / README.md — Previewer</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Fira Code for Hero & Raw Markdown -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <style>
    /* =====================================================================
       GITHUB DESIGN TOKENS (Dark Default + Light Mode)
    ===================================================================== */
    :root {
      --gh-font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", "Noto Sans", Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji";
      --gh-font-mono: "Fira Code", ui-monospace, SFMono-Regular, SF Mono, Menlo, Consolas, monospace;

      /* Dark Mode (Default) */
      --bg-canvas: #010409;
      --bg-page: #0d1117;
      --bg-card: #0d1117;
      --bg-subtle: #161b22;
      --bg-inset: #010409;
      --bg-hover: #21262d;
      --border-default: #30363d;
      --border-muted: #21262d;
      --text-primary: #e6edf3;
      --text-secondary: #8d96a0;
      --text-muted: #7d8590;
      --accent: #38bdf8;
      --accent-soft: rgba(56, 189, 248, 0.12);
      --accent-border: rgba(56, 189, 248, 0.35);
      --link-color: #38bdf8;
      --btn-bg: #21262d;
      --btn-border: #363b42;
      --btn-hover: #30363d;
      --table-stripe: #161b22;
      --code-bg: rgba(110, 118, 129, 0.25);
      --badge-slate: #1e293b;
      --badge-text: #f8fafc;
      --shadow-card: 0 8px 24px rgba(1, 4, 9, 0.45);
    }

    html[data-theme="light"] {
      --bg-canvas: #f6f8fa;
      --bg-page: #ffffff;
      --bg-card: #ffffff;
      --bg-subtle: #f6f8fa;
      --bg-inset: #f6f8fa;
      --bg-hover: #eaeef2;
      --border-default: #d0d7de;
      --border-muted: #d8dee4;
      --text-primary: #1f2328;
      --text-secondary: #656d76;
      --text-muted: #59636e;
      --accent: #0284c7;
      --accent-soft: rgba(2, 132, 199, 0.1);
      --accent-border: rgba(2, 132, 199, 0.35);
      --link-color: #0284c7;
      --btn-bg: #f6f8fa;
      --btn-border: #d0d7de;
      --btn-hover: #eef1f4;
      --table-stripe: #f6f8fa;
      --code-bg: rgba(175, 184, 193, 0.2);
      --badge-slate: #e2e8f0;
      --badge-text: #0f172a;
      --shadow-card: 0 8px 24px rgba(140, 149, 159, 0.18);
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: var(--gh-font-sans);
      background-color: var(--bg-canvas);
      color: var(--text-primary);
      transition: background-color 0.22s ease, color 0.22s ease;
      -webkit-font-smoothing: antialiased;
    }

    /* Smooth Surface Transitions */
    .surface-transition {
      transition: background-color 0.22s ease, border-color 0.22s ease, color 0.22s ease, box-shadow 0.22s ease;
    }

    /* Toolbar Styles */
    .gh-toolbar {
      background-color: var(--bg-subtle);
      border-bottom: 1px solid var(--border-default);
    }

    .gh-btn {
      background-color: var(--btn-bg);
      border: 1px solid var(--btn-border);
      color: var(--text-primary);
      border-radius: 6px;
      font-size: 13px;
      font-weight: 500;
      padding: 5px 12px;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      cursor: pointer;
      transition: background-color 0.15s ease, border-color 0.15s ease, color 0.15s ease, transform 0.1s ease;
      white-space: nowrap;
    }

    .gh-btn:hover {
      background-color: var(--btn-hover);
      border-color: var(--text-secondary);
    }

    .gh-btn:active {
      transform: scale(0.98);
    }

    .gh-segmented {
      display: inline-flex;
      border: 1px solid var(--border-default);
      border-radius: 6px;
      overflow: hidden;
      background-color: var(--bg-page);
    }

    .gh-seg-btn {
      padding: 5px 11px;
      font-size: 12.5px;
      font-weight: 500;
      color: var(--text-secondary);
      background: transparent;
      border: none;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: background-color 0.15s ease, color 0.15s ease;
    }

    .gh-seg-btn + .gh-seg-btn {
      border-left: 1px solid var(--border-default);
    }

    .gh-seg-btn:hover {
      color: var(--text-primary);
      background-color: var(--bg-hover);
    }

    .gh-seg-btn.active {
      background-color: var(--accent-soft);
      color: var(--accent);
      font-weight: 600;
    }

    /* Main Profile Container */
    .preview-stage {
      background-color: var(--bg-page);
      border: 1px solid var(--border-default);
      border-radius: 8px;
      box-shadow: var(--shadow-card);
      margin: 0 auto;
      transition: width 0.3s cubic-bezier(0.22, 1, 0.36, 1), background-color 0.22s ease, border-color 0.22s ease;
    }

    .preview-stage.mobile-frame {
      width: 390px;
      max-width: 100%;
      border-radius: 22px;
      border-width: 2px;
      overflow: hidden;
    }

    .preview-stage.desktop-frame {
      width: 100%;
      max-width: 1180px;
    }

    /* Sidebar Avatar */
    .avatar-circle {
      background: linear-gradient(135deg, #0f172a 0%, #1e3a8a 45%, #0284c7 85%, #38bdf8 100%);
      border: 2px solid var(--border-default);
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #f8fafc;
      font-weight: 700;
      letter-spacing: -0.04em;
      box-shadow: inset 0 0 24px rgba(56, 189, 248, 0.2);
    }

    /* README Card */
    .readme-card {
      background-color: var(--bg-card);
      border: 1px solid var(--border-default);
      border-radius: 6px;
      overflow: hidden;
    }

    .readme-header {
      padding: 10px 16px;
      border-bottom: 1px solid var(--border-muted);
      background-color: var(--bg-card);
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 12px;
      color: var(--text-primary);
    }

    /* Markdown Typography inside README */
    .markdown-body {
      font-family: var(--gh-font-sans);
      font-size: 15px;
      line-height: 1.6;
      color: var(--text-primary);
      word-wrap: break-word;
    }

    .markdown-body h3 {
      font-size: 1.25em;
      font-weight: 600;
      margin-top: 24px;
      margin-bottom: 12px;
      padding-bottom: 0.3em;
      border-bottom: 1px solid var(--border-muted);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .markdown-body p {
      margin-top: 0;
      margin-bottom: 14px;
    }

    .markdown-body ul {
      padding-left: 1.6em;
      margin-top: 0;
      margin-bottom: 16px;
      list-style-type: disc;
    }

    .markdown-body li {
      margin-bottom: 7px;
    }

    .markdown-body code {
      font-family: var(--gh-font-mono);
      font-size: 85%;
      background-color: var(--code-bg);
      padding: 0.18em 0.42em;
      border-radius: 5px;
      color: var(--text-primary);
    }

    .markdown-body hr {
      height: 1px;
      border: 0;
      background-color: var(--border-muted);
      margin: 26px 0;
    }

    /* GitHub Markdown Table */
    .gh-table-wrap {
      width: 100%;
      overflow-x: auto;
      margin: 14px 0 18px;
    }

    .gh-table {
      width: 100%;
      border-collapse: collapse;
      border-spacing: 0;
      font-size: 13.5px;
    }

    .gh-table th,
    .gh-table td {
      padding: 9px 13px;
      border: 1px solid var(--border-default);
      text-align: left;
      vertical-align: top;
    }

    .gh-table th {
      font-weight: 600;
      background-color: var(--bg-subtle);
    }

    .gh-table tbody tr:nth-child(2n) {
      background-color: var(--table-stripe);
    }

    /* Typing Hero Cursor */
    .typing-cursor {
      display: inline-block;
      width: 3px;
      height: 1.05em;
      background-color: var(--accent);
      margin-left: 3px;
      vertical-align: middle;
      animation: blink 0.9s steps(1) infinite;
    }

    @keyframes blink {
      0%, 50% { opacity: 1; }
      51%, 100% { opacity: 0; }
    }

    /* Skill Icon Tiles Fallback */
    .skill-row {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 8px;
      margin-top: 8px;
      margin-bottom: 14px;
    }

    .skill-tile {
      width: 44px;
      height: 44px;
      border-radius: 10px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      background-color: var(--bg-subtle);
      border: 1px solid var(--border-default);
      overflow: hidden;
      transition: transform 0.15s ease, border-color 0.15s ease;
    }

    .skill-tile:hover {
      transform: translateY(-2px);
      border-color: var(--accent);
    }

    .skill-tile img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .skill-fallback {
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: var(--gh-font-mono);
      font-size: 11px;
      font-weight: 700;
      letter-spacing: -0.03em;
      color: #ffffff;
    }

    /* Analytics Card */
    .analytics-card {
      background-color: var(--bg-subtle);
      border: 1px solid var(--border-default);
      border-radius: 8px;
      padding: 16px 18px;
    }

    html[data-theme="dark"] .analytics-card {
      background-color: #0d1117;
      border-color: #30363d;
    }

    /* Raw Markdown Block */
    .raw-code-block {
      font-family: var(--gh-font-mono);
      font-size: 12.5px;
      line-height: 1.65;
      background-color: var(--bg-inset);
      color: var(--text-primary);
      border: 1px solid var(--border-default);
      border-radius: 6px;
      padding: 18px;
      overflow-x: auto;
      white-space: pre;
      tab-size: 2;
    }

    /* Achievement Circle Icons */
    .ach-badge {
      width: 48px;
      height: 48px;
      border-radius: 9999px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      border: 2px solid var(--border-default);
      font-size: 20px;
      background: var(--bg-subtle);
    }

    /* Hide scrollbar cleanly inside mobile notch mock */
    .mobile-status-bar {
      display: none;
    }
    .preview-stage.mobile-frame .mobile-status-bar {
      display: flex;
    }

    /* Responsive Desktop Grid vs Mobile Single Column */
    .profile-grid {
      display: grid;
      grid-template-columns: 270px minmax(0, 1fr);
      gap: 28px;
      align-items: start;
    }

    @media (max-width: 860px) {
      .profile-grid {
        grid-template-columns: 1fr;
        gap: 20px;
      }
    }

    .preview-stage.mobile-frame .profile-grid {
      grid-template-columns: 1fr;
      gap: 18px;
    }

    .preview-stage.mobile-frame .desktop-avatar-wrap {
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .preview-stage.mobile-frame .avatar-circle {
      width: 68px;
      height: 68px;
      font-size: 24px;
      flex-shrink: 0;
    }

    .preview-stage.mobile-frame .achievements-section {
      display: none;
    }

    .preview-stage.mobile-frame .hero-typing-text {
      font-size: 18px !important;
      min-height: 54px;
    }

    .preview-stage.mobile-frame .analytics-pair {
      grid-template-columns: 1fr !important;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- ===================================================================
       1. TOP TOOLBAR (GitHub Repository Header Style)
  =================================================================== -->
  <header class="gh-toolbar sticky top-0 z-40 px-4 py-3 surface-transition">
    <div class="max-w-[1260px] mx-auto flex flex-wrap items-center justify-between gap-3">
      <!-- Breadcrumb -->
      <div class="flex items-center gap-2 text-sm min-w-0">
        <!-- Repo Book Icon -->
        <svg class="w-4 h-4 shrink-0" style="color: var(--text-secondary);" viewBox="0 0 16 16" fill="currentColor">
          <path d="M2 2.5A2.5 2.5 0 0 1 4.5 0h8.75a.75.75 0 0 1 .75.75v12.5a.75.75 0 0 1-.75.75h-2.5a.75.75 0 0 1 0-1.5h1.75v-2h-8a1 1 0 0 0-.714 1.7.75.75 0 1 1-1.072 1.05A2.495 2.495 0 0 1 2 11.5Zm10.5-1h-8a1 1 0 0 0-1 1v6.708A2.486 2.486 0 0 1 4.5 9h8ZM5 12.25a.25.25 0 0 1 .25-.25h3.5a.25.25 0 0 1 .25.25v3.25a.25.25 0 0 1-.4.2l-1.45-1.087a.249.249 0 0 0-.3 0L5.4 15.7a.25.25 0 0 1-.4-.2Z"></path>
        </svg>
        <span class="font-medium truncate" style="color: var(--link-color);">Tharindu-Wickramarachchi</span>
        <span style="color: var(--text-secondary);">/</span>
        <span class="font-semibold truncate" style="color: var(--text-primary);">README.md</span>
        <span class="hidden sm:inline-block text-[11px] font-medium px-2 py-0.5 rounded-full ml-1" style="border: 1px solid var(--border-default); color: var(--text-secondary);">Public</span>
      </div>

      <!-- Controls -->
      <div class="flex flex-wrap items-center gap-2.5">
        <!-- View Mode Toggle -->
        <div class="gh-segmented" role="group" aria-label="View Mode">
          <button id="btnViewPreview" class="gh-seg-btn active" onclick="setViewMode('preview')">
            <svg class="w-3.5 h-3.5" viewBox="0 0 16 16" fill="currentColor">
              <path d="M8 2c1.981 0 3.671.992 4.933 2.078 1.27 1.091 2.187 2.345 2.637 3.023a1.62 1.62 0 0 1 0 1.798c-.45.678-1.367 1.932-2.637 3.023C11.67 13.008 9.981 14 8 14c-1.981 0-3.671-.992-4.933-2.078C1.797 10.83.88 9.576.43 8.898a1.62 1.62 0 0 1 0-1.798c.45-.677 1.367-1.931 2.637-3.022C4.33 2.992 6.019 2 8 2ZM1.679 7.932a.12.12 0 0 0 0 .136c.411.622 1.241 1.75 2.366 2.717C5.176 11.758 6.527 12.5 8 12.5c1.473 0 2.825-.742 3.955-1.715 1.124-.967 1.954-2.096 2.366-2.717a.12.12 0 0 0 0-.136c-.412-.621-1.242-1.75-2.366-2.717C10.824 4.242 9.473 3.5 8 3.5c-1.473 0-2.825.742-3.955 1.715-1.124.967-1.954 2.096-2.366 2.717ZM8 10a2 2 0 1 1-.001-3.999A2 2 0 0 1 8 10Z"></path>
            </svg>
            Preview
          </button>
          <button id="btnViewRaw" class="gh-seg-btn" onclick="setViewMode('raw')">
            <svg class="w-3.5 h-3.5" viewBox="0 0 16 16" fill="currentColor">
              <path d="m11.28 3.22 4.25 4.25a.75.75 0 0 1 0 1.06l-4.25 4.25a.749.749 0 0 1-1.275-.326.749.749 0 0 1 .215-.734L13.94 8l-3.72-3.72a.749.749 0 0 1 .326-1.275.749.749 0 0 1 .734.215Zm-6.56 0a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042L2.06 8l3.72 3.72a.749.749 0 0 1-.326 1.275.749.749 0 0 1-.734-.215L.47 8.53a.75.75 0 0 1 0-1.06Z"></path>
            </svg>
            Raw Markdown
          </button>
        </div>

        <!-- Viewport Toggle -->
        <div class="gh-segmented hidden sm:inline-flex" role="group" aria-label="Viewport Width">
          <button id="btnVpDesktop" class="gh-seg-btn active" onclick="setViewport('desktop')">
            <svg class="w-3.5 h-3.5" viewBox="0 0 16 16" fill="currentColor">
              <path d="M14.25 1c.966 0 1.75.784 1.75 1.75v7.5A1.75 1.75 0 0 1 14.25 12h-3.727c.099 1.041.52 1.872 1.292 2.757A.752.752 0 0 1 11.25 16h-6.5a.75.75 0 0 1-.565-1.243c.772-.885 1.192-1.716 1.292-2.757H1.75A1.75 1.75 0 0 1 0 10.25v-7.5C0 1.784.784 1 1.75 1ZM1.75 2.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h12.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
            </svg>
            Desktop
          </button>
          <button id="btnVpMobile" class="gh-seg-btn" onclick="setViewport('mobile')">
            <svg class="w-3.5 h-3.5" viewBox="0 0 16 16" fill="currentColor">
              <path d="M3.75 0h8.5C13.216 0 14 .784 14 1.75v12.5A1.75 1.75 0 0 1 12.25 16h-8.5A1.75 1.75 0 0 1 2 14.25V1.75C2 .784 2.784 0 3.75 0ZM3.5 1.75v12.5c0 .138.112.25.25.25h8.5a.25.25 0 0 0 .25-.25V1.75a.25.25 0 0 0-.25-.25h-8.5a.25.25 0 0 0-.25.25ZM8 13a1 1 0 1 1 0-2 1 1 0 0 1 0 2Z"></path>
            </svg>
            Mobile
          </button>
        </div>

        <!-- Theme Toggle -->
        <button id="btnThemeToggle" class="gh-btn" onclick="toggleTheme()" title="Toggle GitHub Dark / Light theme">
          <span id="themeIcon">
            <svg class="w-3.5 h-3.5" style="color: #38bdf8;" viewBox="0 0 16 16" fill="currentColor">
              <path d="M9.598 1.591a.749.749 0 0 1 .785-.175 7.001 7.001 0 1 1-8.967 8.967.75.75 0 0 1 .961-.96 5.5 5.5 0 0 0 7.046-7.046.75.75 0 0 1 .175-.786Zm1.616 1.945a7 7 0 0 1-7.678 7.678 5.499 5.499 0 1 0 7.678-7.678Z"></path>
            </svg>
          </span>
          <span id="themeLabel">Dark</span>
        </button>

        <!-- Copy README.md Button -->
        <button id="btnCopyReadme" class="gh-btn" onclick="copyMarkdown()" style="border-color: var(--accent-border); color: var(--accent);">
          <svg id="copyIconDefault" class="w-3.5 h-3.5" viewBox="0 0 16 16" fill="currentColor">
            <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path>
            <path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
          </svg>
          <span id="copyBtnText">Copy README.md</span>
        </button>
      </div>
    </div>
  </header>

  <!-- ===================================================================
       2. MAIN STAGE
  =================================================================== -->
  <main class="flex-1 w-full px-3 sm:px-6 py-6 sm:py-8">

    <!-- PREVIEW MODE -->
    <div id="previewStage" class="preview-stage desktop-frame surface-transition">
      <!-- Simulated Mobile Status Bar -->
      <div class="mobile-status-bar items-center justify-between px-5 py-2 text-[11px] font-semibold" style="background: var(--bg-subtle); border-bottom: 1px solid var(--border-muted); color: var(--text-secondary);">
        <span>9:41</span>
        <span class="w-20 h-3.5 rounded-full" style="background: var(--bg-canvas); border: 1px solid var(--border-default);"></span>
        <span>5G</span>
      </div>

      <div class="p-4 sm:p-7">
        <div class="profile-grid">

          <!-- LEFT PROFILE SIDEBAR -->
          <aside class="flex flex-col gap-4">
            <div class="desktop-avatar-wrap">
              <!-- Avatar Placeholder: TW Monogram + Crescent Moon -->
              <div class="avatar-circle w-48 h-48 sm:w-56 sm:h-56 mx-auto rounded-full text-6xl select-none" style="font-family: var(--gh-font-sans);">
                TW
                <!-- Tiny Crescent Moon Accent -->
                <span class="absolute bottom-3 right-3 w-8 h-8 rounded-full flex items-center justify-center shadow-md" style="background: var(--bg-page); border: 1px solid var(--border-default); color: var(--accent);" title="Dark Mode Ready">
                  <svg class="w-4 h-4" viewBox="0 0 16 16" fill="currentColor">
                    <path d="M9.598 1.591a.749.749 0 0 1 .785-.175 7.001 7.001 0 1 1-8.967 8.967.75.75 0 0 1 .961-.96 5.5 5.5 0 0 0 7.046-7.046.75.75 0 0 1 .175-.786Z"></path>
                  </svg>
                </span>
              </div>

              <div class="mt-3 sm:mt-4 min-w-0">
                <h1 class="text-xl sm:text-2xl font-bold leading-tight m-0" style="color: var(--text-primary);">Tharindu Wickramarachchi</h1>
                <p class="text-base sm:text-lg font-light m-0 mt-0.5 truncate" style="color: var(--text-secondary);">Tharindu-Wickramarachchi</p>
              </div>
            </div>

            <p class="text-sm leading-snug m-0" style="color: var(--text-primary);">
              Full-Stack Software Developer · Final-Year SE @ IIT / UoW
            </p>

            <!-- Subtle Non-Functional Follow Button -->
            <button type="button" class="gh-btn w-full justify-center py-1.5 text-sm font-semibold" style="pointer-events: none; opacity: 0.92;">
              Follow
            </button>

            <!-- Meta Info -->
            <div class="flex flex-col gap-2 text-xs sm:text-sm" style="color: var(--text-secondary);">
              <div class="flex items-center gap-2">
                <svg class="w-4 h-4 shrink-0" viewBox="0 0 16 16" fill="currentColor">
                  <path d="m12.596 11.596-3.535 3.536a1.5 1.5 0 0 1-2.122 0l-3.535-3.536a6.5 6.5 0 1 1 9.192-9.193 6.5 6.5 0 0 1 0 9.193Zm-1.06-8.132v-.001a5 5 0 1 0-7.072 7.072L8 14.07l3.536-3.534a5 5 0 0 0 0-7.072ZM8 9a2 2 0 1 1-.001-3.999A2 2 0 0 1 8 9Z"></path>
                </svg>
                <span style="color: var(--text-primary);">Sri Lanka</span>
              </div>
              <div class="flex items-center gap-2 min-w-0">
                <svg class="w-4 h-4 shrink-0" viewBox="0 0 16 16" fill="currentColor">
                  <path d="M1.75 2h12.5c.966 0 1.75.784 1.75 1.75v8.5A1.75 1.75 0 0 1 14.25 14H1.75A1.75 1.75 0 0 1 0 12.25v-8.5C0 2.784.784 2 1.75 2ZM1.5 12.251c0 .138.112.25.25.25h12.5a.25.25 0 0 0 .25-.25V5.809L8.38 9.397a.75.75 0 0 1-.76 0L1.5 5.809v6.442Zm13-8.181v-.32a.25.25 0 0 0-.25-.25H1.75a.25.25 0 0 0-.25.25v.32L8 7.88Z"></path>
                </svg>
                <a href="mailto:tharinduwick2002@gmail.com" class="truncate hover:underline" style="color: var(--text-primary);">tharinduwick2002@gmail.com</a>
              </div>
              <div class="flex items-center gap-2 min-w-0">
                <svg class="w-4 h-4 shrink-0" viewBox="0 0 16 16" fill="currentColor">
                  <path d="M7.775 3.275a.75.75 0 0 0 1.06 1.06l1.25-1.25a2 2 0 1 1 2.83 2.83l-2.5 2.5a2 2 0 0 1-2.83 0 .751.751 0 0 0-1.042.018.751.751 0 0 0-.018 1.042 3.5 3.5 0 0 0 4.95 0l2.5-2.5a3.5 3.5 0 0 0-4.95-4.95l-1.25 1.25Zm-4.69 9.64a2 2 0 0 1 0-2.83l2.5-2.5a2 2 0 0 1 2.83 0 .751.751 0 0 0 1.042-.018.751.751 0 0 0 .018-1.042 3.5 3.5 0 0 0-4.95 0l-2.5 2.5a3.5 3.5 0 0 0 4.95 4.95l1.25-1.25a.75.75 0 0 0-1.06-1.06l-1.25 1.25a2 2 0 0 1-2.83 0Z"></path>
                </svg>
                <a href="https://www.linkedin.com/in/tharindu-wickramarachchi-538819258" target="_blank" rel="noopener noreferrer" class="truncate hover:underline" style="color: var(--link-color);">linkedin.com/in/tharindu-wickramarachchi</a>
              </div>
            </div>

            <!-- Achievements Row -->
            <div class="achievements-section pt-4 mt-1" style="border-top: 1px solid var(--border-muted);">
              <h2 class="text-sm font-semibold mb-2.5" style="color: var(--text-primary);">Achievements</h2>
              <div class="flex items-center gap-2">
                <div class="ach-badge" title="Pull Shark">🦈</div>
                <div class="ach-badge" title="Quickdraw">⚡</div>
                <div class="ach-badge" title="YOLO">🚀</div>
              </div>
            </div>
          </aside>

          <!-- MAIN README CARD -->
          <section class="readme-card surface-transition min-w-0">
            <div class="readme-header">
              <div class="flex items-center gap-2 font-mono text-[12px]">
                <svg class="w-3.5 h-3.5" style="color: var(--text-secondary);" viewBox="0 0 16 16" fill="currentColor">
                  <path d="M2 1.75C2 .784 2.784 0 3.75 0h6.586c.464 0 .909.184 1.237.513l2.914 2.914c.329.328.513.773.513 1.237v9.586A1.75 1.75 0 0 1 13.25 16h-9.5A1.75 1.75 0 0 1 2 14.25Zm1.75-.25a.25.25 0 0 0-.25.25v12.5c0 .138.112.25.25.25h9.5a.25.25 0 0 0 .25-.25V6h-2.75A1.75 1.75 0 0 1 9 4.25V1.5Zm6.75.062V4.25c0 .138.112.25.25.25h2.688l-.011-.013-2.914-2.914-.013-.011Z"></path>
                </svg>
                <span>Tharindu-Wickramarachchi</span>
                <span style="color: var(--text-secondary);">/</span>
                <span class="font-semibold">README.md</span>
              </div>
              <svg class="w-3.5 h-3.5 cursor-default" style="color: var(--text-secondary);" viewBox="0 0 16 16" fill="currentColor" title="Edit README (visual only)">
                <path d="M11.013 1.427a1.75 1.75 0 0 1 2.474 0l1.086 1.086a1.75 1.75 0 0 1 0 2.474l-8.61 8.61c-.21.21-.47.364-.756.445l-3.251.93a.75.75 0 0 1-.927-.928l.929-3.25c.081-.286.235-.547.445-.758l8.61-8.61Zm.176 4.823L9.75 4.81l-6.286 6.287a.253.253 0 0 0-.064.108l-.558 1.953 1.953-.558a.253.253 0 0 0 .108-.064Zm1.238-3.763a.25.25 0 0 0-.354 0L10.811 3.75l1.439 1.44 1.263-1.263a.25.25 0 0 0 0-.354Z"></path>
              </svg>
            </div>

            <article class="markdown-body p-5 sm:p-8">

              <!-- HERO SECTION -->
              <div class="text-center pb-2">
                <!-- Animated Typing SVG-style Heading -->
                <div class="hero-typing-text flex items-center justify-center font-semibold tracking-tight px-2"
                     style="font-family: var(--gh-font-mono); font-size: 26px; color: var(--accent); min-height: 46px;">
                  <span id="typingOutput"></span><span class="typing-cursor" aria-hidden="true"></span>
                </div>

                <!-- Flat Info Badge Row -->
                <div class="flex flex-wrap items-center justify-center gap-2 mt-3 mb-4">
                  <!-- Profile Views Badge -->
                  <span class="inline-flex items-center overflow-hidden rounded text-[11px] font-medium" style="border: 1px solid rgba(56,189,248,0.2);">
                    <span class="px-2 py-0.5 text-white" style="background: #1e293b;">Profile Views</span>
                    <span class="px-2 py-0.5 font-semibold" style="background: var(--accent); color: #0b1120;">1,248</span>
                  </span>
                  <!-- Location Badge -->
                  <span class="inline-flex items-center overflow-hidden rounded text-[11px] font-medium" style="border: 1px solid rgba(56,189,248,0.2);">
                    <span class="px-2 py-0.5 text-white" style="background: #1e293b;">Location</span>
                    <span class="px-2 py-0.5 font-semibold" style="background: var(--accent); color: #0b1120;">Sri Lanka</span>
                  </span>
                  <!-- Focus Badge -->
                  <span class="inline-flex items-center overflow-hidden rounded text-[11px] font-medium" style="border: 1px solid rgba(56,189,248,0.2);">
                    <span class="px-2 py-0.5 text-white" style="background: #1e293b;">Focus</span>
                    <span class="px-2 py-0.5 font-semibold" style="background: var(--accent); color: #0b1120;">Full-Stack &amp; AI</span>
                  </span>
                </div>

                <!-- Action Badges (for-the-badge style) -->
                <div class="flex flex-wrap items-center justify-center gap-2.5 mt-2">
                  <a href="https://www.linkedin.com/in/tharindu-wickramarachchi-538819258" target="_blank" rel="noopener noreferrer"
                     class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded text-[11.5px] font-bold tracking-wider uppercase text-white transition-transform hover:-translate-y-0.5"
                     style="background-color: #0A66C2; text-decoration: none;">
                    <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="currentColor">
                      <path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37h2.77Z"/>
                    </svg>
                    LinkedIn
                  </a>
                  <a href="mailto:tharinduwick2002@gmail.com"
                     class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded text-[11.5px] font-bold tracking-wider uppercase text-white transition-transform hover:-translate-y-0.5"
                     style="background-color: #EA4335; text-decoration: none;">
                    <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="currentColor">
                      <path d="M20 4H4c-1.1 0-1.99.9-1.99 2L2 18c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2m0 4l-8 5-8-5V6l8 5 8-5v2Z"/>
                    </svg>
                    Email
                  </a>
                </div>
              </div>

              <hr />

              <!-- ABOUT ME -->
              <h3><span>👨‍💻</span> About Me</h3>
              <p>
                I'm a <strong>Full-Stack Software Developer</strong> based in Sri Lanka and a final-year <strong>Software Engineering</strong> undergraduate at the <strong>Informatics Institute of Technology (IIT)</strong> (in collaboration with the <strong>University of Westminster</strong>).
              </p>
              <ul>
                <li>💼 <strong>Engineering Work:</strong> Building and maintaining production web platforms, admin CRM portals, invoicing workflows, and payment integrations using <strong>Vue.js, Node.js, Express, MongoDB, and MySQL</strong>.</li>
                <li>🎓 <strong>Final Year Project:</strong> Developing <em>"A Reusable Multi-Annotator Deep Learning Framework for Medical Imaging"</em> with <strong>Python, PyTorch, <code>timm</code>, and ResNet-18</strong>.</li>
                <li>🐧 <strong>Daily Driver:</strong> Running <strong>Linux Mint</strong> with lightweight, low-overhead tooling, clean UI craft, and responsive design.</li>
                <li>💬 <strong>Ask me about:</strong> Vue 2/3, React/Next.js, REST APIs, Prisma, PayHere integrations, or Linux customization.</li>
              </ul>

              <hr />

              <!-- SELECTED WORK & RESEARCH -->
              <h3><span>🚀</span> Selected Work &amp; Research</h3>
              <div class="gh-table-wrap">
                <table class="gh-table">
                  <thead>
                    <tr>
                      <th>Project</th>
                      <th>Focus</th>
                      <th>Stack</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr>
                      <td><strong>Multi-Annotator Medical Imaging Framework</strong></td>
                      <td>Final Year Research — per-expert heads, agreement head &amp; masked loss (<code>VinDr-CXR</code>, <code>Chákṣu</code>)</td>
                      <td><code>Python</code>, <code>PyTorch</code>, <code>ResNet-18</code></td>
                    </tr>
                    <tr>
                      <td><strong>Alfa Electric Portal &amp; Website</strong></td>
                      <td>Production Admin CRM, Meta Lead Ads, spare parts invoicing &amp; <code>.docx</code> quotation exports</td>
                      <td><code>Vue.js</code>, <code>Node.js</code>, <code>MongoDB</code></td>
                    </tr>
                    <tr>
                      <td><strong>iLearn'd Platform</strong></td>
                      <td>EdTech subscription monetization, PayHere card tokenization &amp; AI service integrations</td>
                      <td><code>Full-Stack JS</code>, <code>PayHere</code>, <code>REST APIs</code></td>
                    </tr>
                    <tr>
                      <td><strong>Alumni Influencer Platform</strong></td>
                      <td>Coursework REST API &amp; Backend-for-Frontend SSR web client with cluster mode</td>
                      <td><code>Express 5</code>, <code>MySQL</code>, <code>Prisma</code>, <code>PM2</code></td>
                    </tr>
                  </tbody>
                </table>
              </div>

              <hr />

              <!-- TECH STACK & TOOLS -->
              <h3><span>🛠️</span> Tech Stack &amp; Tools</h3>
              <div id="techStackContainer" class="text-center">
                <!-- Populated cleanly via JS with real skillicons + crisp fallbacks -->
              </div>

              <!-- Ecosystem Flat-Square Badges -->
              <div class="flex flex-wrap items-center justify-center gap-1.5 mt-4">
                <span class="px-2 py-0.5 text-[11px] font-semibold tracking-wide" style="background: #35495e; color: #fff; border-radius: 3px;">Vue 2 &amp; 3</span>
                <span class="px-2 py-0.5 text-[11px] font-semibold tracking-wide" style="background: #eab308; color: #0f172a; border-radius: 3px;">Pinia</span>
                <span class="px-2 py-0.5 text-[11px] font-semibold tracking-wide" style="background: #10b981; color: #fff; border-radius: 3px;">PrimeVue</span>
                <span class="px-2 py-0.5 text-[11px] font-semibold tracking-wide" style="background: #1867c0; color: #fff; border-radius: 3px;">Vuetify</span>
                <span class="px-2 py-0.5 text-[11px] font-semibold tracking-wide" style="background: #65a30d; color: #fff; border-radius: 3px;">Swagger</span>
                <span class="px-2 py-0.5 text-[11px] font-semibold tracking-wide" style="background: #2b037a; color: #fff; border-radius: 3px;">PM2</span>
                <span class="px-2 py-0.5 text-[11px] font-semibold tracking-wide" style="background: #0284c7; color: #fff; border-radius: 3px;">PayHere</span>
                <span class="px-2 py-0.5 text-[11px] font-semibold tracking-wide" style="background: #334155; color: #fff; border-radius: 3px;">Zed</span>
              </div>

              <hr />

              <!-- GITHUB ANALYTICS -->
              <h3><span>📊</span> GitHub Analytics</h3>
              <div class="analytics-pair grid grid-cols-1 md:grid-cols-2 gap-3 mt-3">
                <!-- Card 1: GitHub Stats -->
                <div class="analytics-card flex items-center justify-between gap-3">
                  <div class="min-w-0">
                    <div class="text-sm font-bold mb-2.5" style="color: var(--accent);">Tharindu's GitHub Stats</div>
                    <div class="flex flex-col gap-1.5 text-xs">
                      <div class="flex items-center justify-between gap-4">
                        <span style="color: var(--text-secondary);">⭐ Total Stars Earned:</span>
                        <span class="font-semibold" style="color: var(--text-primary);">42</span>
                      </div>
                      <div class="flex items-center justify-between gap-4">
                        <span style="color: var(--text-secondary);">🕒 Total Commits (2026):</span>
                        <span class="font-semibold" style="color: var(--text-primary);">618</span>
                      </div>
                      <div class="flex items-center justify-between gap-4">
                        <span style="color: var(--text-secondary);">🔀 Total PRs:</span>
                        <span class="font-semibold" style="color: var(--text-primary);">54</span>
                      </div>
                      <div class="flex items-center justify-between gap-4">
                        <span style="color: var(--text-secondary);">❗ Total Issues:</span>
                        <span class="font-semibold" style="color: var(--text-primary);">19</span>
                      </div>
                      <div class="flex items-center justify-between gap-4">
                        <span style="color: var(--text-secondary);">📘 Contributed to:</span>
                        <span class="font-semibold" style="color: var(--text-primary);">12</span>
                      </div>
                    </div>
                  </div>
                  <!-- Rank Ring A -->
                  <div class="shrink-0 flex items-center justify-center">
                    <svg width="78" height="78" viewBox="0 0 80 80">
                      <circle cx="40" cy="40" r="32" fill="none" stroke="var(--border-default)" stroke-width="6" />
                      <circle cx="40" cy="40" r="32" fill="none" stroke="var(--accent)" stroke-width="6"
                              stroke-dasharray="201" stroke-dashoffset="42" stroke-linecap="round"
                              transform="rotate(-90 40 40)" />
                      <text x="40" y="46" text-anchor="middle" font-size="22" font-weight="700" fill="var(--text-primary)">A</text>
                    </svg>
                  </div>
                </div>

                <!-- Card 2: Most Used Languages -->
                <div class="analytics-card flex flex-col justify-between">
                  <div class="text-sm font-bold mb-2.5" style="color: var(--accent);">Most Used Languages</div>
                  <!-- Stacked Bar -->
                  <div class="w-full h-2.5 rounded-full overflow-hidden flex mb-3" style="background: var(--border-default);">
                    <div style="width: 32%; background: #3178c6;" title="TypeScript 32%"></div>
                    <div style="width: 24%; background: #f1e05a;" title="JavaScript 24%"></div>
                    <div style="width: 19%; background: #3572A5;" title="Python 19%"></div>
                    <div style="width: 14%; background: #41b883;" title="Vue 14%"></div>
                    <div style="width: 7%; background: #e34c26;" title="HTML/CSS 7%"></div>
                    <div style="width: 4%; background: #b07219;" title="Java 4%"></div>
                  </div>
                  <!-- 2-Column Legend -->
                  <div class="grid grid-cols-2 gap-x-4 gap-y-1.5 text-xs">
                    <div class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full" style="background: #3178c6;"></span><span style="color: var(--text-primary);">TypeScript</span><span class="ml-auto" style="color: var(--text-secondary);">32%</span></div>
                    <div class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full" style="background: #41b883;"></span><span style="color: var(--text-primary);">Vue</span><span class="ml-auto" style="color: var(--text-secondary);">14%</span></div>
                    <div class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full" style="background: #f1e05a;"></span><span style="color: var(--text-primary);">JavaScript</span><span class="ml-auto" style="color: var(--text-secondary);">24%</span></div>
                    <div class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full" style="background: #e34c26;"></span><span style="color: var(--text-primary);">HTML/CSS</span><span class="ml-auto" style="color: var(--text-secondary);">7%</span></div>
                    <div class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full" style="background: #3572A5;"></span><span style="color: var(--text-primary);">Python</span><span class="ml-auto" style="color: var(--text-secondary);">19%</span></div>
                    <div class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full" style="background: #b07219;"></span><span style="color: var(--text-primary);">Java</span><span class="ml-auto" style="color: var(--text-secondary);">4%</span></div>
                  </div>
                </div>
              </div>

              <!-- Card 3: Streak Stats (centered below) -->
              <div class="analytics-card mt-3 max-w-[520px] mx-auto grid grid-cols-3 divide-x text-center" style="border-color: var(--border-default);">
                <div class="px-2 py-1">
                  <div class="text-xl font-bold" style="color: var(--text-primary);">1,428</div>
                  <div class="text-[11px] font-medium mt-0.5" style="color: var(--text-secondary);">Total Contributions</div>
                  <div class="text-[10px] mt-0.5" style="color: var(--text-muted);">2023 – Present</div>
                </div>
                <div class="px-2 py-1 flex flex-col items-center justify-center">
                  <div class="w-12 h-12 rounded-full flex items-center justify-center text-lg font-bold mb-1"
                       style="border: 3px solid var(--accent); color: var(--text-primary);">
                    18
                  </div>
                  <div class="text-[11px] font-semibold" style="color: var(--accent);">Current Streak</div>
                  <div class="text-[10px]" style="color: var(--text-muted);">Dec 7 – Dec 24</div>
                </div>
                <div class="px-2 py-1">
                  <div class="text-xl font-bold" style="color: var(--text-primary);">42</div>
                  <div class="text-[11px] font-medium mt-0.5" style="color: var(--text-secondary);">Longest Streak</div>
                  <div class="text-[10px] mt-0.5" style="color: var(--text-muted);">Aug 12 – Sep 22</div>
                </div>
              </div>

              <p class="text-center text-[11px] italic mt-3 mb-0" style="color: var(--text-muted);">
                Layout preview with placeholder metrics — live numbers load directly from GitHub once pushed.
              </p>

              <hr />

              <!-- FOOTER -->
              <div class="text-center text-xs italic" style="color: var(--text-secondary);">
                "Clean code, minimal overhead, and thoughtful UI."
              </div>

            </article>
          </section>
        </div>
      </div>
    </div>

    <!-- RAW MARKDOWN MODE -->
    <div id="rawStage" class="hidden max-w-[1180px] mx-auto">
      <div class="readme-card surface-transition">
        <div class="readme-header">
          <div class="flex items-center gap-2 font-mono text-[12px]">
            <svg class="w-3.5 h-3.5" style="color: var(--text-secondary);" viewBox="0 0 16 16" fill="currentColor">
              <path d="m11.28 3.22 4.25 4.25a.75.75 0 0 1 0 1.06l-4.25 4.25a.749.749 0 0 1-1.275-.326.749.749 0 0 1 .215-.734L13.94 8l-3.72-3.72a.749.749 0 0 1 .326-1.275.749.749 0 0 1 .734.215Zm-6.56 0a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042L2.06 8l3.72 3.72a.749.749 0 0 1-.326 1.275.749.749 0 0 1-.734-.215L.47 8.53a.75.75 0 0 1 0-1.06Z"></path>
            </svg>
            <span class="font-semibold">README.md</span>
            <span class="px-2 py-0.5 rounded-full text-[10px]" style="background: var(--bg-subtle); border: 1px solid var(--border-default); color: var(--text-secondary);">Auto Dark/Light &lt;picture&gt; tags</span>
          </div>
          <button class="gh-btn text-xs py-1 px-2.5" onclick="copyMarkdown()">Copy Raw</button>
        </div>
        <div class="p-4">
          <pre id="rawMarkdownOutput" class="raw-code-block"></pre>
        </div>
      </div>
    </div>

  </main>

  <script>
    /* =====================================================================
       EXACT COPY-PASTEABLE RAW MARKDOWN
    ===================================================================== */
    const RAW_README_MARKDOWN = `<div align="center">
  <!-- Header Typing Animation (Adapts to GitHub Dark & Light Mode) -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1000&color=38BDF8&center=true&vCenter=true&width=640&height=60&lines=Hi%2C+I'm+Tharindu+Wickramarachchi+%F0%9F%91%8B;Full-Stack+Software+Developer;Final-Year+Software+Engineering+Student;Building+Clean%2C+Scalable+Web+Apps" />
    <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1000&color=0284C7&center=true&vCenter=true&width=640&height=60&lines=Hi%2C+I'm+Tharindu+Wickramarachchi+%F0%9F%91%8B;Full-Stack+Software+Developer;Final-Year+Software+Engineering+Student;Building+Clean%2C+Scalable+Web+Apps" />
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1000&color=38BDF8&center=true&vCenter=true&width=640&height=60&lines=Hi%2C+I'm+Tharindu+Wickramarachchi+%F0%9F%91%8B;Full-Stack+Software+Developer;Final-Year+Software+Engineering+Student;Building+Clean%2C+Scalable+Web+Apps" alt="Typing SVG" />
  </picture>

  <p align="center">
    <img src="https://visitor-badge.laobi.icu/badge?page_id=Tharindu-Wickramarachchi.Tharindu-Wickramarachchi&left_color=1E293B&right_color=38BDF8" alt="Profile Views" />
    <img src="https://img.shields.io/badge/Location-Sri%20Lanka-38BDF8?style=flat&labelColor=1E293B" alt="Location: Sri Lanka" />
    <img src="https://img.shields.io/badge/Focus-Full--Stack%20%26%20AI-38BDF8?style=flat&labelColor=1E293B" alt="Focus: Full-Stack & AI" />
  </p>

  <!-- Social & Contact Badges -->
  <p align="center">
    <a href="https://www.linkedin.com/in/tharindu-wickramarachchi-538819258" target="_blank">
      <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="mailto:tharinduwick2002@gmail.com">
      <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
    </a>
  </p>
</div>

---

### 👨‍💻 About Me

I'm a **Full-Stack Software Developer** based in Sri Lanka and a final-year **Software Engineering** undergraduate at the **Informatics Institute of Technology (IIT)** (in collaboration with the **University of Westminster**).

- 💼 **Engineering Work:** Building and maintaining production web platforms, admin CRM portals, invoicing workflows, and payment integrations using **Vue.js, Node.js, Express, MongoDB, and MySQL**.
- 🎓 **Final Year Project:** Developing *"A Reusable Multi-Annotator Deep Learning Framework for Medical Imaging"* with **Python, PyTorch, \`timm\`, and ResNet-18**.
- 🐧 **Daily Driver:** Running **Linux Mint** with lightweight, low-overhead tooling, clean UI craft, and responsive design.
- 💬 **Ask me about:** Vue 2/3, React/Next.js, REST APIs, Prisma, PayHere integrations, or Linux customization.

---

### 🚀 Selected Work & Research

| Project | Focus | Stack |
| :--- | :--- | :--- |
| **Multi-Annotator Medical Imaging Framework** | Final Year Research — per-expert heads, agreement head & masked loss (\`VinDr-CXR\`, \`Chákṣu\`) | \`Python\`, \`PyTorch\`, \`ResNet-18\` |
| **Alfa Electric Portal & Website** | Production Admin CRM, Meta Lead Ads, spare parts invoicing & \`.docx\` quotation exports | \`Vue.js\`, \`Node.js\`, \`MongoDB\` |
| **iLearn'd Platform** | EdTech subscription monetization, PayHere card tokenization & AI service integrations | \`Full-Stack JS\`, \`PayHere\`, \`REST APIs\` |
| **Alumni Influencer Platform** | Coursework REST API & Backend-for-Frontend SSR web client with cluster mode | \`Express 5\`, \`MySQL\`, \`Prisma\`, \`PM2\` |

---

### 🛠️ Tech Stack & Tools

<div align="center">

**Languages**  
<img src="https://skillicons.dev/icons?i=ts,js,py,java,php,dart,html,css" alt="Languages" />

**Frontend & Mobile**  
<img src="https://skillicons.dev/icons?i=vue,react,nextjs,tailwind,flutter,figma" alt="Frontend & Mobile" />

**Backend, Databases & AI**  
<img src="https://skillicons.dev/icons?i=nodejs,express,flask,mongodb,mysql,prisma,firebase,pytorch" alt="Backend, Databases & AI" />

**DevOps, OS & Tools**  
<img src="https://skillicons.dev/icons?i=git,github,linux,vscode,postman,androidstudio" alt="DevOps, OS & Tools" />

<br />

![Vue 2 & 3](https://img.shields.io/badge/Vue%202%20%26%203-35495E?style=flat-square)
![Pinia](https://img.shields.io/badge/Pinia-EAB308?style=flat-square&logoColor=black)
![PrimeVue](https://img.shields.io/badge/PrimeVue-10B981?style=flat-square)
![Vuetify](https://img.shields.io/badge/Vuetify-1867C0?style=flat-square)
![Swagger](https://img.shields.io/badge/Swagger-65A30D?style=flat-square)
![PM2](https://img.shields.io/badge/PM2-2B037A?style=flat-square)
![PayHere](https://img.shields.io/badge/PayHere-0284C7?style=flat-square)
![Zed](https://img.shields.io/badge/Zed-334155?style=flat-square)

</div>

---

### 📊 GitHub Analytics

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Tharindu-Wickramarachchi&show_icons=true&include_all_commits=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=38BDF8&icon_color=38BDF8" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=Tharindu-Wickramarachchi&show_icons=true&include_all_commits=true&theme=default&hide_border=true&bg_color=F6F8FA&title_color=0284C7&icon_color=0284C7" />
    <img height="165" src="https://github-readme-stats.vercel.app/api?username=Tharindu-Wickramarachchi&show_icons=true&include_all_commits=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=38BDF8&icon_color=38BDF8" alt="GitHub Stats" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Tharindu-Wickramarachchi&layout=compact&langs_count=8&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=38BDF8" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Tharindu-Wickramarachchi&layout=compact&langs_count=8&theme=default&hide_border=true&bg_color=F6F8FA&title_color=0284C7" />
    <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Tharindu-Wickramarachchi&layout=compact&langs_count=8&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=38BDF8" alt="Top Languages" />
  </picture>
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=Tharindu-Wickramarachchi&theme=tokyonight&hide_border=true&background=0D1117&ring=38BDF8&fire=38BDF8&currStreakLabel=38BDF8" />
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=Tharindu-Wickramarachchi&theme=default&hide_border=true&background=F6F8FA&ring=0284C7&fire=0284C7&currStreakLabel=0284C7" />
    <img src="https://streak-stats.demolab.com/?user=Tharindu-Wickramarachchi&theme=tokyonight&hide_border=true&background=0D1117&ring=38BDF8&fire=38BDF8&currStreakLabel=38BDF8" alt="GitHub Streak" />
  </picture>
</div>

---

<div align="center">
  <sub><i>"Clean code, minimal overhead, and thoughtful UI."</i></sub>
</div>`;

    /* =====================================================================
       TECH STACK DATA (with crisp fallback tiles if external images blocked)
    ===================================================================== */
    const TECH_CATEGORIES = [
      {
        title: "Languages",
        icons: [
          { id: "ts", label: "TS", bg: "#3178c6", name: "TypeScript" },
          { id: "js", label: "JS", bg: "#d9b91b", name: "JavaScript" },
          { id: "py", label: "PY", bg: "#3776ab", name: "Python" },
          { id: "java", label: "JV", bg: "#ea2d2e", name: "Java" },
          { id: "php", label: "PHP", bg: "#777bb4", name: "PHP" },
          { id: "dart", label: "DT", bg: "#0175c2", name: "Dart" },
          { id: "html", label: "HT", bg: "#e34f26", name: "HTML5" },
          { id: "css", label: "CS", bg: "#1572b6", name: "CSS3" }
        ]
      },
      {
        title: "Frontend & Mobile",
        icons: [
          { id: "vue", label: "VUE", bg: "#41b883", name: "Vue.js" },
          { id: "react", label: "RE", bg: "#0ea5e9", name: "React" },
          { id: "nextjs", label: "NX", bg: "#111827", name: "Next.js" },
          { id: "tailwind", label: "TW", bg: "#06b6d4", name: "Tailwind CSS" },
          { id: "flutter", label: "FL", bg: "#02569b", name: "Flutter" },
          { id: "figma", label: "FG", bg: "#a259ff", name: "Figma" }
        ]
      },
      {
        title: "Backend, Databases & AI",
        icons: [
          { id: "nodejs", label: "ND", bg: "#339933", name: "Node.js" },
          { id: "express", label: "EX", bg: "#374151", name: "Express" },
          { id: "flask", label: "FK", bg: "#1f2937", name: "Flask" },
          { id: "mongodb", label: "MG", bg: "#47a248", name: "MongoDB" },
          { id: "mysql", label: "SQL", bg: "#00758f", name: "MySQL" },
          { id: "prisma", label: "PR", bg: "#2d3748", name: "Prisma" },
          { id: "firebase", label: "FB", bg: "#f59e0b", name: "Firebase" },
          { id: "pytorch", label: "PT", bg: "#ee4c2c", name: "PyTorch" }
        ]
      },
      {
        title: "DevOps, OS & Tools",
        icons: [
          { id: "git", label: "GIT", bg: "#f05032", name: "Git" },
          { id: "github", label: "GH", bg: "#24292e", name: "GitHub" },
          { id: "linux", label: "LNX", bg: "#334155", name: "Linux" },
          { id: "vscode", label: "VS", bg: "#007acc", name: "VS Code" },
          { id: "postman", label: "PM", bg: "#ff6c37", name: "Postman" },
          { id: "androidstudio", label: "AS", bg: "#3ddc84", name: "Android Studio" }
        ]
      }
    ];

    function renderTechStack() {
      const container = document.getElementById("techStackContainer");
      const currentTheme = document.documentElement.getAttribute("data-theme") || "dark";
      container.innerHTML = TECH_CATEGORIES.map((cat) => {
        const tiles = cat.icons.map((icon) => `
          <div class="skill-tile" title="${icon.name}">
            <img
              src="https://skillicons.dev/icons?i=${icon.id}&theme=${currentTheme}"
              alt="${icon.name}"
              loading="lazy"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="skill-fallback" style="display: none; background-color: ${icon.bg};">${icon.label}</div>
          </div>
        `).join("");
        return `
          <div class="mb-2">
            <div class="text-xs font-semibold mb-1" style="color: var(--text-secondary);">${cat.title}</div>
            <div class="skill-row">${tiles}</div>
          </div>
        `;
      }).join("");
    }

    /* =====================================================================
       TYPING ANIMATION ENGINE
    ===================================================================== */
    const TYPING_LINES = [
      "Hi, I'm Tharindu Wickramarachchi 👋",
      "Full-Stack Software Developer",
      "Final-Year Software Engineering Student",
      "Building Clean, Scalable Web Apps"
    ];

    let lineIdx = 0;
    let charIdx = 0;
    let isDeleting = false;

    function runTypingLoop() {
      const el = document.getElementById("typingOutput");
      if (!el) return;
      const currentLine = TYPING_LINES[lineIdx];

      if (!isDeleting) {
        charIdx++;
        el.textContent = currentLine.slice(0, charIdx);
        if (charIdx === currentLine.length) {
          isDeleting = true;
          setTimeout(runTypingLoop, 1500);
          return;
        }
        setTimeout(runTypingLoop, 52);
      } else {
        charIdx--;
        el.textContent = currentLine.slice(0, charIdx);
        if (charIdx === 0) {
          isDeleting = false;
          lineIdx = (lineIdx + 1) % TYPING_LINES.length;
          setTimeout(runTypingLoop, 320);
          return;
        }
        setTimeout(runTypingLoop, 28);
      }
    }

    /* =====================================================================
       UI CONTROLS (View Mode, Viewport, Theme, Copy)
    ===================================================================== */
    function setViewMode(mode) {
      const previewStage = document.getElementById("previewStage");
      const rawStage = document.getElementById("rawStage");
      const btnPreview = document.getElementById("btnViewPreview");
      const btnRaw = document.getElementById("btnViewRaw");

      if (mode === "preview") {
        previewStage.classList.remove("hidden");
        rawStage.classList.add("hidden");
        btnPreview.classList.add("active");
        btnRaw.classList.remove("active");
      } else {
        previewStage.classList.add("hidden");
        rawStage.classList.remove("hidden");
        btnPreview.classList.remove("active");
        btnRaw.classList.add("active");
      }
    }

    function setViewport(vp) {
      const stage = document.getElementById("previewStage");
      const btnDesktop = document.getElementById("btnVpDesktop");
      const btnMobile = document.getElementById("btnVpMobile");

      if (vp === "mobile") {
        stage.classList.remove("desktop-frame");
        stage.classList.add("mobile-frame");
        btnDesktop.classList.remove("active");
        btnMobile.classList.add("active");
        setViewMode("preview");
      } else {
        stage.classList.remove("mobile-frame");
        stage.classList.add("desktop-frame");
        btnMobile.classList.remove("active");
        btnDesktop.classList.add("active");
      }
    }

    function toggleTheme() {
      const html = document.documentElement;
      const isDark = html.getAttribute("data-theme") === "dark";
      const nextTheme = isDark ? "light" : "dark";
      html.setAttribute("data-theme", nextTheme);

      const label = document.getElementById("themeLabel");
      const icon = document.getElementById("themeIcon");

      if (nextTheme === "dark") {
        label.textContent = "Dark";
        icon.innerHTML = `<svg class="w-3.5 h-3.5" style="color: #38bdf8;" viewBox="0 0 16 16" fill="currentColor"><path d="M9.598 1.591a.749.749 0 0 1 .785-.175 7.001 7.001 0 1 1-8.967 8.967.75.75 0 0 1 .961-.96 5.5 5.5 0 0 0 7.046-7.046.75.75 0 0 1 .175-.786Zm1.616 1.945a7 7 0 0 1-7.678 7.678 5.499 5.499 0 1 0 7.678-7.678Z"></path></svg>`;
      } else {
        label.textContent = "Light";
        icon.innerHTML = `<svg class="w-3.5 h-3.5" style="color: #0284c7;" viewBox="0 0 16 16" fill="currentColor"><path d="M8 12a4 4 0 1 1 0-8 4 4 0 0 1 0 8Zm0-1.5a2.5 2.5 0 1 0 0-5 2.5 2.5 0 0 0 0 5Zm5.657-8.157a.75.75 0 0 1 0 1.061l-1.061 1.06a.749.749 0 0 1-1.275-.326.749.749 0 0 1 .215-.734l1.06-1.06a.75.75 0 0 1 1.06 0Zm-9.193 9.193a.75.75 0 0 1 0 1.06l-1.06 1.061a.75.75 0 1 1-1.061-1.06l1.06-1.061a.75.75 0 0 1 1.061 0ZM8 0a.75.75 0 0 1 .75.75v1.5a.75.75 0 0 1-1.5 0V.75A.75.75 0 0 1 8 0ZM3 8a.75.75 0 0 1-.75.75H.75a.75.75 0 0 1 0-1.5h1.5A.75.75 0 0 1 3 8Zm13 0a.75.75 0 0 1-.75.75h-1.5a.75.75 0 0 1 0-1.5h1.5A.75.75 0 0 1 16 8Zm-8 5a.75.75 0 0 1 .75.75v1.5a.75.75 0 0 1-1.5 0v-1.5A.75.75 0 0 1 8 13Zm3.536-1.464a.75.75 0 0 1 1.06 0l1.061 1.06a.75.75 0 0 1-1.06 1.061l-1.061-1.06a.75.75 0 0 1 0-1.061ZM2.343 2.343a.75.75 0 0 1 1.061 0l1.06 1.061a.751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018l-1.06-1.06a.75.75 0 0 1 0-1.06Z"></path></svg>`;
      }

      renderTechStack();
    }

    function copyMarkdown() {
      const textarea = document.createElement("textarea");
      textarea.value = RAW_README_MARKDOWN;
      textarea.style.position = "fixed";
      textarea.style.opacity = "0";
      document.body.appendChild(textarea);
      textarea.select();
      try {
        document.execCommand("copy");
      } catch (err) {
        console.error("Copy failed", err);
      }
      document.body.removeChild(textarea);

      const textEl = document.getElementById("copyBtnText");
      const btnEl = document.getElementById("btnCopyReadme");
      textEl.textContent = "Copied!";
      btnEl.style.backgroundColor = "var(--accent-soft)";
      setTimeout(() => {
        textEl.textContent = "Copy README.md";
        btnEl.style.backgroundColor = "";
      }, 1800);
    }

    /* =====================================================================
       INITIALIZE
    ===================================================================== */
    window.addEventListener("DOMContentLoaded", () => {
      document.getElementById("rawMarkdownOutput").textContent = RAW_README_MARKDOWN;
      renderTechStack();
      runTypingLoop();
    });
  </script>
</body>
</html>
