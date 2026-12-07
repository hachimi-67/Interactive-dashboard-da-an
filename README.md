# Interactive-dashboard-da-an
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>臺北市大安區 300m 綠覆率對住宅單價之空間影響與區位混雜拆解 — MGWR 空間計量互動系統</title>
  <style>
    :root {
      --bg-paper: #F4F2EC;
      --surface: #FFFFFF;
      --surface-alt: #F8FAFC;
      --surface-warm: #FFFBEB;
      --ink-dark: #0F172A;
      --ink-body: #334155;
      --ink-muted: #64748B;
      --border: #CBD5E1;
      --border-soft: #E2E8F0;
      --tier-high: #C0392B;
      --tier-mid: #E67E22;
      --tier-low: #5D6D7E;
      --accent-teal: #0D7A6F;
      --accent-teal-soft: #F0FDFA;
      --font-sans: "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      --font-serif: "Noto Serif TC", "PMingLiU", "Songti TC", Georgia, serif;
      --font-mono: "JetBrains Mono", "Cascadia Mono", "Consolas", "SFMono-Regular", monospace;
      --radius-lg: 14px;
      --radius-md: 10px;
      --radius-sm: 7px;
      --shadow-sm: 0 1px 3px rgba(15, 23, 42, 0.06), 0 1px 2px rgba(15, 23, 42, 0.04);
      --shadow-md: 0 4px 12px rgba(15, 23, 42, 0.08);
    }

    *, *::before, *::after { box-sizing: border-box; }

    html, body {
      margin: 0;
      padding: 0;
      background-color: var(--bg-paper);
      color: var(--ink-dark);
      font-family: var(--font-sans);
      font-size: 13px;
      line-height: 1.45;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }

    body {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    button {
      font-family: inherit;
      cursor: pointer;
      border: none;
      background: transparent;
      color: inherit;
    }

    .serif-title { font-family: var(--font-serif); }
    .mono-num { font-family: var(--font-mono); font-variant-numeric: tabular-nums; }
    .hidden { display: none !important; }

    input[type="range"] {
      accent-color: var(--accent-teal);
      width: 100%;
      cursor: pointer;
    }

    /* ===================================================================== */
    /* TOP COMMAND BAR (Compact Viewport-First Header)                       */
    /* ===================================================================== */
    .top-header {
      background: var(--surface);
      border-bottom: 2px solid var(--ink-dark);
      position: sticky;
      top: 0;
      z-index: 40;
      box-shadow: var(--shadow-sm);
    }

    .fluid-shell {
      width: 100%;
      max-width: 1920px;
      margin: 0 auto;
      padding: 0 clamp(10px, 1.2vw, 22px);
    }

    .header-inner {
      padding-top: 7px;
      padding-bottom: 7px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .header-row-top {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .brand-group {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
      min-width: 0;
    }

    .main-title {
      margin: 0;
      font-size: clamp(14.5px, 1.15vw, 18.5px);
      font-weight: 800;
      color: var(--ink-dark);
      letter-spacing: -0.01em;
      line-height: 1.25;
    }

    .meta-badges {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 5px;
      font-size: 11px;
      font-weight: 600;
    }

    .badge-dark {
      background: var(--ink-dark);
      color: #FFFFFF;
      padding: 2px 7px;
      border-radius: 5px;
      font-weight: 700;
    }

    .badge-soft {
      background: #F1F5F9;
      color: #334155;
      border: 1px solid var(--border);
      padding: 1.5px 7px;
      border-radius: 5px;
    }

    .header-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 6px;
      flex-shrink: 0;
    }

    .global-status-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: #F1F5F9;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 3px 9px;
      font-size: 11.5px;
    }

    .status-label { color: #475569; font-weight: 600; }
    .status-sep { color: #CBD5E1; }

    .slope-val { font-weight: 800; white-space: nowrap; }
    .slope-neg { color: #B91C1C; }
    .slope-neu { color: #475569; }
    .slope-pos { color: #047857; }

    .sig-badge {
      display: inline-flex;
      align-items: center;
      font-size: 10.5px;
      font-weight: 700;
      padding: 2px 7px;
      border-radius: 5px;
      white-space: nowrap;
      line-height: 1.25;
      border: 1px solid transparent;
    }
    .sig-neg { background: #FEE2E2; color: #991B1B; border-color: #FECACA; }
    .sig-neu { background: #E2E8F0; color: #334155; border-color: #CBD5E1; }
    .sig-nob0 { background: #CCFBF1; color: #115E59; border-color: #5EEAD4; }
    .sig-mgwr { background: #FEF3C7; color: #92400E; border-color: #FCD34D; }

    .win-ctrl-btn {
      display: inline-flex;
      align-items: center;
      gap: 3px;
      padding: 3px 8px;
      border-radius: 6px;
      font-size: 11px;
      font-weight: 700;
      border: 1px solid var(--border);
      background: var(--surface-alt);
      color: var(--ink-body);
      transition: background 0.15s, color 0.15s, border-color 0.15s;
      white-space: nowrap;
    }
    .win-ctrl-btn:hover { background: #E2E8F0; color: var(--ink-dark); border-color: #94A3B8; }
    .win-ctrl-btn-active { background: var(--ink-dark); color: #FFFFFF; border-color: var(--ink-dark); }
    .win-ctrl-btn-active:hover { background: #1E293B; color: #FFFFFF; }

    .win-ctrl-btn-dark {
      display: inline-flex;
      align-items: center;
      gap: 3px;
      padding: 3px 8px;
      border-radius: 6px;
      font-size: 11px;
      font-weight: 700;
      border: 1px solid rgba(255, 255, 255, 0.22);
      background: rgba(255, 255, 255, 0.08);
      color: #E2E8F0;
      transition: background 0.15s, color 0.15s;
      white-space: nowrap;
    }
    .win-ctrl-btn-dark:hover { background: rgba(255, 255, 255, 0.18); color: #FFFFFF; }
    .win-ctrl-btn-dark.win-ctrl-btn-active { background: #F59E0B; color: #0F172A; border-color: #F59E0B; }

    /* Storyline Bar */
    .story-bar {
      padding-top: 6px;
      border-top: 1px solid var(--border-soft);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .story-hint {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      font-size: 11px;
      font-weight: 700;
      color: #475569;
      flex-shrink: 0;
    }

    .dot-pulse {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: #059669;
      display: inline-block;
    }

    .story-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 6px;
      flex: 1;
    }

    .story-step-btn {
      padding: 5px 10px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: #FFFFFF;
      color: var(--ink-body);
      text-align: left;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      transition: all 0.15s ease;
      min-width: 0;
    }
    .story-step-btn:hover { background: #F8FAFC; border-color: #94A3B8; }
    .story-step-btn.step-pill-active {
      background: var(--ink-dark);
      color: #FFFFFF;
      border-color: var(--ink-dark);
      box-shadow: 0 3px 10px rgba(15, 23, 42, 0.18);
    }

    .step-kicker { font-size: 9.5px; font-weight: 700; opacity: 0.72; line-height: 1.1; }
    .step-label { font-size: 11.5px; font-weight: 700; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
    .step-metric { font-size: 11.5px; font-weight: 800; white-space: nowrap; flex-shrink: 0; }
    .step-m-red { color: #DC2626; }
    .step-m-amber { color: #D97706; }
    .step-m-green { color: #059669; }
    .step-m-sky { color: #0284C7; }
    .step-pill-active .step-m-red { color: #FCA5A5; }
    .step-pill-active .step-m-amber { color: #FCD34D; }
    .step-pill-active .step-m-green { color: #6EE7B7; }
    .step-pill-active .step-m-sky { color: #7DD3FC; }

    /* Permanent Compact Presentation Layout */
    .meta-badges,
    .panel-subtitle,
    .story-hint { display: none !important; }
    .header-inner { padding-top: 5px; padding-bottom: 5px; gap: 4px; }
    .workspace-main { padding-top: 6px; padding-bottom: 6px; gap: 6px; }
    .panel-card { padding: 8px 10px; }

    /* ===================================================================== */
    /* MAIN WORKSPACE (Viewport-First Cockpit: Stage on Top, Dock Below)     */
    /* ===================================================================== */
    .workspace-main {
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 10px;
      padding-top: 9px;
      padding-bottom: 10px;
    }

    /* Collapsed Panels Restoration Bar */
    .collapsed-dock-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 6px;
      background: #E2E8F0;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 5px 10px;
      font-size: 11.5px;
      font-weight: 700;
      color: var(--ink-body);
    }

    /* PRIMARY STAGE: Scatter + Map + Controls */
    .stage-grid {
      display: grid;
      grid-template-columns: minmax(0, 1.32fr) minmax(0, 1fr) 328px;
      gap: 10px;
      align-items: stretch;
    }
    @media (min-width: 1536px) {
      .stage-grid { grid-template-columns: minmax(0, 1.35fr) minmax(0, 1fr) 348px; }
    }
    @media (max-width: 1199px) {
      .stage-grid { grid-template-columns: minmax(0, 1.15fr) minmax(0, 1fr); }
      .stage-grid #panelControls { grid-column: 1 / -1; }
    }
    @media (max-width: 860px) {
      .stage-grid { grid-template-columns: minmax(0, 1fr); }
    }

    /* Dynamic Grid Templates when panels are folded or maximized */
    .stage-grid.cols-1 { grid-template-columns: minmax(0, 1fr) !important; }
    .stage-grid.cols-2-sm { grid-template-columns: minmax(0, 1.25fr) minmax(0, 1fr) !important; }
    .stage-grid.cols-2-sc { grid-template-columns: minmax(0, 1fr) 340px !important; }
    .stage-grid.cols-2-mc { grid-template-columns: minmax(0, 1fr) 340px !important; }
    @media (max-width: 900px) {
      .stage-grid.cols-2-sm,
      .stage-grid.cols-2-sc,
      .stage-grid.cols-2-mc { grid-template-columns: minmax(0, 1fr) !important; }
    }

    .panel-card {
      background: var(--surface);
      border: 1.5px solid var(--border-soft);
      border-radius: var(--radius-lg);
      padding: 10px 12px;
      box-shadow: var(--shadow-sm);
      display: flex;
      flex-direction: column;
      min-width: 0;
    }

    .panel-card-dark {
      background: var(--ink-dark);
      color: #FFFFFF;
      border-color: #1E293B;
    }

    .panel-head {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 6px;
    }

    .panel-title-wrap { min-width: 0; }
    .panel-title {
      margin: 0;
      font-size: 13.5px;
      font-weight: 800;
      color: var(--ink-dark);
      line-height: 1.25;
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }
    .panel-card-dark .panel-title { color: #FCD34D; }
    .panel-subtitle {
      margin: 2px 0 0;
      font-size: 11px;
      color: var(--ink-muted);
    }

    .panel-head-ctrls {
      display: flex;
      align-items: center;
      gap: 4px;
      flex-shrink: 0;
    }

    /* Toolbars inside Scatter & Map */
    .panel-toolbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 5px;
      background: #F1F5F9;
      border: 1px solid var(--border-soft);
      border-radius: 8px;
      padding: 4px 6px;
      margin-bottom: 6px;
    }

    .toolbar-label {
      font-size: 11px;
      font-weight: 700;
      color: #475569;
      white-space: nowrap;
      padding: 0 2px;
    }

    .toolbar-btns {
      display: flex;
      flex-wrap: wrap;
      gap: 4px;
      flex: 1;
      min-width: 0;
    }

    .seg-btn {
      flex: 1;
      min-width: max-content;
      padding: 3.5px 7px;
      border-radius: 6px;
      font-size: 11px;
      font-weight: 700;
      text-align: center;
      transition: all 0.15s ease;
      border: 1px solid transparent;
      white-space: nowrap;
    }

    .seg-btn-rose { background: #FFF1F2; color: #C0392B; border-color: #FECDD3; }
    .seg-btn-rose:hover { background: #FFE4E6; }
    .seg-btn-emerald { background: #ECFDF5; color: #065F46; border-color: #A7F3D0; }
    .seg-btn-emerald:hover { background: #D1FAE5; }
    .seg-btn-amber { background: #FFFBEB; color: #92400E; border-color: #FDE68A; }
    .seg-btn-amber:hover { background: #FEF3C7; }
    .seg-btn-neutral { background: transparent; color: #334155; }
    .seg-btn-neutral:hover { background: rgba(255, 255, 255, 0.85); }
    .seg-btn-active { background: var(--ink-dark) !important; color: #FFFFFF !important; border-color: var(--ink-dark) !important; box-shadow: 0 1px 3px rgba(15, 23, 42, 0.2); }

    .bookmark-strip {
      display: flex;
      align-items: center;
      gap: 4px;
      flex-wrap: wrap;
      margin-bottom: 6px;
    }

    /* Canvas Wrappers */
    .panel-body {
      flex: 1;
      display: flex;
      flex-direction: column;
      min-height: 0;
    }

    .canvas-wrap {
      position: relative;
      width: 100%;
      flex: 1 0 auto;
      min-height: 240px;
      height: 410px;
      border-radius: 10px;
      border: 1px solid var(--border-soft);
      overflow: hidden;
      background: #FFFFFF;
    }
    .canvas-wrap.map-bg { background: #F8FAFC; }

    .canvas-wrap canvas {
      position: absolute;
      inset: 0;
      display: block;
      width: 100%;
      height: 100%;
      cursor: crosshair;
      touch-action: none;
    }

    .panel-footer {
      margin-top: 6px;
      padding-top: 6px;
      border-top: 1px solid var(--border-soft);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      font-size: 11px;
      font-weight: 600;
      color: var(--ink-body);
    }

    .legend-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }
    .legend-item {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      white-space: nowrap;
    }
    .legend-dot {
      width: 9px;
      height: 9px;
      border-radius: 50%;
      display: inline-block;
      flex-shrink: 0;
    }

    /* ===================================================================== */
    /* RIGHT CONTROL RAIL (#panelControls)                                   */
    /* ===================================================================== */
    .controls-stack {
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 8px;
      justify-content: space-between;
    }

    .slider-card {
      background: var(--surface-warm);
      border: 1.5px solid #FCD34D;
      border-radius: 11px;
      padding: 10px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .slider-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
    }

    .slider-title {
      font-size: 12.5px;
      font-weight: 800;
      color: var(--ink-dark);
    }

    .stage-switcher {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 4px;
      background: rgba(255, 255, 255, 0.92);
      border: 1px solid rgba(245, 158, 11, 0.45);
      border-radius: 8px;
      padding: 3px;
    }

    .stage-btn {
      padding: 5px 4px;
      border-radius: 6px;
      text-align: center;
      line-height: 1.25;
      font-size: 11px;
      font-weight: 700;
      color: #334155;
      transition: all 0.15s ease;
    }
    .stage-btn:hover { background: #FEF3C7; }
    .stage-btn.active { background: var(--ink-dark); color: #FFFFFF; box-shadow: var(--shadow-sm); }
    .stage-btn-sub { font-size: 10.5px; font-weight: 800; margin-top: 2px; }
    .stage-btn-sub.nob0-idle { color: #047857; }
    .stage-btn-sub.nob0-act { color: #6EE7B7; }
    .stage-btn-sub.mgwr-idle { color: #0369A1; }
    .stage-btn-sub.mgwr-act { color: #7DD3FC; }

    .slider-ticks {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 4px;
      font-size: 10.5px;
      font-weight: 700;
      color: #475569;
    }

    .play-btn {
      width: 100%;
      padding: 8px 10px;
      border-radius: 8px;
      background: var(--ink-dark);
      color: #FFFFFF;
      font-size: 12px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      transition: background 0.15s;
      box-shadow: var(--shadow-sm);
    }
    .play-btn:hover { background: #1E293B; }

    /* Econometric Diagnosis Details Box */
    .diag-box {
      background: #FFFFFF;
      border: 1px solid #FDE68A;
      border-radius: 9px;
      padding: 6px 8px;
      font-size: 11px;
      color: #334155;
      line-height: 1.48;
    }
    .diag-box summary {
      cursor: pointer;
      font-weight: 800;
      color: #0F172A;
      font-size: 11.5px;
      list-style: none;
      display: flex;
      align-items: center;
      justify-content: space-between;
      user-select: none;
    }
    .diag-box summary::-webkit-details-marker { display: none; }
    .diag-box summary::after { content: "▾"; font-size: 11px; color: #64748B; }
    .diag-box:not([open]) summary::after { content: "▸"; }

    .diag-list {
      margin-top: 6px;
      display: flex;
      flex-direction: column;
      gap: 5px;
    }
    .diag-item {
      padding: 4px 6px;
      border-radius: 6px;
      border: 1px solid transparent;
      transition: all 0.15s;
    }
    .diag-item.hl-nob0 { background: #ECFDF5; border-color: #6EE7B7; }
    .diag-item.hl-mgwr { background: #F0F9FF; border-color: #BAE6FD; }
    .diag-item.dim { opacity: 0.76; }
    .diag-foot {
      padding: 4px 6px 0;
      border-top: 1px solid #FEF3C7;
      font-size: 10.5px;
      color: #475569;
    }

    /* Layer Switches Card */
    .layers-card {
      background: var(--surface-alt);
      border: 1px solid var(--border-soft);
      border-radius: 10px;
      padding: 8px 10px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }
    .layers-title {
      font-size: 11px;
      font-weight: 800;
      color: #475569;
      text-transform: uppercase;
      letter-spacing: 0.02em;
    }
    .layer-toggle {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      font-size: 11.5px;
      font-weight: 700;
      color: var(--ink-dark);
      cursor: pointer;
    }
    .layer-toggle input {
      width: 15px;
      height: 15px;
      accent-color: var(--ink-dark);
      cursor: pointer;
    }

    /* ===================================================================== */
    /* BOTTOM UNIFIED EVIDENCE DOCK (Window A + Window B)                    */
    /* ===================================================================== */
    .dock-grid {
      display: grid;
      grid-template-columns: minmax(0, 1.15fr) minmax(0, 1fr);
      gap: 10px;
      align-items: stretch;
    }
    .dock-grid.dock-max-one { grid-template-columns: minmax(0, 1fr) !important; }
    @media (max-width: 1080px) {
      .dock-grid { grid-template-columns: minmax(0, 1fr); }
    }

    .dock-body {
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 7px;
      margin-top: 4px;
    }

    .spotlight-strip {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      background: var(--surface-alt);
      border: 1px solid var(--border-soft);
      border-radius: 9px;
      padding: 4px 8px;
    }

    .spotlight-group {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 4px;
    }

    .spot-btn {
      padding: 2.5px 8px;
      border-radius: 6px;
      font-size: 11px;
      font-weight: 700;
      border: 1px solid transparent;
      transition: all 0.15s;
      white-space: nowrap;
    }

    .target-strip-dark {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 9px;
      padding: 4px 10px;
      min-height: 30px;
    }

    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 6px;
      flex: 1;
    }
    @media (max-width: 680px) {
      .kpi-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    }

    .kpi-card {
      background: var(--surface-alt);
      border: 1px solid var(--border-soft);
      border-radius: 9px;
      padding: 6px 8px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      min-width: 0;
    }
    .kpi-card.teal { background: #F0FDFA; border-color: #99F6E4; }
    .kpi-card.dark { background: rgba(255, 255, 255, 0.08); border-color: rgba(255, 255, 255, 0.12); }

    .kpi-label {
      font-size: 10.5px;
      font-weight: 700;
      color: var(--ink-muted);
      line-height: 1.2;
    }
    .kpi-card.teal .kpi-label { color: #134E4A; }
    .kpi-card.dark .kpi-label { color: #CBD5E1; }

    .kpi-val {
      font-size: clamp(12.5px, 0.95vw, 14px);
      font-weight: 800;
      color: var(--ink-dark);
      margin-top: 2px;
      line-height: 1.25;
      word-break: break-word;
    }
    .kpi-sub {
      font-size: 10px;
      font-weight: 700;
      color: #475569;
      margin-top: 2px;
      line-height: 1.25;
    }
    .kpi-card.dark .kpi-sub { color: #94A3B8; }

    .tier-bar {
      width: 100%;
      height: 5px;
      border-radius: 99px;
      background: #E2E8F0;
      overflow: hidden;
      display: flex;
      margin: 4px 0 2px;
    }

    .summary-banner {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      background: var(--surface-alt);
      border: 1px solid var(--border-soft);
      border-radius: 9px;
      padding: 5px 9px;
      font-size: 11.5px;
    }
    .summary-banner.dark {
      background: rgba(255, 255, 255, 0.06);
      border-color: rgba(255, 255, 255, 0.12);
    }

    .bldg-pill {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      background: #FFFFFF;
      border: 1px solid var(--border-soft);
      border-radius: 6px;
      padding: 2px 7px;
      font-size: 11px;
      flex-shrink: 0;
    }

    .clear-btn {
      padding: 2.5px 7px;
      border-radius: 6px;
      font-size: 11px;
      font-weight: 700;
      background: #FEF2F2;
      color: #B91C1C;
      border: 1px solid #FECACA;
      white-space: nowrap;
    }
    .clear-btn:hover { background: #FEE2E2; }

    .unlock-btn {
      padding: 2.5px 8px;
      border-radius: 6px;
      font-size: 11px;
      font-weight: 800;
      background: #FBBF24;
      color: #0F172A;
      white-space: nowrap;
    }
    .unlock-btn:hover { background: #FCD34D; }

    .status-badge-sm {
      font-size: 11px;
      font-weight: 800;
      padding: 2px 7px;
      border-radius: 5px;
      color: #FFFFFF;
      background: var(--ink-dark);
      white-space: nowrap;
    }

    .dot-ind {
      width: 9px;
      height: 9px;
      border-radius: 50%;
      display: inline-block;
      flex-shrink: 0;
    }

    @media (max-width: 760px) {
      .story-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .story-bar { flex-direction: column; align-items: stretch; }
      .global-status-pill { width: 100%; justify-content: center; flex-wrap: wrap; }
    }
  </style>
</head>
<body>

  <!-- =================================================================== -->
  <!-- TOP COMMAND BAR (Compact Single/1.5-Row Header + 4-Step Storyline)  -->
  <!-- =================================================================== -->
  <header class="top-header">
    <div class="fluid-shell header-inner">
      <div class="header-row-top">
        <div class="brand-group">
          <h1 class="serif-title main-title">
            臺北市大安區 300m 綠覆率對住宅單價之空間影響與區位混雜拆解
          </h1>
          <div id="headerBadgesRow" class="meta-badges">
            <span class="badge-dark mono-num">n = 5,209 筆</span>
            <span class="badge-soft mono-num">TWD97 / EPSG:3826</span>
            <span class="badge-soft">FWL 偏殘差與 MGWR 拆解</span>
          </div>
        </div>

        <div class="header-actions">
          <div class="global-status-pill">
            <span class="status-label">全體合併斜率：</span>
            <span id="metricPooledSlope" class="mono-num slope-val slope-neg">-3.75%***</span>
            <span id="metricPooledSigBadge" class="sig-badge sig-neg">顯著負向 p&lt;0.001</span>
            <span class="status-sep">|</span>
            <span class="status-label">地段落差：</span>
            <span id="metricGapPct" class="mono-num slope-val">100%</span>
          </div>
          <button id="resetAllBtn" type="button" class="win-ctrl-btn" title="還原所有視窗、框選與初始參數">
            <span>↺ 重置</span>
          </button>
          <button id="toggleHeaderCollapseBtn" type="button" class="win-ctrl-btn" title="收合或展開四步口試敘事列">
            <span>▲ 收合步進</span>
          </button>
        </div>
      </div>

      <!-- Collapsible 4-Step Oral Defense Storyline Bar -->
      <div id="headerCollapsibleBody" class="story-bar">
        <div class="story-hint">
          <span class="dot-pulse"></span>
          <span>鍵盤 ← / → 切換 · Space 演示 · F 簡報</span>
        </div>
        <div class="story-grid">
          <button type="button" data-story-step="1" class="story-step-btn">
            <div style="min-width:0">
              <div class="step-kicker mono-num">STEP 01</div>
              <div class="step-label">全域區位混雜假象</div>
            </div>
            <span class="step-metric mono-num step-m-red">-3.75%***</span>
          </button>
          <button type="button" data-story-step="2" class="story-step-btn">
            <div style="min-width:0">
              <div class="step-kicker mono-num">STEP 02</div>
              <div class="step-label">局部地段溢價分群</div>
            </div>
            <span class="step-metric step-m-amber">區位錯置</span>
          </button>
          <button type="button" data-story-step="3" class="story-step-btn step-pill-active">
            <div style="min-width:0">
              <div class="step-kicker mono-num">STEP 03</div>
              <div class="step-label">分群內部真實趨勢</div>
            </div>
            <span class="step-metric mono-num step-m-green">+4.04%***</span>
          </button>
          <button type="button" data-story-step="4" class="story-step-btn">
            <div style="min-width:0">
              <div class="step-kicker mono-num">STEP 04</div>
              <div class="step-label">兩階段拆解區位混雜</div>
            </div>
            <span id="step4TargetBadge" class="step-metric mono-num step-m-sky">→ +1.62%</span>
          </button>
        </div>
      </div>
    </div>
  </header>

  <!-- =================================================================== -->
  <!-- MAIN WORKSPACE: CHART-FIRST DEFENSE COCKPIT                         -->
  <!-- =================================================================== -->
  <main class="fluid-shell workspace-main">

    <!-- Non-disruptive Collapsed Panels Dock Bar -->
    <div id="collapsedDockBar" class="collapsed-dock-bar hidden">
      <span>已收合面板：</span>
      <div id="collapsedDockPills" style="display:flex;flex-wrap:wrap;gap:6px;"></div>
    </div>

    <!-- ================================================================= -->
    <!-- PRIMARY STAGE: DUAL-CANVAS EVIDENCE + FIXED-MIN-WIDTH CONTROLS    -->
    <!-- ================================================================= -->
    <div id="mainPanelsGrid" class="stage-grid">

      <!-- PANEL 1: FWL PARTIAL RESIDUAL SCATTER PLOT -->
      <section id="panelScatter" class="panel-card">
        <div id="panelScatterHeader">
          <div class="panel-head">
            <div class="panel-title-wrap">
              <h2 class="panel-title">FWL 雙軸偏殘差散佈圖（控制建物與區位變數後）</h2>
              <p class="panel-subtitle">支援<strong>拖曳新建框選 / 按住方框平移</strong>，與地圖雙向即時連動</p>
            </div>
            <div class="panel-head-ctrls">
              <button type="button" data-maximize-panel="panelScatter" class="maximize-panel-btn win-ctrl-btn" title="放大或還原此視窗">
                <span>⤢ 放大</span>
              </button>
              <button type="button" data-fold-panel="panelScatter" class="fold-panel-btn win-ctrl-btn" title="收合此視窗至頂部標籤列">
                <span>− 收合</span>
              </button>
            </div>
          </div>

          <div class="panel-toolbar">
            <span class="toolbar-label">象限對照：</span>
            <div class="toolbar-btns">
              <button id="brushTopLeftBtn" type="button" data-scatter-preset="SCATTER_TL" class="scatter-preset-btn seg-btn seg-btn-rose" title="框選散佈圖左上象限（低綠覆×高地價商業核心群，n=822）">
                🔍 左上高地價群 (n=822)
              </button>
              <button id="brushFoothillBtn" type="button" data-scatter-preset="SCATTER_BR" class="scatter-preset-btn seg-btn seg-btn-emerald" title="框選散佈圖右下象限（高綠覆×低地價山麓邊陲群，n=363）">
                🔍 右下高綠覆群 (n=363)
              </button>
            </div>
          </div>
        </div>

        <div id="panelScatterBody" class="panel-body">
          <div id="scatterCanvasWrap" class="canvas-wrap">
            <canvas id="fwlScatterCanvas"></canvas>
          </div>
          <div id="panelScatterFooter" class="panel-footer">
            <div class="legend-row">
              <span class="legend-item"><span class="legend-dot" style="background:#C0392B"></span><span id="legSlopeHigh">高溢價 (+0.84% n.s.)</span></span>
              <span class="legend-item"><span class="legend-dot" style="background:#E67E22"></span><span id="legSlopeMid">中溢價 (+4.04% ***)</span></span>
              <span class="legend-item"><span class="legend-dot" style="background:#5D6D7E"></span><span id="legSlopeLow">低溢價 (-2.05% ***)</span></span>
            </div>
            <span class="mono-num" style="color:#64748B;">FWL 偏殘差</span>
          </div>
        </div>
      </section>

      <!-- PANEL 2: DA'AN DISTRICT GEOJSON LINKED SPATIAL MAP -->
      <section id="panelMap" class="panel-card">
        <div id="panelMapHeader">
          <div class="panel-head">
            <div class="panel-title-wrap">
              <h2 class="panel-title">大安區空間分布連動地圖</h2>
              <p class="panel-subtitle">行政區界底圖，支援<strong>拖曳框選 / 平移</strong>與快捷街廓書籤</p>
            </div>
            <div class="panel-head-ctrls">
              <button type="button" data-maximize-panel="panelMap" class="maximize-panel-btn win-ctrl-btn" title="放大或還原此視窗">
                <span>⤢ 放大</span>
              </button>
              <button type="button" data-fold-panel="panelMap" class="fold-panel-btn win-ctrl-btn" title="收合此視窗至頂部標籤列">
                <span>− 收合</span>
              </button>
            </div>
          </div>

          <div class="panel-toolbar">
            <span class="toolbar-label">著色：</span>
            <div class="toolbar-btns">
              <button type="button" data-map-color="GROUP" class="map-color-btn seg-btn seg-btn-active">三分位分群</button>
              <button type="button" data-map-color="B0" class="map-color-btn seg-btn seg-btn-neutral">地段溢價熱區</button>
              <button type="button" data-map-color="GCR" class="map-color-btn seg-btn seg-btn-neutral">綠覆率分布</button>
            </div>
          </div>

          <div class="bookmark-strip">
            <span class="toolbar-label">街廓書籤：</span>
            <button type="button" data-map-bookmark="FOOTHILL" class="map-bookmark-btn seg-btn seg-btn-emerald" title="框選東南山麓（臥龍街/富陽公園高綠覆邊陲群）">📍 東南山麓</button>
            <button type="button" data-map-bookmark="PARK_CORE" class="map-bookmark-btn seg-btn seg-btn-amber" title="框選大安森林公園與青田永康核心街廓">📍 森林公園</button>
            <button type="button" data-map-bookmark="COMM_CORRIDOR" class="map-bookmark-btn seg-btn seg-btn-rose" title="框選忠孝敦南商業走廊">📍 忠孝敦南</button>
          </div>
        </div>

        <div id="panelMapBody" class="panel-body">
          <div id="mapCanvasWrap" class="canvas-wrap map-bg">
            <canvas id="daanMapCanvas"></canvas>
          </div>
          <div id="panelMapFooter" class="panel-footer">
            <div id="mapColorLegendBar" class="legend-row"></div>
            <span class="mono-num" style="font-weight:800;color:#0F172A;">N ▲</span>
          </div>
        </div>
      </section>

      <!-- PANEL 3: INTERACTIVE CONTROL RAIL (Min-Width Protected) -->
      <aside id="panelControls" class="panel-card">
        <div class="panel-head" style="border-bottom:1px solid var(--border-soft);padding-bottom:6px;margin-bottom:8px;">
          <h3 class="panel-title">互動控制面板</h3>
          <div class="panel-head-ctrls">
            <button type="button" data-maximize-panel="panelControls" class="maximize-panel-btn win-ctrl-btn" title="放大或還原此視窗">
              <span>⤢ 放大</span>
            </button>
            <button type="button" data-fold-panel="panelControls" class="fold-panel-btn win-ctrl-btn" title="收合此視窗至頂部標籤列">
              <span>− 收合</span>
            </button>
          </div>
        </div>

        <div id="panelControlsBody" class="controls-stack">
          <!-- Priority 1: Two-Stage Confounding Removal Slider -->
          <div class="slider-card">
            <div class="slider-head">
              <label for="sliderLocationGap" class="slider-title">高/低地價區基底落差</label>
              <span id="badgeLocationGap" class="badge-dark mono-num">100%</span>
            </div>

            <div class="stage-switcher">
              <button id="modeNob0Btn" type="button" class="stage-btn active" title="扣除局部截距（bw=50）；HC3 t=4.71、門牌群聚 t=2.35，截距為估計值，顯著性僅供參考">
                <div>階段一：僅扣截距</div>
                <div class="stage-btn-sub mono-num nob0-act">→ +1.62% (拆解)</div>
              </button>
              <button id="modeMgwrBtn" type="button" class="stage-btn" title="階段二由 MGWR 局部參數推算模擬，與 MGWR 估計同源">
                <div>階段二：完整MGWR</div>
                <div class="stage-btn-sub mono-num mgwr-idle">→ +2.58% (n.s.)</div>
              </button>
            </div>

            <input id="sliderLocationGap" type="range" min="0" max="100" step="1" value="100" />

            <div class="slider-ticks mono-num">
              <span id="sliderTickLeft">0% (+1.62%)</span>
              <span id="sliderTickMid">30% (0.00%)</span>
              <span id="sliderTickRight">100% (-3.75%***)</span>
            </div>

            <button id="btnPlayLocationGap" type="button" class="play-btn">
              <span>▶ 自動演示：消除地段落差 (100% → 0%)</span>
            </button>

            <!-- Collapsible Econometric Diagnosis -->
            <details id="simpleStageNote" class="diag-box" open>
              <summary>兩階段拆解與顯著性診斷 (85% vs 15%)</summary>
              <div class="diag-list">
                <div id="noteBulletStage1" class="diag-item hl-nob0">
                  <strong>• 階段一 (+1.62%，佔 85%)</strong>：僅扣局部截距（<span class="mono-num">bw=50</span>；<span class="mono-num" style="font-weight:700;color:#047857;">HC3 t=4.71｜門牌群聚 t=2.35</span>），<strong>截距為估計值，顯著性僅供參考</strong>。
                </div>
                <div id="noteBulletStage2" class="diag-item dim">
                  <strong>• 階段二 (+2.58%，再消剩餘 15%)</strong>：控制<strong>商業區、車位、面積與屋齡</strong>局部斜率差異，收斂至 <span class="mono-num" style="font-weight:700;color:#0369A1;">+2.58%</span>（<strong>由 MGWR 推算模擬，與 MGWR 估計同源</strong>）。
                </div>
                <div class="diag-foot">
                  <strong>• 顯著性診斷 (p=0.056)</strong>：達 90% 顯著（95% 下 n.s.），主因多尺度參數（<span class="mono-num">ENP=797</span>）使標準誤放大 3.5 倍，且高價核心區綠地溢價<strong>可能已趨飽和</strong>（<span class="mono-num">+0.84% n.s.</span>）。
                </div>
              </div>
            </details>
          </div>

          <!-- Priority 2: Independent Layer Toggles -->
          <div class="layers-card">
            <div class="layers-title">散佈圖與分群圖層開關</div>
            <label class="layer-toggle" for="chkPooledLine">
              <span>全體合併 OLS 迴歸線（黑色虛線）</span>
              <input id="chkPooledLine" type="checkbox" checked />
            </label>
            <label class="layer-toggle" for="chkSubgroupColors">
              <span>MGWR 局部截距三分位著色與重心</span>
              <input id="chkSubgroupColors" type="checkbox" checked />
            </label>
            <label class="layer-toggle" for="chkSubgroupLines">
              <span>分群內部迴歸實線趨勢線</span>
              <input id="chkSubgroupLines" type="checkbox" checked />
            </label>
          </div>
        </div>
      </aside>

    </div>

    <!-- ================================================================= -->
    <!-- BOTTOM UNIFIED EVIDENCE DOCK: MACRO SUBSAMPLE + MICRO INSPECTOR   -->
    <!-- ================================================================= -->
    <div id="topInspectionGrid" class="dock-grid">

      <!-- DOCK LEFT (Window A): 框選與分群子樣本分析 -->
      <section id="panelBrushAnalysis" class="panel-card">
        <div class="panel-head" style="margin-bottom:4px;">
          <div class="panel-title-wrap" style="display:flex;align-items:center;gap:7px;flex-wrap:wrap;">
            <span class="dot-ind" style="background:#0D9488;"></span>
            <h2 class="panel-title">框選與分群子樣本分析</h2>
            <span id="brushStatusBadge" class="status-badge-sm mono-num">全區母體 (n = 5,209 筆 · 100%)</span>
          </div>
          <div class="panel-head-ctrls">
            <button id="clearBrushBtn" type="button" class="clear-btn hidden">✕ 清除框選</button>
            <button type="button" data-maximize-top="panelBrushAnalysis" class="maximize-top-btn win-ctrl-btn" title="放大或還原此分析視窗"><span>⤢ 放大</span></button>
            <button type="button" data-collapse-target="brushAnalysisBody" class="collapse-section-btn win-ctrl-btn"><span>− 摺疊</span></button>
          </div>
        </div>

        <div id="brushAnalysisBody" class="dock-body">
          <div class="spotlight-strip">
            <div class="spotlight-group">
              <span class="toolbar-label">分群聚光燈：</span>
              <button type="button" data-spotlight="ALL" class="spot-btn spotlight-btn">全部三群</button>
              <button type="button" data-spotlight="高" class="spot-btn spotlight-btn">● 高溢價</button>
              <button type="button" data-spotlight="中" class="spot-btn spotlight-btn">● 中溢價</button>
              <button type="button" data-spotlight="低" class="spot-btn spotlight-btn">● 低溢價</button>
            </div>
            <div class="bldg-pill">
              <span style="font-weight:700;color:#64748B;">建物：</span>
              <span id="brushCardBtype" style="font-weight:800;color:#0F172A;">大樓佔 44%</span>
              <span style="color:#CBD5E1;">·</span>
              <span id="brushCardAgeArea" class="mono-num" style="font-weight:700;color:#475569;">均齡 33.8年 · 35.9坪</span>
            </div>
          </div>

          <div class="kpi-grid">
            <div class="kpi-card">
              <div class="kpi-label">選取樣本與分群占比</div>
              <div id="brushCardCount" class="kpi-val mono-num">5,209 筆</div>
              <div class="tier-bar">
                <div id="brushBarHigh" style="width:33.3%;background:#C0392B;height:100%;"></div>
                <div id="brushBarMid" style="width:33.3%;background:#E67E22;height:100%;"></div>
                <div id="brushBarLow" style="width:33.4%;background:#5D6D7E;height:100%;"></div>
              </div>
              <div id="brushCardTierMix" class="kpi-sub mono-num">高33% 中33% 低34%</div>
            </div>

            <div class="kpi-card">
              <div class="kpi-label">原始 → 扣除後均價</div>
              <div id="brushCardPrice" class="kpi-val mono-num">102.5→103.5萬</div>
              <div id="brushCardB0Sub" class="kpi-sub mono-num">溢價 -1.7% (-1.0萬)</div>
            </div>

            <div class="kpi-card">
              <div class="kpi-label">平均 300m 綠覆率</div>
              <div id="brushCardGcr" class="kpi-val mono-num" style="color:#047857;">23.5%</div>
              <div id="brushCardGcrDiff" class="kpi-sub mono-num">較全區均值 +0.0 pp</div>
            </div>

            <div class="kpi-card teal">
              <div class="kpi-label">偏殘差重心靶心 (X,Y)</div>
              <div id="brushCardCentroid" class="kpi-val mono-num" style="color:#115E59;">(+0.0, +0.00)</div>
              <div id="brushCardCentroidSub" class="kpi-sub" style="color:#0F766E;">全區原點·拉力平衡</div>
            </div>
          </div>

          <div class="summary-banner">
            <div style="min-width:0;flex:1;">
              <span class="dot-ind" style="background:#0D9488;margin-right:5px;vertical-align:middle;"></span>
              <span style="font-weight:700;color:#334155;">重心靶心解讀：</span>
              <span id="brushCentroidFullNote" style="font-weight:700;color:#115E59;">全區原點 (0.0, 0.00)，左上高地價群與右下山麓高綠覆群雙向拉扯</span>
            </div>
          </div>
        </div>
      </section>

      <!-- DOCK RIGHT (Window B): 微觀交易實證檢視器 -->
      <section id="caseInspectorBox" class="panel-card panel-card-dark">
        <div class="panel-head" style="margin-bottom:4px;">
          <div class="panel-title-wrap" style="display:flex;align-items:center;gap:7px;flex-wrap:wrap;">
            <span class="dot-ind" style="background:#FBBF24;"></span>
            <h2 class="panel-title">微觀交易實證檢視器</h2>
            <span id="inspIdBadge" class="status-badge-sm mono-num" style="background:#5D6D7E;">#287 · 低基底溢價區</span>
          </div>
          <div class="panel-head-ctrls">
            <button id="btnUnlockPoint" type="button" class="unlock-btn hidden">🔓 解除鎖定 (Esc)</button>
            <button type="button" data-maximize-top="caseInspectorBox" class="maximize-top-btn win-ctrl-btn-dark" title="放大或還原此檢視器"><span>⤢ 放大</span></button>
            <button type="button" data-collapse-target="inspectorBody" class="collapse-section-btn win-ctrl-btn-dark"><span>− 摺疊</span></button>
          </div>
        </div>

        <div id="inspectorBody" class="dock-body">
          <div class="target-strip-dark">
            <div style="display:flex;align-items:center;gap:6px;min-width:0;flex:1;">
              <span style="font-size:11px;font-weight:700;color:#94A3B8;flex-shrink:0;">標的：</span>
              <span id="inspRoadTitle" style="font-size:12px;font-weight:700;color:#FFFFFF;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">臥龍街 · 華廈(10層以下)（屋齡 48 年 · 33.0 坪）</span>
            </div>
            <span id="inspLockStatus" style="font-size:10.5px;font-weight:600;color:#CBD5E1;background:rgba(255,255,255,0.1);padding:2px 7px;border-radius:5px;flex-shrink:0;">
              滑鼠指向預覽（點擊鎖定）
            </span>
          </div>

          <div class="kpi-grid mono-num">
            <div class="kpi-card dark">
              <div class="kpi-label">原始成交單價</div>
              <div id="inspPrice" class="kpi-val" style="color:#FCD34D;">73.8 萬/坪</div>
              <div class="kpi-sub">實價登錄成交價</div>
            </div>

            <div class="kpi-card dark">
              <div class="kpi-label">MGWR 地段溢價</div>
              <div id="inspB0" class="kpi-val" style="color:#7DD3FC;">-28.5%</div>
              <div id="inspB0Wan" class="kpi-sub" style="color:#CBD5E1;">每坪價差 -29.5 萬</div>
            </div>

            <div class="kpi-card dark">
              <div id="inspAdjLabel" class="kpi-label">扣除地段後單價</div>
              <div id="inspAdjPrice" class="kpi-val" style="color:#6EE7B7;">103.3 萬/坪</div>
              <div class="kpi-sub">原始價 − 地段溢價</div>
            </div>

            <div class="kpi-card dark">
              <div class="kpi-label">300m 綠覆率</div>
              <div id="inspGcrRes" class="kpi-val" style="color:#5EEAD4;">54.2%</div>
              <div id="inspResBadge" class="kpi-sub" style="color:#7DD3FC;">殘差 (+28.2,-0.36)</div>
            </div>
          </div>

          <div class="summary-banner dark">
            <div style="min-width:0;flex:1;">
              <span class="dot-ind" style="background:#FBBF24;margin-right:5px;vertical-align:middle;"></span>
              <span style="font-weight:700;color:#CBD5E1;">單筆拆解：</span>
              <span id="inspDecompSummary" style="font-weight:700;color:#FDE68A;">原始 73.8 萬/坪 − 地段折價 -29.5 萬 (-28.5%) ＝ 扣除後基準 103.3 萬/坪</span>
            </div>
            <span id="inspQuadTag" class="mono-num" style="font-size:10.5px;font-weight:700;background:rgba(255,255,255,0.12);color:#7DD3FC;padding:2px 7px;border-radius:5px;flex-shrink:0;">散佈圖右下象限點位</span>
          </div>
        </div>
      </section>

    </div>
  </main>

  <script>
    const PAYLOAD = {"rings":[[[304592,2770831],[304652,2770829],[304700,2770836],[304789,2770849],[304856,2770859],[304877,2770862],[304900,2770864],[304983,2770877],[304989,2770878],[305028,2770884],[305083,2770892],[305129,2770899],[305148,2770900],[305166,2770898],[305169,2770897],[305220,2770890],[305238,2770888],[305275,2770885],[305283,2770884],[305313,2770879],[305335,2770875],[305380,2770870],[305385,2770870],[305390,2770869],[305402,2770867],[305432,2770863],[305514,2770852],[305553,2770848],[305612,2770840],[305679,2770833],[305738,2770826],[305744,2770825],[305746,2770825],[305794,2770818],[305799,2770817],[305801,2770817],[305845,2770814],[305870,2770813],[305873,2770813],[305880,2770813],[305891,2770812],[305904,2770812],[305906,2770813],[305921,2770813],[305973,2770822],[306015,2770834],[306031,2770838],[306054,2770846],[306054,2770847],[306058,2770847],[306117,2770861],[306196,2770879],[306243,2770893],[306274,2770901],[306275,2770895],[306275,2770874],[306275,2770874],[306273,2770850],[306273,2770820],[306272,2770785],[306272,2770738],[306269,2770651],[306269,2770609],[306269,2770581],[306269,2770556],[306269,2770517],[306268,2770492],[306267,2770474],[306267,2770467],[306266,2770448],[306266,2770392],[306265,2770361],[306264,2770260],[306263,2770206],[306263,2770160],[306263,2770105],[306262,2770069],[306262,2770068],[306261,2770049],[306260,2769980],[306260,2769970],[306258,2769913],[306258,2769886],[306258,2769839],[306257,2769794],[306257,2769777],[306257,2769774],[306257,2769769],[306255,2769702],[306255,2769686],[306255,2769681],[306255,2769677],[306255,2769637],[306254,2769625],[306254,2769571],[306254,2769559],[306254,2769554],[306254,2769543],[306254,2769491],[306252,2769445],[306251,2769364],[306252,2769305],[306252,2769297],[306251,2769248],[306252,2769206],[306251,2769167],[306249,2769159],[306248,2769152],[306248,2769148],[306248,2769146],[306240,2769131],[306237,2769124],[306219,2769086],[306211,2769073],[306197,2769044],[306173,2769006],[306171,2769003],[306152,2768977],[306132,2768955],[306113,2768936],[306110,2768933],[306105,2768928],[306105,2768928],[306085,2768912],[306054,2768880],[306009,2768834],[305988,2768812],[305935,2768758],[305904,2768727],[305885,2768706],[305881,2768702],[305845,2768666],[305805,2768627],[305771,2768593],[305774,2768590],[305776,2768586],[305805,2768547],[305847,2768509],[305867,2768494],[305880,2768480],[305900,2768463],[305923,2768439],[305947,2768414],[305975,2768384],[305982,2768377],[305986,2768374],[306011,2768348],[306033,2768325],[306069,2768289],[306105,2768254],[306155,2768203],[306175,2768182],[306177,2768180],[306187,2768169],[306226,2768130],[306273,2768082],[306302,2768053],[306325,2768028],[306336,2768018],[306340,2768014],[306363,2767993],[306387,2767968],[306413,2767938],[306414,2767936],[306419,2767931],[306451,2767897],[306484,2767861],[306515,2767829],[306533,2767807],[306547,2767775],[306561,2767730],[306573,2767701],[306587,2767678],[306608,2767652],[306642,2767611],[306671,2767587],[306706,2767554],[306727,2767527],[306747,2767498],[306761,2767472],[306780,2767437],[306792,2767417],[306810,2767403],[306831,2767391],[306855,2767377],[306865,2767357],[306872,2767318],[306872,2767273],[306870,2767242],[306869,2767230],[306868,2767215],[306869,2767204],[306873,2767182],[306874,2767175],[306885,2767151],[306891,2767143],[306902,2767131],[306929,2767103],[306953,2767084],[306982,2767057],[307003,2767044],[307030,2767022],[307056,2767004],[307062,2766991],[307069,2766968],[307088,2766914],[307098,2766879],[307112,2766841],[307121,2766808],[307124,2766797],[307119,2766795],[307117,2766795],[307110,2766793],[307078,2766780],[307057,2766773],[307047,2766768],[307018,2766761],[306996,2766757],[306979,2766756],[306955,2766756],[306937,2766761],[306921,2766765],[306891,2766772],[306869,2766775],[306854,2766778],[306835,2766784],[306823,2766790],[306815,2766798],[306801,2766815],[306783,2766837],[306779,2766846],[306770,2766861],[306756,2766882],[306748,2766892],[306735,2766903],[306708,2766923],[306679,2766948],[306675,2766956],[306649,2766986],[306631,2767013],[306624,2767020],[306606,2767028],[306589,2767032],[306574,2767032],[306563,2767033],[306555,2767035],[306544,2767043],[306529,2767059],[306521,2767071],[306509,2767089],[306489,2767118],[306479,2767131],[306470,2767140],[306450,2767157],[306450,2767157],[306433,2767169],[306430,2767172],[306422,2767177],[306412,2767184],[306386,2767204],[306374,2767214],[306360,2767232],[306343,2767252],[306343,2767252],[306341,2767249],[306334,2767242],[306326,2767237],[306323,2767236],[306308,2767226],[306302,2767226],[306265,2767226],[306229,2767225],[306228,2767225],[306223,2767225],[306171,2767223],[306160,2767209],[306139,2767195],[306119,2767185],[306115,2767184],[306103,2767181],[306099,2767180],[306086,2767177],[306084,2767177],[306064,2767176],[306048,2767175],[306045,2767172],[306043,2767171],[306043,2767171],[306040,2767161],[306030,2767143],[306022,2767131],[306007,2767107],[306005,2767103],[306000,2767092],[305995,2767077],[305987,2767054],[305984,2767048],[305977,2767034],[305965,2767015],[305959,2767009],[305943,2766997],[305926,2766982],[305915,2766972],[305905,2766962],[305890,2766944],[305882,2766931],[305869,2766913],[305863,2766908],[305845,2766895],[305824,2766885],[305799,2766876],[305776,2766872],[305774,2766872],[305771,2766873],[305764,2766874],[305760,2766876],[305750,2766883],[305736,2766894],[305726,2766903],[305709,2766923],[305690,2766950],[305668,2766961],[305640,2766976],[305619,2766980],[305589,2766982],[305565,2766984],[305534,2766984],[305510,2766982],[305475,2766980],[305462,2766979],[305441,2766979],[305404,2766970],[305356,2766948],[305325,2766933],[305313,2766927],[305311,2766926],[305301,2766918],[305280,2766903],[305275,2766900],[305269,2766896],[305247,2766879],[305224,2766862],[305209,2766850],[305177,2766828],[305160,2766822],[305122,2766811],[305070,2766795],[305037,2766786],[305030,2766784],[305028,2766784],[305007,2766777],[305003,2766772],[304991,2766763],[304981,2766757],[304971,2766757],[304962,2766758],[304955,2766762],[304925,2766778],[304910,2766792],[304905,2766801],[304883,2766829],[304882,2766829],[304871,2766838],[304861,2766835],[304841,2766830],[304798,2766817],[304768,2766809],[304723,2766795],[304682,2766788],[304673,2766787],[304660,2766786],[304657,2766786],[304639,2766786],[304638,2766786],[304605,2766789],[304561,2766797],[304514,2766809],[304424,2766837],[304411,2766841],[304413,2766839],[304417,2766832],[304417,2766829],[304414,2766827],[304410,2766829],[304392,2766830],[304378,2766832],[304366,2766831],[304353,2766832],[304338,2766831],[304321,2766829],[304308,2766825],[304299,2766819],[304295,2766821],[304295,2766822],[304288,2766833],[304279,2766861],[304278,2766864],[304267,2766893],[304261,2766922],[304257,2766948],[304235,2767029],[304224,2767082],[304220,2767101],[304218,2767106],[304214,2767117],[304209,2767129],[304207,2767133],[304192,2767163],[304180,2767188],[304160,2767232],[304129,2767290],[304110,2767321],[304085,2767353],[304050,2767394],[304001,2767445],[303959,2767488],[303926,2767523],[303889,2767563],[303847,2767609],[303835,2767621],[303834,2767621],[303818,2767635],[303808,2767646],[303764,2767693],[303763,2767694],[303758,2767700],[303720,2767741],[303679,2767783],[303657,2767806],[303627,2767835],[303579,2767885],[303548,2767919],[303514,2767954],[303502,2767966],[303477,2767992],[303437,2768034],[303414,2768059],[303413,2768060],[303411,2768062],[303374,2768102],[303350,2768128],[303339,2768140],[303301,2768177],[303275,2768201],[303262,2768214],[303259,2768216],[303253,2768222],[303249,2768226],[303216,2768259],[303168,2768303],[303149,2768322],[303117,2768353],[303078,2768389],[303050,2768416],[303025,2768439],[303012,2768452],[303003,2768458],[302994,2768472],[302965,2768512],[302896,2768618],[302816,2768740],[302816,2768740],[302802,2768763],[302732,2768870],[302730,2768873],[302726,2768878],[302711,2768899],[302653,2768985],[302649,2768996],[302648,2769003],[302651,2769012],[302665,2769089],[302669,2769110],[302676,2769149],[302677,2769153],[302683,2769187],[302717,2769374],[302731,2769448],[302731,2769449],[302733,2769459],[302734,2769461],[302738,2769477],[302758,2769516],[302820,2769633],[302901,2769791],[302905,2769798],[302905,2769799],[302907,2769801],[302907,2769801],[302909,2769803],[302917,2769805],[302923,2769806],[302935,2769806],[302946,2769800],[302973,2769785],[303086,2769725],[303131,2769701],[303201,2769663],[303208,2769663],[303208,2769663],[303218,2769661],[303254,2769656],[303255,2769656],[303279,2769652],[303451,2769626],[303480,2769623],[303486,2769622],[303522,2769617],[303733,2769610],[303755,2769610],[303755,2769611],[303756,2769616],[303758,2769737],[303762,2770041],[303763,2770107],[303763,2770112],[303764,2770133],[303765,2770230],[303768,2770458],[303770,2770567],[303770,2770572],[303770,2770578],[303773,2770770],[303775,2770919],[303805,2770910],[303848,2770898],[303886,2770889],[303953,2770872],[303958,2770871],[303972,2770868],[304001,2770862],[304044,2770853],[304073,2770848],[304125,2770843],[304139,2770843],[304148,2770842],[304173,2770841],[304238,2770838],[304298,2770836],[304387,2770834],[304463,2770832],[304541,2770832],[304562,2770831],[304564,2770831],[304592,2770831]]],"records":[[1,0,-4.94,0.0135,110.5,34.0,0.4,303862,2768805,0,"和平東路一段","住宅大樓(11層+)",50.0,11.6,-0.0302,-0.011,0.0955],[2,1,2.95,-0.0524,94.3,34.4,0.086,304319,2769569,0,"信義路三段","住宅大樓(11層+)",34.0,40.4,-0.0219,0.007,0.0205],[3,1,0.95,-0.2581,78.7,40.5,-0.161,304376,2769107,0,"建國南路二段１５１巷","住宅大樓(11層+)",40.0,35.6,-0.1997,-0.0939,-0.0385],[4,0,0.5,0.0985,118.2,37.1,0.494,303813,2768948,0,"和平東路一段","住宅大樓(11層+)",50.0,23.2,0.0186,0.0438,0.1181],[5,1,-7.32,-0.0988,94.2,28.7,-0.134,304335,2769716,0,"建國南路一段３４１巷","住宅大樓(11層+)",40.0,29.3,-0.0585,-0.0163,-0.0319],[6,1,-3.71,-0.0942,109.8,31.2,0.082,304384,2769629,0,"信義路三段","住宅大樓(11層+)",45.0,18.7,-0.0606,-0.0972,0.0196],[7,1,4.28,0.0383,98.2,36.7,-0.048,304428,2769403,0,"信義路三段１３４巷","華廈(10層以下)",2.0,37.3,0.1139,0.0477,-0.0115],[8,1,-8.12,-0.1164,93.7,27.6,-0.096,304311,2769728,0,"建國南路一段","住宅大樓(11層+)",40.0,27.8,-0.0888,-0.031,-0.0228],[9,2,9.08,-0.1796,81.1,47.4,-0.215,304323,2769219,0,"建國南路二段","住宅大樓(11層+)",40.0,37.7,-0.1035,-0.0315,-0.0513],[10,1,3.49,0.0992,111.4,38.0,0.088,304367,2769494,0,"建國南路二段２５巷","華廈(10層以下)",38.0,29.6,0.1218,0.1102,0.0211],[11,1,-7.39,0.0118,107.4,28.2,-0.114,304315,2769717,0,"建國南路一段","住宅大樓(11層+)",40.0,27.8,0.0398,0.0981,-0.0273],[12,1,-1.29,0.1358,129.3,31.2,0.081,304385,2769632,0,"信義路三段","住宅大樓(11層+)",45.0,15.1,0.1525,0.0232,0.0193],[13,0,0.5,0.1268,126.1,35.0,0.597,303734,2769486,0,"新生南路二段１６巷","華廈(10層以下)",46.0,13.2,0.0164,0.0091,0.1426],[14,0,-4.78,0.0657,110.0,34.0,0.405,303861,2768803,0,"和平東路一段","住宅大樓(11層+)",50.0,24.7,0.0244,0.0117,0.0967],[15,0,5.91,-0.1514,92.2,39.4,0.607,304066,2769623,0,"信義路三段９９巷","住宅大樓(11層+)",40.0,29.3,-0.2943,-0.2464,0.145],[16,1,-6.68,-0.0886,94.5,29.4,-0.047,304365,2769793,0,"建國南路一段３０７巷","住宅大樓(11層+)",41.0,31.7,-0.0768,-0.0145,-0.0111],[17,1,-3.0,-0.0527,119.3,31.7,0.089,304375,2769619,0,"信義路三段","住宅大樓(11層+)",45.0,13.4,-0.0324,-0.0697,0.0214],[18,1,-3.22,0.0289,124.7,31.7,0.09,304375,2769619,0,"信義路三段","住宅大樓(11層+)",45.0,19.0,0.0582,0.0266,0.0214],[19,1,2.72,0.0243,115.4,34.4,0.086,304320,2769570,0,"信義路三段","住宅大樓(11層+)",35.0,13.3,0.0427,-0.0402,0.0205],[20,0,-5.37,0.0745,99.6,35.0,0.176,303930,2768694,0,"溫州街１１巷","華廈(10層以下)",42.0,39.1,0.0934,0.0544,0.042],[21,1,-7.39,-0.1886,84.8,28.1,-0.119,304313,2769711,0,"建國南路二段","住宅大樓(11層+)",40.0,32.9,-0.1544,-0.0991,-0.0285],[22,1,4.34,-0.0618,87.8,43.7,0.085,304303,2768901,0,"建國南路二段","住宅大樓(11層+)",38.0,43.3,-0.0539,-0.0466,0.0203],[23,1,-3.0,-0.0144,123.9,31.7,0.09,304373,2769618,0,"信義路三段","住宅大樓(11層+)",45.0,13.4,0.0058,-0.0319,0.0215],[24,0,-4.7,0.1114,115.2,34.0,0.403,303862,2768805,0,"和平東路一段","住宅大樓(11層+)",50.0,25.3,0.0689,0.0626,0.0963],[25,1,2.65,0.0171,95.6,39.8,0.124,304311,2768813,0,"瑞安街２７６巷","華廈(10層以下)",38.0,39.7,0.042,0.0554,0.0295],[26,1,-9.11,-0.0552,97.8,26.8,-0.091,304315,2769760,1,"建國南路一段","住宅大樓(11層+)",40.0,29.7,-0.0239,0.0245,-0.0217],[27,2,9.52,-0.2322,77.4,47.5,-0.22,304322,2769238,0,"建國南路二段","住宅大樓(11層+)",40.0,37.7,-0.1582,-0.0796,-0.0525],[28,0,-4.63,0.1151,116.0,34.0,0.408,303861,2768805,0,"和平東路一段","住宅大樓(11層+)",50.0,25.3,0.0695,0.0655,0.0975],[29,1,-1.33,0.1131,128.3,31.2,0.083,304382,2769629,0,"信義路三段","住宅大樓(11層+)",45.0,11.7,0.1284,-0.0164,0.0198],[30,0,0.49,0.1248,120.0,37.1,0.495,303813,2768947,0,"和平東路一段","住宅大樓(11層+)",50.0,25.3,0.0461,0.0654,0.1183],[31,2,10.09,-0.1752,88.6,47.2,-0.204,304331,2769318,0,"建國南路二段７９巷","住宅大樓(11層+)",40.0,32.9,-0.1191,-0.0071,-0.0487],[32,2,10.09,-0.1752,88.6,47.2,-0.204,304330,2769316,0,"建國南路二段７９巷","住宅大樓(11層+)",40.0,32.9,-0.1191,-0.0066,-0.0487],[33,0,-1.68,-0.0882,94.7,36.3,0.173,303946,2768716,0,"新生南路三段","住宅大樓(11層+)",18.0,17.4,-0.0519,-0.041,0.0414],[34,0,-0.81,-0.0068,90.7,37.2,0.196,303947,2768744,0,"新生南路三段","住宅大樓(11層+)",18.0,45.1,0.035,-0.0118,0.0468],[35,2,9.31,-0.1065,91.4,47.3,-0.225,304327,2769255,0,"建國南路二段","住宅大樓(11層+)",40.0,32.7,-0.0339,0.067,-0.0537],[36,1,-3.6,0.0922,132.9,31.2,0.082,304383,2769631,0,"信義路三段","住宅大樓(11層+)",45.0,18.7,0.123,0.0936,0.0195],[37,1,-0.69,0.2637,150.9,31.7,0.09,304375,2769618,0,"信義路三段","住宅大樓(11層+)",45.0,11.7,0.2711,0.1415,0.0214],[38,0,-9.47,0.2667,143.0,29.0,0.602,303800,2768810,0,"和平東路一段","住宅大樓(11層+)",46.0,9.8,0.1738,0.0789,0.1439],[39,1,0.97,-0.0313,100.3,34.8,0.091,304402,2769510,0,"建國南路二段１１巷","華廈(10層以下)",38.0,26.4,-0.0178,-0.0221,0.0217],[40,0,-0.63,0.1104,103.4,37.0,0.194,303945,2768736,0,"新生南路三段","住宅大樓(11層+)",18.0,45.1,0.1446,0.1172,0.0464],[41,0,5.38,0.2882,135.5,44.9,0.614,303912,2768916,1,"和平東路一段１９９巷","華廈(10層以下)",45.0,20.7,0.1933,0.1327,0.1466],[42,0,5.08,0.1271,110.1,41.5,0.594,303754,2769407,0,"新生南路二段３０巷","華廈(10層以下)",43.0,60.8,0.0486,0.1062,0.1419],[43,1,-3.08,-0.0622,95.2,30.6,-0.027,304408,2769796,0,"建國南路一段３０７巷","華廈(10層以下)",41.0,31.8,-0.0275,-0.0177,-0.0065],[44,2,4.21,-0.1343,95.5,41.9,-0.222,304373,2769184,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,35.6,-0.0528,0.0853,-0.053],[45,1,0.38,0.1465,143.2,31.7,0.089,304376,2769619,0,"信義路三段","住宅大樓(11層+)",45.0,11.7,0.1637,0.06,0.0214],[46,2,9.4,-0.1583,94.2,46.7,-0.207,304331,2769184,0,"建國南路二段","住宅大樓(11層+)",40.0,32.9,-0.087,0.0558,-0.0495],[47,1,5.92,-0.0967,94.6,36.8,0.094,304310,2769536,0,"建國南路二段","住宅大樓(11層+)",42.0,44.0,-0.0577,-0.0314,0.0223],[48,0,1.5,0.0382,120.4,37.1,0.496,303814,2768948,0,"和平東路一段","住宅大樓(11層+)",50.0,19.6,-0.0324,0.0197,0.1185],[49,1,5.34,0.0565,105.1,43.7,0.086,304303,2768900,1,"建國南路二段","住宅大樓(11層+)",38.0,43.3,0.0758,0.1007,0.0206],[50,1,-6.3,-0.1334,96.4,28.7,-0.135,304337,2769715,0,"建國南路一段３４１巷","住宅大樓(11層+)",40.0,30.0,-0.0809,-0.0168,-0.0322],[51,1,0.42,0.1306,138.9,31.7,0.09,304374,2769618,0,"信義路三段","住宅大樓(11層+)",45.0,15.1,0.1487,0.0595,0.0214],[52,1,2.39,-0.1703,95.5,39.4,0.067,304098,2768730,1,"和平東路二段９０巷","住宅大樓(11層+)",35.0,12.6,-0.1118,-0.0777,0.0161],[53,0,1.69,0.1387,136.8,35.0,0.597,303734,2769484,0,"新生南路二段１６巷","華廈(10層以下)",46.0,13.2,0.0352,0.0559,0.1426],[54,0,6.46,0.2272,132.2,44.9,0.615,303912,2768914,0,"和平東路一段１９９巷","華廈(10層以下)",45.0,26.6,0.1452,0.0989,0.147],[55,1,-7.98,-0.1578,95.2,26.8,-0.091,304315,2769758,0,"建國南路一段","住宅大樓(11層+)",40.0,27.8,-0.119,-0.0427,-0.0218],[56,1,10.55,-0.115,85.3,46.2,-0.148,304334,2769059,0,"建國南路二段１５１巷","華廈(10層以下)",14.0,45.1,0.007,-0.0563,-0.0353],[57,1,3.22,0.1273,140.8,34.4,0.089,304333,2769566,0,"信義路三段","住宅大樓(11層+)",45.0,11.8,0.1467,0.0436,0.0212],[58,0,10.87,0.0798,130.0,39.4,0.606,304067,2769623,0,"信義路三段","住宅大樓(11層+)",42.0,32.3,-0.0242,0.0057,0.1448],[59,1,-8.36,-0.1208,97.4,26.6,-0.085,304316,2769774,0,"建國南路一段","住宅大樓(11層+)",40.0,29.7,-0.0798,-0.0126,-0.0203],[60,0,-8.68,-0.3446,79.9,33.3,0.22,303880,2768738,0,"溫州街５巷","華廈(10層以下)",45.0,23.6,-0.3164,-0.2425,0.0526],[61,1,-0.32,0.056,128.9,31.2,0.082,304383,2769631,0,"信義路三段","住宅大樓(11層+)",45.0,11.8,0.0832,-0.0399,0.0195],[62,0,6.54,0.1943,132.2,45.0,0.614,303911,2768915,0,"和平東路一段１９９巷","華廈(10層以下)",45.0,20.5,0.1071,0.075,0.1468],[63,1,0.16,-0.0805,100.0,36.7,-0.166,304423,2769240,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,32.7,-0.022,0.101,-0.0397],[64,1,-6.42,-0.0358,106.0,28.8,-0.124,304343,2769727,0,"信義路三段９９巷","住宅大樓(11層+)",40.0,29.1,0.0171,0.0681,-0.0296],[65,1,-6.7,-0.1854,93.3,27.9,-0.11,304312,2769717,0,"建國南路一段","住宅大樓(11層+)",40.0,27.8,-0.1443,-0.072,-0.0262],[66,1,-7.31,-0.1137,98.3,27.7,-0.103,304334,2769753,0,"信義路三段９９巷","住宅大樓(11層+)",40.0,30.0,-0.0703,0.0025,-0.0247],[67,1,-2.63,-0.2137,103.9,31.2,0.082,304384,2769630,0,"信義路三段","住宅大樓(11層+)",45.0,19.0,-0.1702,-0.1799,0.0195],[68,1,-6.19,-0.1483,95.5,28.7,-0.134,304336,2769715,1,"建國南路一段３４１巷","住宅大樓(11層+)",40.0,30.0,-0.0987,-0.0275,-0.032],[69,0,-0.01,-0.0468,100.8,36.8,0.184,303948,2768730,0,"新生南路三段","住宅大樓(11層+)",18.0,29.1,-0.0033,0.0198,0.044],[70,0,1.29,0.0263,121.0,37.1,0.496,303814,2768947,0,"和平東路一段","住宅大樓(11層+)",50.0,14.2,-0.0421,0.0088,0.1185],[71,0,-3.85,-0.2168,81.7,25.6,0.59,303679,2769581,0,"信義路二段","住宅大樓(11層+)",17.0,53.7,-0.2882,-0.2092,0.1409],[72,0,-3.78,-0.0838,102.9,34.0,0.401,303862,2768805,1,"和平東路一段","住宅大樓(11層+)",50.0,25.3,-0.1255,-0.1118,0.0958],[73,1,3.96,-0.0685,101.7,37.6,0.09,304361,2769504,0,"建國南路二段１１巷","華廈(10層以下)",38.0,29.3,-0.0413,-0.0453,0.0215],[74,1,4.89,-0.0674,97.5,36.7,-0.036,304429,2769414,0,"信義路三段１３４巷","華廈(10層以下)",2.0,30.6,0.011,-0.0233,-0.0087],[75,2,10.03,-0.204,88.4,47.7,-0.212,304322,2769205,0,"建國南路二段","住宅大樓(11層+)",40.0,32.7,-0.1288,-0.0268,-0.0506],[76,1,2.39,-0.1524,96.3,38.4,0.009,304215,2768714,0,"和平東路二段","住宅大樓(11層+)",41.0,21.7,-0.0923,-0.0751,0.002],[77,1,-6.23,-0.1599,93.6,29.4,-0.048,304364,2769797,0,"建國南路一段３０７巷","住宅大樓(11層+)",41.0,31.7,-0.1354,-0.0768,-0.0114],[78,0,-0.27,-0.0588,100.8,36.8,0.184,303948,2768730,0,"新生南路三段","住宅大樓(11層+)",18.0,29.1,-0.022,-0.0106,0.0439],[79,1,4.09,0.1815,98.6,42.3,0.112,304299,2768861,0,"建國南路二段","住宅大樓(11層+)",43.0,91.2,0.1963,0.057,0.0269],[80,1,-0.15,-0.0661,101.3,36.7,-0.167,304423,2769239,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,32.9,-0.0113,0.0935,-0.04],[81,0,-3.92,-0.0394,106.6,34.0,0.403,303862,2768803,0,"和平東路一段","住宅大樓(11層+)",50.0,25.8,-0.0777,-0.0772,0.0962],[82,0,4.07,-0.0309,107.7,30.9,0.746,303878,2769659,0,"新生南路一段１６５巷","華廈(10層以下)",28.0,30.6,-0.126,-0.086,0.1783],[83,2,1.68,-0.3752,75.0,39.8,-0.233,304391,2769186,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,32.9,-0.2951,-0.1718,-0.0557],[84,0,-8.32,0.3056,129.4,30.4,0.321,303859,2768699,0,"溫州街１１巷","華廈(10層以下)",42.0,50.2,0.2941,0.2253,0.0767],[85,1,-2.27,-0.0502,125.4,31.7,0.09,304376,2769617,0,"信義路三段","住宅大樓(11層+)",45.0,18.7,-0.0216,-0.0287,0.0215],[86,0,1.21,0.0976,131.6,35.0,0.597,303732,2769487,0,"新生南路二段１６巷","華廈(10層以下)",46.0,13.2,-0.0068,-0.0056,0.1425],[87,2,5.95,-0.1514,96.2,43.1,-0.225,304370,2769271,0,"建國南路二段７９巷","住宅大樓(11層+)",40.0,32.9,-0.08,0.0492,-0.0538],[88,1,2.36,0.0487,129.9,34.1,0.087,304327,2769573,0,"信義路三段","住宅大樓(11層+)",45.0,11.8,0.0704,-0.0644,0.0208],[89,1,2.28,-0.0903,106.9,38.4,0.01,304216,2768714,0,"和平東路二段","住宅大樓(11層+)",41.0,11.9,-0.0334,-0.0049,0.0024],[90,2,11.41,-0.1314,94.2,48.9,-0.214,304311,2769219,0,"建國南路二段","住宅大樓(11層+)",40.0,32.9,-0.055,0.042,-0.051],[91,2,9.19,-0.152,95.1,46.3,-0.228,304338,2769270,0,"建國南路二段","住宅大樓(11層+)",40.0,32.9,-0.076,0.0447,-0.0546],[92,1,-6.5,-0.1964,92.2,28.7,-0.135,304335,2769714,0,"建國南路一段３４１巷","住宅大樓(11層+)",40.0,29.3,-0.1526,-0.0938,-0.0322],[93,1,3.47,0.0283,124.0,34.4,0.086,304320,2769571,0,"信義路三段","住宅大樓(11層+)",35.0,14.5,0.0521,-0.0137,0.0205],[94,0,17.13,0.1884,123.5,53.8,0.592,303907,2769032,1,"新生南路二段","華廈(10層以下)",29.0,36.4,0.1151,0.09,0.1413],[95,0,-10.65,0.0075,120.9,29.0,0.602,303801,2768809,0,"和平東路一段","住宅大樓(11層+)",46.0,28.1,-0.0673,-0.0891,0.1438],[96,1,2.96,0.1166,138.7,34.4,0.089,304332,2769563,0,"信義路三段","住宅大樓(11層+)",45.0,15.1,0.1312,0.0323,0.0213],[97,0,10.71,0.1574,122.0,39.4,0.608,304065,2769624,0,"信義路三段","住宅大樓(11層+)",42.0,64.6,0.0631,0.0095,0.1451],[98,0,-2.37,-0.1167,92.4,33.8,0.138,303945,2768665,0,"新生南路三段","住宅大樓(11層+)",18.0,36.4,-0.0704,-0.0655,0.0331],[99,1,1.28,-0.1009,102.7,36.8,-0.076,304427,2769384,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,35.6,-0.0751,0.0298,-0.0181],[100,1,-2.23,-0.0733,122.7,31.7,0.09,304375,2769618,0,"信義路三段","住宅大樓(11層+)",45.0,18.7,-0.0456,-0.0501,0.0214],[101,1,-2.27,0.1144,150.1,31.7,0.089,304376,2769619,1,"信義路三段","住宅大樓(11層+)",45.0,15.6,0.1412,0.1232,0.0214],[102,1,-3.67,0.1189,121.5,30.0,-0.05,304367,2769824,0,"建國南路一段２９１巷","華廈(10層以下)",41.0,31.3,0.1702,0.1933,-0.0118],[103,0,-8.29,0.1994,134.7,29.0,0.599,303802,2768811,0,"和平東路一段","住宅大樓(11層+)",46.0,27.3,0.1117,0.0149,0.143],[104,1,-2.79,-0.1149,116.7,31.2,0.082,304383,2769631,0,"信義路三段","住宅大樓(11層+)",45.0,18.7,-0.0808,-0.0933,0.0195],[105,1,-2.34,-0.1751,112.0,31.7,0.09,304375,2769618,0,"信義路三段","住宅大樓(11層+)",45.0,15.6,-0.1464,-0.1695,0.0214],[106,2,9.33,-0.0307,103.9,47.4,-0.207,304326,2769186,0,"建國南路二段","住宅大樓(11層+)",40.0,36.6,0.0499,0.143,-0.0495],[107,0,1.25,0.0746,135.3,35.0,0.597,303733,2769486,0,"新生南路二段１６巷","華廈(10層以下)",46.0,13.9,-0.0326,-0.0664,0.1426],[108,1,4.86,-0.1978,91.0,36.7,-0.038,304427,2769415,0,"信義路三段１３４巷","華廈(10層以下)",2.0,28.5,-0.1216,-0.1815,-0.009],[109,1,-2.93,-0.0577,129.2,31.2,0.082,304383,2769630,0,"信義路三段","住宅大樓(11層+)",45.0,19.0,-0.0219,-0.0823,0.0197],[110,0,-0.77,-0.0529,112.4,36.3,0.173,303946,2768715,0,"新生南路三段","住宅大樓(11層+)",18.0,16.7,-0.0182,0.0053,0.0413],[111,0,1.29,0.1711,149.2,35.0,0.597,303733,2769487,0,"新生南路二段１６巷","華廈(10層以下)",46.0,13.9,0.063,0.0317,0.1426],[112,1,-0.02,0.1307,149.2,31.7,0.089,304376,2769620,0,"信義路三段","住宅大樓(11層+)",45.0,11.8,0.1432,-0.0175,0.0212],[113,1,-7.83,0.0227,118.4,27.6,-0.059,304334,2769797,0,"建國南路一段３０７巷","住宅大樓(11層+)",41.0,31.7,0.0488,0.0692,-0.0141],[114,1,-7.13,-0.0911,108.2,28.0,-0.096,304345,2769761,1,"信義路三段９９巷","住宅大樓(11層+)",40.0,29.3,-0.0632,-0.0318,-0.0229],[115,1,0.13,0.1933,161.7,31.7,0.09,304374,2769618,0,"信義路三段","住宅大樓(11層+)",45.0,9.6,0.2003,0.0412,0.0214],[116,0,-0.28,-0.1008,101.4,37.0,0.195,303943,2768735,0,"新生南路三段","住宅大樓(11層+)",18.0,27.9,-0.064,-0.0698,0.0465],[117,1,-0.09,-0.1753,98.1,36.7,-0.168,304423,2769239,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,32.7,-0.1266,-0.0337,-0.0401],[118,1,-2.45,0.0778,151.2,31.7,0.089,304375,2769618,0,"信義路三段","住宅大樓(11層+)",45.0,15.5,0.1073,0.0383,0.0214],[119,2,3.69,-0.1317,96.7,42.0,-0.199,304369,2769124,0,"建國南路二段","住宅大樓(11層+)",40.0,37.7,-0.0627,0.0159,-0.0476],[120,1,-6.72,-0.0237,114.2,28.7,-0.133,304335,2769716,1,"建國南路一段３４１巷","住宅大樓(11層+)",40.0,29.5,0.0233,0.0283,-0.0318],[121,1,-6.47,-0.0797,109.3,28.7,-0.134,304334,2769716,0,"建國南路一段３４１巷","住宅大樓(11層+)",40.0,29.3,-0.0391,-0.0187,-0.0319],[122,0,4.94,0.151,125.0,34.2,0.662,303978,2769661,1,"新生南路一段１６５巷","華廈(10層以下)",45.0,74.7,0.085,0.0055,0.1582],[123,0,-8.62,0.1048,136.5,29.0,0.6,303802,2768811,1,"和平東路一段","住宅大樓(11層+)",46.0,12.8,0.0145,-0.0764,0.1433],[124,1,-2.15,0.2464,178.3,31.7,0.09,304375,2769619,0,"信義路三段","住宅大樓(11層+)",45.0,18.9,0.2704,0.2325,0.0214],[125,1,-3.59,-0.1938,93.7,30.0,-0.049,304367,2769824,1,"建國南路一段２９１巷","華廈(10層以下)",41.0,31.8,-0.1462,-0.1562,-0.0118],[126,1,0.16,0.0892,144.3,31.7,0.09,304374,2769618,0,"信義路三段","住宅大樓(11層+)",45.0,11.8,0.0968,-0.0528,0.0214],[127,1,0.05,0.1666,155.2,31.7,0.09,304375,2769619,0,"信義路三段","住宅大樓(11層+)",45.0,11.8,0.177,0.0207,0.0214],[128,0,-5.88,-0.017,100.0,35.4,0.162,303943,2768693,0,"新生南路三段","住宅大樓(11層+)",38.0,46.8,-0.0168,-0.0447,0.0386],[129,1,2.29,0.0256,126.6,38.3,0.007,304211,2768710,0,"和平東路二段","住宅大樓(11層+)",41.0,12.5,0.0786,0.0882,0.0016],[130,0,1.29,0.1759,149.9,35.0,0.597,303734,2769486,1,"新生南路二段１６巷","華廈(10層以下)",46.0,13.9,0.0677,0.0362,0.1427],[131,1,-2.45,0.0163,116.8,30.6,-0.036,304396,2769801,0,"建國南路一段３０７巷","華廈(10層以下)",41.0,31.8,0.056,0.044,-0.0086],[132,1,-2.12,0.0728,125.3,30.4,0.067,304429,2769639,0,"信義路三段１１１巷","華廈(10層以下)",44.0,28.6,0.0871,-0.0131,0.016],[133,2,2.75,-0.1239,102.0,39.9,-0.201,304398,2769270,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,32.7,-0.0586,0.0186,-0.048],[134,2,0.84,-0.1554,99.3,38.4,-0.222,304407,2769219,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,32.9,-0.085,0.011,-0.053],[135,0,0.15,0.0285,108.2,37.0,0.194,303945,2768736,0,"新生南路三段","住宅大樓(11層+)",18.0,45.1,0.0647,0.0391,0.0464],[136,1,-7.94,-0.0037,119.9,26.8,-0.089,304312,2769759,0,"建國南路一段","住宅大樓(11層+)",40.0,27.8,0.0185,0.0648,-0.0212],[137,0,-4.78,-0.114,93.5,37.7,0.162,303989,2768745,0,"新生南路三段","住宅大樓(11層+)",40.0,38.0,-0.1095,-0.1326,0.0387],[138,0,-0.53,0.0632,129.3,36.8,0.183,303949,2768730,0,"新生南路三段","住宅大樓(11層+)",18.0,11.2,0.094,0.1281,0.0438],[139,1,-6.53,-0.1212,104.2,28.7,-0.134,304337,2769716,0,"建國南路一段３４１巷","住宅大樓(11層+)",40.0,30.0,-0.0785,-0.0605,-0.032],[140,0,3.65,0.0731,125.8,40.3,0.393,303933,2768823,0,"新生南路三段","住宅大樓(11層+)",18.0,20.2,0.0574,0.0749,0.094],[141,0,-4.67,-0.1048,94.8,37.7,0.158,303990,2768743,0,"新生南路三段","住宅大樓(11層+)",40.0,38.0,-0.1023,-0.1181,0.0378],[142,0,5.14,0.2049,145.6,31.6,0.733,303900,2769660,0,"新生南路一段１６５巷","華廈(10層以下)",28.0,29.9,0.1047,0.1144,0.175],[143,0,8.71,0.3677,163.5,37.5,0.653,303983,2769628,0,"信義路三段","住宅大樓(11層+)",38.0,44.6,0.2589,0.1912,0.1559],[144,1,0.13,0.1323,148.0,31.7,0.09,304374,2769618,0,"信義路三段","住宅大樓(11層+)",45.0,15.1,0.1427,0.0031,0.0214],[145,1,-6.39,-0.1615,101.1,28.7,-0.133,304335,2769716,0,"建國南路一段３４１巷","住宅大樓(11層+)",40.0,29.3,-0.123,-0.0979,-0.0317],[146,0,-7.93,0.1069,131.7,29.0,0.602,303800,2768811,1,"和平東路一段","住宅大樓(11層+)",46.0,27.3,0.0249,-0.1109,0.1437],[147,1,-8.31,-0.1225,106.2,26.6,-0.086,304315,2769773,0,"建國南路一段","住宅大樓(11層+)",40.0,28.0,-0.0812,-0.0379,-0.0206],[148,0,1.52,0.0615,129.8,37.1,0.498,303814,2768949,0,"和平東路一段","住宅大樓(11層+)",50.0,25.3,-0.0045,-0.0031,0.1188],[149,1,2.6,0.0241,128.2,38.4,0.009,304211,2768712,1,"和平東路二段","住宅大樓(11層+)",41.0,12.5,0.0879,0.0958,0.0021],[150,1,0.28,0.1801,161.1,31.7,0.089,304376,2769618,0,"信義路三段","住宅大樓(11層+)",45.0,9.6,0.201,0.0492,0.0214],[151,2,10.1,-0.0099,114.0,47.7,-0.211,304321,2769204,0,"建國南路二段","住宅大樓(11層+)",40.0,32.0,0.0787,0.1403,-0.0505],[152,2,12.02,-0.1531,100.0,49.5,-0.21,304308,2769198,0,"建國南路二段","住宅大樓(11層+)",40.0,32.7,-0.0682,0.0043,-0.0502],[153,2,3.08,-0.1819,97.9,39.9,-0.202,304397,2769271,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,32.7,-0.1073,-0.0247,-0.0482],[154,1,5.45,-0.0224,105.4,43.7,0.08,304307,2768909,0,"建國南路二段","住宅大樓(11層+)",38.0,43.2,-0.0013,-0.0176,0.0191],[155,1,5.17,-0.0079,110.9,36.7,-0.038,304429,2769412,0,"信義路三段１３４巷","華廈(10層以下)",3.0,30.6,0.0774,0.0202,-0.009],[156,1,-0.22,0.111,145.6,31.2,0.081,304384,2769632,1,"信義路三段","住宅大樓(11層+)",45.0,14.9,0.1399,0.0022,0.0194],[157,1,-8.33,-0.1133,106.2,26.6,-0.085,304315,2769774,0,"建國南路一段","住宅大樓(11層+)",40.0,29.7,-0.0709,-0.0297,-0.0203],[158,0,-1.76,0.2003,158.4,27.3,0.587,303673,2769537,0,"信義路二段２２８巷","華廈(10層以下)",47.0,13.4,0.1345,0.138,0.1403],[159,0,14.86,0.1612,122.5,53.6,0.59,303897,2769048,0,"新生南路二段","華廈(10層以下)",40.0,68.6,0.1142,0.0734,0.141],[160,0,6.42,-0.0046,108.4,43.5,0.547,303848,2768985,1,"青田街７巷","華廈(10層以下)",42.0,36.9,-0.07,-0.1558,0.1308],[161,2,7.55,-0.2133,97.2,45.2,-0.209,304344,2769185,0,"建國南路二段１２３巷","住宅大樓(11層+)",40.0,32.9,-0.1356,-0.0299,-0.05],[162,2,1.92,-0.1586,98.2,40.1,-0.192,304382,2769123,0,"建國南路二段１５１巷","住宅大樓(11層+)",40.0,41.6,-0.0823,0.0261,-0.0459],[163,1,-0.02,-0.2301,91.8,36.7,-0.157,304424,2769257,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,32.7,-0.1624,-0.1057,-0.0376],[164,1,-7.71,-0.13,105.0,27.3,-0.098,304325,2769749,0,"信義路三段９９巷","住宅大樓(11層+)",40.0,28.1,-0.0829,-0.0459,-0.0235],[165,2,4.35,-0.2132,96.0,41.9,-0.221,304370,2769184,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,35.6,-0.1332,-0.0239,-0.0527],[166,2,4.59,-0.2821,91.1,41.5,-0.215,304384,2769274,0,"建國南路二段７９巷","住宅大樓(11層+)",40.0,32.9,-0.2064,-0.1041,-0.0513],[167,1,-7.59,-0.1752,100.5,27.2,-0.09,304327,2769770,0,"建國南路一段３０７巷","住宅大樓(11層+)",40.0,30.0,-0.1366,-0.0816,-0.0216],[168,0,2.41,0.0171,110.2,37.1,0.496,303813,2768948,0,"和平東路一段","住宅大樓(11層+)",36.0,45.4,-0.0308,-0.0362,0.1184],[169,0,1.39,0.0166,130.2,37.1,0.496,303813,2768948,0,"和平東路一段","住宅大樓(11層+)",50.0,14.2,-0.0521,-0.0331,0.1184],[170,1,4.01,0.1245,102.6,42.3,0.113,304299,2768860,0,"建國南路二段","住宅大樓(11層+)",43.0,82.0,0.1512,-0.0101,0.027],[171,1,0.42,0.0608,140.0,31.7,0.09,304374,2769618,0,"信義路三段","住宅大樓(11層+)",45.0,15.1,0.0814,-0.0417,0.0214],[172,0,-0.45,-0.007,121.3,36.8,0.181,303950,2768729,0,"新生南路三段","住宅大樓(11層+)",18.0,11.2,0.0402,0.0475,0.0431],[173,2,6.9,-0.1845,97.2,44.8,-0.211,304349,2769167,0,"建國南路二段１２３巷","住宅大樓(11層+)",40.0,37.7,-0.1009,-0.0064,-0.0505],[174,2,11.47,-0.0182,112.1,48.9,-0.213,304313,2769218,0,"建國南路二段","住宅大樓(11層+)",40.0,32.1,0.0716,0.1287,-0.051],[175,1,-2.15,0.0832,151.9,31.7,0.09,304374,2769619,0,"信義路三段","住宅大樓(11層+)",45.0,18.9,0.1246,0.0846,0.0214],[176,0,-7.29,0.0284,100.2,21.4,0.184,306050,2769959,0,"延吉街","華廈(10層以下)",37.0,26.7,-0.0143,0.0159,0.0439],[177,0,-10.16,0.2823,117.2,24.3,0.244,306187,2769944,0,"仁愛路四段４０８巷","住宅大樓(11層+)",48.0,70.0,0.2278,0.0614,0.0583],[178,0,-11.44,0.2764,116.8,20.7,0.326,305981,2770111,1,"仁愛路四段","住宅大樓(11層+)",41.0,75.9,0.1955,0.1793,0.0779],[179,0,-1.84,-0.2619,82.7,26.6,0.426,306206,2770010,0,"仁愛路四段４０８巷","華廈(10層以下)",46.0,32.6,-0.3096,-0.173,0.1017],[180,1,-5.56,0.0903,96.8,25.4,0.087,306155,2770263,0,"光復南路２９０巷","住宅大樓(11層+)",48.0,79.2,0.067,-0.01,0.0208],[181,1,-5.41,0.1078,99.1,25.4,0.086,306154,2770263,0,"光復南路２９０巷","住宅大樓(11層+)",48.0,79.2,0.081,0.0134,0.0206],[182,0,-2.79,-0.1662,91.5,25.7,0.341,306210,2769983,0,"仁愛路四段４０８巷","華廈(10層以下)",46.0,32.6,-0.1984,-0.0631,0.0814],[183,1,-5.45,-0.053,88.8,20.7,-0.137,305995,2770234,0,"延吉街","華廈(10層以下)",28.0,38.7,-0.018,-0.0562,-0.0327],[184,0,-10.78,0.21,128.5,24.3,0.244,306187,2769944,0,"仁愛路四段４０８巷","住宅大樓(11層+)",48.0,30.6,0.148,0.0173,0.0582],[185,0,-3.01,0.4726,141.3,27.6,0.672,306185,2770108,0,"仁愛路四段","住宅大樓(11層+)",41.0,50.5,0.3021,0.2149,0.1605],[186,0,-2.85,0.4309,136.6,27.5,0.665,306182,2770108,0,"仁愛路四段","住宅大樓(11層+)",41.0,50.5,0.2573,0.1821,0.1588],[187,0,1.21,0.068,94.9,27.5,0.394,306239,2770006,0,"光復南路","住宅大樓(11層+)",16.0,49.7,0.0082,0.041,0.0941],[188,0,-7.03,0.2048,117.5,23.2,0.376,306053,2770102,0,"仁愛路四段","住宅大樓(11層+)",37.0,35.1,0.0943,0.0596,0.0899],[189,1,-2.97,0.2,105.8,22.6,-0.058,306205,2770398,1,"光復南路２４０巷","住宅大樓(11層+)",16.0,58.5,0.2052,0.0768,-0.0137],[190,1,2.37,0.0766,90.6,27.8,0.106,306221,2770269,0,"光復南路","華廈(10層以下)",11.0,58.0,0.0861,0.0063,0.0253],[191,0,-5.88,0.124,109.4,24.7,0.394,306139,2770037,0,"仁愛路四段","住宅大樓(11層+)",28.0,31.5,0.0162,-0.0324,0.0941],[192,1,-6.4,0.0841,112.3,19.8,0.101,305934,2770219,0,"仁愛路四段３４５巷","華廈(10層以下)",40.0,28.6,0.0643,0.1548,0.024],[193,1,-4.67,0.0098,94.5,25.4,0.087,306155,2770263,0,"光復南路２９０巷","住宅大樓(11層+)",48.0,79.2,0.0009,-0.0617,0.0208],[194,0,-1.53,0.1433,112.6,28.3,0.7,306213,2770112,0,"仁愛路四段","住宅大樓(11層+)",42.0,44.1,-0.0254,-0.0676,0.1671],[195,0,-4.74,0.0645,99.7,19.3,0.197,305868,2770217,0,"仁愛路四段３４５巷","華廈(10層以下)",5.0,47.6,0.0453,-0.032,0.0471],[196,1,-1.26,0.2333,119.1,23.6,-0.049,306222,2770387,0,"光復南路２４０巷","住宅大樓(11層+)",16.0,53.7,0.2457,0.1491,-0.0116],[197,0,-3.46,0.1552,86.8,25.7,0.469,306176,2770029,0,"仁愛路四段","住宅大樓(11層+)",28.0,103.7,0.0694,-0.0746,0.1119],[198,2,-4.65,-0.1688,77.1,20.1,-0.179,306011,2770286,0,"延吉街","華廈(10層以下)",34.0,60.4,-0.11,-0.0744,-0.0427],[199,0,2.03,0.1442,108.8,27.3,0.488,306212,2770031,1,"仁愛路四段","住宅大樓(11層+)",17.0,48.7,0.0772,0.1138,0.1167],[200,0,-3.44,0.1584,112.6,28.4,0.743,306229,2770125,0,"光復南路２９０巷","住宅大樓(11層+)",48.0,73.3,-0.0088,-0.0133,0.1775],[201,1,-2.42,-0.0629,97.3,24.0,0.115,306235,2769901,0,"光復南路","住宅大樓(11層+)",32.0,30.2,-0.0643,0.0267,0.0274],[202,0,0.75,0.0436,114.8,26.1,0.37,306209,2769992,0,"仁愛路四段４０８巷","華廈(10層以下)",46.0,22.1,0.0025,0.131,0.0885],[203,1,1.64,0.1112,106.8,25.3,-0.002,306195,2770332,0,"光復南路２６０巷","華廈(10層以下)",14.0,47.3,0.1466,0.1111,-0.0004],[204,0,0.34,0.1609,128.9,25.7,0.34,306209,2769981,0,"仁愛路四段４０８巷","華廈(10層以下)",46.0,22.2,0.1269,0.249,0.0812],[205,0,-10.24,0.1522,109.4,21.4,0.185,306006,2770032,0,"仁愛路四段","住宅大樓(11層+)",35.0,72.0,0.1227,-0.0215,0.0441],[206,1,-6.43,0.046,106.4,19.7,0.079,305939,2770221,0,"仁愛路四段３４５巷","華廈(10層以下)",40.0,32.0,0.0336,0.1198,0.0188],[207,0,-3.39,0.2042,118.4,26.5,0.501,306189,2770036,0,"仁愛路四段","住宅大樓(11層+)",28.0,43.9,0.0934,0.0301,0.1196],[208,0,2.1,0.1744,112.5,27.3,0.491,306210,2770032,0,"仁愛路四段","住宅大樓(11層+)",17.0,48.7,0.1049,0.1448,0.1174],[209,0,1.67,0.1346,126.2,26.7,0.419,306210,2770006,0,"仁愛路四段４０８巷","華廈(10層以下)",46.0,22.6,0.0796,0.22,0.1],[210,0,-4.75,0.054,97.1,21.5,0.228,306100,2769927,0,"光復南路４２０巷","華廈(10層以下)",12.0,50.4,0.0347,0.0576,0.0544],[211,0,-5.51,0.047,107.0,23.2,0.363,306054,2770124,0,"延吉街","住宅大樓(11層+)",37.0,37.2,-0.0544,-0.0494,0.0867],[212,0,-5.04,0.2762,122.9,23.7,0.395,306074,2770109,0,"仁愛路四段","住宅大樓(11層+)",37.0,56.7,0.1771,0.1203,0.0944],[213,0,-2.56,0.1831,118.8,26.4,0.57,306154,2770109,0,"仁愛路四段","住宅大樓(11層+)",36.0,44.9,0.0387,0.012,0.1361],[214,0,2.09,-0.0681,91.8,27.5,0.391,306238,2770005,0,"光復南路","住宅大樓(11層+)",17.0,40.8,-0.1196,-0.0437,0.0934],[215,0,-0.69,-0.0164,115.1,26.8,0.434,306209,2770012,0,"仁愛路四段４０８巷","華廈(10層以下)",46.0,27.3,-0.0558,0.1163,0.1038],[216,0,-2.5,-0.045,91.4,26.7,0.592,306163,2770104,0,"仁愛路四段","住宅大樓(11層+)",36.0,50.3,-0.1868,-0.238,0.1414],[217,0,0.46,-0.1733,82.9,26.3,0.181,306151,2770226,1,"光復南路２９４巷","華廈(10層以下)",37.0,41.9,-0.1969,-0.2075,0.0433],[218,0,-3.63,0.1278,118.4,25.4,0.434,306113,2770134,0,"仁愛路四段","住宅大樓(11層+)",36.0,34.9,0.0066,-0.0263,0.1038],[219,1,-4.67,0.1156,107.5,25.4,0.09,306154,2770261,0,"光復南路２９０巷","住宅大樓(11層+)",48.0,79.2,0.0929,0.0377,0.0214],[220,0,-0.92,-0.2652,88.8,26.8,0.43,306208,2770011,1,"仁愛路四段４０８巷","華廈(10層以下)",46.0,32.5,-0.3087,-0.1586,0.1027],[221,1,0.97,-0.0573,102.7,21.8,-0.075,306193,2770412,0,"忠孝東路四段","住宅大樓(11層+)",16.0,28.9,-0.0219,-0.025,-0.0179],[222,0,-7.27,0.218,121.7,22.1,0.362,306017,2770103,0,"仁愛路四段","住宅大樓(11層+)",41.0,50.6,0.1131,0.1353,0.0865],[223,0,-7.48,0.2519,128.0,25.0,0.441,306155,2770036,0,"仁愛路四段","住宅大樓(11層+)",41.0,59.8,0.1525,0.1159,0.1054],[224,1,-2.64,0.0119,101.6,24.0,0.091,306244,2769893,0,"光復南路","住宅大樓(11層+)",32.0,39.4,0.0136,0.0682,0.0217],[225,0,-4.04,0.3138,138.7,28.3,0.688,306237,2770106,0,"仁愛路四段","住宅大樓(11層+)",42.0,59.0,0.158,0.129,0.1642],[226,1,1.59,0.0239,77.8,28.2,0.123,306253,2770275,0,"光復南路","華廈(10層以下)",11.0,117.8,0.0662,-0.0759,0.0295],[227,0,-1.41,-0.1487,93.0,25.9,0.254,306239,2769951,0,"光復南路","住宅大樓(11層+)",38.0,23.9,-0.1919,-0.1243,0.0607],[228,0,-9.49,0.2885,126.5,24.3,0.249,306187,2769946,0,"仁愛路四段４０８巷","住宅大樓(11層+)",48.0,70.0,0.2396,0.0791,0.0594],[229,0,-5.74,0.0374,107.9,23.1,0.365,306055,2770125,0,"延吉街","住宅大樓(11層+)",37.0,37.1,-0.0739,-0.0728,0.0872],[230,1,-7.04,0.0059,105.9,23.2,0.009,306110,2770265,0,"光復南路２９０巷","住宅大樓(11層+)",48.0,56.6,-0.0037,-0.0239,0.0021],[231,0,-5.3,-0.0982,91.2,22.2,0.263,306123,2769947,0,"光復南路４２０巷","華廈(10層以下)",12.0,29.1,-0.129,-0.107,0.0629],[232,1,1.12,0.0509,102.0,21.8,-0.097,306232,2770445,0,"忠孝東路四段","住宅大樓(11層+)",16.0,55.2,0.0983,0.1037,-0.0233],[233,0,-0.81,0.0317,120.1,26.8,0.43,306209,2770011,0,"仁愛路四段４０８巷","華廈(10層以下)",46.0,32.5,-0.0146,0.1425,0.1028],[234,0,2.64,-0.0262,94.7,28.2,0.25,306211,2770232,0,"光復南路２９０巷","華廈(10層以下)",18.0,43.8,-0.0548,-0.0747,0.0597],[235,1,-4.86,0.2201,121.9,25.4,0.087,306153,2770262,0,"光復南路２９０巷","住宅大樓(11層+)",48.0,73.3,0.1993,0.1486,0.0207],[236,0,-4.02,0.0474,105.0,25.0,0.429,306102,2770111,0,"仁愛路四段","住宅大樓(11層+)",36.0,44.8,-0.0724,-0.1172,0.1025],[237,0,-3.37,0.1858,119.5,26.0,0.503,306137,2770107,1,"仁愛路四段","住宅大樓(11層+)",36.0,44.8,0.0552,0.0007,0.1202],[238,0,-0.92,-0.3512,81.5,26.8,0.435,306209,2770013,0,"仁愛路四段４０８巷","華廈(10層以下)",46.0,32.5,-0.396,-0.2449,0.1039],[239,1,-1.98,0.0595,99.9,23.4,-0.049,306215,2770388,0,"光復南路２４０巷","住宅大樓(11層+)",16.0,53.7,0.0733,-0.0529,-0.0116],[240,0,-4.05,0.1115,106.7,24.8,0.419,306096,2770122,0,"仁愛路四段","住宅大樓(11層+)",36.0,54.7,-0.0001,-0.0637,0.1001],[241,0,-5.47,-0.1191,91.0,23.0,0.203,306172,2769919,0,"光復南路４２０巷","華廈(10層以下)",32.0,30.2,-0.1525,-0.1308,0.0485],[242,1,-4.74,-0.238,76.7,20.7,-0.134,305996,2770233,0,"延吉街","華廈(10層以下)",28.0,45.6,-0.194,-0.2292,-0.0319],[243,0,-2.33,-0.1254,87.5,25.1,0.194,306238,2769929,0,"光復南路","住宅大樓(11層+)",42.0,43.4,-0.1511,-0.1288,0.0464],[244,0,-4.41,0.158,116.9,27.6,0.665,306185,2770106,0,"仁愛路四段","住宅大樓(11層+)",41.0,59.8,0.0075,-0.0223,0.1587],[245,1,-4.71,-0.2171,85.4,20.7,-0.133,305997,2770234,0,"延吉街","華廈(10層以下)",28.0,38.7,-0.1799,-0.1795,-0.0318],[246,1,-2.49,-0.1407,96.4,24.3,0.115,306244,2769901,0,"光復南路","住宅大樓(11層+)",33.0,29.7,-0.1531,-0.0521,0.0275],[247,1,0.83,-0.0227,101.4,26.3,0.052,306191,2770286,0,"光復南路","華廈(10層以下)",37.0,47.4,-0.0252,-0.0025,0.0125],[248,0,1.87,0.0233,113.9,27.9,0.493,306229,2770034,0,"仁愛路四段","住宅大樓(11層+)",17.0,24.1,-0.0576,0.0308,0.1178],[249,0,-2.55,-0.1607,99.2,24.7,0.145,306244,2769911,0,"光復南路","住宅大樓(11層+)",38.0,18.9,-0.185,-0.083,0.0347],[250,0,-0.69,-0.0175,104.7,26.4,0.301,306238,2769972,0,"光復南路","住宅大樓(11層+)",40.0,37.7,-0.071,0.0064,0.0719],[251,0,-4.6,0.1663,125.1,25.5,0.47,306166,2770037,0,"仁愛路四段","住宅大樓(11層+)",28.0,37.2,0.0511,0.0167,0.1123],[252,0,-5.36,0.0352,106.1,23.5,0.379,306065,2770126,0,"延吉街","住宅大樓(11層+)",37.0,50.9,-0.0733,-0.0826,0.0905],[253,1,0.45,-0.0897,107.7,21.3,-0.099,306204,2770434,0,"忠孝東路四段","住宅大樓(11層+)",16.0,21.8,-0.0517,-0.0403,-0.0237],[254,0,-3.55,0.0985,114.1,26.5,0.498,306189,2770035,0,"仁愛路四段","住宅大樓(11層+)",28.0,43.9,-0.0231,-0.0635,0.1191],[255,1,0.6,-0.1165,102.0,21.3,-0.097,306204,2770432,0,"忠孝東路四段","住宅大樓(11層+)",16.0,28.9,-0.0787,-0.0626,-0.0233],[256,1,0.68,-0.1474,102.0,21.4,-0.089,306195,2770422,0,"忠孝東路四段","住宅大樓(11層+)",16.0,21.8,-0.1134,-0.0878,-0.0212],[257,0,-3.81,0.0729,115.4,25.6,0.461,306122,2770102,0,"仁愛路四段","住宅大樓(11層+)",36.0,39.0,-0.0529,-0.071,0.1102],[258,0,-2.94,0.0714,111.7,26.6,0.586,306158,2770111,0,"仁愛路四段","住宅大樓(11層+)",36.0,44.8,-0.0769,-0.1069,0.14],[259,0,-2.25,-0.0945,100.2,26.5,0.361,306160,2770187,1,"光復南路３０８巷","華廈(10層以下)",35.0,49.9,-0.1509,-0.1037,0.0863],[260,0,-8.3,0.1244,107.4,21.3,0.19,306006,2770034,0,"仁愛路四段","住宅大樓(11層+)",35.0,64.3,0.0705,-0.0741,0.0453],[261,1,-6.42,-0.0858,95.6,19.7,-0.006,305954,2770233,1,"仁愛路四段３４５巷","華廈(10層以下)",40.0,41.8,-0.0853,0.0172,-0.0015],[262,0,-1.17,-0.1463,92.8,25.9,0.257,306241,2769952,0,"光復南路","住宅大樓(11層+)",38.0,37.8,-0.19,-0.1107,0.0614],[263,0,-1.14,-0.165,90.1,25.9,0.257,306240,2769952,0,"光復南路","住宅大樓(11層+)",38.0,40.3,-0.2081,-0.1327,0.0615],[264,0,-6.2,0.1665,120.7,19.6,0.203,305943,2770161,0,"仁愛路四段３４５巷","華廈(10層以下)",16.0,41.4,0.1369,0.021,0.0485],[265,0,-8.03,0.0184,105.7,23.0,0.316,306051,2770140,0,"延吉街","住宅大樓(11層+)",37.0,66.4,-0.0539,-0.0258,0.0754],[266,1,-4.91,-0.2359,86.0,20.7,-0.134,305997,2770234,0,"延吉街","華廈(10層以下)",28.0,31.2,-0.1971,-0.2049,-0.0319],[267,0,-5.28,0.1338,109.7,19.8,0.289,305894,2770165,0,"仁愛路四段３４５巷","華廈(10層以下)",3.0,53.7,0.0928,-0.0695,0.069],[268,1,-2.62,-0.0721,98.8,24.0,0.087,306245,2769891,0,"光復南路","住宅大樓(11層+)",33.0,39.4,-0.0739,0.0057,0.0207],[269,2,-3.47,-0.2491,90.0,21.9,-0.188,306033,2770245,0,"光復南路２９０巷","華廈(10層以下)",27.0,20.0,-0.2032,-0.1791,-0.0448],[270,0,-1.47,0.315,145.4,28.3,0.686,306232,2770109,1,"仁愛路四段","住宅大樓(11層+)",42.0,44.3,0.1488,0.1461,0.1639],[271,2,-4.9,-0.2502,76.4,19.8,-0.193,306013,2770291,0,"延吉街","華廈(10層以下)",34.0,61.3,-0.1835,-0.1318,-0.0461],[272,0,-4.96,0.0622,111.2,23.5,0.374,306064,2770128,1,"延吉街","住宅大樓(11層+)",37.0,50.9,-0.0377,-0.021,0.0893],[273,0,-4.25,0.0522,115.0,25.3,0.457,306161,2770036,0,"仁愛路四段","住宅大樓(11層+)",28.0,36.2,-0.0557,-0.0507,0.1091],[274,0,-4.62,-0.0419,99.1,23.5,0.27,306153,2769951,0,"光復南路４２０巷","華廈(10層以下)",31.0,44.0,-0.079,-0.0332,0.0645],[275,1,-5.11,-0.113,96.8,19.7,-0.128,305985,2770267,0,"延吉街","華廈(10層以下)",24.0,36.2,-0.0635,-0.049,-0.0305],[276,1,-2.36,-0.0167,105.9,24.0,0.094,306244,2769894,0,"光復南路","住宅大樓(11層+)",33.0,39.4,-0.0091,0.0822,0.0224],[277,0,-4.87,0.0384,112.7,21.6,0.233,306103,2769929,0,"光復南路４２０巷","華廈(10層以下)",12.0,30.7,0.014,0.0758,0.0558],[278,1,-0.85,0.1608,116.3,24.4,-0.044,306234,2770377,0,"光復南路２４０巷","住宅大樓(11層+)",16.0,58.5,0.1813,0.0321,-0.0106],[279,0,-0.68,-0.2849,93.1,26.7,0.421,306210,2770008,0,"仁愛路四段４０８巷","華廈(10層以下)",46.0,33.0,-0.3189,-0.1212,0.1006],[280,1,1.3,-0.002,116.3,21.8,-0.079,306192,2770414,0,"忠孝東路四段","住宅大樓(11層+)",16.0,28.9,0.0416,0.0155,-0.0189],[281,0,-4.57,0.5331,177.7,20.1,0.222,305871,2770164,0,"仁愛路四段３４５巷","華廈(10層以下)",3.0,38.3,0.5127,0.3835,0.053],[282,1,-1.5,0.0918,111.3,23.4,-0.048,306216,2770388,0,"光復南路２４０巷","住宅大樓(11層+)",16.0,53.7,0.1091,-0.0318,-0.0115],[283,0,2.04,-0.1492,91.7,27.5,0.398,306241,2770008,0,"光復南路","住宅大樓(11層+)",17.0,39.9,-0.1992,-0.0959,0.095],[284,0,-4.12,0.1711,126.7,27.6,0.668,306184,2770107,0,"仁愛路四段","住宅大樓(11層+)",41.0,59.8,0.0281,0.051,0.1595],[285,0,2.34,0.0115,105.8,27.6,0.477,306224,2770028,0,"仁愛路四段","住宅大樓(11層+)",17.0,44.0,-0.0548,0.034,0.114],[286,2,26.4,-0.4016,61.8,53.8,-1.615,306508,2767776,1,"和平東路三段４６４巷","住宅大樓(11層+)",44.0,63.1,-0.0437,-0.0885,-0.3858],[287,2,28.18,-0.3608,73.8,54.2,-1.407,306446,2767762,0,"臥龍街","華廈(10層以下)",48.0,33.0,-0.0331,0.1447,-0.3361],[288,2,22.69,-0.5519,60.9,50.2,-1.664,306507,2767815,0,"和平東路三段","住宅大樓(11層+)",51.0,31.7,-0.1982,-0.2164,-0.3975],[289,2,28.1,-0.3938,72.3,54.2,-1.406,306445,2767760,0,"臥龍街","華廈(10層以下)",49.0,30.2,-0.0679,0.1156,-0.3358],[290,2,28.21,-0.368,74.1,54.4,-1.405,306444,2767760,0,"臥龍街","華廈(10層以下)",49.0,30.2,-0.0413,0.1399,-0.3355],[291,2,28.45,-0.3433,75.0,54.4,-1.405,306445,2767761,0,"臥龍街","華廈(10層以下)",49.0,34.9,-0.0197,0.1566,-0.3357],[292,2,27.82,-0.4285,53.6,51.8,-1.335,306237,2767840,0,"富陽街１６３巷","無電梯公寓",37.0,31.5,-0.1724,0.0121,-0.3189],[293,2,30.69,-0.5076,60.1,59.9,-1.631,306528,2767714,1,"臥龍街","住宅大樓(11層+)",47.0,38.8,-0.1406,-0.1524,-0.3896],[294,2,21.24,-0.4035,67.4,48.4,-1.713,306476,2767820,0,"和平東路三段","住宅大樓(11層+)",51.0,42.0,-0.0337,-0.0849,-0.4091],[295,2,24.88,-0.5532,63.8,52.3,-1.149,306390,2767788,0,"臥龍街","住宅大樓(11層+)",44.0,19.5,-0.3156,-0.0812,-0.2744],[296,2,34.01,-0.0185,103.7,53.8,-1.617,306508,2767777,0,"和平東路一段５０巷","華廈(10層以下)",46.0,12.0,0.3731,0.0713,-0.3863],[297,2,26.67,-0.3066,74.6,51.3,-1.232,306350,2767810,0,"臥龍街","住宅大樓(11層+)",44.0,20.9,-0.0646,-0.0027,-0.2942],[298,2,26.24,-0.4734,62.7,53.8,-1.615,306506,2767777,0,"和平東路三段４６４巷","住宅大樓(11層+)",44.0,44.3,-0.1227,-0.1049,-0.3858],[299,2,22.6,-0.2509,80.3,50.2,-1.665,306507,2767817,0,"和平東路三段","住宅大樓(11層+)",51.0,35.8,0.108,0.0657,-0.3978],[300,2,25.04,-0.1295,89.6,50.2,-1.663,306509,2767815,1,"和平東路三段","住宅大樓(11層+)",51.0,21.2,0.205,0.0776,-0.3973],[301,2,31.13,-0.1559,82.0,59.9,-1.631,306528,2767714,0,"臥龍街","住宅大樓(11層+)",47.0,51.1,0.2072,0.1771,-0.3896],[302,2,34.0,0.0363,109.9,53.8,-1.616,306507,2767777,0,"和平東路一段５０巷","華廈(10層以下)",46.0,11.4,0.4275,0.1274,-0.386],[303,2,28.34,-0.4706,65.7,54.4,-1.405,306444,2767759,0,"臥龍街","華廈(10層以下)",49.0,34.9,-0.1442,0.0252,-0.3356],[304,2,28.25,-0.3956,69.6,54.2,-1.405,306445,2767759,0,"臥龍街","華廈(10層以下)",49.0,39.1,-0.0682,0.0871,-0.3357],[305,2,28.5,-0.3119,77.0,54.4,-1.401,306443,2767758,0,"臥龍街","華廈(10層以下)",49.0,36.4,0.0101,0.1837,-0.3346],[306,2,22.6,-0.4872,63.3,50.2,-1.664,306508,2767816,0,"和平東路三段","住宅大樓(11層+)",51.0,36.3,-0.1283,-0.1729,-0.3975],[307,2,28.3,-0.4016,70.3,54.4,-1.404,306444,2767759,0,"臥龍街","華廈(10層以下)",49.0,34.8,-0.0745,0.093,-0.3355],[308,2,26.01,-0.2677,78.8,53.8,-1.614,306506,2767776,1,"和平東路三段４６４巷","住宅大樓(11層+)",44.0,37.3,0.0845,0.1143,-0.3856],[309,2,28.1,-0.4906,64.8,54.2,-1.405,306444,2767760,0,"臥龍街","華廈(10層以下)",49.0,33.0,-0.1631,0.0085,-0.3357],[310,2,27.39,-0.2611,79.9,52.3,-1.148,306391,2767787,0,"臥龍街","住宅大樓(11層+)",44.0,16.7,-0.0424,0.0673,-0.2743],[311,2,28.32,-0.4637,65.2,54.2,-1.407,306446,2767761,0,"臥龍街","華廈(10層以下)",49.0,39.1,-0.1377,0.022,-0.3361],[312,2,28.38,-0.4709,65.8,54.4,-1.404,306444,2767759,0,"臥龍街","華廈(10層以下)",49.0,34.9,-0.1456,0.0262,-0.3355],[313,2,28.27,-0.4658,65.9,54.4,-1.402,306443,2767761,0,"臥龍街","華廈(10層以下)",49.0,34.8,-0.1383,0.0269,-0.335],[314,2,28.41,-0.4733,65.7,54.4,-1.406,306445,2767759,0,"臥龍街","華廈(10層以下)",49.0,34.9,-0.1487,0.0253,-0.3357],[315,2,31.8,-0.1639,68.7,56.5,-1.331,306186,2767825,0,"富陽街１６０巷","無電梯公寓",40.0,33.2,0.0941,0.2638,-0.318],[316,2,28.36,-0.436,67.1,54.2,-1.406,306445,2767762,1,"臥龍街","華廈(10層以下)",49.0,39.1,-0.1112,0.0504,-0.3358],[317,2,22.51,-0.1731,87.0,50.2,-1.664,306508,2767816,0,"和平東路三段","住宅大樓(11層+)",51.0,34.5,0.187,0.1442,-0.3974],[318,2,28.23,-0.4912,64.1,54.4,-1.405,306444,2767759,0,"臥龍街","華廈(10層以下)",49.0,34.8,-0.1622,0.0007,-0.3355],[319,2,30.74,-0.4568,64.0,59.9,-1.631,306528,2767714,0,"臥龍街","住宅大樓(11層+)",47.0,36.7,-0.0923,-0.0933,-0.3896],[320,2,30.96,-0.388,64.2,59.9,-1.631,306529,2767713,0,"臥龍街","住宅大樓(11層+)",47.0,52.2,-0.0199,-0.0648,-0.3896],[321,2,28.41,-0.4877,67.7,54.4,-1.405,306444,2767759,0,"臥龍街","華廈(10層以下)",49.0,25.9,-0.1687,0.0437,-0.3355],[322,2,28.28,-0.4396,66.7,54.2,-1.405,306444,2767762,0,"臥龍街","華廈(10層以下)",49.0,39.1,-0.1132,0.0438,-0.3356],[323,2,22.51,-0.4686,65.7,50.2,-1.663,306508,2767815,0,"和平東路三段","住宅大樓(11層+)",51.0,31.7,-0.1103,-0.1403,-0.3973],[324,2,20.97,0.1044,106.7,49.3,-1.702,306478,2767813,0,"和平東路三段","住宅大樓(11層+)",51.0,77.6,0.4433,0.3184,-0.4066],[325,2,27.11,-0.3192,78.2,52.3,-1.151,306388,2767788,0,"臥龍街","住宅大樓(11層+)",44.0,31.5,-0.0809,0.0818,-0.275],[326,2,26.86,-0.1965,82.1,52.3,-1.62,306491,2767787,0,"和平東路三段４６４巷","住宅大樓(11層+)",44.0,23.8,0.1414,0.0576,-0.387],[327,2,28.21,-0.5101,63.4,54.4,-1.405,306445,2767758,1,"臥龍街","華廈(10層以下)",49.0,33.0,-0.1815,-0.0125,-0.3357],[328,2,28.17,-0.5574,61.2,54.4,-1.405,306444,2767757,0,"臥龍街","華廈(10層以下)",49.0,30.2,-0.2296,-0.0512,-0.3357],[329,2,32.36,-0.0706,85.2,59.9,-1.631,306528,2767712,0,"臥龍街","住宅大樓(11層+)",47.0,75.3,0.3129,0.2123,-0.3897],[330,2,32.15,-0.1377,84.6,59.9,-1.631,306528,2767713,0,"臥龍街","住宅大樓(11層+)",47.0,61.2,0.2427,0.1823,-0.3896],[331,2,30.54,-0.6299,55.0,54.4,-1.303,306299,2767801,0,"臥龍街２７２巷","華廈(10層以下)",44.0,45.1,-0.3128,-0.0727,-0.3112],[332,2,32.2,-0.444,65.7,59.9,-1.631,306528,2767713,0,"臥龍街","住宅大樓(11層+)",47.0,50.6,-0.0712,-0.0885,-0.3896],[333,2,26.26,-0.3476,77.4,52.3,-1.152,306388,2767789,0,"臥龍街","住宅大樓(11層+)",44.0,38.1,-0.0959,0.0443,-0.2752],[334,2,26.3,-0.3111,82.6,52.3,-1.15,306389,2767787,0,"臥龍街","住宅大樓(11層+)",44.0,32.8,-0.0643,0.1138,-0.2746],[335,2,35.05,0.0095,113.6,53.8,-1.614,306508,2767776,0,"和平東路一段５０巷","華廈(10層以下)",46.0,12.2,0.4112,0.1169,-0.3856],[336,2,32.07,-0.1711,89.4,60.4,-1.634,306530,2767704,0,"臥龍街","住宅大樓(11層+)",47.0,38.8,0.209,0.2025,-0.3902],[337,2,33.99,-0.1982,85.3,59.9,-1.631,306528,2767713,0,"臥龍街","住宅大樓(11層+)",47.0,24.6,0.1603,0.0495,-0.3896],[338,2,31.77,-0.1645,90.9,60.4,-1.634,306531,2767703,0,"臥龍街","住宅大樓(11層+)",47.0,38.8,0.2101,0.1991,-0.3904],[339,2,37.13,-0.3121,76.9,61.7,-1.652,306583,2767660,0,"和平東路三段","華廈(10層以下)",40.0,20.8,0.0749,0.1385,-0.3946],[340,2,31.8,-0.1341,94.1,59.9,-1.631,306528,2767715,0,"臥龍街","住宅大樓(11層+)",47.0,42.0,0.2304,0.2345,-0.3896],[341,2,26.61,-0.3208,80.0,53.8,-1.617,306508,2767777,0,"和平東路三段４６４巷","住宅大樓(11層+)",44.0,37.3,0.0407,0.0667,-0.3861],[342,2,26.85,-0.3582,78.2,53.8,-1.617,306508,2767777,0,"和平東路三段４６４巷","住宅大樓(11層+)",44.0,36.3,-0.0034,0.042,-0.3862],[343,2,34.92,-0.0105,110.7,53.8,-1.614,306506,2767776,0,"和平東路一段５０巷","華廈(10層以下)",46.0,17.2,0.3841,0.0769,-0.3856],[344,2,31.74,-0.3291,70.3,59.9,-1.631,306528,2767713,0,"臥龍街","住宅大樓(11層+)",47.0,61.2,0.0484,-0.0236,-0.3896],[345,2,34.85,0.0839,125.1,53.8,-1.617,306507,2767778,0,"和平東路一段５０巷","華廈(10層以下)",46.0,10.7,0.4773,0.1911,-0.3862],[346,2,34.75,0.0137,115.4,53.8,-1.615,306509,2767776,0,"和平東路一段５０巷","華廈(10層以下)",46.0,12.0,0.4098,0.1115,-0.3857],[347,2,29.1,-0.2089,88.1,53.8,-1.615,306508,2767776,0,"和平東路三段４６４巷","住宅大樓(11層+)",44.0,23.8,0.1275,0.0589,-0.3857],[348,2,34.74,0.0017,114.3,53.8,-1.615,306506,2767777,1,"和平東路一段５０巷","華廈(10層以下)",46.0,11.4,0.3975,0.1016,-0.3857],[349,2,29.06,-0.2183,87.1,53.8,-1.614,306506,2767776,0,"和平東路三段４６４巷","住宅大樓(11層+)",44.0,23.8,0.1188,0.0476,-0.3855],[350,2,27.69,-0.1421,84.1,54.8,-1.608,306513,2767767,0,"和平東路三段４６４巷","住宅大樓(11層+)",44.0,65.3,0.2291,0.1557,-0.3842],[351,2,23.21,-0.1014,100.5,50.2,-1.665,306508,2767817,0,"和平東路三段","住宅大樓(11層+)",51.0,34.5,0.265,0.2252,-0.3978],[352,2,30.04,-0.2392,83.1,55.3,-1.61,306519,2767765,0,"和平東路三段４６４巷","住宅大樓(11層+)",44.0,26.5,0.1065,0.0025,-0.3847],[353,2,25.57,-0.2635,82.3,52.0,-1.216,306359,2767802,0,"臥龍街","住宅大樓(11層+)",54.0,58.4,-0.0035,-0.0126,-0.2904],[354,2,25.65,-0.1967,97.4,52.3,-1.219,306356,2767799,0,"臥龍街","住宅大樓(11層+)",54.0,36.2,0.0551,0.1678,-0.2911],[355,2,29.81,-0.3422,67.3,53.3,-1.331,306264,2767821,0,"富陽街１６３巷","無電梯公寓",37.0,26.9,-0.081,0.0933,-0.318],[356,2,31.89,-0.3202,79.3,60.2,-1.631,306522,2767702,0,"臥龍街","住宅大樓(11層+)",47.0,49.1,0.0484,0.0012,-0.3896],[357,2,25.62,-0.2716,86.3,52.0,-1.213,306360,2767802,0,"臥龍街","住宅大樓(11層+)",54.0,47.5,-0.0199,0.0384,-0.2898],[358,2,25.72,-0.356,83.3,52.3,-1.219,306355,2767799,0,"臥龍街","住宅大樓(11層+)",54.0,36.1,-0.106,0.0116,-0.2912],[359,2,28.01,-0.1491,98.0,52.3,-1.219,306355,2767799,0,"臥龍街","住宅大樓(11層+)",54.0,26.7,0.084,0.0998,-0.2912],[360,2,26.13,-0.0964,103.6,52.3,-1.218,306356,2767800,0,"臥龍街","住宅大樓(11層+)",54.0,48.2,0.1503,0.2215,-0.2909],[361,2,25.86,-0.2473,88.4,52.3,-1.218,306356,2767800,0,"臥龍街","住宅大樓(11層+)",54.0,47.5,0.0058,0.0646,-0.2909],[362,2,31.95,-0.0985,98.2,60.2,-1.632,306523,2767700,1,"臥龍街","住宅大樓(11層+)",47.0,51.1,0.2698,0.2189,-0.3897],[363,2,25.8,-0.3924,80.6,52.3,-1.217,306357,2767800,0,"臥龍街","住宅大樓(11層+)",54.0,36.1,-0.1446,-0.0226,-0.2908],[364,2,25.73,-0.3407,84.4,52.3,-1.218,306356,2767799,1,"臥龍街","住宅大樓(11層+)",54.0,36.7,-0.0909,0.0233,-0.2908],[365,2,31.63,-0.2253,89.3,59.9,-1.631,306526,2767713,1,"臥龍街","住宅大樓(11層+)",47.0,43.0,0.1421,0.1106,-0.3895],[366,2,31.85,-0.0081,110.4,60.4,-1.634,306530,2767704,0,"臥龍街","住宅大樓(11層+)",47.0,42.4,0.3644,0.3241,-0.3902],[367,2,34.15,-0.0569,103.0,60.4,-1.634,306530,2767704,0,"臥龍街","住宅大樓(11層+)",47.0,28.2,0.2955,0.1494,-0.3902],[368,2,31.71,-0.5397,67.2,60.4,-1.634,306531,2767705,0,"臥龍街","住宅大樓(11層+)",48.0,34.5,-0.1701,-0.2001,-0.3902],[369,2,25.69,-0.1768,94.1,52.0,-1.216,306359,2767804,0,"臥龍街","住宅大樓(11層+)",54.0,49.8,0.0753,0.1245,-0.2904],[370,2,30.3,-0.2511,88.7,55.3,-1.612,306520,2767766,0,"和平東路三段４６４巷","住宅大樓(11層+)",44.0,23.5,0.0848,-0.012,-0.385],[371,2,28.99,-0.3458,86.0,54.4,-1.405,306444,2767761,0,"臥龍街","華廈(10層以下)",49.0,30.2,-0.0169,0.1516,-0.3355],[372,2,34.84,0.0214,123.8,53.8,-1.616,306507,2767777,0,"和平東路一段５０巷","華廈(10層以下)",46.0,10.6,0.4125,0.1055,-0.3859],[373,2,25.91,-0.3409,88.1,52.3,-1.151,306389,2767788,0,"臥龍街","住宅大樓(11層+)",44.0,25.2,-0.1037,0.0966,-0.2749],[374,2,25.8,-0.393,85.6,52.3,-1.151,306388,2767787,0,"臥龍街","住宅大樓(11層+)",44.0,19.5,-0.1564,0.0752,-0.275],[375,2,34.79,0.0367,124.5,53.8,-1.617,306506,2767778,0,"和平東路一段５０巷","華廈(10層以下)",46.0,12.0,0.4303,0.1147,-0.3861],[376,2,26.03,-0.1539,106.5,52.3,-1.149,306389,2767788,0,"臥龍街","住宅大樓(11層+)",44.0,25.8,0.0803,0.2839,-0.2745],[377,2,32.45,-0.1151,117.3,53.8,-1.616,306508,2767777,0,"和平東路一段５０巷","華廈(10層以下)",46.0,11.3,0.2906,0.134,-0.386],[378,2,34.84,0.1834,145.6,53.8,-1.615,306508,2767776,0,"和平東路一段５０巷","華廈(10層以下)",46.0,10.6,0.5744,0.2673,-0.3858],[379,2,25.84,-0.3824,80.5,52.3,-1.151,306389,2767789,0,"臥龍街","住宅大樓(11層+)",44.0,34.6,-0.1379,-0.0052,-0.2749],[380,2,26.14,-0.0851,105.3,50.2,-1.663,306509,2767816,0,"和平東路三段","住宅大樓(11層+)",51.0,26.9,0.2642,0.0554,-0.3973],[381,2,23.58,-0.133,106.0,50.2,-1.665,306507,2767817,0,"和平東路三段","住宅大樓(11層+)",51.0,31.7,0.238,0.1505,-0.3978],[382,2,25.74,-0.1131,101.9,52.0,-1.215,306359,2767801,0,"臥龍街","住宅大樓(11層+)",54.0,47.5,0.1538,0.1704,-0.2902],[383,2,26.02,0.0114,128.0,52.3,-1.258,306332,2767803,0,"臥龍街","住宅大樓(11層+)",57.0,47.2,0.2716,0.1996,-0.3005],[384,2,25.55,-0.3055,86.5,52.3,-1.614,306491,2767784,0,"和平東路三段４６４巷","住宅大樓(11層+)",44.0,37.8,0.0651,0.0167,-0.3854],[385,2,25.98,-0.2159,101.8,52.3,-1.261,306331,2767804,0,"臥龍街","住宅大樓(11層+)",57.0,47.2,0.0459,-0.0273,-0.3011],[386,2,32.57,-0.4953,67.2,53.7,-1.339,306257,2767822,0,"富陽街１６３巷","華廈(10層以下)",37.0,25.4,-0.1852,-0.0457,-0.32],[387,2,33.98,-0.0069,112.0,59.9,-1.631,306527,2767713,0,"臥龍街","住宅大樓(11層+)",48.0,24.6,0.3524,0.1542,-0.3895],[388,2,26.05,-0.2052,103.3,52.3,-1.261,306331,2767806,0,"臥龍街","住宅大樓(11層+)",57.0,46.8,0.0547,-0.0119,-0.3012],[389,2,31.5,-0.2282,96.0,57.9,-1.32,306257,2767796,0,"富陽街","住宅大樓(11層+)",44.0,27.4,0.0669,0.2114,-0.3154],[390,2,32.18,-0.1352,95.4,58.3,-1.312,306263,2767790,0,"富陽街","住宅大樓(11層+)",44.0,50.6,0.1641,0.2374,-0.3135],[391,2,23.89,-0.1008,105.5,50.2,-1.663,306507,2767815,0,"和平東路三段","住宅大樓(11層+)",51.0,42.0,0.2679,0.1531,-0.3972],[392,2,27.95,-0.2396,89.5,51.3,-1.23,306351,2767809,0,"臥龍街","住宅大樓(11層+)",44.0,28.5,0.0137,0.0081,-0.2939],[393,2,32.32,-0.0376,110.6,54.9,-1.515,306482,2767754,0,"臥龍街","華廈(10層以下)",45.0,26.3,0.3109,0.1838,-0.3619],[394,2,25.66,-0.1978,104.9,52.3,-1.26,306331,2767805,0,"臥龍街","住宅大樓(11層+)",56.0,41.3,0.0703,0.0071,-0.301],[395,2,25.94,-0.1226,113.5,52.3,-1.262,306331,2767806,0,"臥龍街","住宅大樓(11層+)",56.0,43.0,0.1398,0.0856,-0.3014],[396,1,-0.33,0.0419,79.5,23.9,0.025,304344,2770680,0,"忠孝東路三段２１７巷","華廈(10層以下)",2.0,64.4,0.0651,-0.0181,0.0059],[397,1,-7.86,0.0347,93.7,20.0,0.016,304516,2770778,1,"市民大道三段","華廈(10層以下)",48.0,57.6,0.0388,0.0561,0.0039],[398,1,-1.42,0.0572,92.8,21.6,0.023,304509,2770703,0,"忠孝東路三段２１７巷","華廈(10層以下)",4.0,38.8,0.0652,0.036,0.0055],[399,1,-1.68,0.2115,109.1,21.6,0.023,304509,2770703,0,"忠孝東路三段２１７巷","華廈(10層以下)",4.0,34.8,0.224,0.1843,0.0054],[400,1,-1.23,-0.1421,82.3,22.4,0.008,304445,2770669,0,"忠孝東路三段２１７巷","華廈(10層以下)",2.0,15.3,-0.1308,-0.1226,0.0019],[401,1,-2.78,0.0636,92.8,20.6,0.03,304524,2770730,0,"忠孝東路三段２１７巷","華廈(10層以下)",5.0,38.8,0.0748,0.026,0.0071],[402,1,-6.42,-0.0566,87.4,18.0,-0.071,304669,2770785,0,"安東街４０巷","華廈(10層以下)",39.0,32.6,-0.0478,-0.0493,-0.0169],[403,1,-3.83,-0.2837,71.6,20.4,0.042,304546,2770722,0,"忠孝東路三段２１７巷","華廈(10層以下)",4.0,53.0,-0.2469,-0.2619,0.0099],[404,1,-2.08,0.0757,102.0,22.4,0.008,304444,2770669,0,"忠孝東路三段２１７巷","華廈(10層以下)",2.0,51.1,0.1203,0.1302,0.0019],[405,1,0.59,-0.1347,80.1,22.5,0.006,304470,2770673,0,"忠孝東路三段２１７巷","華廈(10層以下)",3.0,42.6,-0.1112,-0.1133,0.0014],[406,1,0.17,-0.0547,85.3,22.5,0.002,304430,2770647,1,"忠孝東路三段２１７巷","華廈(10層以下)",2.0,45.7,-0.0333,-0.0416,0.0005],[407,1,-2.69,-0.0919,84.7,22.8,0.013,304404,2770697,0,"忠孝東路三段２１７巷","華廈(10層以下)",2.0,56.7,-0.0498,-0.0607,0.0031],[408,1,0.23,-0.1131,84.8,22.3,0.013,304491,2770675,1,"忠孝東路三段２１７巷","華廈(10層以下)",3.0,37.4,-0.0991,-0.0988,0.0031],[409,1,0.78,0.0078,88.6,23.4,0.003,304398,2770641,0,"忠孝東路三段２１７巷","華廈(10層以下)",2.0,50.8,0.0311,0.0084,0.0008],[410,1,-5.6,-0.0825,92.0,18.0,-0.069,304666,2770784,1,"安東街４０巷","華廈(10層以下)",39.0,32.6,-0.071,-0.0527,-0.0164],[411,1,-2.15,0.2487,127.4,20.4,0.041,304546,2770722,0,"忠孝東路三段２１７巷","華廈(10層以下)",4.0,25.1,0.2594,0.2225,0.0099],[412,1,-7.56,-0.1149,98.8,20.0,0.016,304515,2770779,0,"市民大道三段","華廈(10層以下)",48.0,27.4,-0.1124,-0.0622,0.0038],[413,1,0.16,0.0009,94.7,22.3,0.013,304491,2770677,0,"忠孝東路三段２１７巷","華廈(10層以下)",3.0,37.4,0.0167,0.0121,0.0032],[414,1,-3.21,-0.2029,88.7,17.8,-0.06,304662,2770746,0,"忠孝東路三段","住宅大樓(11層+)",41.0,37.8,-0.1978,-0.0991,-0.0144],[415,1,-0.39,0.03,92.3,22.9,0.014,304380,2770698,0,"忠孝東路三段２１７巷","華廈(10層以下)",2.0,56.7,0.0566,0.0012,0.0034],[416,1,-3.87,0.0143,101.1,22.0,0.012,304433,2770738,0,"忠孝東路三段２１７巷","住宅大樓(11層+)",14.0,38.0,-0.0002,-0.0231,0.0028],[417,1,-5.5,-0.0849,94.2,18.4,-0.023,304637,2770784,1,"安東街４０巷","華廈(10層以下)",40.0,37.2,-0.0822,-0.0656,-0.0055],[418,1,-1.28,-0.125,88.5,21.8,0.012,304482,2770730,0,"忠孝東路三段２１７巷","華廈(10層以下)",5.0,34.8,-0.107,-0.1297,0.0028],[419,1,-0.01,0.12,100.7,23.7,0.021,304346,2770698,0,"忠孝東路三段２１７巷","華廈(10層以下)",2.0,57.3,0.1446,0.0834,0.0051],[420,1,-0.43,0.0194,91.2,23.1,0.016,304367,2770697,0,"忠孝東路三段２１７巷","華廈(10層以下)",2.0,56.7,0.046,-0.0132,0.0039],[421,1,-1.23,-0.0236,96.1,21.8,0.011,304482,2770731,0,"忠孝東路三段２１７巷","華廈(10層以下)",5.0,39.0,-0.0043,-0.0311,0.0027],[422,1,-7.12,-0.0448,106.0,20.0,0.016,304514,2770780,0,"市民大道三段","華廈(10層以下)",48.0,42.5,-0.0289,-0.0728,0.0037],[423,2,-7.4,-0.3389,65.1,17.3,-0.858,305796,2768148,1,"和平東路三段２２８巷","華廈(10層以下)",37.0,33.3,-0.1433,-0.0856,-0.205],[424,2,-10.72,-0.2939,77.7,15.2,-0.74,305850,2768307,0,"和平東路三段２１２巷","華廈(10層以下)",44.0,26.8,-0.1219,-0.0248,-0.1766],[425,2,-9.86,-0.0911,85.8,16.5,-0.692,305855,2768378,0,"嘉興街３２３巷","住宅大樓(11層+)",44.0,58.3,0.0418,-0.0057,-0.1654],[426,2,-9.12,0.0351,97.9,16.8,-0.672,305857,2768399,0,"嘉興街３２３巷","住宅大樓(11層+)",44.0,58.3,0.1595,0.126,-0.1606],[427,2,-12.58,-0.4365,60.0,13.5,-1.206,305938,2768228,0,"安居街８巷","華廈(10層以下)",36.0,50.0,-0.1425,-0.0728,-0.2881],[428,2,-9.31,-0.069,87.5,16.8,-0.676,305858,2768399,0,"嘉興街３２３巷","住宅大樓(11層+)",44.0,58.3,0.061,0.0156,-0.1616],[429,2,-9.05,-0.1243,83.7,16.8,-0.672,305857,2768399,1,"嘉興街３２３巷","住宅大樓(11層+)",44.0,58.3,-0.0018,-0.0307,-0.1606],[430,2,0.53,-0.1429,81.1,27.3,-0.833,305610,2768316,0,"樂業街","住宅大樓(11層+)",45.0,69.9,0.0436,0.0215,-0.1989],[431,2,0.12,-0.0221,90.6,27.2,-0.819,305614,2768312,0,"樂業街","住宅大樓(11層+)",45.0,69.9,0.167,0.1241,-0.1955],[432,2,0.53,-0.1429,81.1,27.3,-0.833,305610,2768316,0,"樂業街","住宅大樓(11層+)",45.0,69.9,0.0436,0.0216,-0.1989],[433,2,12.27,-0.3378,66.4,36.9,-1.071,305834,2767993,0,"臥龍街１９５巷","華廈(10層以下)",37.0,40.7,-0.0813,0.006,-0.2559],[434,2,-10.51,-0.1822,85.5,15.7,-0.7,305834,2768324,0,"嘉興街３２３巷","住宅大樓(11層+)",44.0,51.2,-0.0337,-0.0722,-0.1671],[435,2,4.53,-0.1356,86.3,27.5,-1.026,305634,2768427,0,"基隆路二段","住宅大樓(11層+)",38.0,36.6,0.0719,0.0688,-0.245],[436,2,-7.33,-0.1726,83.1,16.9,-0.853,305769,2768170,0,"樂業街","華廈(10層以下)",44.0,39.0,0.0227,0.0388,-0.2037],[437,2,-11.03,0.0071,91.5,16.4,-0.722,305784,2768225,0,"和平東路三段２１２巷","住宅大樓(11層+)",44.0,80.5,0.1665,-0.048,-0.1725],[438,2,4.08,-0.2929,81.4,27.9,-1.027,305624,2768417,0,"基隆路二段","住宅大樓(11層+)",38.0,14.7,-0.0936,-0.0368,-0.2454],[439,2,7.44,-0.3429,68.1,34.4,-1.073,305706,2768000,1,"安居街","住宅大樓(11層+)",38.0,38.3,-0.1234,-0.1316,-0.2564],[440,2,-9.42,-0.1759,83.9,15.3,-0.735,305846,2768305,0,"和平東路三段２１２巷","華廈(10層以下)",44.0,55.1,0.0039,0.0286,-0.1756],[441,2,-8.26,-0.1583,87.4,16.8,-0.672,305859,2768401,0,"和平東路三段２１２巷","住宅大樓(11層+)",44.0,68.6,-0.0279,-0.0828,-0.1606],[442,2,4.12,-0.0584,108.6,27.9,-1.03,305625,2768419,0,"基隆路二段","住宅大樓(11層+)",38.0,14.7,0.1387,0.2085,-0.246],[443,2,-11.38,0.0288,109.5,16.6,-0.73,305781,2768224,0,"和平東路三段２１２巷","住宅大樓(11層+)",49.0,56.6,0.1789,0.039,-0.1744],[444,2,-10.38,-0.036,98.6,15.5,-0.749,305872,2768343,0,"和平東路三段２１２巷","住宅大樓(11層+)",44.0,68.4,0.1148,0.0506,-0.1789],[445,2,-8.86,-0.167,91.2,16.5,-0.693,305855,2768377,0,"嘉興街３２３巷","住宅大樓(11層+)",44.0,58.3,-0.0374,-0.0579,-0.1655],[446,2,0.27,-0.0717,92.8,27.3,-0.833,305611,2768316,0,"樂業街","住宅大樓(11層+)",45.0,69.9,0.1061,0.0929,-0.1989],[447,2,0.27,-0.3303,72.2,24.6,-0.888,305842,2768077,0,"樂業街","華廈(10層以下)",38.0,40.2,-0.1277,-0.056,-0.2122],[448,2,-11.4,0.0935,116.7,16.7,-0.724,305776,2768231,0,"和平東路三段２１２巷","住宅大樓(11層+)",49.0,55.2,0.2466,0.0993,-0.1729],[449,2,-7.24,-0.2161,73.2,15.8,-0.868,305888,2768157,0,"安居街４６巷","華廈(10層以下)",37.0,67.2,0.0022,0.0502,-0.2074],[450,2,1.55,-0.4424,67.5,25.7,-0.898,305845,2768069,1,"安居街","華廈(10層以下)",38.0,32.8,-0.2287,-0.08,-0.2145],[451,2,0.68,-0.2706,80.9,24.8,-0.853,305870,2768073,0,"樂業街","華廈(10層以下)",38.0,31.0,-0.0693,0.0736,-0.2036],[452,0,-2.9,-0.4224,67.6,26.5,0.465,303509,2769096,0,"永康街７５巷","華廈(10層以下)",46.0,22.3,-0.528,-0.4942,0.1111],[453,0,1.32,0.2176,123.0,24.1,0.569,303438,2769067,0,"永康街","華廈(10層以下)",47.0,18.6,0.0957,0.0576,0.1358],[454,0,-1.02,0.259,129.0,26.2,0.465,303498,2769073,0,"永康街７５巷","華廈(10層以下)",45.0,10.9,0.1338,0.0422,0.1111],[455,0,-1.35,0.296,130.7,26.5,0.598,303596,2769019,1,"青田街６巷","華廈(10層以下)",47.0,15.5,0.1393,0.0288,0.1428],[456,0,-2.62,0.16,128.0,24.5,0.535,303458,2769067,0,"永康街","住宅大樓(11層+)",48.0,17.2,0.0305,0.1419,0.1278],[457,0,-2.67,0.0552,109.0,24.5,0.537,303457,2769067,0,"永康街","住宅大樓(11層+)",48.0,28.2,-0.0669,0.0364,0.1282],[458,0,-2.4,0.0033,103.9,24.5,0.537,303457,2769069,1,"永康街","住宅大樓(11層+)",48.0,29.8,-0.125,-0.0052,0.1283],[459,0,-2.71,-0.0352,99.5,24.5,0.533,303458,2769066,0,"永康街","住宅大樓(11層+)",48.0,28.1,-0.1554,-0.053,0.1272],[460,0,-1.38,0.3244,136.0,26.5,0.598,303596,2769018,0,"青田街６巷","華廈(10層以下)",47.0,12.8,0.1669,0.0542,0.1429],[461,0,-1.08,-0.1582,88.4,27.0,0.349,303621,2769234,0,"信義路二段１９８巷","華廈(10層以下)",43.0,22.1,-0.2386,-0.1439,0.0834],[462,0,2.5,0.2297,129.6,25.8,0.447,303484,2769030,1,"潮州街","華廈(10層以下)",44.0,10.0,0.1376,0.1306,0.1068],[463,0,0.17,-0.346,77.4,25.8,0.446,303484,2769031,0,"潮州街","華廈(10層以下)",44.0,15.9,-0.4219,-0.3017,0.1066],[464,0,0.25,-0.3036,80.9,25.8,0.453,303482,2769031,0,"潮州街","華廈(10層以下)",44.0,16.0,-0.3829,-0.26,0.1082],[465,0,-1.53,0.1979,118.5,23.1,0.557,303529,2769267,0,"金華街２４３巷","華廈(10層以下)",44.0,19.4,0.0449,0.0366,0.133],[466,0,-0.93,0.2812,131.8,26.2,0.462,303499,2769072,0,"永康街７５巷","華廈(10層以下)",45.0,12.0,0.1552,0.0692,0.1104],[467,0,-3.45,0.2893,125.1,26.5,0.599,303597,2769017,0,"青田街６巷","華廈(10層以下)",47.0,43.3,0.1555,0.1859,0.1431],[468,0,-1.76,0.0309,113.2,24.5,0.537,303457,2769068,0,"永康街","住宅大樓(11層+)",48.0,27.4,-0.0781,0.0373,0.1283],[469,0,0.17,-0.2998,75.8,27.0,0.348,303623,2769234,0,"信義路二段１９８巷","華廈(10層以下)",43.0,39.6,-0.3643,-0.2798,0.0832],[470,0,-1.57,0.0053,111.1,24.5,0.539,303456,2769067,0,"永康街","住宅大樓(11層+)",48.0,27.8,-0.1085,0.0183,0.1287],[471,0,-0.42,0.2248,130.6,23.5,0.488,303537,2769247,0,"金華街２４３巷","華廈(10層以下)",44.0,17.6,0.0996,0.1087,0.1166],[472,0,2.29,-0.0509,100.2,27.0,0.349,303622,2769233,0,"信義路二段１９８巷","華廈(10層以下)",43.0,13.3,-0.1383,-0.1104,0.0834],[473,0,0.99,0.3055,140.4,27.6,0.626,303618,2769031,0,"青田街２巷","華廈(10層以下)",46.0,15.0,0.1506,0.0707,0.1496],[474,0,-2.82,0.1175,127.0,25.8,0.463,303491,2769056,0,"永康街８５巷","華廈(10層以下)",45.0,15.4,0.0203,0.0692,0.1107],[475,0,0.06,0.3354,148.8,26.2,0.464,303498,2769072,0,"永康街７５巷","華廈(10層以下)",45.0,10.6,0.2202,0.1505,0.1109],[476,0,0.25,0.2804,139.5,26.2,0.46,303500,2769072,0,"永康街７５巷","華廈(10層以下)",45.0,14.4,0.1636,0.1062,0.1099],[477,0,-3.6,0.2956,131.8,23.9,0.624,303433,2769098,0,"麗水街１７巷","華廈(10層以下)",48.0,50.8,0.1618,0.1875,0.1491],[478,0,1.97,-0.0428,100.3,26.9,0.346,303618,2769226,1,"信義路二段１９８巷","華廈(10層以下)",43.0,14.1,-0.1268,-0.1079,0.0827],[479,0,-1.71,-0.1159,97.6,24.5,0.537,303456,2769066,0,"永康街","住宅大樓(11層+)",48.0,28.2,-0.2256,-0.1073,0.1284],[480,0,-1.87,0.0308,118.6,24.5,0.537,303458,2769069,0,"永康街","住宅大樓(11層+)",48.0,21.6,-0.0919,0.0267,0.1282],[481,0,0.84,0.157,111.7,26.9,0.502,303560,2769075,0,"永康街７５巷","華廈(10層以下)",43.0,36.4,0.0357,-0.0258,0.1198],[482,0,2.06,0.1963,130.0,27.0,0.349,303623,2769233,0,"信義路二段１９８巷","華廈(10層以下)",43.0,13.4,0.1015,0.1241,0.0833],[483,0,2.06,0.2308,134.6,27.0,0.349,303622,2769234,0,"信義路二段１９８巷","華廈(10層以下)",43.0,13.4,0.136,0.1586,0.0833],[484,0,-0.61,0.2694,137.0,26.5,0.599,303597,2769019,0,"青田街６巷","華廈(10層以下)",47.0,15.5,0.1175,0.0158,0.1431],[485,0,-1.06,0.3123,145.0,26.2,0.597,303588,2768986,0,"青田街６巷","華廈(10層以下)",47.0,12.8,0.1564,0.0583,0.1426],[486,0,-0.52,-0.0617,103.2,26.9,0.346,303619,2769225,0,"信義路二段１９８巷","華廈(10層以下)",43.0,25.9,-0.1356,-0.0369,0.0826],[487,0,-2.03,-0.1082,100.2,24.5,0.536,303457,2769068,0,"永康街","住宅大樓(11層+)",48.0,26.2,-0.2238,-0.1172,0.1281],[488,0,-1.66,0.0785,99.1,25.4,0.328,303570,2769201,0,"金華街","華廈(10層以下)",44.0,69.6,0.0205,0.0609,0.0784],[489,0,-1.8,0.1383,126.9,24.5,0.535,303458,2769068,0,"永康街","住宅大樓(11層+)",48.0,30.6,0.0194,0.1396,0.1279],[490,0,2.39,0.1561,105.5,26.2,0.472,303506,2769114,0,"永康街６１巷","華廈(10層以下)",6.0,45.5,0.0676,0.0425,0.1128],[491,0,-0.01,0.0223,101.4,27.0,0.35,303621,2769233,0,"信義路二段１９８巷","華廈(10層以下)",43.0,49.0,-0.0455,0.0127,0.0835],[492,0,2.41,0.0787,105.3,25.7,0.33,303603,2769210,0,"金華街","華廈(10層以下)",4.0,40.0,0.0243,-0.0855,0.0788],[493,0,0.85,-0.0576,86.7,26.3,0.586,303573,2768963,0,"青田街８巷","華廈(10層以下)",17.0,50.3,-0.1825,-0.215,0.14],[494,0,-1.14,0.2793,145.1,26.1,0.595,303584,2768978,0,"青田街６巷","華廈(10層以下)",47.0,16.9,0.1227,0.0187,0.1422],[495,0,-3.04,0.1641,113.3,24.8,0.553,303461,2769102,0,"永康街","華廈(10層以下)",48.0,69.0,0.0474,0.0586,0.1322],[496,0,-0.04,0.0415,113.4,27.0,0.349,303622,2769234,0,"信義路二段１９８巷","華廈(10層以下)",43.0,40.3,-0.0325,0.022,0.0834],[497,0,1.93,-0.2176,83.8,26.9,0.346,303619,2769226,0,"信義路二段１９８巷","華廈(10層以下)",43.0,30.1,-0.3066,-0.3425,0.0827],[498,0,2.04,0.2854,146.7,27.0,0.35,303621,2769233,0,"信義路二段１９８巷","華廈(10層以下)",43.0,17.2,0.1913,0.179,0.0836],[499,0,-0.24,0.2344,141.7,26.5,0.599,303597,2769019,0,"青田街６巷","華廈(10層以下)",47.0,15.9,0.0889,-0.079,0.1431],[500,0,0.19,0.1966,146.8,24.1,0.569,303439,2769067,0,"永康街","華廈(10層以下)",47.0,26.7,0.1007,0.1387,0.1358],[501,0,2.39,0.2125,141.2,24.1,0.568,303441,2769067,0,"永康街","華廈(10層以下)",47.0,18.6,0.1031,0.0319,0.1356],[502,0,-0.19,-0.0545,111.7,26.9,0.347,303619,2769227,0,"信義路二段１９８巷","華廈(10層以下)",44.0,25.8,-0.1231,-0.0536,0.083],[503,0,3.57,0.2834,157.8,25.8,0.45,303483,2769031,0,"潮州街","華廈(10層以下)",44.0,10.0,0.2029,0.1466,0.1076],[504,0,-2.91,0.172,136.6,26.4,0.558,303563,2768989,0,"青田街６巷","華廈(10層以下)",55.0,38.3,0.0459,0.0111,0.1333],[505,0,0.21,0.2946,153.9,26.2,0.468,303499,2769077,0,"永康街７５巷","華廈(10層以下)",45.0,12.2,0.1796,0.0551,0.1118],[506,0,-1.45,-0.0188,114.9,24.9,0.518,303466,2769067,1,"永康街８５巷","住宅大樓(11層+)",48.0,30.3,-0.1195,-0.0539,0.1238],[507,0,1.05,-0.0682,82.7,19.7,0.154,303182,2769587,0,"金山南路二段","住宅大樓(11層+)",28.0,51.2,-0.1075,-0.112,0.0368],[508,0,2.8,0.089,94.0,27.7,0.381,303021,2769636,0,"信義路二段８６巷","住宅大樓(11層+)",43.0,85.3,-0.0235,-0.0465,0.0909],[509,0,-2.92,-0.0601,97.5,22.2,0.249,303091,2769609,0,"金山南路二段１０巷","華廈(10層以下)",48.0,31.2,-0.128,-0.0843,0.0594],[510,0,3.84,0.0908,114.4,24.1,0.555,303063,2769703,0,"信義路二段","住宅大樓(11層+)",46.0,18.1,-0.0721,-0.1542,0.1325],[511,0,0.11,0.482,170.6,22.1,0.506,303101,2769675,0,"信義路二段","住宅大樓(11層+)",50.0,57.3,0.3414,0.1988,0.1209],[512,0,4.74,0.1846,119.6,27.8,0.319,302985,2769744,0,"信義路二段","住宅大樓(11層+)",50.0,68.0,0.0932,0.0633,0.0761],[513,0,0.86,0.0321,105.3,26.0,0.516,303042,2769673,0,"信義路二段４４巷","華廈(10層以下)",48.0,35.1,-0.1036,-0.108,0.1231],[514,0,-0.39,0.242,136.7,22.1,0.509,303100,2769677,0,"信義路二段","住宅大樓(11層+)",50.0,49.1,0.1085,-0.0428,0.1216],[515,0,-0.52,0.2215,140.0,22.1,0.505,303101,2769675,0,"信義路二段","住宅大樓(11層+)",50.0,38.8,0.086,-0.0446,0.1206],[516,0,-0.46,0.2566,137.9,22.1,0.507,303100,2769675,0,"信義路二段","住宅大樓(11層+)",50.0,49.7,0.1255,-0.0315,0.1212],[517,0,-0.59,0.2322,141.2,22.1,0.507,303102,2769676,1,"信義路二段","住宅大樓(11層+)",50.0,38.6,0.098,-0.0367,0.1211],[518,0,2.41,-0.0141,90.3,26.4,0.356,303020,2769725,0,"信義路二段","住宅大樓(11層+)",34.0,38.2,-0.1465,-0.1581,0.085],[519,0,6.58,0.101,116.0,27.8,0.319,302985,2769744,0,"信義路二段","住宅大樓(11層+)",46.0,15.0,-0.0042,-0.0309,0.0762],[520,0,0.86,0.019,102.2,26.0,0.517,303044,2769673,0,"信義路二段４４巷","華廈(10層以下)",48.0,38.8,-0.1151,-0.1295,0.1236],[521,0,1.63,0.0191,90.6,20.5,0.142,303175,2769557,0,"金山南路二段","住宅大樓(11層+)",28.0,51.3,-0.0191,-0.0097,0.0339],[522,0,1.19,0.2794,147.0,24.1,0.554,303062,2769703,0,"信義路二段","住宅大樓(11層+)",50.0,40.1,0.1326,0.0171,0.1323],[523,0,1.23,0.2957,147.0,24.1,0.553,303062,2769703,0,"信義路二段","住宅大樓(11層+)",50.0,43.9,0.1504,0.0283,0.132],[524,0,-1.18,0.2615,144.9,21.3,0.501,303110,2769678,0,"信義路二段","住宅大樓(11層+)",50.0,40.1,0.1275,-0.0075,0.1198],[525,0,1.2,0.2824,144.8,24.1,0.555,303063,2769703,0,"信義路二段","住宅大樓(11層+)",50.0,43.9,0.1375,0.0128,0.1325],[526,0,2.45,0.5343,176.0,22.1,0.506,303100,2769674,0,"信義路二段","住宅大樓(11層+)",50.0,43.7,0.3728,0.1599,0.1208],[527,0,0.18,0.5095,176.0,22.1,0.507,303101,2769675,1,"信義路二段","住宅大樓(11層+)",50.0,57.3,0.3668,0.229,0.121],[528,0,3.44,-0.0308,91.8,26.4,0.354,303020,2769726,0,"信義路二段","住宅大樓(11層+)",34.0,44.5,-0.1484,-0.1558,0.0846],[529,0,0.12,-0.0988,92.6,20.5,0.14,303173,2769562,0,"金山南路二段","住宅大樓(11層+)",28.0,51.3,-0.106,0.0032,0.0333],[530,0,2.73,-0.0807,86.0,21.3,0.154,303141,2769555,0,"金山南路二段","住宅大樓(11層+)",28.0,51.3,-0.1018,-0.0785,0.0367],[531,0,3.57,0.2731,155.9,26.0,0.515,303041,2769673,0,"信義路二段","住宅大樓(11層+)",50.0,38.4,0.1505,0.0959,0.123],[532,0,2.43,0.2694,157.3,24.1,0.55,303061,2769703,0,"信義路二段","住宅大樓(11層+)",50.0,39.0,0.1285,0.0467,0.1314],[533,0,2.48,0.2817,156.7,24.1,0.551,303061,2769702,0,"信義路二段","住宅大樓(11層+)",50.0,42.8,0.1416,0.0536,0.1316],[534,0,0.91,0.3074,155.7,22.5,0.522,303094,2769686,0,"信義路二段","住宅大樓(11層+)",50.0,47.9,0.1826,0.0468,0.1247],[535,0,0.38,0.2754,155.7,22.0,0.502,303101,2769673,0,"信義路二段","住宅大樓(11層+)",50.0,40.7,0.1537,0.032,0.1199],[536,0,11.84,-0.2117,94.8,38.0,0.509,302854,2769600,0,"杭州南路二段２５巷","住宅大樓(11層+)",48.0,31.1,-0.2804,-0.1176,0.1215],[537,0,2.84,-0.0509,92.7,21.3,0.155,303142,2769556,1,"金山南路二段","住宅大樓(11層+)",28.0,43.0,-0.0803,-0.0331,0.0371],[538,0,4.72,0.283,152.1,24.1,0.549,303061,2769704,0,"信義路二段","住宅大樓(11層+)",47.0,11.2,0.1304,0.0648,0.1312],[539,0,4.71,0.2604,149.2,24.1,0.556,303063,2769703,1,"信義路二段","住宅大樓(11層+)",47.0,10.5,0.106,0.0409,0.1328],[540,0,0.3,0.2691,145.0,22.1,0.505,303100,2769674,0,"信義路二段","住宅大樓(11層+)",50.0,57.3,0.1475,-0.0195,0.1206],[541,0,5.29,0.0632,129.6,28.2,0.323,302977,2769749,0,"信義路二段","住宅大樓(11層+)",46.0,17.2,-0.0228,0.0772,0.0771],[542,0,0.53,-0.1369,101.5,22.1,0.505,303101,2769675,0,"信義路二段","住宅大樓(11層+)",50.0,49.3,-0.269,-0.3993,0.1206],[543,0,2.82,0.366,162.9,22.1,0.504,303101,2769674,0,"信義路二段","住宅大樓(11層+)",50.0,36.8,0.2153,0.0077,0.1204],[544,0,0.18,0.2633,145.0,22.2,0.244,303092,2769607,0,"金山南路二段１０巷","華廈(10層以下)",48.0,13.5,0.1775,0.1662,0.0583],[545,0,3.59,-0.0487,93.4,27.1,0.349,303013,2769720,0,"信義路二段","住宅大樓(11層+)",34.0,38.2,-0.1708,-0.1803,0.0833],[546,0,7.74,0.2638,147.4,28.2,0.323,302977,2769748,0,"信義路二段","住宅大樓(11層+)",46.0,15.0,0.1609,0.1568,0.0771],[547,0,7.7,0.2127,139.7,28.2,0.324,302976,2769748,0,"信義路二段","住宅大樓(11層+)",46.0,15.2,0.1106,0.1059,0.0775],[548,0,7.79,0.1803,135.1,28.2,0.322,302978,2769749,0,"信義路二段","住宅大樓(11層+)",46.0,16.1,0.0772,0.0729,0.0768],[549,0,5.41,0.0394,125.0,28.2,0.323,302977,2769748,0,"信義路二段","住宅大樓(11層+)",46.0,20.9,-0.0474,0.0528,0.0771],[550,0,7.77,0.1961,136.2,28.2,0.324,302976,2769748,0,"信義路二段","住宅大樓(11層+)",46.0,17.5,0.0937,0.0887,0.0774],[551,0,2.27,0.3107,158.0,24.1,0.556,303063,2769703,0,"信義路二段","住宅大樓(11層+)",50.0,50.0,0.1657,0.0561,0.1329],[552,0,2.13,0.3969,180.9,24.1,0.554,303062,2769701,0,"信義路二段","住宅大樓(11層+)",50.0,38.6,0.2493,0.1609,0.1322],[553,0,2.1,0.1596,146.0,24.1,0.556,303063,2769703,0,"信義路二段","住宅大樓(11層+)",47.0,14.7,0.0141,0.0438,0.1328],[554,0,2.2,0.0997,107.1,20.5,0.138,303172,2769560,1,"金山南路二段","住宅大樓(11層+)",28.0,46.7,0.0705,0.0881,0.0331],[555,0,7.07,0.3875,168.2,33.0,0.649,302952,2769627,0,"信義路二段８６巷","華廈(10層以下)",48.0,21.4,0.2293,0.3194,0.155],[556,0,1.85,0.1694,134.2,21.0,0.496,303113,2769676,0,"信義路二段","住宅大樓(11層+)",46.0,16.1,0.0279,-0.0481,0.1184],[557,0,0.15,0.2498,154.6,22.1,0.508,303099,2769676,0,"信義路二段","住宅大樓(11層+)",50.0,38.8,0.1204,-0.0049,0.1214],[558,0,-0.04,0.294,154.6,21.7,0.512,303102,2769681,0,"信義路二段","住宅大樓(11層+)",50.0,49.1,0.1661,0.0203,0.1222],[559,0,0.81,0.4387,184.9,22.1,0.508,303099,2769676,0,"信義路二段","住宅大樓(11層+)",50.0,57.4,0.3016,0.1528,0.1213],[560,0,0.94,0.4869,185.3,22.1,0.507,303100,2769675,0,"信義路二段","住宅大樓(11層+)",50.0,68.0,0.3529,0.1826,0.1212],[561,0,1.32,-0.0144,108.2,27.7,0.374,303021,2769635,0,"信義路二段８６巷","住宅大樓(11層+)",43.0,55.3,-0.1331,-0.1155,0.0894],[562,0,8.72,-0.0937,98.8,34.8,0.432,302898,2769691,0,"杭州南路二段９巷","華廈(10層以下)",48.0,45.2,-0.1954,-0.0803,0.1032],[563,0,3.36,-0.2003,95.2,21.0,0.497,303112,2769676,0,"信義路二段","住宅大樓(11層+)",14.0,14.7,-0.3237,-0.0141,0.1186],[564,0,0.68,0.2559,157.9,22.5,0.522,303095,2769686,0,"信義路二段","住宅大樓(11層+)",50.0,47.9,0.1217,-0.031,0.1246],[565,0,1.93,0.2278,157.9,24.1,0.557,303064,2769703,0,"信義路二段","住宅大樓(11層+)",50.0,40.7,0.0836,-0.0374,0.133],[566,0,9.35,0.3697,164.2,33.0,0.646,302951,2769628,1,"信義路二段８６巷","華廈(10層以下)",48.0,14.7,0.195,0.1637,0.1542],[567,0,4.59,0.1776,147.3,24.1,0.556,303063,2769702,0,"信義路二段","住宅大樓(11層+)",47.0,10.5,0.0109,-0.0632,0.1327],[568,0,2.21,0.112,147.3,24.1,0.552,303062,2769704,0,"信義路二段","住宅大樓(11層+)",47.0,14.7,-0.0374,-0.0138,0.1319],[569,0,2.43,0.1074,129.6,19.3,0.437,303221,2769571,0,"金山南路二段","華廈(10層以下)",49.0,21.5,0.0065,0.0716,0.1043],[570,0,2.09,0.1366,150.7,24.1,0.555,303063,2769704,1,"信義路二段","住宅大樓(11層+)",47.0,13.9,-0.0109,0.0066,0.1325],[571,0,0.62,0.1575,145.0,22.1,0.508,303098,2769674,0,"信義路二段","住宅大樓(11層+)",50.0,47.8,0.0195,-0.1145,0.1213],[572,0,2.23,0.1301,145.0,24.1,0.555,303062,2769702,0,"信義路二段","住宅大樓(11層+)",50.0,40.7,-0.0211,-0.1227,0.1326],[573,0,0.52,0.1194,145.0,22.1,0.508,303100,2769676,0,"信義路二段","住宅大樓(11層+)",50.0,39.1,-0.0211,-0.1379,0.1212],[574,0,2.25,0.139,145.0,24.1,0.55,303061,2769703,0,"信義路二段","住宅大樓(11層+)",50.0,42.7,-0.0103,-0.1143,0.1313],[575,0,5.54,-0.3739,85.5,28.2,0.321,302978,2769749,0,"信義路二段","住宅大樓(11層+)",46.0,25.7,-0.4628,-0.3774,0.0768],[576,0,4.55,0.4316,189.6,24.1,0.556,303063,2769704,0,"信義路二段","住宅大樓(11層+)",47.0,10.5,0.2657,0.189,0.1329],[577,0,2.47,0.0715,111.1,21.3,0.152,303141,2769554,0,"金山南路二段","住宅大樓(11層+)",28.0,43.0,0.037,0.0576,0.0364],[578,0,8.73,-0.08,107.3,34.8,0.433,302900,2769690,0,"杭州南路二段９巷","華廈(10層以下)",48.0,31.3,-0.1906,-0.0543,0.1035],[579,0,3.25,0.0208,103.3,26.4,0.355,303022,2769728,0,"信義路二段","住宅大樓(11層+)",34.0,44.5,-0.1075,-0.1281,0.0849],[580,0,8.5,-0.0759,109.4,34.6,0.477,302905,2769666,0,"杭州南路二段９巷","華廈(10層以下)",48.0,27.6,-0.1965,-0.0642,0.1139],[581,0,3.81,-0.0512,101.6,21.0,0.496,303112,2769675,1,"信義路二段","住宅大樓(11層+)",14.0,36.5,-0.1552,0.0376,0.1184],[582,0,7.71,0.1227,139.8,27.8,0.32,302984,2769743,0,"信義路二段","住宅大樓(11層+)",46.0,11.0,0.0256,-0.0521,0.0764],[583,0,-1.82,-0.0919,109.1,22.2,0.244,303091,2769608,0,"金山南路二段１０巷","華廈(10層以下)",48.0,31.2,-0.1474,-0.1601,0.0582],[584,0,9.05,0.115,117.4,34.6,0.477,302905,2769666,0,"杭州南路二段９巷","華廈(10層以下)",48.0,57.9,0.0157,0.0536,0.114],[585,0,6.33,-0.0024,119.4,24.1,0.553,303062,2769703,0,"信義路二段","住宅大樓(11層+)",17.0,18.0,-0.1371,0.0433,0.132],[586,0,0.55,0.3347,179.7,21.3,0.499,303110,2769677,0,"信義路二段","住宅大樓(11層+)",50.0,46.1,0.2004,0.0255,0.1192],[587,0,3.47,0.3692,177.9,22.1,0.505,303101,2769675,1,"信義路二段","住宅大樓(11層+)",51.0,37.1,0.2156,-0.0547,0.1207],[588,0,2.83,0.3823,180.6,21.3,0.502,303110,2769679,0,"信義路二段","住宅大樓(11層+)",51.0,36.8,0.2288,-0.0392,0.1199],[589,2,-0.5,-0.2906,77.4,17.0,-1.811,302822,2768777,0,"羅斯福路二段","住宅大樓(11層+)",42.0,22.2,0.1015,-0.0831,-0.4326],[590,1,1.02,-0.0538,86.5,18.3,-0.072,302710,2768941,0,"羅斯福路二段","住宅大樓(11層+)",34.0,48.6,-0.0558,0.058,-0.0172],[591,2,-0.57,-0.1961,83.3,17.0,-1.787,302817,2768784,0,"羅斯福路二段","住宅大樓(11層+)",42.0,26.8,0.1924,-0.0089,-0.427],[592,0,-2.47,0.0433,93.4,18.2,0.161,302823,2768977,0,"羅斯福路二段３５巷","華廈(10層以下)",44.0,69.6,-0.0046,0.0602,0.0384],[593,2,-0.59,-0.2948,89.8,17.5,-0.346,302896,2768671,0,"羅斯福路二段","住宅大樓(11層+)",43.0,15.4,-0.2662,-0.0957,-0.0827],[594,0,-1.29,0.1477,119.5,19.7,0.145,302861,2768999,0,"潮州街６０巷","華廈(10層以下)",47.0,16.3,0.0639,-0.0362,0.0346],[595,1,1.55,-0.0544,92.0,18.5,-0.049,302697,2768959,0,"羅斯福路二段","住宅大樓(11層+)",15.0,29.7,-0.0524,0.0161,-0.0118],[596,2,0.27,-0.0219,92.4,17.8,-1.064,302828,2768845,0,"和平東路一段","住宅大樓(11層+)",41.0,42.7,0.1989,0.1348,-0.2542],[597,1,0.86,-0.0327,90.8,18.3,-0.054,302726,2768941,0,"羅斯福路二段","住宅大樓(11層+)",34.0,41.3,-0.0398,0.0505,-0.0129],[598,1,0.91,-0.0527,86.5,18.2,-0.09,302715,2768932,0,"羅斯福路二段","住宅大樓(11層+)",34.0,48.6,-0.0499,0.0619,-0.0214],[599,2,1.56,0.0823,117.5,17.9,-0.921,302874,2768828,0,"和平東路一段５０巷","華廈(10層以下)",46.0,11.3,0.2825,0.1347,-0.2199],[600,2,0.4,-0.2654,87.9,16.8,-1.832,302819,2768764,0,"羅斯福路二段","住宅大樓(11層+)",42.0,13.9,0.1386,0.0052,-0.4376],[601,1,-0.36,0.4008,140.2,18.2,0.099,302905,2768732,0,"羅斯福路二段８１巷","華廈(10層以下)",44.0,47.1,0.3515,0.1849,0.0236],[602,2,2.59,-0.0654,103.9,17.9,-0.91,302876,2768828,0,"和平東路一段５０巷","華廈(10層以下)",46.0,19.1,0.1479,-0.0071,-0.2173],[603,1,0.12,0.249,145.2,16.8,-0.02,302854,2768727,0,"羅斯福路二段","住宅大樓(11層+)",52.0,25.2,0.2121,0.0418,-0.0048],[604,1,-2.14,0.2497,148.2,16.8,-0.02,302853,2768727,0,"羅斯福路二段","住宅大樓(11層+)",52.0,39.9,0.232,0.017,-0.0047],[605,1,-0.14,0.1999,139.1,17.0,-0.077,302869,2768701,0,"羅斯福路二段","住宅大樓(11層+)",52.0,20.4,0.1817,0.0298,-0.0184],[606,1,-2.1,0.2605,152.2,16.8,-0.019,302853,2768728,0,"羅斯福路二段","住宅大樓(11層+)",52.0,37.0,0.2401,0.0391,-0.0046],[607,1,-2.08,0.221,143.2,16.8,-0.019,302853,2768726,0,"羅斯福路二段","住宅大樓(11層+)",52.0,41.6,0.2029,-0.0116,-0.0046],[608,1,-2.09,0.221,147.7,16.8,-0.02,302853,2768727,0,"羅斯福路二段","住宅大樓(11層+)",52.0,35.2,0.1993,0.0103,-0.0047],[609,1,-2.18,0.2504,150.2,16.8,-0.02,302854,2768727,0,"羅斯福路二段","住宅大樓(11層+)",52.0,37.0,0.2321,0.0369,-0.0048],[610,1,-2.1,0.2546,149.2,16.8,-0.02,302854,2768727,0,"羅斯福路二段","住宅大樓(11層+)",52.0,39.9,0.2361,0.0309,-0.0048],[611,1,-1.99,0.2587,150.5,16.8,-0.021,302854,2768727,0,"羅斯福路二段","住宅大樓(11層+)",52.0,39.9,0.2376,0.0438,-0.0049],[612,1,-2.07,0.2622,152.7,16.8,-0.019,302852,2768725,1,"羅斯福路二段","住宅大樓(11層+)",52.0,37.0,0.2409,0.0451,-0.0045],[613,1,0.17,0.2607,150.7,16.8,-0.02,302853,2768728,0,"羅斯福路二段","住宅大樓(11層+)",52.0,20.4,0.2195,0.0638,-0.0047],[614,1,-2.14,0.255,151.1,16.8,-0.019,302852,2768727,1,"羅斯福路二段","住宅大樓(11層+)",52.0,37.0,0.2355,0.0319,-0.0046],[615,1,-0.18,0.2047,139.5,16.8,-0.019,302852,2768727,0,"羅斯福路二段","住宅大樓(11層+)",52.0,21.5,0.173,-0.0097,-0.0045],[616,1,-1.97,0.2253,144.5,16.8,-0.019,302852,2768726,0,"羅斯福路二段","住宅大樓(11層+)",52.0,41.6,0.2043,-0.006,-0.0046],[617,1,-0.13,0.236,144.0,17.0,-0.078,302870,2768703,0,"羅斯福路二段","住宅大樓(11層+)",52.0,20.8,0.2181,0.0651,-0.0185],[618,1,0.13,0.2623,150.7,16.8,-0.019,302852,2768726,0,"羅斯福路二段","住宅大樓(11層+)",52.0,20.4,0.2219,0.0647,-0.0046],[619,1,-0.14,0.2313,141.0,16.8,-0.021,302855,2768727,0,"羅斯福路二段","住宅大樓(11層+)",52.0,25.2,0.2012,0.0207,-0.0051],[620,1,-2.16,0.2169,146.6,16.8,-0.02,302854,2768727,0,"羅斯福路二段","住宅大樓(11層+)",52.0,35.2,0.1972,0.0123,-0.0049],[621,1,-0.2,0.2,139.5,16.8,-0.02,302854,2768725,0,"羅斯福路二段","住宅大樓(11層+)",52.0,20.4,0.1681,-0.0012,-0.0047],[622,1,-2.12,0.2204,142.8,16.8,-0.02,302853,2768728,0,"羅斯福路二段","住宅大樓(11層+)",52.0,41.6,0.2033,-0.0165,-0.0047],[623,1,-2.05,0.2202,147.8,16.8,-0.02,302854,2768727,0,"羅斯福路二段","住宅大樓(11層+)",52.0,35.2,0.1976,0.0152,-0.0048],[624,1,0.2,0.2577,150.5,16.8,-0.02,302853,2768726,0,"羅斯福路二段","住宅大樓(11層+)",52.0,20.4,0.2157,0.07,-0.0047],[625,1,0.06,0.2468,147.9,16.8,-0.02,302854,2768727,0,"羅斯福路二段","住宅大樓(11層+)",52.0,20.4,0.2085,0.0556,-0.0048],[626,1,-0.23,0.2073,140.0,16.8,-0.019,302852,2768727,0,"羅斯福路二段","住宅大樓(11層+)",53.0,21.6,0.1748,-0.0283,-0.0045],[627,1,-2.32,0.1787,135.4,17.0,-0.077,302868,2768701,0,"羅斯福路二段","住宅大樓(11層+)",53.0,41.6,0.1801,-0.041,-0.0184],[628,1,-2.48,0.2059,142.1,16.8,-0.021,302854,2768728,0,"羅斯福路二段","住宅大樓(11層+)",53.0,37.0,0.1935,-0.039,-0.005],[629,1,0.05,0.2476,148.3,16.8,-0.02,302854,2768727,1,"羅斯福路二段","住宅大樓(11層+)",53.0,20.4,0.2078,0.0387,-0.0049],[630,1,0.03,0.2111,142.2,16.8,-0.02,302854,2768726,0,"羅斯福路二段","住宅大樓(11層+)",53.0,21.4,0.1725,-0.0011,-0.0048],[631,1,-2.4,0.1682,135.8,17.0,-0.078,302869,2768703,0,"羅斯福路二段","住宅大樓(11層+)",53.0,38.2,0.1698,-0.0432,-0.0186],[632,2,1.42,-0.1248,100.2,19.0,-0.724,302906,2768818,1,"和平東路一段７４巷","華廈(10層以下)",47.0,28.3,0.0618,-0.0734,-0.1729],[633,1,0.06,0.2135,142.7,16.8,-0.02,302853,2768726,0,"羅斯福路二段","住宅大樓(11層+)",53.0,21.4,0.1738,-0.0003,-0.0047],[634,1,0.1,0.2184,143.7,16.8,-0.019,302853,2768726,0,"羅斯福路二段","住宅大樓(11層+)",53.0,21.4,0.1777,-0.0019,-0.0046],[635,1,-2.44,0.1904,138.2,16.8,-0.02,302854,2768726,0,"羅斯福路二段","住宅大樓(11層+)",53.0,39.9,0.1787,-0.0572,-0.0049],[636,1,-2.08,0.2575,150.2,16.8,-0.021,302855,2768727,0,"羅斯福路二段","住宅大樓(11層+)",53.0,39.9,0.2368,0.0239,-0.005],[637,1,-2.11,0.2551,149.6,16.8,-0.02,302854,2768726,0,"羅斯福路二段","住宅大樓(11層+)",53.0,39.9,0.235,0.0153,-0.0048],[638,1,0.14,0.2561,146.8,16.8,-0.02,302853,2768728,0,"羅斯福路二段","住宅大樓(11層+)",53.0,25.2,0.2167,0.0243,-0.0047],[639,2,2.04,-0.1662,85.1,19.1,-0.706,302910,2768835,0,"和平東路一段","住宅大樓(11層+)",42.0,44.1,-0.0275,-0.0559,-0.1687],[640,1,-0.16,0.2089,144.0,16.8,-0.02,302854,2768726,0,"羅斯福路二段","住宅大樓(11層+)",53.0,21.4,0.1618,-0.0154,-0.0048],[641,1,-0.27,0.1942,141.2,16.8,-0.021,302855,2768726,0,"羅斯福路二段","住宅大樓(11層+)",53.0,21.5,0.15,-0.0334,-0.005],[642,1,-2.39,0.2165,144.4,16.8,-0.019,302852,2768726,0,"羅斯福路二段","住宅大樓(11層+)",53.0,41.6,0.191,-0.0559,-0.0046],[643,2,0.53,-0.2582,102.8,17.4,-0.352,302890,2768665,0,"羅斯福路二段","住宅大樓(11層+)",43.0,14.5,-0.2355,-0.0295,-0.0841],[644,1,2.08,0.0298,119.9,17.1,-0.142,302862,2768732,0,"羅斯福路二段８１巷","華廈(10層以下)",45.0,13.3,0.0506,-0.0689,-0.0339],[645,1,-2.72,0.1789,139.7,17.0,-0.079,302867,2768703,1,"羅斯福路二段","住宅大樓(11層+)",53.0,36.5,0.1745,-0.0448,-0.0188],[646,1,-0.16,0.2128,144.6,16.8,-0.02,302854,2768726,1,"羅斯福路二段","住宅大樓(11層+)",53.0,21.5,0.1657,-0.0142,-0.0047],[647,1,-0.24,0.2031,142.7,16.8,-0.019,302853,2768725,0,"羅斯福路二段","住宅大樓(11層+)",53.0,21.5,0.1576,-0.033,-0.0046],[648,1,-0.32,0.2321,147.1,16.8,-0.02,302853,2768728,0,"羅斯福路二段","住宅大樓(11層+)",53.0,20.4,0.1883,-0.0085,-0.0047],[649,1,-0.13,0.2119,144.7,16.8,-0.019,302853,2768726,0,"羅斯福路二段","住宅大樓(11層+)",53.0,21.5,0.1637,-0.023,-0.0046],[650,1,-0.31,0.2023,142.2,16.8,-0.021,302855,2768727,1,"羅斯福路二段","住宅大樓(11層+)",53.0,21.4,0.159,-0.0299,-0.005],[651,1,-0.31,0.1951,141.1,16.8,-0.02,302854,2768727,0,"羅斯福路二段","住宅大樓(11層+)",53.0,21.5,0.1517,-0.0401,-0.0048],[652,1,-0.26,0.2294,143.7,16.8,-0.019,302852,2768727,0,"羅斯福路二段","住宅大樓(11層+)",53.0,25.2,0.1868,-0.0262,-0.0046],[653,1,-0.2,0.2737,153.4,16.8,-0.02,302854,2768725,0,"羅斯福路二段","住宅大樓(11層+)",53.0,21.5,0.2274,0.0434,-0.0047],[654,1,-0.09,0.2399,141.1,17.0,-0.077,302869,2768702,1,"羅斯福路二段","住宅大樓(11層+)",53.0,31.6,0.2121,0.012,-0.0185],[655,2,-1.32,-0.2656,93.4,17.4,-0.324,302892,2768680,0,"羅斯福路二段","住宅大樓(11層+)",43.0,55.5,-0.2254,-0.0872,-0.0773],[656,1,-0.13,0.2054,143.8,16.8,-0.02,302854,2768727,0,"羅斯福路二段","住宅大樓(11層+)",53.0,21.4,0.1574,-0.0221,-0.0049],[657,2,-0.4,0.2772,152.8,16.9,-1.801,302826,2768778,0,"羅斯福路二段","住宅大樓(11層+)",53.0,21.5,0.6627,0.109,-0.4301],[658,2,0.25,-0.1806,90.8,16.8,-1.834,302819,2768765,0,"羅斯福路二段","住宅大樓(11層+)",41.0,27.4,0.2245,0.0673,-0.4381],[659,1,-2.37,0.2513,153.0,16.8,-0.019,302852,2768728,0,"羅斯福路二段","住宅大樓(11層+)",53.0,37.0,0.2227,-0.0056,-0.0046],[660,0,-0.68,0.073,118.1,19.7,0.143,302863,2768998,0,"潮州街６０巷","華廈(10層以下)",47.0,17.4,-0.0014,-0.0991,0.0343],[661,2,0.74,-0.1721,88.0,17.7,-1.069,302832,2768843,0,"和平東路一段","住宅大樓(11層+)",41.0,35.6,0.0545,0.003,-0.2554],[662,0,-0.71,0.0772,120.0,19.7,0.146,302860,2768998,0,"潮州街６０巷","華廈(10層以下)",47.0,14.6,0.0014,-0.1058,0.0349],[663,1,1.78,0.1488,136.1,22.5,0.06,302736,2769082,0,"潮州街２６巷","華廈(10層以下)",46.0,9.2,0.0949,0.0052,0.0143],[664,0,-0.5,0.2114,143.9,19.7,0.143,302862,2768999,1,"潮州街６０巷","華廈(10層以下)",47.0,17.4,0.1305,0.0387,0.0343],[665,1,-0.49,0.2362,153.6,16.8,-0.02,302854,2768727,0,"羅斯福路二段","住宅大樓(11層+)",53.0,21.5,0.1955,-0.0165,-0.0048],[666,0,-0.57,0.1167,130.3,19.7,0.145,302861,2768998,0,"潮州街６０巷","華廈(10層以下)",47.0,17.6,0.0372,-0.0584,0.0347],[667,1,-2.27,0.2455,160.0,17.2,-0.146,302867,2768726,0,"羅斯福路二段","住宅大樓(11層+)",53.0,35.2,0.2487,0.038,-0.0348],[668,2,-0.2,-0.1086,115.5,17.9,-0.91,302876,2768828,0,"和平東路一段５０巷","華廈(10層以下)",46.0,18.0,0.1128,-0.0397,-0.2173],[669,1,-0.06,-0.2285,110.0,17.0,-0.11,302863,2768721,0,"羅斯福路二段","住宅大樓(11層+)",43.0,15.4,-0.2561,-0.0625,-0.0263],[670,2,-0.24,-0.1146,118.1,17.9,-0.927,302873,2768827,0,"和平東路一段５０巷","華廈(10層以下)",46.0,11.7,0.1083,-0.03,-0.2214],[671,1,2.03,0.0847,135.7,17.1,-0.144,302862,2768733,0,"羅斯福路二段８１巷","華廈(10層以下)",45.0,9.4,0.1028,-0.0053,-0.0344],[672,1,1.78,0.3103,160.0,22.5,0.057,302735,2769084,0,"潮州街２６巷","華廈(10層以下)",46.0,9.2,0.257,0.1677,0.0136],[673,2,0.38,-0.3074,79.8,16.9,-1.818,302820,2768776,0,"羅斯福路二段","住宅大樓(11層+)",42.0,39.7,0.0953,-0.1457,-0.4343],[674,1,-2.7,0.0455,127.4,16.8,-0.02,302854,2768726,0,"羅斯福路二段","住宅大樓(11層+)",53.0,39.9,0.0253,-0.2254,-0.0049],[675,1,1.94,-0.2309,78.2,18.3,-0.052,302725,2768942,1,"羅斯福路二段","住宅大樓(11層+)",34.0,60.1,-0.233,-0.0801,-0.0124],[676,1,2.29,-0.3106,80.7,18.5,-0.05,302696,2768958,0,"羅斯福路二段","住宅大樓(11層+)",15.0,29.7,-0.3053,-0.2327,-0.012],[677,1,2.58,-0.2657,85.8,18.5,-0.049,302697,2768959,0,"羅斯福路二段","住宅大樓(11層+)",15.0,29.7,-0.2505,-0.227,-0.0118],[678,1,0.2,0.2285,157.6,16.8,-0.019,302852,2768725,0,"羅斯福路二段","住宅大樓(11層+)",53.0,21.5,0.1875,0.009,-0.0045],[679,0,-1.06,0.4633,193.7,18.8,0.155,302831,2768994,0,"潮州街６０巷","華廈(10層以下)",45.0,8.1,0.391,0.1834,0.0371],[680,0,-1.2,0.3291,168.3,18.8,0.155,302830,2768995,1,"潮州街６０巷","華廈(10層以下)",45.0,8.1,0.2607,0.0439,0.037],[681,0,-1.16,0.4243,185.5,18.7,0.166,302834,2768986,0,"潮州街６０巷","華廈(10層以下)",45.0,8.4,0.3513,0.1392,0.0396],[682,1,2.16,0.0657,133.4,16.8,-0.02,302853,2768728,0,"羅斯福路二段８１巷","華廈(10層以下)",45.0,13.3,0.0638,-0.0682,-0.0047],[683,1,-2.41,0.2121,158.5,17.0,-0.077,302867,2768701,0,"羅斯福路二段","住宅大樓(11層+)",52.0,30.8,0.2135,0.0434,-0.0183],[684,0,-4.54,0.0061,98.4,13.5,0.28,305049,2770566,0,"忠孝東路四段４９巷","住宅大樓(11層+)",10.0,26.3,-0.0595,-0.0281,0.067],[685,0,-8.41,0.1489,96.0,13.4,0.145,304965,2770624,0,"復興南路一段１３５巷","住宅大樓(11層+)",1.0,52.4,0.1039,0.046,0.0347],[686,0,-4.4,0.0084,92.8,13.7,0.268,305084,2770519,1,"忠孝東路四段","住宅大樓(11層+)",14.0,41.0,-0.0536,-0.0375,0.064],[687,1,-6.73,-0.0316,87.3,15.0,-0.109,305001,2770804,0,"復興南路一段１０７巷","華廈(10層以下)",11.0,34.6,-0.0073,0.032,-0.026],[688,1,-8.14,0.0449,90.2,14.0,0.097,305028,2770729,1,"復興南路一段１０７巷","華廈(10層以下)",36.0,51.3,0.0084,0.0231,0.0231],[689,0,-8.82,-0.079,88.6,13.3,0.17,305008,2770617,1,"復興南路一段１３５巷","住宅大樓(11層+)",3.0,23.5,-0.1441,-0.1403,0.0407],[690,1,-3.54,-0.1305,83.5,20.0,0.129,305213,2770768,0,"大安路一段３１巷","華廈(10層以下)",43.0,27.1,-0.1851,-0.2005,0.0307],[691,1,-8.47,0.0073,99.6,14.6,-0.058,305087,2770768,0,"大安路一段１６巷","華廈(10層以下)",38.0,18.6,-0.0018,-0.0384,-0.0138],[692,0,-4.27,0.0077,93.6,14.1,0.255,305102,2770537,0,"忠孝東路四段","住宅大樓(11層+)",14.0,38.6,-0.0508,-0.0222,0.061],[693,0,-4.54,0.132,114.7,13.5,0.274,305048,2770567,0,"忠孝東路四段４９巷","住宅大樓(11層+)",10.0,20.7,0.0645,0.11,0.0655],[694,1,-9.25,0.1952,126.5,14.2,-0.084,305064,2770784,0,"大安路一段１６巷","華廈(10層以下)",44.0,12.4,0.1834,0.1205,-0.02],[695,0,-0.51,0.0196,93.6,13.6,0.307,305055,2770437,0,"大安路一段８４巷","華廈(10層以下)",18.0,46.4,-0.0272,0.0016,0.0733],[696,0,-9.1,0.1321,110.4,13.3,0.166,305000,2770618,0,"復興南路一段１３５巷","住宅大樓(11層+)",3.0,18.8,0.0725,0.0733,0.0396],[697,0,-8.58,0.0354,90.6,13.4,0.21,305081,2770699,0,"復興南路一段１０７巷","華廈(10層以下)",31.0,46.9,-0.0237,-0.0053,0.0501],[698,0,-8.89,-0.1155,85.1,13.3,0.172,305010,2770618,0,"復興南路一段１３５巷","住宅大樓(11層+)",3.0,23.5,-0.1791,-0.1809,0.041],[699,1,-9.25,-0.1013,93.8,14.2,-0.087,305065,2770785,0,"大安路一段１６巷","華廈(10層以下)",44.0,13.0,-0.1123,-0.1741,-0.0207],[700,1,-11.46,-0.244,81.8,14.2,-0.085,305064,2770785,0,"大安路一段１６巷","華廈(10層以下)",44.0,30.9,-0.2351,-0.249,-0.0202],[701,0,-8.9,-0.0471,93.0,13.3,0.165,305002,2770619,0,"復興南路一段１３５巷","住宅大樓(11層+)",3.0,19.6,-0.1124,-0.0983,0.0393],[702,1,-6.59,-0.046,94.6,16.4,-0.164,305106,2770829,1,"大安路一段","華廈(10層以下)",26.0,15.0,-0.0251,-0.0231,-0.0392],[703,0,-7.99,-0.1135,89.2,13.3,0.17,305008,2770617,0,"復興南路一段１３５巷","住宅大樓(11層+)",3.0,26.4,-0.1614,-0.1695,0.0405],[704,1,-5.65,-0.1198,94.2,16.4,-0.17,305106,2770840,0,"大安路一段","華廈(10層以下)",26.0,13.6,-0.0875,-0.0817,-0.0407],[705,0,-8.7,-0.0542,111.0,13.9,0.328,305024,2770473,0,"忠孝東路三段２４８巷","華廈(10層以下)",48.0,20.8,-0.1421,-0.0383,0.0784],[706,0,-7.85,0.1093,113.6,13.3,0.165,305001,2770620,0,"復興南路一段１３５巷","住宅大樓(11層+)",3.0,23.7,0.0568,0.0685,0.0394],[707,0,-0.46,0.2751,154.2,19.6,0.644,305222,2770565,0,"忠孝東路四段７７巷","華廈(10層以下)",49.0,30.4,0.1445,0.1843,0.1539],[708,1,-8.31,0.0736,119.7,14.2,-0.078,305064,2770781,0,"大安路一段１６巷","華廈(10層以下)",44.0,11.5,0.0718,0.0107,-0.0186],[709,0,-3.52,0.0312,114.4,13.5,0.274,305071,2770472,0,"忠孝東路四段","住宅大樓(11層+)",13.0,13.1,-0.0329,0.0443,0.0655],[710,0,-0.66,0.0832,129.5,19.6,0.636,305224,2770566,0,"忠孝東路四段７７巷","華廈(10層以下)",49.0,25.1,-0.0433,-0.0037,0.1519],[711,0,1.78,-0.156,75.0,18.1,0.452,305202,2770626,0,"敦化南路一段１９０巷","華廈(10層以下)",14.0,61.6,-0.2129,-0.057,0.108],[712,0,-1.73,0.316,124.9,14.2,0.352,304996,2770485,0,"忠孝東路四段","住宅大樓(11層+)",15.0,57.7,0.248,0.2088,0.0841],[713,1,-10.45,-0.1628,99.6,14.2,-0.083,305063,2770784,0,"大安路一段１６巷","華廈(10層以下)",44.0,20.1,-0.1495,-0.1662,-0.0198],[714,0,-2.14,0.0326,110.5,13.8,0.332,305038,2770519,1,"忠孝東路四段","住宅大樓(11層+)",1.0,17.6,-0.0344,-0.0101,0.0793],[715,1,-9.96,-0.0981,89.6,13.7,0.082,305084,2770728,0,"復興南路一段１０７巷","華廈(10層以下)",38.0,54.7,-0.1068,-0.0336,0.0195],[716,0,-3.65,-0.0941,100.0,13.5,0.272,305072,2770474,1,"忠孝東路四段","住宅大樓(11層+)",13.0,13.9,-0.1538,-0.0868,0.0649],[717,1,-8.21,0.1188,124.6,14.2,-0.086,305062,2770786,0,"大安路一段１６巷","華廈(10層以下)",44.0,13.0,0.1184,0.0645,-0.0206],[718,0,-6.38,0.0965,105.3,14.1,0.183,304975,2770724,0,"復興南路一段１０７巷","華廈(10層以下)",24.0,40.4,0.0541,0.0663,0.0437],[719,0,3.15,-0.1193,90.9,19.0,0.46,305296,2770639,0,"忠孝東路四段１０１巷","華廈(10層以下)",19.0,31.9,-0.2053,-0.0605,0.1098],[720,0,-4.08,-0.0813,102.2,13.4,0.281,305067,2770472,0,"忠孝東路四段","住宅大樓(11層+)",13.0,13.1,-0.1466,-0.0813,0.0672],[721,0,-8.33,0.0377,110.0,13.3,0.166,304999,2770617,0,"復興南路一段１３５巷","住宅大樓(11層+)",3.0,15.6,-0.0198,0.0077,0.0397],[722,0,-6.81,-0.0459,91.7,14.2,0.161,305001,2770731,0,"復興南路一段１０７巷","華廈(10層以下)",24.0,41.0,-0.0869,-0.0562,0.0384],[723,0,-4.21,0.0811,119.1,13.5,0.273,305048,2770567,0,"忠孝東路四段４９巷","住宅大樓(11層+)",10.0,14.1,0.0253,0.0743,0.0653],[724,1,-10.72,-0.0737,104.5,14.2,-0.08,305063,2770783,0,"大安路一段１６巷","華廈(10層以下)",44.0,30.9,-0.0609,-0.0591,-0.0191],[725,1,-7.05,-0.0484,98.8,15.3,-0.117,305086,2770796,0,"大安路一段１６巷","華廈(10層以下)",38.0,25.3,-0.0401,-0.0346,-0.028],[726,1,-8.52,0.1286,127.8,14.2,-0.084,305063,2770785,0,"大安路一段１６巷","華廈(10層以下)",44.0,11.7,0.1218,0.0739,-0.0202],[727,0,-0.32,-0.0156,87.3,20.5,0.618,305300,2770775,0,"大安路一段３１巷","華廈(10層以下)",25.0,58.4,-0.1666,-0.0219,0.1477],[728,1,-8.6,0.2075,137.8,14.2,-0.076,305065,2770780,0,"大安路一段１６巷","華廈(10層以下)",44.0,12.3,0.1999,0.1484,-0.0181],[729,0,-3.79,-0.1013,95.2,14.1,0.254,305100,2770531,0,"忠孝東路四段","住宅大樓(11層+)",14.0,25.2,-0.1551,-0.1071,0.0606],[730,1,-8.19,0.136,121.0,14.2,-0.081,305065,2770782,0,"大安路一段１６巷","華廈(10層以下)",44.0,27.9,0.1284,0.1163,-0.0194],[731,0,-7.91,-0.0181,89.2,13.4,0.192,305041,2770632,0,"復興南路一段１３５巷","住宅大樓(11層+)",3.0,51.9,-0.0737,-0.0927,0.0458],[732,0,-7.57,0.2136,113.9,13.7,0.15,304974,2770657,1,"大安路一段５２巷","住宅大樓(11層+)",1.0,45.6,0.1675,0.1398,0.0358],[733,1,-7.4,0.0026,106.6,15.1,-0.097,305094,2770784,0,"大安路一段１６巷","華廈(10層以下)",38.0,18.6,0.0074,-0.0069,-0.0232],[734,0,-3.67,0.0206,100.1,14.1,0.252,305100,2770531,0,"忠孝東路四段","住宅大樓(11層+)",14.0,41.0,-0.0265,0.0003,0.0603],[735,0,-8.6,-0.0226,89.6,13.4,0.193,305043,2770637,0,"復興南路一段１３５巷","住宅大樓(11層+)",12.0,50.1,-0.0817,-0.112,0.0462],[736,0,-4.01,0.1165,125.2,13.4,0.308,305062,2770557,0,"忠孝東路四段４９巷","住宅大樓(11層+)",10.0,13.6,0.0449,0.0761,0.0735],[737,0,-3.17,-0.1556,93.0,15.5,0.294,305123,2770597,0,"大安路一段","住宅大樓(11層+)",14.0,15.9,-0.2172,-0.1637,0.0701],[738,0,-3.73,-0.0023,115.4,14.0,0.29,304935,2770523,0,"忠孝東路四段","住宅大樓(11層+)",42.0,24.6,-0.0991,-0.0268,0.0692],[739,0,-9.91,0.0462,107.2,13.4,0.15,304972,2770621,0,"復興南路一段１３５巷","住宅大樓(11層+)",1.0,53.6,0.0136,0.0192,0.0358],[740,1,-7.4,-0.1665,86.2,14.4,0.088,305095,2770730,0,"復興南路一段１０７巷","華廈(10層以下)",38.0,42.3,-0.2023,-0.1673,0.0211],[741,0,-3.54,0.0284,107.4,14.1,0.253,305100,2770531,0,"忠孝東路四段","住宅大樓(11層+)",14.0,39.8,-0.0249,0.0209,0.0605],[742,1,-3.03,-0.1946,82.0,19.5,0.066,305198,2770768,0,"大安路一段３１巷","華廈(10層以下)",43.0,47.5,-0.2299,-0.1825,0.0158],[743,0,1.32,-0.1422,83.5,18.0,0.447,305192,2770628,0,"敦化南路一段１９０巷","華廈(10層以下)",14.0,54.8,-0.2082,-0.0351,0.1069],[744,0,-7.85,0.0527,103.9,13.3,0.171,305007,2770616,0,"復興南路一段１３５巷","住宅大樓(11層+)",3.0,45.6,-0.0024,-0.0192,0.0408],[745,0,-3.48,-0.0038,107.2,13.5,0.274,305071,2770474,0,"忠孝東路四段","住宅大樓(11層+)",13.0,35.1,-0.0711,-0.0121,0.0654],[746,0,-7.16,0.3606,149.8,13.4,0.211,305068,2770657,0,"大安路一段５２巷","華廈(10層以下)",15.0,32.0,0.314,0.3289,0.0504],[747,0,-3.82,0.0772,125.3,13.4,0.32,305062,2770548,0,"忠孝東路四段４９巷","住宅大樓(11層+)",10.0,17.2,-0.0006,0.0463,0.0764],[748,0,-8.02,0.0617,104.1,13.3,0.172,305010,2770617,0,"復興南路一段１３５巷","住宅大樓(11層+)",3.0,45.6,0.0103,-0.0162,0.041],[749,0,-0.91,0.0989,137.3,19.6,0.635,305226,2770565,0,"忠孝東路四段７７巷","華廈(10層以下)",49.0,29.4,-0.0338,0.018,0.1516],[750,0,-3.03,-0.0219,108.2,15.5,0.295,305124,2770599,0,"大安路一段","住宅大樓(11層+)",14.0,24.0,-0.0845,-0.0198,0.0705],[751,0,-3.69,-0.0527,108.4,14.0,0.298,304935,2770522,1,"忠孝東路四段","住宅大樓(11層+)",42.0,27.4,-0.1507,-0.0883,0.0712],[752,1,-1.64,-0.117,89.8,19.8,-0.157,305171,2770827,0,"大安路一段１９巷","華廈(10層以下)",11.0,37.1,-0.0798,-0.0329,-0.0375],[753,0,-8.12,0.1253,123.4,13.3,0.165,305002,2770619,0,"復興南路一段１３５巷","住宅大樓(11層+)",4.0,23.7,0.0627,0.0918,0.0393],[754,0,-8.12,0.0243,110.0,13.3,0.167,305008,2770618,0,"復興南路一段１３５巷","住宅大樓(11層+)",4.0,26.4,-0.0368,-0.018,0.0399],[755,0,-3.93,0.0837,129.6,13.5,0.272,305072,2770472,0,"忠孝東路四段","住宅大樓(11層+)",13.0,10.0,0.0133,0.1068,0.065],[756,0,-3.68,-0.0309,100.1,14.1,0.25,305101,2770531,0,"忠孝東路四段","住宅大樓(11層+)",14.0,41.0,-0.0795,-0.0434,0.0598],[757,0,-4.13,0.0548,125.0,13.4,0.277,305069,2770473,1,"忠孝東路四段","住宅大樓(11層+)",13.0,10.0,-0.0123,0.0671,0.0661],[758,0,-4.13,0.0548,125.0,13.4,0.278,305069,2770470,0,"忠孝東路四段","住宅大樓(11層+)",13.0,10.0,-0.0124,0.0677,0.0663],[759,0,-2.26,-0.088,95.3,13.9,0.328,305024,2770473,0,"忠孝東路四段","住宅大樓(11層+)",7.0,41.6,-0.1623,-0.1421,0.0783],[760,0,-1.51,0.1384,112.4,14.2,0.354,304987,2770484,0,"忠孝東路四段","住宅大樓(11層+)",15.0,59.2,0.0524,0.044,0.0847],[761,0,-8.08,0.0518,117.6,13.3,0.166,305000,2770619,1,"復興南路一段１３５巷","住宅大樓(11層+)",4.0,18.8,0.0039,0.0597,0.0396],[762,1,-7.93,0.0924,125.8,14.2,-0.084,305064,2770784,0,"大安路一段１６巷","華廈(10層以下)",44.0,24.0,0.0934,0.0387,-0.0201],[763,0,1.2,-0.1083,103.3,18.8,0.608,305177,2770540,0,"忠孝東路四段","住宅大樓(11層+)",1.0,17.1,-0.2348,-0.0272,0.1452],[764,0,-6.23,-0.0031,102.1,13.7,0.172,304982,2770677,0,"大安路一段５２巷","華廈(10層以下)",16.0,41.2,-0.0323,-0.0001,0.0412],[765,0,-7.51,-0.0114,100.2,13.3,0.166,304997,2770619,0,"復興南路一段１３５巷","住宅大樓(11層+)",4.0,44.1,-0.0597,-0.0342,0.0397],[766,0,-8.08,-0.0893,100.1,13.3,0.168,305008,2770618,0,"復興南路一段１３５巷","住宅大樓(11層+)",4.0,23.5,-0.1358,-0.0914,0.0401],[767,0,0.05,-0.0074,91.2,17.8,0.42,305162,2770574,0,"大安路一段７５巷","住宅大樓(11層+)",14.0,70.1,-0.0784,0.0019,0.1004],[768,1,-5.62,0.0289,118.3,16.4,-0.171,305106,2770840,0,"大安路一段","華廈(10層以下)",26.0,13.6,0.0629,0.0371,-0.0408],[769,0,1.72,0.1438,142.6,19.6,0.642,305223,2770564,0,"忠孝東路四段７７巷","華廈(10層以下)",49.0,16.1,-0.0012,0.0722,0.1534],[770,1,-1.68,-0.1325,90.0,19.4,-0.114,305174,2770804,0,"大安路一段１９巷","華廈(10層以下)",11.0,36.5,-0.0941,-0.0842,-0.0271],[771,0,-0.44,0.1727,147.0,19.6,0.644,305223,2770563,1,"忠孝東路四段７７巷","華廈(10層以下)",49.0,35.4,0.0471,0.1008,0.1538],[772,0,-0.66,0.0618,136.7,19.6,0.636,305224,2770566,0,"忠孝東路四段７７巷","華廈(10層以下)",49.0,25.5,-0.0622,-0.0,0.1519],[773,0,-3.78,0.0046,118.6,13.4,0.275,305070,2770472,0,"忠孝東路四段","住宅大樓(11層+)",13.0,14.2,-0.0507,0.0154,0.0657],[774,0,-8.01,-0.1365,99.3,13.3,0.167,304998,2770616,0,"復興南路一段１３５巷","住宅大樓(11層+)",4.0,15.6,-0.1885,-0.1204,0.0398],[775,0,-1.93,0.0381,110.0,13.9,0.327,305025,2770474,0,"忠孝東路四段","住宅大樓(11層+)",7.0,41.6,-0.0269,-0.0252,0.0781],[776,0,1.72,-0.0851,90.2,18.0,0.447,305191,2770628,1,"敦化南路一段１９０巷","華廈(10層以下)",14.0,54.8,-0.1437,0.0176,0.1069],[777,1,-8.3,0.0046,120.0,14.2,-0.075,305064,2770780,1,"大安路一段１６巷","華廈(10層以下)",44.0,13.0,0.005,-0.0796,-0.0178],[778,0,-7.83,0.02,112.8,13.3,0.164,305002,2770620,0,"復興南路一段１３５巷","住宅大樓(11層+)",4.0,23.7,-0.0324,0.0299,0.0393],[779,1,-9.75,-0.1146,92.8,13.9,0.095,305086,2770726,1,"復興南路一段１０７巷","華廈(10層以下)",38.0,60.3,-0.1215,-0.0624,0.0227],[780,1,-7.19,0.0858,108.3,14.0,0.066,305040,2770735,0,"復興南路一段１０７巷","華廈(10層以下)",36.0,51.3,0.0688,0.0981,0.0157],[781,0,-7.69,-0.1447,94.9,13.3,0.169,305008,2770617,0,"復興南路一段１３５巷","住宅大樓(11層+)",4.0,26.4,-0.199,-0.1394,0.0403],[782,0,-6.41,-0.2024,83.2,13.6,0.175,304999,2770677,0,"大安路一段５２巷","華廈(10層以下)",16.0,42.2,-0.2305,-0.1928,0.0418],[783,1,-1.11,-0.0273,92.5,19.8,-0.052,305192,2770800,0,"大安路一段１９巷","華廈(10層以下)",11.0,54.9,-0.0003,0.0633,-0.0124],[784,0,-0.44,0.0903,135.4,19.6,0.647,305222,2770565,0,"忠孝東路四段７７巷","華廈(10層以下)",49.0,35.4,-0.036,0.0173,0.1544],[785,0,-3.5,-0.1297,109.3,13.9,0.222,304923,2770537,1,"忠孝東路四段","住宅大樓(11層+)",42.0,11.6,-0.2039,-0.1822,0.0531],[786,0,-1.46,0.048,109.9,15.7,0.283,305126,2770573,0,"大安路一段","住宅大樓(11層+)",2.0,38.1,0.0053,0.0969,0.0675],[787,0,-3.62,-0.0494,113.2,13.5,0.275,305070,2770472,0,"忠孝東路四段","住宅大樓(11層+)",13.0,13.9,-0.1082,-0.0323,0.0656],[788,0,-3.89,0.0846,124.4,13.4,0.303,305062,2770557,0,"忠孝東路四段４９巷","住宅大樓(11層+)",10.0,20.7,0.0308,0.0639,0.0723],[789,0,-1.44,0.1086,110.0,14.2,0.362,304989,2770473,0,"忠孝東路四段","住宅大樓(11層+)",15.0,58.2,0.0369,-0.0213,0.0865],[790,1,-7.25,-0.068,101.1,14.4,-0.102,305043,2770802,0,"復興南路一段１０７巷","華廈(10層以下)",32.0,29.5,-0.0494,-0.0497,-0.0243],[791,0,-3.39,-0.2009,86.2,14.1,0.25,305101,2770530,0,"忠孝東路四段","住宅大樓(11層+)",14.0,39.8,-0.2395,-0.194,0.0597],[792,0,1.3,0.6016,162.0,19.2,0.478,305276,2770598,0,"敦化南路一段１９０巷","華廈(10層以下)",53.0,55.5,0.492,0.5107,0.1142],[793,0,1.78,0.0102,90.0,19.4,0.485,305291,2770594,1,"忠孝東路四段１０１巷","華廈(10層以下)",53.0,55.5,-0.1037,-0.0775,0.116],[794,0,-0.48,-0.0602,91.4,19.5,0.492,305290,2770587,0,"忠孝東路四段１０１巷","華廈(10層以下)",53.0,55.5,-0.1612,-0.1372,0.1175],[795,0,2.97,-0.1562,89.6,19.5,0.49,305290,2770589,0,"忠孝東路四段１０１巷","華廈(10層以下)",57.0,53.7,-0.2666,-0.1892,0.117],[796,0,2.84,-0.1683,88.3,19.4,0.485,305292,2770595,0,"忠孝東路四段１０１巷","華廈(10層以下)",57.0,54.4,-0.2775,-0.1988,0.1158],[797,0,-1.86,0.1458,114.6,23.7,0.732,303948,2769809,0,"信義路三段３１巷","華廈(10層以下)",48.0,44.3,-0.0321,-0.0142,0.1749],[798,1,6.01,-0.0824,89.5,31.8,-0.049,304350,2769879,0,"建國南路一段２７９巷","住宅大樓(11層+)",41.0,25.6,-0.1255,-0.0908,-0.0117],[799,1,4.24,-0.0765,90.3,29.6,-0.052,304340,2769849,1,"建國南路一段２９１巷","住宅大樓(11層+)",41.0,27.1,-0.1224,-0.0707,-0.0123],[800,0,8.29,-0.0364,91.9,27.7,0.17,304081,2769869,0,"仁愛路三段２４巷","華廈(10層以下)",41.0,35.7,-0.0625,-0.0718,0.0407],[801,1,4.5,-0.0421,92.4,29.9,-0.052,304339,2769857,0,"建國南路一段","住宅大樓(11層+)",41.0,29.2,-0.0863,-0.0358,-0.0123],[802,0,0.05,0.2287,133.9,25.5,0.279,304227,2769827,0,"建國南路一段","住宅大樓(11層+)",49.0,10.4,0.0957,0.037,0.0667],[803,0,3.08,0.2604,108.0,29.0,0.257,304184,2769897,0,"建國南路一段２８６巷","華廈(10層以下)",48.0,75.5,0.2059,0.1564,0.0614],[804,0,-0.56,0.1538,122.5,25.2,0.281,304218,2769825,1,"建國南路一段","住宅大樓(11層+)",49.0,10.4,0.0291,-0.0443,0.0672],[805,0,-2.56,-0.4077,71.6,25.4,0.28,304231,2769824,0,"建國南路一段","住宅大樓(11層+)",49.0,24.1,-0.5146,-0.529,0.0668],[806,0,-0.41,0.166,119.2,25.2,0.281,304219,2769825,0,"建國南路一段","住宅大樓(11層+)",49.0,19.8,0.043,-0.037,0.0672],[807,0,0.08,0.2875,140.2,25.5,0.279,304226,2769829,1,"建國南路一段","住宅大樓(11層+)",49.0,13.3,0.1555,0.0944,0.0666],[808,0,-2.28,0.3343,139.2,25.2,0.281,304219,2769826,0,"建國南路一段","住宅大樓(11層+)",49.0,44.6,0.2272,0.2143,0.0671],[809,0,8.33,0.1705,112.9,27.7,0.171,304081,2769869,0,"仁愛路三段２４巷","華廈(10層以下)",41.0,36.3,0.1435,0.1357,0.0408],[810,0,-1.87,0.0366,85.2,25.2,0.28,304220,2769826,1,"建國南路一段","住宅大樓(11層+)",49.0,88.0,-0.0552,-0.1145,0.0669],[811,0,-0.06,0.1813,105.2,26.1,0.248,304235,2769743,0,"建國南路一段","住宅大樓(11層+)",45.0,70.0,0.0904,0.1332,0.0592],[812,0,-1.02,0.3625,157.5,23.3,0.817,303904,2769832,0,"新生南路一段","住宅大樓(11層+)",52.0,14.8,0.1157,0.1453,0.1953],[813,1,7.45,-0.1465,88.5,32.1,-0.047,304382,2769853,0,"建國南路一段２９１巷","住宅大樓(11層+)",41.0,26.7,-0.1767,-0.1315,-0.0112],[814,0,-3.83,0.3209,162.1,22.9,0.869,303869,2769834,0,"新生南路一段","住宅大樓(11層+)",52.0,17.8,0.0766,0.1184,0.2075],[815,0,3.2,-0.0887,89.1,26.4,0.416,304208,2769725,1,"新生南路一段１６１巷","華廈(10層以下)",45.0,59.5,-0.1811,-0.145,0.0993],[816,1,5.88,0.0348,109.0,30.2,-0.051,304341,2769860,0,"建國南路一段２９１巷","住宅大樓(11層+)",41.0,24.9,-0.0036,0.0699,-0.0123],[817,1,6.33,0.0782,111.3,30.9,-0.049,304361,2769853,0,"建國南路一段２９１巷","住宅大樓(11層+)",41.0,27.0,0.0463,0.1033,-0.0118],[818,0,0.65,0.239,141.9,25.2,0.28,304219,2769827,0,"建國南路一段","住宅大樓(11層+)",49.0,12.2,0.122,0.075,0.0669],[819,0,4.07,0.1381,107.0,29.0,0.257,304185,2769897,0,"建國南路一段２８６巷","華廈(10層以下)",48.0,64.9,0.0895,0.0729,0.0615],[820,0,3.11,0.1195,111.1,26.2,0.788,303886,2769732,0,"新生南路一段１６１巷","華廈(10層以下)",44.0,57.4,-0.0595,-0.03,0.1882],[821,1,8.62,-0.0002,103.9,33.3,-0.043,304376,2769878,0,"建國南路一段２７９巷","住宅大樓(11層+)",41.0,24.9,-0.0355,0.019,-0.0104],[822,1,8.24,0.0304,107.9,33.3,-0.044,304376,2769878,0,"建國南路一段２７９巷","住宅大樓(11層+)",41.0,24.9,-0.0087,0.0337,-0.0104],[823,1,5.55,0.0253,108.7,30.2,-0.051,304340,2769861,0,"建國南路一段２７９巷","住宅大樓(11層+)",41.0,25.3,-0.0178,0.0463,-0.0123],[824,1,7.06,0.0103,106.6,31.8,-0.048,304376,2769854,1,"建國南路一段２９１巷","住宅大樓(11層+)",41.0,24.9,-0.0322,0.018,-0.0113],[825,0,3.87,-0.0584,97.8,29.5,0.254,304158,2769914,0,"建國南路一段２７０巷","華廈(10層以下)",44.0,38.9,-0.1132,-0.0755,0.0607],[826,0,-1.71,0.3585,160.0,22.9,0.868,303870,2769834,0,"新生南路一段","住宅大樓(11層+)",52.0,12.9,0.0911,0.1204,0.2073],[827,1,6.11,0.0857,114.7,31.0,-0.051,304338,2769875,0,"建國南路一段２７９巷","住宅大樓(11層+)",41.0,25.3,0.0467,0.0988,-0.0123],[828,0,0.74,0.28,150.1,25.5,0.279,304227,2769829,0,"建國南路一段","住宅大樓(11層+)",49.0,12.1,0.1544,0.101,0.0667],[829,0,0.37,0.2932,146.0,25.2,0.281,304218,2769826,0,"建國南路一段","住宅大樓(11層+)",49.0,19.8,0.1744,0.1094,0.067],[830,0,-1.32,-0.0667,112.5,25.5,0.279,304227,2769827,0,"建國南路一段","住宅大樓(11層+)",49.0,31.4,-0.1773,-0.2036,0.0667],[831,0,0.26,0.256,152.1,25.2,0.28,304220,2769826,0,"建國南路一段","住宅大樓(11層+)",49.0,13.3,0.1344,0.0301,0.0669],[832,1,6.57,0.0604,117.9,31.4,-0.048,304371,2769853,0,"建國南路一段２９１巷","住宅大樓(11層+)",41.0,24.9,0.0168,0.0291,-0.0115],[833,0,0.69,0.3034,155.0,25.5,0.279,304227,2769829,0,"建國南路一段","住宅大樓(11層+)",49.0,20.5,0.182,0.0712,0.0667],[834,1,5.13,-0.0906,99.3,29.9,-0.052,304339,2769856,0,"建國南路一段","住宅大樓(11層+)",41.0,29.2,-0.129,-0.1111,-0.0123],[835,0,0.87,0.2864,158.3,25.5,0.279,304226,2769827,0,"建國南路一段","住宅大樓(11層+)",49.0,14.3,0.1567,0.069,0.0667],[836,0,-0.19,0.0516,120.3,25.6,0.281,304230,2769751,0,"建國南路一段","住宅大樓(11層+)",45.0,41.2,-0.0552,-0.0269,0.0671],[837,0,-2.05,0.2146,151.3,25.2,0.281,304219,2769825,1,"建國南路一段","住宅大樓(11層+)",49.0,24.1,0.1111,0.0716,0.0671],[838,0,0.26,-0.014,111.6,26.0,0.253,304234,2769742,0,"建國南路一段","住宅大樓(11層+)",45.0,43.2,-0.1131,-0.0778,0.0605],[839,0,-1.09,0.2486,119.6,25.2,0.28,304219,2769827,1,"建國南路一段","住宅大樓(11層+)",49.0,88.0,0.1589,0.0729,0.067],[840,1,6.46,-0.0267,107.6,31.4,-0.048,304372,2769852,0,"建國南路一段２９１巷","住宅大樓(11層+)",41.0,24.9,-0.0675,-0.0623,-0.0115],[841,1,6.41,0.0714,118.3,31.4,-0.051,304338,2769880,0,"建國南路一段２７９巷","住宅大樓(11層+)",41.0,26.6,0.0307,0.0478,-0.0121],[842,0,-1.24,0.2796,151.5,25.2,0.281,304218,2769826,0,"建國南路一段","住宅大樓(11層+)",49.0,45.1,0.1858,0.163,0.067],[843,1,9.16,-0.0272,109.1,33.6,-0.042,304383,2769875,0,"建國南路一段２７９巷","住宅大樓(11層+)",41.0,27.0,-0.0643,-0.0183,-0.01],[844,1,6.74,0.0303,115.5,31.4,-0.051,304337,2769882,0,"建國南路一段２７９巷","住宅大樓(11層+)",41.0,26.6,-0.0012,0.0408,-0.0121],[845,0,0.16,0.0618,123.0,25.7,0.285,304229,2769745,0,"建國南路一段","住宅大樓(11層+)",45.0,41.2,-0.0331,0.0127,0.068],[846,1,5.6,0.2353,154.4,30.2,-0.052,304339,2769861,0,"建國南路一段","住宅大樓(11層+)",41.0,8.1,0.1965,0.2209,-0.0123],[847,0,1.18,0.2174,151.7,25.5,0.279,304227,2769827,0,"建國南路一段","住宅大樓(11層+)",49.0,12.2,0.0963,0.0314,0.0667],[848,1,5.92,-0.0433,105.4,30.2,-0.051,304340,2769862,0,"建國南路一段３０７巷","住宅大樓(11層+)",41.0,32.1,-0.0763,-0.0192,-0.0123],[849,2,-4.82,-0.037,88.8,15.5,-0.32,304839,2770744,0,"復興南路一段","住宅大樓(11層+)",35.0,50.7,0.0304,0.0679,-0.0765],[850,2,-5.85,-0.1463,90.5,15.1,-0.206,304926,2770788,0,"復興南路一段７９巷","住宅大樓(11層+)",44.0,23.5,-0.1277,-0.0578,-0.0491],[851,1,-4.98,-0.0477,95.0,14.7,-0.162,304900,2770747,0,"復興南路一段","住宅大樓(11層+)",15.0,18.0,-0.0077,0.0456,-0.0388],[852,1,-4.72,0.0235,85.6,14.1,0.093,304899,2770671,0,"復興南路一段","住宅大樓(11層+)",34.0,78.9,-0.0082,0.036,0.0223],[853,1,-4.93,-0.0343,96.2,14.7,-0.162,304899,2770747,0,"復興南路一段","住宅大樓(11層+)",15.0,18.6,0.0049,0.0593,-0.0388],[854,2,-4.27,-0.1883,79.2,16.1,-0.347,304856,2770829,0,"復興南路一段","住宅大樓(11層+)",12.0,24.7,-0.098,0.026,-0.083],[855,1,-4.67,0.141,120.0,13.8,0.078,304895,2770579,0,"復興南路一段","住宅大樓(11層+)",42.0,28.6,0.091,0.1136,0.0185],[856,1,-5.31,-0.0044,98.2,14.1,0.1,304901,2770670,0,"復興南路一段","住宅大樓(11層+)",34.0,39.7,-0.046,0.0037,0.0239],[857,1,-3.62,-0.0002,108.4,14.9,0.059,304829,2770647,0,"復興南路一段","華廈(10層以下)",45.0,12.9,-0.011,0.0058,0.0141],[858,2,-5.08,-0.2494,76.3,15.6,-0.321,304846,2770760,0,"復興南路一段","住宅大樓(11層+)",35.0,36.0,-0.1856,-0.1434,-0.0767],[859,2,-5.74,-0.2213,75.7,15.5,-0.251,304924,2770806,0,"復興南路一段７９巷","住宅大樓(11層+)",44.0,42.8,-0.1754,-0.1703,-0.0598],[860,2,-4.64,-0.1592,79.2,15.5,-0.314,304838,2770742,0,"復興南路一段","住宅大樓(11層+)",35.0,50.7,-0.0978,-0.0482,-0.0751],[861,2,-9.23,-0.2006,94.9,16.2,-0.325,304801,2770788,0,"安東街３５巷","華廈(10層以下)",44.0,15.8,-0.117,-0.1241,-0.0777],[862,1,-3.95,0.0128,108.5,14.6,-0.155,304897,2770744,0,"復興南路一段","住宅大樓(11層+)",15.0,17.2,0.0588,0.1249,-0.0369],[863,1,-3.85,-0.0903,97.5,14.1,0.112,304898,2770647,0,"復興南路一段","住宅大樓(11層+)",34.0,38.0,-0.1285,-0.0612,0.0267],[864,1,-2.4,-0.0688,108.7,14.9,0.059,304829,2770647,0,"復興南路一段","華廈(10層以下)",45.0,12.9,-0.0733,-0.0375,0.014],[865,2,-4.71,-0.1613,85.6,15.5,-0.251,304923,2770806,1,"復興南路一段７９巷","住宅大樓(11層+)",44.0,42.8,-0.1044,-0.0933,-0.06],[866,1,-6.65,-0.0464,92.7,14.3,0.005,304939,2770732,0,"復興南路一段１０７巷","華廈(10層以下)",32.0,38.3,-0.0512,-0.0411,0.0011],[867,1,-4.83,-0.0357,120.0,14.9,0.059,304828,2770647,0,"復興南路一段","華廈(10層以下)",45.0,16.6,-0.0231,0.0496,0.0141],[868,1,-2.59,0.0098,116.6,14.9,0.058,304828,2770647,0,"復興南路一段","華廈(10層以下)",45.0,12.9,0.01,0.0345,0.0138],[869,2,-3.15,-0.2804,78.9,16.1,-0.347,304858,2770827,0,"復興南路一段","住宅大樓(11層+)",12.0,20.1,-0.1834,-0.0431,-0.0829],[870,1,-4.97,-0.1871,102.5,14.9,0.058,304828,2770647,0,"復興南路一段","華廈(10層以下)",45.0,16.6,-0.1707,-0.1073,0.0139],[871,1,-4.86,-0.2306,98.3,14.9,0.056,304829,2770646,1,"復興南路一段","華廈(10層以下)",45.0,17.3,-0.2164,-0.1453,0.0135],[872,2,-5.7,-0.0515,92.0,15.3,-0.179,304982,2770819,0,"復興南路一段１０７巷","華廈(10層以下)",14.0,36.5,-0.0095,0.0289,-0.0426],[873,2,-3.47,-0.2671,80.2,16.1,-0.347,304856,2770827,0,"復興南路一段","住宅大樓(11層+)",13.0,22.1,-0.176,-0.0309,-0.083],[874,1,-4.16,-0.1457,94.1,14.7,-0.166,304898,2770747,0,"復興南路一段","住宅大樓(11層+)",15.0,15.8,-0.1033,-0.0252,-0.0396],[875,2,-3.65,-0.2527,82.3,16.1,-0.347,304857,2770830,0,"復興南路一段","住宅大樓(11層+)",13.0,18.2,-0.1599,-0.0155,-0.0829],[876,1,-5.17,-0.0665,117.4,14.9,0.058,304828,2770647,0,"復興南路一段","華廈(10層以下)",45.0,16.6,-0.0585,0.0195,0.0138],[877,1,-4.99,-0.1712,96.3,14.9,0.058,304829,2770647,1,"復興南路一段","華廈(10層以下)",45.0,37.4,-0.1555,-0.0648,0.0139],[878,2,-7.07,-0.0915,94.1,16.4,-0.244,304745,2770800,0,"安東街","華廈(10層以下)",44.0,21.2,-0.0448,-0.074,-0.0584],[879,1,-3.99,-0.0372,89.2,14.4,-0.077,304909,2770733,0,"復興南路一段","住宅大樓(11層+)",15.0,52.5,-0.0043,0.0079,-0.0183],[880,2,-7.25,-0.1669,90.1,15.2,-0.215,304931,2770796,0,"復興南路一段７９巷","住宅大樓(11層+)",44.0,54.4,-0.1137,-0.0511,-0.0513],[881,2,-4.91,-0.1534,105.4,15.5,-0.25,304919,2770802,0,"復興南路一段７９巷","住宅大樓(11層+)",44.0,15.4,-0.1233,-0.0259,-0.0597],[882,2,-4.36,-0.048,107.1,15.5,-0.308,304855,2770762,0,"復興南路一段","住宅大樓(11層+)",35.0,33.6,0.0136,0.0791,-0.0736],[883,1,-2.72,0.0256,124.4,14.9,0.059,304828,2770647,0,"復興南路一段","華廈(10層以下)",45.0,17.1,0.0164,0.0603,0.014],[884,1,-2.85,0.0277,126.5,14.9,0.057,304828,2770646,0,"復興南路一段","華廈(10層以下)",45.0,12.9,0.0196,0.0556,0.0135],[885,2,-6.54,-0.2318,84.6,15.5,-0.311,304853,2770762,0,"復興南路一段","住宅大樓(11層+)",35.0,63.8,-0.1429,-0.0713,-0.0743],[886,2,-7.05,-0.1146,101.7,15.9,-0.337,304831,2770791,0,"安東街","華廈(10層以下)",44.0,12.0,-0.0558,-0.0593,-0.0806],[887,2,-6.28,-0.0973,97.6,15.5,-0.319,304839,2770743,0,"復興南路一段","住宅大樓(11層+)",35.0,63.8,-0.01,0.0816,-0.0763],[888,1,-2.63,0.1133,139.2,14.9,0.058,304828,2770647,0,"復興南路一段","華廈(10層以下)",45.0,12.9,0.0994,0.1491,0.0138],[889,2,-3.51,-0.3199,80.0,16.1,-0.347,304857,2770825,0,"復興南路一段","住宅大樓(11層+)",13.0,22.0,-0.2298,-0.0863,-0.083],[890,1,-3.94,-0.173,89.3,14.4,-0.095,304900,2770733,0,"復興南路一段","住宅大樓(11層+)",15.0,35.8,-0.1493,-0.0868,-0.0226],[891,2,-4.11,-0.2042,90.5,15.5,-0.315,304850,2770761,0,"復興南路一段","住宅大樓(11層+)",35.0,38.2,-0.144,-0.0717,-0.0753],[892,1,-2.63,0.1386,142.8,14.9,0.056,304827,2770646,0,"復興南路一段","華廈(10層以下)",45.0,12.9,0.1253,0.1752,0.0133],[893,1,-3.77,0.0417,118.8,13.7,0.109,304905,2770580,0,"復興南路一段","住宅大樓(11層+)",42.0,38.6,-0.0145,0.0451,0.0259],[894,2,-4.41,-0.1689,92.6,15.5,-0.309,304854,2770761,0,"復興南路一段","住宅大樓(11層+)",35.0,38.2,-0.1031,-0.0485,-0.0737],[895,1,-7.45,0.1487,109.5,14.4,-0.01,304937,2770737,0,"復興南路一段１０７巷","住宅大樓(11層+)",49.0,91.8,0.1645,0.1176,-0.0024],[896,2,-4.21,-0.2448,87.5,15.5,-0.315,304851,2770762,0,"復興南路一段","住宅大樓(11層+)",35.0,36.0,-0.1833,-0.1138,-0.0753],[897,2,-4.95,-0.021,106.2,15.2,-0.214,304931,2770796,0,"復興南路一段７９巷","住宅大樓(11層+)",44.0,42.9,0.0117,0.0572,-0.0512],[898,1,-8.07,0.1616,136.2,14.4,-0.006,304938,2770737,0,"復興南路一段１０７巷","住宅大樓(11層+)",49.0,44.2,0.1638,0.2265,-0.0015],[899,1,-4.64,0.194,154.7,14.9,0.034,304840,2770632,0,"復興南路一段","住宅大樓(11層+)",55.0,12.0,0.164,0.0361,0.0081],[900,1,-4.64,0.1982,155.7,14.9,0.032,304840,2770631,0,"復興南路一段","住宅大樓(11層+)",55.0,11.4,0.1683,0.0401,0.0077],[901,1,-3.56,0.0952,126.3,13.8,0.091,304897,2770581,0,"復興南路一段","住宅大樓(11層+)",42.0,38.6,0.058,0.0296,0.0218],[902,1,-4.68,0.1522,146.1,14.9,0.034,304841,2770632,0,"復興南路一段","住宅大樓(11層+)",55.0,14.7,0.1249,-0.0051,0.0081],[903,2,-7.25,0.0436,123.6,15.6,-0.257,304785,2770749,1,"安東街３５巷","華廈(10層以下)",44.0,11.3,0.0957,-0.0863,-0.0613],[904,2,-2.91,-0.2456,84.5,16.1,-0.347,304857,2770826,0,"復興南路一段","住宅大樓(11層+)",13.0,32.0,-0.1471,-0.0895,-0.083],[905,2,-9.23,-0.0819,116.8,16.2,-0.327,304802,2770788,1,"安東街３５巷","華廈(10層以下)",44.0,13.6,0.0031,-0.0908,-0.0781],[906,1,-2.21,0.0644,128.1,14.9,0.045,304833,2770640,0,"復興南路一段","華廈(10層以下)",45.0,23.8,0.068,0.0286,0.0109],[907,1,-4.5,0.1991,156.9,14.9,0.035,304842,2770632,1,"復興南路一段","住宅大樓(11層+)",55.0,11.3,0.165,0.0465,0.0083],[908,1,-2.34,0.1289,143.6,14.9,0.056,304827,2770646,0,"復興南路一段","華廈(10層以下)",45.0,12.9,0.1257,0.0784,0.0133],[909,2,-11.92,0.2368,154.9,15.9,-0.256,304770,2770766,0,"安東街","住宅大樓(11層+)",56.0,26.2,0.275,0.0042,-0.0611],[910,1,-6.76,0.171,162.9,14.9,0.035,304841,2770633,0,"復興南路一段","住宅大樓(11層+)",55.0,16.5,0.1507,0.0789,0.0084],[911,2,-11.69,0.3115,168.1,15.9,-0.253,304769,2770766,1,"安東街","住宅大樓(11層+)",56.0,26.8,0.3436,0.0855,-0.0603],[912,2,-11.81,0.2684,160.6,15.9,-0.254,304768,2770768,0,"安東街","住宅大樓(11層+)",56.0,26.2,0.3034,0.0438,-0.0606],[913,1,-4.83,0.0943,139.2,14.9,0.036,304843,2770632,0,"復興南路一段","住宅大樓(11層+)",55.0,11.3,0.0683,-0.0707,0.0086],[914,1,-4.87,0.1209,142.8,14.9,0.035,304842,2770632,0,"復興南路一段","住宅大樓(11層+)",55.0,11.3,0.096,-0.0456,0.0085],[915,2,-4.82,0.0158,126.2,15.4,-0.23,304931,2770803,0,"復興南路一段７９巷","住宅大樓(11層+)",44.0,15.4,0.0535,0.0913,-0.0548],[916,1,-7.09,0.0199,135.9,14.9,0.035,304841,2770632,0,"復興南路一段","住宅大樓(11層+)",55.0,19.8,0.01,-0.0826,0.0082],[917,2,-9.43,0.3081,157.0,15.9,-0.261,304771,2770768,0,"安東街","住宅大樓(11層+)",56.0,21.4,0.3281,0.0288,-0.0622],[918,2,-9.53,0.3203,160.2,15.9,-0.254,304770,2770766,0,"安東街","住宅大樓(11層+)",56.0,18.8,0.34,0.0353,-0.0608],[919,1,-4.81,0.0076,125.0,14.9,0.036,304842,2770632,0,"復興南路一段","住宅大樓(11層+)",55.0,15.9,-0.0161,-0.1541,0.0085],[920,1,-4.83,0.0029,125.0,14.9,0.034,304841,2770632,0,"復興南路一段","住宅大樓(11層+)",55.0,14.7,-0.0209,-0.16,0.0082],[921,1,-4.85,-0.006,125.0,14.9,0.036,304842,2770633,0,"復興南路一段","住宅大樓(11層+)",55.0,12.7,-0.0307,-0.1711,0.0085],[922,1,-4.37,0.2322,159.5,14.9,0.034,304841,2770632,1,"復興南路一段","住宅大樓(11層+)",55.0,15.9,0.1976,0.0873,0.0082],[923,2,-4.64,-0.2247,87.1,15.5,-0.248,304925,2770805,0,"復興南路一段７９巷","住宅大樓(11層+)",44.0,42.9,-0.168,-0.194,-0.0593],[924,2,-9.28,0.3635,169.1,15.9,-0.258,304770,2770768,0,"安東街","住宅大樓(11層+)",56.0,18.8,0.3775,0.0931,-0.0616],[925,1,-4.56,0.2577,164.8,14.9,0.036,304842,2770633,0,"復興南路一段","住宅大樓(11層+)",55.0,12.7,0.2257,0.1038,0.0085],[926,0,-4.01,0.0865,95.5,19.8,0.372,304971,2769255,0,"大安路二段１３２巷","華廈(10層以下)",40.0,45.0,-0.0101,-0.0695,0.0889],[927,1,-5.1,-0.1484,94.1,19.0,0.079,304889,2769273,0,"復興南路二段","住宅大樓(11層+)",51.0,28.1,-0.1747,-0.1891,0.0188],[928,1,-5.0,-0.1001,99.5,19.0,0.078,304887,2769272,0,"復興南路二段","住宅大樓(11層+)",51.0,27.6,-0.1291,-0.1349,0.0186],[929,0,-8.41,-0.1135,97.9,18.9,0.327,305087,2769455,0,"大安路二段","住宅大樓(11層+)",47.0,17.5,-0.2354,-0.1264,0.078],[930,0,-8.31,-0.1023,99.8,18.9,0.327,305086,2769456,1,"大安路二段","住宅大樓(11層+)",47.0,16.9,-0.2271,-0.1085,0.078],[931,1,-1.59,0.0975,117.8,19.3,0.044,304874,2769315,0,"復興南路二段","住宅大樓(11層+)",51.0,17.6,0.0522,-0.0237,0.0104],[932,0,-5.89,0.1308,116.6,19.0,0.323,305089,2769464,0,"大安路二段","住宅大樓(11層+)",47.0,14.2,-0.0062,0.0201,0.0772],[933,0,-4.9,0.3115,128.0,19.8,0.481,305003,2769243,0,"大安路二段１２２巷","華廈(10層以下)",48.0,31.3,0.1796,0.1102,0.115],[934,0,-5.85,0.1202,113.5,18.9,0.327,305088,2769453,0,"大安路二段","住宅大樓(11層+)",47.0,19.3,-0.0192,-0.0044,0.0781],[935,1,-0.57,-0.1352,81.0,18.9,0.068,304874,2769273,1,"復興南路二段","住宅大樓(11層+)",16.0,36.4,-0.1542,-0.0539,0.0163],[936,0,-7.17,0.2966,128.9,19.9,0.504,304994,2769232,0,"大安路二段１２２巷","華廈(10層以下)",48.0,45.0,0.1787,0.1617,0.1205],[937,1,-1.49,-0.1538,81.3,19.2,0.038,304908,2769364,0,"瑞安街","華廈(10層以下)",36.0,42.1,-0.1666,-0.1404,0.009],[938,1,1.67,-0.075,97.5,19.2,0.063,304902,2769318,0,"瑞安街２３巷","華廈(10層以下)",42.0,29.8,-0.0743,-0.0148,0.0151],[939,0,-4.95,0.0363,113.0,19.0,0.322,305091,2769465,0,"大安路二段","住宅大樓(11層+)",47.0,13.0,-0.0873,-0.0417,0.0769],[940,1,-0.9,0.0632,114.9,19.0,0.079,304890,2769273,0,"復興南路二段","住宅大樓(11層+)",39.0,19.9,0.0348,0.055,0.0189],[941,1,-4.06,-0.1148,103.7,19.0,0.078,304889,2769273,0,"復興南路二段","住宅大樓(11層+)",51.0,28.1,-0.1303,-0.1263,0.0187],[942,0,-4.51,0.3469,138.3,20.3,0.357,305087,2769392,0,"大安路二段","住宅大樓(11層+)",52.0,56.3,0.2256,-0.0277,0.0852],[943,1,2.47,0.0723,105.7,26.6,0.024,305189,2769173,1,"敦化南路二段６３巷","華廈(10層以下)",33.0,29.0,0.0668,0.0325,0.0058],[944,1,0.84,-0.101,90.2,19.1,0.053,304867,2769292,0,"復興南路二段","住宅大樓(11層+)",16.0,34.8,-0.1073,0.0187,0.0127],[945,1,-4.15,-0.2202,95.0,19.0,0.078,304890,2769274,0,"復興南路二段","住宅大樓(11層+)",51.0,23.7,-0.236,-0.2235,0.0187],[946,0,-6.69,0.3978,157.9,20.3,0.357,305087,2769392,0,"大安路二段","住宅大樓(11層+)",52.0,59.1,0.287,0.1343,0.0852],[947,0,-4.92,-0.1594,83.2,20.8,0.346,305085,2769258,0,"大安路二段","華廈(10層以下)",40.0,54.1,-0.2221,-0.1839,0.0826],[948,0,-6.65,0.4037,159.0,20.3,0.357,305087,2769391,0,"大安路二段","住宅大樓(11層+)",52.0,59.1,0.2918,0.1413,0.0853],[949,0,-6.14,0.2671,133.4,19.9,0.503,304993,2769232,1,"大安路二段１２２巷","華廈(10層以下)",48.0,45.0,0.1602,0.1595,0.1201],[950,0,-5.07,0.0549,115.6,18.9,0.327,305088,2769455,0,"大安路二段","住宅大樓(11層+)",47.0,12.7,-0.071,-0.0206,0.078],[951,1,-1.75,0.0406,116.5,19.0,0.079,304890,2769274,0,"復興南路二段","住宅大樓(11層+)",51.0,17.8,0.0068,-0.0764,0.0188],[952,1,-1.7,0.1445,137.0,19.0,0.079,304889,2769273,0,"復興南路二段","住宅大樓(11層+)",51.0,11.3,0.0921,0.046,0.0188],[953,1,-8.12,0.377,156.5,19.0,0.078,304888,2769273,0,"大安路二段","住宅大樓(11層+)",52.0,58.7,0.3247,0.1606,0.0187],[954,0,-7.69,-0.0606,110.5,19.0,0.323,305088,2769464,0,"大安路二段","住宅大樓(11層+)",47.0,17.2,-0.1729,-0.0611,0.0772],[955,0,-5.12,0.14,120.0,18.9,0.327,305088,2769453,0,"大安路二段","住宅大樓(11層+)",47.0,26.9,0.0104,0.0015,0.0782],[956,1,3.03,0.0273,114.6,20.5,0.118,304877,2769458,0,"復興南路二段","住宅大樓(11層+)",39.0,19.9,-0.0287,0.0415,0.0282],[957,1,-1.99,0.1352,134.0,19.0,0.077,304888,2769274,0,"復興南路二段","住宅大樓(11層+)",51.0,11.3,0.0906,0.0261,0.0185],[958,1,-2.02,0.1486,135.6,19.0,0.077,304888,2769274,0,"復興南路二段","住宅大樓(11層+)",51.0,11.3,0.1049,0.0381,0.0185],[959,0,-7.69,0.018,115.8,18.9,0.327,305088,2769454,0,"大安路二段","住宅大樓(11層+)",47.0,25.1,-0.094,-0.0085,0.0781],[960,1,-7.68,0.3475,152.7,19.0,0.079,304888,2769272,0,"大安路二段","住宅大樓(11層+)",52.0,61.5,0.2856,0.1401,0.0189],[961,1,-1.95,0.1596,137.6,19.0,0.078,304889,2769274,1,"復興南路二段","住宅大樓(11層+)",51.0,11.3,0.1139,0.0516,0.0185],[962,0,-1.47,-0.0753,89.5,20.0,0.312,305110,2769471,0,"大安路二段１５巷","華廈(10層以下)",35.0,44.0,-0.1618,-0.1725,0.0745],[963,1,-0.73,-0.0967,94.7,19.0,0.079,304890,2769273,0,"復興南路二段","住宅大樓(11層+)",27.0,26.2,-0.1172,-0.0598,0.019],[964,1,-4.22,0.0798,128.1,19.0,0.079,304888,2769272,1,"復興南路二段","住宅大樓(11層+)",51.0,28.3,0.0549,0.0612,0.0188],[965,1,-1.88,0.1602,138.1,19.0,0.08,304890,2769272,0,"復興南路二段","住宅大樓(11層+)",51.0,11.3,0.1122,0.0544,0.019],[966,1,-4.11,-0.0956,108.3,19.0,0.079,304888,2769272,0,"復興南路二段","住宅大樓(11層+)",51.0,27.6,-0.1235,-0.1087,0.0188],[967,1,-1.73,0.2337,149.6,19.0,0.078,304888,2769273,0,"復興南路二段","住宅大樓(11層+)",51.0,11.3,0.1826,0.1344,0.0185],[968,1,-4.15,0.138,136.6,19.0,0.078,304888,2769273,0,"復興南路二段","住宅大樓(11層+)",51.0,27.7,0.1112,0.1236,0.0187],[969,1,0.0,-0.0757,95.0,19.1,0.073,304865,2769263,0,"復興南路二段","住宅大樓(11層+)",16.0,39.5,-0.0857,0.0053,0.0175],[970,0,-3.56,-0.1907,95.2,21.3,0.335,305128,2769422,0,"大安路二段","華廈(10層以下)",43.0,33.9,-0.277,-0.131,0.08],[971,0,-6.86,0.3661,155.6,20.3,0.358,305086,2769392,0,"大安路二段","住宅大樓(11層+)",52.0,69.4,0.2501,0.0641,0.0855],[972,1,-1.73,0.142,139.3,19.0,0.078,304889,2769273,0,"復興南路二段","住宅大樓(11層+)",51.0,17.8,0.0924,0.028,0.0187],[973,0,-2.82,0.0316,105.0,20.9,0.346,305086,2769268,0,"大安路二段","華廈(10層以下)",40.0,39.3,-0.0577,-0.0518,0.0827],[974,1,-4.42,-0.0214,123.5,19.0,0.078,304889,2769274,0,"復興南路二段","住宅大樓(11層+)",51.0,23.8,-0.0456,-0.0332,0.0186],[975,0,-5.81,0.0256,127.9,21.3,0.334,305139,2769436,0,"大安路二段","住宅大樓(11層+)",47.0,17.2,-0.097,0.0487,0.0797],[976,0,-5.15,-0.0803,96.1,20.8,0.346,305085,2769259,0,"大安路二段","華廈(10層以下)",40.0,54.1,-0.1526,-0.0914,0.0827],[977,0,-5.25,0.1317,133.0,18.9,0.327,305087,2769455,0,"大安路二段","住宅大樓(11層+)",47.0,13.4,-0.0044,0.0556,0.078],[978,0,-6.58,0.2176,140.8,19.8,0.48,305003,2769243,0,"大安路二段１２２巷","華廈(10層以下)",48.0,35.4,0.1063,0.1538,0.1147],[979,0,-7.07,0.3374,151.5,20.3,0.355,305088,2769392,0,"大安路二段","住宅大樓(11層+)",52.0,67.1,0.2261,0.0422,0.0849],[980,0,-4.23,0.0283,105.3,24.0,0.351,305174,2769371,0,"大安路二段３巷","住宅大樓(11層+)",49.0,88.7,-0.1229,-0.1448,0.0839],[981,1,1.93,0.0963,126.3,19.9,-0.002,304874,2769395,0,"復興南路二段","住宅大樓(11層+)",31.0,23.1,0.0753,0.1449,-0.0004],[982,1,-1.7,0.1853,150.3,19.0,0.079,304890,2769274,0,"復興南路二段","住宅大樓(11層+)",51.0,11.3,0.131,0.0893,0.0188],[983,0,-2.48,-0.0335,99.9,21.0,0.345,305087,2769263,0,"大安路二段","華廈(10層以下)",40.0,39.0,-0.1114,-0.0942,0.0824],[984,1,0.89,0.0257,118.2,19.2,0.134,304898,2769221,0,"復興南路二段１１１巷","華廈(10層以下)",35.0,21.0,0.0173,0.1058,0.0319],[985,0,-7.38,0.025,129.5,18.9,0.327,305086,2769454,1,"大安路二段","住宅大樓(11層+)",47.0,17.5,-0.0838,0.0284,0.0781],[986,0,-7.27,-0.0412,121.8,18.9,0.327,305086,2769454,1,"大安路二段","住宅大樓(11層+)",47.0,17.5,-0.1528,-0.0335,0.0782],[987,0,-4.86,0.1023,132.4,18.9,0.327,305086,2769454,1,"大安路二段","住宅大樓(11層+)",47.0,12.4,-0.0268,0.0198,0.0781],[988,0,-1.03,-0.0518,99.0,20.1,0.311,305112,2769470,0,"大安路二段１５巷","華廈(10層以下)",35.0,42.6,-0.1331,-0.1439,0.0744],[989,0,-2.73,0.1226,119.0,21.8,0.335,305121,2769400,0,"大安路二段","華廈(10層以下)",44.0,60.1,0.055,0.0793,0.08],[990,1,0.5,-0.044,102.4,18.9,0.068,304874,2769273,0,"復興南路二段","住宅大樓(11層+)",16.0,36.4,-0.0508,0.0453,0.0163],[991,0,-3.33,-0.0129,104.4,19.7,0.433,304975,2769241,0,"大安路二段１３２巷","華廈(10層以下)",39.0,31.8,-0.1131,-0.0873,0.1034],[992,0,-3.37,-0.1238,91.3,19.9,0.427,305017,2769230,0,"瑞安街２３巷","華廈(10層以下)",36.0,38.4,-0.2177,-0.1885,0.1019],[993,1,-0.66,0.0775,132.4,19.3,0.043,304875,2769315,0,"復興南路二段","住宅大樓(11層+)",51.0,17.5,0.0482,-0.0395,0.0104],[994,2,8.63,-0.0147,76.2,41.3,-0.945,305583,2767832,0,"臥龍街","住宅大樓(11層+)",48.0,86.6,0.2043,0.146,-0.2257],[995,2,11.58,-0.4474,71.4,42.7,-0.941,305569,2767784,0,"臥龍街","華廈(10層以下)",45.0,36.1,-0.1968,-0.1013,-0.2249],[996,0,1.05,0.2939,118.3,26.8,0.256,305686,2770020,0,"安和路一段","住宅大樓(11層+)",40.0,43.1,0.1812,0.0585,0.0613],[997,0,-5.21,0.066,86.7,17.5,0.153,306083,2769789,0,"信義路四段２６５巷","華廈(10層以下)",38.0,64.6,0.0153,0.0781,0.0365],[998,0,0.6,-0.0217,92.9,25.7,0.202,305738,2770042,1,"仁愛路四段","住宅大樓(11層+)",17.0,21.0,-0.1097,-0.1232,0.0482],[999,0,2.45,0.275,117.0,26.5,0.209,305665,2770122,0,"仁愛路四段","住宅大樓(11層+)",36.0,42.7,0.1684,0.0897,0.0499],[1000,0,0.8,0.1218,108.8,25.8,0.207,305728,2770045,0,"仁愛路四段","住宅大樓(11層+)",17.0,18.6,0.0296,0.0222,0.0494],[1001,0,0.76,0.0443,92.7,21.6,0.379,305658,2769660,0,"信義路四段１９９巷","華廈(10層以下)",36.0,46.4,-0.0667,-0.024,0.0906],[1002,0,-2.0,0.1382,107.4,15.2,0.277,305956,2769628,0,"信義路四段２６５巷","華廈(10層以下)",38.0,41.2,0.083,0.1852,0.066],[1003,0,1.13,0.1161,102.7,21.5,0.268,305653,2769611,1,"信義路四段１９９巷","住宅大樓(11層+)",35.0,65.5,0.0526,0.2022,0.0639],[1004,0,-4.73,0.0135,91.8,17.0,0.292,306034,2769758,0,"信義路四段２６５巷","華廈(10層以下)",17.0,36.5,-0.0623,0.002,0.0697],[1005,0,2.56,0.0378,104.7,27.4,0.259,305670,2770036,0,"仁愛路四段","住宅大樓(11層+)",15.0,12.6,-0.0708,-0.0585,0.0618],[1006,0,-4.89,0.1213,89.2,20.0,0.203,305944,2769801,0,"仁愛路四段３００巷","無電梯公寓",38.0,36.6,0.0206,-0.0308,0.0484],[1007,0,0.35,0.3301,128.5,25.8,0.25,305727,2769964,0,"安和路一段","住宅大樓(11層+)",38.0,33.5,0.219,0.1209,0.0597],[1008,1,-1.33,-0.0748,92.0,22.9,0.059,305955,2769979,0,"仁愛路四段３００巷","華廈(10層以下)",37.0,15.3,-0.1137,-0.035,0.014],[1009,0,-3.24,-0.0509,91.9,14.5,0.204,306077,2769625,0,"信義路四段２６５巷","華廈(10層以下)",26.0,27.8,-0.0829,0.0311,0.0487],[1010,0,-2.49,0.0551,93.0,20.4,0.19,305994,2769806,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,45.3,-0.0041,-0.0033,0.0454],[1011,0,-4.31,0.0749,101.5,14.6,0.183,305979,2769592,0,"信義路四段","住宅大樓(11層+)",36.0,46.2,0.0123,0.0893,0.0437],[1012,0,-0.18,-0.0015,101.1,20.2,0.273,305775,2769787,0,"信義路四段","住宅大樓(11層+)",38.0,18.2,-0.0853,-0.1028,0.0653],[1013,0,-1.54,0.1034,93.6,25.9,0.274,305728,2769935,0,"安和路一段","住宅大樓(11層+)",38.0,72.1,0.0179,-0.0136,0.0654],[1014,1,2.43,0.0535,92.4,23.0,-0.025,305760,2770165,0,"安和路一段４９巷","華廈(10層以下)",10.0,41.7,0.046,0.0325,-0.0061],[1015,0,-4.55,0.6687,180.8,17.9,0.302,305734,2769702,0,"安和路一段","住宅大樓(11層+)",14.0,30.7,0.5683,0.4151,0.0721],[1016,1,-0.18,0.1282,99.2,22.5,0.099,305992,2769961,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,58.5,0.1046,0.0561,0.0237],[1017,0,1.8,0.0556,104.0,25.9,0.221,305719,2770033,0,"仁愛路四段","住宅大樓(11層+)",17.0,27.0,-0.0233,-0.0162,0.0527],[1018,0,1.64,0.1155,110.4,25.7,0.203,305736,2770042,0,"仁愛路四段","住宅大樓(11層+)",17.0,26.8,0.0415,0.0409,0.0484],[1019,1,3.51,-0.009,92.6,23.0,-0.025,305760,2770164,0,"安和路一段４９巷","華廈(10層以下)",10.0,41.7,-0.0068,0.005,-0.0059],[1020,1,3.62,-0.0332,92.6,25.9,0.124,305836,2769938,0,"仁愛路四段２６６巷","華廈(10層以下)",30.0,37.6,-0.0645,-0.0276,0.0297],[1021,0,-1.88,0.0596,116.4,14.8,0.14,305916,2769591,0,"信義路四段","住宅大樓(11層+)",14.0,19.5,0.0287,0.0669,0.0334],[1022,0,-2.49,0.0585,94.6,20.2,0.274,305775,2769787,1,"安和路二段","住宅大樓(11層+)",31.0,57.3,-0.0298,-0.0014,0.0654],[1023,0,2.39,0.0529,100.9,25.9,0.211,305721,2770046,0,"仁愛路四段","住宅大樓(11層+)",17.0,36.0,-0.028,-0.0324,0.0505],[1024,0,0.01,0.024,117.4,20.2,0.273,305775,2769789,0,"通安街","華廈(10層以下)",48.0,31.7,-0.0118,0.144,0.0651],[1025,1,-0.49,-0.0187,88.0,22.4,0.084,305985,2769980,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,52.3,-0.0417,-0.08,0.02],[1026,0,-4.75,-0.0835,91.0,17.5,0.151,306084,2769790,0,"信義路四段２６５巷","華廈(10層以下)",38.0,31.9,-0.1277,-0.1125,0.036],[1027,0,-0.21,0.0721,105.4,22.0,0.144,305981,2769873,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,35.0,0.0285,0.0601,0.0343],[1028,0,0.7,-0.0823,97.0,20.2,0.272,305775,2769789,0,"安和路一段","住宅大樓(11層+)",15.0,38.5,-0.0983,-0.0689,0.0651],[1029,0,-3.89,0.0332,107.3,17.0,0.286,306035,2769759,0,"信義路四段２６５巷","華廈(10層以下)",17.0,19.6,-0.0353,0.0195,0.0683],[1030,0,-1.14,0.064,93.5,20.1,0.187,305963,2769805,0,"仁愛路四段３００巷","華廈(10層以下)",30.0,59.4,0.0266,0.1016,0.0447],[1031,0,1.91,0.143,115.9,25.9,0.221,305718,2770034,0,"仁愛路四段","住宅大樓(11層+)",17.0,23.7,0.0594,0.0807,0.0527],[1032,0,4.42,0.0904,107.8,21.5,0.269,305655,2769611,0,"信義路四段１９９巷","住宅大樓(11層+)",35.0,44.5,0.0142,0.1136,0.0642],[1033,1,0.93,-0.1753,81.0,23.3,0.063,305929,2769895,0,"仁愛路四段３００巷","華廈(10層以下)",39.0,38.3,-0.1977,-0.1642,0.015],[1034,0,2.5,-0.1252,91.1,21.5,0.374,305681,2769754,0,"信義路四段１９９巷","華廈(10層以下)",11.0,62.2,-0.1191,0.0058,0.0893],[1035,1,3.46,0.0341,97.0,23.0,-0.023,305760,2770164,1,"安和路一段４９巷","華廈(10層以下)",10.0,40.7,0.0365,0.0443,-0.0055],[1036,0,1.81,-0.1076,85.0,23.3,0.251,305849,2769826,0,"安和路一段１２７巷","華廈(10層以下)",29.0,41.6,-0.1632,-0.1034,0.0599],[1037,1,-5.53,-0.0145,93.1,16.9,0.021,306144,2769772,0,"光復南路４５６巷","華廈(10層以下)",38.0,45.1,-0.0332,-0.0025,0.005],[1038,1,1.59,-0.0209,94.3,24.1,0.02,305906,2769936,0,"仁愛路四段２６６巷","華廈(10層以下)",30.0,39.2,-0.0343,-0.0277,0.0048],[1039,0,1.75,0.2021,116.0,26.8,0.256,305686,2770021,0,"安和路一段","住宅大樓(11層+)",40.0,43.1,0.0954,-0.0161,0.0613],[1040,0,-6.03,-0.0945,92.0,15.8,0.141,306112,2769761,0,"信義路四段２６５巷","華廈(10層以下)",43.0,77.0,-0.0549,0.0959,0.0336],[1041,0,-3.14,-0.2066,82.8,21.9,0.167,306006,2769874,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,46.3,-0.2401,-0.2037,0.0399],[1042,0,-4.51,-0.0998,79.0,17.5,0.153,306084,2769788,0,"信義路四段２６５巷","華廈(10層以下)",38.0,64.6,-0.1445,-0.0721,0.0364],[1043,0,2.38,0.3579,122.8,27.1,0.26,305677,2770021,1,"安和路一段","住宅大樓(11層+)",38.0,65.1,0.2588,0.1126,0.062],[1044,0,0.37,-0.1373,84.7,20.9,0.304,305736,2769801,1,"安和路一段","華廈(10層以下)",15.0,36.6,-0.2085,-0.1837,0.0727],[1045,0,0.88,0.0184,103.1,24.9,0.249,305803,2769863,0,"安和路一段","住宅大樓(11層+)",33.0,39.6,-0.0823,-0.1462,0.0595],[1046,0,-5.59,0.0153,109.4,17.4,0.301,305895,2769739,0,"信義路四段２６５巷","華廈(10層以下)",14.0,33.2,-0.0359,0.0466,0.0718],[1047,0,3.65,0.0055,96.8,26.1,0.151,305825,2769937,0,"仁愛路四段２６６巷","華廈(10層以下)",30.0,39.4,-0.0393,-0.0116,0.036],[1048,0,-9.69,-0.1163,86.7,14.6,0.308,306067,2769656,1,"信義路四段２６５巷","華廈(10層以下)",48.0,60.9,-0.1878,-0.1513,0.0737],[1049,1,1.84,-0.0951,87.9,24.5,0.017,305892,2769937,0,"仁愛路四段２６６巷","華廈(10層以下)",31.0,37.6,-0.106,-0.0994,0.0041],[1050,0,-5.52,0.1449,109.9,18.5,0.311,305724,2769739,0,"安和路一段９０巷","住宅大樓(11層+)",14.0,61.6,0.0682,0.0845,0.0744],[1051,0,-3.66,0.062,104.5,18.2,0.275,305908,2769761,0,"信義路四段２６５巷","華廈(10層以下)",39.0,38.8,-0.0127,-0.0223,0.0657],[1052,0,-9.97,-0.034,101.8,15.2,0.392,306012,2769666,0,"安和路一段","住宅大樓(11層+)",33.0,52.6,-0.1528,-0.1204,0.0936],[1053,0,6.05,-0.0196,86.5,26.9,0.431,305626,2769786,0,"安和路一段７８巷","華廈(10層以下)",34.0,60.4,-0.1319,-0.0449,0.1028],[1054,0,-3.54,-0.1506,86.3,18.6,0.165,306056,2769801,0,"延吉街２４６巷","華廈(10層以下)",31.0,30.4,-0.1997,-0.1905,0.0393],[1055,1,-0.36,0.0041,109.1,23.0,0.061,305955,2769958,0,"仁愛路四段３００巷","華廈(10層以下)",37.0,11.9,-0.0318,0.0607,0.0147],[1056,0,-5.46,0.3326,152.2,16.0,0.333,306046,2769736,0,"信義路四段２６５巷","華廈(10層以下)",17.0,8.5,0.2492,0.2532,0.0795],[1057,1,-1.46,-0.1087,90.4,15.8,0.008,305823,2769607,0,"信義路四段","住宅大樓(11層+)",32.0,46.5,-0.1222,-0.0081,0.002],[1058,0,-5.48,0.1026,105.5,18.5,0.311,305725,2769739,0,"安和路一段９０巷","住宅大樓(11層+)",14.0,61.6,0.0251,0.0439,0.0743],[1059,1,-0.52,-0.1211,94.9,22.9,0.058,305955,2769978,0,"仁愛路四段３００巷","華廈(10層以下)",37.0,15.1,-0.1567,-0.0604,0.0138],[1060,1,0.56,-0.0623,91.9,23.3,0.063,305932,2769896,1,"仁愛路四段３００巷","華廈(10層以下)",39.0,37.1,-0.0899,-0.0726,0.015],[1061,1,3.23,-0.0973,84.1,23.1,-0.023,305760,2770164,0,"安和路一段４９巷","華廈(10層以下)",10.0,45.2,-0.0982,-0.0948,-0.0056],[1062,1,-0.63,-0.1192,88.4,22.7,0.064,305957,2769986,0,"仁愛路四段３００巷","華廈(10層以下)",37.0,30.6,-0.1493,-0.1157,0.0153],[1063,0,-0.64,0.0229,101.0,22.1,0.168,306010,2769896,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,35.2,-0.0334,-0.0173,0.0402],[1064,0,-3.78,-0.1395,95.1,14.6,0.182,305978,2769592,0,"信義路四段","住宅大樓(11層+)",36.0,28.9,-0.2018,-0.1679,0.0436],[1065,1,-0.44,0.0091,95.7,22.5,0.098,305992,2769961,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,43.9,-0.0298,-0.0371,0.0235],[1066,1,-0.61,0.1344,107.4,22.0,0.13,305973,2769874,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,45.6,0.0962,0.0973,0.0311],[1067,0,-5.6,0.3483,154.5,15.7,0.384,306041,2769715,0,"信義路四段２６５巷","華廈(10層以下)",17.0,9.0,0.2529,0.266,0.0917],[1068,0,2.16,0.0405,101.1,23.7,0.22,305866,2769842,0,"安和路一段１２７巷","華廈(10層以下)",20.0,36.5,-0.0099,0.0501,0.0525],[1069,1,2.53,0.0485,100.0,24.9,0.074,305869,2769919,0,"仁愛路四段３００巷","華廈(10層以下)",31.0,41.8,0.0237,0.0417,0.0177],[1070,0,-1.44,-0.1334,89.6,15.0,0.245,305959,2769618,0,"信義路四段２６５巷","華廈(10層以下)",38.0,37.4,-0.178,-0.0729,0.0586],[1071,0,-1.68,-0.0377,97.5,15.0,0.25,305964,2769618,0,"信義路四段２６５巷","華廈(10層以下)",38.0,38.1,-0.0787,0.0164,0.0598],[1072,0,-4.6,-0.2279,76.3,20.2,0.273,305775,2769788,1,"安和路二段","住宅大樓(11層+)",19.0,67.2,-0.2985,-0.2197,0.0652],[1073,0,1.15,0.0455,100.4,22.8,0.25,305847,2769819,0,"安和路一段１１７巷","華廈(10層以下)",29.0,41.7,-0.0173,0.0286,0.0598],[1074,0,-1.04,-0.2061,86.9,17.4,0.263,305738,2769654,1,"安和路一段","住宅大樓(11層+)",15.0,38.8,-0.2261,-0.2945,0.0629],[1075,1,0.87,-0.015,101.8,17.9,0.027,305695,2769548,1,"信義路四段","住宅大樓(11層+)",42.0,38.3,-0.047,0.0752,0.0065],[1076,0,-2.11,0.0888,125.2,14.8,0.139,305915,2769591,0,"信義路四段","住宅大樓(11層+)",14.0,13.3,0.047,0.0538,0.0331],[1077,1,0.93,-0.2257,87.3,17.9,0.022,305698,2769548,0,"信義路四段","住宅大樓(11層+)",42.0,38.3,-0.2612,-0.1283,0.0053],[1078,1,1.17,-0.137,87.3,17.9,0.02,305698,2769548,0,"信義路四段","住宅大樓(11層+)",42.0,58.7,-0.1662,-0.0105,0.0048],[1079,0,-1.22,-0.2482,81.7,22.4,0.219,305880,2769819,0,"安和路一段１２７巷","華廈(10層以下)",20.0,51.4,-0.282,-0.1595,0.0523],[1080,1,0.89,-0.1653,88.9,22.8,-0.023,305762,2770173,0,"安和路一段４９巷","華廈(10層以下)",10.0,50.1,-0.1569,-0.0308,-0.0056],[1081,0,0.38,0.644,209.8,24.8,0.257,305774,2769869,0,"安和路一段","住宅大樓(11層+)",33.0,28.5,0.5433,0.4448,0.0614],[1082,0,-2.72,-0.208,78.4,21.7,0.152,305974,2769845,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,72.3,-0.2339,-0.1368,0.0363],[1083,0,-0.69,-0.0776,98.4,17.4,0.296,305735,2769666,0,"安和路一段","住宅大樓(11層+)",15.0,54.2,-0.1098,-0.1152,0.0706],[1084,0,-9.62,-0.0085,101.9,14.6,0.306,306069,2769656,0,"信義路四段２６５巷","華廈(10層以下)",48.0,60.9,-0.0834,-0.0374,0.0732],[1085,1,0.67,0.0319,120.1,17.9,0.019,305699,2769548,0,"信義路四段","住宅大樓(11層+)",42.0,23.3,-0.0053,0.108,0.0046],[1086,0,5.42,0.0911,105.9,25.6,0.296,305595,2769704,0,"安和路一段１０２巷","華廈(10層以下)",32.0,54.9,0.0025,0.0486,0.0708],[1087,1,2.84,0.0171,103.7,25.4,0.066,305857,2769938,0,"仁愛路四段２６６巷","華廈(10層以下)",30.0,37.6,-0.0088,0.028,0.0159],[1088,0,-0.86,0.0707,104.5,24.9,0.251,305802,2769862,1,"安和路一段","住宅大樓(11層+)",33.0,81.4,-0.01,0.095,0.0599],[1089,0,-2.65,-0.0527,90.6,21.7,0.15,305976,2769845,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,75.2,-0.0784,0.0261,0.0359],[1090,0,2.6,0.1308,116.2,22.6,0.358,305686,2769787,0,"信義路四段１９９巷","華廈(10層以下)",11.0,38.0,0.0425,0.0265,0.0855],[1091,0,-4.78,0.011,93.5,19.2,0.227,305951,2769789,1,"仁愛路四段３００巷","無電梯公寓",38.0,30.3,-0.0962,-0.1282,0.0542],[1092,0,3.26,0.1378,121.7,26.5,0.208,305665,2770122,0,"仁愛路四段","住宅大樓(11層+)",36.0,32.9,0.0271,-0.0055,0.0497],[1093,1,-0.56,0.2238,120.0,22.4,0.086,305986,2769978,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,53.2,0.1874,0.17,0.0204],[1094,0,-3.92,-0.0746,99.9,14.6,0.185,305979,2769593,0,"安和路一段","住宅大樓(11層+)",15.0,50.9,-0.0806,0.0303,0.0441],[1095,1,-0.59,-0.0971,103.3,22.9,0.061,305956,2769981,0,"仁愛路四段３００巷","華廈(10層以下)",37.0,12.6,-0.1353,-0.0061,0.0146],[1096,0,-1.37,0.136,113.7,20.4,0.246,305867,2769793,0,"安和路一段１２７巷","華廈(10層以下)",37.0,48.0,0.0686,0.1079,0.0587],[1097,0,-4.67,-0.1548,83.6,16.8,0.237,306047,2769767,0,"信義路四段２６５巷","華廈(10層以下)",27.0,48.7,-0.2156,-0.1432,0.0567],[1098,0,-4.43,-0.0089,91.4,17.5,0.153,306084,2769789,0,"信義路四段２６５巷","華廈(10層以下)",38.0,64.6,-0.0574,0.035,0.0364],[1099,1,-0.28,0.0047,102.0,22.3,0.108,305966,2769891,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,41.3,-0.037,-0.0023,0.0257],[1100,0,-3.56,-0.0183,113.3,20.2,0.273,305776,2769788,0,"信義路四段","住宅大樓(11層+)",40.0,59.5,-0.1187,-0.0827,0.0651],[1101,0,-2.87,0.0633,99.0,18.5,0.313,305723,2769740,0,"安和路一段９０巷","住宅大樓(11層+)",14.0,61.6,-0.0365,-0.0409,0.0747],[1102,0,0.99,-0.0209,104.8,24.9,0.249,305803,2769864,0,"安和路一段","住宅大樓(11層+)",33.0,39.6,-0.1263,-0.17,0.0594],[1103,1,-0.48,0.1722,124.3,22.0,0.13,305972,2769873,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,35.0,0.1225,0.1607,0.0311],[1104,0,3.67,-0.0508,96.8,26.2,0.194,305785,2769980,0,"仁愛路四段２６６巷","華廈(10層以下)",31.0,38.8,-0.1125,-0.045,0.0462],[1105,1,-1.93,-0.2449,91.2,17.8,0.0,305694,2769522,0,"文昌街","住宅大樓(11層+)",44.0,40.6,-0.2551,-0.0533,0.0],[1106,0,-5.59,-0.029,108.0,15.5,0.374,305964,2769660,0,"信義路四段２６５巷","華廈(10層以下)",36.0,23.2,-0.1357,-0.1809,0.0894],[1107,1,-5.76,0.0133,89.7,16.4,0.093,305799,2769655,0,"安和路一段１４１巷","無電梯公寓",38.0,44.5,-0.0639,-0.0364,0.0223],[1108,0,-2.17,0.068,118.8,14.9,0.147,305919,2769595,0,"信義路四段","住宅大樓(11層+)",14.0,29.8,0.0337,0.0722,0.035],[1109,1,-2.93,-0.0472,97.9,19.5,0.091,306118,2769834,0,"延吉街２４１巷","華廈(10層以下)",36.0,38.6,-0.0885,-0.037,0.0218],[1110,1,-2.76,-0.0533,96.0,19.7,0.099,306114,2769840,0,"延吉街２４１巷","華廈(10層以下)",36.0,41.6,-0.0957,-0.0403,0.0238],[1111,0,-2.69,0.1066,104.0,19.0,0.3,305739,2769762,0,"安和路一段","住宅大樓(11層+)",14.0,59.7,0.0108,0.0185,0.0716],[1112,0,2.58,0.0153,111.3,26.8,0.258,305687,2770012,0,"仁愛路四段","住宅大樓(11層+)",17.0,18.6,-0.0875,-0.0429,0.0616],[1113,0,-2.63,0.0705,103.9,20.2,0.273,305775,2769788,0,"安和路一段","住宅大樓(11層+)",33.0,64.3,-0.034,0.0061,0.0653],[1114,0,8.97,0.1313,127.3,24.0,0.366,305678,2769800,0,"信義路四段１９９巷","透天厝",11.0,23.6,-0.0152,-0.1691,0.0875],[1115,0,-4.82,-0.4231,73.2,15.8,0.38,306042,2769719,0,"信義路四段２６５巷","華廈(10層以下)",15.0,20.5,-0.5103,-0.4002,0.0908],[1116,1,-0.23,-0.0801,105.6,22.9,0.059,305956,2769978,0,"仁愛路四段３００巷","華廈(10層以下)",37.0,15.4,-0.1077,0.0018,0.014],[1117,0,1.46,0.1856,128.5,25.8,0.25,305727,2769964,1,"安和路一段","住宅大樓(11層+)",38.0,33.5,0.086,0.0225,0.0596],[1118,0,-0.41,0.0871,113.0,21.7,0.154,305991,2769850,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,40.3,0.0459,0.0743,0.0368],[1119,0,1.98,0.1681,113.5,25.9,0.273,305727,2769936,0,"安和路一段","住宅大樓(11層+)",38.0,58.2,0.0712,0.0163,0.0653],[1120,1,-5.48,-0.2896,76.4,14.9,0.119,306109,2769632,0,"信義路四段２６５巷","華廈(10層以下)",14.0,39.3,-0.3076,-0.1826,0.0285],[1121,0,-0.18,0.0999,117.3,22.0,0.144,305981,2769873,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,35.0,0.0578,0.0874,0.0344],[1122,0,-8.71,-0.1159,102.3,15.8,0.144,306111,2769760,0,"延吉街２５２巷","華廈(10層以下)",43.0,42.0,-0.1489,-0.0693,0.0344],[1123,0,-9.07,0.2464,159.1,15.2,0.389,306013,2769664,0,"信義路四段２６５巷","華廈(10層以下)",57.0,29.4,0.1428,0.0589,0.0929],[1124,0,-6.81,0.279,160.8,15.2,0.39,306012,2769664,0,"信義路四段２６５巷","華廈(10層以下)",57.0,15.2,0.1558,0.0085,0.0932],[1125,0,-9.32,0.2103,153.5,15.2,0.391,306014,2769669,0,"信義路四段２６５巷","華廈(10層以下)",57.0,27.4,0.1103,0.01,0.0934],[1126,0,-0.88,-0.2743,80.7,15.1,0.258,305954,2769623,0,"信義路四段２６５巷","華廈(10層以下)",38.0,45.0,-0.3123,-0.1182,0.0617],[1127,0,3.27,-0.0307,101.2,25.6,0.204,305814,2769896,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,37.6,-0.0825,-0.0502,0.0487],[1128,1,-0.32,-0.0746,105.8,22.7,0.065,305961,2769982,0,"仁愛路四段３００巷","華廈(10層以下)",37.0,16.7,-0.1043,0.0048,0.0155],[1129,1,-3.61,-0.4591,69.4,15.7,0.02,305833,2769609,0,"信義路四段","住宅大樓(11層+)",32.0,60.2,-0.4442,-0.1942,0.0047],[1130,1,-0.55,-0.1658,97.5,22.7,0.063,305956,2769987,0,"仁愛路四段３００巷","華廈(10層以下)",37.0,12.9,-0.1925,-0.0757,0.0151],[1131,0,-3.79,0.0799,116.6,15.5,0.241,305923,2769632,0,"信義路四段２６５巷","華廈(10層以下)",15.0,30.9,0.0313,0.0968,0.0576],[1132,0,-1.66,-0.3041,79.5,14.9,0.148,305919,2769595,1,"信義路四段","住宅大樓(11層+)",14.0,40.9,-0.3272,-0.1818,0.0353],[1133,0,-0.52,-0.0712,104.1,17.4,0.26,305741,2769655,0,"安和路一段","住宅大樓(11層+)",15.0,45.1,-0.0841,-0.0862,0.0622],[1134,0,2.57,0.2673,128.7,24.1,0.25,305831,2769837,0,"安和路一段１０９巷","華廈(10層以下)",29.0,49.7,0.2171,0.278,0.0597],[1135,0,1.45,-0.0634,102.0,22.8,0.195,305885,2769831,0,"安和路一段１２７巷","華廈(10層以下)",20.0,26.2,-0.1024,-0.0652,0.0466],[1136,0,3.75,-0.1985,85.3,20.2,0.272,305776,2769787,0,"信義路四段２６５巷","華廈(10層以下)",26.0,45.2,-0.2294,-0.0514,0.065],[1137,1,-0.11,-0.016,100.0,22.5,0.098,305992,2769963,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,43.9,-0.0476,-0.0321,0.0234],[1138,1,-0.11,-0.1212,90.0,22.5,0.098,305991,2769960,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,43.9,-0.1527,-0.1368,0.0234],[1139,0,-3.15,0.062,103.9,17.9,0.304,305733,2769701,0,"安和路一段","住宅大樓(11層+)",14.0,52.0,-0.0225,-0.0623,0.0727],[1140,1,3.71,-0.0663,96.3,25.9,0.126,305835,2769937,0,"仁愛路四段２６６巷","華廈(10層以下)",30.0,39.4,-0.0969,-0.0706,0.0301],[1141,0,-2.49,0.0131,107.3,17.9,0.282,305885,2769750,0,"信義路四段２６５巷","華廈(10層以下)",14.0,32.7,-0.0395,0.0334,0.0673],[1142,1,-4.92,0.1954,119.4,15.6,0.01,306134,2769672,0,"信義路四段２６５巷","華廈(10層以下)",17.0,50.3,0.199,0.3017,0.0024],[1143,1,-5.04,0.0004,103.5,17.3,0.038,306139,2769783,1,"光復南路４５６巷","華廈(10層以下)",38.0,38.8,-0.0139,0.0349,0.009],[1144,0,0.69,0.0089,98.2,19.8,0.383,305684,2769676,1,"信義路四段１９９巷","華廈(10層以下)",26.0,57.0,-0.0822,-0.0107,0.0916],[1145,0,3.78,-0.0962,90.8,26.0,0.183,305789,2769991,0,"仁愛路四段２６６巷","華廈(10層以下)",31.0,46.2,-0.1433,-0.0934,0.0436],[1146,0,-9.1,0.2404,159.7,15.2,0.393,306011,2769666,0,"信義路四段２６５巷","華廈(10層以下)",57.0,27.2,0.1352,0.0453,0.0938],[1147,0,-6.89,0.2686,158.8,15.2,0.389,306015,2769669,0,"信義路四段２６５巷","華廈(10層以下)",57.0,15.2,0.1466,-0.0018,0.0929],[1148,1,-3.52,-0.2333,87.7,15.8,-0.002,305822,2769591,0,"信義路四段","住宅大樓(11層+)",32.0,57.6,-0.2134,0.0217,-0.0006],[1149,0,-6.92,0.2538,156.0,15.2,0.392,306012,2769667,0,"信義路四段２６５巷","華廈(10層以下)",57.0,15.3,0.133,-0.0194,0.0937],[1150,0,-6.77,0.2834,157.1,15.2,0.392,306012,2769666,0,"信義路四段２６５巷","華廈(10層以下)",57.0,21.2,0.1625,0.0328,0.0935],[1151,0,-6.85,0.2785,155.8,15.2,0.393,306011,2769666,0,"信義路四段２６５巷","華廈(10層以下)",57.0,21.2,0.159,0.0245,0.094],[1152,0,-0.05,-0.0388,93.0,21.3,0.156,305964,2769831,0,"仁愛路四段３００巷","華廈(10層以下)",30.0,55.9,-0.0713,0.0007,0.0373],[1153,1,-1.71,-0.3661,81.8,17.8,0.002,305692,2769521,0,"文昌街","住宅大樓(11層+)",44.0,40.6,-0.3648,-0.1504,0.0005],[1154,0,-2.56,0.0844,106.0,20.2,0.272,305774,2769788,0,"安和路一段","住宅大樓(11層+)",33.0,64.3,-0.0042,0.021,0.0651],[1155,0,-4.73,-0.1416,90.0,15.2,0.363,306025,2769660,0,"信義路四段２６５巷","華廈(10層以下)",15.0,38.9,-0.2201,-0.0192,0.0866],[1156,1,1.28,-0.0139,102.0,23.5,0.029,305928,2769939,0,"仁愛路四段２６６巷","華廈(10層以下)",31.0,39.2,-0.024,-0.001,0.0069],[1157,0,-1.85,-0.0586,108.8,14.9,0.146,305919,2769594,0,"信義路四段","住宅大樓(11層+)",14.0,25.3,-0.0855,0.0085,0.0348],[1158,1,3.67,0.1643,121.7,25.8,0.095,305846,2769941,0,"仁愛路四段２６６巷","華廈(10層以下)",30.0,39.4,0.1393,0.166,0.0227],[1159,0,-6.85,0.2916,158.0,15.2,0.387,306016,2769669,1,"信義路四段２６５巷","華廈(10層以下)",57.0,21.2,0.1728,0.0411,0.0924],[1160,1,-0.23,0.0063,102.2,22.5,0.1,305993,2769962,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,42.9,-0.0231,-0.0116,0.0239],[1161,0,-0.58,0.2716,140.1,17.5,0.308,305733,2769670,0,"安和路一段","住宅大樓(11層+)",15.0,54.2,0.2534,0.2586,0.0735],[1162,0,-4.72,0.0126,113.5,16.8,0.234,306049,2769767,0,"信義路四段２６５巷","華廈(10層以下)",27.0,20.4,-0.0453,-0.0151,0.0559],[1163,0,-2.73,-0.1592,85.0,14.6,0.358,304888,2770472,0,"忠孝東路四段","住宅大樓(11層+)",18.0,25.6,-0.2599,-0.0566,0.0856],[1164,0,-2.66,-0.166,85.0,14.6,0.38,304888,2770466,0,"忠孝東路四段","住宅大樓(11層+)",18.0,24.1,-0.2726,-0.0648,0.0907],[1165,1,-3.86,-0.2294,78.2,15.1,-0.086,304816,2770582,0,"復興南路一段","住宅大樓(11層+)",35.0,38.2,-0.2242,-0.1923,-0.0206],[1166,1,-0.45,-0.0147,94.6,18.4,0.124,304842,2770267,0,"復興南路一段","住宅大樓(11層+)",38.0,34.8,-0.0736,-0.0207,0.0296],[1167,1,-4.18,-0.1834,89.3,19.5,-0.165,304785,2770339,0,"忠孝東路三段２４８巷","華廈(10層以下)",48.0,26.1,-0.1696,-0.1055,-0.0395],[1168,1,-6.38,0.1214,95.4,15.1,-0.093,304814,2770581,0,"復興南路一段１３５巷","住宅大樓(11層+)",3.0,51.9,0.1293,0.1917,-0.0223],[1169,2,-2.71,-0.0966,74.3,20.4,-0.4,304707,2770382,1,"忠孝東路三段２４８巷","無電梯公寓",36.0,32.0,-0.066,0.0034,-0.0956],[1170,2,-3.68,-0.1669,89.6,20.2,-0.182,304776,2770336,0,"忠孝東路三段２４８巷","華廈(10層以下)",48.0,28.0,-0.1458,-0.0898,-0.0434],[1171,1,-4.06,-0.0651,90.1,15.1,-0.084,304817,2770582,0,"復興南路一段７９巷","住宅大樓(11層+)",44.0,46.3,-0.0669,-0.0462,-0.0202],[1172,1,-4.26,-0.1451,88.8,19.5,-0.157,304786,2770338,0,"忠孝東路三段２４８巷","華廈(10層以下)",48.0,34.4,-0.1262,-0.0926,-0.0376],[1173,0,-1.75,0.0979,116.3,14.6,0.377,304887,2770467,0,"忠孝東路四段","住宅大樓(11層+)",18.0,25.8,0.007,0.2123,0.0899],[1174,1,-2.46,-0.0834,97.6,15.1,-0.128,304839,2770542,0,"忠孝東路三段","住宅大樓(11層+)",37.0,27.8,-0.0618,-0.0161,-0.0306],[1175,2,-0.94,-0.0561,82.8,21.0,-0.24,304753,2770336,0,"忠孝東路三段２４８巷","無電梯公寓",37.0,30.8,-0.0544,0.0164,-0.0574],[1176,2,-5.46,-0.2945,63.7,16.4,-0.403,304730,2770427,0,"忠孝東路三段２７６巷","無電梯公寓",36.0,36.9,-0.2493,-0.1804,-0.0962],[1177,2,-0.94,0.0011,87.7,21.0,-0.241,304753,2770336,0,"忠孝東路三段２４８巷","無電梯公寓",37.0,30.8,0.0029,0.0738,-0.0576],[1178,2,-4.82,-0.1541,73.2,17.1,-0.392,304729,2770413,1,"忠孝東路三段２７６巷","無電梯公寓",36.0,36.9,-0.1111,-0.0449,-0.0937],[1179,2,-5.83,-0.3018,63.7,16.4,-0.4,304728,2770426,0,"忠孝東路三段２７６巷","無電梯公寓",36.0,36.9,-0.2611,-0.1926,-0.0956],[1180,1,-3.52,0.0079,114.8,19.5,-0.157,304786,2770338,0,"忠孝東路三段２４８巷","華廈(10層以下)",48.0,28.3,0.028,0.0942,-0.0374],[1181,1,0.48,0.1837,98.4,17.7,0.108,304849,2770282,0,"復興南路一段","住宅大樓(11層+)",37.0,89.4,0.1475,0.0737,0.0257],[1182,2,-0.57,-0.1665,85.4,19.7,-0.373,304732,2770379,0,"忠孝東路三段２４８巷","華廈(10層以下)",36.0,34.0,-0.0968,-0.0319,-0.0891],[1183,1,-3.49,-0.0276,111.0,19.5,-0.166,304785,2770340,0,"忠孝東路三段２４８巷","華廈(10層以下)",48.0,28.3,-0.0061,0.063,-0.0397],[1184,1,-2.41,-0.0879,105.8,15.4,-0.068,304830,2770525,0,"忠孝東路三段","住宅大樓(11層+)",37.0,11.4,-0.0926,-0.0416,-0.0163],[1185,2,-0.97,-0.1586,86.0,19.1,-0.362,304745,2770379,0,"忠孝東路三段２４８巷","華廈(10層以下)",36.0,35.6,-0.094,-0.0257,-0.0864],[1186,2,2.3,-0.199,83.1,20.8,-0.39,304704,2770377,1,"忠孝東路三段２４８巷","住宅大樓(11層+)",41.0,43.6,-0.1246,-0.0714,-0.0932],[1187,1,-2.69,-0.0487,109.8,15.3,0.002,304845,2770524,1,"忠孝東路三段","住宅大樓(11層+)",37.0,10.9,-0.0685,-0.0249,0.0004],[1188,1,-2.4,-0.1289,96.1,15.1,-0.088,304815,2770582,1,"復興南路一段","住宅大樓(11層+)",15.0,18.1,-0.1064,-0.0072,-0.0211],[1189,1,-5.37,-0.5245,63.9,15.1,-0.093,304815,2770580,0,"復興南路一段","住宅大樓(11層+)",35.0,53.2,-0.493,-0.4032,-0.0223],[1190,1,-0.69,0.0662,122.5,17.7,0.102,304846,2770283,0,"復興南路一段","住宅大樓(11層+)",42.0,12.7,0.0071,0.1184,0.0244],[1191,2,-0.58,-0.1786,83.3,19.7,-0.374,304731,2770379,0,"忠孝東路三段２４８巷","華廈(10層以下)",36.0,36.4,-0.1071,-0.0494,-0.0893],[1192,2,-4.87,-0.091,83.4,15.2,-0.303,304734,2770639,0,"安東街","華廈(10層以下)",14.0,52.8,-0.0095,-0.04,-0.0725],[1193,1,-5.42,-0.2268,77.1,15.1,-0.088,304815,2770582,0,"復興南路一段１３５巷","住宅大樓(11層+)",3.0,51.9,-0.2226,-0.13,-0.0211],[1194,1,0.28,0.0231,105.1,18.0,0.083,304838,2770287,0,"復興南路一段","住宅大樓(11層+)",37.0,48.6,-0.0187,0.0132,0.0198],[1195,1,-0.13,0.0003,105.1,17.7,0.106,304847,2770281,1,"復興南路一段","住宅大樓(11層+)",37.0,43.2,-0.0486,-0.0029,0.0253],[1196,1,0.24,0.0274,105.6,18.0,0.084,304837,2770286,0,"復興南路一段","住宅大樓(11層+)",37.0,48.0,-0.0138,0.0176,0.02],[1197,1,-0.17,0.0107,106.0,17.7,0.102,304847,2770284,0,"復興南路一段","住宅大樓(11層+)",37.0,43.2,-0.0365,0.0068,0.0244],[1198,2,2.33,-0.2085,90.9,20.8,-0.395,304704,2770379,0,"忠孝東路三段２４８巷","住宅大樓(11層+)",41.0,34.1,-0.1414,-0.0606,-0.0943],[1199,2,-0.33,-0.1815,85.0,19.7,-0.371,304734,2770379,0,"忠孝東路三段２４８巷","華廈(10層以下)",36.0,44.5,-0.1139,-0.066,-0.0887],[1200,1,-5.33,-0.1782,95.2,15.1,-0.091,304815,2770581,0,"復興南路一段","住宅大樓(11層+)",35.0,53.2,-0.1501,-0.0568,-0.0218],[1201,1,0.22,-0.1265,104.1,18.4,0.123,304842,2770267,0,"復興南路一段","住宅大樓(11層+)",38.0,16.8,-0.19,-0.0626,0.0294],[1202,2,-5.13,0.0098,103.6,15.2,-0.303,304734,2770638,0,"安東街","華廈(10層以下)",14.0,37.2,0.0867,0.0416,-0.0723],[1203,2,-5.17,-0.0628,96.2,15.2,-0.303,304734,2770638,0,"安東街","華廈(10層以下)",14.0,37.2,0.0149,-0.0328,-0.0723],[1204,1,-5.96,-0.1449,97.0,15.1,-0.095,304814,2770582,0,"復興南路一段１３５巷","住宅大樓(11層+)",4.0,17.3,-0.1479,-0.085,-0.0226],[1205,2,-2.84,-0.0504,114.8,20.2,-0.181,304775,2770335,1,"忠孝東路三段２４８巷","華廈(10層以下)",48.0,27.7,-0.0292,0.0479,-0.0433],[1206,1,-3.56,-0.1648,101.7,19.5,-0.159,304786,2770339,0,"忠孝東路三段２４８巷","華廈(10層以下)",48.0,28.0,-0.1451,-0.0819,-0.038],[1207,2,2.62,-0.1847,94.6,20.8,-0.391,304704,2770377,0,"忠孝東路三段２４８巷","住宅大樓(11層+)",41.0,34.1,-0.1083,-0.1368,-0.0934],[1208,0,-3.23,0.4074,180.0,14.6,0.425,304883,2770455,0,"復興南路一段","住宅大樓(11層+)",55.0,25.2,0.277,0.0537,0.1015],[1209,0,-5.95,0.401,188.8,14.5,0.46,304885,2770424,0,"復興南路一段","住宅大樓(11層+)",55.0,29.1,0.2847,0.0696,0.1098],[1210,0,-3.37,0.3309,175.5,14.6,0.422,304884,2770456,0,"復興南路一段","住宅大樓(11層+)",55.0,13.4,0.1979,-0.0115,0.1008],[1211,2,-5.41,0.1687,166.3,15.5,-0.367,304761,2770475,0,"忠孝東路三段","住宅大樓(11層+)",53.0,45.2,0.2424,0.0362,-0.0877],[1212,2,-5.19,0.2302,172.9,16.0,-0.418,304734,2770463,1,"忠孝東路三段","住宅大樓(11層+)",53.0,49.1,0.3187,0.1011,-0.0998],[1213,1,0.52,-0.103,108.3,18.4,0.121,304840,2770267,0,"復興南路一段","住宅大樓(11層+)",38.0,16.8,-0.1559,-0.0933,0.029],[1214,2,-4.41,0.0263,94.4,17.8,-0.43,304685,2770430,0,"忠孝東路三段２４８巷","無電梯公寓",36.0,36.9,0.0821,0.0123,-0.1027],[1215,1,-5.2,-0.0456,116.4,15.1,-0.088,304816,2770581,0,"復興南路一段","住宅大樓(11層+)",42.0,45.0,-0.0217,-0.0504,-0.0211],[1216,2,-5.44,0.2059,170.0,15.5,-0.365,304762,2770475,0,"忠孝東路三段","住宅大樓(11層+)",53.0,48.0,0.2819,0.0692,-0.0873],[1217,1,1.92,0.1189,115.7,16.4,-0.128,304709,2770522,0,"忠孝東路三段","華廈(10層以下)",4.0,51.9,0.1979,0.0586,-0.0306],[1218,0,-5.78,0.3597,183.0,14.5,0.463,304883,2770425,0,"復興南路一段","住宅大樓(11層+)",56.0,29.1,0.2363,0.0257,0.1106],[1219,0,-3.35,0.4101,180.0,14.5,0.463,304882,2770424,0,"復興南路一段","住宅大樓(11層+)",56.0,25.6,0.2696,0.0288,0.1106],[1220,0,-1.7,-0.0028,114.4,14.5,0.415,304895,2770458,0,"忠孝東路四段","住宅大樓(11層+)",18.0,25.8,-0.1045,0.0112,0.099],[1221,0,-3.38,0.3862,185.9,14.6,0.42,304884,2770456,0,"復興南路一段","住宅大樓(11層+)",56.0,13.4,0.2521,0.0371,0.1003],[1222,1,-4.0,0.321,172.1,15.1,-0.094,304814,2770582,0,"復興南路一段","住宅大樓(11層+)",56.0,13.3,0.3221,0.196,-0.0225],[1223,0,-3.34,0.3991,188.3,14.6,0.424,304884,2770456,0,"復興南路一段","住宅大樓(11層+)",55.0,13.2,0.2647,0.0586,0.1012],[1224,0,-3.56,0.3491,178.2,14.5,0.454,304883,2770434,0,"復興南路一段","住宅大樓(11層+)",56.0,13.2,0.2094,-0.0192,0.1084],[1225,0,-3.56,0.3621,180.0,14.6,0.416,304884,2770457,1,"復興南路一段","住宅大樓(11層+)",56.0,13.4,0.2335,0.0068,0.0993],[1226,2,0.01,-0.2338,88.8,18.1,-0.389,304713,2770409,0,"忠孝東路三段２４８巷","住宅大樓(11層+)",41.0,37.6,-0.1556,-0.2136,-0.093],[1227,1,-5.44,-0.017,79.7,15.1,-0.089,304816,2770581,1,"復興南路一段２１９巷","華廈(10層以下)",15.0,116.7,0.0518,0.1256,-0.0213],[1228,0,-5.94,0.2847,172.9,14.5,0.458,304882,2770432,0,"復興南路一段","住宅大樓(11層+)",55.0,23.3,0.1657,-0.037,0.1093],[1229,0,-3.41,0.3572,180.0,14.6,0.416,304882,2770457,1,"復興南路一段","住宅大樓(11層+)",55.0,13.2,0.2264,0.0131,0.0994],[1230,2,-10.06,0.0981,122.3,12.8,-0.628,305890,2769189,0,"通安街","華廈(10層以下)",48.0,22.6,0.2631,0.3104,-0.1499],[1231,1,-8.07,0.0117,103.7,17.1,-0.072,305716,2769273,0,"安和路二段","住宅大樓(11層+)",25.0,21.6,-0.0073,0.0462,-0.0172],[1232,1,-4.3,-0.0704,87.9,24.8,-0.066,305612,2769178,1,"安和路二段","住宅大樓(11層+)",42.0,75.1,-0.0768,-0.0061,-0.0159],[1233,1,-8.04,-0.0589,96.2,15.9,0.059,305796,2769256,0,"安和路二段６９巷","華廈(10層以下)",45.0,14.5,-0.0991,-0.057,0.0141],[1234,1,-4.32,0.0045,92.8,24.8,-0.062,305610,2769179,0,"安和路二段","住宅大樓(11層+)",42.0,79.2,0.0,0.0702,-0.0148],[1235,2,-8.69,-0.1411,72.7,16.8,-0.424,305735,2769098,0,"樂利路５巷","華廈(10層以下)",44.0,55.7,-0.0444,-0.0654,-0.1014],[1236,2,-6.46,-0.0282,84.9,17.9,-0.173,305706,2769328,0,"敦化南路二段６３巷","住宅大樓(11層+)",40.0,58.9,-0.0282,-0.0885,-0.0413],[1237,1,-4.34,-0.0215,85.5,20.2,-0.148,305671,2769325,0,"敦化南路二段６３巷","住宅大樓(11層+)",40.0,58.5,-0.0271,-0.0826,-0.0354],[1238,2,-9.85,-0.1415,71.1,15.4,-0.489,305776,2769113,0,"通安街１１８巷","華廈(10層以下)",44.0,63.4,-0.0288,-0.0384,-0.1168],[1239,2,-11.23,-0.1258,79.9,16.8,-0.423,305734,2769098,0,"樂利路５巷","華廈(10層以下)",44.0,55.7,-0.0115,0.0077,-0.101],[1240,1,-1.12,-0.1997,79.0,24.8,-0.066,305613,2769179,0,"安和路二段","住宅大樓(11層+)",18.0,24.7,-0.2135,-0.2182,-0.0157],[1241,1,-6.14,0.2408,121.6,16.6,0.074,305730,2769425,0,"安和路二段","住宅大樓(11層+)",36.0,29.2,0.1705,0.133,0.0176],[1242,2,-9.82,-0.0755,76.0,15.4,-0.485,305775,2769113,0,"通安街１１８巷","華廈(10層以下)",44.0,63.4,0.0353,0.0287,-0.1159],[1243,1,-7.3,-0.0702,80.9,20.2,-0.037,305672,2769250,0,"安和路二段","住宅大樓(11層+)",35.0,68.0,-0.077,-0.0709,-0.0089],[1244,2,-9.82,-0.0726,76.3,15.4,-0.488,305776,2769114,0,"通安街１１８巷","華廈(10層以下)",44.0,63.1,0.0391,0.0312,-0.1167],[1245,1,-0.66,0.097,99.5,25.4,-0.092,305600,2769162,1,"安和路二段","住宅大樓(11層+)",18.0,38.2,0.097,0.1051,-0.022],[1246,1,0.77,-0.0011,97.8,22.7,-0.092,305644,2769302,0,"敦化南路二段６３巷","華廈(10層以下)",38.0,36.0,0.0142,0.0041,-0.022],[1247,1,1.27,0.0746,106.3,22.0,-0.065,305644,2769384,1,"敦化南路二段６３巷","華廈(10層以下)",39.0,36.7,0.0756,0.0722,-0.0156],[1248,1,0.06,0.026,83.2,20.0,-0.072,305669,2769380,0,"敦化南路二段６３巷","華廈(10層以下)",33.0,79.3,0.0487,0.0072,-0.0171],[1249,1,-7.38,-0.1568,83.4,17.9,-0.17,305707,2769328,0,"敦化南路二段６３巷","住宅大樓(11層+)",40.0,70.5,-0.1366,-0.0981,-0.0406],[1250,1,-7.62,-0.1007,87.9,17.9,-0.172,305706,2769330,0,"敦化南路二段６３巷","住宅大樓(11層+)",40.0,69.2,-0.0748,-0.0481,-0.0411],[1251,1,-7.02,-0.0098,107.8,17.1,-0.071,305717,2769272,0,"安和路二段","住宅大樓(11層+)",25.0,22.1,-0.0182,0.0607,-0.017],[1252,1,-6.88,0.0907,103.0,16.3,-0.005,305772,2769292,0,"安和路二段","住宅大樓(11層+)",31.0,45.2,0.0638,0.0453,-0.0012],[1253,2,-8.62,-0.0853,80.0,15.6,-0.468,305767,2769119,0,"通安街１１８巷","華廈(10層以下)",44.0,63.4,0.0345,0.048,-0.1117],[1254,1,-4.45,0.1827,105.9,17.6,-0.138,305713,2769310,0,"敦化南路二段６３巷","華廈(10層以下)",48.0,89.0,0.2328,0.1735,-0.033],[1255,2,-5.39,0.0213,105.7,17.9,-0.172,305706,2769329,1,"敦化南路二段６３巷","住宅大樓(11層+)",40.0,37.4,0.0185,0.0294,-0.0412],[1256,2,-6.43,-0.2324,79.9,18.7,-0.174,305693,2769351,0,"敦化南路二段６３巷","住宅大樓(11層+)",40.0,62.6,-0.2127,-0.1609,-0.0415],[1257,1,-6.77,0.0775,96.0,16.2,-0.007,305778,2769304,0,"安和路二段","住宅大樓(11層+)",31.0,57.3,0.0569,0.0084,-0.0016],[1258,2,-7.79,-0.0644,90.0,16.9,-0.395,305714,2769033,0,"樂利路１１巷","華廈(10層以下)",38.0,35.4,0.0304,0.0321,-0.0944],[1259,1,-6.63,-0.0085,95.5,17.6,-0.139,305712,2769312,0,"敦化南路二段６３巷","華廈(10層以下)",48.0,65.6,0.034,0.0147,-0.0332],[1260,2,-8.43,-0.1586,79.9,15.8,-0.42,305786,2769160,0,"通安街１０８巷","華廈(10層以下)",44.0,45.8,-0.0613,-0.1012,-0.1003],[1261,1,0.72,-0.0877,85.9,25.9,-0.086,305592,2769137,0,"安和路二段","住宅大樓(11層+)",19.0,48.3,-0.0876,-0.0446,-0.0206],[1262,2,-7.91,-0.1787,85.8,17.9,-0.173,305706,2769329,0,"敦化南路二段６３巷","住宅大樓(11層+)",40.0,60.4,-0.1635,-0.1356,-0.0413],[1263,2,-9.76,0.1012,116.2,15.1,-0.54,305797,2769102,0,"安和路二段３５巷","華廈(10層以下)",45.0,27.1,0.2137,0.1254,-0.129],[1264,1,-6.46,-0.0443,82.2,17.1,-0.073,305715,2769272,0,"安和路二段","住宅大樓(11層+)",25.0,80.5,-0.045,-0.04,-0.0175],[1265,1,-5.3,0.1244,112.8,16.6,0.08,305730,2769422,0,"安和路二段","住宅大樓(11層+)",36.0,36.6,0.0602,0.0236,0.0191],[1266,1,-6.83,0.2398,114.4,16.3,-0.024,305770,2769301,1,"安和路二段","住宅大樓(11層+)",31.0,58.1,0.2144,0.1605,-0.0057],[1267,1,-6.84,0.2362,114.4,16.3,-0.021,305772,2769302,0,"安和路二段","住宅大樓(11層+)",31.0,57.3,0.2099,0.156,-0.0049],[1268,1,-6.37,-0.0574,80.2,17.1,-0.059,305717,2769263,0,"安和路二段","住宅大樓(11層+)",25.0,84.8,-0.064,-0.058,-0.0141],[1269,1,-4.18,0.0064,112.2,17.1,0.082,305701,2769444,0,"安和路二段","住宅大樓(11層+)",19.0,15.0,-0.0583,-0.0442,0.0195],[1270,1,-7.35,-0.0509,105.0,15.9,0.058,305796,2769258,0,"安和路二段６９巷","華廈(10層以下)",45.0,12.8,-0.0855,-0.0335,0.0139],[1271,1,-3.81,0.0518,104.7,20.2,-0.036,305671,2769250,1,"安和路二段","住宅大樓(11層+)",19.0,38.2,0.0339,0.0665,-0.0086],[1272,2,-8.97,-0.1584,75.7,15.4,-0.488,305776,2769114,0,"通安街１１８巷","華廈(10層以下)",44.0,63.4,-0.0445,-0.0351,-0.1167],[1273,1,-1.87,-0.2498,78.7,15.6,0.024,305799,2769308,0,"通化街３８巷","華廈(10層以下)",36.0,37.3,-0.2382,-0.1667,0.0058],[1274,1,-3.42,-0.0629,99.1,24.8,-0.066,305613,2769179,1,"安和路二段","住宅大樓(11層+)",42.0,68.5,-0.0719,0.0184,-0.0157],[1275,1,-0.02,-0.0961,80.8,24.8,-0.066,305611,2769178,0,"安和路二段","住宅大樓(11層+)",19.0,60.2,-0.0946,-0.0661,-0.0156],[1276,1,0.5,-0.0203,89.2,25.4,-0.09,305600,2769164,0,"安和路二段","住宅大樓(11層+)",19.0,56.2,-0.018,0.0261,-0.0214],[1277,1,-7.05,0.1635,105.0,16.3,-0.021,305770,2769300,0,"安和路二段","住宅大樓(11層+)",31.0,58.1,0.143,0.0751,-0.005],[1278,1,-0.01,0.2269,115.2,22.5,0.035,305646,2769254,0,"安和路二段７４巷","華廈(10層以下)",35.0,52.1,0.2148,0.1954,0.0084],[1279,2,-3.27,-0.1914,84.1,21.5,-0.32,305655,2769038,0,"樂利路１１巷","華廈(10層以下)",29.0,32.7,-0.1139,-0.1079,-0.0764],[1280,1,-5.78,-0.0402,98.6,20.2,-0.147,305670,2769327,0,"敦化南路二段６３巷","住宅大樓(11層+)",40.0,70.5,-0.0271,0.0028,-0.0352],[1281,2,-9.59,-0.2018,89.4,12.8,-0.631,305892,2769190,0,"通化街","華廈(10層以下)",15.0,18.6,-0.0539,-0.0845,-0.1506],[1282,1,-6.37,-0.1237,79.0,17.1,-0.062,305716,2769263,1,"安和路二段","住宅大樓(11層+)",25.0,84.8,-0.1317,-0.1201,-0.0147],[1283,1,-5.53,-0.032,98.1,17.9,-0.168,305708,2769329,0,"敦化南路二段６３巷","住宅大樓(11層+)",40.0,55.7,-0.0364,-0.0647,-0.0402],[1284,1,-3.44,-0.0441,101.9,16.3,-0.016,305771,2769379,0,"安和路二段","華廈(10層以下)",17.0,36.1,-0.0498,-0.0045,-0.0037],[1285,1,-5.42,0.0038,97.6,19.5,-0.034,305680,2769237,0,"安和路二段","住宅大樓(11層+)",35.0,48.9,-0.0145,-0.0612,-0.0082],[1286,1,-5.83,-0.0369,105.4,17.9,-0.172,305706,2769327,0,"敦化南路二段６３巷","住宅大樓(11層+)",40.0,37.4,-0.0437,-0.0544,-0.0412],[1287,2,-9.19,-0.0438,89.5,15.6,-0.464,305760,2769092,0,"樂利路５巷","華廈(10層以下)",44.0,56.2,0.0674,0.057,-0.1108],[1288,1,-1.28,0.1168,118.0,22.8,-0.104,305642,2769312,0,"敦化南路二段２００巷","住宅大樓(11層+)",43.0,34.9,0.0926,0.0601,-0.0249],[1289,1,-2.65,-0.1748,82.1,24.6,-0.064,305614,2769180,0,"安和路二段","住宅大樓(11層+)",19.0,68.2,-0.1543,-0.0441,-0.0153],[1290,2,-6.23,-0.2799,83.9,12.5,-0.649,305928,2769184,0,"通化街３８巷","華廈(10層以下)",35.0,27.3,-0.0985,-0.0295,-0.155],[1291,1,-6.95,-0.0489,113.0,15.9,0.058,305797,2769256,0,"安和路二段６９巷","華廈(10層以下)",45.0,12.9,-0.078,-0.0173,0.0138],[1292,2,-4.89,-0.1965,98.2,17.9,-0.174,305705,2769328,0,"敦化南路二段６３巷","住宅大樓(11層+)",40.0,63.1,-0.1057,-0.0238,-0.0415],[1293,1,-6.99,-0.1377,102.8,17.1,-0.074,305715,2769272,0,"安和路二段","住宅大樓(11層+)",25.0,22.0,-0.1439,-0.0782,-0.0177],[1294,2,-11.03,-0.2625,78.9,15.6,-0.471,305769,2769120,0,"通安街１１８巷","華廈(10層以下)",44.0,63.4,-0.1253,-0.1238,-0.1125],[1295,1,-0.92,0.1591,121.5,25.4,-0.002,305588,2769015,1,"安和路二段","住宅大樓(11層+)",38.0,37.1,0.1291,0.123,-0.0005],[1296,1,-3.53,0.2379,135.0,20.0,-0.159,305674,2769338,0,"敦化南路二段６３巷","住宅大樓(11層+)",40.0,45.2,0.245,0.2093,-0.0381],[1297,2,-4.85,-0.2689,82.8,15.1,-0.54,305797,2769101,0,"通安街","華廈(10層以下)",35.0,31.8,-0.1058,-0.091,-0.129],[1298,1,1.33,-0.1537,88.0,22.4,-0.119,305645,2769342,1,"敦化南路二段６３巷","華廈(10層以下)",38.0,44.9,-0.1325,-0.1636,-0.0284],[1299,1,-5.72,-0.0077,109.4,17.9,-0.169,305707,2769328,0,"敦化南路二段６３巷","住宅大樓(11層+)",40.0,37.4,-0.0005,-0.0155,-0.0405],[1300,1,1.7,0.0101,109.9,22.7,-0.091,305636,2769370,1,"安和路二段４４巷","華廈(10層以下)",39.0,31.6,0.0195,-0.0028,-0.0218],[1301,1,-6.88,-0.1267,105.0,15.9,0.059,305796,2769257,0,"安和路二段６９巷","華廈(10層以下)",45.0,12.6,-0.1579,-0.0933,0.0141],[1302,1,-6.9,-0.0381,114.0,15.9,0.058,305797,2769256,1,"安和路二段６９巷","華廈(10層以下)",45.0,13.7,-0.0679,-0.0062,0.0139],[1303,2,-9.54,-0.2122,91.4,13.0,-0.661,305923,2769154,0,"通化街","華廈(10層以下)",15.0,13.1,-0.0473,-0.1109,-0.1579],[1304,1,-2.78,-0.0459,99.4,19.4,-0.116,305681,2769288,1,"敦化南路二段６３巷","華廈(10層以下)",41.0,39.9,-0.0207,-0.0753,-0.0276],[1305,1,-5.48,-0.0882,99.8,17.9,-0.167,305708,2769329,0,"敦化南路二段６３巷","住宅大樓(11層+)",40.0,41.8,-0.0849,-0.0938,-0.0399],[1306,2,-13.36,-0.0688,102.5,15.1,-0.543,305798,2769102,0,"安和路二段","住宅大樓(11層+)",42.0,73.4,0.0482,0.0112,-0.1297],[1307,1,0.09,-0.0196,103.9,24.6,-0.064,305615,2769181,1,"安和路二段","住宅大樓(11層+)",19.0,38.2,-0.0229,-0.0179,-0.0153],[1308,2,-10.52,-0.227,92.5,12.8,-0.629,305891,2769188,0,"通化街３９巷","華廈(10層以下)",44.0,21.6,-0.0933,-0.1023,-0.1502],[1309,1,-4.9,0.0738,106.4,19.5,-0.033,305680,2769235,0,"安和路二段","住宅大樓(11層+)",35.0,51.2,0.0595,0.0084,-0.0078],[1310,1,-2.57,-0.3505,69.9,19.3,-0.129,306246,2769797,1,"光復南路","住宅大樓(11層+)",16.0,19.6,-0.3208,-0.2416,-0.0308],[1311,1,-2.21,-0.0079,89.2,19.3,-0.127,306245,2769798,0,"光復南路","住宅大樓(11層+)",16.0,42.9,0.026,0.0653,-0.0302],[1312,1,-1.51,-0.0666,95.3,19.3,-0.129,306245,2769797,1,"光復南路","住宅大樓(11層+)",16.0,27.3,-0.0221,0.0691,-0.0309],[1313,2,-8.42,-0.0989,90.4,16.6,-0.232,306223,2769698,0,"光復南路","住宅大樓(11層+)",37.0,28.8,-0.0779,-0.1342,-0.0554],[1314,2,-8.13,0.017,98.0,16.5,-0.225,306219,2769699,0,"光復南路","住宅大樓(11層+)",37.0,38.8,0.0342,-0.0003,-0.0536],[1315,1,-1.63,-0.0549,98.2,18.9,-0.131,306239,2769792,0,"光復南路","住宅大樓(11層+)",16.0,41.2,-0.0233,0.0646,-0.0314],[1316,2,-6.26,-0.207,81.1,16.2,-0.21,306202,2769672,0,"延吉街","華廈(10層以下)",33.0,43.9,-0.1698,-0.1226,-0.0502],[1317,2,-8.36,0.0794,117.8,16.6,-0.247,306236,2769667,1,"光復南路","住宅大樓(11層+)",37.0,28.8,0.1023,0.0882,-0.0591],[1318,2,-8.26,-0.2093,85.0,16.7,-0.248,306239,2769671,0,"光復南路","住宅大樓(11層+)",37.0,36.4,-0.182,-0.1975,-0.0593],[1319,1,-1.31,-0.1127,93.1,19.2,-0.126,306243,2769797,1,"光復南路","住宅大樓(11層+)",16.0,40.8,-0.0648,0.0226,-0.0302],[1320,1,-8.86,-0.0158,114.5,15.6,0.055,303058,2768450,0,"羅斯福路三段","住宅大樓(11層+)",49.0,34.6,-0.0404,-0.0803,0.0131],[1321,1,-10.08,0.0099,98.8,16.6,0.121,303130,2768451,0,"浦城街２４巷","華廈(10層以下)",45.0,64.6,-0.06,-0.0059,0.0289],[1322,1,-0.91,-0.0638,91.3,17.6,-0.099,302936,2768605,0,"羅斯福路三段","住宅大樓(11層+)",42.0,33.4,-0.0764,-0.094,-0.0237],[1323,1,-4.79,-0.0149,102.9,18.7,-0.042,303044,2768534,0,"浦城街６巷","華廈(10層以下)",46.0,13.7,-0.039,-0.0619,-0.01],[1324,1,-4.1,0.0475,95.8,16.4,-0.017,303010,2768506,1,"羅斯福路三段","住宅大樓(11層+)",42.0,44.0,0.0316,0.0389,-0.004],[1325,2,0.47,-0.2572,96.3,18.0,-0.301,302913,2768671,0,"羅斯福路二段","住宅大樓(11層+)",43.0,14.5,-0.2573,-0.0386,-0.0718],[1326,1,-3.83,-0.0764,97.7,17.6,-0.1,302936,2768607,0,"羅斯福路二段","住宅大樓(11層+)",49.0,40.3,-0.0739,-0.1335,-0.0238],[1327,1,-5.72,0.2069,120.3,20.7,0.077,303112,2768534,0,"浦城街６巷","華廈(10層以下)",46.0,40.6,0.1819,0.132,0.0185],[1328,1,-7.67,0.054,112.4,17.2,-0.051,302976,2768552,0,"羅斯福路二段１１７巷","華廈(10層以下)",50.0,24.4,0.0442,-0.0601,-0.0122],[1329,1,-4.39,0.0779,108.0,15.6,0.051,303056,2768452,0,"羅斯福路三段","住宅大樓(11層+)",41.0,38.1,0.0576,0.073,0.0122],[1330,1,-0.57,0.2284,142.2,17.6,-0.099,302937,2768604,0,"羅斯福路二段","住宅大樓(11層+)",52.0,21.4,0.2151,0.1544,-0.0237],[1331,1,-4.97,-0.1196,95.8,19.2,-0.089,303038,2768557,0,"浦城街６巷","華廈(10層以下)",46.0,41.2,-0.1027,-0.0859,-0.0212],[1332,0,-4.47,0.143,125.7,17.9,0.28,303228,2768457,0,"師大路８０巷","華廈(10層以下)",45.0,13.8,0.0581,0.0228,0.0669],[1333,1,-2.47,0.1586,136.0,17.6,-0.099,302938,2768605,0,"羅斯福路二段","住宅大樓(11層+)",49.0,36.6,0.1614,0.1471,-0.0237],[1334,2,0.08,-0.2341,101.0,18.8,-0.415,303277,2768239,0,"羅斯福路三段","住宅大樓(11層+)",44.0,15.8,-0.1294,-0.084,-0.0991],[1335,1,-3.97,-0.0494,107.4,18.7,-0.042,303044,2768534,0,"浦城街６巷","華廈(10層以下)",46.0,13.7,-0.0704,-0.0816,-0.01],[1336,1,-1.42,0.2482,146.9,17.5,-0.083,302949,2768585,0,"羅斯福路二段","住宅大樓(11層+)",53.0,20.4,0.2266,0.1733,-0.0197],[1337,1,-4.08,0.0053,112.9,18.7,-0.039,303046,2768534,0,"浦城街６巷","華廈(10層以下)",46.0,13.7,-0.0135,-0.0337,-0.0094],[1338,2,0.96,-0.2377,104.6,18.0,-0.297,302914,2768672,0,"羅斯福路二段","住宅大樓(11層+)",43.0,14.5,-0.2271,-0.0167,-0.0709],[1339,0,-6.96,0.0947,109.6,17.8,0.273,303223,2768457,0,"師大路８０巷","華廈(10層以下)",45.0,54.4,0.0363,0.0575,0.0652],[1340,2,1.42,-0.275,89.0,18.1,-0.23,302923,2768660,0,"羅斯福路二段","住宅大樓(11層+)",43.0,44.8,-0.2761,-0.0767,-0.0549],[1341,1,-1.26,0.2051,134.6,18.8,-0.112,302954,2768647,1,"羅斯福路二段８１巷","華廈(10層以下)",45.0,13.5,0.1905,0.0347,-0.0268],[1342,1,-4.05,0.1078,125.2,18.7,-0.041,303044,2768533,0,"浦城街６巷","華廈(10層以下)",46.0,13.7,0.0884,0.0722,-0.0097],[1343,1,-8.02,0.1109,133.4,15.6,0.057,303059,2768449,0,"羅斯福路三段","住宅大樓(11層+)",49.0,45.2,0.0948,0.0598,0.0136],[1344,2,-0.25,-0.2054,106.4,18.8,-0.41,303277,2768241,0,"羅斯福路三段","住宅大樓(11層+)",44.0,12.9,-0.1085,-0.0978,-0.0979],[1345,1,-7.92,-0.0028,126.5,15.7,0.044,303047,2768458,0,"羅斯福路三段","住宅大樓(11層+)",49.0,33.6,-0.0261,-0.0404,0.0106],[1346,1,-5.32,-0.0078,100.5,14.8,0.077,303081,2768422,1,"羅斯福路三段","住宅大樓(11層+)",42.0,37.4,-0.0381,-0.047,0.0183],[1347,1,-3.4,0.1985,129.0,17.6,-0.081,302951,2768587,0,"羅斯福路二段","住宅大樓(11層+)",49.0,55.1,0.2099,0.169,-0.0193],[1348,1,-1.28,0.1959,132.4,17.6,-0.082,302951,2768587,0,"羅斯福路二段","住宅大樓(11層+)",49.0,29.3,0.185,0.1473,-0.0195],[1349,1,-7.67,0.2022,148.6,15.7,0.041,303044,2768460,0,"羅斯福路三段","住宅大樓(11層+)",49.0,55.1,0.1848,0.1724,0.0097],[1350,1,-7.88,0.1401,153.9,15.7,0.045,303048,2768456,0,"羅斯福路三段","住宅大樓(11層+)",49.0,33.6,0.1137,0.1001,0.0108],[1351,1,-0.84,-0.2844,96.2,18.3,-0.16,302932,2768652,1,"羅斯福路二段","住宅大樓(11層+)",43.0,56.2,-0.2864,-0.0804,-0.0382],[1352,1,-1.13,0.2779,152.3,17.5,-0.088,302946,2768589,0,"羅斯福路二段","住宅大樓(11層+)",49.0,29.4,0.2623,0.2268,-0.021],[1353,1,-9.3,-0.0863,101.9,16.6,0.121,303130,2768451,0,"浦城街２４巷","華廈(10層以下)",45.0,64.6,-0.1542,-0.0917,0.0289],[1354,1,-4.85,-0.2448,88.7,15.5,0.054,303056,2768446,0,"羅斯福路三段","住宅大樓(11層+)",40.0,23.7,-0.2778,-0.2734,0.0129],[1355,1,-7.73,0.1352,140.4,15.5,0.047,303050,2768453,0,"羅斯福路三段","住宅大樓(11層+)",49.0,54.4,0.132,0.1094,0.0112],[1356,1,-4.5,0.2772,164.6,21.7,0.088,303138,2768554,0,"浦城街６巷","華廈(10層以下)",55.0,17.6,0.2529,0.1346,0.0209],[1357,2,1.01,-0.2517,108.7,18.0,-0.299,302914,2768672,0,"羅斯福路二段","住宅大樓(11層+)",43.0,15.3,-0.2258,-0.0198,-0.0714],[1358,1,-4.72,-0.1407,90.3,15.4,0.091,303099,2768437,0,"浦城街２６巷","華廈(10層以下)",44.0,66.6,-0.1171,-0.1426,0.0217],[1359,2,0.04,-0.1362,122.0,18.8,-0.413,303278,2768239,1,"羅斯福路三段","住宅大樓(11層+)",44.0,12.9,-0.0304,0.026,-0.0986],[1360,2,1.47,-0.2708,109.2,18.0,-0.3,302913,2768671,0,"羅斯福路二段","住宅大樓(11層+)",43.0,14.5,-0.257,-0.0205,-0.0716],[1361,0,-4.34,0.1753,135.5,17.9,0.284,303229,2768459,0,"師大路８０巷","華廈(10層以下)",45.0,22.1,0.0933,0.0746,0.0679],[1362,1,-0.2,-0.2177,106.0,17.5,-0.103,302931,2768613,0,"羅斯福路二段","住宅大樓(11層+)",43.0,27.3,-0.2301,-0.0711,-0.0245],[1363,1,-6.46,-0.196,100.3,17.2,-0.05,302974,2768553,0,"羅斯福路二段１１７巷","華廈(10層以下)",49.0,26.5,-0.1944,-0.272,-0.012],[1364,1,-4.16,0.0726,126.0,21.7,0.088,303138,2768554,1,"浦城街６巷","華廈(10層以下)",55.0,33.4,0.049,-0.0324,0.0209],[1365,1,1.4,0.3037,115.1,27.2,0.045,304682,2770251,0,"仁愛路四段","住宅大樓(11層+)",42.0,79.9,0.2588,0.1112,0.0107],[1366,1,7.55,0.2346,119.7,32.9,-0.046,304396,2769852,0,"建國南路一段２９１巷","住宅大樓(11層+)",41.0,26.4,0.1935,0.1982,-0.0109],[1367,1,15.6,0.1741,108.0,39.7,0.027,304455,2769990,0,"仁愛路三段１１８巷","華廈(10層以下)",38.0,33.5,0.1474,0.1108,0.0065],[1368,0,6.04,0.3266,121.8,30.2,0.245,304705,2770133,0,"仁愛路三段","住宅大樓(11層+)",32.0,56.2,0.2478,0.121,0.0585],[1369,0,2.72,0.0073,108.9,24.7,0.579,304832,2769872,0,"復興南路一段","住宅大樓(11層+)",44.0,45.1,-0.1236,-0.0298,0.1384],[1370,0,10.23,0.0661,101.6,32.4,0.154,304633,2770180,0,"忠孝東路三段２４８巷","華廈(10層以下)",39.0,41.3,0.0184,0.0508,0.0369],[1371,1,4.18,-0.0338,94.6,27.8,0.039,304671,2770247,0,"仁愛路三段１２３巷","華廈(10層以下)",44.0,61.9,-0.0496,-0.0394,0.0094],[1372,0,6.04,-0.1038,86.6,23.9,0.588,304838,2769848,0,"復興南路一段","住宅大樓(11層+)",9.0,45.6,-0.2351,-0.0541,0.1405],[1373,0,4.85,0.1777,122.2,24.7,0.581,304831,2769870,0,"復興南路一段","住宅大樓(11層+)",44.0,41.3,0.0235,0.042,0.1387],[1374,0,6.14,0.234,114.9,27.3,0.239,304738,2770164,0,"仁愛路三段１２３巷","華廈(10層以下)",16.0,49.4,0.1814,0.0644,0.0571],[1375,0,5.01,0.0878,105.0,26.7,0.232,304741,2770179,0,"仁愛路三段１２３巷","華廈(10層以下)",36.0,41.8,0.0168,0.0449,0.0553],[1376,0,6.25,0.1457,105.7,27.3,0.239,304737,2770164,0,"仁愛路三段１２３巷","華廈(10層以下)",16.0,49.4,0.0903,-0.0196,0.0571],[1377,0,5.15,0.2281,137.0,25.5,0.625,304803,2769829,0,"信義路三段１４７巷","華廈(10層以下)",52.0,42.9,0.1025,0.1798,0.1493],[1378,0,4.98,0.2783,117.0,29.3,0.246,304719,2770135,0,"仁愛路三段","住宅大樓(11層+)",32.0,57.2,0.1924,0.0651,0.0587],[1379,0,-2.82,-0.0571,88.1,20.3,0.324,304895,2770033,0,"復興南路一段","住宅大樓(11層+)",41.0,80.0,-0.1224,-0.0679,0.0775],[1380,1,5.96,0.0279,113.4,27.8,0.044,304672,2770246,0,"仁愛路三段１２３巷","華廈(10層以下)",44.0,14.3,-0.0159,0.1342,0.0105],[1381,0,7.08,0.1929,146.7,25.5,0.628,304802,2769828,0,"信義路三段１４７巷","華廈(10層以下)",52.0,10.5,0.0431,0.0605,0.1499],[1382,0,4.63,0.2568,121.8,30.5,0.355,304708,2770055,0,"仁愛路三段","住宅大樓(11層+)",39.0,55.7,0.1413,0.0641,0.0847],[1383,1,8.99,-0.0053,99.9,30.0,0.078,304644,2770226,0,"仁愛路三段１２３巷","華廈(10層以下)",27.0,43.5,-0.0417,-0.049,0.0186],[1384,0,7.09,0.175,143.6,25.5,0.625,304804,2769829,0,"信義路三段１４７巷","華廈(10層以下)",52.0,11.3,0.0261,0.0429,0.1493],[1385,0,1.96,0.3315,155.3,24.7,0.581,304831,2769870,0,"復興南路一段","住宅大樓(11層+)",55.0,55.8,0.1893,0.1896,0.1387],[1386,0,3.99,0.0788,107.8,24.7,0.234,304782,2770186,0,"仁愛路三段１４３巷","華廈(10層以下)",22.0,44.5,0.0115,-0.04,0.0559],[1387,1,9.99,0.214,131.3,32.1,-0.042,304419,2769823,0,"建國南路一段２９１巷","華廈(10層以下)",41.0,31.2,0.1997,0.1614,-0.0101],[1388,0,4.44,0.231,150.0,24.7,0.58,304831,2769871,1,"復興南路一段","住宅大樓(11層+)",55.0,26.1,0.0725,0.0063,0.1386],[1389,0,4.18,0.2418,152.2,24.7,0.58,304831,2769872,0,"復興南路一段","住宅大樓(11層+)",55.0,23.0,0.0881,0.0116,0.1386],[1390,0,5.1,0.0684,137.2,25.5,0.625,304803,2769830,0,"信義路三段１４７巷","華廈(10層以下)",52.0,20.6,-0.0534,-0.0065,0.1493],[1391,0,2.02,0.0962,127.9,24.7,0.579,304833,2769872,0,"復興南路一段","住宅大樓(11層+)",55.0,48.4,-0.0338,-0.0709,0.1382],[1392,0,2.22,0.3486,147.6,24.6,0.58,304832,2769870,0,"復興南路一段","住宅大樓(11層+)",55.0,73.6,0.2251,0.1578,0.1386],[1393,0,2.26,0.0386,122.7,24.7,0.58,304832,2769871,1,"復興南路一段","住宅大樓(11層+)",55.0,47.3,-0.0985,-0.1179,0.1385],[1394,0,1.89,0.1625,145.2,24.7,0.581,304831,2769871,0,"復興南路一段","住宅大樓(11層+)",55.0,35.0,0.0272,0.0088,0.1388],[1395,0,4.41,0.3241,166.7,24.7,0.581,304831,2769871,0,"復興南路一段","住宅大樓(11層+)",55.0,23.2,0.1647,0.1019,0.1387],[1396,0,7.34,0.2932,166.3,25.5,0.625,304804,2769829,0,"信義路三段１４７巷","華廈(10層以下)",52.0,8.3,0.1535,0.1371,0.1492],[1397,0,2.04,0.2606,158.8,24.7,0.58,304832,2769870,0,"復興南路一段","住宅大樓(11層+)",55.0,37.9,0.1236,0.1085,0.1385],[1398,0,2.08,-0.0372,119.8,24.7,0.58,304832,2769870,0,"復興南路一段","住宅大樓(11層+)",55.0,35.1,-0.1769,-0.1839,0.1385],[1399,0,3.05,0.2561,154.8,24.7,0.58,304832,2769871,0,"復興南路一段","住宅大樓(11層+)",55.0,40.0,0.1414,0.0106,0.1386],[1400,0,0.6,0.1787,147.4,24.7,0.58,304832,2769870,0,"復興南路一段","住宅大樓(11層+)",55.0,51.4,0.0862,0.0047,0.1386],[1401,0,-0.2,-0.027,92.9,20.3,0.322,304896,2770033,0,"復興南路一段","住宅大樓(11層+)",41.0,71.0,-0.1014,-0.1254,0.077],[1402,0,4.17,0.2478,150.4,24.6,0.58,304834,2769868,0,"復興南路一段","住宅大樓(11層+)",55.0,27.6,0.0943,0.0152,0.1386],[1403,0,6.47,0.2892,130.0,27.3,0.239,304739,2770165,0,"仁愛路三段１２３巷","華廈(10層以下)",16.0,49.4,0.2438,0.0921,0.0572],[1404,0,2.37,0.2341,148.1,24.7,0.58,304831,2769872,0,"復興南路一段","住宅大樓(11層+)",55.0,49.8,0.0959,0.078,0.1385],[1405,0,2.33,0.087,129.7,24.7,0.581,304831,2769870,0,"復興南路一段","住宅大樓(11層+)",55.0,46.5,-0.0523,-0.0662,0.1387],[1406,1,8.8,0.0241,112.7,32.9,-0.046,304396,2769852,1,"建國南路一段２９１巷","住宅大樓(11層+)",41.0,26.4,-0.0094,0.009,-0.0109],[1407,0,6.72,0.2271,130.5,29.0,0.61,304769,2769872,0,"復興南路一段３４０巷","華廈(10層以下)",38.0,38.8,0.0856,0.0078,0.1457],[1408,2,2.04,-0.2778,72.2,24.6,-0.4,304310,2770478,0,"忠孝東路三段","住宅大樓(11層+)",41.0,33.5,-0.2007,-0.1105,-0.0956],[1409,1,-3.93,0.104,92.7,26.6,-0.012,304253,2770779,0,"市民大道三段","住宅大樓(11層+)",49.0,97.3,0.0939,0.0053,-0.0028],[1410,2,2.83,-0.2704,75.7,24.7,-0.332,304254,2770477,0,"忠孝東路三段","住宅大樓(11層+)",41.0,27.1,-0.2172,-0.127,-0.0793],[1411,2,2.96,-0.0693,93.9,24.8,-0.406,304321,2770478,0,"忠孝東路三段","住宅大樓(11層+)",41.0,33.4,0.0248,0.1154,-0.0969],[1412,2,3.8,-0.1879,84.6,24.7,-0.332,304254,2770476,0,"忠孝東路三段","住宅大樓(11層+)",41.0,33.7,-0.1183,-0.0298,-0.0794],[1413,2,3.87,-0.1213,93.3,24.7,-0.336,304256,2770476,0,"忠孝東路三段","住宅大樓(11層+)",41.0,43.3,-0.0622,0.0251,-0.0803],[1414,2,3.73,0.0048,108.2,24.7,-0.333,304255,2770475,0,"忠孝東路三段","住宅大樓(11層+)",46.0,38.8,0.0739,0.0773,-0.0796],[1415,1,-11.26,-0.0041,100.4,12.1,-0.109,305877,2770733,0,"延吉街","華廈(10層以下)",41.0,14.9,-0.0089,0.0364,-0.0261],[1416,0,-8.45,0.0904,96.3,12.2,0.166,305890,2770400,0,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,43.0,0.0414,0.0122,0.0397],[1417,1,-4.71,0.13,115.0,15.0,0.042,306040,2770418,0,"光復南路２４０巷","住宅大樓(11層+)",45.0,20.3,0.0943,0.1193,0.0101],[1418,1,-4.99,0.0504,92.6,10.8,-0.05,305748,2770434,0,"忠孝東路四段","住宅大樓(11層+)",3.0,49.7,0.0564,-0.0645,-0.012],[1419,1,-3.21,-0.0916,79.8,17.9,-0.104,306000,2770327,0,"延吉街","華廈(10層以下)",35.0,48.7,-0.0899,-0.0634,-0.0249],[1420,1,-11.25,0.0003,100.3,12.1,-0.109,305877,2770734,0,"延吉街","華廈(10層以下)",41.0,16.3,-0.0041,0.0415,-0.0261],[1421,0,-5.45,0.011,105.0,12.8,0.147,305958,2770421,0,"延吉街","華廈(10層以下)",40.0,14.9,-0.0248,0.0449,0.0352],[1422,1,1.64,-0.131,87.9,19.9,-0.105,306207,2770508,0,"忠孝東路三段","住宅大樓(11層+)",41.0,32.4,-0.1344,-0.1035,-0.0251],[1423,1,0.61,-0.0226,92.3,21.0,-0.027,305788,2770225,0,"忠孝東路四段２１６巷","華廈(10層以下)",17.0,26.9,-0.0417,-0.0658,-0.0065],[1424,1,-15.83,0.2149,132.6,10.4,0.074,305762,2770701,1,"敦化南路一段１６１巷","住宅大樓(11層+)",51.0,31.1,0.1384,0.1219,0.0177],[1425,1,-3.77,-0.1358,68.5,12.5,-0.037,305984,2770534,0,"延吉街１３７巷","華廈(10層以下)",6.0,70.0,-0.0805,-0.0607,-0.0088],[1426,1,-4.95,0.0914,96.7,10.8,-0.046,305747,2770432,0,"忠孝東路四段","住宅大樓(11層+)",3.0,49.7,0.0954,-0.0234,-0.011],[1427,1,-8.5,-0.0318,96.3,10.4,0.095,305717,2770617,0,"敦化南路一段１８７巷","華廈(10層以下)",10.0,17.6,-0.0791,0.0215,0.0228],[1428,1,-5.24,0.0644,92.7,10.7,-0.05,305756,2770433,1,"忠孝東路四段","住宅大樓(11層+)",3.0,51.8,0.0735,-0.0575,-0.012],[1429,1,-7.34,-0.013,102.2,12.0,0.115,305848,2770508,0,"忠孝東路四段","住宅大樓(11層+)",36.0,13.6,-0.0675,-0.0485,0.0274],[1430,1,-8.13,0.0492,85.4,11.4,0.043,305819,2770608,0,"忠孝東路四段２２３巷","華廈(10層以下)",2.0,56.8,0.0444,-0.0373,0.0102],[1431,1,-13.6,0.267,136.3,10.4,0.073,305762,2770701,0,"敦化南路一段１６１巷","住宅大樓(11層+)",51.0,17.0,0.1723,0.1338,0.0175],[1432,1,-7.19,-0.113,92.9,12.0,0.115,305848,2770509,0,"忠孝東路四段","住宅大樓(11層+)",36.0,14.0,-0.1711,-0.1433,0.0275],[1433,1,-7.22,-0.1025,90.7,12.2,0.064,305794,2770384,0,"忠孝東路四段２１６巷","華廈(10層以下)",9.0,13.6,-0.1392,-0.2202,0.0152],[1434,1,-15.56,0.3421,127.0,10.4,0.072,305763,2770699,0,"敦化南路一段１６１巷","住宅大樓(11層+)",51.0,68.4,0.2813,0.1809,0.0172],[1435,1,-2.56,0.0775,116.1,15.6,0.081,305954,2770349,0,"延吉街１２６巷","華廈(10層以下)",12.0,19.4,0.1086,0.0662,0.0194],[1436,1,-5.57,-0.0161,81.9,10.5,-0.055,305764,2770458,0,"忠孝東路四段","住宅大樓(11層+)",3.0,60.8,-0.0004,-0.131,-0.0131],[1437,1,-8.04,0.2306,109.5,10.4,0.095,305732,2770563,1,"忠孝東路四段２０５巷","華廈(10層以下)",17.0,51.2,0.1867,0.1532,0.0228],[1438,1,-15.07,-0.3781,76.0,10.5,0.084,305757,2770699,0,"敦化南路一段１６１巷","住宅大樓(11層+)",52.0,34.0,-0.4374,-0.4736,0.0202],[1439,1,-14.58,0.1387,110.1,10.5,0.079,305760,2770699,0,"敦化南路一段１６１巷","住宅大樓(11層+)",52.0,68.1,0.0886,-0.0092,0.0189],[1440,0,-7.0,-0.2214,85.5,12.4,0.156,305924,2770417,0,"忠孝東路四段２４８巷","華廈(10層以下)",38.0,42.1,-0.2265,-0.0561,0.0374],[1441,1,0.23,-0.3911,31.3,18.3,0.002,306201,2770603,0,"光復南路１８０巷","住宅大樓(11層+)",6.0,147.0,-0.3756,-0.158,0.0005],[1442,1,5.24,-0.0011,94.9,21.3,-0.092,306239,2770496,0,"忠孝東路四段","住宅大樓(11層+)",18.0,50.6,0.0234,0.0619,-0.0221],[1443,1,-2.54,-0.0062,93.6,15.1,0.077,305767,2770347,0,"敦化南路一段２３３巷","華廈(10層以下)",6.0,42.9,-0.0285,-0.1178,0.0183],[1444,1,-4.94,0.0315,94.2,10.5,-0.083,305760,2770456,0,"忠孝東路四段","住宅大樓(11層+)",16.0,60.4,0.051,-0.0146,-0.0199],[1445,1,-6.21,-0.1281,96.7,12.0,0.115,305848,2770508,0,"忠孝東路四段","住宅大樓(11層+)",36.0,15.2,-0.1732,-0.1347,0.0274],[1446,1,-5.85,-0.0024,90.0,11.2,0.113,305860,2770449,0,"忠孝東路四段","住宅大樓(11層+)",16.0,60.2,-0.0206,-0.0919,0.0269],[1447,1,-8.68,-0.1198,83.6,12.5,-0.112,306011,2770615,0,"延吉街１３１巷","華廈(10層以下)",36.0,45.5,-0.0936,-0.0292,-0.0266],[1448,1,-4.45,0.099,105.4,17.0,0.093,306164,2770773,0,"光復南路９６巷","華廈(10層以下)",33.0,39.8,0.0756,0.1358,0.0222],[1449,1,-9.03,0.0158,94.3,12.5,-0.136,306009,2770651,0,"延吉街９７巷","華廈(10層以下)",39.0,46.5,0.048,0.1312,-0.0324],[1450,1,-4.95,0.1831,116.8,10.4,0.133,305748,2770562,0,"忠孝東路四段２０５巷","住宅大樓(11層+)",14.0,45.0,0.1452,0.1048,0.0317],[1451,1,-8.97,0.0516,98.0,10.4,0.134,305748,2770561,0,"忠孝東路四段２０５巷","華廈(10層以下)",6.0,66.8,0.0378,0.004,0.0319],[1452,1,-4.78,0.0179,98.9,10.5,0.101,305746,2770540,0,"忠孝東路四段２０５巷","住宅大樓(11層+)",14.0,45.0,-0.0116,-0.0519,0.0241],[1453,0,-7.57,-0.0121,94.5,12.3,0.178,305921,2770453,0,"忠孝東路四段","住宅大樓(11層+)",7.0,61.4,-0.0209,0.0233,0.0425],[1454,1,-5.7,-0.1293,82.5,14.4,0.112,305949,2770367,0,"延吉街","華廈(10層以下)",24.0,44.3,-0.1608,-0.1581,0.0268],[1455,1,-5.6,0.0904,101.7,11.5,0.11,305811,2770519,0,"忠孝東路四段","住宅大樓(11層+)",36.0,55.3,0.0535,0.0376,0.0263],[1456,1,-9.37,-0.276,75.3,12.4,-0.145,305969,2770628,0,"延吉街１３１巷","華廈(10層以下)",34.0,34.9,-0.2502,-0.2197,-0.0347],[1457,1,-5.04,0.1554,114.8,10.5,0.103,305746,2770543,0,"忠孝東路四段２０５巷","住宅大樓(11層+)",14.0,45.0,0.1187,0.0807,0.0247],[1458,1,-6.25,-0.2092,93.4,15.0,0.042,306040,2770417,1,"光復南路２４０巷","住宅大樓(11層+)",45.0,26.6,-0.2239,-0.111,0.0101],[1459,1,-6.25,-0.0582,106.6,13.0,0.112,305987,2770448,0,"忠孝東路四段","住宅大樓(11層+)",37.0,12.2,-0.104,-0.1174,0.0268],[1460,1,4.67,-0.1115,94.8,21.3,-0.093,306238,2770497,0,"忠孝東路四段","住宅大樓(11層+)",18.0,27.7,-0.0992,-0.1266,-0.0221],[1461,1,-4.82,0.1116,105.8,10.3,-0.122,305745,2770460,1,"忠孝東路四段","住宅大樓(11層+)",3.0,48.9,0.1433,0.0522,-0.0291],[1462,1,-5.01,0.0677,99.3,15.9,0.118,306164,2770656,0,"光復南路１１６巷","華廈(10層以下)",39.0,50.3,0.0326,0.153,0.0283],[1463,1,-2.49,-0.008,93.9,17.9,-0.104,305999,2770326,0,"延吉街","華廈(10層以下)",35.0,47.6,-0.0015,0.0391,-0.0249],[1464,1,-1.71,-0.0603,88.9,18.0,0.041,305851,2770274,1,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,42.2,-0.0778,-0.0943,0.0097],[1465,1,-8.99,-0.1802,84.3,12.4,-0.124,305979,2770607,0,"延吉街１３１巷","華廈(10層以下)",30.0,31.7,-0.1605,-0.1494,-0.0296],[1466,0,-7.78,-0.025,93.0,12.0,0.147,305877,2770400,1,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,42.0,-0.0658,-0.089,0.0352],[1467,1,-6.32,0.1641,127.4,12.3,0.061,305785,2770385,0,"忠孝東路四段２１６巷","華廈(10層以下)",9.0,13.6,0.1331,0.0728,0.0146],[1468,1,-0.98,0.1812,107.9,19.8,0.002,306230,2770609,0,"光復南路１８０巷","住宅大樓(11層+)",6.0,54.0,0.1665,0.1207,0.0005],[1469,1,-6.45,0.0207,114.4,12.0,0.113,305849,2770507,0,"忠孝東路四段","住宅大樓(11層+)",36.0,14.0,-0.032,0.0101,0.0271],[1470,1,-0.96,-0.018,105.6,16.2,-0.049,306091,2770495,0,"忠孝東路四段","住宅大樓(11層+)",12.0,21.3,-0.006,-0.087,-0.0117],[1471,1,-6.26,0.0477,114.6,12.3,0.061,305785,2770385,0,"忠孝東路四段２１６巷","華廈(10層以下)",9.0,11.9,0.0143,-0.04,0.0147],[1472,1,-10.48,-0.037,94.2,10.5,0.057,305769,2770712,0,"敦化南路一段１６１巷","華廈(10層以下)",41.0,40.2,-0.0745,-0.047,0.0135],[1473,1,-3.99,0.085,98.1,16.9,0.042,306177,2770617,0,"光復南路１８０巷","住宅大樓(11層+)",6.0,54.0,0.0629,0.0164,0.01],[1474,1,-5.76,0.0234,114.8,13.4,-0.015,306012,2770514,0,"忠孝東路四段","住宅大樓(11層+)",36.0,12.6,0.011,-0.0148,-0.0035],[1475,1,-6.51,0.1454,128.5,12.0,0.114,305847,2770509,1,"忠孝東路四段","住宅大樓(11層+)",36.0,15.2,0.0946,0.1311,0.0273],[1476,0,-7.39,0.2991,132.9,18.3,0.168,305924,2770287,0,"忠孝東路四段２４８巷","住宅大樓(11層+)",41.0,58.5,0.228,0.2422,0.0401],[1477,0,-7.89,-0.0813,87.8,12.1,0.162,305886,2770401,0,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,41.2,-0.1232,-0.1461,0.0386],[1478,1,-5.72,-0.0135,98.9,18.3,0.12,306249,2770769,0,"光復南路","住宅大樓(11層+)",42.0,32.8,-0.0859,-0.1544,0.0286],[1479,1,-6.16,-0.1378,96.8,13.0,0.112,305986,2770449,0,"忠孝東路四段","住宅大樓(11層+)",36.0,13.6,-0.182,-0.1947,0.0269],[1480,1,-6.41,0.1409,111.7,13.3,0.097,305873,2770366,0,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,38.2,0.1087,0.0991,0.0231],[1481,1,-5.31,-0.0544,91.0,14.7,0.097,305885,2770350,0,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,38.2,-0.0818,-0.0905,0.0232],[1482,1,-8.29,0.0331,104.0,11.5,0.111,305811,2770520,0,"忠孝東路四段","住宅大樓(11層+)",36.0,58.7,0.0065,0.0489,0.0264],[1483,1,4.67,-0.0435,100.0,21.3,-0.092,306240,2770495,0,"忠孝東路四段","住宅大樓(11層+)",18.0,30.7,-0.0296,-0.0508,-0.022],[1484,1,-3.43,0.8837,234.8,14.9,0.092,305780,2770352,0,"敦化南路一段２３３巷","華廈(10層以下)",6.0,36.8,0.855,0.7536,0.022],[1485,1,5.68,0.0751,99.8,21.8,-0.077,306253,2770527,1,"光復南路","住宅大樓(11層+)",14.0,57.1,0.0975,0.1407,-0.0183],[1486,1,-8.99,0.024,107.2,12.4,-0.169,305930,2770613,0,"延吉街","華廈(10層以下)",16.0,18.4,0.0625,0.0128,-0.0403],[1487,1,-6.57,-0.1056,100.9,11.5,0.096,305818,2770506,0,"忠孝東路四段","住宅大樓(11層+)",36.0,13.6,-0.1546,-0.106,0.023],[1488,1,-3.71,-0.0011,96.7,15.8,0.048,305850,2770326,1,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,37.8,-0.0221,-0.0381,0.0116],[1489,1,-4.87,0.3171,126.7,19.5,0.129,306259,2770850,0,"光復南路","住宅大樓(11層+)",44.0,53.5,0.243,0.2334,0.0308],[1490,1,-6.56,0.0347,115.6,12.0,0.115,305848,2770508,0,"忠孝東路四段","住宅大樓(11層+)",36.0,13.6,-0.0157,0.0201,0.0274],[1491,1,-15.11,0.2052,140.1,10.4,0.074,305762,2770700,0,"敦化南路一段１６１巷","住宅大樓(11層+)",52.0,33.3,0.1336,0.1269,0.0177],[1492,1,4.85,-0.0848,96.8,21.7,-0.075,306248,2770532,0,"光復南路","住宅大樓(11層+)",14.0,25.3,-0.0664,-0.1405,-0.018],[1493,1,-6.07,-0.0155,110.4,13.0,0.114,305986,2770447,0,"忠孝東路四段","住宅大樓(11層+)",36.0,12.7,-0.0629,-0.0689,0.0271],[1494,1,-5.81,0.0946,96.1,10.7,0.028,305817,2770438,0,"忠孝東路四段","住宅大樓(11層+)",16.0,71.3,0.0892,-0.003,0.0067],[1495,0,-4.92,0.0112,100.7,12.4,0.158,305923,2770416,0,"忠孝東路四段２４８巷","華廈(10層以下)",38.0,40.9,-0.0145,0.0739,0.0377],[1496,1,-6.84,-0.0492,100.9,10.6,-0.027,305783,2770446,0,"忠孝東路三段","住宅大樓(11層+)",41.0,36.1,-0.0752,-0.0175,-0.0065],[1497,1,-6.41,-0.029,105.4,12.2,0.062,305794,2770384,0,"忠孝東路四段２１６巷","華廈(10層以下)",9.0,13.6,-0.0623,-0.1248,0.0149],[1498,0,-5.75,0.1187,105.0,12.4,0.187,305929,2770452,0,"忠孝東路四段","住宅大樓(11層+)",7.0,47.6,0.0904,0.0337,0.0447],[1499,1,-4.38,0.0102,92.3,16.3,0.129,305937,2770327,0,"忠孝東路四段２４８巷","華廈(10層以下)",33.0,55.1,-0.0377,-0.0009,0.0309],[1500,1,-6.49,-0.0538,111.8,12.0,0.115,305849,2770508,0,"忠孝東路四段","住宅大樓(11層+)",36.0,13.6,-0.1081,-0.0488,0.0275],[1501,1,-2.6,-0.0058,113.4,16.4,-0.08,306108,2770509,0,"忠孝東路四段","住宅大樓(11層+)",12.0,41.1,0.0278,0.0883,-0.019],[1502,1,-8.9,-0.1606,93.3,12.9,-0.066,306056,2770677,0,"延吉街１３１巷","華廈(10層以下)",36.0,24.9,-0.1582,-0.1337,-0.0158],[1503,1,-10.1,0.0003,98.3,11.9,-0.075,305852,2770723,1,"延吉街６２巷","華廈(10層以下)",41.0,48.8,0.0018,0.0658,-0.0179],[1504,1,-3.56,-0.1073,102.4,14.6,-0.016,306044,2770501,0,"忠孝東路四段","住宅大樓(11層+)",27.0,22.9,-0.117,-0.121,-0.0038],[1505,1,-3.66,0.0352,108.6,14.6,-0.014,306045,2770499,1,"忠孝東路四段","住宅大樓(11層+)",34.0,43.1,0.0269,0.0729,-0.0033],[1506,1,-6.57,-0.0451,96.2,12.8,0.11,305855,2770374,0,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,42.5,-0.0833,-0.0961,0.0263],[1507,1,-4.15,-0.1532,91.8,14.3,-0.009,306036,2770501,0,"忠孝東路四段","住宅大樓(11層+)",34.0,37.9,-0.1629,-0.1286,-0.0022],[1508,1,-6.15,0.0941,129.8,13.0,0.113,305986,2770448,0,"忠孝東路四段","住宅大樓(11層+)",36.0,11.8,0.0463,0.0568,0.0271],[1509,1,-10.31,-0.1043,90.2,11.4,-0.043,305832,2770726,0,"延吉街６２巷","華廈(10層以下)",41.0,45.3,-0.1141,-0.0526,-0.0104],[1510,1,4.89,-0.0302,110.0,20.8,-0.099,306189,2770433,0,"忠孝東路四段","住宅大樓(11層+)",16.0,24.8,-0.0199,-0.0053,-0.0237],[1511,1,-1.33,0.0825,125.7,15.8,-0.043,306083,2770502,0,"忠孝東路四段","住宅大樓(11層+)",12.0,18.0,0.086,0.0282,-0.0102],[1512,1,-6.56,0.0802,127.4,12.0,0.115,305849,2770508,0,"忠孝東路四段","住宅大樓(11層+)",36.0,13.6,0.0277,0.0824,0.0275],[1513,0,-5.4,0.1355,117.7,10.4,0.135,305749,2770561,0,"忠孝東路四段２０５巷","住宅大樓(11層+)",14.0,45.0,0.093,0.06,0.0322],[1514,1,-4.79,0.2878,130.0,19.5,0.129,306257,2770850,0,"光復南路","住宅大樓(11層+)",44.0,53.5,0.2099,0.2254,0.0308],[1515,1,-0.16,0.0039,97.4,18.5,-0.107,306023,2770335,0,"光復南路２６０巷","華廈(10層以下)",1.0,46.0,0.0316,-0.0594,-0.0255],[1516,1,-8.93,0.0387,113.7,12.4,-0.17,305928,2770613,0,"延吉街","華廈(10層以下)",16.0,20.5,0.0752,0.052,-0.0406],[1517,1,-7.27,0.0337,103.6,11.4,0.091,305817,2770401,0,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,44.9,-0.0018,-0.047,0.0218],[1518,1,-5.21,0.087,106.1,10.5,-0.099,305758,2770454,0,"忠孝東路四段","住宅大樓(11層+)",16.0,60.4,0.1016,0.0537,-0.0236],[1519,1,-6.02,-0.0314,90.4,10.7,0.026,305818,2770440,0,"忠孝東路四段","住宅大樓(11層+)",16.0,66.8,-0.0358,-0.1135,0.0062],[1520,0,-4.87,0.2113,117.5,18.3,0.169,305922,2770289,0,"忠孝東路四段２４８巷","住宅大樓(11層+)",41.0,58.2,0.1208,0.0954,0.0403],[1521,1,-8.52,0.0671,111.5,10.5,0.098,305783,2770616,0,"忠孝東路四段２２３巷","華廈(10層以下)",16.0,35.8,0.028,0.0617,0.0233],[1522,1,-6.41,0.0909,129.4,12.0,0.115,305849,2770509,0,"忠孝東路四段","住宅大樓(11層+)",36.0,14.0,0.0348,0.0984,0.0275],[1523,1,-4.38,0.0008,102.6,14.8,0.075,305835,2770342,0,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,38.2,-0.0318,-0.044,0.0179],[1524,1,-6.14,-0.0048,117.1,13.0,0.113,305986,2770448,0,"忠孝東路四段","住宅大樓(11層+)",36.0,12.6,-0.0523,-0.0412,0.027],[1525,1,-3.9,-0.0562,101.6,17.8,0.117,306211,2770766,0,"光復南路７２巷","華廈(10層以下)",37.0,29.7,-0.1046,-0.0499,0.0281],[1526,0,-4.9,-0.0394,114.5,12.7,0.155,305957,2770435,0,"延吉街","華廈(10層以下)",40.0,11.8,-0.0734,0.0209,0.0371],[1527,0,-7.82,0.0291,103.5,12.1,0.163,305887,2770402,0,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,41.2,-0.0169,-0.014,0.0389],[1528,1,-2.88,0.1439,105.6,17.6,0.005,306185,2770599,0,"光復南路１８０巷","住宅大樓(11層+)",6.0,63.3,0.129,0.1526,0.0013],[1529,1,-4.92,-0.1056,89.4,15.5,0.017,306002,2770369,0,"光復南路２６０巷","華廈(10層以下)",35.0,48.1,-0.1271,-0.0561,0.0042],[1530,0,-6.94,-0.1848,90.3,12.6,0.152,305928,2770405,0,"忠孝東路四段２４８巷","華廈(10層以下)",38.0,52.5,-0.194,0.0019,0.0363],[1531,1,-5.73,0.0205,120.7,13.4,-0.017,306013,2770515,0,"忠孝東路四段","住宅大樓(11層+)",36.0,12.7,0.0057,0.0039,-0.004],[1532,1,-7.28,-0.3243,83.1,10.4,0.131,305748,2770563,0,"忠孝東路四段２０５巷","華廈(10層以下)",10.0,18.1,-0.3677,-0.2058,0.0313],[1533,1,5.0,0.0219,114.4,21.3,-0.092,306238,2770497,0,"忠孝東路四段","住宅大樓(11層+)",18.0,30.7,0.0432,-0.0059,-0.0221],[1534,1,-6.18,-0.049,113.3,12.0,0.115,305849,2770508,0,"忠孝東路四段","住宅大樓(11層+)",36.0,15.2,-0.0928,0.0123,0.0275],[1535,1,-4.29,0.1525,139.9,14.2,0.06,306021,2770454,0,"忠孝東路四段","住宅大樓(11層+)",37.0,15.7,0.1246,0.136,0.0143],[1536,1,-1.41,-0.1131,91.0,18.0,0.078,305861,2770274,0,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,41.5,-0.1346,-0.113,0.0186],[1537,1,-5.16,0.1201,119.8,18.3,0.12,306249,2770770,0,"光復南路","住宅大樓(11層+)",42.0,37.0,0.0513,-0.0035,0.0287],[1538,1,-1.64,-0.1084,91.3,16.2,0.039,305772,2770324,0,"忠孝東路四段２１６巷","華廈(10層以下)",6.0,42.9,-0.1202,-0.1425,0.0093],[1539,1,-3.33,0.0323,106.5,16.5,0.086,305891,2770323,0,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,37.8,0.0133,0.0554,0.0206],[1540,1,-2.7,0.0028,107.3,18.1,-0.098,306013,2770336,0,"光復南路２６０巷","華廈(10層以下)",1.0,46.6,0.0531,0.0319,-0.0233],[1541,1,5.23,0.1255,116.4,21.3,-0.093,306237,2770496,0,"忠孝東路四段","住宅大樓(11層+)",18.0,50.6,0.1525,0.1548,-0.0222],[1542,0,-7.49,-0.0667,94.5,12.2,0.166,305891,2770399,0,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,43.0,-0.1007,-0.0898,0.0397],[1543,1,-0.16,-0.0683,91.3,18.5,-0.054,305809,2770274,0,"忠孝東路四段２１６巷","華廈(10層以下)",9.0,50.7,-0.0541,-0.0265,-0.013],[1544,1,-9.58,-0.1531,86.9,11.6,-0.047,305832,2770695,0,"延吉街６２巷","華廈(10層以下)",42.0,47.2,-0.1522,-0.0319,-0.0113],[1545,1,-5.24,-0.1261,106.0,11.0,0.113,305787,2770531,0,"忠孝東路四段２２３巷","住宅大樓(11層+)",14.0,13.4,-0.163,-0.0607,0.0271],[1546,1,-1.75,0.0395,106.2,17.6,0.069,305867,2770291,0,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,41.9,0.0194,0.0571,0.0164],[1547,0,-5.02,-0.1949,89.5,12.2,0.183,305910,2770443,0,"忠孝東路四段２４８巷","華廈(10層以下)",39.0,31.3,-0.2183,-0.1161,0.0437],[1548,1,-5.44,0.0869,131.5,13.4,-0.016,306014,2770514,0,"忠孝東路四段","住宅大樓(11層+)",36.0,11.8,0.0818,0.0687,-0.0039],[1549,1,0.23,0.0332,119.9,17.0,-0.105,306122,2770497,0,"忠孝東路四段","住宅大樓(11層+)",12.0,18.3,0.0693,-0.0471,-0.025],[1550,1,-6.21,-0.1137,106.8,12.1,0.116,305849,2770511,0,"忠孝東路四段","住宅大樓(11層+)",36.0,13.6,-0.1571,-0.0511,0.0277],[1551,1,-0.06,0.0491,99.2,18.5,-0.055,305809,2770274,0,"忠孝東路四段２１６巷","華廈(10層以下)",9.0,58.6,0.0656,0.0949,-0.0132],[1552,1,-4.23,-0.1508,89.0,14.8,0.078,305834,2770344,0,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,38.2,-0.1703,-0.1758,0.0186],[1553,1,-4.99,0.0362,126.0,13.7,0.005,306020,2770499,0,"忠孝東路四段","住宅大樓(11層+)",37.0,12.8,0.0232,0.0166,0.0012],[1554,1,-6.16,-0.0762,100.2,16.5,0.086,306175,2770641,0,"光復南路１１６巷","華廈(10層以下)",39.0,51.5,-0.0839,0.0846,0.0206],[1555,1,-1.43,0.0126,125.0,15.6,0.08,305953,2770346,0,"延吉街１２６巷","華廈(10層以下)",12.0,20.4,0.0563,0.0629,0.0192],[1556,1,-4.74,0.0895,113.6,15.0,0.032,306030,2770391,0,"光復南路２４０巷","華廈(10層以下)",35.0,44.0,0.0692,0.1442,0.0078],[1557,0,-3.98,-0.0761,93.7,12.9,0.15,305949,2770404,1,"延吉街","華廈(10層以下)",41.0,52.8,-0.0884,0.036,0.0359],[1558,1,-6.25,-0.4547,66.8,11.0,-0.008,305704,2770568,0,"忠孝東路四段２０５巷","華廈(10層以下)",12.0,37.4,-0.4589,-0.3217,-0.0019],[1559,1,-4.94,-0.0464,100.3,15.7,0.12,306159,2770651,0,"光復南路１１６巷","華廈(10層以下)",39.0,38.4,-0.0796,-0.0221,0.0286],[1560,1,-6.74,-0.2772,85.2,10.5,-0.028,305783,2770445,0,"忠孝東路三段","住宅大樓(11層+)",41.0,36.1,-0.2902,-0.1787,-0.0066],[1561,1,-8.9,-0.2172,82.0,12.5,-0.139,305981,2770629,0,"延吉街１３１巷","華廈(10層以下)",34.0,43.9,-0.1809,-0.0936,-0.0332],[1562,1,-5.83,0.0202,121.5,13.0,0.112,305987,2770449,0,"忠孝東路四段","住宅大樓(11層+)",36.0,13.6,-0.0166,-0.0131,0.0268],[1563,1,-8.7,-0.5151,72.0,14.6,0.057,305987,2770380,0,"延吉街","華廈(10層以下)",44.0,24.3,-0.5335,-0.3341,0.0137],[1564,1,-3.7,0.0057,102.9,13.4,0.041,305742,2770379,0,"敦化南路一段２３３巷","華廈(10層以下)",2.0,41.7,-0.004,-0.0591,0.0098],[1565,1,3.63,0.0001,111.4,19.9,-0.106,306206,2770506,0,"忠孝東路四段","住宅大樓(11層+)",18.0,30.7,0.0294,-0.0313,-0.0253],[1566,1,-1.85,0.0367,96.3,16.3,0.036,305807,2770324,0,"忠孝東路四段２１６巷","華廈(10層以下)",9.0,63.8,0.0321,0.0152,0.0085],[1567,1,-4.67,0.0831,113.7,16.8,0.086,306157,2770775,0,"光復南路９６巷","華廈(10層以下)",33.0,36.9,0.0622,0.1061,0.0206],[1568,1,3.78,0.3977,122.9,34.0,0.115,304400,2768929,0,"瑞安街２４４巷","住宅大樓(11層+)",49.0,74.6,0.3599,0.1694,0.0274],[1569,0,-1.63,-0.1976,70.1,23.6,0.349,304540,2769101,0,"信義路三段１３４巷","華廈(10層以下)",40.0,47.1,-0.287,-0.2599,0.0833],[1570,1,9.44,-0.0632,86.5,38.0,-0.13,304394,2769107,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,35.6,-0.068,0.0073,-0.0311],[1571,1,8.54,-0.061,83.3,36.8,-0.075,304402,2769092,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,44.4,-0.079,-0.0189,-0.0178],[1572,1,3.62,0.4431,126.8,33.7,0.108,304403,2768939,0,"瑞安街２４４巷","住宅大樓(11層+)",49.0,79.3,0.4051,0.2062,0.0257],[1573,1,-6.55,0.3943,130.0,18.9,0.055,304622,2768912,0,"瑞安街８１巷","華廈(10層以下)",47.0,75.1,0.3814,0.1883,0.013],[1574,1,6.67,-0.0399,88.9,35.0,-0.08,304417,2769108,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,38.0,-0.0587,0.0312,-0.019],[1575,0,0.87,0.2444,114.8,26.4,0.218,304491,2769060,0,"建國南路二段１５１巷","華廈(10層以下)",39.0,35.4,0.1847,0.2058,0.0522],[1576,1,8.8,-0.272,74.2,36.2,-0.058,304404,2769088,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,37.7,-0.2821,-0.1964,-0.0139],[1577,1,6.02,-0.1345,99.8,33.7,0.106,304406,2768954,0,"瑞安街２４４巷","華廈(10層以下)",48.0,17.0,-0.1546,-0.0518,0.0254],[1578,1,7.06,0.0758,99.8,31.9,0.11,304419,2768948,0,"瑞安街２４４巷","華廈(10層以下)",44.0,43.9,0.0548,0.0366,0.0263],[1579,1,6.07,0.0641,111.0,33.7,0.105,304404,2768955,0,"瑞安街２４４巷","華廈(10層以下)",48.0,36.4,0.0544,0.0626,0.0251],[1580,1,7.93,-0.1059,89.7,35.1,-0.112,304422,2769123,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,38.0,-0.1089,0.0271,-0.0267],[1581,0,-0.95,-0.1449,84.2,22.3,0.224,304523,2768842,0,"瑞安街１３５巷","華廈(10層以下)",41.0,35.4,-0.2056,-0.1747,0.0534],[1582,1,3.89,0.0032,94.0,28.8,0.098,304443,2768931,1,"瑞安街２４４巷","華廈(10層以下)",44.0,43.9,-0.0207,-0.0568,0.0234],[1583,0,2.32,0.0475,99.6,27.2,0.2,304488,2769082,0,"建國南路二段１５１巷","華廈(10層以下)",40.0,39.6,-0.0032,0.041,0.0478],[1584,1,7.36,-0.0672,95.5,34.7,-0.05,304421,2769101,1,"信義路三段１３４巷","住宅大樓(11層+)",40.0,35.6,-0.0969,0.0238,-0.0119],[1585,1,10.3,0.0098,95.5,38.1,-0.098,304391,2769092,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,44.0,0.0078,0.0646,-0.0234],[1586,0,2.09,0.2718,127.9,26.8,0.223,304485,2769060,0,"建國南路二段１５１巷","華廈(10層以下)",39.0,35.4,0.2123,0.2553,0.0533],[1587,1,-1.18,-0.0265,107.8,20.5,0.122,304561,2768896,0,"和平東路二段１７５巷","華廈(10層以下)",1.0,12.0,-0.0463,0.0381,0.0291],[1588,1,8.63,0.2007,124.7,37.2,0.045,304389,2769001,0,"瑞安街２２２巷","華廈(10層以下)",44.0,80.7,0.163,0.095,0.0108],[1589,1,-1.12,0.0474,114.0,20.5,0.121,304561,2768893,0,"和平東路二段１７５巷","華廈(10層以下)",1.0,16.2,0.029,0.0966,0.0289],[1590,1,6.02,0.0368,104.1,30.8,0.11,304427,2768943,0,"瑞安街２４４巷","華廈(10層以下)",44.0,43.7,0.0175,-0.0431,0.0262],[1591,1,10.97,-0.0012,102.4,38.1,-0.096,304393,2769093,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,44.4,-0.0049,0.0526,-0.0228],[1592,1,7.97,-0.1098,97.9,35.1,-0.114,304422,2769124,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,35.6,-0.1123,-0.0031,-0.0273],[1593,1,7.45,0.1904,126.2,35.6,0.076,304399,2768996,0,"瑞安街２２２巷","華廈(10層以下)",44.0,79.4,0.1554,0.0824,0.0182],[1594,0,-5.07,0.3887,144.7,19.9,0.14,304581,2768908,0,"瑞安街８１巷","華廈(10層以下)",47.0,78.9,0.3731,0.1606,0.0333],[1595,1,9.82,-0.0871,96.8,36.8,-0.146,304407,2769122,1,"信義路三段１３４巷","住宅大樓(11層+)",40.0,44.4,-0.0823,0.0173,-0.0348],[1596,0,-7.71,0.0229,112.7,22.3,0.143,304675,2769156,0,"瑞安街１４２巷","住宅大樓(11層+)",45.0,14.5,-0.0461,0.0038,0.0342],[1597,1,-4.29,-0.0613,85.8,19.8,-0.129,304666,2769071,0,"瑞安街","華廈(10層以下)",35.0,35.0,-0.0411,-0.0188,-0.0308],[1598,1,-4.38,-0.1379,81.8,20.0,-0.097,304667,2769081,0,"瑞安街","華廈(10層以下)",35.0,26.9,-0.124,-0.0952,-0.0232],[1599,1,-3.28,-0.0374,92.9,20.0,-0.097,304666,2769081,0,"瑞安街","華廈(10層以下)",35.0,35.0,-0.0097,0.0205,-0.0231],[1600,0,-0.01,-0.0242,98.8,18.9,0.306,304784,2769151,0,"復興南路二段１２８巷","華廈(10層以下)",16.0,25.2,-0.0487,-0.0814,0.0732],[1601,0,-4.27,0.0237,110.2,22.3,0.14,304676,2769158,1,"瑞安街１４２巷","住宅大樓(11層+)",45.0,14.7,-0.048,-0.046,0.0335],[1602,0,-6.93,-0.0535,110.0,22.3,0.14,304677,2769156,0,"瑞安街１４２巷","住宅大樓(11層+)",45.0,14.5,-0.1044,-0.0495,0.0334],[1603,0,-6.78,-0.0408,112.1,22.3,0.14,304676,2769157,0,"瑞安街１４２巷","住宅大樓(11層+)",45.0,14.5,-0.0956,-0.0322,0.0335],[1604,0,0.1,0.1101,98.6,20.8,0.39,304789,2769252,0,"復興南路二段９０巷","華廈(10層以下)",44.0,88.2,0.0645,0.1489,0.0932],[1605,0,-7.04,0.0524,131.2,22.3,0.14,304677,2769158,0,"瑞安街１４２巷","住宅大樓(11層+)",45.0,14.5,-0.0108,0.0357,0.0334],[1606,0,-4.54,0.1892,138.8,22.3,0.14,304677,2769158,0,"瑞安街１４２巷","住宅大樓(11層+)",45.0,14.4,0.1089,0.0939,0.0334],[1607,0,-6.77,0.3049,115.1,21.4,0.317,304720,2769184,0,"瑞安街１２０巷","住宅大樓(11層+)",47.0,96.9,0.2283,0.168,0.0756],[1608,0,-4.71,0.1461,131.7,22.3,0.14,304676,2769158,1,"瑞安街１４２巷","住宅大樓(11層+)",45.0,14.7,0.0705,0.0416,0.0334],[1609,1,-2.07,-0.059,97.1,17.9,-0.038,304802,2769044,0,"復興南路二段１４８巷","住宅大樓(11層+)",32.0,41.9,-0.0357,-0.1006,-0.0091],[1610,0,-6.9,0.0995,138.8,22.3,0.14,304676,2769157,0,"瑞安街１４２巷","住宅大樓(11層+)",45.0,14.5,0.0501,0.022,0.0334],[1611,0,-4.38,0.1985,141.2,22.3,0.14,304676,2769158,0,"瑞安街１４２巷","住宅大樓(11層+)",45.0,14.7,0.132,0.0419,0.0335],[1612,2,-3.24,-0.1747,85.0,19.8,-0.175,304648,2769063,0,"瑞安街","華廈(10層以下)",35.0,42.3,-0.1265,-0.1591,-0.0417],[1613,1,4.93,0.184,92.3,29.4,0.099,305495,2769217,0,"敦化南路二段８１巷","華廈(10層以下)",31.0,72.1,0.1679,0.1217,0.0235],[1614,0,-0.38,0.1923,102.0,28.7,0.285,305345,2769287,0,"敦化南路二段","住宅大樓(11層+)",35.0,91.7,0.109,0.092,0.068],[1615,1,-0.05,0.159,105.8,28.0,0.112,305461,2768984,0,"安和路二段１７１巷","住宅大樓(11層+)",40.0,45.8,0.0898,0.0657,0.0267],[1616,1,4.25,0.0314,87.6,28.6,0.061,305525,2769222,0,"敦化南路二段８１巷","華廈(10層以下)",31.0,48.6,0.0175,-0.0279,0.0146],[1617,1,-0.23,0.0538,96.9,27.4,-0.02,305519,2768966,0,"安和路二段","住宅大樓(11層+)",40.0,40.2,0.0185,-0.0108,-0.0047],[1618,0,1.77,0.386,120.7,28.7,0.286,305344,2769287,0,"敦化南路二段","住宅大樓(11層+)",35.0,77.0,0.2858,0.1985,0.0683],[1619,1,0.04,0.1966,110.0,28.1,0.077,305537,2769091,0,"安和路二段","住宅大樓(11層+)",42.0,62.5,0.141,0.1076,0.0184],[1620,0,6.01,0.035,91.9,29.4,0.179,305430,2769234,0,"敦化南路二段","住宅大樓(11層+)",40.0,45.2,-0.0087,0.0299,0.0427],[1621,1,-2.13,0.0686,97.3,28.1,0.074,305538,2769091,0,"安和路二段","住宅大樓(11層+)",42.0,80.7,0.0331,0.094,0.0178],[1622,1,0.63,0.0986,109.7,28.0,0.088,305525,2769076,0,"安和路二段","住宅大樓(11層+)",18.0,15.0,0.048,-0.0004,0.0209],[1623,1,-0.52,-0.0084,86.3,27.5,0.074,305522,2769013,0,"安和路二段","住宅大樓(11層+)",38.0,41.6,-0.0604,-0.1129,0.0177],[1624,1,0.93,0.0866,102.9,28.0,0.115,305458,2768984,1,"安和路二段","住宅大樓(11層+)",42.0,67.5,0.0278,0.0238,0.0274],[1625,1,0.82,0.0783,100.7,28.0,0.088,305525,2769076,0,"安和路二段","住宅大樓(11層+)",42.0,69.0,0.0351,0.0192,0.0209],[1626,1,2.33,0.0219,96.0,28.3,0.034,305537,2769199,0,"安和路二段","住宅大樓(11層+)",42.0,69.8,-0.0115,0.0187,0.0081],[1627,1,2.32,0.0367,97.8,28.3,0.033,305538,2769198,1,"安和路二段","住宅大樓(11層+)",42.0,69.0,0.0034,0.0328,0.0078],[1628,1,-0.99,-0.0798,91.7,28.0,0.088,305525,2769077,1,"安和路二段","住宅大樓(11層+)",42.0,78.5,-0.1182,-0.0182,0.0211],[1629,1,1.34,0.0482,98.9,28.0,0.088,305534,2769085,0,"安和路二段","住宅大樓(11層+)",42.0,69.8,-0.0038,0.0036,0.0211],[1630,1,1.58,0.0467,102.5,28.0,0.088,305525,2769077,0,"安和路二段","住宅大樓(11層+)",19.0,35.9,0.0062,-0.0151,0.0211],[1631,0,-0.28,-0.0926,83.2,29.1,0.161,305335,2769036,0,"安和路二段","住宅大樓(11層+)",42.0,96.7,-0.1428,-0.1542,0.0385],[1632,1,1.04,-0.0511,88.0,27.5,-0.003,305516,2768970,0,"安和路二段","住宅大樓(11層+)",40.0,58.5,-0.088,-0.0984,-0.0006],[1633,1,-1.47,-0.1116,86.8,28.0,0.113,305460,2768984,0,"安和路二段１８１巷","住宅大樓(11層+)",43.0,67.4,-0.1603,-0.0898,0.0269],[1634,0,0.51,0.0268,93.5,28.7,0.287,305344,2769289,0,"敦化南路二段","住宅大樓(11層+)",35.0,92.0,-0.0557,-0.0524,0.0685],[1635,1,0.92,0.0558,101.2,28.0,0.088,305526,2769076,0,"安和路二段","住宅大樓(11層+)",42.0,69.0,-0.0033,-0.0014,0.0209],[1636,1,-1.46,0.0556,113.7,28.0,0.088,305524,2769077,0,"安和路二段","住宅大樓(11層+)",42.0,73.4,0.0108,0.116,0.0211],[1637,1,1.25,-0.0031,100.9,28.3,0.088,305529,2769091,0,"安和路二段","住宅大樓(11層+)",42.0,67.5,-0.0628,-0.043,0.021],[1638,1,3.81,-0.0173,94.5,27.2,0.031,305563,2769222,0,"敦化南路二段８１巷","華廈(10層以下)",37.0,51.1,-0.0285,-0.0198,0.0074],[1639,1,-0.95,-0.1821,73.1,28.3,0.085,305530,2769092,0,"安和路二段","住宅大樓(11層+)",42.0,116.4,-0.2029,-0.086,0.0203],[1640,1,0.08,0.0448,118.2,28.0,0.11,305320,2769128,0,"敦化南路二段","住宅大樓(11層+)",40.0,43.8,-0.0275,0.0273,0.0262],[1641,1,-1.88,-0.0302,102.6,28.0,0.111,305461,2768982,0,"安和路二段","住宅大樓(11層+)",42.0,73.4,-0.0753,0.0057,0.0265],[1642,1,3.03,0.0244,100.0,28.4,0.126,305436,2769051,0,"敦化南路二段１０３巷","華廈(10層以下)",26.0,41.6,0.0002,-0.017,0.03],[1643,0,2.26,-0.1668,77.5,29.2,0.269,305324,2769241,0,"敦化南路二段","住宅大樓(11層+)",35.0,77.5,-0.2519,-0.3115,0.0643],[1644,0,0.46,0.0515,101.4,28.7,0.284,305345,2769286,0,"敦化南路二段","住宅大樓(11層+)",35.0,90.5,-0.0316,0.0032,0.0678],[1645,1,5.33,0.0853,110.0,29.4,0.097,305495,2769216,0,"敦化南路二段８１巷","華廈(10層以下)",31.0,38.2,0.062,0.044,0.0232],[1646,1,0.64,0.0295,106.0,27.5,0.046,305502,2768980,1,"安和路二段１７１巷","住宅大樓(11層+)",40.0,45.8,-0.0049,0.0172,0.0111],[1647,1,-0.8,-0.1483,83.2,28.3,0.088,305529,2769090,0,"安和路二段","住宅大樓(11層+)",42.0,98.6,-0.1665,-0.0754,0.0209],[1648,1,1.75,0.1571,134.9,28.0,0.113,305459,2768982,0,"安和路二段","住宅大樓(11層+)",19.0,15.1,0.1042,0.0622,0.027],[1649,0,-0.23,-0.0395,104.1,29.1,0.161,305335,2769035,0,"安和路二段","住宅大樓(11層+)",42.0,73.4,-0.0891,-0.0268,0.0385],[1650,1,1.22,-0.044,98.0,28.0,0.087,305525,2769076,0,"安和路二段","住宅大樓(11層+)",42.0,69.1,-0.0949,-0.0776,0.0209],[1651,1,1.26,0.0962,114.9,28.0,0.113,305460,2768985,0,"安和路二段１７１巷","住宅大樓(11層+)",40.0,47.4,0.034,0.0782,0.027],[1652,0,2.59,0.1523,108.8,28.7,0.286,305344,2769288,1,"敦化南路二段","住宅大樓(11層+)",35.0,77.5,0.0709,0.0107,0.0683],[1653,1,2.32,-0.0293,98.6,28.3,0.032,305539,2769199,0,"安和路二段","住宅大樓(11層+)",42.0,69.8,-0.06,-0.0515,0.0077],[1654,1,-1.7,-0.1036,95.5,27.2,-0.027,305543,2768982,0,"安和路二段１７１巷","住宅大樓(11層+)",40.0,59.0,-0.103,-0.0073,-0.0065],[1655,1,1.12,-0.0662,98.3,27.4,0.005,305528,2768982,1,"安和路二段１７１巷","住宅大樓(11層+)",40.0,45.8,-0.1026,-0.0483,0.0012],[1656,0,0.02,0.1016,99.5,23.3,0.854,303809,2769919,1,"新生南路一段１３９巷","華廈(10層以下)",37.0,40.2,-0.1203,-0.0985,0.204],[1657,0,-6.12,0.3214,155.8,21.1,0.889,303785,2769854,0,"新生南路一段","住宅大樓(11層+)",52.0,25.5,0.0768,0.0811,0.2124],[1658,0,-6.15,0.3051,151.6,21.3,0.891,303790,2769854,0,"新生南路一段","住宅大樓(11層+)",52.0,25.5,0.0662,0.057,0.2128],[1659,0,-6.27,0.3791,164.0,21.1,0.889,303783,2769852,0,"新生南路一段","住宅大樓(11層+)",52.0,25.5,0.1383,0.1323,0.2124],[1660,0,-6.19,0.394,172.9,21.3,0.891,303789,2769853,0,"新生南路一段","住宅大樓(11層+)",52.0,31.9,0.1446,0.1024,0.2128],[1661,0,-5.86,0.2372,150.4,21.3,0.891,303790,2769854,1,"新生南路一段","住宅大樓(11層+)",52.0,31.9,-0.0029,0.067,0.2127],[1662,0,-6.06,0.0057,123.2,21.1,0.888,303783,2769854,0,"新生南路一段","住宅大樓(11層+)",52.0,25.5,-0.238,-0.163,0.2122],[1663,2,5.3,0.2451,114.9,31.4,-0.239,305303,2768409,0,"敦化南路二段２００巷","華廈(10層以下)",42.0,40.9,0.2941,0.1982,-0.0572],[1664,1,1.95,-0.0542,86.1,31.1,0.048,305337,2768506,0,"敦化南路二段","住宅大樓(11層+)",43.0,77.3,-0.0948,-0.0269,0.0114],[1665,2,2.39,-0.172,77.3,32.8,-0.286,305242,2768408,0,"敦化南路二段２００巷","住宅大樓(11層+)",43.0,47.2,-0.124,-0.1294,-0.0684],[1666,1,4.16,0.0758,99.0,31.0,0.038,305339,2768503,0,"敦化南路二段","住宅大樓(11層+)",43.0,56.8,0.014,0.0529,0.009],[1667,2,2.21,0.2012,103.0,32.7,-0.352,305266,2768351,0,"敦化南路二段２００巷","住宅大樓(11層+)",45.0,74.3,0.2692,0.1812,-0.0842],[1668,2,2.44,-0.1682,77.9,32.7,-0.307,305239,2768391,0,"臥龍街４３巷","住宅大樓(11層+)",43.0,48.2,-0.1198,-0.1198,-0.0732],[1669,2,6.07,-0.342,65.3,29.2,-0.943,305562,2768334,0,"樂業街","華廈(10層以下)",33.0,34.8,-0.1315,-0.1428,-0.2252],[1670,2,4.51,0.0247,91.6,32.7,-0.311,305242,2768388,0,"臥龍街４３巷","住宅大樓(11層+)",43.0,34.9,0.0575,0.0136,-0.0744],[1671,2,6.09,-0.0802,80.8,29.7,-0.915,305465,2768357,0,"敦化南路二段３３１巷","華廈(10層以下)",12.0,38.4,0.151,0.1023,-0.2185],[1672,2,4.37,0.2526,103.8,32.7,-0.353,305266,2768351,0,"敦化南路二段２００巷","住宅大樓(11層+)",45.0,63.6,0.3063,0.1608,-0.0844],[1673,2,4.35,0.1882,91.4,33.4,-0.331,305174,2768386,0,"敦南街","住宅大樓(11層+)",44.0,94.0,0.2511,0.0749,-0.0791],[1674,2,6.9,-0.5383,57.1,29.2,-0.989,305553,2768344,1,"樂業街","華廈(10層以下)",33.0,34.2,-0.3034,-0.3142,-0.2362],[1675,2,6.05,-0.0324,103.8,30.2,-0.722,305503,2768259,0,"樂業街７２巷","華廈(10層以下)",52.0,22.0,0.1191,0.1128,-0.1725],[1676,2,5.91,-0.0121,105.3,30.2,-0.721,305502,2768258,0,"樂業街７２巷","華廈(10層以下)",52.0,22.0,0.1429,0.1272,-0.1723],[1677,2,5.32,-0.2868,65.7,33.8,-0.294,305189,2768417,0,"臥龍街５８巷","無電梯公寓",41.0,43.0,-0.2446,-0.2738,-0.0702],[1678,2,2.65,-0.1603,81.2,32.3,-0.321,305260,2768388,0,"臥龍街４３巷","住宅大樓(11層+)",43.0,51.6,-0.087,-0.1208,-0.0767],[1679,2,5.9,0.0149,108.6,30.2,-0.722,305503,2768259,0,"樂業街７２巷","華廈(10層以下)",52.0,21.2,0.1698,0.1566,-0.1725],[1680,2,4.87,-0.2497,76.5,28.9,-1.085,305552,2768402,0,"基隆路二段","住宅大樓(11層+)",38.0,36.6,-0.0251,-0.0299,-0.2591],[1681,2,6.4,-0.397,76.3,28.9,-1.085,305551,2768403,0,"基隆路二段","住宅大樓(11層+)",42.0,40.6,-0.1346,0.009,-0.2593],[1682,2,3.51,-0.485,71.6,29.5,-0.831,305511,2768309,0,"基隆路二段","華廈(10層以下)",43.0,16.8,-0.2836,-0.1876,-0.1986],[1683,2,3.55,-0.1486,100.0,30.2,-0.722,305503,2768258,1,"樂業街７２巷","華廈(10層以下)",52.0,22.5,0.0199,0.0735,-0.1725],[1684,2,4.66,-0.3973,68.1,27.6,-1.077,305619,2768462,0,"基隆路二段","住宅大樓(11層+)",41.0,29.9,-0.1804,-0.1559,-0.2573],[1685,1,2.33,-0.1623,86.3,31.0,0.037,305339,2768501,0,"敦化南路二段","住宅大樓(11層+)",43.0,67.4,-0.1942,-0.1074,0.0088],[1686,2,5.75,-0.0239,106.2,30.2,-0.722,305503,2768259,1,"樂業街７２巷","華廈(10層以下)",52.0,21.2,0.1216,0.1142,-0.1726],[1687,2,9.05,-0.3922,66.0,27.6,-1.078,305617,2768464,0,"基隆路二段","住宅大樓(11層+)",35.0,46.2,-0.1444,-0.1251,-0.2576],[1688,2,3.85,0.0397,106.0,31.4,-0.253,305311,2768405,0,"敦化南路二段２００巷","華廈(10層以下)",42.0,49.6,0.1122,0.0833,-0.0604],[1689,2,2.44,-0.2654,80.7,34.2,-0.431,305218,2768283,0,"臥龍街５８巷","無電梯公寓",41.0,25.9,-0.239,-0.1326,-0.1029],[1690,2,7.54,-0.1823,78.2,33.0,-0.425,305312,2768190,0,"基隆路三段","華廈(10層以下)",37.0,40.0,-0.0837,-0.1613,-0.1016],[1691,2,5.76,0.0378,112.6,30.2,-0.721,305502,2768258,0,"樂業街７２巷","華廈(10層以下)",52.0,22.0,0.1831,0.1729,-0.1722],[1692,2,7.1,-0.3075,70.1,29.6,-0.907,305481,2768346,0,"基隆路二段","華廈(10層以下)",12.0,37.0,-0.078,-0.101,-0.2167],[1693,2,2.54,0.0186,80.5,28.9,-1.085,305552,2768401,0,"基隆路二段","住宅大樓(11層+)",48.0,111.8,0.2675,0.1194,-0.2592],[1694,1,2.39,-0.1447,88.0,31.1,0.046,305334,2768498,0,"敦化南路二段","住宅大樓(11層+)",43.0,77.1,-0.174,-0.1182,0.011],[1695,2,6.61,-0.0065,100.1,28.9,-1.045,305487,2768382,1,"敦化南路二段３３１巷","華廈(10層以下)",12.0,37.5,0.2528,0.2079,-0.2495],[1696,2,4.47,0.0368,103.5,33.4,-0.329,305177,2768386,0,"敦南街","住宅大樓(11層+)",44.0,57.8,0.0964,0.0549,-0.0785],[1697,2,4.39,-0.3151,78.8,27.6,-1.079,305617,2768461,0,"基隆路二段","住宅大樓(11層+)",41.0,29.9,-0.1065,-0.0714,-0.2577],[1698,2,5.82,0.0065,115.7,30.2,-0.721,305502,2768258,0,"樂業街７２巷","華廈(10層以下)",52.0,21.2,0.1479,0.1543,-0.1723],[1699,2,4.44,0.0121,95.7,33.4,-0.413,305241,2768295,0,"臥龍街５８巷","無電梯公寓",41.0,43.9,0.0223,-0.026,-0.0986],[1700,2,3.68,-0.3126,72.2,32.7,-0.306,305237,2768391,0,"臥龍街４３巷","住宅大樓(11層+)",43.0,64.8,-0.2464,-0.1706,-0.0732],[1701,2,9.05,-0.3561,73.0,28.9,-1.084,305552,2768402,0,"基隆路二段","住宅大樓(11層+)",35.0,44.2,-0.0909,-0.0743,-0.259],[1702,2,7.27,-0.2512,79.3,29.4,-0.914,305489,2768346,0,"基隆路二段","華廈(10層以下)",12.0,37.5,-0.0123,-0.0034,-0.2184],[1703,1,2.41,-0.155,90.9,31.1,0.046,305334,2768497,0,"敦化南路二段","住宅大樓(11層+)",43.0,69.2,-0.1717,0.0111,0.0109],[1704,1,2.39,-0.1552,91.4,31.1,0.049,305333,2768498,0,"敦化南路二段","住宅大樓(11層+)",43.0,67.8,-0.1732,0.0116,0.0118],[1705,1,2.95,-0.0966,98.7,31.1,0.041,305339,2768515,0,"敦化南路二段","住宅大樓(11層+)",43.0,68.5,-0.1254,0.0945,0.0098],[1706,2,2.63,-0.175,77.3,28.9,-1.085,305551,2768402,0,"基隆路二段","住宅大樓(11層+)",48.0,92.5,0.0758,0.0004,-0.2592],[1707,2,6.43,-0.3676,85.1,28.9,-1.085,305551,2768402,0,"基隆路二段","住宅大樓(11層+)",42.0,40.6,-0.1037,0.0481,-0.2592],[1708,1,3.13,-0.2369,83.1,31.1,0.048,305333,2768497,0,"敦化南路二段","住宅大樓(11層+)",43.0,77.1,-0.2676,-0.0647,0.0114],[1709,2,6.94,-0.286,76.5,29.0,-0.994,305497,2768364,0,"基隆路二段","華廈(10層以下)",12.0,37.5,-0.0272,-0.0418,-0.2374],[1710,2,9.08,-0.2692,89.1,27.6,-1.077,305619,2768462,1,"基隆路二段","住宅大樓(11層+)",35.0,21.3,-0.0216,0.0602,-0.2573],[1711,2,4.78,-0.2065,95.7,27.6,-1.078,305618,2768462,0,"基隆路二段","住宅大樓(11層+)",38.0,14.7,0.006,0.0618,-0.2574],[1712,2,6.11,-0.0431,88.5,33.7,-0.424,305239,2768277,0,"臥龍街６０巷","無電梯公寓",41.0,27.0,0.0168,0.0679,-0.1012],[1713,2,7.66,-0.2381,77.6,29.1,-1.059,305504,2768459,0,"樂業街","華廈(10層以下)",15.0,46.4,0.0356,-0.0554,-0.2529],[1714,1,8.22,-0.1576,85.3,30.9,-0.053,305336,2768558,0,"敦化南路二段","住宅大樓(11層+)",36.0,66.7,-0.0944,-0.0127,-0.0127],[1715,2,2.78,-0.1945,86.6,32.4,-0.317,305252,2768388,0,"臥龍街４３巷","住宅大樓(11層+)",43.0,48.2,-0.1247,-0.007,-0.0757],[1716,0,1.75,-0.1247,83.8,19.1,0.63,303559,2769587,0,"信義路二段","住宅大樓(11層+)",15.0,32.2,-0.2851,-0.2306,0.1506],[1717,0,-4.94,0.129,120.0,16.5,0.968,303419,2769525,0,"永康街４巷","華廈(10層以下)",45.0,16.1,-0.1374,-0.1094,0.2312],[1718,0,-7.65,0.1104,108.0,17.0,0.835,303471,2769460,0,"永康街","華廈(10層以下)",48.0,53.4,-0.0974,-0.0233,0.1996],[1719,0,1.73,0.0864,98.6,27.4,0.5,303613,2769370,0,"新生南路二段３０巷","華廈(10層以下)",44.0,63.4,-0.0322,-0.0538,0.1193],[1720,0,-7.86,0.1863,124.5,17.3,0.814,303479,2769454,0,"永康街","華廈(10層以下)",48.0,35.7,-0.0157,0.0592,0.1945],[1721,0,-5.05,0.2957,145.2,16.5,0.969,303418,2769525,0,"永康街４巷","華廈(10層以下)",46.0,10.7,0.0269,0.0652,0.2314],[1722,0,-0.88,0.0525,95.6,19.9,0.497,303362,2769313,0,"麗水街","華廈(10層以下)",2.0,42.7,-0.0408,-0.1024,0.1186],[1723,0,-3.82,0.2923,155.0,16.5,0.969,303418,2769526,0,"永康街４巷","華廈(10層以下)",46.0,11.3,0.0296,0.0968,0.2315],[1724,0,-3.55,0.188,115.5,22.3,0.442,303418,2769217,0,"麗水街１３巷","華廈(10層以下)",46.0,55.9,0.0974,0.2091,0.1057],[1725,0,-5.79,-0.1072,100.4,18.0,0.683,303524,2769470,0,"永康街１７巷","華廈(10層以下)",44.0,25.2,-0.2679,-0.1713,0.1631],[1726,0,-0.61,0.14,119.1,22.8,0.612,303525,2769278,0,"金華街２４３巷","華廈(10層以下)",44.0,19.4,-0.0155,-0.0056,0.1462],[1727,0,-0.95,0.3799,137.0,23.3,0.585,303563,2769414,0,"信義路二段１９８巷","華廈(10層以下)",48.0,75.7,0.2431,0.2355,0.1397],[1728,0,-0.22,-0.0703,91.4,19.8,0.603,303557,2769498,1,"信義路二段１９８巷","華廈(10層以下)",14.0,34.5,-0.2114,-0.2578,0.144],[1729,0,-2.16,0.2374,125.7,21.6,0.492,303430,2769252,0,"永康街","華廈(10層以下)",46.0,31.8,0.1074,0.0804,0.1174],[1730,0,-5.66,0.1642,117.3,18.4,0.805,303485,2769435,0,"永康街１７巷","華廈(10層以下)",44.0,56.4,-0.0213,0.0595,0.1923],[1731,0,-0.87,0.2415,133.4,22.8,0.611,303526,2769278,0,"金華街２４３巷","華廈(10層以下)",44.0,19.4,0.0797,0.0823,0.146],[1732,0,-1.96,0.1796,116.0,19.8,0.517,303367,2769320,0,"麗水街","華廈(10層以下)",16.0,35.2,0.0624,-0.0039,0.1236],[1733,0,-1.47,-0.152,82.2,22.0,0.348,303357,2769202,0,"金華街４８巷","華廈(10層以下)",37.0,40.1,-0.2443,-0.2596,0.0832],[1734,0,-0.74,0.2423,137.3,22.6,0.708,303511,2769333,0,"新生南路二段３０巷","華廈(10層以下)",43.0,13.0,0.0594,0.0667,0.169],[1735,0,-1.56,0.2068,129.3,22.4,0.437,303415,2769213,0,"麗水街１３巷","華廈(10層以下)",46.0,29.9,0.0853,0.0267,0.1044],[1736,0,-4.35,0.319,168.2,16.5,0.966,303420,2769526,0,"永康街４巷","華廈(10層以下)",46.0,10.7,0.0548,0.0768,0.2307],[1737,0,-2.23,0.1794,124.1,21.6,0.341,303353,2769219,0,"麗水街１３巷","華廈(10層以下)",48.0,36.2,0.0775,0.0356,0.0815],[1738,0,-4.2,0.3054,167.0,16.5,0.969,303418,2769525,0,"永康街４巷","華廈(10層以下)",46.0,10.7,0.0366,0.0681,0.2316],[1739,0,-2.64,0.3201,160.9,20.6,0.819,303465,2769348,0,"永康街７５巷","華廈(10層以下)",45.0,11.0,0.1027,0.1106,0.1956],[1740,0,-6.98,0.0763,117.9,17.0,0.837,303470,2769459,0,"永康街","華廈(10層以下)",48.0,53.4,-0.127,-0.0715,0.1999],[1741,0,-7.02,0.2246,136.5,17.0,0.833,303472,2769459,0,"永康街","華廈(10層以下)",48.0,53.4,0.0232,0.0756,0.1989],[1742,0,-4.01,0.0861,101.0,20.9,0.822,303477,2769352,1,"永康街","華廈(10層以下)",48.0,83.8,-0.0973,0.0351,0.1964],[1743,0,-3.68,0.1013,125.8,18.0,0.682,303524,2769471,0,"永康街１７巷","華廈(10層以下)",44.0,16.9,-0.0863,-0.0687,0.1629],[1744,0,-4.13,0.2846,159.8,16.5,0.968,303418,2769525,0,"永康街４巷","華廈(10層以下)",46.0,16.1,0.0176,0.0378,0.2313],[1745,0,-6.99,0.2041,141.2,17.3,0.816,303479,2769454,0,"永康街","華廈(10層以下)",48.0,40.4,0.0042,0.0659,0.1949],[1746,0,0.35,0.122,120.8,23.3,0.622,303554,2769352,0,"新生南路二段３０巷","華廈(10層以下)",43.0,27.7,-0.0422,-0.0766,0.1486],[1747,0,-4.31,0.2721,160.8,16.5,0.968,303419,2769525,0,"永康街４巷","華廈(10層以下)",46.0,10.7,0.0064,0.0309,0.2313],[1748,0,-4.72,-0.1256,84.7,21.0,0.412,303390,2769252,0,"麗水街９巷","華廈(10層以下)",45.0,69.6,-0.2116,-0.0717,0.0983],[1749,0,-7.06,0.2179,135.4,17.0,0.837,303470,2769460,0,"永康街","華廈(10層以下)",48.0,53.4,0.0165,0.0666,0.1999],[1750,0,-1.88,0.0164,104.8,23.1,0.662,303540,2769321,0,"新生南路二段３０巷","華廈(10層以下)",43.0,60.6,-0.1226,-0.1287,0.1582],[1751,2,-3.16,-0.295,71.3,19.3,-0.647,305825,2768712,0,"基隆路二段１８２巷","住宅大樓(11層+)",43.0,51.7,-0.1364,0.0062,-0.1546],[1752,2,-1.05,0.1301,100.0,22.8,-0.455,305652,2768878,0,"樂利路２８巷","華廈(10層以下)",35.0,44.0,0.2272,0.1849,-0.1087],[1753,2,0.77,-0.1879,76.7,19.0,-0.64,305801,2768760,0,"通化街","華廈(10層以下)",32.0,39.4,-0.017,0.0303,-0.1529],[1754,2,-6.52,-0.1813,75.5,17.7,-0.436,305748,2768984,0,"通安街","華廈(10層以下)",37.0,47.9,-0.0687,-0.0464,-0.1042],[1755,2,-3.1,-0.4065,72.4,18.4,-0.665,305851,2768721,0,"基隆路二段１８２巷","住宅大樓(11層+)",43.0,39.8,-0.2428,-0.0986,-0.1589],[1756,2,-6.44,-0.051,88.8,20.0,-0.444,305682,2768958,0,"樂利路２７巷","華廈(10層以下)",46.0,63.0,0.0721,0.1142,-0.1061],[1757,2,-7.96,-0.0249,95.2,17.2,-0.651,305801,2768816,0,"通化街","華廈(10層以下)",44.0,66.1,0.1385,0.2231,-0.1554],[1758,2,-7.96,0.0154,99.3,17.2,-0.65,305800,2768814,0,"通化街","華廈(10層以下)",45.0,66.1,0.177,0.2639,-0.1553],[1759,2,-5.38,-0.3002,75.1,18.7,-0.428,305702,2768972,0,"通化街２００巷","華廈(10層以下)",37.0,40.2,-0.1913,-0.1792,-0.1023],[1760,2,-7.29,-0.4162,73.6,18.9,-0.52,305749,2768828,0,"通化街２００巷","華廈(10層以下)",44.0,68.3,-0.3171,-0.2106,-0.1241],[1761,2,-5.05,-0.2476,79.4,19.1,-0.411,305689,2768984,0,"通化街２００巷","華廈(10層以下)",37.0,40.2,-0.1454,-0.1357,-0.0981],[1762,2,0.77,-0.1784,85.4,19.8,-0.634,305801,2768717,0,"基隆路二段１８２巷","住宅大樓(11層+)",43.0,50.2,-0.0251,0.0034,-0.1514],[1763,2,-1.88,0.3003,109.9,21.8,-0.335,305131,2770157,0,"仁愛路四段","住宅大樓(11層+)",2.0,56.4,0.3621,0.0216,-0.0799],[1764,0,3.03,0.2833,108.7,21.3,0.67,305223,2770470,0,"忠孝東路四段","住宅大樓(11層+)",1.0,61.0,0.1441,0.1237,0.1601],[1765,2,0.26,-0.0616,95.6,24.7,-0.443,305193,2770209,0,"敦化南路一段２５２巷","華廈(10層以下)",43.0,33.5,0.0425,0.0607,-0.1057],[1766,2,-2.32,0.1801,103.0,21.8,-0.33,305129,2770158,0,"仁愛路四段","住宅大樓(11層+)",2.0,41.1,0.2429,-0.0585,-0.0789],[1767,2,-2.23,0.3339,121.8,21.8,-0.33,305128,2770157,0,"仁愛路四段","住宅大樓(11層+)",2.0,39.0,0.3932,0.1061,-0.0788],[1768,0,3.11,0.2518,104.1,21.3,0.668,305222,2770470,0,"忠孝東路四段","住宅大樓(11層+)",1.0,64.3,0.113,0.0855,0.1597],[1769,1,-5.37,0.1165,96.3,17.0,-0.012,305003,2770193,0,"大安路二段２７巷","華廈(10層以下)",35.0,53.5,0.1024,0.0636,-0.0029],[1770,0,1.16,0.1606,115.4,20.1,0.611,305185,2770471,1,"忠孝東路四段","住宅大樓(11層+)",8.0,21.2,0.0173,0.1238,0.146],[1771,0,1.66,0.0465,92.8,20.1,0.609,305184,2770471,0,"忠孝東路四段","住宅大樓(11層+)",8.0,47.1,-0.0935,-0.0557,0.1455],[1772,0,-8.64,-0.0026,91.2,13.7,0.304,305066,2770425,0,"大安路一段８４巷","華廈(10層以下)",43.0,73.3,-0.0641,-0.0855,0.0725],[1773,0,2.11,0.0098,106.0,20.0,0.604,305181,2770474,0,"忠孝東路四段","住宅大樓(11層+)",8.0,20.6,-0.1207,-0.0041,0.1443],[1774,2,11.27,0.0639,85.5,27.5,-0.587,305280,2770196,0,"敦化南路一段２７０巷","華廈(10層以下)",15.0,81.5,0.2572,-0.081,-0.1402],[1775,0,1.92,-0.1295,94.5,20.0,0.605,305182,2770472,0,"忠孝東路四段","住宅大樓(11層+)",8.0,13.8,-0.2592,-0.1296,0.1446],[1776,2,-1.23,0.0934,97.5,21.8,-0.336,305131,2770156,0,"仁愛路四段","住宅大樓(11層+)",2.0,48.0,0.1711,-0.1426,-0.0801],[1777,0,2.29,-0.0863,100.0,20.1,0.611,305185,2770470,0,"忠孝東路四段","住宅大樓(11層+)",8.0,13.8,-0.2256,-0.0741,0.146],[1778,2,-0.9,0.1995,110.0,21.8,-0.332,305129,2770157,0,"仁愛路四段","住宅大樓(11層+)",2.0,48.0,0.2682,-0.0242,-0.0794],[1779,1,-3.47,0.2136,117.5,17.2,-0.077,305037,2770199,0,"復興南路一段２１９巷","華廈(10層以下)",14.0,38.3,0.2383,0.073,-0.0183],[1780,0,2.19,0.1097,117.4,20.1,0.612,305186,2770470,0,"忠孝東路四段","住宅大樓(11層+)",8.0,20.3,-0.0233,0.096,0.1462],[1781,0,2.31,0.1114,119.5,20.0,0.605,305182,2770474,1,"忠孝東路四段","住宅大樓(11層+)",8.0,18.6,-0.0253,0.1111,0.1445],[1782,1,-3.9,0.2337,106.8,16.2,0.054,304993,2770227,0,"復興南路一段２１９巷","華廈(10層以下)",16.0,65.2,0.2339,0.0532,0.0129],[1783,0,-7.6,0.1085,110.5,13.9,0.365,304986,2770398,0,"仁愛路四段２７巷","華廈(10層以下)",37.0,57.2,0.0249,0.0799,0.0871],[1784,0,-1.93,-0.058,103.7,23.4,0.328,305201,2770310,0,"敦化南路一段２５２巷","華廈(10層以下)",43.0,31.0,-0.1318,-0.1484,0.0784],[1785,0,1.95,0.1109,123.2,20.1,0.612,305186,2770472,0,"忠孝東路四段","住宅大樓(11層+)",9.0,13.8,-0.035,0.1209,0.1462],[1786,0,2.08,-0.0292,96.0,20.0,0.606,305182,2770472,0,"忠孝東路四段","住宅大樓(11層+)",9.0,38.0,-0.1642,-0.0898,0.1448],[1787,2,-1.39,0.3136,118.6,21.8,-0.333,305130,2770158,1,"仁愛路四段","住宅大樓(11層+)",2.0,56.4,0.3866,0.0452,-0.0796],[1788,0,1.91,0.0861,116.7,20.0,0.605,305182,2770473,0,"忠孝東路四段","住宅大樓(11層+)",9.0,20.0,-0.0547,0.0775,0.1444],[1789,0,1.87,0.1092,119.2,20.0,0.604,305182,2770473,0,"忠孝東路四段","住宅大樓(11層+)",9.0,20.1,-0.0306,0.0987,0.1444],[1790,0,1.85,0.0771,111.4,20.1,0.613,305186,2770470,0,"忠孝東路四段","住宅大樓(11層+)",9.0,26.7,-0.0588,0.0406,0.1463],[1791,0,0.9,0.1973,100.0,21.1,0.643,305191,2770394,0,"敦化南路一段２３６巷","華廈(10層以下)",1.0,78.6,0.0716,-0.0214,0.1536],[1792,0,1.84,0.0005,109.8,20.1,0.609,305184,2770470,0,"忠孝東路四段","住宅大樓(11層+)",9.0,13.8,-0.142,0.007,0.1456],[1793,2,1.59,-0.0912,88.4,24.5,-0.475,305187,2770172,0,"仁愛路四段９１巷","華廈(10層以下)",37.0,37.8,0.0134,-0.0124,-0.1136],[1794,0,1.84,0.0083,110.8,20.1,0.61,305185,2770470,0,"忠孝東路四段","住宅大樓(11層+)",9.0,13.5,-0.1345,0.0154,0.1457],[1795,0,-3.31,0.2441,122.0,17.5,0.153,305073,2770307,0,"大安路一段１１６巷","華廈(10層以下)",22.0,41.8,0.2077,0.1318,0.0365],[1796,2,-1.17,0.3226,120.6,21.8,-0.333,305130,2770156,0,"仁愛路四段","住宅大樓(11層+)",2.0,56.8,0.3901,0.061,-0.0796],[1797,2,7.56,0.0296,83.4,24.7,-0.444,305194,2770210,0,"敦化南路一段２７０巷","華廈(10層以下)",15.0,81.5,0.1839,-0.0868,-0.1061],[1798,0,-1.59,0.0408,94.4,18.6,0.403,305131,2770393,0,"敦化南路一段２３６巷","華廈(10層以下)",15.0,65.8,-0.0452,-0.0921,0.0962],[1799,2,12.86,0.0301,89.8,27.5,-0.59,305278,2770194,0,"敦化南路一段２７０巷","華廈(10層以下)",15.0,80.2,0.2164,-0.1155,-0.141],[1800,0,-4.84,0.0158,117.0,17.0,0.308,305094,2770366,0,"大安路一段","華廈(10層以下)",43.0,15.4,-0.0811,-0.0267,0.0736],[1801,0,1.99,-0.1331,101.8,20.1,0.612,305186,2770470,0,"忠孝東路四段","住宅大樓(11層+)",9.0,13.8,-0.2819,-0.1118,0.1462],[1802,0,-8.8,0.0255,106.0,13.8,0.312,305043,2770400,0,"大安路一段９６巷","華廈(10層以下)",44.0,65.6,-0.0545,-0.0128,0.0746],[1803,0,1.69,-0.0026,114.5,20.1,0.611,305185,2770470,0,"忠孝東路四段","住宅大樓(11層+)",9.0,13.8,-0.1437,0.0075,0.1459],[1804,0,1.88,-0.2898,86.6,20.1,0.61,305185,2770471,1,"忠孝東路四段","住宅大樓(11層+)",9.0,13.9,-0.4353,-0.2729,0.1457],[1805,0,3.92,0.149,114.8,21.5,0.703,305238,2770460,0,"忠孝東路四段","住宅大樓(11層+)",1.0,46.9,0.0006,0.0477,0.1678],[1806,0,-1.88,0.1259,131.7,16.9,0.181,304891,2770246,0,"復興南路一段","住宅大樓(11層+)",42.0,20.5,0.0494,0.1705,0.0431],[1807,0,-9.44,-0.0256,119.7,14.2,0.308,305071,2770399,0,"大安路一段９６巷","華廈(10層以下)",44.0,20.8,-0.1087,-0.027,0.0737],[1808,0,2.13,-0.0134,99.8,20.1,0.609,305184,2770471,1,"忠孝東路四段","住宅大樓(11層+)",9.0,43.7,-0.1474,-0.0848,0.1455],[1809,2,1.13,0.2193,132.5,24.2,-0.43,305180,2770197,1,"敦化南路一段２７０巷","華廈(10層以下)",42.0,28.7,0.3022,0.3525,-0.1028],[1810,0,-7.56,-0.1493,86.0,15.0,0.236,304995,2770338,0,"大安路一段１０６巷","華廈(10層以下)",37.0,67.4,-0.2021,-0.1579,0.0563],[1811,0,1.95,-0.0063,112.0,20.0,0.606,305182,2770473,0,"忠孝東路四段","住宅大樓(11層+)",9.0,20.3,-0.1502,-0.0056,0.1447],[1812,2,3.8,0.1373,119.7,28.5,-0.581,305327,2770178,0,"仁愛路四段","住宅大樓(11層+)",17.0,61.9,0.2729,0.0793,-0.1387],[1813,0,-8.57,0.0213,111.4,13.9,0.315,305030,2770393,0,"大安路一段９６巷","華廈(10層以下)",44.0,55.0,-0.0484,-0.0306,0.0752],[1814,0,2.07,0.0003,118.1,20.0,0.604,305181,2770472,0,"忠孝東路四段","住宅大樓(11層+)",9.0,12.7,-0.1334,0.0456,0.1443],[1815,0,1.9,-0.0995,105.5,20.0,0.608,305183,2770472,0,"忠孝東路四段","住宅大樓(11層+)",9.0,13.7,-0.2289,-0.0645,0.1452],[1816,2,7.53,-0.1059,89.0,24.7,-0.443,305192,2770209,0,"敦化南路一段２７０巷","華廈(10層以下)",15.0,51.4,0.0469,-0.069,-0.1058],[1817,0,2.1,0.026,116.4,20.2,0.612,305186,2770471,0,"忠孝東路四段","住宅大樓(11層+)",9.0,20.3,-0.1033,0.0432,0.1462],[1818,0,-8.64,0.0672,115.3,13.7,0.312,305043,2770400,0,"大安路一段９６巷","華廈(10層以下)",44.0,59.0,-0.0036,0.0161,0.0746],[1819,0,-1.6,-0.0053,117.1,23.4,0.325,305201,2770310,0,"敦化南路一段２５２巷","華廈(10層以下)",43.0,31.0,-0.0711,-0.0252,0.0777],[1820,0,4.11,0.1404,107.0,21.3,0.667,305221,2770469,0,"忠孝東路四段","住宅大樓(11層+)",1.0,64.3,0.016,0.033,0.1594],[1821,2,3.35,-0.0692,95.7,26.5,-0.607,305222,2770153,0,"仁愛路四段","住宅大樓(11層+)",12.0,37.6,0.0587,-0.1311,-0.1449],[1822,0,-4.85,0.0559,108.0,14.9,0.313,304971,2770352,0,"大安路一段１０６巷","華廈(10層以下)",37.0,47.2,-0.0283,-0.0569,0.0747],[1823,0,-6.79,-0.2153,66.1,18.0,0.192,305485,2770703,1,"敦化南路一段","住宅大樓(11層+)",52.0,115.1,-0.3102,0.0478,0.0458],[1824,0,-6.92,-0.4952,52.4,18.0,0.195,305483,2770703,0,"敦化南路一段","住宅大樓(11層+)",52.0,104.2,-0.5939,-0.2802,0.0465],[1825,0,-6.92,-0.5189,51.2,18.0,0.193,305485,2770702,1,"敦化南路一段","住宅大樓(11層+)",52.0,104.1,-0.6171,-0.3019,0.046],[1826,1,-5.65,0.3155,138.0,15.2,0.075,305638,2770643,0,"敦化南路一段１７７巷","華廈(10層以下)",51.0,23.6,0.2465,0.1163,0.0178],[1827,1,-7.27,-0.081,92.7,16.1,-0.148,305628,2770808,1,"市民大道四段","華廈(10層以下)",41.0,15.0,-0.075,-0.0478,-0.0354],[1828,1,-5.71,-0.0315,96.1,17.6,-0.155,305590,2770800,0,"忠孝東路四段１８１巷","華廈(10層以下)",42.0,15.8,-0.0229,-0.0178,-0.037],[1829,1,-3.01,-0.1149,88.1,20.1,0.016,305499,2770816,0,"市民大道四段","華廈(10層以下)",42.0,20.4,-0.1495,-0.1545,0.0039],[1830,0,-7.42,0.4021,151.8,20.1,0.659,305348,2770811,0,"敦化南路一段","住宅大樓(11層+)",52.0,58.1,0.1981,0.045,0.1575],[1831,0,-7.13,0.3167,141.2,20.1,0.661,305350,2770812,0,"敦化南路一段","住宅大樓(11層+)",52.0,58.1,0.1049,-0.0313,0.1579],[1832,1,-6.09,-0.0619,93.0,17.1,-0.162,305604,2770802,0,"市民大道四段","華廈(10層以下)",42.0,19.5,-0.054,-0.026,-0.0387],[1833,0,-6.62,0.2622,113.1,18.0,0.195,305484,2770702,1,"敦化南路一段","住宅大樓(11層+)",38.0,76.9,0.1771,0.3271,0.0465],[1834,0,-7.12,0.4944,170.5,20.1,0.662,305349,2770812,0,"敦化南路一段","住宅大樓(11層+)",52.0,55.9,0.2808,0.1417,0.1581],[1835,0,-7.44,0.4063,153.6,20.1,0.66,305348,2770811,0,"敦化南路一段","住宅大樓(11層+)",52.0,56.5,0.2017,0.0443,0.1576],[1836,0,-7.25,0.2685,130.7,20.1,0.661,305349,2770812,0,"敦化南路一段","住宅大樓(11層+)",52.0,62.9,0.0626,-0.0719,0.1579],[1837,0,-6.83,-0.0142,80.0,12.2,0.222,305692,2770672,0,"忠孝東路四段２０５巷","華廈(10層以下)",13.0,63.1,-0.0787,0.0103,0.0531],[1838,0,-7.19,0.2773,135.0,20.1,0.661,305349,2770811,0,"敦化南路一段","住宅大樓(11層+)",52.0,58.7,0.0675,-0.0709,0.1579],[1839,0,-7.05,0.4241,155.3,20.1,0.662,305349,2770811,0,"敦化南路一段","住宅大樓(11層+)",52.0,61.3,0.212,0.0876,0.1581],[1840,1,-4.98,0.2603,138.8,15.0,0.108,305644,2770653,0,"敦化南路一段１７７巷","華廈(10層以下)",51.0,23.6,0.1958,0.0853,0.0259],[1841,1,-4.71,0.2311,138.2,15.2,0.073,305635,2770643,0,"敦化南路一段１７７巷","華廈(10層以下)",51.0,18.1,0.1726,0.0438,0.0174],[1842,1,-4.34,0.4682,165.1,15.2,0.074,305638,2770643,0,"敦化南路一段１７７巷","華廈(10層以下)",51.0,33.7,0.4093,0.3125,0.0176],[1843,1,-4.64,0.2711,140.4,15.2,0.076,305637,2770644,0,"敦化南路一段１７７巷","華廈(10層以下)",51.0,23.7,0.2136,0.0933,0.018],[1844,1,-6.23,-0.0683,100.0,16.1,-0.149,305629,2770809,0,"市民大道四段","華廈(10層以下)",41.0,15.0,-0.0514,-0.0121,-0.0356],[1845,0,-6.04,0.4211,164.1,20.1,0.662,305349,2770811,0,"敦化南路一段","住宅大樓(11層+)",52.0,62.2,0.2211,0.105,0.158],[1846,0,-6.07,0.3521,154.8,20.1,0.656,305347,2770812,0,"敦化南路一段","住宅大樓(11層+)",52.0,59.6,0.1525,0.0311,0.1568],[1847,0,-6.35,0.3013,144.9,20.1,0.662,305349,2770810,0,"敦化南路一段","住宅大樓(11層+)",52.0,60.3,0.1079,-0.0311,0.1582],[1848,1,-4.53,-0.0382,103.4,17.8,-0.152,305584,2770799,0,"忠孝東路四段１８１巷","華廈(10層以下)",42.0,11.8,-0.02,-0.0189,-0.0362],[1849,0,-6.35,0.3499,152.5,20.1,0.661,305348,2770811,0,"敦化南路一段","住宅大樓(11層+)",52.0,64.6,0.1459,0.0418,0.1579],[1850,1,-3.79,-0.1812,78.3,18.4,-0.137,305567,2770802,0,"忠孝東路四段１８１巷","華廈(10層以下)",41.0,47.3,-0.1617,-0.0737,-0.0327],[1851,1,-3.81,-0.0493,88.4,18.3,-0.143,305574,2770799,0,"忠孝東路四段１８１巷","華廈(10層以下)",41.0,50.0,-0.0292,0.0679,-0.0341],[1852,0,-6.41,0.2107,133.8,20.1,0.66,305348,2770811,0,"敦化南路一段","住宅大樓(11層+)",52.0,62.4,0.0071,-0.1052,0.1577],[1853,1,-6.36,-0.1336,87.3,17.3,-0.11,305593,2770753,0,"忠孝東路四段１８１巷","華廈(10層以下)",41.0,51.9,-0.1095,-0.0077,-0.0264],[1854,0,-6.62,0.1115,119.5,20.1,0.66,305349,2770812,0,"敦化南路一段","住宅大樓(11層+)",52.0,63.4,-0.0862,-0.2106,0.1578],[1855,1,-6.88,-0.2552,81.1,15.5,-0.15,305636,2770805,0,"市民大道四段","華廈(10層以下)",41.0,23.2,-0.243,-0.187,-0.0358],[1856,0,-6.44,0.4063,166.9,20.1,0.662,305349,2770811,0,"敦化南路一段","住宅大樓(11層+)",52.0,56.9,0.1998,0.0748,0.1581],[1857,0,-6.32,0.3693,158.8,20.1,0.659,305348,2770812,0,"敦化南路一段","住宅大樓(11層+)",52.0,60.5,0.1627,0.0519,0.1575],[1858,0,-6.51,0.3844,157.8,20.1,0.657,305347,2770812,0,"敦化南路一段","住宅大樓(11層+)",52.0,63.2,0.1846,0.0677,0.1569],[1859,1,-3.06,-0.115,85.6,19.2,-0.106,305542,2770815,0,"市民大道四段","華廈(10層以下)",41.0,43.1,-0.1068,-0.0227,-0.0254],[1860,0,-6.58,0.1704,133.6,20.1,0.66,305349,2770812,0,"敦化南路一段","住宅大樓(11層+)",52.0,63.4,-0.0302,-0.1421,0.1577],[1861,1,-6.5,-0.0076,115.0,16.1,-0.145,305628,2770806,0,"市民大道四段","華廈(10層以下)",41.0,11.8,-0.002,0.0558,-0.0347],[1862,1,-11.13,0.3191,133.4,10.0,0.029,305734,2770756,0,"敦化南路一段１６１巷","華廈(10層以下)",41.0,51.0,0.2906,0.3211,0.0069],[1863,0,-6.56,0.3292,159.9,20.1,0.66,305348,2770811,1,"敦化南路一段","住宅大樓(11層+)",52.0,59.4,0.1256,0.008,0.1577],[1864,1,-5.11,-0.1794,97.3,17.1,-0.163,305603,2770804,0,"市民大道四段","華廈(10層以下)",42.0,14.6,-0.1595,-0.0884,-0.0388],[1865,1,3.54,0.2656,129.1,28.1,-0.022,304757,2768457,0,"和平東路二段９６巷","華廈(10層以下)",48.0,19.4,0.2487,0.2247,-0.0053],[1866,1,3.17,-0.0353,84.2,27.3,-0.041,304738,2768465,0,"和平東路二段９６巷","華廈(10層以下)",40.0,45.1,-0.03,-0.0397,-0.0099],[1867,2,-0.5,-0.2268,76.7,24.1,-0.246,304876,2768527,0,"復興南路二段","住宅大樓(11層+)",41.0,41.9,-0.2229,-0.0777,-0.0588],[1868,2,0.64,-0.2955,79.8,24.1,-0.241,304873,2768527,1,"復興南路二段","住宅大樓(11層+)",41.0,33.2,-0.2882,-0.1129,-0.0575],[1869,2,0.95,-0.2984,79.8,24.6,-0.201,304866,2768521,0,"復興南路二段","住宅大樓(11層+)",41.0,32.3,-0.3002,-0.1223,-0.0479],[1870,2,-1.65,0.0729,91.8,20.7,-0.419,304694,2768599,0,"和平東路二段１１８巷","無電梯公寓",15.0,30.7,0.1418,0.1148,-0.1001],[1871,1,2.13,0.0231,112.7,28.1,-0.027,304757,2768460,0,"和平東路二段９６巷","華廈(10層以下)",48.0,27.5,0.0385,0.03,-0.0066],[1872,2,4.4,-0.1129,95.4,22.7,-0.588,304868,2768618,0,"復興南路二段","住宅大樓(11層+)",38.0,24.4,0.0151,0.0328,-0.1404],[1873,2,-0.13,-0.2334,82.0,24.1,-0.243,304875,2768527,0,"復興南路二段","住宅大樓(11層+)",41.0,38.8,-0.2178,-0.0828,-0.058],[1874,2,7.23,-0.0647,95.8,22.7,-0.448,304894,2768684,0,"和平東路二段２６５巷","華廈(10層以下)",37.0,38.5,0.0489,0.0215,-0.1071],[1875,2,0.34,-0.0799,100.0,24.1,-0.234,304872,2768526,0,"復興南路二段","住宅大樓(11層+)",41.0,33.2,-0.0798,0.0902,-0.0559],[1876,2,0.68,-0.0847,105.3,24.6,-0.195,304866,2768520,0,"復興南路二段","住宅大樓(11層+)",41.0,32.3,-0.0965,0.0624,-0.0465],[1877,2,0.98,0.0511,105.4,22.3,-0.285,304640,2768547,0,"和平東路二段１１８巷","華廈(10層以下)",17.0,41.6,0.1194,0.0974,-0.068],[1878,2,5.42,-0.0624,97.0,21.8,-0.855,304820,2768671,0,"復興南路二段","住宅大樓(11層+)",16.0,45.0,0.1358,0.1225,-0.2041],[1879,1,1.79,0.1127,133.0,28.0,-0.026,304757,2768462,0,"和平東路二段９６巷","華廈(10層以下)",48.0,25.6,0.1168,0.0828,-0.0062],[1880,2,4.88,-0.1869,93.6,21.8,-0.851,304821,2768669,0,"復興南路二段","住宅大樓(11層+)",16.0,21.9,0.0103,0.0223,-0.2033],[1881,2,-2.26,0.0825,98.4,20.5,-0.422,304678,2768599,0,"和平東路二段１１８巷","無電梯公寓",15.0,30.5,0.145,0.066,-0.1007],[1882,2,0.69,-0.0799,97.7,23.8,-0.201,304821,2768543,0,"復興南路二段","住宅大樓(11層+)",15.0,27.2,-0.0538,-0.0922,-0.0481],[1883,2,-0.39,-0.135,93.6,20.8,-0.354,304654,2768572,1,"和平東路二段１１８巷","華廈(10層以下)",17.0,26.7,-0.0554,-0.0946,-0.0845],[1884,1,7.67,-0.2637,85.7,32.7,-0.091,304855,2768357,0,"復興南路二段","住宅大樓(11層+)",28.0,19.2,-0.2688,-0.1304,-0.0218],[1885,1,7.74,-0.1969,85.5,32.7,-0.097,304868,2768356,0,"復興南路二段","住宅大樓(11層+)",28.0,33.7,-0.1932,-0.0433,-0.0232],[1886,1,7.91,-0.0281,102.6,32.7,-0.092,304856,2768357,0,"復興南路二段","住宅大樓(11層+)",28.0,32.8,-0.0312,0.129,-0.0219],[1887,2,2.01,-0.4435,66.5,23.0,-0.215,304712,2768549,0,"和平東路二段１１８巷","華廈(10層以下)",17.0,37.6,-0.3801,-0.2741,-0.0512],[1888,1,10.77,-0.1332,88.4,35.7,-0.106,304870,2768280,1,"辛亥路三段","住宅大樓(11層+)",16.0,36.6,-0.119,-0.0122,-0.0253],[1889,2,0.61,-0.2092,88.2,24.7,-0.177,304859,2768519,0,"復興南路二段","住宅大樓(11層+)",41.0,41.9,-0.197,0.0594,-0.0423],[1890,2,-1.4,-0.2592,81.1,25.4,-0.542,305128,2769010,0,"四維路１７０巷","華廈(10層以下)",47.0,26.3,-0.1404,-0.1598,-0.1294],[1891,2,-2.81,-0.0241,90.2,19.7,-0.521,304979,2768966,0,"復興南路二段１７１巷","華廈(10層以下)",43.0,39.6,0.0763,0.092,-0.1245],[1892,2,1.12,0.0126,99.0,25.4,-0.539,305128,2769012,0,"四維路１７０巷","華廈(10層以下)",47.0,24.6,0.1124,0.0459,-0.1288],[1893,2,-1.54,-0.1879,90.0,25.4,-0.544,305130,2769009,0,"四維路１７０巷","華廈(10層以下)",47.0,18.0,-0.0693,-0.1049,-0.1298],[1894,2,-0.72,-0.314,71.7,24.9,-0.596,305128,2768983,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.2,-0.2237,-0.1289,-0.1424],[1895,2,0.86,0.0159,104.5,25.4,-0.541,305128,2769011,0,"四維路１７０巷","華廈(10層以下)",47.0,11.7,0.1151,0.023,-0.1291],[1896,2,-3.74,-0.3289,72.1,21.2,-0.655,305086,2768918,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,30.5,-0.2249,-0.0893,-0.1563],[1897,2,-3.39,-0.2306,80.9,21.2,-0.637,305082,2768927,0,"四維路１９８巷","住宅大樓(11層+)",39.0,30.7,-0.1403,0.017,-0.1521],[1898,0,-4.03,0.0458,91.1,20.5,0.266,304967,2769151,0,"復興南路二段１１１巷","華廈(10層以下)",36.0,44.9,-0.023,-0.0721,0.0636],[1899,2,-1.04,-0.2636,74.3,24.9,-0.6,305127,2768982,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.2,-0.1641,-0.0892,-0.1433],[1900,2,-1.64,-0.2569,74.8,18.3,-0.37,304877,2769007,0,"復興南路二段","住宅大樓(11層+)",26.0,28.1,-0.1768,-0.1873,-0.0885],[1901,2,-3.44,0.0066,98.3,21.2,-0.637,305083,2768928,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,32.9,0.1018,0.1994,-0.1522],[1902,2,-3.6,-0.1977,82.9,21.7,-0.619,305088,2768947,0,"四維路１９８巷","住宅大樓(11層+)",39.0,27.8,-0.0999,0.0205,-0.1478],[1903,2,0.98,0.0042,97.4,25.4,-0.544,305131,2769008,0,"四維路１７０巷","華廈(10層以下)",47.0,24.6,0.1095,0.0302,-0.13],[1904,2,-2.42,-0.2406,85.0,21.2,-0.638,305083,2768927,0,"四維路１９８巷","住宅大樓(11層+)",39.0,30.7,-0.1373,0.0281,-0.1524],[1905,0,-5.12,0.3444,109.6,20.6,0.367,305018,2769175,0,"瑞安街２３巷","華廈(10層以下)",48.0,106.6,0.2873,0.0839,0.0877],[1906,2,-2.49,-0.3649,74.9,21.2,-0.635,305082,2768928,0,"四維路１９８巷","住宅大樓(11層+)",39.0,30.5,-0.2604,-0.1005,-0.1518],[1907,2,2.04,-0.0628,99.3,25.4,-0.543,305129,2769009,0,"四維路１７０巷","華廈(10層以下)",47.0,20.6,0.0494,-0.0157,-0.1298],[1908,2,1.97,-0.0493,104.5,25.4,-0.545,305130,2769008,0,"四維路１７０巷","華廈(10層以下)",47.0,11.7,0.0605,-0.0167,-0.1301],[1909,2,-0.81,-0.2584,81.0,23.6,-0.592,305107,2768977,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,31.1,-0.1584,-0.0377,-0.1414],[1910,2,-2.32,-0.216,83.4,22.4,-0.565,305089,2768989,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,31.2,-0.1139,-0.0165,-0.135],[1911,2,2.06,0.0449,111.2,25.4,-0.541,305128,2769010,0,"四維路１７０巷","華廈(10層以下)",47.0,19.5,0.1553,0.0918,-0.1293],[1912,2,-6.51,-0.2781,89.0,19.9,-0.573,305047,2768946,0,"四維路１９８巷","住宅大樓(11層+)",39.0,27.8,-0.1663,-0.0222,-0.1369],[1913,2,1.94,-0.0106,108.4,25.4,-0.538,305129,2769012,0,"四維路１７０巷","華廈(10層以下)",47.0,12.3,0.098,0.0231,-0.1286],[1914,2,-2.72,-0.1686,89.8,21.9,-0.563,305079,2768990,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,31.2,-0.0726,0.0692,-0.1345],[1915,2,-2.02,-0.1965,86.1,22.4,-0.566,305088,2768988,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,31.2,-0.1015,0.0143,-0.1352],[1916,0,-6.14,0.0799,111.6,20.7,0.315,305022,2769155,0,"大安路二段１４２巷","華廈(10層以下)",48.0,41.5,0.0174,-0.0103,0.0754],[1917,2,-3.56,-0.2021,90.2,19.9,-0.571,305045,2768946,0,"四維路１９８巷","住宅大樓(11層+)",39.0,27.9,-0.1188,0.0522,-0.1365],[1918,2,1.98,-0.0085,108.8,25.4,-0.541,305128,2769011,0,"四維路１７０巷","華廈(10層以下)",47.0,12.3,0.0998,0.0263,-0.1292],[1919,2,1.9,-0.0511,103.9,25.4,-0.539,305130,2769011,0,"四維路１７０巷","華廈(10層以下)",47.0,12.3,0.0586,-0.0185,-0.1288],[1920,2,1.96,0.0648,112.8,25.4,-0.545,305130,2769008,0,"四維路１７０巷","華廈(10層以下)",47.0,19.5,0.1796,0.106,-0.1301],[1921,2,1.67,-0.0301,103.2,25.4,-0.544,305131,2769008,0,"四維路１７０巷","華廈(10層以下)",47.0,20.6,0.079,0.0039,-0.1299],[1922,2,-0.9,-0.2843,78.4,18.3,-0.367,304877,2769008,0,"復興南路二段","住宅大樓(11層+)",26.0,28.1,-0.2,-0.2006,-0.0877],[1923,2,1.8,0.1126,120.5,25.4,-0.542,305129,2769010,1,"四維路１７０巷","華廈(10層以下)",47.0,19.5,0.2165,0.1517,-0.1294],[1924,2,-2.33,-0.0795,93.3,20.7,-0.344,304967,2769046,1,"復興南路二段１５１巷","華廈(10層以下)",39.0,30.5,-0.007,0.002,-0.0821],[1925,2,-3.16,-0.278,80.9,21.9,-0.563,305078,2768989,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,31.2,-0.1841,-0.0557,-0.1345],[1926,2,-0.8,-0.1097,104.7,25.4,-0.546,305130,2769007,0,"四維路１７０巷","華廈(10層以下)",47.0,18.0,0.0144,-0.0125,-0.1303],[1927,0,-3.4,-0.0451,89.2,20.5,0.265,304967,2769151,0,"復興南路二段１１１巷","華廈(10層以下)",36.0,44.9,-0.1059,-0.1507,0.0634],[1928,2,-2.21,-0.297,66.5,18.5,-0.562,304915,2768950,0,"和平東路二段２６５巷","華廈(10層以下)",35.0,57.7,-0.1691,-0.2077,-0.1343],[1929,2,0.24,-0.2125,85.4,25.1,-0.637,305139,2768975,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.0,-0.1074,-0.0104,-0.1521],[1930,2,1.57,-0.0694,102.9,25.4,-0.542,305129,2769010,0,"四維路１７０巷","華廈(10層以下)",47.0,12.3,0.0361,-0.0479,-0.1294],[1931,2,-1.11,-0.1334,92.7,23.6,-0.589,305108,2768979,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,31.1,-0.0396,0.0767,-0.1408],[1932,2,-3.16,-0.1925,88.1,21.9,-0.563,305079,2768990,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,31.2,-0.0987,0.0301,-0.1344],[1933,2,-4.14,-0.2859,80.7,19.1,-0.599,304979,2768927,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,34.3,-0.1928,-0.0086,-0.1431],[1934,2,-4.08,-0.1371,90.0,19.3,-0.558,305017,2768929,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,39.1,-0.0518,0.0791,-0.1333],[1935,2,-1.82,-0.2661,82.8,22.4,-0.702,305104,2768917,0,"四維路１９８巷","住宅大樓(11層+)",39.0,30.5,-0.1478,0.0098,-0.1676],[1936,2,1.8,0.1805,128.9,25.4,-0.54,305128,2769011,0,"四維路１７０巷","華廈(10層以下)",47.0,19.5,0.284,0.2197,-0.129],[1937,2,-4.13,-0.251,80.1,19.3,-0.557,305016,2768929,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,39.3,-0.1649,-0.0364,-0.1331],[1938,2,0.02,-0.2567,87.4,25.3,-0.591,305137,2768987,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,24.9,-0.1598,-0.0732,-0.1412],[1939,2,-0.13,-0.3068,82.7,24.9,-0.782,305142,2768959,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.0,-0.1657,-0.0248,-0.1869],[1940,2,-3.65,-0.3212,82.8,21.3,-0.549,305061,2769009,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,30.4,-0.2384,-0.0879,-0.1311],[1941,2,-0.77,-0.1392,96.2,18.3,-0.383,304879,2769006,0,"復興南路二段","住宅大樓(11層+)",27.0,28.1,-0.0584,-0.0502,-0.0916],[1942,2,0.05,-0.2419,86.6,25.1,-0.628,305138,2768977,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.0,-0.1362,-0.0368,-0.15],[1943,2,-3.97,-0.3207,84.9,19.9,-0.572,305046,2768946,0,"四維路１９８巷","住宅大樓(11層+)",39.0,27.9,-0.2421,-0.077,-0.1367],[1944,2,-2.93,-0.3369,81.4,21.2,-0.656,305087,2768919,1,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,30.5,-0.2313,-0.0747,-0.1567],[1945,2,-4.02,-0.2179,89.4,19.3,-0.573,305010,2768918,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,34.2,-0.1334,0.0092,-0.1368],[1946,2,-0.76,-0.0598,116.1,25.4,-0.546,305131,2769007,0,"四維路１７０巷","華廈(10層以下)",47.0,18.0,0.0614,0.0521,-0.1304],[1947,2,-2.21,-0.0098,102.5,19.7,-0.524,304977,2768965,0,"復興南路二段１７１巷","華廈(10層以下)",43.0,40.6,0.0992,0.1127,-0.1253],[1948,2,-4.06,-0.2216,88.6,20.5,-0.571,305056,2768967,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,31.1,-0.1271,-0.0277,-0.1363],[1949,2,0.02,-0.3813,76.0,24.9,-0.601,305127,2768981,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.2,-0.2868,-0.168,-0.1437],[1950,2,-1.82,-0.0385,101.3,19.4,-0.463,304933,2769014,0,"復興南路二段１５１巷","華廈(10層以下)",17.0,30.5,0.0705,0.0729,-0.1105],[1951,2,-4.31,-0.331,79.4,18.9,-0.587,304955,2768931,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,39.0,-0.2396,-0.0658,-0.1402],[1952,2,-4.29,-0.3205,78.2,19.3,-0.555,305012,2768929,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,39.0,-0.2325,-0.1132,-0.1325],[1953,2,-3.34,-0.2246,92.3,18.6,-0.626,304947,2768907,1,"和平東路二段２６５巷","住宅大樓(11層+)",39.0,33.7,-0.1286,0.0007,-0.1494],[1954,2,0.6,-0.2301,90.0,25.1,-0.635,305138,2768975,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.0,-0.1192,0.0087,-0.1516],[1955,2,-3.68,-0.229,87.4,19.1,-0.599,304974,2768928,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,44.8,-0.1258,-0.0006,-0.143],[1956,2,1.9,-0.0742,109.6,25.4,-0.546,305130,2769008,0,"四維路１７０巷","華廈(10層以下)",47.0,12.3,0.0403,-0.02,-0.1303],[1957,2,-3.83,-0.3075,83.2,18.9,-0.584,304953,2768933,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,39.0,-0.2113,-0.0693,-0.1394],[1958,2,2.04,0.007,119.9,25.4,-0.543,305129,2769009,0,"四維路１７０巷","華廈(10層以下)",47.0,11.7,0.1171,0.0655,-0.1298],[1959,2,1.9,-0.0322,114.3,25.4,-0.543,305130,2769009,1,"四維路１７０巷","華廈(10層以下)",47.0,12.2,0.0817,0.0219,-0.1298],[1960,2,-4.36,-0.1386,97.9,18.5,-0.564,304918,2768949,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,39.0,-0.0436,0.0918,-0.1347],[1961,0,8.09,0.0775,103.2,32.5,0.155,305501,2769970,0,"仁愛路四段１２２巷","華廈(10層以下)",36.0,22.8,0.017,0.1135,0.0371],[1962,0,-2.09,0.3294,114.8,24.6,0.392,305333,2769765,0,"敦化南路一段","住宅大樓(11層+)",15.0,53.1,0.2289,0.0719,0.0935],[1963,0,7.59,-0.0853,87.8,31.5,0.17,305520,2769899,0,"仁愛路四段１２２巷","華廈(10層以下)",36.0,22.8,-0.1472,-0.0405,0.0406],[1964,0,0.49,0.2763,115.7,25.6,0.357,305434,2769740,0,"敦化南路一段","住宅大樓(11層+)",20.0,42.7,0.1637,0.0399,0.0852],[1965,0,8.19,0.1145,89.8,31.5,0.176,305514,2769877,0,"仁愛路四段１２２巷","華廈(10層以下)",35.0,64.0,0.0631,0.0097,0.0421],[1966,1,4.91,0.0291,97.9,26.4,0.085,305490,2769662,0,"敦化南路一段３２９巷","華廈(10層以下)",37.0,41.9,0.0009,0.0319,0.0202],[1967,0,1.06,0.1229,115.5,25.5,0.368,305433,2769747,0,"敦化南路一段","住宅大樓(11層+)",20.0,21.6,0.0145,-0.0179,0.0878],[1968,0,-4.39,-0.0257,99.4,24.0,0.332,305255,2769725,0,"四維路６６巷","住宅大樓(11層+)",43.0,52.5,-0.1159,-0.0231,0.0794],[1969,0,2.21,0.2803,123.7,27.4,0.275,305346,2769850,0,"敦化南路一段","住宅大樓(11層+)",8.0,41.5,0.207,0.1521,0.0657],[1970,0,-4.61,-0.053,95.8,24.0,0.333,305253,2769726,0,"四維路６６巷","住宅大樓(11層+)",43.0,52.5,-0.1377,-0.0583,0.0795],[1971,0,2.0,0.122,102.0,29.6,0.273,305429,2769862,0,"敦化南路一段","住宅大樓(11層+)",35.0,73.0,0.0548,-0.09,0.0652],[1972,0,1.92,0.1481,103.0,29.6,0.282,305420,2769863,0,"敦化南路一段","住宅大樓(11層+)",35.0,76.6,0.0804,-0.0781,0.0675],[1973,0,-4.22,0.0119,95.0,24.4,0.331,305288,2769700,0,"四維路７６巷","住宅大樓(11層+)",43.0,64.8,-0.0688,-0.011,0.079],[1974,0,-3.93,-0.0289,99.5,24.2,0.333,305241,2769724,0,"四維路６６巷","住宅大樓(11層+)",43.0,52.5,-0.1219,-0.0166,0.0795],[1975,0,5.57,-0.0053,87.1,30.2,0.227,305477,2769852,1,"仁愛路四段１１２巷","華廈(10層以下)",34.0,78.0,-0.0386,-0.0973,0.0542],[1976,0,-4.05,-0.0737,97.1,23.6,0.314,305187,2769719,1,"信義路四段９９巷","住宅大樓(11層+)",44.0,51.8,-0.1732,-0.0793,0.075],[1977,0,8.58,-0.0873,91.2,31.6,0.162,305519,2769906,0,"仁愛路四段１２２巷","華廈(10層以下)",36.0,31.7,-0.1426,-0.0465,0.0388],[1978,0,7.21,0.4429,138.3,32.7,0.187,305427,2769957,0,"敦化南路一段","住宅大樓(11層+)",36.0,62.5,0.3613,0.2334,0.0447],[1979,0,-4.76,-0.0369,99.0,24.0,0.332,305254,2769723,0,"四維路６６巷","住宅大樓(11層+)",43.0,52.5,-0.1308,-0.056,0.0793],[1980,0,-2.82,0.1526,120.4,24.1,0.344,305238,2769751,0,"四維路６６巷","華廈(10層以下)",43.0,43.2,0.0855,0.1422,0.0821],[1981,0,0.91,0.2122,128.4,25.5,0.368,305432,2769747,0,"敦化南路一段","住宅大樓(11層+)",20.0,21.6,0.0943,0.055,0.0879],[1982,0,1.12,0.2241,113.6,25.5,0.368,305433,2769748,0,"敦化南路一段","住宅大樓(11層+)",20.0,51.0,0.1182,-0.0262,0.0879],[1983,0,-3.9,0.0218,100.1,23.6,0.304,305186,2769710,0,"四維路７６巷","住宅大樓(11層+)",44.0,65.8,-0.0688,0.0397,0.0726],[1984,0,5.61,0.127,111.4,26.6,0.181,305534,2769710,0,"仁愛路四段１２２巷","華廈(10層以下)",29.0,37.7,0.0684,0.0772,0.0432],[1985,0,0.84,0.1713,122.9,25.5,0.367,305433,2769746,0,"敦化南路一段","住宅大樓(11層+)",20.0,21.6,0.0554,0.0108,0.0877],[1986,0,-0.27,0.0667,102.0,27.4,0.28,305348,2769849,0,"敦化南路一段","住宅大樓(11層+)",8.0,58.8,0.0058,-0.0845,0.0668],[1987,0,-1.47,0.2946,128.4,24.5,0.384,305333,2769752,0,"敦化南路一段","住宅大樓(11層+)",15.0,37.6,0.1935,0.0896,0.0918],[1988,0,4.33,-0.0329,100.0,32.2,0.143,305516,2769967,0,"四維路６６巷","住宅大樓(11層+)",43.0,52.5,-0.1002,-0.0719,0.0342],[1989,0,-4.41,-0.0739,95.4,24.2,0.32,305254,2769700,0,"四維路７６巷","住宅大樓(11層+)",43.0,58.5,-0.1611,-0.0963,0.0765],[1990,0,4.01,0.2131,129.9,32.3,0.2,305436,2769944,1,"敦化南路一段","住宅大樓(11層+)",36.0,53.5,0.1436,0.0866,0.0479],[1991,0,12.96,-0.1102,92.5,32.3,0.146,305510,2769971,0,"仁愛路四段１１２巷","華廈(10層以下)",37.0,39.5,-0.1317,0.0198,0.035],[1992,0,3.08,-0.0517,103.3,26.7,0.246,305305,2769853,0,"四維路","華廈(10層以下)",1.0,12.8,-0.0944,-0.0638,0.0588],[1993,0,-3.93,-0.0481,105.0,23.6,0.314,305186,2769719,0,"信義路四段９９巷","住宅大樓(11層+)",44.0,52.6,-0.1521,-0.0444,0.075],[1994,0,-4.34,-0.0254,101.1,24.2,0.32,305264,2769696,1,"四維路７６巷","住宅大樓(11層+)",43.0,58.5,-0.1188,-0.0415,0.0765],[1995,0,4.91,0.229,124.0,30.2,0.228,305477,2769853,0,"仁愛路四段１１２巷","華廈(10層以下)",34.0,63.2,0.1883,0.1616,0.0544],[1996,0,7.68,0.0863,107.1,30.7,0.213,305487,2769862,1,"仁愛路四段１１２巷","華廈(10層以下)",34.0,44.9,0.0278,0.0256,0.0509],[1997,0,5.67,-0.0188,100.0,26.8,0.222,305540,2769726,0,"安和路一段９０巷","華廈(10層以下)",29.0,39.3,-0.0853,-0.0823,0.053],[1998,0,-4.03,-0.0781,95.3,24.3,0.313,305235,2769699,0,"四維路７６巷","住宅大樓(11層+)",43.0,58.5,-0.1656,-0.0902,0.0748],[1999,0,-4.18,0.0017,106.0,23.6,0.312,305187,2769718,1,"信義路四段９９巷","住宅大樓(11層+)",44.0,58.7,-0.0919,0.0035,0.0746],[2000,0,3.83,0.0404,99.0,26.8,0.181,305271,2769864,0,"東豐街","華廈(10層以下)",3.0,42.6,0.0194,-0.083,0.0433],[2001,0,1.66,0.3842,139.0,29.6,0.283,305419,2769864,1,"敦化南路一段","住宅大樓(11層+)",35.0,76.6,0.3078,0.142,0.0675],[2002,0,1.06,0.2095,135.7,25.5,0.367,305433,2769746,1,"敦化南路一段","住宅大樓(11層+)",20.0,21.6,0.0862,0.064,0.0876],[2003,0,-1.64,0.1205,113.9,25.0,0.355,305343,2769696,0,"敦化南路一段","華廈(10層以下)",43.0,66.6,0.0464,0.1066,0.0847],[2004,1,8.81,0.0224,110.5,32.1,0.106,305522,2769996,0,"仁愛路四段１２２巷","華廈(10層以下)",36.0,24.3,-0.0265,0.0695,0.0254],[2005,0,4.52,-0.063,103.0,32.2,0.144,305515,2769968,0,"四維路６６巷","住宅大樓(11層+)",43.0,52.5,-0.1369,-0.0951,0.0343],[2006,0,0.18,0.3277,132.0,26.8,0.262,305481,2769736,0,"敦化南路一段","住宅大樓(11層+)",47.0,80.9,0.2382,0.1782,0.0626],[2007,0,-2.63,0.1144,124.1,24.0,0.34,305246,2769750,0,"四維路６６巷","華廈(10層以下)",43.0,43.4,0.0554,0.1129,0.0812],[2008,0,-4.47,0.0373,114.0,24.0,0.332,305256,2769725,1,"四維路６６巷","住宅大樓(11層+)",43.0,52.5,-0.0486,0.0275,0.0794],[2009,0,1.22,-0.1268,83.9,24.2,0.369,305299,2769782,0,"四維路５２巷","華廈(10層以下)",2.0,45.3,-0.176,-0.2754,0.0882],[2010,0,4.02,0.179,115.0,29.3,0.28,305432,2769854,0,"敦化南路一段","住宅大樓(11層+)",35.0,58.2,0.0914,-0.0199,0.0668],[2011,0,4.37,0.2945,130.1,29.6,0.276,305428,2769861,0,"敦化南路一段","住宅大樓(11層+)",35.0,56.9,0.2056,0.1044,0.0658],[2012,0,1.85,0.2829,129.7,29.3,0.28,305431,2769854,0,"敦化南路一段","住宅大樓(11層+)",35.0,74.3,0.2131,0.0917,0.0669],[2013,0,-3.88,-0.046,101.3,24.2,0.319,305265,2769695,1,"四維路７６巷","住宅大樓(11層+)",43.0,58.5,-0.1328,-0.0509,0.0762],[2014,0,3.88,-0.0833,94.1,26.1,0.292,305463,2769737,0,"仁愛路四段１１２巷","華廈(10層以下)",36.0,43.0,-0.1572,-0.132,0.0698],[2015,0,-0.23,0.181,121.9,24.0,0.34,305247,2769750,0,"四維路６６巷","華廈(10層以下)",43.0,43.2,0.1077,0.0991,0.0811],[2016,0,-4.28,-0.0326,106.7,24.1,0.333,305252,2769725,0,"四維路６６巷","住宅大樓(11層+)",43.0,52.5,-0.1205,-0.0386,0.0794],[2017,0,-1.49,-0.0136,100.5,25.0,0.354,305342,2769695,0,"敦化南路一段","華廈(10層以下)",43.0,66.6,-0.0735,-0.0148,0.0844],[2018,0,9.16,-0.0527,104.5,32.5,0.154,305502,2769971,0,"仁愛路四段１２２巷","華廈(10層以下)",36.0,22.8,-0.1006,0.0437,0.0368],[2019,1,-11.46,-0.1233,84.0,10.1,0.019,305793,2770763,0,"忠孝東路四段２２３巷","華廈(10層以下)",41.0,45.3,-0.1481,-0.121,0.0045],[2020,1,-11.4,-0.0794,88.6,10.1,0.019,305793,2770763,0,"忠孝東路四段２２３巷","華廈(10層以下)",41.0,43.8,-0.1063,-0.0727,0.0044],[2021,0,6.62,-0.3649,63.7,37.4,0.159,304557,2768287,0,"辛亥路二段","住宅大樓(11層+)",37.0,76.7,-0.4122,-0.0501,0.038],[2022,2,4.16,-0.0408,83.3,28.6,-0.183,304577,2768480,0,"和平東路二段９６巷","華廈(10層以下)",34.0,42.0,0.0017,-0.0406,-0.0438],[2023,1,10.61,0.0087,87.4,39.4,-0.04,304440,2768304,0,"辛亥路二段","住宅大樓(11層+)",40.0,40.2,-0.0121,0.0214,-0.0096],[2024,0,9.01,-0.0598,87.8,37.1,0.172,304569,2768287,0,"辛亥路二段","住宅大樓(11層+)",37.0,58.1,-0.1408,0.1512,0.0411],[2025,0,5.73,-0.368,69.4,36.2,0.176,304582,2768312,0,"辛亥路二段１７１巷","住宅大樓(11層+)",37.0,59.8,-0.4309,-0.0848,0.0421],[2026,0,8.2,-0.2296,77.4,36.0,0.174,304584,2768315,0,"辛亥路二段１７１巷","住宅大樓(11層+)",37.0,50.4,-0.3171,-0.0265,0.0416],[2027,0,8.43,-0.1643,83.1,36.0,0.174,304584,2768315,0,"辛亥路二段１７１巷","住宅大樓(11層+)",37.0,51.1,-0.2571,0.0488,0.0415],[2028,0,6.78,-0.4134,68.1,36.0,0.175,304586,2768313,0,"辛亥路二段１７１巷","住宅大樓(11層+)",37.0,68.9,-0.4634,-0.0806,0.0417],[2029,0,10.28,-0.0686,92.6,37.4,0.161,304558,2768288,0,"辛亥路二段","住宅大樓(11層+)",37.0,58.3,-0.136,0.1716,0.0383],[2030,1,6.73,0.2579,117.7,34.3,0.038,304545,2768382,0,"和平東路二段９６巷","華廈(10層以下)",48.0,75.5,0.2669,0.3644,0.0091],[2031,1,7.7,-0.4705,62.8,35.7,-0.005,304515,2768369,0,"和平東路二段７６巷","華廈(10層以下)",43.0,45.4,-0.4522,-0.4145,-0.0011],[2032,0,10.14,-0.0601,101.4,37.1,0.173,304570,2768287,0,"辛亥路二段","住宅大樓(11層+)",37.0,57.7,-0.1486,0.1489,0.0413],[2033,1,11.64,0.4299,177.5,38.1,0.112,304530,2768298,1,"和平東路二段９６巷","華廈(10層以下)",47.0,6.9,0.386,0.2688,0.0268],[2034,0,6.86,-0.4607,70.1,36.1,0.165,304571,2768323,0,"辛亥路二段１７１巷","住宅大樓(11層+)",37.0,68.9,-0.524,-0.1597,0.0393],[2035,1,11.77,0.4507,179.7,38.0,0.118,304533,2768298,0,"和平東路二段９６巷","華廈(10層以下)",47.0,9.9,0.4035,0.2975,0.0283],[2036,0,8.99,-0.2926,82.3,36.2,0.174,304590,2768308,0,"辛亥路二段１７１巷","住宅大樓(11層+)",37.0,50.4,-0.358,-0.0343,0.0417],[2037,1,8.37,-0.1196,89.9,34.2,0.129,304618,2768339,0,"辛亥路三段","住宅大樓(11層+)",16.0,35.8,-0.1522,-0.0553,0.0307],[2038,0,8.84,-0.2253,87.6,36.2,0.174,304590,2768310,1,"辛亥路二段１７１巷","住宅大樓(11層+)",37.0,50.2,-0.2869,0.0274,0.0415],[2039,2,1.12,0.0164,87.2,28.2,-0.204,305510,2768679,0,"安和路一段","住宅大樓(11層+)",33.0,80.2,0.0461,0.1584,-0.0488],[2040,2,0.39,0.0085,86.7,26.1,-0.239,305539,2768768,0,"安和路二段","住宅大樓(11層+)",39.0,62.2,0.0248,0.0069,-0.057],[2041,2,3.63,-0.3399,74.1,22.2,-0.971,305702,2768561,0,"基隆路二段","住宅大樓(11層+)",35.0,17.1,-0.135,-0.1254,-0.232],[2042,2,-1.09,0.1686,107.3,25.5,-0.251,305532,2768816,0,"安和路二段","住宅大樓(11層+)",43.0,46.6,0.1877,0.1587,-0.0599],[2043,2,-1.61,-0.3795,79.5,20.5,-0.652,305801,2768647,1,"基隆路二段","住宅大樓(11層+)",47.0,15.2,-0.2406,-0.1857,-0.1556],[2044,2,-2.2,-0.2167,72.9,26.1,-0.239,305539,2768768,0,"安和路二段","住宅大樓(11層+)",39.0,67.2,-0.1781,-0.1464,-0.0571],[2045,2,0.94,-0.0269,105.2,20.5,-0.649,305795,2768652,0,"基隆路二段","住宅大樓(11層+)",47.0,14.4,0.0919,0.0608,-0.1551],[2046,2,-1.67,-0.3294,83.7,20.5,-0.649,305794,2768653,0,"基隆路二段","住宅大樓(11層+)",47.0,14.8,-0.1907,-0.1364,-0.155],[2047,2,8.55,-0.039,76.3,29.4,-0.236,305426,2768636,1,"和平東路三段","住宅大樓(11層+)",26.0,69.9,0.0234,0.0544,-0.0563],[2048,2,-2.51,0.1226,101.1,26.1,-0.246,305557,2768903,0,"安和路二段１８１巷","住宅大樓(11層+)",43.0,71.9,0.1512,0.1502,-0.0588],[2049,2,1.48,0.0093,79.3,27.3,-0.21,305552,2768736,0,"安和路二段２１７巷","無電梯公寓",38.0,36.8,0.0096,-0.0567,-0.0502],[2050,2,3.73,-0.2042,79.8,29.3,-0.255,305427,2768623,0,"和平東路二段２６５巷","住宅大樓(11層+)",39.0,33.7,-0.2018,-0.1351,-0.0608],[2051,2,6.81,0.2427,135.4,29.4,-0.237,305426,2768635,0,"和平東路一段","住宅大樓(11層+)",46.0,10.0,0.2751,0.2999,-0.0566],[2052,2,5.04,-0.1565,83.6,23.9,-1.083,305681,2768528,1,"基隆路二段","住宅大樓(11層+)",42.0,31.1,0.0769,0.1245,-0.2587],[2053,2,-3.37,0.1097,93.7,25.0,-0.226,305549,2768845,0,"安和路二段","住宅大樓(11層+)",43.0,86.0,0.142,0.1126,-0.0539],[2054,2,0.76,-0.0692,100.0,20.5,-0.65,305796,2768651,0,"基隆路二段","住宅大樓(11層+)",47.0,14.4,0.0544,0.0115,-0.1552],[2055,2,0.99,0.0321,113.4,20.5,-0.652,305800,2768646,0,"基隆路二段","住宅大樓(11層+)",47.0,11.0,0.1493,0.1094,-0.1558],[2056,2,5.34,-0.0416,90.9,29.3,-0.255,305427,2768623,0,"和平東路三段","住宅大樓(11層+)",44.0,53.9,0.0177,0.1458,-0.0609],[2057,2,-2.54,-0.072,84.7,25.9,-0.254,305529,2768782,1,"安和路二段","住宅大樓(11層+)",39.0,64.9,-0.0291,-0.0089,-0.0607],[2058,2,6.12,-0.0487,99.4,23.9,-1.084,305681,2768529,0,"基隆路二段","住宅大樓(11層+)",42.0,31.1,0.1947,0.2537,-0.2589],[2059,2,8.44,-0.1011,96.1,29.3,-0.254,305427,2768624,0,"和平東路三段","住宅大樓(11層+)",42.0,21.5,-0.0525,-0.022,-0.0607],[2060,2,0.21,0.134,105.0,25.6,-0.213,305523,2768849,0,"安和路二段","住宅大樓(11層+)",43.0,60.0,0.152,0.1098,-0.0509],[2061,2,-0.67,-0.1398,95.8,25.8,-0.286,305571,2768901,0,"安和路二段１８１巷","華廈(10層以下)",47.0,32.4,-0.07,0.0323,-0.0684],[2062,2,-0.48,-0.2632,83.9,25.8,-0.282,305569,2768901,0,"安和路二段１８１巷","華廈(10層以下)",47.0,36.0,-0.1969,-0.0938,-0.0674],[2063,2,-0.57,-0.3393,88.2,20.5,-0.652,305799,2768648,0,"基隆路二段","住宅大樓(11層+)",47.0,15.2,-0.1896,-0.1216,-0.1556],[2064,2,-0.74,-0.139,79.7,20.2,-0.618,305764,2768728,1,"通化街２６７巷","華廈(10層以下)",36.0,51.2,0.0083,0.0247,-0.1477],[2065,2,11.76,-0.3338,72.1,27.3,-0.994,305619,2768519,0,"和平東路三段９８巷","華廈(10層以下)",19.0,32.9,-0.0659,-0.0582,-0.2375],[2066,2,-0.54,-0.2105,100.7,20.5,-0.651,305801,2768647,0,"基隆路二段","住宅大樓(11層+)",47.0,14.7,-0.0619,0.0063,-0.1556],[2067,2,-2.22,-0.0619,86.2,25.5,-0.222,305524,2768844,0,"安和路二段","住宅大樓(11層+)",43.0,77.7,-0.0167,-0.0365,-0.053],[2068,2,1.67,0.0702,100.5,28.2,-0.203,305511,2768678,0,"安和路二段","住宅大樓(11層+)",43.0,78.6,0.1024,0.2192,-0.0486],[2069,2,-1.64,-0.1087,87.0,26.1,-0.245,305557,2768902,0,"安和路二段１８１巷","住宅大樓(11層+)",43.0,66.6,-0.0683,-0.0506,-0.0586],[2070,2,0.48,0.0259,85.7,26.1,-0.247,305558,2768904,0,"安和路二段１８１巷","住宅大樓(11層+)",43.0,106.9,0.0726,-0.0129,-0.059],[2071,2,-0.45,-0.2715,92.4,20.5,-0.651,305800,2768648,1,"基隆路二段","住宅大樓(11層+)",47.0,25.5,-0.1321,-0.0197,-0.1556],[2072,2,1.76,-0.0028,118.3,20.5,-0.651,305799,2768648,0,"基隆路二段","住宅大樓(11層+)",47.0,10.6,0.1182,0.0873,-0.1556],[2073,2,0.05,0.0802,108.1,26.1,-0.249,305558,2768903,0,"安和路二段","住宅大樓(11層+)",40.0,40.2,0.1015,0.0804,-0.0595],[2074,2,4.64,-0.4591,63.4,22.2,-0.995,305703,2768555,0,"基隆路二段","住宅大樓(11層+)",35.0,41.9,-0.2352,-0.1662,-0.2376],[2075,2,1.51,-0.0132,115.9,20.5,-0.652,305800,2768647,0,"基隆路二段","住宅大樓(11層+)",47.0,10.5,0.1143,0.0667,-0.1557],[2076,2,4.37,-0.3905,75.8,22.2,-0.967,305703,2768560,1,"基隆路二段","住宅大樓(11層+)",35.0,17.1,-0.1814,-0.165,-0.2311],[2077,2,8.37,-0.076,91.2,28.2,-0.254,305551,2768633,0,"安和路二段","住宅大樓(11層+)",33.0,41.4,-0.0169,0.0302,-0.0606],[2078,2,1.68,0.0192,119.1,20.5,-0.651,305799,2768649,0,"基隆路二段","住宅大樓(11層+)",47.0,13.1,0.1434,0.1133,-0.1554],[2079,2,1.65,0.0068,118.9,20.5,-0.651,305800,2768648,0,"基隆路二段","住宅大樓(11層+)",47.0,10.6,0.1304,0.0926,-0.1555],[2080,2,-0.71,-0.1115,98.9,25.8,-0.286,305570,2768900,0,"安和路二段１８１巷","華廈(10層以下)",47.0,36.0,-0.0519,0.0497,-0.0683],[2081,2,1.83,-0.0186,114.9,20.5,-0.648,305796,2768653,0,"基隆路二段","住宅大樓(11層+)",47.0,14.4,0.1014,0.087,-0.1548],[2082,2,8.2,0.0204,114.4,28.5,-0.403,305536,2768588,0,"和平東路三段","住宅大樓(11層+)",44.0,14.6,0.095,0.1351,-0.0963],[2083,2,0.79,0.0311,100.7,25.9,-0.253,305527,2768782,0,"安和路二段","住宅大樓(11層+)",42.0,69.0,0.0462,0.0774,-0.0605],[2084,2,8.19,-0.108,87.7,28.2,-0.258,305552,2768632,0,"安和路二段","住宅大樓(11層+)",33.0,41.4,-0.0434,-0.0076,-0.0615],[2085,2,-0.49,-0.2316,94.6,20.5,-0.652,305800,2768647,0,"基隆路二段","住宅大樓(11層+)",47.0,28.3,-0.0894,0.027,-0.1556],[2086,2,4.54,-0.2198,80.4,29.3,-0.256,305426,2768623,0,"和平東路二段２６５巷","住宅大樓(11層+)",39.0,44.8,-0.207,-0.1256,-0.0612],[2087,2,0.64,-0.1937,78.6,25.9,-0.255,305528,2768783,0,"安和路二段","住宅大樓(11層+)",39.0,53.4,-0.1678,-0.182,-0.0608],[2088,2,1.51,0.0473,123.0,20.5,-0.651,305800,2768648,0,"基隆路二段","住宅大樓(11層+)",47.0,10.6,0.1747,0.1277,-0.1555],[2089,2,1.59,-0.0016,115.5,20.5,-0.651,305800,2768648,0,"基隆路二段","住宅大樓(11層+)",47.0,14.4,0.1259,0.0924,-0.1555],[2090,2,0.98,0.0112,108.6,26.1,-0.238,305538,2768768,0,"安和路二段","住宅大樓(11層+)",39.0,40.9,0.0216,0.0624,-0.0569],[2091,2,-0.73,-0.1176,98.2,25.8,-0.281,305569,2768902,0,"安和路二段１８１巷","華廈(10層以下)",47.0,46.6,-0.0545,0.0338,-0.0671],[2092,2,4.01,-0.2543,92.3,20.6,-0.656,305769,2768647,0,"和平東路三段","華廈(10層以下)",42.0,23.1,-0.0999,-0.0756,-0.1568],[2093,2,-1.44,-0.0218,104.0,25.9,-0.253,305528,2768782,0,"安和路二段","住宅大樓(11層+)",39.0,62.2,0.013,0.088,-0.0605],[2094,2,-0.89,-0.2282,105.1,20.5,-0.649,305795,2768652,0,"基隆路二段","住宅大樓(11層+)",47.0,14.8,-0.0873,-0.015,-0.155],[2095,2,9.33,-0.3059,71.9,29.3,-0.248,305426,2768627,1,"和平東路三段","住宅大樓(11層+)",26.0,53.5,-0.2489,-0.1994,-0.0593],[2096,2,9.04,-0.061,103.0,29.4,-0.236,305425,2768635,0,"和平東路三段","住宅大樓(11層+)",26.0,27.1,-0.0141,0.0057,-0.0565],[2097,2,0.7,-0.2199,80.1,26.1,-0.239,305541,2768768,0,"安和路二段","住宅大樓(11層+)",39.0,53.4,-0.1944,-0.1974,-0.0572],[2098,2,8.63,0.0017,101.4,28.2,-0.312,305556,2768616,0,"和平東路三段","住宅大樓(11層+)",38.0,50.0,0.0659,0.1291,-0.0746],[2099,2,-3.12,-0.3775,68.9,20.2,-0.618,305764,2768729,0,"通化街２６７巷","華廈(10層以下)",36.0,65.3,-0.2234,-0.0644,-0.1476],[2100,2,8.3,-0.0273,100.1,28.3,-0.194,305549,2768652,0,"安和路二段","住宅大樓(11層+)",33.0,42.7,0.0171,0.0773,-0.0463],[2101,2,-2.22,0.0054,99.7,25.5,-0.218,305525,2768846,0,"安和路二段","住宅大樓(11層+)",43.0,77.7,0.0522,0.0371,-0.0521],[2102,2,-1.02,-0.0353,106.8,20.2,-0.619,305764,2768727,0,"通化街２６７巷","華廈(10層以下)",36.0,26.1,0.1064,0.0296,-0.1479],[2103,2,7.99,-0.2862,83.8,27.2,-0.486,305609,2768617,0,"和平東路三段","住宅大樓(11層+)",40.0,32.0,-0.1761,-0.1748,-0.1161],[2104,2,5.44,-0.1642,96.6,23.0,-1.076,305691,2768543,0,"基隆路二段","住宅大樓(11層+)",42.0,31.1,0.0757,0.0786,-0.2571],[2105,2,-1.03,-0.0675,103.9,20.2,-0.618,305764,2768729,1,"通化街２６７巷","華廈(10層以下)",36.0,25.0,0.0737,-0.0055,-0.1476],[2106,2,0.84,-0.2566,82.8,26.1,-0.241,305543,2768769,0,"安和路二段","住宅大樓(11層+)",39.0,40.8,-0.2243,-0.2435,-0.0575],[2107,2,4.66,-0.4295,67.5,29.3,-0.255,305426,2768623,0,"和平東路三段","住宅大樓(11層+)",41.0,40.4,-0.4043,-0.3088,-0.061],[2108,2,-0.52,-0.288,88.3,25.8,-0.285,305570,2768901,0,"安和路二段１８１巷","華廈(10層以下)",47.0,36.0,-0.2177,-0.095,-0.0681],[2109,2,2.17,-0.0685,119.1,20.5,-0.651,305800,2768648,0,"基隆路二段","住宅大樓(11層+)",47.0,10.6,0.0578,0.0002,-0.1556],[2110,2,2.18,-0.034,121.1,20.5,-0.651,305801,2768648,0,"基隆路二段","住宅大樓(11層+)",47.0,14.4,0.0942,0.0458,-0.1555],[2111,2,-0.52,-0.3894,89.6,20.5,-0.648,305795,2768653,0,"基隆路二段","住宅大樓(11層+)",47.0,18.5,-0.2384,-0.1947,-0.1549],[2112,2,1.84,0.0042,126.3,20.5,-0.652,305799,2768647,0,"基隆路二段","住宅大樓(11層+)",47.0,10.5,0.1391,0.06,-0.1558],[2113,2,2.08,-0.1039,112.7,20.5,-0.648,305795,2768653,0,"基隆路二段","住宅大樓(11層+)",47.0,14.4,0.0251,-0.025,-0.1548],[2114,2,8.43,-0.068,112.0,29.3,-0.254,305426,2768624,0,"和平東路三段","住宅大樓(11層+)",42.0,12.9,-0.0222,0.0814,-0.0607],[2115,0,8.88,0.054,115.2,27.8,0.355,304584,2769570,0,"信義路三段","住宅大樓(11層+)",46.0,11.6,-0.069,-0.0048,0.0848],[2116,0,4.88,0.2503,134.0,27.6,0.785,304740,2769729,0,"信義路三段１４７巷","華廈(10層以下)",48.0,10.7,0.0338,-0.0276,0.1876],[2117,0,8.89,0.0715,103.0,26.9,0.295,304696,2769557,0,"信義路三段","住宅大樓(11層+)",42.0,38.6,-0.027,0.0618,0.0705],[2118,0,5.61,0.1025,99.4,27.4,0.763,304743,2769784,0,"信義路三段１４７巷","華廈(10層以下)",25.0,40.0,-0.0854,-0.0625,0.1823],[2119,0,7.58,0.2086,118.9,28.5,0.361,304578,2769529,0,"信義路三段１５２巷","住宅大樓(11層+)",48.0,55.5,0.1091,0.2643,0.0862],[2120,0,6.97,0.3239,124.9,28.7,0.768,304706,2769787,0,"信義路三段１４７巷","華廈(10層以下)",25.0,37.6,0.1358,0.1551,0.1834],[2121,0,11.39,-0.0013,83.6,27.6,0.352,304615,2769567,0,"信義路三段","住宅大樓(11層+)",1.0,57.4,-0.0751,-0.1193,0.084],[2122,0,3.12,-0.0547,93.0,21.5,0.21,304822,2769556,0,"信義路三段","住宅大樓(11層+)",42.0,32.1,-0.1325,-0.0517,0.0501],[2123,0,4.12,0.0832,97.5,22.7,0.61,304841,2769807,0,"復興南路一段","住宅大樓(11層+)",14.0,44.3,-0.0586,0.0673,0.1457],[2124,0,4.81,0.3724,152.7,27.5,0.786,304742,2769725,0,"信義路三段１４７巷","華廈(10層以下)",48.0,9.1,0.1546,0.0955,0.1877],[2125,0,4.64,-0.0161,100.7,23.0,0.215,304796,2769563,0,"信義路三段","住宅大樓(11層+)",36.0,22.2,-0.0956,-0.0172,0.0515],[2126,0,4.21,0.0551,95.4,22.5,0.631,304835,2769797,1,"復興南路一段","住宅大樓(11層+)",14.0,44.3,-0.095,0.0362,0.1507],[2127,0,6.6,-0.0451,108.8,23.8,0.208,304784,2769562,1,"信義路三段","住宅大樓(11層+)",36.0,12.9,-0.1153,-0.0106,0.0497],[2128,0,6.06,-0.0662,106.4,23.3,0.204,304790,2769555,1,"信義路三段","住宅大樓(11層+)",36.0,12.9,-0.1356,-0.0313,0.0486],[2129,0,7.61,-0.3284,89.4,27.8,0.357,304584,2769561,0,"信義路三段","住宅大樓(11層+)",46.0,16.7,-0.4266,-0.2554,0.0853],[2130,0,6.38,-0.0144,111.4,23.7,0.205,304784,2769560,0,"信義路三段","住宅大樓(11層+)",36.0,13.6,-0.0819,0.0177,0.049],[2131,0,10.0,-0.0059,115.6,27.8,0.355,304583,2769569,0,"信義路三段","住宅大樓(11層+)",46.0,12.4,-0.1199,-0.0263,0.0848],[2132,0,7.83,0.0244,121.7,27.8,0.355,304582,2769570,1,"信義路三段","住宅大樓(11層+)",46.0,27.6,-0.0719,0.1138,0.0848],[2133,0,7.43,-0.1279,111.1,27.8,0.356,304582,2769569,0,"信義路三段","住宅大樓(11層+)",46.0,16.2,-0.2342,-0.0684,0.0849],[2134,0,9.88,0.0558,125.6,27.8,0.355,304581,2769570,0,"信義路三段","住宅大樓(11層+)",46.0,11.8,-0.0688,0.023,0.0849],[2135,0,5.51,0.2462,144.8,27.5,0.785,304741,2769724,0,"信義路三段１４７巷","華廈(10層以下)",48.0,8.9,0.0344,-0.0143,0.1876],[2136,0,11.55,-0.1425,80.0,25.7,0.246,304720,2769531,0,"復興南路二段１２巷","華廈(10層以下)",21.0,59.0,-0.1743,-0.1792,0.0587],[2137,0,9.59,0.0075,118.2,27.8,0.355,304584,2769569,0,"信義路三段","住宅大樓(11層+)",46.0,11.6,-0.1095,-0.0349,0.0848],[2138,0,7.74,0.0434,100.7,28.7,0.767,304708,2769788,0,"信義路三段１４７巷","華廈(10層以下)",25.0,40.0,-0.1397,-0.1066,0.1832],[2139,0,1.64,-0.1341,88.5,20.9,0.206,304836,2769537,0,"復興南路二段","住宅大樓(11層+)",41.0,62.2,-0.1839,0.0007,0.0493],[2140,0,5.47,0.3328,157.7,27.5,0.785,304741,2769723,0,"信義路三段１４７巷","華廈(10層以下)",48.0,8.9,0.1219,0.0705,0.1876],[2141,0,5.76,-0.2101,87.8,27.1,0.282,304704,2769561,0,"信義路三段１３４巷","住宅大樓(11層+)",40.0,35.6,-0.3363,-0.2111,0.0674],[2142,0,9.91,0.0076,120.0,27.8,0.355,304582,2769570,0,"信義路三段","住宅大樓(11層+)",46.0,11.6,-0.1179,-0.0239,0.0849],[2143,0,9.7,0.0628,125.5,27.8,0.355,304583,2769570,0,"信義路三段","住宅大樓(11層+)",46.0,11.8,-0.057,0.0242,0.0848],[2144,0,12.31,-0.0781,84.2,27.6,0.352,304616,2769568,0,"信義路三段","住宅大樓(11層+)",1.0,57.0,-0.1517,-0.1721,0.084],[2145,0,4.47,0.0346,107.8,22.5,0.631,304835,2769796,0,"復興南路一段","住宅大樓(11層+)",14.0,26.0,-0.1093,0.0413,0.1508],[2146,0,9.66,0.1317,134.3,27.8,0.356,304581,2769569,0,"信義路三段","住宅大樓(11層+)",46.0,11.6,0.0125,0.0899,0.085],[2147,0,8.25,0.1827,133.1,28.6,0.36,304578,2769525,0,"信義路三段１５２巷","住宅大樓(11層+)",48.0,41.3,0.0825,0.2439,0.086],[2148,0,5.62,0.2992,144.9,27.6,0.785,304739,2769730,0,"信義路三段１４７巷","華廈(10層以下)",48.0,19.9,0.0932,0.0345,0.1876],[2149,0,9.77,0.1385,135.8,27.8,0.355,304584,2769568,0,"信義路三段","住宅大樓(11層+)",46.0,11.8,0.0168,0.1031,0.0848],[2150,0,5.59,0.2709,154.8,27.6,0.785,304738,2769729,0,"信義路三段１４７巷","華廈(10層以下)",48.0,10.7,0.0584,-0.0124,0.1876],[2151,0,9.78,0.2037,152.2,27.8,0.356,304583,2769568,0,"信義路三段","住宅大樓(11層+)",46.0,12.4,0.0801,0.1368,0.0849],[2152,0,4.19,0.0517,100.4,21.3,0.211,304826,2769557,0,"信義路三段","住宅大樓(11層+)",42.0,68.4,-0.0141,0.0546,0.0504],[2153,0,11.8,0.6317,194.9,27.6,0.352,304615,2769568,0,"信義路三段","住宅大樓(11層+)",1.0,36.4,0.5568,0.4829,0.084],[2154,0,13.2,0.0487,101.8,26.8,0.344,304631,2769532,0,"信義路三段１６６巷","華廈(10層以下)",1.0,55.0,0.0023,-0.0725,0.0823],[2155,0,5.47,0.383,174.6,27.5,0.785,304744,2769726,1,"信義路三段１４７巷","華廈(10層以下)",48.0,8.9,0.1701,0.1009,0.1876],[2156,0,4.61,0.0202,121.6,22.6,0.617,304838,2769803,0,"復興南路一段","住宅大樓(11層+)",14.0,10.3,-0.1169,0.0011,0.1474],[2157,0,10.57,0.1594,144.5,28.6,0.361,304577,2769526,0,"信義路三段","住宅大樓(11層+)",45.0,15.1,0.0499,0.0609,0.0862],[2158,0,9.95,0.126,142.8,27.8,0.356,304583,2769568,0,"信義路三段","住宅大樓(11層+)",46.0,11.6,0.0151,0.0364,0.085],[2159,0,9.95,0.1176,141.5,27.8,0.355,304584,2769567,1,"信義路三段","住宅大樓(11層+)",46.0,11.8,0.0068,0.029,0.0849],[2160,0,10.45,-0.0135,116.1,27.6,0.353,304602,2769570,0,"信義路三段","住宅大樓(11層+)",42.0,24.5,-0.1211,-0.1017,0.0843],[2161,0,5.28,-0.0385,118.2,22.7,0.218,304801,2769563,0,"信義路三段","住宅大樓(11層+)",36.0,12.7,-0.108,-0.0962,0.0521],[2162,0,4.61,0.1392,137.0,22.6,0.62,304837,2769802,0,"復興南路一段","住宅大樓(11層+)",14.0,10.3,0.0014,0.1182,0.1482],[2163,2,-6.87,-0.1984,81.3,16.3,-0.176,305103,2770855,0,"大安路一段","華廈(10層以下)",26.0,14.8,-0.1757,-0.1726,-0.0422],[2164,2,-5.71,0.0135,108.3,16.5,-0.173,305107,2770845,0,"大安路一段","華廈(10層以下)",26.0,15.0,0.0393,0.0597,-0.0414],[2165,1,-1.89,0.0725,115.1,20.0,-0.164,305167,2770854,1,"市民大道四段","華廈(10層以下)",11.0,21.7,0.11,0.13,-0.0392],[2166,2,-5.39,0.0303,118.9,16.5,-0.173,305107,2770844,0,"大安路一段","華廈(10層以下)",26.0,13.6,0.062,0.0421,-0.0413],[2167,1,-1.55,-0.0522,104.6,20.0,-0.164,305167,2770853,0,"市民大道四段","華廈(10層以下)",12.0,19.9,-0.0086,-0.0311,-0.0392],[2168,1,-6.98,-0.2369,77.6,18.0,-0.0,304657,2768960,0,"復興南路二段１９３巷","住宅大樓(11層+)",39.0,39.3,-0.2935,-0.1707,-0.0001],[2169,2,-3.24,0.0628,83.2,18.3,-0.546,304891,2768954,0,"復興南路二段１７１巷","住宅大樓(11層+)",44.0,105.7,0.2046,-0.0186,-0.1303],[2170,1,-5.06,0.2617,120.6,18.0,-0.066,304795,2768982,0,"復興南路二段１６０巷","住宅大樓(11層+)",50.0,69.4,0.2774,0.0622,-0.0158],[2171,2,-5.29,-0.3564,68.3,18.5,-0.601,304923,2768924,0,"和平東路二段２６５巷","住宅大樓(11層+)",39.0,33.6,-0.2624,-0.1371,-0.1436],[2172,1,-3.08,-0.1433,84.7,18.0,0.001,304658,2768958,0,"復興南路二段","住宅大樓(11層+)",40.0,37.8,-0.1633,-0.1273,0.0002],[2173,2,-1.88,-0.1204,94.8,20.1,-0.967,304872,2768764,1,"復興南路二段","住宅大樓(11層+)",41.0,21.7,0.0398,0.0493,-0.231],[2174,2,2.41,-0.0905,95.0,20.1,-0.974,304873,2768764,0,"復興南路二段","住宅大樓(11層+)",39.0,19.9,0.1077,-0.0061,-0.2328],[2175,1,-2.71,0.2768,117.9,18.0,-0.068,304796,2768981,0,"復興南路二段１６０巷","住宅大樓(11層+)",50.0,59.3,0.2739,0.119,-0.0163],[2176,1,-5.58,0.2563,118.7,18.0,-0.003,304659,2768960,0,"復興南路二段１６０巷","住宅大樓(11層+)",50.0,70.6,0.2566,0.0815,-0.0008],[2177,1,-5.1,0.1538,106.7,18.0,-0.063,304794,2768982,1,"復興南路二段１６０巷","住宅大樓(11層+)",50.0,72.1,0.1715,-0.056,-0.0151],[2178,1,-5.02,0.139,105.1,18.0,-0.066,304795,2768981,0,"復興南路二段１６０巷","住宅大樓(11層+)",50.0,72.8,0.1555,-0.0721,-0.0157],[2179,1,-6.91,0.0302,99.0,18.0,-0.067,304796,2768982,0,"復興南路二段７８巷","住宅大樓(11層+)",42.0,36.4,-0.0013,0.0418,-0.0161],[2180,2,0.11,0.3382,131.7,20.1,-0.955,304873,2768763,0,"復興南路二段１９３巷","住宅大樓(11層+)",49.0,64.9,0.5521,0.1421,-0.2281],[2181,2,-5.17,-0.2537,76.1,18.5,-0.599,304922,2768926,0,"和平東路二段２６５巷","住宅大樓(11層+)",39.0,34.3,-0.1645,-0.0284,-0.1431],[2182,2,-1.49,-0.3165,73.1,20.1,-0.982,304873,2768763,0,"復興南路二段１９３巷","住宅大樓(11層+)",39.0,39.3,-0.1498,-0.113,-0.2345],[2183,1,-5.23,0.1668,108.2,18.0,-0.068,304796,2768982,0,"復興南路二段１６０巷","住宅大樓(11層+)",50.0,70.8,0.1881,-0.0439,-0.0163],[2184,1,-5.12,0.2678,118.8,18.2,-0.063,304794,2768987,0,"復興南路二段１６０巷","住宅大樓(11層+)",50.0,72.3,0.2882,0.0597,-0.015],[2185,1,-4.91,0.2939,116.6,18.2,-0.063,304794,2768986,1,"復興南路二段１６０巷","住宅大樓(11層+)",50.0,83.4,0.3156,0.0531,-0.0149],[2186,2,-5.15,-0.2948,69.2,18.5,-0.6,304924,2768925,0,"和平東路二段２６５巷","住宅大樓(11層+)",39.0,44.8,-0.1979,-0.0979,-0.1433],[2187,2,0.26,0.0272,100.3,20.1,-0.961,304872,2768761,0,"復興南路一段","住宅大樓(11層+)",44.0,59.8,0.2422,-0.0167,-0.2296],[2188,1,-4.89,0.3081,120.5,18.0,-0.068,304796,2768981,0,"復興南路二段１６０巷","住宅大樓(11層+)",50.0,80.7,0.3265,0.0737,-0.0162],[2189,1,-7.09,-0.3236,73.9,18.0,-0.001,304658,2768960,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,30.6,-0.3823,-0.2101,-0.0003],[2190,2,-0.74,-0.1669,79.3,19.5,-0.688,304947,2768811,0,"復興南路二段１９３巷","華廈(10層以下)",37.0,35.9,-0.0325,0.0367,-0.1643],[2191,2,-1.62,0.0683,105.9,20.1,-0.953,304874,2768763,0,"復興南路二段７８巷","住宅大樓(11層+)",42.0,36.4,0.2282,0.1935,-0.2277],[2192,2,-1.49,-0.1775,84.1,20.1,-0.96,304873,2768762,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,39.0,-0.0162,0.0237,-0.2293],[2193,2,-1.63,0.2261,114.2,18.3,-0.544,304890,2768954,0,"復興南路二段１７１巷","住宅大樓(11層+)",44.0,49.8,0.3402,0.2922,-0.13],[2194,2,-0.57,-0.1559,92.7,20.1,-0.946,304870,2768763,0,"復興南路二段","住宅大樓(11層+)",41.0,34.4,0.0108,0.0584,-0.2259],[2195,2,-4.8,-0.3701,78.9,19.3,-0.746,304937,2768843,0,"復興南路二段１９３巷","住宅大樓(11層+)",39.0,39.0,-0.2243,-0.1413,-0.1783],[2196,2,-0.34,-0.2594,86.5,20.1,-0.97,304871,2768762,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,30.6,-0.0928,-0.0028,-0.2317],[2197,2,4.1,-0.2311,87.6,20.1,-0.972,304871,2768762,1,"復興南路二段","住宅大樓(11層+)",26.0,19.1,-0.016,0.1258,-0.2321],[2198,1,-8.36,0.0528,105.8,18.0,-0.001,304659,2768959,0,"復興南路二段７８巷","住宅大樓(11層+)",42.0,60.8,0.0331,-0.0095,-0.0003],[2199,2,-0.39,-0.216,88.0,20.1,-0.95,304871,2768763,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,31.1,-0.0499,0.0246,-0.227],[2200,2,-0.39,-0.3123,79.8,20.1,-0.973,304872,2768763,0,"復興南路二段","住宅大樓(11層+)",41.0,34.8,-0.1436,-0.1216,-0.2325],[2201,2,3.58,-0.2916,80.5,20.1,-0.958,304871,2768762,0,"復興南路二段","住宅大樓(11層+)",40.0,36.0,-0.0872,-0.1691,-0.2289],[2202,1,-6.14,0.068,108.2,18.0,-0.002,304657,2768961,0,"復興南路二段７８巷","住宅大樓(11層+)",42.0,40.2,0.0265,0.1305,-0.0005],[2203,2,-0.29,-0.0937,95.9,20.1,-0.975,304872,2768763,0,"復興南路二段","住宅大樓(11層+)",41.0,42.7,0.0778,0.0957,-0.233],[2204,2,-3.63,-0.2689,76.1,17.5,-0.194,304819,2768942,0,"復興南路二段","住宅大樓(11層+)",38.0,58.9,-0.2039,-0.3679,-0.0463],[2205,1,-7.93,0.1113,110.4,18.0,-0.066,304795,2768981,0,"復興南路二段７８巷","住宅大樓(11層+)",41.0,61.5,0.114,0.0563,-0.0157],[2206,2,-0.5,-0.2223,87.0,20.1,-0.973,304872,2768764,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,31.3,-0.0479,0.0037,-0.2325],[2207,1,-7.96,0.1122,113.0,18.0,-0.064,304794,2768981,0,"復興南路二段７８巷","住宅大樓(11層+)",41.0,56.7,0.1122,0.0733,-0.0154],[2208,2,3.3,-0.2135,92.4,20.1,-0.937,304873,2768762,1,"復興南路二段","住宅大樓(11層+)",42.0,13.5,-0.0182,-0.1555,-0.2238],[2209,2,-0.19,-0.2786,78.0,20.1,-0.97,304873,2768764,0,"復興南路二段１９３巷","住宅大樓(11層+)",39.0,44.9,-0.1048,-0.0605,-0.2317],[2210,2,3.02,-0.2238,91.8,20.1,-0.968,304871,2768762,0,"復興南路二段","住宅大樓(11層+)",42.0,15.0,-0.0266,-0.158,-0.2312],[2211,2,-0.67,-0.301,83.8,20.1,-0.97,304873,2768763,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,30.4,-0.1393,-0.0715,-0.2317],[2212,2,-2.61,-0.3193,79.0,19.4,-0.715,304953,2768844,0,"復興南路二段１９３巷","住宅大樓(11層+)",39.0,34.2,-0.2055,-0.0707,-0.1709],[2213,2,-0.8,-0.3294,79.0,20.1,-0.968,304871,2768762,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,31.1,-0.162,-0.0953,-0.2313],[2214,2,-0.74,-0.2996,78.5,20.1,-0.982,304873,2768763,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,39.1,-0.1257,-0.0931,-0.2346],[2215,2,-4.3,-0.2367,81.9,18.5,-0.599,304920,2768926,1,"和平東路二段２６５巷","住宅大樓(11層+)",39.0,39.1,-0.143,-0.0065,-0.1431],[2216,2,-0.67,-0.2381,87.8,20.1,-0.959,304873,2768763,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,33.7,-0.0773,-0.0141,-0.229],[2217,2,3.07,-0.3456,78.6,20.1,-0.951,304872,2768761,0,"羅斯福路三段","住宅大樓(11層+)",42.0,22.2,-0.1493,-0.2925,-0.2272],[2218,2,2.19,-0.1893,84.1,20.1,-0.932,304872,2768761,0,"復興南路二段１５１巷","華廈(10層以下)",17.0,32.7,0.0182,0.4007,-0.2226],[2219,2,-0.5,-0.234,84.1,20.1,-0.984,304872,2768762,1,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,44.8,-0.065,-0.0046,-0.235],[2220,1,-1.82,0.0175,100.8,17.6,-0.108,304808,2768960,1,"復興南路二段１６０巷","住宅大樓(11層+)",38.0,42.7,0.0381,-0.0375,-0.0259],[2221,2,2.68,-0.2198,74.8,18.6,-0.655,304897,2768896,0,"和平東路二段２６５巷","華廈(10層以下)",36.0,58.3,-0.0443,-0.1322,-0.1564],[2222,2,-4.44,-0.2948,76.7,18.5,-0.598,304921,2768927,1,"和平東路二段２６５巷","住宅大樓(11層+)",39.0,39.1,-0.1978,-0.0687,-0.1428],[2223,2,0.3,0.162,166.1,20.1,-0.966,304871,2768762,0,"復興南路二段","住宅大樓(11層+)",54.0,52.1,0.3501,0.0628,-0.2308],[2224,2,2.61,0.1949,167.2,20.1,-0.97,304872,2768762,1,"復興南路二段","住宅大樓(11層+)",54.0,39.4,0.3641,0.107,-0.2317],[2225,2,0.36,0.1652,167.5,20.1,-0.983,304872,2768762,0,"復興南路二段","住宅大樓(11層+)",54.0,51.7,0.3553,0.0284,-0.2348],[2226,2,-0.79,-0.3028,84.0,20.1,-0.974,304873,2768764,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,39.0,-0.1342,-0.0997,-0.2326],[2227,1,-5.12,0.1612,105.3,17.6,0.005,304697,2768957,0,"和平東路二段１７５巷","無電梯公寓",1.0,28.0,0.1349,0.0601,0.0011],[2228,2,-0.04,0.1288,158.9,20.1,-0.982,304872,2768763,0,"復興南路二段","住宅大樓(11層+)",54.0,51.4,0.3289,-0.0488,-0.2346],[2229,2,0.25,0.1899,171.4,20.1,-0.948,304873,2768762,0,"復興南路二段","住宅大樓(11層+)",54.0,51.0,0.3742,0.0386,-0.2263],[2230,2,0.39,0.1661,168.5,20.1,-0.965,304872,2768763,1,"復興南路二段","住宅大樓(11層+)",54.0,51.0,0.3509,0.023,-0.2306],[2231,2,0.33,0.1573,166.1,20.1,-0.948,304873,2768762,0,"復興南路二段","住宅大樓(11層+)",54.0,51.4,0.3399,0.0324,-0.2264],[2232,1,1.34,0.2469,175.5,19.2,0.078,304819,2768781,0,"復興南路二段","住宅大樓(11層+)",54.0,39.0,0.1705,0.0194,0.0187],[2233,1,1.27,0.1718,169.0,19.2,0.076,304818,2768782,0,"復興南路二段","住宅大樓(11層+)",54.0,30.8,0.0927,-0.0509,0.0182],[2234,1,-0.89,0.2164,171.9,19.2,0.075,304820,2768782,0,"復興南路二段","住宅大樓(11層+)",54.0,56.0,0.1609,-0.0435,0.0179],[2235,1,1.35,0.1822,161.2,19.2,0.079,304818,2768781,0,"復興南路二段","住宅大樓(11層+)",54.0,43.2,0.1078,-0.0479,0.0188],[2236,1,-2.21,0.1013,151.4,18.4,-0.012,304831,2768804,0,"復興南路二段","住宅大樓(11層+)",54.0,55.4,0.075,-0.1224,-0.0029],[2237,1,-8.42,0.0319,114.0,18.0,-0.069,304797,2768982,0,"復興南路二段７８巷","住宅大樓(11層+)",42.0,50.2,0.0237,-0.015,-0.0164],[2238,2,-0.63,0.2452,130.8,19.1,-0.812,304892,2768818,0,"復興南路二段１９３巷","住宅大樓(11層+)",49.0,71.5,0.4372,0.0131,-0.1941],[2239,2,0.44,0.173,169.4,20.1,-0.97,304871,2768762,0,"復興南路二段","住宅大樓(11層+)",54.0,51.7,0.3582,0.0878,-0.2317],[2240,1,-1.94,0.1605,165.9,18.4,-0.018,304831,2768805,0,"復興南路二段","住宅大樓(11層+)",54.0,51.4,0.1262,-0.0467,-0.0043],[2241,2,2.65,0.1381,155.7,20.1,-0.962,304872,2768764,0,"復興南路二段","住宅大樓(11層+)",54.0,42.7,0.3063,0.0247,-0.2297],[2242,2,-0.65,-0.0988,105.3,20.1,-0.964,304872,2768764,0,"復興南路二段","住宅大樓(11層+)",41.0,34.8,0.0593,0.0737,-0.2304],[2243,1,-2.34,0.1436,160.3,18.4,-0.009,304830,2768804,0,"復興南路二段","住宅大樓(11層+)",54.0,51.4,0.1173,-0.0835,-0.0022],[2244,1,-6.48,-0.2928,84.2,18.0,-0.002,304659,2768959,1,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,30.5,-0.3424,-0.2036,-0.0005],[2245,1,-0.43,0.2557,186.3,19.2,0.073,304818,2768783,1,"復興南路二段","住宅大樓(11層+)",54.0,51.7,0.1865,0.0181,0.0174],[2246,1,0.08,0.1756,157.6,18.4,-0.014,304832,2768803,0,"復興南路二段","住宅大樓(11層+)",54.0,44.1,0.1315,-0.0164,-0.0035],[2247,2,-2.89,0.1597,116.0,18.3,-0.573,304895,2768942,0,"復興南路二段１７１巷","住宅大樓(11層+)",44.0,79.0,0.3075,0.1525,-0.1368],[2248,2,0.3,0.154,172.0,20.1,-0.971,304873,2768763,0,"復興南路二段","住宅大樓(11層+)",54.0,43.5,0.3381,-0.0035,-0.232],[2249,2,-0.73,-0.3123,84.9,20.1,-0.975,304872,2768764,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,31.2,-0.1471,-0.1063,-0.2329],[2250,2,-0.52,-0.3193,81.8,20.1,-0.93,304871,2768763,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,39.1,-0.1654,-0.1055,-0.2221],[2251,2,2.51,0.1742,170.0,20.1,-0.946,304872,2768761,0,"復興南路二段","住宅大樓(11層+)",54.0,30.8,0.3352,0.1169,-0.2259],[2252,2,-0.74,-0.3264,85.5,20.1,-0.99,304872,2768763,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,31.0,-0.16,-0.1088,-0.2364],[2253,2,0.27,0.1603,172.8,20.1,-0.95,304871,2768764,0,"復興南路二段","住宅大樓(11層+)",54.0,43.5,0.3403,0.0219,-0.2269],[2254,2,-4.22,-0.2643,84.1,18.5,-0.6,304921,2768925,0,"和平東路二段２６５巷","住宅大樓(11層+)",39.0,39.1,-0.1742,-0.0361,-0.1433],[2255,1,-1.34,0.2007,176.4,19.2,0.078,304820,2768781,0,"復興南路二段","住宅大樓(11層+)",54.0,43.5,0.1482,-0.0687,0.0187],[2256,2,0.34,0.1763,176.1,20.1,-0.977,304872,2768764,0,"復興南路二段","住宅大樓(11層+)",54.0,43.5,0.3609,0.0275,-0.2334],[2257,2,-4.45,-0.2883,81.1,18.5,-0.601,304922,2768925,0,"和平東路二段２６５巷","住宅大樓(11層+)",39.0,39.1,-0.1907,-0.0704,-0.1435],[2258,1,1.71,0.3032,202.4,19.2,0.077,304820,2768782,0,"復興南路二段","住宅大樓(11層+)",54.0,24.7,0.2092,0.1008,0.0184],[2259,1,1.78,0.2878,194.1,19.2,0.075,304819,2768782,0,"復興南路二段","住宅大樓(11層+)",54.0,30.8,0.1959,0.0848,0.018],[2260,1,-0.4,0.2654,188.4,19.2,0.081,304820,2768781,0,"復興南路二段","住宅大樓(11層+)",54.0,51.7,0.1933,0.0241,0.0193],[2261,2,-0.5,-0.2369,88.3,20.1,-0.945,304873,2768762,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,44.8,-0.0791,-0.0339,-0.2257],[2262,1,-1.87,-0.0235,134.8,18.4,-0.018,304832,2768804,0,"復興南路二段","住宅大樓(11層+)",54.0,56.8,-0.0564,-0.2325,-0.0042],[2263,2,-0.82,-0.2731,90.0,20.1,-0.947,304873,2768762,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,26.3,-0.115,-0.0692,-0.2261],[2264,1,-2.04,-0.0595,104.5,18.0,-0.002,304659,2768959,0,"復興南路二段","住宅大樓(11層+)",27.0,24.2,-0.0624,-0.0223,-0.0005],[2265,2,1.3,-0.1431,97.2,20.1,-0.978,304874,2768765,0,"復興南路二段","住宅大樓(11層+)",40.0,61.8,0.0772,-0.1153,-0.2336],[2266,2,-0.62,-0.2372,92.0,20.1,-0.954,304872,2768764,0,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,31.1,-0.0798,-0.0272,-0.2279],[2267,2,-0.81,-0.2525,91.7,20.1,-0.967,304874,2768764,1,"復興南路二段１５１巷","住宅大樓(11層+)",39.0,31.2,-0.0897,-0.0396,-0.2309],[2268,2,4.48,-0.103,97.4,20.1,-0.922,304871,2768763,0,"復興南路二段","住宅大樓(11層+)",16.0,36.5,0.1043,0.3681,-0.2202],[2269,1,-0.41,0.2875,193.2,19.2,0.078,304820,2768781,0,"復興南路二段","住宅大樓(11層+)",54.0,51.0,0.2158,0.0481,0.0187],[2270,2,-0.24,-0.3168,85.0,20.1,-0.965,304871,2768761,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,39.3,-0.1465,-0.139,-0.2306],[2271,2,4.09,0.088,130.6,20.1,-0.952,304874,2768763,0,"復興南路二段","住宅大樓(11層+)",27.0,19.1,0.2992,0.3665,-0.2273],[2272,2,2.73,0.4182,192.5,20.1,-0.975,304873,2768763,0,"復興南路一段","住宅大樓(11層+)",55.0,13.2,0.6134,0.119,-0.2328],[2273,1,-2.53,-0.0893,109.9,18.0,-0.002,304658,2768960,0,"復興南路二段","住宅大樓(11層+)",43.0,13.1,-0.0979,0.0078,-0.0005],[2274,1,-0.11,0.3242,200.1,19.2,0.076,304820,2768782,0,"復興南路二段","住宅大樓(11層+)",54.0,54.6,0.2652,0.0266,0.0181],[2275,2,-0.45,-0.2416,89.0,20.1,-0.952,304874,2768763,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,39.1,-0.0666,-0.1072,-0.2275],[2276,1,-0.05,0.3287,200.1,19.2,0.074,304820,2768783,0,"復興南路二段","住宅大樓(11層+)",54.0,56.0,0.2696,0.0332,0.0176],[2277,2,-0.24,-0.3105,85.6,20.1,-0.948,304873,2768762,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,39.1,-0.1445,-0.1511,-0.2264],[2278,1,-2.1,0.1865,140.1,18.0,-0.064,304794,2768981,0,"復興南路二段１６０巷","住宅大樓(11層+)",50.0,30.6,0.1895,0.1305,-0.0152],[2279,2,2.66,0.3147,173.3,20.1,-0.936,304873,2768761,1,"復興南路一段","住宅大樓(11層+)",56.0,13.4,0.5009,0.0509,-0.2236],[2280,2,4.24,-0.3576,79.2,20.1,-0.966,304872,2768764,0,"復興南路二段","住宅大樓(11層+)",27.0,31.5,-0.1394,-0.088,-0.2308],[2281,1,-0.07,0.2979,195.1,19.2,0.077,304820,2768782,0,"復興南路二段","住宅大樓(11層+)",54.0,54.8,0.2377,0.0009,0.0184],[2282,2,5.25,-0.1393,82.1,36.4,-0.227,304120,2768411,0,"辛亥路二段","住宅大樓(11層+)",42.0,47.5,-0.1235,0.0029,-0.0543],[2283,1,5.65,0.017,82.5,34.4,-0.058,304128,2768608,0,"和平東路二段１８巷","華廈(10層以下)",39.0,48.2,0.0415,-0.0405,-0.0138],[2284,1,5.84,0.1098,109.1,37.2,0.003,304138,2768670,0,"新生南路三段１１巷","華廈(10層以下)",48.0,31.6,0.1185,0.115,0.0006],[2285,2,1.69,-0.3157,71.9,35.3,-0.231,304139,2768418,0,"辛亥路二段","住宅大樓(11層+)",42.0,54.8,-0.276,-0.0717,-0.0552],[2286,1,3.29,0.0569,97.4,32.8,0.073,303985,2768623,0,"新生南路三段","住宅大樓(11層+)",40.0,40.0,0.0176,0.0271,0.0175],[2287,1,6.48,-0.1006,89.6,36.7,0.036,304095,2768675,0,"和平東路二段１８巷","華廈(10層以下)",47.0,50.8,-0.09,-0.0306,0.0085],[2288,2,2.49,0.0102,98.2,32.5,-0.177,304164,2768492,0,"建國南路二段３２２巷","華廈(10層以下)",40.0,44.1,0.0816,0.1342,-0.0422],[2289,1,4.81,-0.0187,81.2,35.1,-0.004,304097,2768633,0,"和平東路二段１８巷","華廈(10層以下)",47.0,89.3,0.0209,0.0409,-0.0009],[2290,1,3.98,-0.0078,88.6,33.1,-0.132,304206,2768560,0,"建國南路二段３０８巷","住宅大樓(11層+)",38.0,42.7,0.0181,0.0105,-0.0315],[2291,2,6.32,-0.1592,85.9,36.4,-0.227,304120,2768411,0,"辛亥路二段","住宅大樓(11層+)",42.0,47.5,-0.1336,0.0173,-0.0543],[2292,2,4.86,-0.0647,86.0,32.7,-0.195,304170,2768468,0,"建國南路二段３０８巷","華廈(10層以下)",40.0,39.3,-0.0098,-0.0525,-0.0465],[2293,1,4.59,-0.0674,88.7,32.1,-0.163,304197,2768520,0,"建國南路二段３０８巷","華廈(10層以下)",38.0,41.5,-0.0214,-0.0342,-0.0388],[2294,1,5.02,0.0095,95.2,32.1,-0.153,304223,2768543,0,"建國南路二段","華廈(10層以下)",38.0,43.7,0.0522,0.0444,-0.0366],[2295,1,4.94,-0.0393,95.2,32.1,-0.154,304224,2768542,0,"建國南路二段","華廈(10層以下)",38.0,43.7,0.0035,-0.0293,-0.0369],[2296,2,4.25,0.017,101.5,31.6,-0.179,304212,2768508,0,"建國南路二段３２２巷","華廈(10層以下)",38.0,41.4,0.0652,0.0345,-0.0427],[2297,2,4.69,-0.0457,95.0,31.8,-0.201,304217,2768489,0,"建國南路二段","華廈(10層以下)",38.0,43.7,0.0037,-0.0126,-0.0481],[2298,2,5.35,-0.1129,95.0,35.8,-0.23,304136,2768412,0,"辛亥路二段","住宅大樓(11層+)",42.0,47.6,-0.0898,0.0321,-0.0549],[2299,2,4.97,-0.0656,95.5,32.0,-0.197,304207,2768486,0,"建國南路二段３２２巷","華廈(10層以下)",38.0,41.4,-0.0074,-0.0167,-0.0469],[2300,1,4.88,-0.0394,86.2,35.1,-0.003,304098,2768634,1,"和平東路二段１８巷","華廈(10層以下)",47.0,89.3,0.0006,0.0011,-0.0007],[2301,1,2.51,0.0159,100.7,32.6,0.044,304008,2768604,0,"新生南路三段２５巷","住宅大樓(11層+)",40.0,37.5,-0.0053,-0.0371,0.0104],[2302,2,3.06,-0.3179,82.5,35.3,-0.231,304139,2768418,0,"辛亥路二段","住宅大樓(11層+)",42.0,58.2,-0.2716,-0.0455,-0.0552],[2303,2,3.23,-0.3435,80.1,35.3,-0.23,304140,2768419,0,"辛亥路二段","住宅大樓(11層+)",42.0,60.6,-0.3003,-0.0646,-0.0551],[2304,0,-1.18,0.0708,102.4,17.6,0.511,304933,2769612,0,"信義路四段","住宅大樓(11層+)",41.0,48.8,-0.0726,-0.0063,0.1221],[2305,0,-5.78,0.2426,111.0,16.3,0.899,304989,2769732,0,"大安路一段２０６巷","華廈(10層以下)",40.0,47.3,0.018,0.0518,0.2148],[2306,0,-5.9,0.2579,134.7,16.5,0.899,305000,2769676,0,"信義路四段５３巷","華廈(10層以下)",45.0,11.1,0.0139,0.0502,0.2147],[2307,0,-7.41,-0.0806,109.5,16.5,0.89,304996,2769675,0,"信義路四段５３巷","華廈(10層以下)",45.0,13.8,-0.293,-0.1563,0.2126],[2308,0,-0.94,-0.0894,84.8,18.7,0.421,304898,2769614,0,"信義路四段","住宅大樓(11層+)",41.0,92.6,-0.1806,-0.0084,0.1006],[2309,0,-7.61,0.059,127.8,16.5,0.898,305001,2769677,0,"信義路四段５３巷","華廈(10層以下)",45.0,13.4,-0.163,-0.0335,0.2146],[2310,0,3.08,-0.0275,99.8,19.5,0.456,304884,2769652,0,"復興南路一段","住宅大樓(11層+)",12.0,31.9,-0.1297,-0.1082,0.1089],[2311,0,3.36,0.0496,100.3,18.3,0.301,304898,2769558,0,"信義路四段","住宅大樓(11層+)",3.0,50.3,-0.0169,0.0131,0.0719],[2312,0,2.94,0.0008,111.1,18.3,0.301,304898,2769557,0,"信義路四段","住宅大樓(11層+)",3.0,15.8,-0.0755,-0.0347,0.072],[2313,0,-5.12,0.1758,133.5,16.5,0.899,305000,2769678,0,"信義路四段５３巷","華廈(10層以下)",45.0,11.6,-0.064,-0.0108,0.2148],[2314,0,3.17,0.0562,114.1,18.3,0.301,304898,2769555,0,"信義路四段","住宅大樓(11層+)",3.0,34.1,-0.0168,0.0137,0.0719],[2315,0,3.11,0.0784,119.1,18.3,0.302,304899,2769556,0,"信義路四段","住宅大樓(11層+)",3.0,29.4,0.0039,0.0359,0.0721],[2316,0,-1.36,-0.1311,94.2,18.1,0.406,304947,2769561,0,"信義路四段","住宅大樓(11層+)",35.0,58.8,-0.2254,-0.0636,0.0969],[2317,0,2.99,0.0512,121.0,18.3,0.302,304898,2769558,0,"信義路四段","住宅大樓(11層+)",3.0,19.5,-0.0262,0.0092,0.0722],[2318,0,-4.97,0.104,103.5,16.3,0.848,304985,2769741,0,"大安路一段","住宅大樓(11層+)",2.0,58.3,-0.1111,-0.1385,0.2026],[2319,0,-5.23,0.1693,139.4,16.5,0.894,304998,2769675,0,"信義路四段５３巷","華廈(10層以下)",45.0,11.4,-0.0693,-0.023,0.2135],[2320,0,-4.63,0.0545,118.0,16.6,0.843,304998,2769658,0,"信義路四段５３巷","華廈(10層以下)",43.0,24.5,-0.1714,-0.1111,0.2013],[2321,0,-4.82,0.2496,153.8,16.5,0.898,305001,2769677,0,"信義路四段５３巷","華廈(10層以下)",45.0,11.6,0.0181,-0.0323,0.2146],[2322,0,3.05,0.2176,146.0,19.0,0.362,304888,2769605,1,"信義路四段","住宅大樓(11層+)",3.0,15.8,0.142,0.0677,0.0864],[2323,0,3.64,-0.0924,101.4,20.0,0.2,304876,2769498,1,"復興南路二段","住宅大樓(11層+)",38.0,36.6,-0.1566,-0.1483,0.0479],[2324,0,-7.45,0.3572,156.2,17.1,0.684,305027,2769804,0,"大安路一段","住宅大樓(11層+)",46.0,11.0,0.1551,0.0342,0.1634],[2325,0,1.7,0.0216,112.5,21.2,0.44,304906,2769956,0,"復興南路一段２５３巷","住宅大樓(11層+)",18.0,15.8,-0.0829,0.114,0.1051],[2326,0,3.22,-0.2563,79.3,22.5,0.468,304886,2769956,0,"復興南路一段２５３巷","住宅大樓(11層+)",18.0,31.4,-0.3614,-0.1848,0.1119],[2327,0,3.33,-0.0888,94.2,22.5,0.468,304884,2769958,1,"復興南路一段２５３巷","住宅大樓(11層+)",18.0,31.4,-0.1965,-0.013,0.1118],[2328,0,-7.45,0.2889,145.6,17.1,0.683,305027,2769805,0,"大安路一段","住宅大樓(11層+)",46.0,11.5,0.0871,-0.0332,0.1631],[2329,0,-7.76,0.3853,163.0,17.1,0.688,305027,2769804,0,"大安路一段","住宅大樓(11層+)",46.0,10.1,0.1763,0.0415,0.1643],[2330,0,-3.9,-0.1338,89.7,18.2,0.174,305028,2769889,0,"東豐街","華廈(10層以下)",16.0,22.3,-0.1707,-0.147,0.0416],[2331,0,1.13,-0.0339,103.0,22.6,0.518,304885,2769918,0,"復興南路一段","住宅大樓(11層+)",18.0,45.6,-0.1389,0.0816,0.1236],[2332,0,0.91,-0.1886,79.7,20.8,0.419,304914,2769960,0,"復興南路一段２５３巷","住宅大樓(11層+)",18.0,45.2,-0.275,-0.142,0.1001],[2333,0,-7.84,0.3616,158.6,17.1,0.683,305026,2769805,0,"大安路一段","住宅大樓(11層+)",47.0,10.7,0.1542,0.0142,0.1631],[2334,0,-7.77,0.4247,178.6,17.1,0.688,305027,2769803,0,"大安路一段","住宅大樓(11層+)",47.0,10.6,0.2123,0.0742,0.1643],[2335,0,-7.77,0.3008,155.4,17.1,0.684,305027,2769804,0,"大安路一段","住宅大樓(11層+)",47.0,13.7,0.0911,-0.044,0.1634],[2336,0,-7.47,0.4169,179.9,17.1,0.689,305027,2769803,0,"大安路一段","住宅大樓(11層+)",47.0,10.7,0.2145,0.0182,0.1645],[2337,0,3.96,-0.046,107.6,22.6,0.534,304888,2769896,0,"東豐街","住宅大樓(11層+)",18.0,30.2,-0.1681,-0.0407,0.1274],[2338,0,-2.47,-0.0715,106.5,20.8,0.415,304910,2769826,0,"建國南路一段２７９巷","住宅大樓(11層+)",41.0,26.6,-0.2122,-0.2906,0.0991],[2339,0,-7.39,0.3618,170.2,17.1,0.687,305028,2769804,0,"大安路一段","住宅大樓(11層+)",47.0,11.5,0.1581,-0.0325,0.1641],[2340,0,2.01,0.0904,114.5,21.2,0.438,304906,2769958,0,"復興南路一段２５３巷","住宅大樓(11層+)",18.0,45.1,-0.0018,0.1153,0.1046],[2341,0,-3.45,0.0525,106.0,23.7,0.657,303728,2768826,0,"和平東路一段","住宅大樓(11層+)",50.0,14.2,-0.1177,-0.2442,0.1569],[2342,0,-3.14,0.2555,132.9,23.7,0.658,303727,2768827,0,"和平東路一段","住宅大樓(11層+)",46.0,10.0,0.0821,0.0093,0.1571],[2343,2,-4.67,-0.0544,91.3,20.7,-0.328,303511,2768584,0,"泰順街４０巷","華廈(10層以下)",45.0,21.7,0.0038,-0.076,-0.0784],[2344,1,-8.98,-0.3554,71.0,20.9,-0.083,303629,2768674,1,"泰順街","華廈(10層以下)",43.0,20.9,-0.3273,-0.2706,-0.0198],[2345,1,-8.83,-0.2652,74.0,21.0,-0.093,303643,2768663,0,"泰順街","華廈(10層以下)",43.0,32.0,-0.2307,-0.1837,-0.0222],[2346,1,-3.44,0.1488,112.8,23.2,0.075,303536,2768691,0,"泰順街１６巷","華廈(10層以下)",45.0,15.8,0.1122,0.0284,0.0179],[2347,1,0.01,0.0416,94.2,22.8,0.075,303618,2768770,0,"和平東路一段","住宅大樓(11層+)",12.0,43.8,0.0534,0.054,0.0178],[2348,0,-4.44,-0.1417,84.0,22.8,0.647,303673,2768825,0,"和平東路一段","住宅大樓(11層+)",42.0,52.8,-0.269,-0.1975,0.1545],[2349,0,-4.53,0.1476,130.3,22.8,0.638,303648,2768830,1,"和平東路一段","住宅大樓(11層+)",46.0,26.5,0.0038,0.1166,0.1524],[2350,1,-5.09,-0.1471,69.4,22.9,-0.042,303592,2768714,0,"泰順街１６巷","無電梯公寓",42.0,39.8,-0.1693,-0.1282,-0.0099],[2351,2,-6.34,0.0131,97.6,21.8,-0.29,303682,2768519,0,"溫州街２２巷","華廈(10層以下)",44.0,82.0,0.0633,-0.0718,-0.0693],[2352,0,-2.73,0.1477,104.2,24.1,0.677,303761,2768706,0,"溫州街１６巷","華廈(10層以下)",36.0,41.3,0.0018,-0.0567,0.1617],[2353,2,-0.48,-0.0794,98.0,23.0,-0.353,303563,2768445,0,"泰順街５０巷","華廈(10層以下)",44.0,13.1,-0.0087,-0.062,-0.0843],[2354,0,-1.72,-0.0989,90.0,22.6,0.223,303624,2768782,0,"和平東路一段","住宅大樓(11層+)",42.0,30.7,-0.1506,-0.0975,0.0533],[2355,0,-1.43,-0.1106,87.8,22.8,0.661,303711,2768828,0,"和平東路一段","住宅大樓(11層+)",16.0,22.3,-0.2445,-0.0642,0.1579],[2356,0,-3.18,0.6116,186.0,25.2,0.651,303764,2768773,0,"和平東路一段","住宅大樓(11層+)",53.0,51.2,0.4713,0.2824,0.1555],[2357,0,-1.7,-0.0408,94.9,22.7,0.656,303712,2768821,1,"和平東路一段","住宅大樓(11層+)",16.0,24.1,-0.1812,0.0,0.1567],[2358,2,-3.53,-0.2067,80.3,20.9,-0.363,303492,2768584,1,"泰順街４０巷","華廈(10層以下)",47.0,31.1,-0.1327,-0.1694,-0.0866],[2359,1,-2.7,0.2169,130.0,23.2,0.074,303536,2768690,0,"泰順街１６巷","華廈(10層以下)",45.0,15.8,0.1855,0.1088,0.0178],[2360,1,-3.47,0.1055,111.2,22.7,0.017,303740,2768558,0,"和平東路一段２４８巷","住宅大樓(11層+)",45.0,59.3,0.1188,0.0642,0.0039],[2361,0,-1.72,-0.0576,94.0,22.7,0.654,303711,2768820,0,"和平東路一段","住宅大樓(11層+)",16.0,22.3,-0.1981,-0.0157,0.1563],[2362,2,-0.93,0.1398,124.1,22.8,-0.352,303560,2768446,1,"泰順街５０巷","華廈(10層以下)",44.0,11.3,0.2048,0.1293,-0.0841],[2363,0,-1.2,0.0521,97.2,23.2,0.652,303726,2768817,0,"和平東路一段","住宅大樓(11層+)",17.0,41.5,-0.0816,0.0987,0.1557],[2364,2,-3.66,0.0234,104.3,20.9,-0.36,303494,2768585,0,"泰順街４０巷","華廈(10層以下)",47.0,23.4,0.0955,0.0126,-0.0861],[2365,1,-1.82,0.0012,94.1,24.0,-0.034,303768,2768542,0,"和平東路一段２４８巷","華廈(10層以下)",37.0,39.0,0.0125,-0.0317,-0.0082],[2366,0,-0.97,-0.0812,91.2,23.7,0.658,303728,2768829,1,"和平東路一段","住宅大樓(11層+)",16.0,22.5,-0.2199,-0.0369,0.1572],[2367,0,-1.73,-0.0392,94.9,22.7,0.655,303710,2768820,0,"和平東路一段","住宅大樓(11層+)",16.0,24.1,-0.1784,-0.0013,0.1565],[2368,2,-6.84,0.175,102.3,20.6,-0.255,303643,2768538,0,"泰順街３３巷","華廈(10層以下)",44.0,82.3,0.2615,0.0342,-0.0608],[2369,0,-1.7,0.0279,107.4,22.8,0.662,303712,2768829,0,"和平東路一段","住宅大樓(11層+)",16.0,22.3,-0.1147,0.0484,0.158],[2370,0,-2.98,0.3558,145.7,25.2,0.651,303762,2768773,0,"和平東路一段","住宅大樓(11層+)",53.0,61.2,0.2147,0.0145,0.1554],[2371,0,-3.14,0.4199,162.0,25.2,0.65,303762,2768773,1,"和平東路一段","住宅大樓(11層+)",53.0,51.2,0.2769,0.0868,0.1554],[2372,0,-3.18,0.28,140.6,25.2,0.653,303764,2768771,0,"和平東路一段","住宅大樓(11層+)",53.0,51.3,0.1373,-0.0586,0.156],[2373,0,-3.22,0.3144,141.1,25.2,0.652,303763,2768771,0,"和平東路一段","住宅大樓(11層+)",53.0,57.2,0.1764,-0.0326,0.1558],[2374,0,-2.91,0.405,153.6,25.2,0.652,303763,2768772,0,"和平東路一段","住宅大樓(11層+)",53.0,61.1,0.2616,0.0643,0.1557],[2375,0,-3.25,0.2832,140.6,25.2,0.65,303762,2768773,0,"和平東路一段","住宅大樓(11層+)",53.0,51.2,0.143,-0.054,0.1554],[2376,0,-3.21,0.2822,140.6,25.2,0.651,303763,2768773,0,"和平東路一段","住宅大樓(11層+)",53.0,51.4,0.1411,-0.0547,0.1554],[2377,0,-3.18,0.3144,141.2,25.2,0.653,303764,2768770,0,"和平東路一段","住宅大樓(11層+)",53.0,57.5,0.1754,-0.0334,0.156],[2378,0,-3.29,0.2847,140.6,25.2,0.652,303763,2768772,0,"和平東路一段","住宅大樓(11層+)",53.0,51.3,0.145,-0.0567,0.1558],[2379,0,-3.14,0.3129,141.2,25.2,0.65,303764,2768774,0,"和平東路一段","住宅大樓(11層+)",53.0,57.5,0.1735,-0.0301,0.1554],[2380,0,-3.1,0.4189,161.9,25.2,0.652,303764,2768772,0,"和平東路一段","住宅大樓(11層+)",53.0,51.4,0.2747,0.0849,0.1557],[2381,0,-2.99,0.3698,152.4,25.2,0.652,303763,2768772,0,"和平東路一段","住宅大樓(11層+)",53.0,54.9,0.2247,0.0349,0.1558],[2382,0,-2.95,0.3971,156.7,25.2,0.651,303763,2768773,0,"和平東路一段","住宅大樓(11層+)",53.0,55.0,0.2513,0.0652,0.1555],[2383,0,-2.92,0.422,161.0,25.2,0.651,303763,2768773,0,"和平東路一段","住宅大樓(11層+)",53.0,54.9,0.2754,0.0912,0.1554],[2384,0,-3.1,0.3105,141.2,25.2,0.652,303763,2768771,0,"和平東路一段","住宅大樓(11層+)",53.0,57.3,0.1697,-0.033,0.1558],[2385,0,-3.07,0.3736,150.5,25.2,0.651,303762,2768772,0,"和平東路一段","住宅大樓(11層+)",53.0,57.4,0.2322,0.0332,0.1556],[2386,2,-3.09,-0.0553,114.3,23.0,-0.351,303562,2768444,0,"泰順街５０巷","華廈(10層以下)",44.0,17.5,0.0218,-0.0546,-0.0838],[2387,0,-1.52,-0.1497,84.5,22.8,0.662,303712,2768829,0,"和平東路一段","住宅大樓(11層+)",16.0,36.7,-0.2882,-0.1337,0.1581],[2388,0,-1.77,0.0992,121.5,22.7,0.201,303619,2768783,1,"和平東路一段","住宅大樓(11層+)",36.0,20.1,0.047,0.0725,0.048],[2389,0,-3.51,0.0296,101.3,23.3,0.547,303745,2768671,0,"溫州街１６巷","華廈(10層以下)",37.0,37.5,-0.0985,-0.15,0.1308],[2390,2,-4.71,0.0595,94.6,21.7,-0.376,303632,2768490,0,"溫州街２２巷","無電梯公寓",37.0,33.3,0.1045,0.0967,-0.0898],[2391,2,-3.88,0.1884,139.6,20.8,-0.311,303509,2768590,0,"泰順街４０巷","華廈(10層以下)",45.0,10.2,0.2389,0.1209,-0.0744],[2392,1,-2.1,-0.0957,87.7,22.1,0.122,303637,2768766,0,"泰順街","住宅大樓(11層+)",35.0,49.3,-0.1171,-0.0877,0.0291],[2393,2,-7.44,0.0087,99.2,20.0,-0.181,303567,2768588,0,"泰順街４０巷","華廈(10層以下)",48.0,71.0,0.0652,0.03,-0.0433],[2394,1,-2.75,0.1037,122.7,23.2,0.08,303535,2768692,0,"泰順街１６巷","華廈(10層以下)",45.0,14.7,0.0696,-0.0165,0.0192],[2395,1,-0.91,0.2029,122.8,22.7,0.018,303739,2768559,0,"和平東路一段２４８巷","住宅大樓(11層+)",45.0,54.0,0.2102,0.1266,0.0042],[2396,1,-0.25,0.021,108.9,24.1,0.066,303541,2768763,1,"和平東路一段１８８巷","華廈(10層以下)",49.0,58.8,0.0542,0.0974,0.0158],[2397,0,-0.8,-0.0872,90.9,23.2,0.651,303726,2768816,0,"和平東路一段","住宅大樓(11層+)",17.0,41.5,-0.2154,-0.0922,0.1555],[2398,0,-2.07,0.2812,157.4,23.7,0.657,303728,2768826,0,"和平東路一段","住宅大樓(11層+)",46.0,9.8,0.1202,-0.0063,0.1569],[2399,0,-1.43,0.1561,132.5,22.7,0.655,303712,2768820,0,"和平東路一段","住宅大樓(11層+)",16.0,9.5,0.0163,0.146,0.1565],[2400,0,-1.53,0.0916,122.8,22.7,0.656,303711,2768821,1,"和平東路一段","住宅大樓(11層+)",16.0,11.1,-0.0452,0.0754,0.1566],[2401,0,0.03,-0.0335,102.7,24.4,0.645,303743,2768818,0,"和平東路一段","住宅大樓(11層+)",16.0,21.9,-0.1615,-0.002,0.154],[2402,2,-3.6,0.1087,128.0,20.7,-0.34,303508,2768582,0,"泰順街４０巷","華廈(10層以下)",45.0,15.2,0.1783,0.0397,-0.0812],[2403,1,-4.04,-0.0232,88.2,22.9,0.088,303523,2768675,0,"泰順街２６巷","無電梯公寓",42.0,33.6,-0.0821,-0.1355,0.0211],[2404,1,-2.5,0.2994,155.1,23.1,0.071,303537,2768690,0,"泰順街１６巷","華廈(10層以下)",45.0,10.1,0.2745,0.117,0.0169],[2405,0,-2.14,0.3107,161.5,23.7,0.657,303726,2768826,0,"和平東路一段","住宅大樓(11層+)",46.0,10.0,0.1515,0.0198,0.157],[2406,2,18.64,-0.3741,54.1,47.8,-1.109,305907,2767924,0,"臥龍街","住宅大樓(11層+)",48.0,86.6,-0.126,-0.1231,-0.2649],[2407,2,-11.01,-0.2546,70.3,12.7,-1.257,305973,2768230,1,"安居街８巷","華廈(10層以下)",37.0,35.7,0.0299,0.0783,-0.3002],[2408,2,-3.12,-0.3025,60.9,20.2,-1.219,306230,2768032,0,"和平東路三段３４６巷","無電梯公寓",24.0,26.6,-0.0626,0.0284,-0.2912],[2409,2,-4.75,-0.2302,77.5,19.2,-0.751,305963,2768111,0,"樂業街１５９巷","華廈(10層以下)",34.0,31.2,-0.0493,0.0213,-0.1795],[2410,2,19.62,-0.158,72.1,47.8,-1.108,305907,2767924,0,"臥龍街","住宅大樓(11層+)",48.0,84.6,0.1011,0.1134,-0.2648],[2411,2,-1.82,-0.2594,75.5,22.5,-0.755,305926,2768084,0,"樂業街１５９巷","華廈(10層以下)",34.0,32.5,-0.0839,-0.0175,-0.1804],[2412,2,-3.92,-0.2178,78.6,20.4,-0.755,305944,2768101,0,"樂業街１５９巷","華廈(10層以下)",34.0,32.5,-0.0409,0.0216,-0.1803],[2413,2,-11.41,-0.386,70.2,12.7,-1.193,306193,2768108,0,"富陽街","住宅大樓(11層+)",41.0,40.1,-0.1449,-0.0746,-0.285],[2414,2,19.64,-0.0076,89.6,47.8,-1.107,305908,2767924,0,"臥龍街","住宅大樓(11層+)",48.0,86.6,0.2367,0.2515,-0.2645],[2415,2,-4.55,-0.3473,70.9,19.2,-0.819,306038,2768091,0,"樂業街１６９巷","華廈(10層以下)",36.0,40.2,-0.1537,-0.0879,-0.1955],[2416,2,0.17,-0.1787,86.3,24.5,-0.772,305917,2768070,0,"樂業街１５９巷","華廈(10層以下)",34.0,32.5,-0.0025,0.061,-0.1844],[2417,2,-12.12,-0.3082,82.9,11.2,-1.251,306016,2768219,0,"安居街","華廈(10層以下)",33.0,16.5,-0.0117,0.0174,-0.2989],[2418,2,-3.82,-0.2665,87.8,17.2,-1.205,306240,2768058,0,"和平東路三段３４６巷","華廈(10層以下)",36.0,18.9,0.0113,0.0189,-0.2878],[2419,2,8.8,-0.4966,62.3,28.5,-1.056,306264,2767974,0,"和平東路三段３４６巷","華廈(10層以下)",38.0,47.4,-0.2543,-0.1259,-0.2522],[2420,2,-9.6,-0.5123,63.0,12.9,-1.236,305960,2768216,0,"安居街８巷","華廈(10層以下)",37.0,35.9,-0.224,-0.1382,-0.2951],[2421,2,1.5,0.0212,90.6,28.5,-0.206,305343,2768779,1,"敦化南路二段","住宅大樓(11層+)",19.0,44.6,0.0495,-0.014,-0.0492],[2422,2,3.72,-0.0564,91.5,29.3,-0.188,305420,2768684,0,"敦化南路二段","住宅大樓(11層+)",22.0,30.2,-0.0511,-0.0496,-0.0448],[2423,1,2.11,0.2092,121.8,30.3,0.132,305342,2768943,0,"敦化南路二段","住宅大樓(11層+)",40.0,43.6,0.1351,0.0791,0.0315],[2424,2,2.81,0.0262,101.0,30.1,-0.21,305327,2768703,0,"敦化南路二段１４６巷","住宅大樓(11層+)",39.0,34.7,0.0242,0.1156,-0.0502],[2425,2,3.13,-0.0889,87.4,30.3,-0.229,305339,2768685,0,"敦化南路二段","住宅大樓(11層+)",39.0,40.9,-0.084,0.0219,-0.0548],[2426,2,0.98,-0.2538,77.7,28.0,-0.479,305266,2768835,0,"四維路１９８巷","住宅大樓(11層+)",39.0,30.6,-0.1882,-0.1224,-0.1144],[2427,2,-0.49,-0.2275,76.1,25.2,-0.725,305158,2768915,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.1,-0.1003,-0.0759,-0.1733],[2428,1,4.16,0.0653,90.5,28.7,-0.03,305238,2769004,1,"四維路１７０巷","華廈(10層以下)",39.0,49.9,0.0624,0.016,-0.0072],[2429,2,3.52,0.1106,115.1,29.4,-0.194,305416,2768682,0,"敦化南路二段","住宅大樓(11層+)",22.0,14.8,0.1158,0.0937,-0.0463],[2430,2,2.56,-0.2265,77.5,30.1,-0.21,305327,2768704,0,"敦化南路二段１４６巷","住宅大樓(11層+)",39.0,34.7,-0.2221,-0.1469,-0.0502],[2431,2,3.89,-0.2035,81.1,30.3,-0.263,305309,2768683,0,"敦化南路二段１５４巷","住宅大樓(11層+)",39.0,41.7,-0.1684,-0.0862,-0.0627],[2432,2,2.39,0.0406,95.2,28.3,-0.212,305336,2768782,1,"敦化南路二段","住宅大樓(11層+)",19.0,51.1,0.0855,0.0295,-0.0507],[2433,2,0.83,-0.1464,88.1,25.4,-0.672,305162,2768898,1,"和平東路三段１巷","住宅大樓(11層+)",39.0,30.6,-0.0209,0.0273,-0.1605],[2434,2,3.67,-0.2042,84.8,30.1,-0.211,305326,2768704,0,"敦化南路二段１４６巷","住宅大樓(11層+)",39.0,34.7,-0.1908,-0.1007,-0.0504],[2435,1,1.5,0.1346,127.2,30.3,0.131,305341,2768953,1,"敦化南路二段","住宅大樓(11層+)",40.0,56.7,0.0738,0.1187,0.0314],[2436,0,3.73,0.2009,126.2,30.0,0.15,305344,2768971,1,"敦化南路二段","住宅大樓(11層+)",40.0,55.2,0.1173,0.1029,0.0358],[2437,0,2.73,0.0901,109.1,29.8,0.158,305341,2768991,0,"敦化南路二段","住宅大樓(11層+)",40.0,55.0,0.024,-0.0322,0.0377],[2438,2,4.77,-0.0099,97.6,29.2,-0.184,305420,2768687,0,"敦化南路二段","住宅大樓(11層+)",22.0,40.8,0.0083,0.0274,-0.0439],[2439,2,-0.07,0.2724,128.6,27.5,-0.534,305197,2768921,0,"四維路１９２巷","住宅大樓(11層+)",48.0,56.6,0.3828,0.2507,-0.1275],[2440,2,0.0,0.1558,114.8,27.5,-0.533,305197,2768920,1,"四維路１９２巷","住宅大樓(11層+)",48.0,56.6,0.2642,0.1366,-0.1272],[2441,0,3.41,0.1903,123.6,29.8,0.142,305337,2768982,0,"敦化南路二段","住宅大樓(11層+)",40.0,55.4,0.1134,0.0927,0.034],[2442,2,5.08,-0.0707,88.6,29.2,-0.186,305419,2768686,0,"敦化南路二段","住宅大樓(11層+)",22.0,50.8,-0.0537,-0.0149,-0.0445],[2443,0,3.29,0.1943,124.2,29.8,0.158,305342,2768995,0,"敦化南路二段","住宅大樓(11層+)",40.0,55.2,0.113,0.0962,0.0378],[2444,2,4.93,0.14,119.1,29.4,-0.194,305416,2768682,0,"敦化南路二段","住宅大樓(11層+)",22.0,30.2,0.1557,0.1694,-0.0463],[2445,2,3.41,-0.1329,90.0,30.1,-0.211,305327,2768703,0,"敦化南路二段１４６巷","住宅大樓(11層+)",39.0,34.7,-0.113,-0.0391,-0.0503],[2446,2,5.43,0.0,94.3,30.1,-0.213,305388,2768676,0,"敦化南路二段","住宅大樓(11層+)",22.0,50.4,0.0292,0.0528,-0.0509],[2447,2,4.86,-0.0391,90.6,29.2,-0.183,305418,2768687,0,"敦化南路二段","住宅大樓(11層+)",22.0,50.8,-0.0172,0.0063,-0.0438],[2448,2,1.76,-0.2568,82.8,26.6,-0.61,305195,2768836,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.0,-0.1536,0.0096,-0.1457],[2449,2,0.54,-0.5206,60.9,24.9,-0.818,305153,2768934,1,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.2,-0.3651,-0.3081,-0.1953],[2450,0,2.89,0.0712,113.7,30.2,0.136,305341,2768956,0,"敦化南路二段","住宅大樓(11層+)",40.0,40.9,0.009,-0.0352,0.0325],[2451,2,3.21,-0.1683,84.9,30.2,-0.229,305328,2768690,0,"敦化南路二段","住宅大樓(11層+)",39.0,40.9,-0.145,-0.0679,-0.0547],[2452,2,2.09,0.0613,97.6,28.5,-0.206,305342,2768776,0,"敦化南路二段","住宅大樓(11層+)",19.0,51.1,0.1027,0.0358,-0.0492],[2453,1,-1.57,-0.1259,85.5,26.8,-0.17,305529,2768905,0,"安和路二段１８１巷","住宅大樓(11層+)",43.0,66.5,-0.1037,-0.1062,-0.0406],[2454,1,0.87,0.2795,119.3,27.8,0.094,305461,2768963,0,"安和路二段","住宅大樓(11層+)",42.0,53.1,0.2222,0.2039,0.0225],[2455,1,4.56,-0.0984,80.0,29.6,-0.101,305286,2768912,0,"四維路１８６巷","華廈(10層以下)",1.0,66.5,-0.0246,0.0271,-0.0242],[2456,2,1.52,-0.2379,82.0,26.6,-0.61,305194,2768838,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,35.1,-0.137,-0.0346,-0.1456],[2457,2,3.46,-0.0971,92.2,30.2,-0.228,305327,2768691,0,"敦化南路二段","住宅大樓(11層+)",39.0,40.9,-0.0806,0.0119,-0.0544],[2458,2,0.25,-0.1698,81.0,28.5,-0.207,305341,2768776,1,"敦化南路二段","住宅大樓(11層+)",19.0,64.4,-0.1204,-0.0986,-0.0494],[2459,2,3.88,-0.1076,92.0,30.3,-0.23,305340,2768685,0,"敦化南路二段１５４巷","住宅大樓(11層+)",39.0,41.7,-0.0973,0.0173,-0.0549],[2460,2,4.33,-0.0185,97.1,29.2,-0.184,305420,2768687,0,"敦化南路二段","住宅大樓(11層+)",22.0,40.9,-0.0023,0.0049,-0.0438],[2461,2,2.1,0.0543,97.0,28.5,-0.199,305348,2768778,0,"敦化南路二段","住宅大樓(11層+)",19.0,51.1,0.0935,0.0282,-0.0476],[2462,0,3.14,0.0318,118.4,30.0,0.149,305343,2768972,1,"敦化南路二段","住宅大樓(11層+)",40.0,43.8,-0.0588,-0.0373,0.0357],[2463,2,5.82,-0.0767,95.0,28.8,-0.416,305279,2768875,1,"四維路１９２巷","華廈(10層以下)",1.0,25.9,0.0422,0.153,-0.0995],[2464,2,3.4,-0.5087,66.7,28.8,-0.414,305280,2768875,0,"四維路１９２巷","華廈(10層以下)",1.0,27.1,-0.3747,-0.2108,-0.0989],[2465,2,0.83,-0.2447,84.5,25.9,-0.644,305170,2768890,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.4,-0.1315,-0.0786,-0.1538],[2466,1,3.34,0.0333,119.9,30.3,0.129,305340,2768953,0,"敦化南路二段","住宅大樓(11層+)",40.0,40.9,-0.0516,-0.032,0.0309],[2467,0,3.18,0.0746,117.8,29.8,0.152,305339,2768987,0,"敦化南路二段","住宅大樓(11層+)",40.0,55.2,-0.0152,-0.0025,0.0362],[2468,1,0.74,0.1037,106.4,27.8,0.08,305464,2768955,0,"安和路二段","住宅大樓(11層+)",42.0,49.4,0.0513,0.0498,0.019],[2469,2,2.43,-0.0173,96.5,28.5,-0.199,305347,2768777,0,"敦化南路二段","住宅大樓(11層+)",19.0,51.1,0.0116,-0.0178,-0.0476],[2470,2,3.44,-0.2044,86.8,30.3,-0.25,305321,2768682,0,"敦化南路二段","住宅大樓(11層+)",39.0,40.3,-0.1807,-0.0881,-0.0598],[2471,2,2.06,-0.0394,94.4,28.1,-0.216,305337,2768791,0,"敦化南路二段","住宅大樓(11層+)",19.0,51.1,-0.0061,-0.0375,-0.0517],[2472,2,7.29,-0.2009,94.1,26.6,-0.61,305195,2768838,0,"和平東路三段","華廈(10層以下)",42.0,24.6,-0.0464,0.0678,-0.1457],[2473,2,1.56,0.1127,122.1,28.1,-0.216,305336,2768790,0,"敦化南路二段","住宅大樓(11層+)",20.0,25.7,0.1418,0.1052,-0.0517],[2474,2,2.56,0.2268,121.5,29.6,-0.177,305341,2768736,0,"敦化南路二段","住宅大樓(11層+)",42.0,47.9,0.239,0.2826,-0.0422],[2475,2,3.91,-0.1178,96.4,30.3,-0.232,305339,2768684,0,"敦化南路二段","住宅大樓(11層+)",39.0,40.9,-0.1103,0.0151,-0.0553],[2476,2,1.06,-0.0697,100.9,28.1,-0.218,305335,2768792,0,"敦化南路二段","住宅大樓(11層+)",39.0,40.3,-0.0576,0.0128,-0.0521],[2477,1,3.03,-0.0102,88.2,27.4,-0.035,305514,2768956,0,"安和路二段１８１巷","華廈(10層以下)",42.0,62.6,-0.0067,0.0014,-0.0084],[2478,2,0.82,-0.162,92.4,25.8,-0.719,305171,2768932,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.2,-0.0353,-0.0044,-0.1716],[2479,0,0.67,0.0472,112.8,30.0,0.148,305342,2768971,0,"敦化南路二段","住宅大樓(11層+)",40.0,73.7,-0.0092,0.0059,0.0353],[2480,2,2.27,-0.0277,103.4,28.5,-0.207,305340,2768777,0,"敦化南路二段","住宅大樓(11層+)",20.0,33.9,-0.0046,-0.0341,-0.0495],[2481,2,3.55,-0.0613,100.6,30.3,-0.25,305323,2768681,0,"敦化南路二段","住宅大樓(11層+)",39.0,40.3,-0.0405,0.0605,-0.0597],[2482,2,2.02,0.0611,115.4,28.5,-0.2,305347,2768779,0,"敦化南路二段","住宅大樓(11層+)",20.0,27.4,0.0847,0.0409,-0.0479],[2483,2,1.53,-0.236,92.6,30.3,-0.26,305309,2768683,0,"敦化南路二段１５４巷","住宅大樓(11層+)",39.0,41.7,-0.1857,0.027,-0.062],[2484,2,2.6,0.0445,112.1,28.5,-0.204,305344,2768779,0,"敦化南路二段","住宅大樓(11層+)",20.0,35.7,0.0767,0.0828,-0.0488],[2485,1,0.94,-0.1219,84.4,27.4,-0.039,305515,2768955,0,"安和路二段１８１巷","華廈(10層以下)",42.0,69.7,-0.0892,-0.0001,-0.0092],[2486,2,4.55,0.0309,122.4,29.4,-0.195,305417,2768680,0,"敦化南路二段","住宅大樓(11層+)",22.0,14.8,0.0496,0.0993,-0.0466],[2487,2,2.37,0.0336,102.5,28.3,-0.212,305335,2768780,0,"敦化南路二段","住宅大樓(11層+)",20.0,51.1,0.0794,0.0751,-0.0507],[2488,0,0.81,0.0628,116.7,29.8,0.158,305342,2768989,0,"敦化南路二段","住宅大樓(11層+)",40.0,73.4,0.0121,0.0547,0.0379],[2489,2,4.56,-0.0886,95.0,29.8,-0.226,305413,2768657,1,"敦化南路二段","住宅大樓(11層+)",40.0,37.4,-0.0638,0.0105,-0.0541],[2490,2,1.82,-0.2537,88.4,28.4,-0.409,305285,2768850,0,"四維路１９８巷","住宅大樓(11層+)",39.0,30.5,-0.1842,-0.1071,-0.0977],[2491,2,1.37,-0.059,106.1,28.1,-0.216,305336,2768789,0,"敦化南路二段","住宅大樓(11層+)",39.0,35.4,-0.0405,0.0677,-0.0516],[2492,1,1.17,-0.002,99.1,26.8,-0.172,305529,2768904,0,"安和路二段１８１巷","住宅大樓(11層+)",43.0,58.5,0.0085,-0.007,-0.041],[2493,2,6.07,-0.2878,91.7,30.1,-0.21,305326,2768704,0,"敦化南路二段１４６巷","住宅大樓(11層+)",39.0,34.7,-0.1982,-0.0133,-0.0501],[2494,2,1.43,-0.0612,95.2,27.0,-0.541,305251,2770055,0,"仁愛路四段","住宅大樓(11層+)",15.0,12.6,0.0294,-0.1686,-0.1293],[2495,2,1.21,0.3852,138.9,26.6,-0.544,305241,2770055,1,"仁愛路四段","住宅大樓(11層+)",1.0,17.1,0.4996,-0.0339,-0.1298],[2496,2,7.36,0.0216,89.4,28.6,-0.344,305276,2769981,0,"四維路１４巷","華廈(10層以下)",37.0,46.0,0.1306,0.1626,-0.0823],[2497,1,-3.84,0.0733,99.8,19.5,-0.139,305083,2769949,0,"大安路一段","華廈(10層以下)",3.0,23.0,0.1217,0.0534,-0.0333],[2498,2,1.53,0.3792,140.1,26.6,-0.544,305241,2770055,0,"仁愛路四段","住宅大樓(11層+)",1.0,17.1,0.4853,-0.0271,-0.1299],[2499,2,2.36,0.0834,109.8,27.3,-0.614,305233,2770125,0,"仁愛路四段","住宅大樓(11層+)",15.0,12.6,0.1911,0.0314,-0.1466],[2500,2,1.95,0.0422,105.6,27.5,-0.535,305262,2770054,0,"仁愛路四段","住宅大樓(11層+)",15.0,12.6,0.1308,-0.0651,-0.1278],[2501,2,3.96,0.3226,124.9,27.3,-0.613,305234,2770125,0,"仁愛路四段","住宅大樓(11層+)",14.0,48.5,0.4524,0.0869,-0.1465],[2502,2,3.54,-0.0413,104.0,27.3,-0.612,305233,2770123,0,"仁愛路四段","住宅大樓(11層+)",15.0,12.6,0.073,-0.0641,-0.1461],[2503,2,9.74,-0.0423,91.5,29.4,-0.379,305303,2769994,1,"四維路６巷","華廈(10層以下)",35.0,41.5,0.0812,0.1362,-0.0905],[2504,2,0.86,0.0788,97.0,27.3,-0.614,305233,2770126,0,"仁愛路四段","住宅大樓(11層+)",35.0,77.9,0.2176,0.0855,-0.1468],[2505,0,-8.96,0.1333,108.0,16.9,0.171,304925,2770174,0,"忠孝東路四段２６巷","住宅大樓(11層+)",47.0,68.1,0.07,0.07,0.0409],[2506,2,0.01,-0.0044,89.9,24.5,-0.405,305164,2770017,0,"大安路一段１５７巷","華廈(10層以下)",35.0,45.3,0.1049,0.0373,-0.0967],[2507,2,8.18,-0.0048,102.3,28.3,-0.383,305272,2769997,0,"四維路６巷","華廈(10層以下)",35.0,24.1,0.117,0.2495,-0.0916],[2508,1,4.73,0.3361,112.1,26.3,0.061,305193,2769865,1,"東豐街","華廈(10層以下)",3.0,72.3,0.3557,0.1843,0.0146],[2509,2,2.53,0.3547,145.8,26.6,-0.545,305242,2770056,0,"仁愛路四段","住宅大樓(11層+)",1.0,16.5,0.4724,-0.0189,-0.1301],[2510,2,1.5,0.1625,102.4,24.6,-0.191,305162,2769960,0,"大安路一段１６９巷","華廈(10層以下)",13.0,52.9,0.2374,0.0906,-0.0457],[2511,2,2.52,0.4397,147.9,26.6,-0.543,305241,2770055,0,"仁愛路四段","住宅大樓(11層+)",1.0,31.0,0.5658,-0.0093,-0.1297],[2512,2,2.6,0.3503,141.5,26.6,-0.543,305241,2770055,0,"仁愛路四段","住宅大樓(11層+)",1.0,22.4,0.4693,-0.0518,-0.1296],[2513,2,2.32,0.3059,137.2,26.6,-0.541,305242,2770054,0,"仁愛路四段","住宅大樓(11層+)",1.0,17.1,0.4285,-0.0802,-0.1292],[2514,2,-4.07,0.2269,113.1,19.2,-0.251,305083,2770139,0,"仁愛路四段","住宅大樓(11層+)",12.0,48.6,0.2728,0.052,-0.0599],[2515,2,3.9,0.026,110.0,28.6,-0.465,305281,2770026,0,"仁愛路四段","住宅大樓(11層+)",15.0,13.6,0.1094,-0.066,-0.111],[2516,2,2.25,0.3849,148.0,26.6,-0.545,305242,2770056,0,"仁愛路四段","住宅大樓(11層+)",1.0,17.1,0.5102,-0.0029,-0.1301],[2517,2,2.51,0.3645,141.8,26.6,-0.543,305240,2770055,1,"仁愛路四段","住宅大樓(11層+)",1.0,24.1,0.4869,-0.0503,-0.1298],[2518,2,-4.66,0.1879,112.6,19.2,-0.249,305080,2770134,0,"仁愛路四段","住宅大樓(11層+)",12.0,41.5,0.2298,0.0189,-0.0595],[2519,2,2.16,0.4078,154.9,26.6,-0.543,305241,2770055,0,"仁愛路四段","住宅大樓(11層+)",1.0,16.5,0.5213,0.0197,-0.1297],[2520,2,4.3,0.0715,104.6,28.8,-0.507,305284,2770045,0,"仁愛路四段","住宅大樓(11層+)",15.0,38.0,0.1665,-0.1475,-0.121],[2521,1,1.73,0.1284,100.0,25.1,-0.153,305177,2769953,0,"大安路一段１６９巷","華廈(10層以下)",13.0,52.9,0.1876,0.0247,-0.0365],[2522,2,2.01,0.4174,155.4,26.6,-0.544,305241,2770055,0,"仁愛路四段","住宅大樓(11層+)",1.0,16.5,0.5349,0.0239,-0.13],[2523,2,9.52,-0.141,84.1,29.4,-0.378,305305,2769994,0,"四維路６巷","華廈(10層以下)",35.0,41.4,-0.0254,0.0263,-0.0902],[2524,2,0.23,0.1718,115.8,27.3,-0.613,305233,2770124,0,"仁愛路四段","住宅大樓(11層+)",35.0,59.8,0.302,0.2482,-0.1464],[2525,2,2.2,0.468,164.3,26.6,-0.541,305243,2770054,0,"仁愛路四段","住宅大樓(11層+)",1.0,17.1,0.5803,0.0782,-0.1293],[2526,2,-5.16,0.2754,120.0,18.7,-0.189,305053,2770124,0,"仁愛路四段","住宅大樓(11層+)",17.0,49.6,0.2973,0.1181,-0.0451],[2527,1,1.7,-0.0213,86.0,25.1,-0.153,305176,2769953,0,"大安路一段１６９巷","華廈(10層以下)",13.0,52.9,0.039,-0.1255,-0.0366],[2528,2,3.18,0.021,111.1,27.3,-0.614,305234,2770126,0,"仁愛路四段","住宅大樓(11層+)",15.0,13.5,0.1323,-0.0113,-0.1468],[2529,1,2.36,0.1491,106.6,25.6,-0.11,305191,2769947,0,"大安路一段１６９巷","華廈(10層以下)",13.0,56.3,0.1928,0.025,-0.0263],[2530,2,1.27,0.034,96.1,24.6,-0.194,305163,2769961,0,"大安路一段１６９巷","華廈(10層以下)",13.0,52.9,0.1,-0.0475,-0.0462],[2531,2,2.64,-0.0177,110.1,27.5,-0.534,305262,2770054,0,"仁愛路四段","住宅大樓(11層+)",15.0,17.0,0.0778,-0.1271,-0.1276],[2532,2,2.04,0.3573,155.0,26.6,-0.545,305241,2770056,1,"仁愛路四段","住宅大樓(11層+)",1.0,15.4,0.4718,-0.0259,-0.1302],[2533,2,1.98,0.4419,166.9,26.6,-0.547,305241,2770057,0,"仁愛路四段","住宅大樓(11層+)",1.0,17.1,0.5592,0.0486,-0.1307],[2534,2,2.25,0.4425,163.3,26.6,-0.544,305240,2770055,0,"仁愛路四段","住宅大樓(11層+)",1.0,24.1,0.5564,0.022,-0.13],[2535,2,3.28,-0.0014,115.1,27.3,-0.613,305232,2770125,0,"仁愛路四段","住宅大樓(11層+)",15.0,13.0,0.1046,-0.0237,-0.1463],[2536,2,-2.29,0.1946,111.1,20.7,-0.305,305113,2770146,0,"大安路一段","住宅大樓(11層+)",2.0,58.3,0.2533,-0.0727,-0.0728],[2537,2,3.17,-0.0442,108.5,27.3,-0.613,305233,2770125,0,"仁愛路四段","住宅大樓(11層+)",15.0,15.4,0.0663,-0.0838,-0.1464],[2538,2,-4.93,0.2143,135.2,19.2,-0.252,305084,2770140,0,"仁愛路四段","住宅大樓(11層+)",12.0,17.0,0.2485,0.1165,-0.0602],[2539,2,4.24,0.0452,115.1,29.1,-0.446,305294,2770019,1,"仁愛路四段","住宅大樓(11層+)",15.0,21.9,0.1183,-0.0995,-0.1064],[2540,2,3.14,-0.0778,105.8,27.3,-0.614,305232,2770126,0,"仁愛路四段","住宅大樓(11層+)",15.0,13.3,0.0323,-0.1045,-0.1466],[2541,2,2.19,0.5877,190.0,26.6,-0.542,305242,2770055,0,"仁愛路四段","住宅大樓(11層+)",1.0,22.4,0.7017,0.1743,-0.1296],[2542,2,2.09,0.5138,180.2,26.6,-0.547,305240,2770057,0,"仁愛路四段","住宅大樓(11層+)",1.0,17.1,0.6284,0.1245,-0.1307],[2543,2,-4.12,0.0749,109.0,19.6,-0.265,305087,2770133,1,"仁愛路四段","住宅大樓(11層+)",12.0,37.6,0.1102,-0.0646,-0.0632],[2544,2,0.89,-0.1764,91.8,25.9,-0.28,305192,2769984,1,"仁愛路四段４８巷","華廈(10層以下)",35.0,18.1,-0.1148,-0.0706,-0.0668],[2545,2,2.2,0.476,174.4,26.6,-0.546,305241,2770056,0,"仁愛路四段","住宅大樓(11層+)",1.0,17.1,0.5875,0.0906,-0.1304],[2546,0,-8.71,0.1129,115.6,16.9,0.171,304925,2770173,0,"忠孝東路四段２６巷","住宅大樓(11層+)",47.0,68.2,0.0455,0.0555,0.0409],[2547,2,3.5,-0.1174,104.0,27.3,-0.612,305233,2770124,0,"仁愛路四段","住宅大樓(11層+)",15.0,12.6,0.0004,-0.134,-0.1463],[2548,2,2.35,0.0686,124.2,27.0,-0.547,305252,2770058,0,"仁愛路四段","住宅大樓(11層+)",15.0,12.6,0.1764,-0.0201,-0.1306],[2549,0,1.54,-0.082,87.4,22.9,0.372,305116,2769851,0,"大安路一段","華廈(10層以下)",15.0,55.9,-0.1516,-0.151,0.089],[2550,2,1.36,0.121,105.3,24.3,-0.202,305153,2769960,0,"大安路一段１６９巷","華廈(10層以下)",13.0,56.0,0.1993,0.0014,-0.0481],[2551,2,6.34,-0.1213,103.5,27.4,-0.259,305234,2769974,0,"四維路１４巷","華廈(10層以下)",43.0,14.3,-0.0341,0.1195,-0.0618],[2552,2,-4.94,0.1059,108.0,18.7,-0.191,305054,2770125,0,"仁愛路四段","住宅大樓(11層+)",17.0,49.6,0.1383,-0.0384,-0.0455],[2553,2,2.6,0.6151,205.1,26.6,-0.541,305243,2770054,0,"仁愛路四段","住宅大樓(11層+)",1.0,16.5,0.7326,0.2316,-0.1292],[2554,2,-6.15,0.1186,107.2,19.2,-0.249,305080,2770133,0,"仁愛路四段","住宅大樓(11層+)",12.0,74.1,0.1867,-0.0814,-0.0595],[2555,2,6.92,-0.1564,74.4,31.0,-0.387,304175,2770315,0,"濟南路三段","華廈(10層以下)",40.0,45.3,-0.0765,-0.0967,-0.0925],[2556,1,4.85,-0.0303,82.5,24.3,0.065,303913,2770398,0,"新生南路一段１０３巷","華廈(10層以下)",2.0,49.6,-0.0397,-0.1123,0.0156],[2557,1,0.51,0.2017,115.7,25.6,-0.078,304075,2770434,0,"新生南路一段９７巷","華廈(10層以下)",51.0,52.6,0.2075,0.0952,-0.0186],[2558,1,2.42,-0.3721,68.2,30.4,-0.133,304062,2770324,0,"建國南路一段","住宅大樓(11層+)",43.0,45.6,-0.3705,-0.2952,-0.0318],[2559,0,1.26,0.0387,93.0,25.0,0.184,303799,2770208,0,"新生南路一段","住宅大樓(11層+)",40.0,44.3,-0.0548,0.0083,0.0439],[2560,2,1.85,-0.1711,69.8,25.7,-0.294,304175,2770441,0,"建國南路一段","住宅大樓(11層+)",12.0,52.3,-0.1235,-0.0221,-0.0702],[2561,1,4.78,0.0365,88.5,24.0,0.065,303905,2770399,0,"新生南路一段１０３巷","華廈(10層以下)",2.0,49.8,0.0249,-0.0472,0.0155],[2562,1,6.67,-0.0109,94.7,26.0,0.009,304037,2770505,0,"忠孝東路三段","住宅大樓(11層+)",43.0,38.9,-0.0437,0.0266,0.0021],[2563,0,4.7,0.2266,99.0,28.6,0.233,303944,2770167,0,"仁愛路三段","住宅大樓(11層+)",16.0,70.5,0.1523,0.0996,0.0556],[2564,0,4.59,0.1738,101.9,28.6,0.235,303945,2770166,0,"仁愛路三段","住宅大樓(11層+)",16.0,52.8,0.0912,0.0454,0.0561],[2565,0,3.12,0.2935,118.5,29.1,0.158,303982,2770187,0,"仁愛路三段３１巷","華廈(10層以下)",44.0,67.8,0.2633,0.2919,0.0378],[2566,2,1.89,-0.1385,74.0,25.7,-0.301,304178,2770438,0,"建國南路一段","住宅大樓(11層+)",12.0,47.7,-0.0941,0.0145,-0.0718],[2567,0,4.07,-0.3216,63.5,27.6,0.196,303874,2770208,0,"仁愛路三段５巷","華廈(10層以下)",44.0,88.9,-0.3509,-0.2536,0.0467],[2568,2,2.47,-0.2458,79.0,25.7,-0.293,304176,2770443,1,"建國南路一段","住宅大樓(11層+)",12.0,20.9,-0.1957,-0.087,-0.07],[2569,2,2.57,-0.1471,87.7,25.7,-0.303,304178,2770437,0,"建國南路一段","住宅大樓(11層+)",12.0,20.9,-0.0981,0.0158,-0.0723],[2570,0,6.38,-0.0818,90.2,28.3,0.156,303938,2770227,0,"新生南路一段１１９巷","華廈(10層以下)",36.0,33.3,-0.1202,-0.1381,0.0372],[2571,1,5.46,-0.0805,82.2,23.6,0.064,303891,2770397,0,"新生南路一段１０３巷","華廈(10層以下)",4.0,52.1,-0.0794,-0.1627,0.0153],[2572,2,2.84,-0.2457,70.4,25.7,-0.279,304171,2770449,0,"建國南路一段","住宅大樓(11層+)",12.0,52.6,-0.2023,-0.0708,-0.0667],[2573,1,7.75,0.1185,95.0,31.3,-0.112,304064,2770268,0,"建國南路一段２１２巷","無電梯公寓",1.0,27.4,0.1262,-0.008,-0.0269],[2574,2,2.66,-0.0405,92.0,27.8,-0.359,304169,2770378,0,"新生南路一段１０３巷","華廈(10層以下)",42.0,58.8,0.0526,0.0195,-0.0858],[2575,2,2.56,-0.1353,95.7,27.8,-0.39,304200,2770382,0,"建國南路一段","住宅大樓(11層+)",43.0,19.3,-0.098,-0.0626,-0.0933],[2576,1,3.18,0.0996,108.7,23.1,0.063,303911,2770430,1,"新生南路一段９７巷","華廈(10層以下)",38.0,38.7,0.0649,0.0593,0.0151],[2577,1,7.73,-0.0898,90.4,26.9,-0.103,304089,2770500,0,"忠孝東路三段","住宅大樓(11層+)",43.0,41.5,-0.0835,-0.0345,-0.0245],[2578,1,7.84,-0.0977,90.0,26.9,-0.099,304087,2770500,1,"忠孝東路三段","住宅大樓(11層+)",43.0,41.6,-0.0949,-0.0392,-0.0237],[2579,1,6.76,0.3821,151.6,29.2,0.003,304023,2770350,0,"濟南路三段","華廈(10層以下)",38.0,24.4,0.3709,0.34,0.0007],[2580,2,2.68,-0.1278,95.2,27.8,-0.392,304200,2770380,0,"建國南路一段","住宅大樓(11層+)",43.0,23.1,-0.091,-0.0481,-0.0936],[2581,1,7.37,0.0486,105.0,26.0,0.01,304036,2770506,0,"忠孝東路三段","住宅大樓(11層+)",43.0,44.8,0.0251,0.1005,0.0023],[2582,1,3.19,-0.1927,92.7,30.4,-0.136,304063,2770323,0,"建國南路一段","住宅大樓(11層+)",43.0,45.6,-0.1882,-0.1216,-0.0325],[2583,2,2.8,-0.1434,82.2,25.7,-0.304,304178,2770435,0,"建國南路一段","住宅大樓(11層+)",12.0,52.3,-0.0965,0.0136,-0.0727],[2584,2,3.57,0.1608,131.6,26.1,-0.251,304168,2770469,0,"建國南路一段","住宅大樓(11層+)",45.0,49.2,0.2157,0.282,-0.0599],[2585,0,4.66,0.2662,126.7,27.8,0.29,303908,2770159,0,"仁愛路三段","住宅大樓(11層+)",13.0,45.8,0.1794,0.0625,0.0692],[2586,1,4.12,-0.1983,91.0,24.9,0.07,303907,2770376,0,"新生南路一段１０３巷","華廈(10層以下)",43.0,23.4,-0.2417,-0.2647,0.0168],[2587,1,4.12,-0.0012,110.9,24.9,0.071,303907,2770376,0,"新生南路一段１０３巷","華廈(10層以下)",43.0,23.4,-0.0447,-0.0678,0.0168],[2588,1,3.97,0.0219,119.4,24.9,0.07,303907,2770376,0,"新生南路一段１０３巷","華廈(10層以下)",43.0,11.7,-0.0248,-0.0508,0.0168],[2589,2,2.87,-0.118,83.5,25.7,-0.296,304175,2770441,1,"建國南路一段","住宅大樓(11層+)",12.0,54.6,-0.0728,0.0399,-0.0706],[2590,0,1.01,0.2517,129.5,26.4,0.74,303895,2770014,0,"仁愛路三段２０巷","華廈(10層以下)",45.0,65.0,0.0721,0.0602,0.1767],[2591,2,0.72,-0.2013,92.6,28.4,-0.423,304314,2770368,0,"建國南路一段","住宅大樓(11層+)",43.0,45.6,-0.1305,-0.0986,-0.101],[2592,2,2.6,0.1427,126.9,25.7,-0.3,304179,2770439,0,"建國南路一段","住宅大樓(11層+)",12.0,20.9,0.1925,0.252,-0.0717],[2593,1,4.1,-0.2138,88.1,31.2,-0.131,304069,2770271,0,"建國南路一段","住宅大樓(11層+)",43.0,55.6,-0.1967,-0.1296,-0.0314],[2594,1,1.49,0.3698,151.0,25.5,-0.119,304090,2770442,0,"新生南路一段９７巷","華廈(10層以下)",51.0,62.4,0.4011,0.2485,-0.0285],[2595,2,7.14,-0.1032,103.4,27.8,-0.391,304200,2770381,1,"建國南路一段１７５巷","住宅大樓(11層+)",41.0,27.1,-0.0221,0.0369,-0.0934],[2596,1,3.45,0.2531,136.0,23.3,0.066,303921,2770426,0,"新生南路一段９７巷","華廈(10層以下)",37.0,39.0,0.2287,0.179,0.0157],[2597,1,6.26,-0.2016,88.6,25.6,-0.084,304080,2770456,0,"新生南路一段９７巷","華廈(10層以下)",40.0,54.2,-0.1407,-0.1749,-0.0202],[2598,1,10.71,-0.0263,90.1,25.6,-0.085,304080,2770456,0,"新生南路一段９７巷","華廈(10層以下)",40.0,73.2,0.0289,-0.0268,-0.0203],[2599,1,5.77,-0.0141,96.9,24.0,0.065,303905,2770399,0,"新生南路一段１０３巷","華廈(10層以下)",2.0,49.6,-0.0117,-0.1152,0.0155],[2600,0,-1.33,0.0984,111.5,24.4,0.574,304581,2769169,0,"瑞安街２０８巷","華廈(10層以下)",49.0,12.6,-0.0652,-0.0054,0.1371],[2601,1,4.54,-0.1651,73.5,29.4,0.055,304492,2769191,0,"信義路三段１３４巷","華廈(10層以下)",40.0,45.8,-0.1914,-0.1726,0.0132],[2602,0,-0.93,-0.0707,77.5,24.3,0.436,304543,2769125,0,"瑞安街２０８巷","華廈(10層以下)",40.0,52.9,-0.1804,-0.1466,0.1041],[2603,0,-4.99,0.0913,111.3,21.5,0.409,304737,2769236,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,12.7,-0.0576,0.0325,0.0976],[2604,1,5.15,-0.1478,74.1,30.4,-0.128,304475,2769160,0,"信義路三段１３４巷","華廈(10層以下)",40.0,45.8,-0.1273,-0.0903,-0.0305],[2605,0,-3.71,0.0248,107.4,24.4,0.571,304580,2769170,0,"瑞安街２０８巷","華廈(10層以下)",49.0,23.0,-0.1179,-0.024,0.1363],[2606,1,-2.61,-0.1062,92.1,24.9,0.036,304634,2769227,0,"瑞安街２０８巷","華廈(10層以下)",43.0,26.8,-0.11,0.0511,0.0086],[2607,0,-0.88,0.0069,95.3,26.0,0.322,304584,2769257,0,"瑞安街２０８巷","華廈(10層以下)",46.0,47.8,-0.0687,0.1014,0.077],[2608,1,-1.05,-0.0802,77.9,23.9,-0.054,304656,2769226,0,"瑞安街２０８巷","華廈(10層以下)",43.0,74.5,-0.0478,0.0229,-0.0129],[2609,0,-1.39,0.2786,128.7,24.4,0.576,304583,2769170,0,"瑞安街２０８巷","華廈(10層以下)",49.0,19.6,0.1204,0.1665,0.1375],[2610,1,8.31,-0.1184,80.3,33.3,-0.136,304451,2769189,0,"信義路三段１３４巷","華廈(10層以下)",40.0,36.1,-0.1046,-0.0507,-0.0324],[2611,0,-4.98,0.1223,114.3,21.5,0.409,304736,2769236,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,13.6,-0.0263,0.0619,0.0976],[2612,0,-3.48,0.1407,106.8,22.2,0.29,304709,2769293,0,"復興南路二段７８巷","住宅大樓(11層+)",41.0,39.6,0.0303,0.0278,0.0693],[2613,0,-5.2,0.0631,106.5,21.5,0.408,304740,2769232,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,14.1,-0.0798,-0.006,0.0975],[2614,0,-3.42,0.2336,118.1,22.2,0.291,304708,2769291,0,"復興南路二段７８巷","住宅大樓(11層+)",41.0,38.5,0.1209,0.1248,0.0695],[2615,1,2.21,0.0162,90.1,29.5,0.113,304496,2769214,0,"瑞安街２０８巷","華廈(10層以下)",48.0,61.0,-0.0082,0.0059,0.027],[2616,0,-5.97,-0.0559,88.1,21.7,0.326,304749,2769300,0,"復興南路二段７８巷","住宅大樓(11層+)",42.0,59.6,-0.1552,-0.1102,0.078],[2617,0,-2.22,-0.2296,78.1,25.1,0.322,304613,2769221,0,"瑞安街２０８巷","華廈(10層以下)",43.0,37.1,-0.3022,-0.1883,0.0768],[2618,0,-7.35,-0.0366,100.5,21.5,0.409,304738,2769236,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,25.2,-0.1649,-0.016,0.0976],[2619,0,-1.48,0.1238,113.7,24.4,0.573,304582,2769171,0,"瑞安街２０８巷","華廈(10層以下)",49.0,12.6,-0.0358,0.0156,0.1368],[2620,0,-1.28,0.2374,124.1,24.4,0.573,304582,2769170,0,"瑞安街２０８巷","華廈(10層以下)",49.0,19.6,0.077,0.13,0.1369],[2621,0,-7.32,-0.0063,105.2,21.5,0.408,304739,2769233,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,22.5,-0.1373,0.0228,0.0975],[2622,0,-6.39,-0.5126,67.4,21.5,0.409,304738,2769235,1,"復興南路二段９０巷","住宅大樓(11層+)",46.0,21.8,-0.6302,-0.457,0.0976],[2623,1,-3.25,-0.3954,72.4,23.3,0.124,304671,2769195,1,"瑞安街１４２巷","華廈(10層以下)",43.0,27.6,-0.4097,-0.2833,0.0295],[2624,0,-0.36,0.0335,110.6,24.4,0.574,304582,2769170,0,"瑞安街２０８巷","華廈(10層以下)",49.0,13.4,-0.1172,-0.0425,0.1371],[2625,0,-2.6,-0.037,107.9,24.4,0.573,304582,2769171,1,"瑞安街２０８巷","華廈(10層以下)",49.0,23.0,-0.1714,-0.0519,0.1368],[2626,0,-3.87,0.1137,121.0,21.5,0.409,304737,2769237,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,13.9,-0.026,0.0848,0.0976],[2627,0,-6.31,0.0477,116.6,21.5,0.409,304736,2769235,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,25.2,-0.0698,0.098,0.0976],[2628,1,-0.5,-0.4597,66.0,25.2,0.124,304624,2769278,0,"瑞安街２０８巷","華廈(10層以下)",43.0,36.9,-0.4752,-0.2609,0.0295],[2629,0,-3.98,0.1021,119.2,21.5,0.409,304736,2769236,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,13.6,-0.0348,0.07,0.0976],[2630,0,-2.91,0.0846,124.8,24.4,0.575,304582,2769169,0,"瑞安街２０８巷","華廈(10層以下)",49.0,15.2,-0.0469,0.0633,0.1373],[2631,0,-0.35,0.1767,123.6,24.4,0.573,304582,2769170,0,"瑞安街２０８巷","華廈(10層以下)",49.0,20.1,0.0299,0.0952,0.137],[2632,0,-0.15,0.0149,96.7,24.6,0.158,304649,2769305,0,"瑞安街２０８巷","住宅大樓(11層+)",42.0,47.8,-0.0497,0.0156,0.0377],[2633,0,-0.11,0.0133,96.7,24.6,0.159,304649,2769306,0,"瑞安街２０８巷","住宅大樓(11層+)",42.0,47.8,-0.0525,0.0158,0.0379],[2634,0,-2.68,0.0073,115.9,24.4,0.574,304582,2769170,0,"瑞安街２０８巷","華廈(10層以下)",49.0,16.6,-0.1291,-0.0046,0.137],[2635,0,-4.02,0.1072,119.6,21.5,0.409,304737,2769236,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,13.6,-0.0288,0.0735,0.0976],[2636,0,-4.13,0.0752,115.1,21.5,0.408,304738,2769234,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,13.9,-0.0581,0.0373,0.0976],[2637,0,-0.4,-0.0158,105.5,24.4,0.573,304581,2769171,0,"瑞安街２０８巷","華廈(10層以下)",49.0,12.6,-0.1655,-0.0923,0.1368],[2638,0,-0.44,0.1716,114.5,27.8,0.317,304520,2769216,0,"瑞安街２０８巷","住宅大樓(11層+)",44.0,51.7,0.0895,0.1197,0.0757],[2639,0,-2.82,0.0325,101.4,22.2,0.303,304708,2769282,0,"復興南路二段７８巷","住宅大樓(11層+)",42.0,39.6,-0.0665,-0.0577,0.0723],[2640,0,-3.97,0.0977,118.4,21.5,0.409,304737,2769237,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,14.1,-0.0392,0.0643,0.0976],[2641,0,-3.01,0.002,112.8,24.4,0.575,304582,2769169,1,"瑞安街２０８巷","華廈(10層以下)",49.0,23.0,-0.1359,-0.0328,0.1374],[2642,0,-3.05,-0.0525,110.0,24.4,0.574,304582,2769169,0,"瑞安街２０８巷","華廈(10層以下)",49.0,16.6,-0.1928,-0.0826,0.1371],[2643,1,8.45,-0.1092,81.8,32.4,-0.063,304464,2769219,0,"信義路三段１３４巷","華廈(10層以下)",42.0,51.1,-0.1019,-0.1006,-0.015],[2644,1,-1.69,-0.1946,90.1,24.9,0.04,304634,2769229,0,"瑞安街２０８巷","華廈(10層以下)",43.0,29.8,-0.1972,-0.0217,0.0096],[2645,0,-3.06,-0.0328,112.5,24.4,0.573,304582,2769171,0,"瑞安街２０８巷","華廈(10層以下)",49.0,16.0,-0.173,-0.0613,0.1368],[2646,0,-0.54,0.0465,105.2,25.6,0.263,304600,2769257,0,"瑞安街２０８巷","華廈(10層以下)",46.0,50.8,-0.0073,0.1631,0.0628],[2647,0,-4.18,0.1284,123.0,21.5,0.409,304739,2769236,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,15.6,-0.0156,0.0815,0.0976],[2648,0,-4.45,0.0965,118.0,21.5,0.408,304740,2769232,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,15.2,-0.0411,0.0416,0.0975],[2649,0,-4.33,0.1337,122.9,21.5,0.409,304738,2769237,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,15.6,-0.0066,0.0812,0.0976],[2650,0,-2.97,0.1117,126.1,24.4,0.574,304581,2769168,0,"瑞安街２０８巷","華廈(10層以下)",49.0,23.0,-0.0268,0.0779,0.1371],[2651,0,-2.96,0.0625,102.8,21.7,0.328,304747,2769300,0,"復興南路二段７８巷","住宅大樓(11層+)",42.0,48.7,-0.0496,-0.0763,0.0784],[2652,0,2.02,0.0749,105.1,26.3,0.384,304524,2769173,0,"瑞安街２０８巷","華廈(10層以下)",40.0,36.1,-0.0273,0.0162,0.0917],[2653,1,-1.65,-0.1851,91.1,24.9,0.048,304633,2769226,1,"瑞安街２０８巷","華廈(10層以下)",43.0,29.8,-0.1905,-0.0137,0.0115],[2654,0,-3.08,0.0373,116.2,24.4,0.576,304583,2769170,0,"瑞安街２０８巷","華廈(10層以下)",49.0,23.5,-0.0988,0.0006,0.1376],[2655,1,2.48,0.2554,121.9,30.2,0.091,304488,2769265,0,"瑞安街２０８巷","住宅大樓(11層+)",44.0,62.5,0.2146,0.2282,0.0217],[2656,0,1.97,0.218,115.1,29.6,0.136,304495,2769266,0,"瑞安街２０８巷","住宅大樓(11層+)",44.0,67.3,0.1682,0.1736,0.0324],[2657,0,-0.18,0.1526,116.8,26.0,0.323,304584,2769258,0,"瑞安街２０８巷","華廈(10層以下)",46.0,50.7,0.0845,0.2574,0.0771],[2658,0,-0.59,0.1518,133.1,24.4,0.577,304583,2769169,0,"瑞安街２０８巷","華廈(10層以下)",49.0,13.2,-0.0094,0.042,0.1379],[2659,0,-0.62,0.2018,135.4,24.4,0.573,304581,2769170,0,"瑞安街２０８巷","華廈(10層以下)",49.0,19.6,0.0463,0.086,0.1369],[2660,0,-0.56,0.0991,126.7,24.4,0.572,304581,2769170,0,"瑞安街２０８巷","華廈(10層以下)",49.0,12.6,-0.0619,-0.008,0.1367],[2661,0,-0.5,0.163,130.5,24.4,0.566,304580,2769172,0,"瑞安街２０８巷","華廈(10層以下)",49.0,20.1,0.0066,0.0522,0.1352],[2662,0,-4.4,0.0516,120.0,21.5,0.408,304740,2769232,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,13.6,-0.0903,-0.0094,0.0975],[2663,0,-2.25,-0.2442,83.3,25.2,0.134,304624,2769306,0,"瑞安街２０８巷","住宅大樓(11層+)",42.0,55.2,-0.2918,-0.1898,0.032],[2664,1,2.04,0.0563,103.4,29.6,0.132,304495,2769266,0,"瑞安街２０８巷","住宅大樓(11層+)",44.0,67.3,0.0036,-0.013,0.0314],[2665,1,2.55,0.0925,109.4,30.2,0.097,304489,2769264,0,"瑞安街２０８巷","住宅大樓(11層+)",44.0,62.5,0.0465,0.0396,0.0231],[2666,0,-0.64,0.0284,89.0,22.7,0.3,304694,2769216,0,"瑞安街１２０巷","華廈(10層以下)",37.0,74.6,-0.035,-0.089,0.0717],[2667,0,-4.26,0.0917,126.5,21.5,0.409,304737,2769236,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,12.3,-0.0543,0.0381,0.0976],[2668,0,-4.43,0.0641,121.1,21.5,0.408,304740,2769233,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,14.1,-0.0768,0.0006,0.0975],[2669,0,-6.26,-0.0805,103.8,21.5,0.409,304737,2769237,1,"復興南路二段９０巷","住宅大樓(11層+)",46.0,38.6,-0.2066,-0.0751,0.0976],[2670,0,-3.12,-0.0649,114.0,24.4,0.573,304583,2769171,0,"瑞安街２０８巷","華廈(10層以下)",49.0,16.6,-0.2051,-0.1173,0.1369],[2671,1,-1.03,-0.3601,77.7,20.7,-0.016,304823,2769306,0,"復興南路二段","住宅大樓(11層+)",40.0,56.0,-0.3554,-0.3288,-0.0039],[2672,1,3.03,0.1258,114.4,29.5,0.113,304496,2769214,1,"瑞安街２０８巷","華廈(10層以下)",48.0,61.0,0.1026,0.1082,0.0271],[2673,0,-6.75,-0.3604,82.7,21.5,0.408,304739,2769233,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,23.4,-0.4834,-0.3357,0.0975],[2674,0,-3.01,0.0538,110.8,22.2,0.301,304708,2769283,0,"復興南路二段７８巷","住宅大樓(11層+)",42.0,39.6,-0.0554,-0.0602,0.072],[2675,0,-5.97,0.129,130.0,21.5,0.409,304738,2769234,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,38.6,0.0131,0.0707,0.0976],[2676,1,-1.54,-0.0982,107.0,24.9,0.036,304634,2769228,0,"瑞安街２０８巷","華廈(10層以下)",43.0,26.8,-0.0896,-0.0062,0.0085],[2677,0,-0.59,-0.0044,105.1,24.2,0.163,304658,2769305,0,"瑞安街２０８巷","住宅大樓(11層+)",42.0,41.8,-0.0686,-0.1095,0.0388],[2678,0,-3.98,0.0572,123.0,21.5,0.409,304739,2769235,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,13.9,-0.0772,-0.0642,0.0976],[2679,0,-4.0,0.1205,130.0,21.5,0.409,304737,2769235,0,"復興南路二段９０巷","住宅大樓(11層+)",46.0,15.4,-0.0126,-0.0054,0.0976],[2680,1,3.36,-0.01,101.6,29.5,0.112,304496,2769213,0,"瑞安街２０８巷","華廈(10層以下)",48.0,61.0,-0.0238,-0.0249,0.0268],[2681,2,-7.98,-0.4486,57.2,15.0,-0.799,306057,2768900,0,"基隆路二段","住宅大樓(11層+)",42.0,56.6,-0.2704,-0.12,-0.1909],[2682,2,-8.16,-0.4328,60.0,15.0,-0.798,306056,2768901,0,"基隆路二段","住宅大樓(11層+)",42.0,48.5,-0.2554,-0.1587,-0.1906],[2683,1,-9.47,0.0618,111.1,14.5,-0.077,306228,2769227,0,"光復南路","住宅大樓(11層+)",49.0,11.7,0.0558,0.0137,-0.0183],[2684,1,-9.03,0.0551,96.7,14.9,-0.036,306234,2769194,0,"光復南路","住宅大樓(11層+)",48.0,41.5,0.0499,0.0166,-0.0086],[2685,2,-9.9,-0.2283,73.7,14.7,-0.519,306172,2769064,0,"基隆路二段","住宅大樓(11層+)",34.0,31.9,-0.105,-0.1038,-0.124],[2686,1,-9.15,0.1107,111.8,14.5,-0.075,306227,2769226,0,"光復南路","住宅大樓(11層+)",49.0,23.2,0.1029,0.0735,-0.018],[2687,1,-8.23,0.0564,112.6,14.5,-0.077,306227,2769226,0,"光復南路","住宅大樓(11層+)",49.0,22.6,0.0623,0.0575,-0.0183],[2688,1,-7.96,-0.0106,105.9,14.9,-0.037,306235,2769196,0,"光復南路","住宅大樓(11層+)",48.0,22.6,-0.0167,-0.0073,-0.0088],[2689,1,-8.08,0.0146,102.1,14.9,-0.036,306233,2769194,0,"光復南路","住宅大樓(11層+)",48.0,34.3,0.0181,0.0143,-0.0086],[2690,1,-10.19,-0.0426,100.5,14.9,-0.036,306234,2769195,0,"光復南路","住宅大樓(11層+)",48.0,45.9,-0.0251,0.0175,-0.0086],[2691,1,-10.78,-0.3543,82.1,14.5,-0.075,306227,2769225,0,"光復南路","住宅大樓(11層+)",49.0,19.3,-0.3328,-0.3113,-0.0178],[2692,2,-7.51,-0.2656,75.4,15.0,-0.778,306073,2768918,0,"基隆路二段","住宅大樓(11層+)",42.0,48.4,-0.08,0.0386,-0.1859],[2693,1,-8.17,0.0626,108.0,14.5,-0.076,306228,2769226,0,"光復南路","住宅大樓(11層+)",49.0,33.0,0.073,0.0643,-0.018],[2694,1,-8.33,-0.0307,106.8,14.9,-0.036,306235,2769194,0,"光復南路","住宅大樓(11層+)",48.0,13.5,-0.0331,-0.0417,-0.0085],[2695,1,-8.4,0.0082,112.4,14.5,-0.074,306227,2769225,1,"光復南路","住宅大樓(11層+)",49.0,11.7,0.0113,0.0025,-0.0177],[2696,1,-10.58,0.0071,110.5,14.5,-0.074,306228,2769225,0,"光復南路","住宅大樓(11層+)",49.0,39.2,0.0219,0.0407,-0.0177],[2697,1,-8.57,0.0068,105.4,14.5,-0.076,306226,2769226,0,"光復南路","住宅大樓(11層+)",49.0,27.8,0.011,-0.0215,-0.0181],[2698,1,-6.13,-0.4772,60.4,13.7,-0.144,306198,2769238,1,"光復南路６９２巷","華廈(10層以下)",37.0,35.6,-0.4209,-0.2586,-0.0344],[2699,1,-8.73,-0.0044,111.9,14.5,-0.077,306228,2769227,0,"光復南路","住宅大樓(11層+)",49.0,11.7,-0.0055,-0.0376,-0.0184],[2700,1,-8.03,0.0588,107.2,14.9,-0.036,306233,2769194,0,"光復南路","住宅大樓(11層+)",48.0,38.5,0.0504,0.0449,-0.0086],[2701,1,-7.94,-0.269,84.0,14.5,-0.105,306236,2769243,0,"光復南路","住宅大樓(11層+)",44.0,16.6,-0.2656,-0.2568,-0.0252],[2702,1,-8.69,0.0006,112.5,14.5,-0.078,306226,2769227,1,"光復南路","住宅大樓(11層+)",49.0,12.1,-0.0011,-0.0304,-0.0186],[2703,1,-8.77,0.0707,120.5,14.5,-0.078,306226,2769227,0,"光復南路","住宅大樓(11層+)",49.0,11.7,0.071,0.0373,-0.0187],[2704,1,-8.68,0.0301,109.9,14.8,-0.037,306225,2769192,0,"光復南路","住宅大樓(11層+)",48.0,22.6,0.0269,-0.0047,-0.0088],[2705,2,-9.63,-0.1148,95.0,15.2,-0.631,306161,2769015,0,"基隆路二段","住宅大樓(11層+)",38.0,15.6,0.0381,-0.0248,-0.1507],[2706,1,-8.77,0.0622,119.4,14.5,-0.075,306228,2769225,0,"光復南路","住宅大樓(11層+)",49.0,11.7,0.0616,0.0269,-0.0179],[2707,2,-9.21,-0.2759,77.0,14.7,-0.526,306171,2769063,0,"基隆路二段","住宅大樓(11層+)",34.0,27.9,-0.1472,-0.1431,-0.1256],[2708,1,-8.68,0.0535,118.0,14.5,-0.076,306228,2769226,0,"光復南路","住宅大樓(11層+)",49.0,13.2,0.0518,0.0219,-0.0182],[2709,1,-10.72,0.014,118.4,14.9,-0.035,306233,2769193,0,"光復南路","住宅大樓(11層+)",48.0,23.8,0.0181,0.037,-0.0083],[2710,2,-9.6,-0.4917,65.8,15.0,-0.798,306058,2768901,1,"基隆路二段","住宅大樓(11層+)",42.0,62.8,-0.2938,-0.0587,-0.1906],[2711,2,-8.83,-0.2306,82.1,15.2,-0.504,306179,2769060,0,"基隆路二段","住宅大樓(11層+)",34.0,34.3,-0.1045,-0.1091,-0.1203],[2712,1,-8.7,0.0508,124.7,14.5,-0.074,306227,2769225,0,"光復南路","住宅大樓(11層+)",49.0,11.7,0.0462,0.0053,-0.0177],[2713,1,-8.69,0.0302,122.0,14.5,-0.074,306228,2769225,0,"光復南路","住宅大樓(11層+)",49.0,12.1,0.0256,-0.0152,-0.0176],[2714,1,-10.77,0.0012,120.3,14.5,-0.074,306227,2769225,0,"光復南路","住宅大樓(11層+)",49.0,29.4,0.0131,0.0154,-0.0177],[2715,1,-8.56,0.0665,120.5,14.5,-0.076,306229,2769226,1,"光復南路","住宅大樓(11層+)",49.0,23.2,0.0656,0.026,-0.0181],[2716,1,-10.69,-0.05,110.6,14.9,-0.036,306233,2769195,0,"光復南路","住宅大樓(11層+)",48.0,35.5,-0.0413,-0.0385,-0.0086],[2717,1,-8.6,0.0495,123.6,14.9,-0.036,306234,2769195,0,"光復南路","住宅大樓(11層+)",48.0,12.9,0.0384,-0.0009,-0.0087],[2718,1,-8.7,0.061,126.0,14.5,-0.075,306227,2769225,0,"光復南路","住宅大樓(11層+)",49.0,11.7,0.0566,0.0157,-0.0179],[2719,2,-8.68,-0.1966,87.3,15.1,-0.528,306180,2769054,0,"基隆路二段","住宅大樓(11層+)",34.0,31.3,-0.0552,-0.0392,-0.1261],[2720,1,-10.5,-0.1486,101.4,14.9,-0.036,306234,2769194,0,"光復南路","住宅大樓(11層+)",48.0,35.5,-0.1271,-0.1205,-0.0085],[2721,1,-8.25,-0.0091,119.9,14.5,-0.075,306227,2769226,0,"光復南路","住宅大樓(11層+)",49.0,12.1,-0.0068,-0.0279,-0.018],[2722,1,-8.14,0.077,131.3,14.5,-0.076,306226,2769226,0,"光復南路","住宅大樓(11層+)",49.0,12.1,0.0766,0.063,-0.0181],[2723,1,-7.93,0.086,126.3,14.9,-0.037,306233,2769196,0,"光復南路","住宅大樓(11層+)",48.0,22.6,0.0815,0.0712,-0.0088],[2724,1,-7.69,-0.1925,98.3,14.5,-0.105,306238,2769243,0,"光復南路","住宅大樓(11層+)",44.0,13.4,-0.1818,-0.1718,-0.0252],[2725,1,-6.12,0.174,123.6,23.0,0.078,303100,2769128,0,"金山南路二段","住宅大樓(11層+)",51.0,53.3,0.111,0.073,0.0187],[2726,0,-2.96,0.1371,118.4,25.8,0.623,303087,2769012,0,"金山南路二段","住宅大樓(11層+)",51.0,53.5,-0.05,-0.1911,0.1487],[2727,0,-2.56,0.2128,130.2,25.8,0.621,303086,2769012,0,"金山南路二段","住宅大樓(11層+)",51.0,53.2,0.0157,-0.0984,0.1484],[2728,0,-0.33,0.2148,127.2,25.8,0.624,303089,2769012,0,"金山南路二段","住宅大樓(11層+)",51.0,39.5,-0.0011,-0.0829,0.149],[2729,0,-0.69,0.1369,115.8,25.8,0.622,303087,2769012,1,"金山南路二段","住宅大樓(11層+)",51.0,39.5,-0.0692,-0.1739,0.1485],[2730,0,-3.98,0.1456,115.4,22.3,0.422,303319,2769121,0,"麗水街","華廈(10層以下)",46.0,12.1,0.0247,-0.0875,0.1007],[2731,0,-2.63,0.2448,134.0,25.8,0.622,303087,2769012,0,"金山南路二段","住宅大樓(11層+)",51.0,53.2,0.0493,-0.0698,0.1487],[2732,0,-2.45,0.3184,145.2,25.8,0.623,303086,2769011,0,"金山南路二段","住宅大樓(11層+)",51.0,53.5,0.1181,0.0097,0.1488],[2733,0,-4.2,0.1166,81.8,24.7,0.498,303428,2768990,0,"永康街","住宅大樓(11層+)",44.0,107.0,-0.0031,0.0422,0.119],[2734,0,-2.4,0.3674,154.3,25.8,0.621,303087,2769012,0,"金山南路二段","住宅大樓(11層+)",51.0,51.7,0.1653,0.068,0.1484],[2735,0,-2.31,0.3714,145.6,25.8,0.622,303087,2769012,0,"金山南路二段","住宅大樓(11層+)",51.0,65.1,0.1748,0.0254,0.1486],[2736,0,-2.38,0.3694,153.5,25.8,0.623,303086,2769011,0,"金山南路二段","住宅大樓(11層+)",51.0,53.3,0.1673,0.0644,0.1488],[2737,1,-1.17,0.216,108.0,23.0,0.079,303100,2769129,0,"金山南路二段","住宅大樓(11層+)",45.0,75.0,0.2,0.1031,0.0189],[2738,1,-2.52,0.0967,90.6,23.3,0.032,303102,2769105,0,"金山南路二段","住宅大樓(11層+)",37.0,57.0,0.0543,-0.0401,0.0077],[2739,0,-2.45,0.3149,144.9,25.8,0.624,303088,2769011,0,"金山南路二段","住宅大樓(11層+)",51.0,53.2,0.1144,0.0067,0.149],[2740,0,0.52,0.3299,128.1,27.9,0.65,303170,2768995,0,"金山南路二段２０３巷","華廈(10層以下)",45.0,52.1,0.1788,0.0844,0.1553],[2741,0,-2.38,0.3658,153.0,25.8,0.623,303087,2769011,0,"金山南路二段","住宅大樓(11層+)",51.0,53.2,0.1636,0.0605,0.1489],[2742,1,-5.79,0.377,153.5,23.0,0.079,303100,2769129,0,"金山南路二段","住宅大樓(11層+)",51.0,53.5,0.3055,0.2876,0.0188],[2743,2,-2.26,-0.2949,67.0,23.5,-0.255,303064,2769077,0,"潮州街","華廈(10層以下)",43.0,59.1,-0.2358,-0.2777,-0.0609],[2744,1,-2.89,0.0174,97.0,23.0,0.078,303100,2769128,0,"金山南路二段","住宅大樓(11層+)",39.0,39.1,-0.0582,-0.043,0.0186],[2745,0,-2.3,0.4473,166.3,25.8,0.624,303088,2769011,0,"金山南路二段","住宅大樓(11層+)",51.0,53.5,0.2432,0.1435,0.149],[2746,0,1.58,0.1862,124.6,24.7,0.55,303032,2768980,0,"和平東路一段８５巷","華廈(10層以下)",45.0,10.2,0.018,-0.019,0.1314],[2747,1,-2.77,0.0908,96.9,23.3,0.022,303096,2769106,0,"金山南路二段","住宅大樓(11層+)",37.0,39.7,0.0475,0.0143,0.0052],[2748,2,1.64,-0.0303,95.6,20.3,-0.191,302936,2768924,1,"和平東路一段５５巷","住宅大樓(11層+)",43.0,47.7,-0.023,0.0937,-0.0456],[2749,1,-1.64,0.1021,110.9,23.0,0.08,303100,2769129,0,"金山南路二段１３２巷","華廈(10層以下)",44.0,12.5,0.0534,0.0542,0.0192],[2750,0,-2.33,0.4323,165.3,25.8,0.624,303089,2769011,1,"金山南路二段","住宅大樓(11層+)",51.0,51.4,0.2275,0.135,0.1491],[2751,0,1.58,0.2853,137.6,24.7,0.549,303032,2768982,0,"和平東路一段８５巷","華廈(10層以下)",45.0,10.2,0.1173,0.0801,0.1312],[2752,0,-2.3,0.4416,165.3,25.8,0.623,303086,2769011,0,"金山南路二段","住宅大樓(11層+)",51.0,53.5,0.2377,0.1387,0.1488],[2753,0,3.19,0.0378,97.5,27.5,0.392,303176,2768862,0,"和平東路一段","住宅大樓(11層+)",44.0,67.7,-0.0517,-0.049,0.0935],[2754,1,-1.94,-0.1006,94.7,23.0,0.078,303099,2769128,0,"金山南路二段","住宅大樓(11層+)",39.0,32.0,-0.1676,-0.1108,0.0186],[2755,0,-2.68,0.0522,100.4,23.6,0.678,303414,2769085,0,"麗水街１７巷","華廈(10層以下)",20.0,48.9,-0.0754,0.0233,0.162],[2756,0,3.64,-0.5075,82.9,27.6,0.182,303108,2768918,0,"金山南路二段","住宅大樓(11層+)",48.0,37.3,-0.5589,-0.2559,0.0434],[2757,0,3.66,0.043,134.4,26.9,0.233,303104,2768884,0,"金山南路二段","住宅大樓(11層+)",48.0,54.7,-0.0214,0.1996,0.0557],[2758,0,-1.77,0.2231,138.4,25.8,0.623,303086,2769011,0,"金山南路二段","住宅大樓(11層+)",51.0,53.5,0.0429,-0.0696,0.1488],[2759,0,4.14,0.1262,115.0,27.7,0.409,303193,2768861,0,"和平東路一段","住宅大樓(11層+)",44.0,64.2,0.0433,0.0774,0.0978],[2760,2,2.93,-0.2644,85.0,20.6,-0.365,302944,2768887,0,"和平東路一段","住宅大樓(11層+)",43.0,34.4,-0.2107,-0.1005,-0.0871],[2761,0,-1.74,0.2608,127.4,24.3,0.562,303413,2769023,0,"潮州街","華廈(10層以下)",45.0,28.6,0.1253,0.033,0.1343],[2762,0,-4.15,0.1769,117.2,24.3,0.571,303406,2769024,0,"潮州街","華廈(10層以下)",45.0,46.9,0.0621,0.0647,0.1364],[2763,0,1.67,0.0971,110.3,28.3,0.462,303206,2768931,0,"和平東路一段１１９巷","華廈(10層以下)",44.0,46.2,0.0046,-0.0093,0.1102],[2764,0,-1.19,0.4467,177.9,25.8,0.624,303087,2769011,0,"金山南路二段","住宅大樓(11層+)",51.0,53.2,0.2514,0.1768,0.149],[2765,0,-1.19,0.4524,178.6,25.8,0.623,303087,2769011,0,"金山南路二段","住宅大樓(11層+)",51.0,53.5,0.2573,0.1815,0.1489],[2766,0,-1.19,0.4507,178.5,25.8,0.624,303087,2769011,0,"金山南路二段","住宅大樓(11層+)",51.0,53.3,0.2554,0.1805,0.149],[2767,1,-1.94,-0.1105,93.7,23.0,0.082,303099,2769130,0,"金山南路二段","住宅大樓(11層+)",39.0,32.0,-0.1785,-0.122,0.0197],[2768,0,1.81,0.1182,101.9,25.6,0.548,303176,2769054,0,"潮州街","華廈(10層以下)",37.0,50.1,-0.0097,-0.0785,0.131],[2769,0,-1.27,0.1322,129.4,25.8,0.624,303088,2769010,0,"金山南路二段","住宅大樓(11層+)",51.0,53.2,-0.0613,-0.1412,0.149],[2770,1,6.07,-0.0608,96.1,25.0,0.119,303035,2768893,0,"和平東路一段","住宅大樓(11層+)",39.0,33.5,-0.1038,-0.0305,0.0284],[2771,0,2.31,0.0524,115.0,24.6,0.546,303031,2768982,0,"和平東路一段８５巷","華廈(10層以下)",45.0,14.3,-0.1069,-0.152,0.1304],[2772,0,1.34,0.0784,109.3,28.3,0.463,303207,2768932,0,"和平東路一段１１９巷","華廈(10層以下)",44.0,46.2,-0.0194,-0.047,0.1107],[2773,2,0.48,-0.2083,94.6,20.6,-0.374,302942,2768887,0,"和平東路一段","住宅大樓(11層+)",43.0,45.8,-0.1433,-0.0286,-0.0894],[2774,1,3.22,-0.0518,101.9,21.8,-0.146,302980,2768893,0,"和平東路一段","住宅大樓(11層+)",41.0,25.5,-0.0441,0.0161,-0.0349],[2775,0,-1.6,0.327,158.5,25.8,0.622,303088,2769012,0,"金山南路二段","住宅大樓(11層+)",51.0,53.5,0.1293,0.0354,0.1486],[2776,0,0.67,0.3439,157.5,25.8,0.623,303088,2769012,0,"金山南路二段","住宅大樓(11層+)",51.0,39.6,0.1269,0.0693,0.1487],[2777,2,2.47,-0.2323,88.5,20.6,-0.376,302943,2768886,0,"和平東路一段","住宅大樓(11層+)",43.0,33.3,-0.1781,-0.0865,-0.0899],[2778,1,-2.45,-0.089,95.9,23.0,0.082,303099,2769130,1,"金山南路二段","住宅大樓(11層+)",39.0,32.0,-0.1571,-0.125,0.0196],[2779,1,-2.24,0.0887,115.6,23.0,0.08,303100,2769129,0,"金山南路二段","住宅大樓(11層+)",39.0,32.0,0.0155,0.0616,0.0191],[2780,0,-1.53,0.3791,167.7,25.8,0.623,303086,2769010,0,"金山南路二段","住宅大樓(11層+)",51.0,53.2,0.1793,0.0917,0.1488],[2781,1,-3.26,-0.0101,109.8,23.0,0.079,303100,2769129,0,"金山南路二段１３２巷","華廈(10層以下)",44.0,24.5,-0.0331,-0.0474,0.019],[2782,0,2.31,0.2262,138.4,24.6,0.542,303030,2768982,0,"和平東路一段８５巷","華廈(10層以下)",45.0,11.9,0.0662,0.0299,0.1294],[2783,0,-1.53,0.3729,166.6,25.8,0.623,303086,2769011,0,"金山南路二段","住宅大樓(11層+)",51.0,53.3,0.173,0.0852,0.1488],[2784,0,-1.52,0.3736,166.6,25.8,0.623,303085,2769011,0,"金山南路二段","住宅大樓(11層+)",51.0,53.5,0.1739,0.0855,0.1487],[2785,1,-1.89,-0.0306,93.0,23.3,0.027,303098,2769107,0,"金山南路二段","住宅大樓(11層+)",37.0,39.8,-0.074,-0.0905,0.0066],[2786,0,3.79,0.1104,118.1,27.7,0.409,303193,2768860,0,"和平東路一段","住宅大樓(11層+)",44.0,57.1,0.0188,0.0592,0.0978],[2787,0,-1.52,0.13,130.5,25.8,0.624,303088,2769011,0,"金山南路二段","住宅大樓(11層+)",51.0,53.5,-0.07,-0.1593,0.149],[2788,0,1.11,0.2937,139.5,27.9,0.644,303172,2768993,0,"金山南路二段２０３巷","華廈(10層以下)",45.0,52.1,0.1493,0.0529,0.1538],[2789,2,2.49,-0.145,102.4,20.6,-0.362,302944,2768889,0,"和平東路一段","住宅大樓(11層+)",43.0,32.2,-0.0975,-0.0095,-0.0864],[2790,0,-0.79,0.0134,99.8,24.2,0.56,303367,2769029,0,"潮州街","華廈(10層以下)",14.0,37.6,-0.1066,-0.1323,0.1338],[2791,1,-3.3,-0.0827,112.3,23.0,0.078,303100,2769128,0,"金山南路二段１３２巷","華廈(10層以下)",44.0,15.1,-0.1117,-0.1009,0.0185],[2792,0,1.43,0.3203,150.0,28.0,0.649,303158,2768991,0,"金山南路二段２０３巷","華廈(10層以下)",45.0,43.1,0.1679,0.0882,0.1551],[2793,0,-3.19,0.3043,152.9,22.3,0.418,303319,2769123,0,"麗水街","華廈(10層以下)",46.0,13.2,0.1866,0.0725,0.0999],[2794,2,0.43,-0.1534,105.4,20.6,-0.372,302943,2768887,0,"和平東路一段","住宅大樓(11層+)",43.0,45.0,-0.0901,0.0166,-0.0889],[2795,1,-2.49,-0.1697,93.0,23.0,0.077,303100,2769128,1,"金山南路二段","住宅大樓(11層+)",39.0,32.0,-0.2377,-0.2169,0.0184],[2796,0,3.38,0.1135,119.3,27.8,0.434,303231,2768861,0,"和平東路一段","住宅大樓(11層+)",44.0,61.7,0.0203,0.0531,0.1036],[2797,0,-3.15,0.3402,159.0,22.3,0.417,303315,2769120,0,"麗水街","華廈(10層以下)",46.0,13.2,0.2212,0.1119,0.0995],[2798,0,-2.18,-0.0555,110.9,25.8,0.624,303087,2769011,0,"金山南路二段","住宅大樓(11層+)",51.0,53.5,-0.2408,-0.3796,0.1489],[2799,0,-1.74,0.0155,121.8,25.8,0.622,303088,2769012,1,"金山南路二段","住宅大樓(11層+)",51.0,53.5,-0.1629,-0.2591,0.1485],[2800,0,-0.57,-0.0599,106.1,26.0,0.544,303163,2769038,0,"金山南路二段１８５巷","華廈(10層以下)",45.0,37.9,-0.1762,-0.1647,0.1299],[2801,1,-3.96,0.0775,116.4,23.0,0.08,303100,2769129,0,"金山南路二段","住宅大樓(11層+)",39.0,63.0,0.0356,0.0326,0.0191],[2802,0,2.61,0.2347,149.3,24.6,0.547,303030,2768980,0,"和平東路一段８５巷","華廈(10層以下)",45.0,11.9,0.0817,0.0308,0.1307],[2803,0,3.65,0.2483,136.3,28.0,0.648,303158,2768990,0,"金山南路二段２０３巷","華廈(10層以下)",45.0,54.2,0.1134,0.0271,0.1548],[2804,0,-4.27,0.1389,112.8,23.6,0.492,303331,2769066,0,"麗水街","華廈(10層以下)",44.0,65.6,0.0515,0.0692,0.1175],[2805,1,4.68,-0.0168,103.6,22.6,-0.115,302996,2768882,0,"和平東路一段","住宅大樓(11層+)",38.0,46.3,-0.0041,0.0025,-0.0274],[2806,1,4.73,-0.0358,100.5,22.7,-0.067,302995,2768894,0,"和平東路一段７５巷","住宅大樓(11層+)",38.0,48.8,-0.0334,-0.0356,-0.016],[2807,0,3.76,-0.0055,96.3,28.3,0.465,303212,2768930,0,"和平東路一段１１９巷","華廈(10層以下)",44.0,74.4,-0.0857,-0.134,0.111],[2808,0,1.74,-0.0357,106.1,28.3,0.461,303207,2768931,0,"和平東路一段１１９巷","華廈(10層以下)",44.0,43.6,-0.1292,-0.0877,0.1102],[2809,0,2.64,0.2814,156.7,24.6,0.542,303029,2768981,0,"和平東路一段８５巷","華廈(10層以下)",45.0,11.9,0.1285,0.0787,0.1296],[2810,2,0.15,-0.1053,89.1,22.5,-0.191,305567,2769483,0,"敦化南路二段１１巷","華廈(10層以下)",43.0,19.8,-0.0889,-0.0767,-0.0456],[2811,1,3.72,-0.1004,87.8,25.7,0.055,305539,2769612,0,"仁愛路四段１２２巷","華廈(10層以下)",36.0,24.3,-0.139,-0.1334,0.0131],[2812,1,2.29,0.1129,98.8,27.8,-0.121,305458,2769340,0,"敦化南路二段６３巷","住宅大樓(11層+)",37.0,64.6,0.0952,0.0459,-0.0288],[2813,1,3.54,-0.0453,86.5,27.3,-0.151,305473,2769361,1,"敦化南路二段５５巷","華廈(10層以下)",33.0,36.4,-0.0173,-0.0597,-0.036],[2814,0,-0.44,0.117,114.4,25.6,0.238,305423,2769552,0,"敦化南路二段","住宅大樓(11層+)",40.0,40.8,0.0111,0.0261,0.0568],[2815,1,-0.49,-0.0283,86.1,27.8,-0.01,305447,2769333,1,"敦化南路二段６３巷","住宅大樓(11層+)",37.0,78.6,-0.0431,-0.0552,-0.0023],[2816,1,6.06,0.035,105.0,25.8,0.052,305537,2769614,0,"仁愛路四段１２２巷","住宅大樓(11層+)",37.0,26.2,-0.0057,0.048,0.0125],[2817,1,3.42,-0.0417,90.2,22.3,0.04,305591,2769546,0,"信義路四段","住宅大樓(11層+)",33.0,37.7,-0.0677,-0.0271,0.0097],[2818,1,4.33,0.0108,92.4,24.6,-0.027,305492,2769544,0,"信義路四段","住宅大樓(11層+)",32.0,42.3,0.008,0.0579,-0.0064],[2819,0,2.52,0.1752,106.3,28.2,0.329,305339,2769348,0,"敦化南路二段","住宅大樓(11層+)",7.0,42.1,0.0772,0.0778,0.0785],[2820,1,1.01,0.1639,112.5,25.5,0.023,305487,2769595,0,"信義路四段","住宅大樓(11層+)",40.0,50.0,0.1011,0.0873,0.0054],[2821,1,5.94,-0.077,94.0,25.8,0.051,305536,2769615,1,"仁愛路四段１２２巷","住宅大樓(11層+)",37.0,24.8,-0.1151,-0.0692,0.0123],[2822,1,-1.43,0.0047,100.4,25.5,0.023,305487,2769595,0,"信義路四段","住宅大樓(11層+)",40.0,58.1,-0.0388,0.0105,0.0054],[2823,0,-0.99,0.1834,103.9,26.1,0.522,305337,2769469,0,"敦化南路二段","住宅大樓(11層+)",42.0,57.8,0.0265,-0.0558,0.1246],[2824,1,5.99,0.1201,117.4,25.8,0.052,305537,2769615,0,"仁愛路四段１２２巷","住宅大樓(11層+)",37.0,20.1,0.0779,0.1275,0.0124],[2825,0,2.16,0.0912,110.0,28.2,0.336,305334,2769353,0,"敦化南路二段","住宅大樓(11層+)",7.0,15.0,-0.0162,0.0329,0.0803],[2826,1,3.69,-0.0518,86.5,27.5,-0.147,305476,2769354,0,"敦化南路二段５５巷","華廈(10層以下)",33.0,34.9,-0.0255,-0.0646,-0.035],[2827,1,3.35,0.0305,94.8,27.0,-0.142,305493,2769359,0,"敦化南路二段５５巷","華廈(10層以下)",33.0,33.2,0.0545,0.0203,-0.034],[2828,0,3.06,-0.0692,98.6,28.2,0.328,305341,2769349,0,"敦化南路二段","住宅大樓(11層+)",7.0,16.0,-0.1592,-0.1028,0.0784],[2829,0,3.14,-0.0287,102.9,28.2,0.337,305333,2769353,0,"敦化南路二段","住宅大樓(11層+)",7.0,16.5,-0.1233,-0.0617,0.0804],[2830,0,3.34,0.1129,120.2,28.2,0.329,305339,2769349,0,"敦化南路二段","住宅大樓(11層+)",7.0,15.2,0.015,0.0913,0.0786],[2831,1,2.26,0.0198,90.1,25.4,0.027,305467,2769591,0,"信義路四段","住宅大樓(11層+)",29.0,58.3,-0.0107,-0.0314,0.0066],[2832,0,0.02,0.1972,120.4,25.4,0.54,305346,2769538,0,"敦化南路二段","住宅大樓(11層+)",42.0,45.9,0.0312,0.0438,0.129],[2833,0,3.52,0.1317,115.3,28.2,0.336,305334,2769353,0,"敦化南路二段","住宅大樓(11層+)",7.0,29.4,0.0354,0.0878,0.0802],[2834,0,6.13,0.0638,116.5,23.4,0.222,305610,2769599,0,"信義路四段","住宅大樓(11層+)",27.0,19.0,-0.0042,0.0339,0.053],[2835,1,0.03,-0.3974,77.5,24.8,-0.17,305538,2769417,0,"敦化南路二段１１巷","華廈(10層以下)",43.0,16.3,-0.3548,-0.2581,-0.0406],[2836,1,5.37,-0.0381,95.0,26.4,0.05,305513,2769639,0,"仁愛路四段１２２巷","華廈(10層以下)",32.0,32.9,-0.0575,-0.0298,0.0119],[2837,0,6.33,-0.0656,88.2,23.9,0.251,305609,2769617,0,"信義路四段","住宅大樓(11層+)",38.0,51.1,-0.1341,-0.0211,0.0599],[2838,0,2.82,-0.1037,97.2,28.2,0.337,305333,2769353,0,"敦化南路二段","住宅大樓(11層+)",7.0,14.9,-0.2046,-0.1488,0.0805],[2839,1,6.81,0.0083,104.9,25.8,0.051,305537,2769612,0,"仁愛路四段１２２巷","住宅大樓(11層+)",37.0,36.1,-0.0214,0.0444,0.0121],[2840,1,2.19,0.0346,110.0,24.8,-0.17,305537,2769416,0,"敦化南路二段１１巷","華廈(10層以下)",43.0,18.2,0.0569,0.0557,-0.0406],[2841,0,3.12,0.1247,119.5,28.2,0.328,305340,2769347,0,"敦化南路二段","住宅大樓(11層+)",7.0,21.8,0.0234,0.0792,0.0783],[2842,0,2.6,0.0046,111.5,24.3,0.487,305288,2769550,0,"信義路四段","住宅大樓(11層+)",42.0,13.5,-0.1297,-0.077,0.1164],[2843,0,2.77,0.0121,109.4,28.2,0.335,305334,2769352,1,"敦化南路二段","住宅大樓(11層+)",7.0,13.8,-0.0877,-0.0322,0.0801],[2844,0,3.12,0.1969,128.8,28.2,0.335,305333,2769351,0,"敦化南路二段","住宅大樓(11層+)",7.0,21.3,0.0928,0.1507,0.08],[2845,1,1.74,0.0046,94.8,25.4,0.049,305450,2769595,0,"信義路四段","住宅大樓(11層+)",29.0,45.8,-0.0417,-0.0799,0.0116],[2846,0,5.83,0.1182,124.3,23.4,0.218,305610,2769597,0,"信義路四段","住宅大樓(11層+)",27.0,19.0,0.0454,0.0655,0.052],[2847,1,0.68,-0.1749,82.5,26.2,0.042,305513,2769620,0,"信義路四段","住宅大樓(11層+)",40.0,79.4,-0.2138,-0.1612,0.0101],[2848,0,3.05,-0.0623,98.7,28.2,0.33,305339,2769349,0,"敦化南路二段","住宅大樓(11層+)",7.0,22.1,-0.1621,-0.1113,0.0787],[2849,0,2.7,0.2727,130.9,25.7,0.614,305340,2769516,0,"敦化南路二段","華廈(10層以下)",17.0,27.1,0.1301,0.1243,0.1466],[2850,1,3.77,0.0551,113.8,27.0,-0.142,305493,2769359,1,"敦化南路二段５５巷","華廈(10層以下)",33.0,13.2,0.0801,0.0807,-0.034],[2851,0,5.35,0.0631,98.0,26.0,0.141,305558,2769659,0,"安和路一段１１２巷","華廈(10層以下)",36.0,53.0,0.0159,0.066,0.0337],[2852,0,2.89,-0.0076,104.7,28.2,0.335,305334,2769352,0,"敦化南路二段","住宅大樓(11層+)",7.0,19.9,-0.1067,-0.0596,0.0801],[2853,1,0.26,0.0009,101.9,25.7,0.061,305540,2769614,0,"仁愛路四段１５１巷","住宅大樓(11層+)",43.0,54.8,-0.0464,0.0162,0.0145],[2854,0,2.63,0.1313,119.8,28.0,0.332,305342,2769354,0,"敦化南路二段","住宅大樓(11層+)",7.0,19.9,0.0359,0.0778,0.0794],[2855,0,2.59,-0.0328,113.3,24.3,0.483,305289,2769552,0,"信義路四段","住宅大樓(11層+)",43.0,13.5,-0.1697,-0.0985,0.1154],[2856,0,3.0,0.1137,127.1,28.2,0.336,305332,2769352,0,"敦化南路二段","住宅大樓(11層+)",7.0,16.4,0.0078,0.0989,0.0803],[2857,1,6.68,0.0395,119.8,25.8,0.051,305537,2769613,0,"仁愛路四段１２２巷","住宅大樓(11層+)",37.0,24.8,0.0046,0.0726,0.0122],[2858,1,-0.61,0.0236,126.2,24.7,-0.17,305539,2769420,0,"安和路二段３２巷","華廈(10層以下)",52.0,20.2,0.0498,0.1468,-0.0405],[2859,0,0.14,0.2305,122.6,26.1,0.516,305336,2769464,0,"敦化南路二段","住宅大樓(11層+)",42.0,62.7,0.0711,0.0363,0.1233],[2860,0,3.16,-0.0294,104.9,28.2,0.336,305333,2769353,0,"敦化南路二段","住宅大樓(11層+)",8.0,28.6,-0.1344,-0.0621,0.0804],[2861,0,2.69,0.0781,121.4,28.2,0.334,305335,2769351,0,"敦化南路二段","住宅大樓(11層+)",8.0,16.5,-0.0213,0.0521,0.0797],[2862,0,1.07,0.0527,120.0,28.2,0.336,305332,2769352,0,"大安路二段","住宅大樓(11層+)",47.0,12.7,-0.0742,-0.0901,0.0803],[2863,1,6.48,0.0262,123.2,25.8,0.056,305538,2769615,0,"仁愛路四段１２２巷","住宅大樓(11層+)",37.0,14.5,-0.011,0.045,0.0134],[2864,0,-1.16,0.1372,121.7,27.3,0.394,305334,2769399,1,"敦化南路二段","住宅大樓(11層+)",42.0,72.1,0.0182,0.0696,0.0942],[2865,0,2.8,-0.0847,105.0,28.2,0.335,305335,2769352,0,"敦化南路二段","住宅大樓(11層+)",8.0,13.8,-0.1889,-0.1014,0.0799],[2866,0,2.9,0.0399,115.2,28.2,0.335,305334,2769352,0,"敦化南路二段","住宅大樓(11層+)",8.0,21.2,-0.0624,0.0116,0.0801],[2867,1,4.21,-0.1721,88.0,27.0,-0.141,305492,2769358,0,"敦化南路二段５５巷","華廈(10層以下)",33.0,33.8,-0.148,-0.1443,-0.0337],[2868,0,-2.55,0.1877,137.6,25.4,0.536,305347,2769538,0,"敦化南路一段","住宅大樓(11層+)",47.0,40.7,0.0379,0.0777,0.128],[2869,0,3.06,0.0419,119.3,28.2,0.336,305335,2769353,0,"敦化南路二段","住宅大樓(11層+)",8.0,16.4,-0.0499,0.02,0.0803],[2870,0,2.89,0.0237,119.8,24.3,0.481,305296,2769557,0,"信義路四段","住宅大樓(11層+)",43.0,17.5,-0.1019,-0.0317,0.1149],[2871,0,3.08,-0.153,100.1,28.2,0.336,305334,2769352,0,"敦化南路二段","住宅大樓(11層+)",8.0,12.8,-0.2476,-0.1667,0.0802],[2872,1,-0.43,-0.063,117.0,24.7,-0.171,305537,2769421,0,"安和路二段３２巷","華廈(10層以下)",52.0,20.0,-0.0236,0.0121,-0.0408],[2873,0,3.5,0.1459,126.7,28.2,0.335,305333,2769351,0,"敦化南路二段","住宅大樓(11層+)",8.0,29.4,0.0506,0.1149,0.0801],[2874,1,-0.25,0.0037,124.4,24.7,-0.17,305537,2769420,0,"安和路二段３２巷","華廈(10層以下)",52.0,22.9,0.0401,0.081,-0.0407],[2875,1,6.04,-0.0752,96.6,25.4,0.024,305463,2769595,0,"信義路四段","住宅大樓(11層+)",35.0,45.5,-0.0818,-0.0151,0.0057],[2876,0,0.32,0.0905,107.7,26.1,0.516,305336,2769464,1,"敦化南路二段","住宅大樓(11層+)",42.0,62.7,-0.056,-0.1051,0.1233],[2877,1,2.07,0.0723,125.0,24.8,-0.17,305537,2769418,0,"安和路二段３２巷","華廈(10層以下)",52.0,17.0,0.0947,0.0536,-0.0406],[2878,1,5.47,-0.0172,105.2,26.4,0.057,305518,2769638,0,"仁愛路四段１２２巷","華廈(10層以下)",32.0,32.9,-0.0378,-0.0229,0.0137],[2879,0,1.13,0.1194,112.6,26.6,0.474,305343,2769436,0,"敦化南路二段","住宅大樓(11層+)",35.0,46.2,-0.0157,-0.0673,0.1131],[2880,1,-0.21,-0.0341,119.3,24.8,-0.169,305539,2769416,0,"安和路二段３２巷","華廈(10層以下)",52.0,23.3,0.0032,0.0361,-0.0403],[2881,0,1.22,0.1127,115.0,27.3,0.396,305333,2769400,0,"敦化南路二段","住宅大樓(11層+)",42.0,61.6,-0.0092,-0.0512,0.0945],[2882,2,1.3,-0.113,86.4,21.0,-0.185,303509,2768002,0,"羅斯福路三段","住宅大樓(11層+)",40.0,33.6,-0.0904,0.01,-0.0441],[2883,1,-2.49,0.2012,126.7,20.3,-0.102,303544,2768060,0,"羅斯福路三段２６９巷","華廈(10層以下)",51.0,9.5,0.1933,0.0608,-0.0244],[2884,2,-6.19,-0.2233,87.3,18.0,-0.221,303586,2767918,0,"羅斯福路三段","住宅大樓(11層+)",47.0,24.9,-0.1763,-0.0889,-0.0527],[2885,1,-8.28,-0.0986,86.3,18.1,-0.17,303619,2767943,0,"羅斯福路三段２８３巷","華廈(10層以下)",45.0,46.9,-0.0546,-0.1089,-0.0407],[2886,2,1.15,-0.2532,78.0,21.0,-0.184,303509,2768002,0,"羅斯福路三段","住宅大樓(11層+)",40.0,24.4,-0.2325,-0.1485,-0.044],[2887,2,-2.5,-0.0711,92.7,20.3,-0.187,303530,2767980,0,"羅斯福路三段","住宅大樓(11層+)",47.0,48.3,-0.0302,0.0694,-0.0447],[2888,1,-2.07,0.0886,110.4,20.4,-0.113,303538,2768060,0,"羅斯福路三段２６９巷","華廈(10層以下)",51.0,16.9,0.0811,-0.0259,-0.027],[2889,2,-5.91,-0.2527,83.5,18.1,-0.222,303583,2767915,0,"羅斯福路三段","住宅大樓(11層+)",46.0,30.8,-0.2055,-0.1033,-0.0531],[2890,2,-5.72,-0.1109,89.8,18.1,-0.222,303584,2767916,0,"羅斯福路三段","住宅大樓(11層+)",46.0,46.9,-0.0592,0.0473,-0.053],[2891,2,-5.55,-0.0205,92.5,18.1,-0.221,303585,2767917,0,"羅斯福路三段","住宅大樓(11層+)",46.0,60.7,0.0349,0.1455,-0.0529],[2892,2,-0.32,-0.1677,87.3,20.3,-0.188,303529,2767978,0,"羅斯福路三段","住宅大樓(11層+)",47.0,21.5,-0.1512,-0.0574,-0.045],[2893,1,5.51,0.1181,108.5,29.4,-0.091,303796,2768041,0,"溫州街","華廈(10層以下)",21.0,18.0,0.1321,0.0718,-0.0218],[2894,1,-0.1,-0.07,81.8,25.9,-0.09,303757,2767926,0,"羅斯福路三段２８３巷","華廈(10層以下)",28.0,60.1,-0.0303,-0.0851,-0.0215],[2895,1,2.76,0.1377,112.4,25.9,-0.088,303718,2768060,0,"溫州街７４巷","華廈(10層以下)",20.0,16.6,0.1496,0.0762,-0.0209],[2896,2,-1.75,-0.183,97.8,20.3,-0.186,303531,2767980,0,"羅斯福路三段","住宅大樓(11層+)",47.0,24.9,-0.1383,-0.0482,-0.0445],[2897,1,4.07,0.08,112.9,26.4,-0.088,303730,2768054,0,"溫州街７４巷","華廈(10層以下)",20.0,15.8,0.1044,0.0481,-0.021],[2898,1,1.0,0.063,111.4,23.0,-0.035,303674,2768040,0,"羅斯福路三段２８３巷","華廈(10層以下)",21.0,15.8,0.076,0.0113,-0.0082],[2899,2,-1.46,-0.1081,95.2,20.3,-0.188,303529,2767978,0,"羅斯福路三段","住宅大樓(11層+)",47.0,48.3,-0.0563,0.0652,-0.0449],[2900,1,4.14,0.099,115.5,26.4,-0.087,303731,2768054,0,"溫州街７４巷","華廈(10層以下)",20.0,15.8,0.1215,0.0701,-0.0209],[2901,1,1.08,0.0951,115.8,22.6,-0.009,303653,2768059,0,"羅斯福路三段２８３巷","華廈(10層以下)",21.0,15.8,0.0981,0.0469,-0.0021],[2902,1,-1.1,0.0726,115.1,20.4,-0.112,303538,2768062,0,"羅斯福路三段２６９巷","華廈(10層以下)",51.0,17.4,0.0777,-0.0112,-0.0269],[2903,1,4.14,-0.2821,72.8,26.4,-0.086,303731,2768052,0,"溫州街７４巷","華廈(10層以下)",20.0,37.1,-0.2605,-0.2819,-0.0205],[2904,1,-3.32,-0.0619,96.1,17.6,-0.167,303623,2767875,0,"羅斯福路三段","住宅大樓(11層+)",32.0,30.5,-0.0221,0.0698,-0.0399],[2905,1,-1.92,0.4041,127.5,21.8,0.02,303651,2768040,0,"羅斯福路三段２８３巷","無電梯公寓",18.0,31.4,0.3674,0.3341,0.0049],[2906,1,-3.8,0.0175,123.5,20.4,-0.114,303538,2768059,0,"羅斯福路三段２６９巷","華廈(10層以下)",51.0,11.3,0.0279,-0.1061,-0.0272],[2907,1,3.81,0.1321,120.4,26.4,-0.088,303730,2768055,0,"溫州街７４巷","華廈(10層以下)",20.0,15.8,0.15,0.0801,-0.0211],[2908,1,-0.2,0.0748,115.0,22.7,-0.049,303710,2767980,0,"溫州街７４巷","華廈(10層以下)",21.0,13.7,0.0841,-0.0101,-0.0118],[2909,2,2.93,-0.177,77.6,21.2,-0.184,303490,2768023,0,"羅斯福路三段","住宅大樓(11層+)",41.0,60.4,-0.1426,0.0033,-0.0439],[2910,1,-3.34,-0.1556,85.7,17.8,-0.159,303635,2767861,0,"羅斯福路三段","住宅大樓(11層+)",34.0,34.9,-0.1171,-0.0293,-0.0379],[2911,1,-3.26,-0.1619,81.5,17.6,-0.162,303631,2767876,0,"羅斯福路三段","住宅大樓(11層+)",32.0,45.0,-0.118,-0.0361,-0.0386],[2912,2,-2.03,-0.303,93.8,20.4,-0.191,303527,2767977,0,"羅斯福路三段","住宅大樓(11層+)",47.0,20.8,-0.2652,-0.195,-0.0456],[2913,1,1.25,-0.2242,83.5,20.5,-0.135,303519,2768103,0,"辛亥路一段","華廈(10層以下)",15.0,34.7,-0.1996,-0.2075,-0.0322],[2914,1,3.78,-0.0186,111.6,26.4,-0.086,303731,2768053,0,"溫州街７４巷","華廈(10層以下)",21.0,11.4,-0.0069,-0.0803,-0.0206],[2915,1,-2.86,-0.0587,110.5,18.4,-0.151,303656,2767846,0,"羅斯福路三段","住宅大樓(11層+)",35.0,12.8,-0.0366,0.0842,-0.0361],[2916,2,-1.78,-0.2314,80.4,18.3,-0.233,303579,2767927,1,"羅斯福路三段","住宅大樓(11層+)",34.0,46.8,-0.1769,-0.0729,-0.0557],[2917,1,-3.76,0.2156,158.8,20.4,-0.112,303539,2768061,0,"羅斯福路三段２６９巷","華廈(10層以下)",51.0,11.3,0.2227,0.0938,-0.0268],[2918,1,1.31,0.1765,135.4,24.2,-0.054,303725,2767999,0,"溫州街７４巷","華廈(10層以下)",21.0,11.4,0.1833,0.0944,-0.013],[2919,2,-1.51,-0.19,90.1,18.3,-0.233,303578,2767921,0,"羅斯福路三段","住宅大樓(11層+)",34.0,34.9,-0.1328,-0.0609,-0.0557],[2920,1,6.38,0.1477,130.0,29.1,-0.09,303792,2768039,0,"溫州街","華廈(10層以下)",21.0,16.6,0.1725,0.0882,-0.0215],[2921,1,-1.14,0.3064,163.7,20.4,-0.103,303544,2768065,0,"羅斯福路三段２６９巷","華廈(10層以下)",51.0,9.2,0.3065,0.1564,-0.0246],[2922,1,4.09,0.0248,116.0,26.4,-0.088,303730,2768054,0,"溫州街７４巷","華廈(10層以下)",21.0,15.8,0.0492,-0.05,-0.021],[2923,1,1.07,0.0556,119.9,23.0,-0.036,303675,2768040,0,"羅斯福路三段２８３巷","華廈(10層以下)",21.0,15.8,0.0696,-0.0388,-0.0087],[2924,1,1.77,-0.0809,89.9,18.9,-0.149,303666,2767835,0,"羅斯福路三段","華廈(10層以下)",6.0,49.2,0.0129,0.0032,-0.0355],[2925,1,1.8,-0.0922,87.7,18.9,-0.149,303666,2767834,0,"羅斯福路三段","華廈(10層以下)",6.0,52.2,0.0024,-0.0097,-0.0355],[2926,1,-1.16,0.2924,159.9,20.4,-0.104,303543,2768064,0,"羅斯福路三段２６９巷","華廈(10層以下)",51.0,10.9,0.2943,0.1459,-0.0249],[2927,0,-4.63,-0.0133,106.6,22.1,0.259,304537,2768811,0,"和平東路二段１０７巷","華廈(10層以下)",47.0,17.4,-0.0831,-0.0944,0.0618],[2928,2,-0.63,-0.1252,99.8,20.7,-0.336,304663,2768732,0,"和平東路二段１７５巷","華廈(10層以下)",47.0,22.6,-0.0266,-0.111,-0.0802],[2929,0,-4.17,-0.105,90.6,22.1,0.268,304537,2768807,0,"和平東路二段１０７巷","華廈(10層以下)",47.0,35.6,-0.1764,-0.1742,0.064],[2930,0,-2.26,0.1684,120.2,22.1,0.262,304536,2768809,0,"和平東路二段１０７巷","華廈(10層以下)",47.0,12.3,0.081,0.1045,0.0627],[2931,0,-2.84,0.4145,155.3,21.5,0.289,304548,2768772,0,"和平東路二段１０７巷","華廈(10層以下)",48.0,7.8,0.3209,0.3062,0.0691],[2932,2,0.34,-0.2335,78.6,20.5,-0.456,304660,2768644,0,"和平東路二段","住宅大樓(11層+)",38.0,25.4,-0.1449,-0.1857,-0.1089],[2933,2,-2.38,-0.2498,75.0,19.1,-0.192,304653,2768819,0,"瑞安街１３５巷","華廈(10層以下)",37.0,40.0,-0.2049,-0.1571,-0.0459],[2934,2,-2.71,-0.0733,86.9,19.7,-0.202,304731,2768767,0,"和平東路二段１７５巷","華廈(10層以下)",43.0,71.0,-0.015,-0.0499,-0.0482],[2935,2,0.41,-0.1276,106.1,20.7,-0.337,304663,2768732,0,"和平東路二段１７５巷","華廈(10層以下)",47.0,22.6,-0.018,-0.0867,-0.0805],[2936,2,0.53,-0.1029,100.1,20.7,-0.333,304662,2768731,0,"和平東路二段１７５巷","華廈(10層以下)",47.0,40.6,0.0138,-0.0483,-0.0797],[2937,2,5.32,-0.0004,90.0,20.6,-0.48,304693,2768690,0,"和平東路二段","華廈(10層以下)",16.0,64.3,0.1553,0.1302,-0.1146],[2938,2,2.86,0.0881,124.0,20.7,-0.334,304662,2768731,0,"和平東路二段１７５巷","華廈(10層以下)",47.0,17.7,0.1786,0.1501,-0.0798],[2939,2,-2.29,-0.3281,77.3,20.6,-0.507,304707,2768687,0,"和平東路二段２６５巷","住宅大樓(11層+)",39.0,33.0,-0.2583,-0.1415,-0.1212],[2940,2,-1.9,-0.2183,79.8,20.5,-0.438,304642,2768653,0,"和平東路二段９６巷","華廈(10層以下)",43.0,57.3,-0.103,-0.1007,-0.1045],[2941,2,1.21,-0.1413,88.2,20.6,-0.298,304661,2768747,0,"和平東路二段９０巷","住宅大樓(11層+)",35.0,36.1,-0.0729,-0.0989,-0.0712],[2942,2,2.13,-0.0926,96.0,20.4,-0.53,304736,2768684,0,"和平東路二段","住宅大樓(11層+)",37.0,31.4,0.0167,-0.007,-0.1265],[2943,2,3.74,-0.0396,91.7,19.9,-0.426,304745,2768712,1,"和平東路二段１７５巷","華廈(10層以下)",40.0,51.0,0.0808,-0.0204,-0.1017],[2944,2,0.11,0.0538,128.5,20.7,-0.336,304663,2768732,0,"和平東路二段１７５巷","華廈(10層以下)",47.0,22.6,0.1576,0.0818,-0.0804],[2945,2,1.21,-0.1263,90.1,20.5,-0.456,304661,2768645,0,"和平東路二段","住宅大樓(11層+)",38.0,35.9,-0.0296,-0.0565,-0.1089],[2946,2,0.88,0.0882,130.7,20.5,-0.458,304657,2768646,0,"和平東路二段","住宅大樓(11層+)",38.0,11.1,0.1774,0.1134,-0.1094],[2947,0,-3.86,0.2122,154.1,22.1,0.257,304538,2768812,0,"和平東路二段１０７巷","華廈(10層以下)",47.0,14.1,0.1429,0.1236,0.0615],[2948,0,-1.47,0.2799,154.0,22.1,0.262,304537,2768810,0,"和平東路二段１０７巷","華廈(10層以下)",47.0,10.5,0.1933,0.2088,0.0626],[2949,1,-1.33,0.0585,121.3,20.7,-0.111,304622,2768745,0,"和平東路二段１０７巷","華廈(10層以下)",29.0,12.9,0.0755,0.0782,-0.0265],[2950,2,4.6,-0.2988,80.0,20.7,-0.46,304686,2768696,0,"和平東路二段","華廈(10層以下)",16.0,36.6,-0.1618,-0.2178,-0.1099],[2951,2,0.01,0.0016,127.8,20.7,-0.333,304662,2768732,0,"和平東路二段１７５巷","華廈(10層以下)",47.0,22.6,0.1052,0.0032,-0.0794],[2952,1,0.87,0.1276,117.4,20.6,-0.099,304622,2768748,0,"和平東路二段","住宅大樓(11層+)",38.0,45.2,0.1446,0.122,-0.0237],[2953,0,-1.21,0.2565,152.6,22.1,0.259,304536,2768811,0,"和平東路二段１０７巷","華廈(10層以下)",47.0,10.5,0.1818,0.1682,0.0618],[2954,2,1.63,-0.1355,92.5,20.5,-0.456,304660,2768643,0,"和平東路二段","住宅大樓(11層+)",38.0,43.4,-0.0294,0.0031,-0.1089],[2955,2,2.26,-0.0891,109.0,20.4,-0.517,304732,2768684,0,"和平東路二段","住宅大樓(11層+)",37.0,18.5,0.0222,-0.0229,-0.1236],[2956,2,-2.39,-0.1125,93.0,19.1,-0.192,304653,2768820,0,"瑞安街１３５巷","華廈(10層以下)",37.0,40.0,-0.0651,-0.0988,-0.0459],[2957,2,-1.03,0.013,103.9,19.4,-0.175,304722,2768788,0,"和平東路二段１７５巷","華廈(10層以下)",41.0,47.2,0.0489,0.0279,-0.0419],[2958,0,2.18,0.0909,111.6,16.6,0.989,303381,2769574,0,"金山南路二段１３巷","華廈(10層以下)",1.0,14.2,-0.124,0.0878,0.2363],[2959,0,-2.04,0.2694,128.8,17.7,0.93,303329,2769615,0,"信義路二段","住宅大樓(11層+)",46.0,53.6,0.0595,-0.0088,0.2221],[2960,0,-0.78,0.0831,116.1,17.9,0.906,303314,2769618,0,"信義路二段","住宅大樓(11層+)",44.0,13.2,-0.1668,-0.0507,0.2164],[2961,0,-4.23,0.2916,136.9,17.7,0.929,303328,2769614,1,"信義路二段","住宅大樓(11層+)",46.0,65.0,0.0978,0.0702,0.2218],[2962,0,-4.29,0.1705,122.3,17.7,0.929,303328,2769615,0,"信義路二段","住宅大樓(11層+)",46.0,62.8,-0.0232,-0.0447,0.222],[2963,0,-2.64,0.2813,155.8,17.7,0.925,303327,2769616,0,"信義路二段","住宅大樓(11層+)",50.0,43.9,0.0558,0.0642,0.221],[2964,0,-3.45,0.2505,138.5,17.7,0.927,303328,2769616,0,"信義路二段","住宅大樓(11層+)",46.0,65.0,0.0743,0.048,0.2214],[2965,0,-3.4,0.3445,154.0,17.7,0.926,303327,2769615,0,"信義路二段","住宅大樓(11層+)",46.0,62.8,0.166,0.1529,0.2211],[2966,0,1.43,-0.1049,94.9,17.7,0.93,303329,2769616,0,"信義路二段","住宅大樓(11層+)",17.0,30.0,-0.3271,-0.2107,0.2223],[2967,0,-3.11,0.3934,163.8,17.7,0.929,303328,2769616,0,"信義路二段","住宅大樓(11層+)",46.0,62.8,0.2069,0.2121,0.2218],[2968,0,0.13,0.0937,127.0,17.9,0.898,303309,2769618,0,"信義路二段","住宅大樓(11層+)",44.0,13.2,-0.1523,-0.02,0.2145],[2969,0,-3.56,0.2827,153.1,17.7,0.932,303329,2769614,0,"信義路二段","住宅大樓(11層+)",46.0,65.4,0.0931,0.048,0.2225],[2970,0,-2.9,0.2906,155.0,18.2,0.792,303270,2769625,1,"信義路二段","住宅大樓(11層+)",46.0,63.3,0.1368,0.0851,0.1892],[2971,0,-3.05,0.1933,143.9,17.7,0.924,303326,2769615,1,"信義路二段","住宅大樓(11層+)",46.0,65.0,0.01,-0.0778,0.2208],[2972,0,-2.49,0.2798,156.5,18.2,0.799,303272,2769627,0,"信義路二段","住宅大樓(11層+)",46.0,63.3,0.1315,0.0274,0.1909],[2973,0,4.0,0.1883,129.2,17.2,0.998,303363,2769575,0,"金山南路二段１３巷","華廈(10層以下)",1.0,35.0,-0.0087,0.0665,0.2384],[2974,0,0.45,0.0851,135.2,17.9,0.896,303308,2769617,0,"信義路二段","住宅大樓(11層+)",44.0,12.7,-0.1533,-0.0963,0.214],[2975,2,-1.16,-0.2235,80.4,24.4,-0.644,303945,2770786,0,"八德路二段１０巷","華廈(10層以下)",43.0,36.0,-0.075,-0.0277,-0.1538],[2976,2,11.63,-0.4089,62.5,36.3,-0.878,306353,2767922,0,"和平東路三段","住宅大樓(11層+)",45.0,61.2,-0.2371,0.0193,-0.2097],[2977,2,14.79,-0.6015,57.7,40.1,-0.943,306360,2767894,0,"和平東路三段","住宅大樓(11層+)",45.0,33.1,-0.4176,-0.2058,-0.2253],[2978,2,11.53,-0.308,69.7,36.3,-0.878,306352,2767922,0,"和平東路三段","住宅大樓(11層+)",45.0,58.2,-0.1342,0.1122,-0.2096],[2979,2,12.34,-0.2271,90.0,36.3,-0.877,306353,2767922,0,"和平東路三段","住宅大樓(11層+)",45.0,33.8,-0.0524,0.1855,-0.2096],[2980,2,23.16,-0.2758,80.9,43.4,-1.575,306444,2767884,0,"和平東路三段","華廈(10層以下)",40.0,20.8,0.0821,0.2018,-0.3761],[2981,2,23.98,-0.4483,62.9,44.0,-1.517,306426,2767873,0,"和平東路三段４１６巷","華廈(10層以下)",40.0,42.1,-0.1066,-0.0337,-0.3624],[2982,2,18.11,-0.1644,94.5,40.1,-0.944,306357,2767893,0,"和平東路三段","住宅大樓(11層+)",45.0,21.2,-0.0022,0.0872,-0.2255],[2983,2,17.82,-0.1526,94.3,40.1,-0.948,306359,2767893,0,"和平東路三段","住宅大樓(11層+)",45.0,21.2,0.0189,0.0865,-0.2263],[2984,2,23.24,-0.2898,70.5,45.7,-1.662,306439,2767849,0,"和平東路三段４１６巷","無電梯公寓",40.0,29.4,0.0447,0.1607,-0.3971],[2985,2,20.12,-0.0418,107.5,40.2,-1.042,306308,2767888,0,"臥龍街","華廈(10層以下)",38.0,22.3,0.1815,0.3013,-0.249],[2986,2,14.25,-0.1171,103.5,36.3,-0.878,306350,2767923,0,"和平東路三段","住宅大樓(11層+)",45.0,21.3,0.0331,0.0854,-0.2097],[2987,2,17.98,-0.502,68.4,40.2,-1.04,306307,2767889,0,"臥龍街","華廈(10層以下)",38.0,40.4,-0.2607,0.0159,-0.2485],[2988,2,18.37,-0.1467,102.7,40.1,-0.948,306358,2767893,0,"和平東路三段","住宅大樓(11層+)",45.0,21.3,0.0257,0.0826,-0.2265],[2989,2,1.93,-0.1157,82.2,22.9,-0.383,304543,2770414,0,"忠孝東路三段２４８巷","住宅大樓(11層+)",41.0,43.8,-0.0389,0.0348,-0.0915],[2990,2,-6.2,-0.2342,84.1,18.6,-0.424,304636,2770432,0,"忠孝東路三段２４８巷","華廈(10層以下)",48.0,26.0,-0.152,0.0053,-0.1013],[2991,2,2.51,-0.3627,68.9,25.0,-0.402,304343,2770485,0,"忠孝東路三段","住宅大樓(11層+)",41.0,27.1,-0.2924,-0.1812,-0.0961],[2992,2,2.13,-0.1445,82.2,24.5,-0.385,304413,2770482,0,"忠孝東路三段","住宅大樓(11層+)",41.0,33.5,-0.064,0.0094,-0.092],[2993,2,-2.02,-0.1421,81.0,19.7,-0.425,304634,2770415,0,"忠孝東路三段２４８巷","華廈(10層以下)",36.0,34.3,-0.0652,-0.0025,-0.1014],[2994,2,3.39,-0.0629,89.8,25.9,-0.407,304353,2770431,0,"建國南路一段１７５巷","住宅大樓(11層+)",41.0,33.4,0.0136,0.1115,-0.0972],[2995,2,1.66,-0.2187,77.0,23.8,-0.379,304450,2770472,0,"忠孝東路三段","住宅大樓(11層+)",41.0,32.6,-0.1407,-0.0622,-0.0906],[2996,2,2.58,-0.1527,84.6,25.0,-0.394,304384,2770478,0,"忠孝東路三段","住宅大樓(11層+)",41.0,27.1,-0.0792,0.0174,-0.094],[2997,1,4.36,0.0179,85.1,22.3,-0.152,304496,2770558,0,"忠孝東路三段２１７巷","華廈(10層以下)",1.0,53.1,0.1053,0.1627,-0.0363],[2998,2,-1.51,0.1675,114.6,19.3,-0.424,304635,2770420,0,"忠孝東路三段２４８巷","華廈(10層以下)",36.0,38.2,0.262,0.3135,-0.1014],[2999,2,2.95,-0.1433,85.7,23.5,-0.406,304667,2770362,0,"忠孝東路三段２４８巷","華廈(10層以下)",36.0,34.0,-0.0585,0.013,-0.097],[3000,2,4.36,-0.0904,92.8,25.9,-0.407,304353,2770431,0,"建國南路一段１７５巷","住宅大樓(11層+)",41.0,33.4,-0.0013,0.1032,-0.0972],[3001,2,4.46,-0.4133,67.3,25.9,-0.404,304371,2770432,0,"建國南路一段１７５巷","住宅大樓(11層+)",41.0,33.5,-0.3247,-0.2218,-0.0964],[3002,2,2.72,-0.054,91.7,21.9,-0.415,304602,2770400,0,"忠孝東路三段２４８巷","住宅大樓(11層+)",41.0,48.6,0.0399,0.107,-0.0992],[3003,2,3.34,-0.1178,89.9,25.0,-0.402,304342,2770486,0,"忠孝東路三段","住宅大樓(11層+)",41.0,33.7,-0.0276,0.0686,-0.0961],[3004,2,1.85,-0.1538,86.8,22.2,-0.287,304524,2770523,0,"忠孝東路三段","住宅大樓(11層+)",41.0,38.0,-0.0882,-0.006,-0.0685],[3005,2,3.17,-0.078,95.8,23.8,-0.374,304455,2770478,0,"忠孝東路三段","住宅大樓(11層+)",41.0,33.4,-0.0002,0.112,-0.0894],[3006,2,2.84,-0.1242,85.8,21.9,-0.415,304602,2770399,0,"忠孝東路三段２４８巷","住宅大樓(11層+)",41.0,49.0,-0.0331,0.0398,-0.0991],[3007,2,3.32,-0.129,89.9,25.0,-0.402,304343,2770486,0,"忠孝東路三段","住宅大樓(11層+)",41.0,36.1,-0.0503,0.0627,-0.096],[3008,2,3.31,-0.1375,89.7,25.2,-0.401,304348,2770481,0,"忠孝東路三段","住宅大樓(11層+)",41.0,33.5,-0.056,0.0506,-0.0958],[3009,2,-1.44,-0.1835,83.5,19.7,-0.425,304635,2770415,0,"忠孝東路三段２４８巷","華廈(10層以下)",36.0,33.4,-0.098,-0.0281,-0.1015],[3010,2,2.57,-0.1768,86.6,23.3,-0.353,304482,2770482,1,"忠孝東路三段","住宅大樓(11層+)",41.0,36.4,-0.1076,0.001,-0.0842],[3011,1,1.25,-0.2628,81.4,19.0,-0.165,304599,2770553,0,"忠孝東路三段２５１巷","華廈(10層以下)",2.0,34.4,-0.1411,-0.1744,-0.0394],[3012,2,12.15,-0.1746,90.0,32.8,-0.32,304479,2770239,0,"建國南路一段１７５巷","住宅大樓(11層+)",41.0,27.1,-0.1269,0.0225,-0.0764],[3013,2,2.33,-0.1869,85.2,21.9,-0.416,304601,2770401,0,"忠孝東路三段２４８巷","住宅大樓(11層+)",41.0,37.9,-0.1025,-0.0097,-0.0993],[3014,2,-1.5,-0.2651,78.3,18.3,-0.388,304601,2770472,0,"忠孝東路三段２４８巷","住宅大樓(11層+)",41.0,37.9,-0.1798,-0.0998,-0.0927],[3015,2,-1.73,-0.1445,85.0,19.3,-0.425,304636,2770421,0,"忠孝東路三段２４８巷","華廈(10層以下)",36.0,38.2,-0.0576,0.0022,-0.1014],[3016,2,3.09,-0.2172,83.1,24.5,-0.384,304415,2770484,0,"忠孝東路三段","住宅大樓(11層+)",41.0,33.5,-0.1374,-0.0365,-0.0918],[3017,2,1.36,-0.1674,86.7,21.9,-0.373,304510,2770471,0,"忠孝東路三段","住宅大樓(11層+)",41.0,37.5,-0.0899,0.0072,-0.0891],[3018,2,5.82,-0.1738,86.0,27.6,-0.41,304376,2770381,0,"建國南路一段１７５巷","住宅大樓(11層+)",41.0,33.0,-0.0877,0.0126,-0.0979],[3019,2,2.83,-0.142,87.4,23.5,-0.407,304666,2770361,1,"忠孝東路三段２４８巷","華廈(10層以下)",36.0,34.0,-0.0674,0.0178,-0.0972],[3020,1,-3.21,-0.1468,90.0,16.2,-0.101,304658,2770605,0,"忠孝東路三段２４８巷","住宅大樓(11層+)",41.0,37.2,-0.1371,-0.0161,-0.0242],[3021,2,0.74,-0.1926,84.2,21.2,-0.385,304544,2770481,1,"忠孝東路三段","住宅大樓(11層+)",41.0,37.5,-0.1084,-0.0214,-0.092],[3022,2,4.03,-0.0278,99.1,26.2,-0.411,304335,2770418,0,"建國南路一段１７５巷","住宅大樓(11層+)",41.0,32.6,0.061,0.1565,-0.0981],[3023,2,-1.39,-0.1745,86.1,18.3,-0.388,304600,2770472,0,"忠孝東路三段２４８巷","住宅大樓(11層+)",41.0,37.9,-0.0919,-0.0048,-0.0928],[3024,2,3.4,-0.1621,88.8,24.8,-0.391,304402,2770478,0,"忠孝東路三段","住宅大樓(11層+)",41.0,32.4,-0.0862,0.0286,-0.0934],[3025,2,3.11,-0.1634,85.6,25.1,-0.405,304339,2770478,0,"忠孝東路三段","住宅大樓(11層+)",41.0,37.4,-0.0784,0.0211,-0.0967],[3026,2,3.41,-0.2799,74.1,24.5,-0.389,304633,2770357,0,"忠孝東路三段２４８巷","華廈(10層以下)",36.0,38.1,-0.2044,-0.1478,-0.0929],[3027,2,3.21,-0.1639,88.0,23.5,-0.383,304542,2770405,0,"忠孝東路三段２４８巷","住宅大樓(11層+)",41.0,34.1,-0.0851,0.0066,-0.0916],[3028,2,3.41,-0.4357,70.2,25.1,-0.394,304379,2770480,0,"忠孝東路三段","住宅大樓(11層+)",41.0,33.5,-0.3572,-0.2637,-0.0942],[3029,2,0.66,-0.2547,83.2,21.2,-0.382,304543,2770482,0,"忠孝東路三段","住宅大樓(11層+)",41.0,37.3,-0.1714,-0.0957,-0.0912],[3030,1,-3.18,-0.1035,99.6,16.2,-0.102,304659,2770605,0,"忠孝東路三段","住宅大樓(11層+)",41.0,36.1,-0.0968,0.0274,-0.0244],[3031,2,2.63,-0.1709,92.1,23.8,-0.379,304449,2770472,0,"忠孝東路三段","住宅大樓(11層+)",41.0,33.5,-0.0951,0.0013,-0.0906],[3032,2,3.39,-0.2573,85.0,23.5,-0.383,304542,2770407,0,"忠孝東路三段２４８巷","住宅大樓(11層+)",41.0,34.1,-0.1852,-0.0902,-0.0916],[3033,2,2.47,-0.073,101.3,23.8,-0.379,304450,2770473,0,"忠孝東路三段","住宅大樓(11層+)",41.0,32.6,0.0061,0.0934,-0.0905],[3034,2,1.43,-0.0066,113.6,22.0,-0.381,304540,2770430,0,"忠孝東路三段２１６巷","住宅大樓(11層+)",41.0,22.3,0.0703,0.1504,-0.0911],[3035,2,-1.18,-0.2062,88.0,18.7,-0.4,304587,2770464,0,"忠孝東路三段","住宅大樓(11層+)",41.0,37.3,-0.123,-0.0419,-0.0954],[3036,2,2.81,-0.2202,84.5,22.9,-0.383,304544,2770413,0,"忠孝東路三段２４８巷","住宅大樓(11層+)",41.0,43.8,-0.1439,-0.0548,-0.0916],[3037,2,2.85,-0.0965,100.1,23.8,-0.379,304449,2770472,0,"忠孝東路三段","住宅大樓(11層+)",41.0,33.5,-0.0263,0.0841,-0.0906],[3038,2,3.03,-0.1272,97.9,25.0,-0.401,304345,2770485,0,"忠孝東路三段","住宅大樓(11層+)",41.0,27.1,-0.0486,0.0497,-0.0958],[3039,2,-1.46,-0.1972,88.4,18.3,-0.39,304600,2770471,0,"忠孝東路三段２４８巷","住宅大樓(11層+)",41.0,37.9,-0.1143,-0.0377,-0.0932],[3040,2,3.11,-0.1207,98.8,25.0,-0.402,304343,2770484,1,"忠孝東路三段","住宅大樓(11層+)",41.0,27.1,-0.0437,0.0593,-0.0961],[3041,2,3.2,-0.0901,98.9,25.0,-0.393,304386,2770478,1,"忠孝東路三段","住宅大樓(11層+)",41.0,32.4,-0.0076,0.0757,-0.0938],[3042,2,2.79,-0.1162,100.8,23.8,-0.374,304455,2770478,0,"忠孝東路三段","住宅大樓(11層+)",41.0,27.1,-0.0479,0.0605,-0.0893],[3043,2,5.48,-0.0599,88.1,22.6,-0.18,304439,2770566,0,"忠孝東路三段２１７巷","華廈(10層以下)",1.0,57.8,0.0453,0.0531,-0.043],[3044,2,3.65,-0.0662,104.3,25.0,-0.403,304342,2770485,0,"忠孝東路三段","住宅大樓(11層+)",41.0,32.6,0.018,0.0763,-0.0962],[3045,2,4.12,-0.0627,104.2,25.9,-0.407,304352,2770431,0,"建國南路一段１７５巷","住宅大樓(11層+)",41.0,29.2,0.0323,0.0654,-0.0973],[3046,2,3.71,-0.2587,85.9,24.8,-0.391,304401,2770477,0,"忠孝東路三段","住宅大樓(11層+)",41.0,33.4,-0.1741,-0.1249,-0.0935],[3047,2,4.82,-0.1228,99.7,26.3,-0.403,304385,2770415,0,"建國南路一段１７５巷","住宅大樓(11層+)",41.0,27.1,-0.0322,0.0067,-0.0963],[3048,1,1.14,-0.0676,88.0,22.6,-0.097,304425,2770583,0,"忠孝東路三段２１７巷","華廈(10層以下)",1.0,50.3,-0.015,-0.0858,-0.0232],[3049,2,2.93,-0.1064,100.0,23.3,-0.352,304481,2770483,0,"忠孝東路三段","住宅大樓(11層+)",41.0,35.7,-0.0313,0.0061,-0.084],[3050,2,3.4,-0.0629,106.4,25.0,-0.402,304344,2770486,0,"忠孝東路三段","住宅大樓(11層+)",41.0,27.1,0.024,0.0763,-0.0959],[3051,1,0.5,0.0359,84.4,22.0,0.059,303797,2770359,0,"新生南路一段","住宅大樓(11層+)",40.0,71.1,-0.0291,0.0519,0.014],[3052,1,1.36,-0.059,84.2,21.3,0.056,303823,2770427,0,"忠孝東路三段１０巷","華廈(10層以下)",36.0,47.3,-0.095,-0.0943,0.0135],[3053,1,2.28,0.0494,113.0,21.5,0.056,303819,2770393,0,"忠孝東路三段１０巷","華廈(10層以下)",36.0,22.1,0.0089,0.0184,0.0135],[3054,1,2.1,0.0152,102.8,21.3,0.056,303822,2770426,0,"忠孝東路三段１０巷","華廈(10層以下)",36.0,47.3,-0.0176,-0.0282,0.0135],[3055,1,-5.54,-0.0369,91.6,14.7,0.051,306090,2769588,0,"信義路四段","住宅大樓(11層+)",40.0,35.5,-0.0701,-0.0439,0.0122],[3056,1,-6.39,-0.1109,94.7,15.6,-0.063,305819,2769395,0,"安和路二段３５巷","華廈(10層以下)",45.0,14.3,-0.1327,-0.1125,-0.015],[3057,1,-5.4,-0.0074,92.7,16.6,0.033,305729,2769462,0,"安和路二段","住宅大樓(11層+)",37.0,37.2,-0.0723,-0.1014,0.0078],[3058,1,-4.4,-0.1558,80.1,16.3,0.01,305782,2769436,0,"安和路二段２３巷","華廈(10層以下)",37.0,35.0,-0.1831,-0.208,0.0025],[3059,2,-8.56,-0.1571,75.4,12.7,-0.41,305966,2769325,0,"通化街３９巷","無電梯公寓",43.0,17.3,-0.0914,-0.1309,-0.0979],[3060,1,-5.65,0.2453,120.0,16.4,0.065,305729,2769442,0,"安和路二段","住宅大樓(11層+)",36.0,36.5,0.171,0.1437,0.0154],[3061,1,-6.03,0.164,113.0,16.4,0.072,305732,2769434,1,"安和路二段","住宅大樓(11層+)",36.0,29.2,0.0919,0.0585,0.0171],[3062,2,-5.37,-0.3203,67.5,13.0,-0.391,305900,2769308,0,"通化街３８巷","華廈(10層以下)",35.0,38.7,-0.2138,-0.1409,-0.0933],[3063,1,-3.76,-0.1113,100.7,15.7,0.004,305834,2769502,0,"通安街","華廈(10層以下)",48.0,24.6,-0.1018,-0.0883,0.001],[3064,2,-10.4,-0.0749,83.8,12.8,-0.341,306156,2769425,1,"文昌街２７８巷","華廈(10層以下)",35.0,38.5,-0.0116,0.0136,-0.0815],[3065,1,-5.86,-0.1206,80.2,13.6,-0.131,306099,2769532,0,"信義路四段","住宅大樓(11層+)",16.0,40.6,-0.0873,-0.0472,-0.0312],[3066,1,-5.53,-0.1056,78.6,13.9,-0.119,306108,2769539,0,"信義路四段","住宅大樓(11層+)",16.0,48.7,-0.0734,-0.0308,-0.0284],[3067,2,-10.55,-0.0838,90.3,14.0,-0.249,306196,2769288,0,"光復南路６７６巷","華廈(10層以下)",44.0,23.0,-0.0554,-0.0006,-0.0595],[3068,1,-4.74,-0.0567,84.6,16.0,-0.158,306179,2769591,0,"信義路四段","住宅大樓(11層+)",40.0,47.3,-0.0369,0.0102,-0.0378],[3069,2,-6.99,0.0115,110.0,14.3,-0.445,306224,2769375,0,"光復南路","住宅大樓(11層+)",46.0,20.8,0.0988,-0.026,-0.1064],[3070,1,-2.71,-0.0348,113.7,15.5,0.008,305834,2769514,0,"通安街","華廈(10層以下)",48.0,28.5,-0.0134,0.0341,0.002],[3071,1,-4.76,0.0468,100.0,16.4,0.007,305772,2769462,0,"安和路二段","住宅大樓(11層+)",38.0,45.8,0.0058,-0.0324,0.0018],[3072,1,-2.76,-0.1928,98.7,15.5,0.009,305834,2769516,0,"通安街","華廈(10層以下)",48.0,24.7,-0.1727,-0.1325,0.0022],[3073,1,-4.7,-0.0774,91.9,13.8,0.053,305977,2769537,0,"信義路四段３０２巷","住宅大樓(11層+)",40.0,47.3,-0.0936,-0.0114,0.0126],[3074,2,-5.58,-0.1643,80.9,13.9,-0.278,305866,2769305,0,"通化街３８巷","無電梯公寓",35.0,17.6,-0.1185,-0.0415,-0.0664],[3075,1,-4.62,0.1674,113.6,16.4,0.007,305773,2769461,1,"安和路二段","住宅大樓(11層+)",38.0,45.8,0.1226,0.0932,0.0018],[3076,2,-9.05,-0.0748,107.0,14.8,-0.442,306236,2769367,0,"光復南路","住宅大樓(11層+)",46.0,25.6,0.0297,-0.0586,-0.1056],[3077,2,-9.2,-0.0902,104.9,14.7,-0.439,306236,2769364,0,"光復南路","住宅大樓(11層+)",46.0,25.8,0.0156,-0.0724,-0.1049],[3078,2,-5.6,-0.1774,79.9,14.7,-0.462,306239,2769409,0,"光復南路","住宅大樓(11層+)",27.0,47.5,-0.0622,0.0582,-0.1103],[3079,1,-3.45,-0.291,75.0,16.3,0.002,305792,2769436,0,"安和路二段２３巷","華廈(10層以下)",37.0,33.5,-0.3051,-0.2982,0.0004],[3080,2,-5.6,-0.457,64.5,14.7,-0.469,306238,2769416,0,"光復南路","住宅大樓(11層+)",27.0,33.8,-0.3468,-0.1952,-0.1119],[3081,1,-6.2,-0.0581,98.4,13.8,0.026,305987,2769534,0,"信義路四段２６５巷","華廈(10層以下)",17.0,19.6,-0.0619,-0.0466,0.0063],[3082,2,-5.93,-0.0856,92.9,14.7,-0.47,306233,2769435,1,"光復南路","住宅大樓(11層+)",41.0,33.1,0.0134,-0.045,-0.1121],[3083,1,-4.17,-0.0841,94.5,14.0,0.094,305957,2769544,0,"信義路四段３０２巷","住宅大樓(11層+)",40.0,41.3,-0.1168,-0.0316,0.0225],[3084,2,-9.29,-0.1302,102.3,14.3,-0.449,306225,2769379,0,"光復南路","住宅大樓(11層+)",46.0,24.9,-0.0275,-0.1307,-0.1073],[3085,2,-5.51,-0.2905,78.5,12.3,-0.435,305971,2769412,1,"通化街１９巷","華廈(10層以下)",37.0,28.1,-0.1657,-0.0728,-0.104],[3086,2,-10.35,-0.1981,86.4,13.3,-0.219,306147,2769295,0,"光復南路６７６巷","華廈(10層以下)",44.0,23.7,-0.1676,-0.0984,-0.0524],[3087,1,-3.57,-0.0455,98.3,14.2,0.096,305908,2769541,0,"信義路四段","住宅大樓(11層+)",36.0,42.9,-0.0804,-0.0146,0.023],[3088,2,-9.6,-0.0504,111.8,14.2,-0.452,306223,2769386,0,"光復南路","住宅大樓(11層+)",46.0,25.6,0.0466,-0.0821,-0.108],[3089,2,-7.34,-0.003,107.9,14.6,-0.396,306231,2769342,0,"光復南路","住宅大樓(11層+)",46.0,22.3,0.0705,-0.0228,-0.0945],[3090,2,-5.9,-0.2145,77.8,14.7,-0.463,306238,2769410,0,"光復南路","住宅大樓(11層+)",27.0,47.5,-0.1048,-0.0069,-0.1105],[3091,1,-7.52,0.0557,114.8,15.6,-0.061,305818,2769394,0,"安和路二段３５巷","華廈(10層以下)",45.0,46.4,0.0581,0.0689,-0.0145],[3092,2,-5.36,-0.056,87.1,13.1,-0.194,306096,2769500,0,"信義路四段３７８巷","華廈(10層以下)",44.0,81.6,0.0375,0.1053,-0.0463],[3093,2,-7.13,0.1204,122.3,14.2,-0.452,306225,2769385,0,"光復南路","住宅大樓(11層+)",46.0,25.3,0.2012,0.0466,-0.108],[3094,2,-7.28,0.1004,120.9,14.2,-0.452,306224,2769386,0,"光復南路","住宅大樓(11層+)",46.0,22.3,0.1832,0.0261,-0.108],[3095,2,-5.79,-0.4291,63.1,14.7,-0.461,306239,2769408,1,"光復南路","住宅大樓(11層+)",27.0,47.5,-0.3223,-0.2181,-0.1102],[3096,0,-4.76,-0.0859,94.4,14.3,0.136,306050,2769595,0,"信義路四段","住宅大樓(11層+)",40.0,35.5,-0.1353,-0.1085,0.0325],[3097,2,-6.13,-0.4029,71.3,14.8,-0.47,306239,2769419,0,"光復南路","住宅大樓(11層+)",27.0,23.5,-0.2965,-0.1618,-0.1122],[3098,1,-3.06,0.0183,123.2,15.5,0.008,305833,2769515,1,"通安街","華廈(10層以下)",48.0,24.7,0.033,0.0523,0.0019],[3099,1,-4.22,0.1567,114.1,16.0,-0.013,305793,2769410,0,"安和路二段３５巷","華廈(10層以下)",40.0,43.8,0.138,0.1137,-0.0031],[3100,2,-5.25,-0.3453,70.1,12.6,-0.404,305916,2769306,0,"通化街３８巷","華廈(10層以下)",36.0,39.9,-0.2279,-0.1583,-0.0964],[3101,2,-5.81,-0.177,85.2,14.7,-0.462,306238,2769410,0,"光復南路","住宅大樓(11層+)",27.0,37.6,-0.0757,0.0524,-0.1104],[3102,1,-5.07,-0.0267,98.9,14.3,0.037,306072,2769582,0,"信義路四段","住宅大樓(11層+)",40.0,36.9,-0.0488,-0.0179,0.0089],[3103,2,-9.5,0.0749,125.0,14.7,-0.439,306236,2769364,1,"光復南路","住宅大樓(11層+)",46.0,25.8,0.1749,0.0646,-0.1049],[3104,2,-7.17,0.1291,125.0,14.2,-0.452,306223,2769385,0,"光復南路","住宅大樓(11層+)",46.0,22.3,0.2091,0.0591,-0.108],[3105,2,-7.74,-0.2395,85.0,14.0,-0.228,306230,2769293,0,"光復南路","住宅大樓(11層+)",38.0,16.5,-0.2013,-0.1701,-0.0544],[3106,2,-7.42,0.1248,122.6,14.5,-0.385,306233,2769336,0,"光復南路","住宅大樓(11層+)",46.0,22.3,0.1958,0.1117,-0.0921],[3107,1,-4.67,-0.0674,95.0,15.0,-0.078,306145,2769576,0,"信義路四段","住宅大樓(11層+)",34.0,34.5,-0.0603,-0.0116,-0.0185],[3108,1,-5.13,-0.0909,98.1,13.8,0.051,305980,2769538,0,"信義路四段３０２巷","住宅大樓(11層+)",40.0,42.8,-0.1137,-0.071,0.0122],[3109,1,0.16,-0.1101,103.1,16.6,-0.035,305768,2769525,0,"安和路二段","住宅大樓(11層+)",34.0,25.1,-0.1291,-0.0718,-0.0084],[3110,2,-6.19,0.0108,109.0,14.7,-0.47,306234,2769436,1,"光復南路","住宅大樓(11層+)",41.0,33.1,0.1012,0.0153,-0.1122],[3111,1,-0.67,0.0592,130.7,15.2,0.024,305849,2769515,0,"通安街","華廈(10層以下)",43.0,12.4,0.0479,0.0616,0.0058],[3112,2,-4.77,-0.2466,82.4,12.9,-0.397,305905,2769309,0,"通化街３８巷","華廈(10層以下)",36.0,38.7,-0.1362,-0.0726,-0.0948],[3113,2,-9.39,-0.0388,118.0,14.7,-0.438,306236,2769364,0,"光復南路","住宅大樓(11層+)",46.0,25.8,0.0563,-0.0544,-0.1047],[3114,2,-9.57,-0.0393,119.3,14.2,-0.452,306223,2769386,0,"光復南路","住宅大樓(11層+)",46.0,25.6,0.0549,-0.0795,-0.1081],[3115,2,-10.33,-0.2285,83.2,11.9,-0.413,306034,2769394,0,"通化街１９巷","華廈(10層以下)",37.0,34.3,-0.1402,-0.1162,-0.0987],[3116,1,-2.9,0.0128,127.5,15.5,0.007,305832,2769515,0,"通安街","華廈(10層以下)",48.0,28.5,0.0241,0.0544,0.0016],[3117,1,-4.96,-0.0603,96.5,13.8,0.051,305980,2769538,0,"信義路四段３０２巷","住宅大樓(11層+)",40.0,53.9,-0.081,-0.0118,0.0123],[3118,2,-7.2,0.2158,143.2,14.2,-0.453,306224,2769386,0,"光復南路","住宅大樓(11層+)",46.0,22.6,0.2949,0.1336,-0.1081],[3119,2,-6.61,0.05,116.8,14.3,-0.464,306220,2769444,0,"光復南路","住宅大樓(11層+)",41.0,26.1,0.1381,0.0631,-0.1107],[3120,1,-1.2,-0.0394,103.9,14.9,0.051,305855,2769541,0,"信義路四段","住宅大樓(11層+)",15.0,34.5,-0.0557,0.1034,0.0121],[3121,1,-2.8,0.0151,128.4,15.5,0.01,305834,2769516,0,"通安街","華廈(10層以下)",48.0,28.4,0.023,0.0616,0.0023],[3122,2,-5.89,-0.3208,80.2,14.7,-0.461,306238,2769409,0,"光復南路","住宅大樓(11層+)",27.0,30.4,-0.2237,-0.0918,-0.1102],[3123,1,-0.04,-0.1171,105.2,16.7,-0.038,305772,2769530,0,"安和路二段","住宅大樓(11層+)",34.0,17.8,-0.1345,-0.099,-0.0091],[3124,2,-7.41,-0.0683,108.1,14.0,-0.231,306231,2769294,0,"光復南路","住宅大樓(11層+)",38.0,16.5,-0.022,0.0149,-0.0552],[3125,2,-7.11,0.1355,132.0,14.3,-0.313,306232,2769315,0,"光復南路","住宅大樓(11層+)",46.0,25.3,0.1925,0.1587,-0.0748],[3126,2,-7.95,0.1522,145.1,12.7,-0.396,305916,2769328,0,"通化街","華廈(10層以下)",56.0,30.4,0.2691,0.0684,-0.0946],[3127,2,-7.61,0.124,142.8,13.0,-0.386,305902,2769324,0,"通化街","華廈(10層以下)",56.0,27.7,0.2373,0.0194,-0.0923],[3128,1,-4.13,-0.1149,98.8,14.0,0.094,305957,2769544,0,"信義路四段３０２巷","住宅大樓(11層+)",40.0,42.3,-0.1457,-0.0136,0.0225],[3129,2,-8.47,0.1657,120.6,14.2,-0.452,306224,2769385,0,"光復南路","住宅大樓(11層+)",46.0,86.4,0.2792,0.0264,-0.108],[3130,1,-1.65,-0.1777,93.4,16.6,-0.031,305767,2769521,0,"安和路二段","住宅大樓(11層+)",34.0,55.6,-0.1643,0.033,-0.0075],[3131,1,-4.0,0.0524,113.1,16.8,0.0,305735,2769487,0,"安和路二段","住宅大樓(11層+)",37.0,37.2,0.0106,0.0143,0.0001],[3132,1,-4.8,-0.1296,97.4,13.7,-0.001,306000,2769536,0,"信義路四段３０２巷","住宅大樓(11層+)",40.0,42.3,-0.1389,-0.0152,-0.0001],[3133,1,-2.83,0.0095,108.9,14.3,0.086,305888,2769533,0,"信義路四段","住宅大樓(11層+)",36.0,48.7,-0.0159,0.1261,0.0205],[3134,1,-1.3,-0.3745,76.2,14.8,0.063,305861,2769546,0,"信義路四段","住宅大樓(11層+)",15.0,30.2,-0.3798,-0.1866,0.015],[3135,1,-4.77,0.141,128.4,16.4,0.074,305730,2769435,1,"安和路二段","住宅大樓(11層+)",36.0,29.2,0.0761,0.0879,0.0176],[3136,1,-5.46,-0.0734,114.0,15.6,-0.063,305819,2769395,0,"安和路二段３５巷","華廈(10層以下)",45.0,11.8,-0.0809,-0.0242,-0.0149],[3137,1,0.26,-0.0541,111.5,16.7,-0.036,305774,2769529,0,"安和路二段","住宅大樓(11層+)",34.0,22.4,-0.0603,0.0356,-0.0086],[3138,0,-7.71,0.4767,165.6,17.9,0.81,305088,2769764,1,"大安路一段","住宅大樓(11層+)",46.0,10.9,0.2301,0.0609,0.1934],[3139,0,-7.71,0.3956,152.9,17.9,0.811,305088,2769763,0,"大安路一段","住宅大樓(11層+)",46.0,10.6,0.1486,-0.0211,0.1937],[3140,0,-4.2,-0.1335,74.8,17.6,0.813,305028,2769639,0,"信義路四段","住宅大樓(11層+)",41.0,92.6,-0.3191,-0.0928,0.1942],[3141,0,-7.47,0.4262,160.0,17.9,0.809,305088,2769765,0,"大安路一段","住宅大樓(11層+)",46.0,9.7,0.1729,0.0178,0.1933],[3142,0,-6.37,0.1127,115.9,17.7,0.625,304988,2769606,0,"大安路二段","住宅大樓(11層+)",47.0,12.7,-0.0948,-0.1189,0.1493],[3143,0,-7.64,0.4531,162.7,17.9,0.81,305089,2769765,0,"大安路一段","住宅大樓(11層+)",46.0,10.2,0.2045,0.0391,0.1934],[3144,0,-7.46,0.3668,150.5,17.9,0.809,305089,2769766,0,"大安路一段","住宅大樓(11層+)",46.0,10.1,0.1138,-0.0405,0.1932],[3145,0,-7.46,0.3661,150.4,17.9,0.81,305088,2769763,1,"大安路一段","住宅大樓(11層+)",46.0,10.1,0.1126,-0.0417,0.1936],[3146,0,-7.46,0.3661,150.4,17.9,0.811,305088,2769763,0,"大安路一段","住宅大樓(11層+)",46.0,10.1,0.1125,-0.0418,0.1937],[3147,0,-6.6,0.4078,165.5,17.9,0.809,305089,2769765,0,"大安路一段","住宅大樓(11層+)",46.0,10.5,0.17,0.0314,0.1933],[3148,0,1.42,-0.1528,88.0,23.7,0.448,305245,2769546,0,"信義路四段","住宅大樓(11層+)",36.0,56.8,-0.2504,-0.0187,0.107],[3149,0,-6.57,0.2802,143.9,17.9,0.809,305087,2769765,0,"大安路一段","住宅大樓(11層+)",46.0,13.2,0.0434,-0.0909,0.1931],[3150,0,-6.41,0.2717,141.1,17.9,0.81,305088,2769764,0,"大安路一段","住宅大樓(11層+)",46.0,16.9,0.0328,-0.0879,0.1936],[3151,0,0.62,0.0261,98.0,17.9,0.321,305048,2769489,0,"信義路四段","無電梯公寓",1.0,13.3,-0.0585,0.0619,0.0768],[3152,0,-0.72,-0.0694,91.4,20.1,0.583,305115,2769651,0,"大安路一段","華廈(10層以下)",2.0,31.2,-0.1932,-0.0751,0.1392],[3153,0,-4.8,0.0391,99.6,22.4,0.439,305155,2769700,0,"四維路７６巷","住宅大樓(11層+)",44.0,66.3,-0.0806,-0.0098,0.105],[3154,0,-6.97,0.3947,164.5,17.9,0.81,305087,2769763,0,"大安路一段","住宅大樓(11層+)",46.0,10.5,0.1529,-0.0032,0.1936],[3155,0,-6.97,0.165,127.0,17.9,0.809,305088,2769765,0,"大安路一段","住宅大樓(11層+)",47.0,16.9,-0.0745,-0.2285,0.1933],[3156,0,-6.83,0.3798,163.4,17.9,0.81,305087,2769764,0,"大安路一段","住宅大樓(11層+)",47.0,10.6,0.1328,-0.0182,0.1935],[3157,0,-2.69,0.0975,97.3,22.0,0.561,305144,2769697,1,"四維路７６巷","住宅大樓(11層+)",44.0,66.3,-0.0671,-0.0817,0.134],[3158,0,-6.83,0.373,162.4,17.9,0.81,305089,2769765,0,"大安路一段","住宅大樓(11層+)",47.0,10.5,0.126,-0.0251,0.1935],[3159,0,-9.24,0.3381,166.5,17.9,0.809,305086,2769764,1,"大安路一段","住宅大樓(11層+)",47.0,15.6,0.1088,0.0343,0.1933],[3160,0,0.72,0.0094,114.8,18.3,0.313,304957,2769516,0,"信義路四段","住宅大樓(11層+)",41.0,38.3,-0.0939,-0.0589,0.0748],[3161,0,-6.94,0.3957,174.1,17.9,0.81,305088,2769764,0,"大安路一段","住宅大樓(11層+)",47.0,10.5,0.1494,-0.0072,0.1934],[3162,0,-7.02,0.4045,175.0,17.9,0.809,305088,2769764,0,"大安路一段","住宅大樓(11層+)",47.0,10.6,0.1603,-0.0009,0.1933],[3163,0,-6.98,0.3972,174.3,17.9,0.809,305086,2769763,1,"大安路一段","住宅大樓(11層+)",47.0,10.1,0.152,-0.008,0.1933],[3164,0,-6.88,0.4738,189.5,17.9,0.81,305087,2769764,0,"大安路一段","住宅大樓(11層+)",47.0,9.7,0.2256,0.0722,0.1934],[3165,0,-9.32,0.307,168.4,18.0,0.799,305088,2769772,0,"大安路一段","住宅大樓(11層+)",47.0,15.8,0.0825,-0.0025,0.1909],[3166,0,-6.92,0.4377,182.5,17.9,0.808,305087,2769765,0,"大安路一段","住宅大樓(11層+)",47.0,9.7,0.1908,0.0349,0.193],[3167,0,-2.93,-0.0191,110.2,17.9,0.81,305087,2769764,0,"大安路一段","華廈(10層以下)",3.0,12.5,-0.2094,-0.0316,0.1934],[3168,0,-9.22,0.3628,180.6,17.9,0.81,305088,2769765,0,"大安路一段","住宅大樓(11層+)",47.0,14.8,0.1303,0.0582,0.1934],[3169,0,-6.84,0.3993,175.8,17.9,0.809,305087,2769765,0,"大安路一段","住宅大樓(11層+)",47.0,10.1,0.1504,-0.0001,0.1932],[3170,0,1.15,-0.199,89.6,23.7,0.446,305244,2769547,0,"信義路四段","住宅大樓(11層+)",36.0,56.8,-0.3046,-0.0666,0.1064],[3171,0,-1.24,-0.0139,112.5,18.3,0.314,304958,2769517,1,"信義路四段","住宅大樓(11層+)",41.0,59.2,-0.1018,0.0254,0.0751],[3172,0,0.83,-0.083,100.4,18.2,0.409,305034,2769552,0,"信義路四段","住宅大樓(11層+)",14.0,31.9,-0.1677,-0.1922,0.0976],[3173,0,0.86,0.0121,103.1,17.9,0.321,305054,2769488,0,"信義路四段","無電梯公寓",1.0,14.1,-0.0647,0.0263,0.0767],[3174,0,-8.74,0.3063,173.9,18.0,0.801,305089,2769772,0,"大安路一段","住宅大樓(11層+)",47.0,14.8,0.0839,-0.0427,0.1912],[3175,0,0.97,0.09,112.6,17.9,0.321,305048,2769489,0,"信義路四段","無電梯公寓",1.0,12.3,0.0116,0.1036,0.0767],[3176,0,-6.44,0.4547,189.7,17.9,0.81,305087,2769764,0,"大安路一段","住宅大樓(11層+)",47.0,10.1,0.213,0.0093,0.1935],[3177,0,-7.36,0.2039,107.0,17.1,0.902,305044,2769692,0,"大安路一段２２０巷","無電梯公寓",57.0,45.6,-0.0698,0.0114,0.2154],[3178,2,6.4,0.0863,106.9,34.9,-0.224,303886,2768301,0,"新生南路三段","住宅大樓(11層+)",42.0,37.4,0.0965,0.1472,-0.0535],[3179,2,6.6,0.1276,106.6,34.9,-0.224,303887,2768303,0,"新生南路三段","住宅大樓(11層+)",42.0,48.3,0.139,0.1696,-0.0534],[3180,2,5.49,-0.0276,97.0,34.9,-0.226,303885,2768302,0,"新生南路三段","住宅大樓(11層+)",42.0,68.6,0.0152,0.0459,-0.0541],[3181,2,6.85,-0.0626,92.4,34.7,-0.232,303883,2768309,0,"新生南路三段","住宅大樓(11層+)",42.0,51.5,-0.0355,-0.0232,-0.0555],[3182,2,4.98,-0.1504,89.4,34.9,-0.225,303885,2768301,0,"新生南路三段","住宅大樓(11層+)",42.0,60.3,-0.1133,-0.0861,-0.0537],[3183,2,6.94,-0.0126,95.6,34.7,-0.231,303884,2768308,0,"新生南路三段","住宅大樓(11層+)",42.0,55.4,0.0144,0.0198,-0.0552],[3184,1,11.13,-0.0302,99.4,34.4,-0.119,303861,2768143,0,"新生南路三段５６巷","華廈(10層以下)",15.0,30.9,0.0017,0.0053,-0.0284],[3185,0,2.56,0.2001,128.5,26.6,0.29,303320,2768773,0,"和平東路一段","住宅大樓(11層+)",46.0,11.4,0.1088,0.0692,0.0694],[3186,0,2.61,0.2127,128.2,26.6,0.286,303318,2768771,0,"和平東路一段","住宅大樓(11層+)",46.0,14.8,0.1234,0.0906,0.0683],[3187,2,-6.52,-0.2534,84.2,21.3,-0.183,303307,2768599,0,"師大路","華廈(10層以下)",47.0,20.6,-0.2161,-0.31,-0.0436],[3188,0,0.43,0.1547,119.9,26.6,0.291,303318,2768773,0,"和平東路一段","住宅大樓(11層+)",46.0,36.3,0.0856,0.1208,0.0694],[3189,1,-3.64,-0.1891,92.7,22.9,-0.003,303226,2768602,0,"浦城街１３巷","華廈(10層以下)",46.0,19.1,-0.1804,-0.2529,-0.0006],[3190,0,3.25,0.0699,122.1,26.6,0.288,303319,2768772,0,"和平東路一段","住宅大樓(11層+)",46.0,9.8,-0.0153,-0.0529,0.0688],[3191,0,1.1,0.1508,134.1,26.6,0.293,303320,2768774,0,"和平東路一段","住宅大樓(11層+)",46.0,27.0,0.0826,0.1094,0.07],[3192,2,-5.78,0.0559,123.5,21.3,-0.178,303305,2768598,0,"師大路","華廈(10層以下)",47.0,20.6,0.0971,0.011,-0.0426],[3193,1,-2.1,0.2794,149.9,23.3,0.111,303477,2768680,1,"泰順街１６巷","華廈(10層以下)",46.0,9.9,0.2331,0.0974,0.0265],[3194,0,3.74,-0.0494,101.7,26.6,0.289,303320,2768773,0,"和平東路一段","住宅大樓(11層+)",41.0,30.8,-0.1252,-0.1263,0.069],[3195,1,-2.04,0.3066,155.0,23.3,0.113,303476,2768681,0,"泰順街１６巷","華廈(10層以下)",46.0,9.1,0.2577,0.1232,0.0271],[3196,0,-1.79,0.2887,155.0,23.5,0.176,303431,2768697,0,"泰順街１６巷","華廈(10層以下)",46.0,8.1,0.2381,0.0342,0.042],[3197,0,-1.64,0.2549,146.3,23.5,0.176,303431,2768697,0,"泰順街１６巷","華廈(10層以下)",46.0,14.3,0.2041,0.0394,0.042],[3198,2,10.69,-0.3083,61.2,37.6,-0.776,304323,2767019,0,"羅斯福路四段１１９巷","華廈(10層以下)",41.0,50.8,-0.1272,-0.0782,-0.1854],[3199,2,10.58,-0.2151,71.8,36.3,-0.77,304311,2767036,0,"羅斯福路四段１１９巷","華廈(10層以下)",41.0,51.0,-0.0252,0.0438,-0.1839],[3200,2,10.21,-0.3259,64.7,36.3,-0.77,304311,2767036,0,"羅斯福路四段１１９巷","華廈(10層以下)",41.0,51.0,-0.1399,-0.0933,-0.1839],[3201,2,8.0,-0.3066,69.8,36.3,-0.77,304312,2767036,0,"羅斯福路四段１１９巷","華廈(10層以下)",41.0,69.1,-0.1021,-0.017,-0.184],[3202,1,4.48,-0.0927,78.6,27.7,-0.17,302881,2769193,0,"杭州南路二段６１巷","華廈(10層以下)",37.0,46.6,-0.0647,-0.0708,-0.0407],[3203,2,1.42,0.0107,97.5,26.5,-0.179,302707,2769211,0,"杭州南路二段","華廈(10層以下)",50.0,46.0,0.0385,-0.0053,-0.0427],[3204,2,4.24,-0.0391,87.3,27.7,-0.238,302824,2769229,0,"杭州南路二段６１巷","華廈(10層以下)",37.0,35.9,0.0037,-0.0461,-0.0568],[3205,2,1.77,-0.0003,98.9,27.6,-0.229,302779,2769222,0,"杭州南路二段６１巷","華廈(10層以下)",49.0,37.2,0.0422,-0.0425,-0.0547],[3206,1,-0.69,0.1499,120.0,20.5,0.127,302863,2769023,1,"潮州街６０巷","華廈(10層以下)",47.0,14.6,0.072,-0.0383,0.0302],[3207,2,3.64,0.1557,119.2,28.4,-0.173,302892,2769230,0,"潮州街５５巷","華廈(10層以下)",47.0,10.4,0.1712,-0.0049,-0.0412],[3208,2,4.47,-0.0166,89.2,28.2,-0.197,302871,2769220,1,"杭州南路二段６１巷","華廈(10層以下)",37.0,35.9,0.0178,-0.0284,-0.0471],[3209,2,3.66,0.1643,117.8,28.4,-0.174,302891,2769231,0,"潮州街５５巷","華廈(10層以下)",47.0,14.7,0.1823,0.0191,-0.0415],[3210,1,4.75,0.1613,122.9,28.4,-0.172,302892,2769231,0,"潮州街５５巷","華廈(10層以下)",47.0,18.9,0.1907,0.0612,-0.0411],[3211,2,2.69,-0.2724,86.5,27.8,-0.235,302828,2769228,0,"杭州南路二段６１巷","華廈(10層以下)",37.0,18.5,-0.2101,-0.2734,-0.056],[3212,1,2.18,-0.0173,94.0,23.3,0.052,302995,2769052,0,"潮州街９８巷","華廈(10層以下)",36.0,40.9,-0.0423,-0.0348,0.0125],[3213,1,4.26,0.1083,108.0,27.9,-0.049,302940,2769240,0,"金華街","華廈(10層以下)",37.0,33.3,0.1231,0.0833,-0.0117],[3214,1,0.07,0.1,124.5,22.4,0.129,302941,2769102,0,"潮州街","華廈(10層以下)",47.0,13.2,0.0339,-0.0701,0.0308],[3215,1,4.58,0.1513,116.0,26.1,-0.161,302751,2769172,0,"杭州南路二段６５巷","華廈(10層以下)",45.0,31.6,0.1646,0.0769,-0.0384],[3216,2,4.34,0.1881,132.4,28.4,-0.173,302892,2769232,0,"潮州街５５巷","華廈(10層以下)",47.0,10.4,0.2096,0.0397,-0.0414],[3217,0,1.19,0.3102,148.5,25.2,0.285,303011,2769177,0,"金山南路二段１３２巷","華廈(10層以下)",44.0,9.3,0.2227,0.1558,0.068],[3218,1,1.76,-0.0549,91.6,23.2,0.051,302996,2769061,0,"潮州街９８巷","華廈(10層以下)",36.0,40.9,-0.0854,-0.0866,0.0121],[3219,1,-0.26,0.3337,157.6,22.3,0.123,302943,2769098,0,"潮州街","華廈(10層以下)",47.0,10.9,0.2729,0.1542,0.0293],[3220,2,5.05,-0.1403,84.6,27.8,-0.232,302833,2769229,0,"杭州南路二段６１巷","華廈(10層以下)",37.0,37.0,-0.094,-0.1297,-0.0553],[3221,2,4.13,0.1854,128.6,25.7,-0.206,302813,2769161,0,"杭州南路二段６５巷","華廈(10層以下)",36.0,16.5,0.2115,0.1273,-0.0491],[3222,2,4.99,-0.0774,90.0,27.7,-0.237,302826,2769229,0,"杭州南路二段６１巷","華廈(10層以下)",37.0,37.0,-0.0295,-0.0671,-0.0565],[3223,2,5.3,-0.111,91.9,28.2,-0.197,302872,2769220,1,"杭州南路二段６１巷","華廈(10層以下)",37.0,37.0,-0.0752,-0.1106,-0.0471],[3224,2,5.45,-0.1612,86.7,28.0,-0.245,302806,2769244,0,"金華街４８巷","華廈(10層以下)",37.0,40.1,-0.1181,-0.1391,-0.0586],[3225,2,2.51,0.0113,113.3,27.1,-0.199,302727,2769221,0,"杭州南路二段６１巷","華廈(10層以下)",49.0,37.8,0.047,-0.0266,-0.0475],[3226,2,2.51,0.0956,123.6,27.1,-0.198,302727,2769220,0,"杭州南路二段６１巷","華廈(10層以下)",49.0,37.2,0.1311,0.0559,-0.0474],[3227,1,0.0,0.2358,150.8,20.5,0.128,302860,2769023,0,"潮州街６０巷","華廈(10層以下)",47.0,10.7,0.1594,0.0389,0.0307],[3228,0,-2.45,0.0378,114.0,24.1,0.173,303072,2769172,0,"金山南路二段１３２巷","華廈(10層以下)",48.0,41.4,-0.006,-0.0797,0.0413],[3229,0,-0.17,0.2503,145.7,24.4,0.181,303075,2769182,1,"金華街１０６巷","華廈(10層以下)",48.0,12.6,0.182,0.133,0.0431],[3230,1,0.1,0.1761,137.7,22.4,0.128,302941,2769101,0,"潮州街","華廈(10層以下)",47.0,18.9,0.1108,0.0191,0.0306],[3231,0,-0.21,0.3231,154.0,24.4,0.182,303075,2769183,0,"金華街１０６巷","華廈(10層以下)",48.0,15.9,0.2572,0.1979,0.0434],[3232,2,2.52,0.1492,129.3,26.5,-0.178,302706,2769211,0,"杭州南路二段","華廈(10層以下)",50.0,46.0,0.188,0.0782,-0.0425],[3233,1,0.15,0.393,181.9,22.3,0.125,302944,2769099,0,"潮州街","華廈(10層以下)",47.0,8.4,0.3355,0.147,0.0298],[3234,1,0.29,0.3622,174.4,20.5,0.127,302861,2769024,0,"潮州街６０巷","華廈(10層以下)",47.0,9.9,0.2959,0.0929,0.0304],[3235,2,2.84,0.1583,133.9,27.1,-0.198,302727,2769220,0,"杭州南路二段６１巷","華廈(10層以下)",49.0,37.2,0.2028,0.0545,-0.0472],[3236,2,-14.77,-0.3781,63.7,11.2,-1.285,306029,2768253,0,"安居街","住宅大樓(11層+)",38.0,31.7,-0.1169,-0.1171,-0.307],[3237,2,-16.11,-0.1817,83.4,10.3,-1.269,306062,2768256,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.2,0.0684,-0.0148,-0.3032],[3238,2,-14.44,-0.3775,63.6,11.5,-1.304,306016,2768258,1,"安居街８巷","住宅大樓(11層+)",38.0,30.7,-0.1088,-0.1173,-0.3114],[3239,2,-16.22,-0.1862,82.7,10.3,-1.272,306061,2768258,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.2,0.0673,-0.0227,-0.3038],[3240,2,-14.44,-0.4149,61.0,11.5,-1.304,306016,2768258,0,"安居街８巷","住宅大樓(11層+)",38.0,31.7,-0.1457,-0.1522,-0.3116],[3241,2,-14.36,-0.2717,72.8,11.5,-1.305,306017,2768259,0,"安居街８巷","住宅大樓(11層+)",38.0,25.3,-0.0079,-0.0165,-0.3117],[3242,2,-18.43,-0.4399,61.7,9.6,-1.244,306101,2768218,1,"和平東路三段","住宅大樓(11層+)",40.0,55.4,-0.1454,-0.0366,-0.2972],[3243,2,-15.0,-0.4186,67.4,10.3,-1.269,306062,2768255,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.4,-0.1541,-0.1795,-0.3031],[3244,2,-17.44,-0.182,92.9,10.3,-1.27,306063,2768257,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.2,0.0978,0.1036,-0.3033],[3245,2,-13.4,-0.3029,72.7,11.5,-1.301,306016,2768256,0,"安居街８巷","住宅大樓(11層+)",38.0,31.7,-0.0238,-0.0201,-0.3108],[3246,2,-10.87,-0.3746,63.8,13.2,-1.254,306003,2768317,0,"和平東路三段","住宅大樓(11層+)",38.0,45.4,-0.104,-0.1137,-0.2996],[3247,2,-9.32,-0.2063,80.9,14.1,-1.161,305982,2768334,0,"和平東路三段","住宅大樓(11層+)",38.0,33.7,0.0276,0.0394,-0.2774],[3248,2,-15.22,-0.1881,88.0,10.3,-1.269,306062,2768256,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,26.3,0.0764,0.006,-0.3032],[3249,2,-10.99,-0.0777,94.5,10.3,-1.27,306063,2768257,0,"和平東路三段","住宅大樓(11層+)",40.0,29.9,0.221,0.1568,-0.3034],[3250,2,-15.1,-0.2453,80.6,10.3,-1.271,306061,2768257,1,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,33.6,0.0208,-0.028,-0.3037],[3251,2,-13.28,-0.2969,75.7,11.5,-1.301,306017,2768256,0,"安居街８巷","住宅大樓(11層+)",38.0,25.3,-0.0243,-0.0204,-0.3108],[3252,2,-13.9,-0.2647,74.6,11.2,-1.289,306033,2768260,0,"安居街","住宅大樓(11層+)",38.0,38.3,0.0044,0.0221,-0.3079],[3253,2,-15.4,-0.2061,85.9,10.3,-1.269,306064,2768256,1,"和平東路三段１巷","住宅大樓(11層+)",39.0,26.4,0.0521,0.0066,-0.3031],[3254,2,-15.28,-0.2324,83.9,10.3,-1.269,306063,2768255,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.1,0.023,-0.0276,-0.3031],[3255,2,-15.41,-0.2603,79.4,10.3,-1.27,306063,2768257,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.2,0.0013,-0.0361,-0.3033],[3256,2,-15.26,-0.2304,86.0,10.3,-1.27,306061,2768256,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.0,0.0219,-0.0487,-0.3033],[3257,2,-15.26,-0.256,80.2,10.3,-1.271,306061,2768257,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.5,0.0022,-0.0252,-0.3036],[3258,2,-15.3,-0.2149,83.5,10.3,-1.27,306064,2768258,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.4,0.0441,0.0139,-0.3034],[3259,2,-15.23,-0.3098,80.3,10.3,-1.27,306063,2768256,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.1,-0.0548,-0.0894,-0.3033],[3260,2,-15.33,-0.1921,88.1,10.3,-1.269,306064,2768256,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,35.3,0.0676,0.0348,-0.3031],[3261,2,-15.4,-0.2405,87.4,10.3,-1.27,306062,2768257,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,26.3,0.016,-0.0382,-0.3035],[3262,2,-13.56,-0.3833,69.9,11.5,-1.303,306017,2768258,0,"安居街８巷","住宅大樓(11層+)",38.0,37.0,-0.1119,-0.1051,-0.3112],[3263,2,-11.26,-0.2405,84.7,10.3,-1.271,306064,2768258,0,"和平東路三段","住宅大樓(11層+)",40.0,32.0,0.0513,-0.02,-0.3035],[3264,2,-13.85,-0.3951,68.5,11.2,-1.287,306043,2768271,0,"和平東路三段","住宅大樓(11層+)",38.0,41.2,-0.1114,-0.104,-0.3075],[3265,2,-16.18,-0.3183,75.8,9.5,-1.24,306102,2768215,0,"和平東路三段","住宅大樓(11層+)",40.0,35.6,-0.0452,-0.0589,-0.2962],[3266,2,-14.94,-0.2371,87.6,10.3,-1.272,306061,2768258,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.4,0.0287,0.0004,-0.3039],[3267,2,-13.79,-0.3609,73.4,11.2,-1.288,306042,2768271,0,"和平東路三段","住宅大樓(11層+)",40.0,35.8,-0.0856,-0.0682,-0.3075],[3268,2,-10.01,-0.2988,75.1,12.3,-1.313,306001,2768278,1,"安居街８巷","華廈(10層以下)",37.0,43.7,0.0134,0.1042,-0.3136],[3269,2,-13.76,-0.5987,57.4,11.2,-1.287,306044,2768271,1,"和平東路三段","住宅大樓(11層+)",38.0,36.6,-0.3201,-0.3134,-0.3074],[3270,2,-1.36,-0.3069,69.5,24.1,-0.666,305110,2768751,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,38.4,-0.1866,-0.0845,-0.1591],[3271,2,-4.05,-0.2587,78.4,20.0,-0.631,305043,2768820,0,"四維路１９８巷","住宅大樓(11層+)",39.0,30.6,-0.1647,0.0181,-0.1507],[3272,2,-3.98,-0.285,76.6,20.0,-0.632,305043,2768819,0,"四維路１９８巷","住宅大樓(11層+)",39.0,30.6,-0.1928,-0.0046,-0.1509],[3273,0,8.36,0.3682,120.2,33.5,0.196,305230,2768528,0,"敦化南路二段１７２巷","華廈(10層以下)",50.0,58.2,0.3061,0.0997,0.0468],[3274,2,-0.08,-0.2204,76.4,26.0,-0.603,305189,2768793,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.4,-0.1176,-0.0327,-0.1441],[3275,0,9.02,-0.104,83.6,31.9,0.164,305270,2768595,0,"和平東路三段","住宅大樓(11層+)",40.0,36.1,-0.1551,-0.179,0.0391],[3276,0,8.03,0.3878,137.3,33.3,0.266,305222,2768545,0,"敦化南路二段１７２巷","華廈(10層以下)",50.0,33.5,0.2998,0.2025,0.0636],[3277,2,4.43,-0.386,64.5,25.4,-0.944,305093,2768656,0,"和平東路二段","住宅大樓(11層+)",39.0,34.9,-0.1751,-0.1486,-0.2256],[3278,2,-3.42,-0.2812,70.9,19.8,-0.646,305004,2768840,0,"復興南路二段１９３巷","住宅大樓(11層+)",39.0,44.9,-0.1813,-0.0257,-0.1544],[3279,0,8.81,0.3621,121.0,33.9,0.187,305222,2768523,0,"敦化南路二段１７２巷","華廈(10層以下)",50.0,56.2,0.2997,0.1051,0.0446],[3280,0,8.74,0.365,120.5,33.9,0.198,305221,2768525,0,"敦化南路二段１７２巷","華廈(10層以下)",50.0,57.1,0.3021,0.0994,0.0472],[3281,2,-0.21,-0.1904,79.4,25.3,-0.602,305163,2768837,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.5,-0.0942,0.0143,-0.1437],[3282,2,-1.08,-0.1933,78.5,24.5,-0.595,305134,2768810,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.3,-0.0916,0.0009,-0.1422],[3283,0,8.38,0.492,136.4,33.3,0.267,305222,2768546,0,"敦化南路二段１７２巷","華廈(10層以下)",50.0,59.4,0.4103,0.2067,0.0638],[3284,2,-3.59,-0.3309,72.2,21.0,-0.617,305073,2768852,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,30.5,-0.2357,-0.0843,-0.1473],[3285,0,5.74,0.2976,124.0,33.3,0.26,305221,2768544,0,"敦化南路二段１７２巷","華廈(10層以下)",50.0,54.4,0.2349,0.119,0.0622],[3286,2,7.65,-0.0005,92.4,30.0,-0.327,305211,2768647,0,"和平東路三段","住宅大樓(11層+)",40.0,38.4,0.0675,0.0661,-0.078],[3287,0,6.45,0.3066,119.1,33.9,0.197,305221,2768525,0,"敦化南路二段１７２巷","華廈(10層以下)",50.0,66.0,0.2605,0.1039,0.0472],[3288,2,-1.46,-0.3529,74.3,22.0,-0.711,305050,2768745,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,33.6,-0.2213,-0.0648,-0.1699],[3289,2,1.43,-0.2222,83.2,26.1,-0.726,305137,2768719,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,33.7,-0.0839,0.0618,-0.1735],[3290,2,-2.51,-0.2588,82.0,19.6,-0.678,304971,2768842,0,"復興南路二段１９３巷","住宅大樓(11層+)",39.0,34.2,-0.1424,-0.0008,-0.1619],[3291,0,9.38,0.2931,118.1,33.5,0.195,305230,2768528,0,"敦化南路二段１７２巷","華廈(10層以下)",50.0,59.2,0.2432,0.0401,0.0467],[3292,2,-1.65,-0.4381,68.5,21.7,-0.699,305047,2768748,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,33.0,-0.31,-0.1502,-0.167],[3293,0,7.54,0.3247,123.2,33.9,0.191,305221,2768524,0,"敦化南路二段１７２巷","華廈(10層以下)",50.0,76.2,0.2957,0.1035,0.0456],[3294,2,0.46,-0.201,84.7,24.9,-0.696,305119,2768738,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,33.7,-0.0684,0.079,-0.1663],[3295,2,-1.65,-0.2872,79.7,21.7,-0.698,305047,2768749,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,33.0,-0.1595,0.0006,-0.1666],[3296,2,0.76,-0.2124,84.2,26.1,-0.67,305160,2768735,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,33.0,-0.0784,0.0512,-0.16],[3297,2,4.89,-0.1099,101.1,23.6,-0.682,304975,2768652,0,"和平東路三段","住宅大樓(11層+)",42.0,12.8,0.0306,0.19,-0.1628],[3298,2,0.06,-0.214,79.3,24.6,-0.631,305130,2768762,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,44.1,-0.0907,-0.0144,-0.1508],[3299,2,7.07,-0.2202,90.0,23.9,-0.864,305045,2768657,0,"和平東路二段","華廈(10層以下)",16.0,14.7,0.0077,0.0178,-0.2065],[3300,2,1.15,-0.0003,88.2,26.0,-0.807,305112,2768694,0,"和平東路三段１巷","華廈(10層以下)",44.0,77.3,0.2102,0.0483,-0.1929],[3301,2,-0.36,-0.2326,81.2,24.0,-0.72,305096,2768737,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,39.0,-0.1005,0.0276,-0.1721],[3302,2,2.09,-0.303,72.2,23.9,-0.863,305045,2768656,1,"大安路二段","華廈(10層以下)",40.0,39.6,-0.1101,-0.0745,-0.2061],[3303,2,5.07,-0.1896,84.6,23.6,-0.679,304974,2768651,0,"和平東路二段","住宅大樓(11層+)",39.0,37.8,-0.0472,-0.0798,-0.1622],[3304,0,9.25,-0.1232,96.2,31.5,0.21,305236,2768598,0,"和平東路三段","住宅大樓(11層+)",42.0,17.0,-0.1859,-0.1193,0.0502],[3305,2,-0.06,-0.136,87.8,25.0,-0.58,305152,2768797,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,35.3,-0.0303,0.048,-0.1385],[3306,2,0.36,-0.2945,76.5,25.1,-0.67,305128,2768744,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,38.5,-0.1738,-0.054,-0.1601],[3307,2,0.84,-0.3433,75.0,23.6,-0.68,304975,2768652,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.3,-0.2358,-0.0805,-0.1624],[3308,2,-0.36,-0.2166,85.5,24.3,-0.595,305131,2768793,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,26.3,-0.1178,0.0236,-0.1421],[3309,2,-2.71,-0.3633,73.0,19.6,-0.679,304975,2768847,0,"復興南路二段１９３巷","住宅大樓(11層+)",39.0,39.3,-0.2514,-0.0971,-0.1622],[3310,2,0.68,-0.2736,80.8,26.1,-0.669,305159,2768736,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,33.0,-0.151,-0.0101,-0.1599],[3311,2,0.08,-0.1949,90.3,24.1,-0.622,305118,2768842,0,"四維路１９８巷","住宅大樓(11層+)",39.0,30.6,-0.1014,0.0922,-0.1485],[3312,2,1.17,-0.2677,80.8,25.8,-0.73,305127,2768723,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,38.5,-0.139,0.0173,-0.1743],[3313,2,0.72,-0.2277,84.7,26.1,-0.673,305158,2768734,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,33.0,-0.1051,0.0391,-0.1608],[3314,2,8.67,-0.2834,78.6,28.3,-0.747,305154,2768667,0,"和平東路二段３５７巷","華廈(10層以下)",44.0,27.6,-0.0839,-0.0083,-0.1785],[3315,2,-1.72,-0.2706,82.5,22.4,-0.693,305102,2768903,0,"四維路１９８巷","住宅大樓(11層+)",39.0,30.5,-0.1547,0.0045,-0.1655],[3316,2,-2.66,-0.185,89.8,19.6,-0.679,304972,2768843,0,"復興南路二段１９３巷","住宅大樓(11層+)",39.0,34.2,-0.0777,0.0697,-0.1621],[3317,2,2.2,0.3613,161.0,23.6,-0.677,304974,2768652,0,"和平東路一段","住宅大樓(11層+)",53.0,54.9,0.5096,0.3226,-0.1618],[3318,2,-3.19,-0.1868,89.8,20.4,-0.648,305055,2768784,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,38.4,-0.0761,0.0514,-0.1548],[3319,2,-1.54,-0.2989,85.1,22.4,-0.693,305102,2768904,0,"四維路１９８巷","住宅大樓(11層+)",39.0,30.5,-0.1897,-0.0124,-0.1655],[3320,2,-2.59,-0.2722,87.7,21.0,-0.616,305076,2768851,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,30.5,-0.1805,-0.0008,-0.1472],[3321,2,-1.06,-0.251,88.2,23.3,-0.713,305115,2768901,0,"四維路１９８巷","住宅大樓(11層+)",39.0,30.5,-0.1299,0.0329,-0.1703],[3322,2,0.99,-0.0963,95.7,21.6,-0.629,305010,2768753,0,"和平東路二段３１１巷","華廈(10層以下)",37.0,35.9,0.0337,0.0987,-0.1503],[3323,1,9.34,0.0517,125.0,31.4,0.109,305211,2768599,0,"和平東路三段","住宅大樓(11層+)",42.0,9.6,0.0082,0.1248,0.0261],[3324,2,-0.47,-0.233,85.3,24.1,-0.667,305109,2768751,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,38.4,-0.1131,0.0077,-0.1594],[3325,2,-2.24,-0.2449,84.5,21.3,-0.678,305050,2768761,1,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,39.0,-0.1265,-0.015,-0.162],[3326,2,0.63,-0.328,82.3,24.1,-0.784,305019,2768651,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,33.0,-0.1959,-0.0437,-0.1872],[3327,2,0.94,-0.2819,85.0,23.6,-0.68,304974,2768651,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,38.4,-0.1799,-0.0539,-0.1624],[3328,2,0.42,-0.1045,95.7,20.2,-0.595,304972,2768788,0,"復興南路二段１９３巷","華廈(10層以下)",37.0,35.9,0.0112,0.0992,-0.1422],[3329,2,0.91,-0.3087,84.9,23.6,-0.681,304974,2768650,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,33.0,-0.209,-0.0404,-0.1626],[3330,2,0.92,-0.3264,79.3,23.6,-0.682,304975,2768650,0,"和平東路二段２６５巷","住宅大樓(11層+)",39.0,39.1,-0.2206,-0.1167,-0.1629],[3331,0,9.29,-0.038,110.4,31.5,0.221,305236,2768595,0,"和平東路三段","住宅大樓(11層+)",42.0,17.0,-0.1063,-0.0374,0.0529],[3332,2,0.15,-0.1962,92.0,25.3,-0.59,305169,2768784,1,"和平東路三段１巷","住宅大樓(11層+)",39.0,25.0,-0.099,0.05,-0.1409],[3333,2,5.43,-0.2864,79.5,25.8,-0.964,305094,2768642,1,"和平東路二段","住宅大樓(11層+)",39.0,37.8,-0.0654,-0.058,-0.2302],[3334,2,-0.4,-0.3034,82.2,21.7,-0.612,304992,2768743,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,38.5,-0.2184,-0.0791,-0.1461],[3335,2,-1.85,-0.3259,88.5,25.7,-0.659,305152,2768742,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,33.7,-0.1793,0.0074,-0.1574],[3336,2,6.99,-0.2727,82.9,28.3,-0.75,305155,2768668,0,"和平東路二段３５７巷","華廈(10層以下)",44.0,54.1,-0.0452,-0.0218,-0.1792],[3337,2,5.03,-0.4734,68.8,25.7,-0.877,305103,2768676,0,"和平東路三段１巷","華廈(10層以下)",44.0,47.1,-0.218,-0.2174,-0.2094],[3338,2,-2.44,-0.3088,85.4,21.0,-0.617,305074,2768850,1,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,30.5,-0.2031,-0.0225,-0.1473],[3339,2,0.67,-0.303,81.8,25.2,-0.592,305162,2768818,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.3,-0.1948,-0.0309,-0.1414],[3340,2,-2.67,-0.2308,87.3,19.7,-0.647,305002,2768840,0,"復興南路二段１９３巷","住宅大樓(11層+)",39.0,39.2,-0.1147,0.0004,-0.1546],[3341,2,1.06,-0.2569,84.1,25.7,-0.596,305177,2768817,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,35.3,-0.147,-0.0084,-0.1424],[3342,2,0.96,-0.2522,89.8,25.4,-0.65,305145,2768747,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,33.7,-0.1375,0.0839,-0.1553],[3343,2,-3.09,-0.277,88.3,20.0,-0.631,305042,2768820,0,"四維路１９８巷","住宅大樓(11層+)",39.0,30.6,-0.168,0.0269,-0.1508],[3344,2,-0.03,-0.2798,83.2,24.1,-0.666,305111,2768751,0,"和平東路二段３１１巷","住宅大樓(11層+)",39.0,38.4,-0.1538,0.0215,-0.1591],[3345,2,0.28,-0.2936,83.0,24.5,-0.595,305134,2768810,0,"和平東路三段１巷","住宅大樓(11層+)",39.0,31.3,-0.1871,-0.0252,-0.1422],[3346,2,0.92,-0.1991,84.6,24.6,-0.37,303620,2768396,0,"泰順街","華廈(10層以下)",44.0,55.1,-0.0467,-0.0428,-0.0885],[3347,2,-1.33,-0.2601,70.3,26.2,-0.652,303727,2768386,0,"辛亥路一段","住宅大樓(11層+)",37.0,35.1,-0.1321,-0.1213,-0.1558],[3348,2,-1.31,-0.2053,73.0,26.0,-0.657,303721,2768387,0,"辛亥路一段","住宅大樓(11層+)",37.0,40.4,-0.078,-0.0715,-0.157],[3349,2,-0.97,-0.2153,73.0,26.0,-0.657,303719,2768387,0,"辛亥路一段","住宅大樓(11層+)",37.0,41.2,-0.0961,-0.0707,-0.1569],[3350,1,1.94,-0.065,80.3,29.5,-0.004,303937,2768567,0,"新生南路三段","住宅大樓(11層+)",18.0,51.1,-0.0654,-0.1073,-0.0009],[3351,1,0.13,-0.0545,85.0,25.7,-0.033,303816,2768535,0,"溫州街","華廈(10層以下)",37.0,46.7,-0.0362,-0.0952,-0.0079],[3352,2,-0.7,-0.2274,77.9,25.5,-0.636,303701,2768398,0,"辛亥路一段","住宅大樓(11層+)",37.0,39.8,-0.1075,-0.0767,-0.1519],[3353,2,-0.57,-0.1732,81.1,26.0,-0.657,303720,2768386,0,"辛亥路一段","住宅大樓(11層+)",37.0,40.4,-0.041,-0.0276,-0.1568],[3354,2,-0.99,0.1525,120.8,25.5,-0.636,303701,2768398,0,"辛亥路二段","住宅大樓(11層+)",42.0,76.4,0.2808,0.3156,-0.1518],[3355,2,-0.52,-0.152,89.1,26.2,-0.653,303725,2768385,0,"辛亥路一段","住宅大樓(11層+)",37.0,35.1,-0.0227,0.0022,-0.1559],[3356,2,3.62,0.038,132.6,24.6,-0.368,303620,2768396,0,"泰順街","華廈(10層以下)",44.0,15.8,0.1666,0.1995,-0.0879],[3357,2,-3.34,-0.3687,78.9,25.5,-0.636,303701,2768397,0,"辛亥路二段","住宅大樓(11層+)",42.0,60.6,-0.2415,-0.1723,-0.1519],[3358,2,-3.0,-0.1885,92.8,25.5,-0.636,303701,2768397,1,"辛亥路二段","住宅大樓(11層+)",42.0,67.3,-0.0658,0.0046,-0.152],[3359,1,-2.17,-0.0006,106.0,26.3,0.031,303842,2768542,0,"新生南路三段２２巷","華廈(10層以下)",42.0,46.1,0.0158,-0.0024,0.0074],[3360,2,-0.62,-0.1837,85.4,25.7,-0.64,303713,2768402,0,"辛亥路一段","住宅大樓(11層+)",37.0,41.2,-0.0465,-0.0397,-0.153],[3361,2,-0.24,-0.3304,74.3,26.0,-0.657,303720,2768387,1,"辛亥路一段","住宅大樓(11層+)",37.0,40.4,-0.1909,-0.178,-0.1569],[3362,2,0.31,0.1168,125.3,20.0,-0.324,303404,2768542,0,"師大路５９巷","華廈(10層以下)",45.0,9.8,0.2127,0.0091,-0.0773],[3363,2,0.06,0.1177,126.3,20.1,-0.329,303408,2768543,0,"師大路５９巷","華廈(10層以下)",45.0,9.8,0.2109,-0.0091,-0.0787],[3364,1,-2.01,0.097,119.8,22.1,0.042,303238,2768578,1,"師大路６８巷","華廈(10層以下)",45.0,10.4,0.0694,-0.0148,0.0101],[3365,1,-1.96,0.1151,122.1,22.1,0.051,303233,2768575,0,"師大路６８巷","華廈(10層以下)",45.0,9.8,0.0858,0.0002,0.0121],[3366,2,0.19,0.2392,144.5,20.1,-0.33,303408,2768542,0,"師大路５９巷","華廈(10層以下)",45.0,8.3,0.3284,0.1036,-0.0787],[3367,2,0.08,0.1832,135.6,20.1,-0.33,303408,2768543,0,"師大路５９巷","華廈(10層以下)",45.0,8.8,0.2755,0.0493,-0.0789],[3368,2,0.05,0.2125,139.5,20.0,-0.326,303404,2768544,0,"師大路５９巷","華廈(10層以下)",45.0,9.8,0.3022,0.0897,-0.0778],[3369,1,-1.22,0.2424,140.0,22.3,0.057,303132,2768569,0,"浦城街４巷","華廈(10層以下)",54.0,25.4,0.1978,0.1345,0.0136],[3370,2,0.08,0.2322,150.0,20.1,-0.329,303407,2768543,1,"師大路５９巷","華廈(10層以下)",45.0,8.8,0.3221,0.0952,-0.0785],[3371,1,-1.94,0.2207,143.1,22.1,0.066,303227,2768572,0,"師大路６８巷","華廈(10層以下)",45.0,9.6,0.1853,0.0998,0.0159],[3372,2,0.55,0.2487,156.5,20.1,-0.329,303408,2768542,0,"師大路５９巷","華廈(10層以下)",45.0,8.3,0.3441,0.0959,-0.0786],[3373,1,-0.95,0.2189,145.4,22.4,0.049,303130,2768573,0,"浦城街４巷","華廈(10層以下)",55.0,15.2,0.1824,0.0884,0.0117],[3374,2,0.34,0.2359,152.8,20.0,-0.324,303404,2768542,0,"師大路５９巷","華廈(10層以下)",45.0,9.8,0.3333,0.0907,-0.0773],[3375,2,0.41,0.2791,159.9,20.1,-0.331,303408,2768544,0,"師大路５９巷","華廈(10層以下)",45.0,8.8,0.3788,0.1276,-0.0791],[3376,1,-7.4,0.1293,104.7,19.2,0.063,303304,2768530,0,"師大路６８巷","華廈(10層以下)",44.0,53.5,0.1228,0.1916,0.0151],[3377,1,-2.03,0.0373,88.8,21.7,0.124,303182,2768547,0,"浦城街","華廈(10層以下)",41.0,50.1,-0.0038,0.0075,0.0297],[3378,1,-0.9,-0.1326,79.6,21.7,0.124,303181,2768548,0,"浦城街","華廈(10層以下)",41.0,51.5,-0.1644,-0.1261,0.0296],[3379,0,2.83,-0.0344,99.3,23.6,0.192,304496,2768718,0,"和平東路二段","住宅大樓(11層+)",38.0,29.4,-0.0832,-0.0854,0.0458],[3380,0,6.91,0.3146,119.9,33.4,0.149,304398,2768889,0,"瑞安街２５６巷","華廈(10層以下)",47.0,83.2,0.2987,0.1273,0.0356],[3381,0,7.15,-0.1303,80.3,34.2,0.141,304377,2768776,0,"瑞安街２７６巷","華廈(10層以下)",43.0,67.0,-0.1445,-0.207,0.0337],[3382,0,4.15,-0.0569,90.2,24.2,0.178,304486,2768716,0,"和平東路二段","住宅大樓(11層+)",13.0,42.8,-0.0838,-0.0321,0.0425],[3383,1,4.83,-0.0504,94.2,26.1,0.05,304459,2768666,0,"和平東路二段９０巷","住宅大樓(11層+)",35.0,38.1,-0.0651,-0.0589,0.012],[3384,0,-3.63,-0.0785,115.1,22.3,0.271,304533,2768805,0,"和平東路二段１０７巷","華廈(10層以下)",47.0,14.6,-0.1517,-0.1742,0.0647],[3385,0,-2.0,0.026,89.1,22.7,0.289,304510,2768770,0,"和平東路二段１０７巷","華廈(10層以下)",32.0,93.0,-0.014,-0.0097,0.069],[3386,0,2.18,0.0822,116.6,24.2,0.18,304486,2768718,0,"和平東路二段","住宅大樓(11層+)",13.0,51.1,0.0788,0.0837,0.043],[3387,0,-2.15,0.2386,150.3,27.0,0.269,304461,2768812,0,"瑞安街１４９巷","住宅大樓(11層+)",56.0,47.5,0.1568,0.1121,0.0642],[3388,0,2.42,0.0518,122.9,29.2,0.234,304438,2768839,1,"瑞安街","華廈(10層以下)",44.0,27.7,0.0112,-0.0121,0.0558],[3389,1,4.99,-0.1042,97.3,26.1,0.049,304457,2768665,0,"和平東路二段９０巷","住宅大樓(11層+)",35.0,33.0,-0.11,-0.1383,0.0116],[3390,1,5.1,-0.0542,101.2,26.1,0.052,304459,2768666,0,"和平東路二段９０巷","住宅大樓(11層+)",35.0,36.1,-0.0617,-0.0797,0.0123],[3391,0,-4.72,0.2562,136.9,18.1,0.277,303296,2768456,0,"師大路８０巷","華廈(10層以下)",45.0,22.1,0.1724,0.1175,0.0662],[3392,2,-3.88,0.1953,140.3,18.5,-0.236,303371,2768390,0,"師大路１０５巷","華廈(10層以下)",46.0,10.0,0.2245,0.0176,-0.0564],[3393,2,-3.81,0.0936,127.1,18.5,-0.238,303372,2768389,0,"師大路１０５巷","華廈(10層以下)",46.0,10.1,0.1213,-0.0813,-0.0568],[3394,2,-2.59,-0.1165,90.9,18.5,-0.236,303371,2768390,0,"師大路１０５巷","華廈(10層以下)",25.0,38.9,-0.0628,-0.0473,-0.0563],[3395,2,-3.47,0.2419,159.4,18.5,-0.234,303371,2768391,0,"師大路１０５巷","華廈(10層以下)",46.0,8.3,0.2745,0.0718,-0.0559],[3396,1,-3.57,0.0232,91.0,20.6,-0.006,304552,2770622,0,"忠孝東路三段２１７巷","華廈(10層以下)",1.0,54.7,0.0598,0.0233,-0.0015],[3397,1,-4.9,0.1019,118.5,22.0,-0.003,304496,2770618,0,"忠孝東路三段２４８巷","華廈(10層以下)",48.0,20.8,0.0924,0.1295,-0.0008],[3398,1,0.72,-0.1849,87.4,21.3,-0.005,304528,2770620,1,"忠孝東路三段２１７巷","華廈(10層以下)",1.0,52.7,-0.0727,-0.0273,-0.0012],[3399,1,-1.68,-0.0619,90.1,22.2,-0.002,304497,2770622,0,"忠孝東路三段２１７巷","華廈(10層以下)",1.0,52.7,-0.0216,-0.0059,-0.0005],[3400,1,-2.83,0.0315,98.8,20.6,-0.006,304552,2770622,0,"忠孝東路三段２１７巷","華廈(10層以下)",1.0,54.7,0.0731,0.0507,-0.0014],[3401,1,0.83,0.0497,93.0,22.2,-0.002,304497,2770622,1,"忠孝東路三段２１７巷","華廈(10層以下)",1.0,52.7,0.0729,0.0622,-0.0005],[3402,1,-4.16,0.044,106.0,17.5,-0.049,304625,2770635,0,"忠孝東路三段２５１巷","華廈(10層以下)",28.0,40.5,0.0537,0.0483,-0.0118],[3403,1,1.28,-0.2276,90.1,22.2,-0.004,304483,2770621,0,"忠孝東路三段２１７巷","華廈(10層以下)",1.0,52.7,-0.1137,-0.1209,-0.0009],[3404,1,0.96,-0.2359,79.4,21.8,-0.144,303714,2767783,0,"羅斯福路三段","住宅大樓(11層+)",31.0,16.7,-0.2135,-0.1102,-0.0344],[3405,1,2.29,-0.2443,83.8,22.0,-0.143,303719,2767786,0,"羅斯福路三段","住宅大樓(11層+)",31.0,17.3,-0.2122,-0.0854,-0.0343],[3406,1,8.43,-0.0903,92.5,25.9,-0.143,303774,2767742,0,"新生南路三段","華廈(10層以下)",42.0,43.5,-0.0436,0.0196,-0.0341],[3407,1,1.9,-0.1543,99.2,22.0,-0.143,303720,2767784,0,"羅斯福路三段","住宅大樓(11層+)",31.0,13.1,-0.1301,-0.0172,-0.0343],[3408,1,-2.34,0.0582,100.0,20.2,-0.145,303690,2767810,1,"羅斯福路三段","住宅大樓(11層+)",48.0,100.8,0.1017,0.1692,-0.0347],[3409,1,1.8,0.0077,115.8,21.8,-0.144,303715,2767782,0,"羅斯福路三段","住宅大樓(11層+)",31.0,15.9,0.0301,0.1477,-0.0344],[3410,1,1.92,-0.0655,109.4,22.0,-0.144,303718,2767785,0,"羅斯福路三段","住宅大樓(11層+)",31.0,11.5,-0.0428,0.0743,-0.0343],[3411,2,-4.29,-0.0183,102.3,20.9,-0.322,303523,2768298,0,"泰順街６２巷","華廈(10層以下)",45.0,26.0,0.0481,-0.0585,-0.0768],[3412,2,-3.21,0.0315,105.3,19.2,-0.205,303425,2768408,0,"龍泉街","華廈(10層以下)",48.0,31.3,0.0593,0.009,-0.049],[3413,2,-3.69,0.083,119.2,21.3,-0.262,303505,2768328,0,"泰順街６０巷","華廈(10層以下)",48.0,32.6,0.1431,0.072,-0.0626],[3414,2,-3.27,0.2132,142.8,19.1,-0.272,303392,2768367,0,"師大路１０５巷","華廈(10層以下)",46.0,10.2,0.2512,0.0363,-0.0651],[3415,2,-3.21,0.0339,105.6,19.2,-0.205,303425,2768409,0,"龍泉街","華廈(10層以下)",48.0,31.3,0.0617,0.0112,-0.0491],[3416,2,-3.3,0.1409,139.2,19.0,-0.275,303390,2768367,0,"師大路１０５巷","華廈(10層以下)",46.0,10.8,0.1786,-0.032,-0.0657],[3417,2,-5.65,0.1483,145.9,19.0,-0.271,303391,2768368,0,"師大路１０５巷","華廈(10層以下)",46.0,20.7,0.2041,0.0336,-0.0647],[3418,2,-1.06,0.1216,124.6,21.3,-0.238,303496,2768335,0,"泰順街６０巷","華廈(10層以下)",48.0,27.7,0.1672,0.0958,-0.0569],[3419,2,-2.36,-0.5072,63.7,17.9,-0.396,303331,2768296,0,"師大路１２７巷","華廈(10層以下)",38.0,38.6,-0.4162,-0.3598,-0.0946],[3420,2,-3.09,0.1748,146.2,19.0,-0.274,303389,2768368,0,"師大路１０５巷","華廈(10層以下)",46.0,10.3,0.2242,0.014,-0.0655],[3421,2,-4.62,-0.3627,73.4,22.8,-0.405,303593,2768286,0,"辛亥路一段","住宅大樓(11層+)",43.0,57.3,-0.3044,-0.1414,-0.0967],[3422,2,3.05,0.1001,96.6,26.8,-0.256,303691,2768222,0,"溫州街５２巷","華廈(10層以下)",39.0,44.0,0.1514,0.0979,-0.0611],[3423,2,2.46,-0.016,95.7,26.4,-0.335,303676,2768253,0,"辛亥路一段","華廈(10層以下)",41.0,22.6,0.0433,-0.0134,-0.0801],[3424,2,-1.39,-0.1407,90.3,23.6,-0.417,303602,2768298,0,"辛亥路一段","住宅大樓(11層+)",43.0,44.3,-0.1063,0.0613,-0.0997],[3425,1,-0.01,-0.3409,69.4,20.8,-0.096,303565,2768124,0,"羅斯福路三段２６９巷","華廈(10層以下)",37.0,37.5,-0.3239,-0.3439,-0.0229],[3426,2,-1.0,-0.2952,75.8,23.6,-0.42,303603,2768297,0,"辛亥路一段","住宅大樓(11層+)",43.0,60.4,-0.2367,-0.0657,-0.1002],[3427,2,-2.97,-0.3469,79.1,23.6,-0.421,303603,2768298,0,"辛亥路一段","住宅大樓(11層+)",43.0,62.4,-0.2835,-0.1008,-0.1005],[3428,2,-3.26,-0.2647,86.0,23.6,-0.418,303602,2768299,0,"辛亥路一段","住宅大樓(11層+)",43.0,59.4,-0.1962,-0.0348,-0.1],[3429,2,1.02,-0.1232,82.9,24.8,-0.339,303648,2768232,0,"辛亥路一段","住宅大樓(11層+)",17.0,39.6,-0.0566,-0.0476,-0.0811],[3430,1,0.99,0.0727,98.0,25.0,-0.098,303685,2768086,0,"溫州街７４巷","無電梯公寓",18.0,16.0,0.0574,-0.0095,-0.0234],[3431,2,3.31,0.1326,106.3,26.4,-0.183,303696,2768156,0,"溫州街５８巷","華廈(10層以下)",37.0,46.6,0.1778,0.1406,-0.0437],[3432,2,-0.25,-0.1704,83.3,23.2,-0.357,303628,2768217,0,"辛亥路一段","住宅大樓(11層+)",17.0,40.8,-0.104,-0.0863,-0.0852],[3433,2,-0.11,-0.1848,82.6,23.2,-0.357,303629,2768218,1,"辛亥路一段","住宅大樓(11層+)",17.0,40.8,-0.1222,-0.095,-0.0852],[3434,1,6.45,-0.0573,92.9,29.5,-0.12,303793,2768099,0,"溫州街","華廈(10層以下)",29.0,44.4,-0.0328,-0.0422,-0.0286],[3435,1,6.62,-0.0398,94.2,29.8,-0.116,303798,2768092,0,"溫州街","華廈(10層以下)",29.0,44.4,-0.0146,-0.028,-0.0277],[3436,2,-0.54,-0.0992,102.9,23.6,-0.419,303603,2768300,1,"辛亥路一段","住宅大樓(11層+)",43.0,53.4,-0.0413,0.1201,-0.1],[3437,2,3.34,0.0488,106.3,25.2,-0.287,303665,2768205,0,"羅斯福路三段２６９巷","華廈(10層以下)",26.0,43.6,0.1271,0.0859,-0.0684],[3438,2,4.75,0.1577,116.3,27.9,-0.199,303722,2768223,1,"溫州街５２巷","華廈(10層以下)",39.0,45.0,0.2124,0.1361,-0.0476],[3439,1,2.89,0.3549,152.9,31.5,-0.101,303826,2768065,0,"新生南路三段７０巷","住宅大樓(11層+)",56.0,50.4,0.3595,0.3065,-0.0241],[3440,2,1.53,-0.176,85.1,24.8,-0.339,303648,2768231,0,"辛亥路一段","住宅大樓(11層+)",18.0,39.6,-0.1085,-0.0998,-0.081],[3441,2,-2.64,-0.2578,98.1,23.6,-0.42,303603,2768298,0,"辛亥路一段","住宅大樓(11層+)",43.0,50.8,-0.1945,-0.0354,-0.1002],[3442,1,1.32,-0.0043,96.9,25.0,-0.099,303683,2768088,0,"溫州街７４巷","無電梯公寓",18.0,16.6,-0.0119,-0.1054,-0.0236],[3443,2,-1.91,-0.1232,90.9,20.9,-0.386,303543,2768245,0,"辛亥路一段","住宅大樓(11層+)",43.0,46.7,-0.0708,-0.0083,-0.0921],[3444,1,4.99,-0.1735,91.3,27.3,-0.118,303743,2768081,1,"溫州街７４巷","華廈(10層以下)",21.0,24.1,-0.1378,-0.2138,-0.0282],[3445,2,-1.44,-0.1578,102.0,22.9,-0.405,303592,2768288,0,"辛亥路一段","住宅大樓(11層+)",43.0,40.7,-0.1035,0.0266,-0.0967],[3446,1,2.33,0.1072,119.8,30.8,-0.101,303816,2768066,0,"新生南路三段７０巷","住宅大樓(11層+)",56.0,50.5,0.1102,0.0637,-0.0241],[3447,1,5.35,0.0653,91.7,24.4,0.03,305552,2770298,0,"忠孝東路四段１７０巷","華廈(10層以下)",43.0,82.9,0.0815,0.0374,0.0072],[3448,0,0.01,0.2872,137.2,21.8,0.764,305346,2770458,0,"敦化南路一段１７７巷","華廈(10層以下)",51.0,18.1,0.0692,0.0843,0.1824],[3449,0,0.07,0.3295,139.6,21.8,0.773,305345,2770457,0,"敦化南路一段１７７巷","華廈(10層以下)",51.0,23.7,0.1109,0.1111,0.1846],[3450,1,-4.35,0.1002,118.1,16.5,0.116,305552,2770652,0,"敦化南路一段１７７巷","華廈(10層以下)",46.0,11.1,0.021,-0.0585,0.0278],[3451,2,2.91,-0.152,89.5,20.2,-0.181,305477,2770459,0,"忠孝東路四段","住宅大樓(11層+)",35.0,19.4,-0.1409,-0.0441,-0.0433],[3452,1,-5.6,0.203,102.0,16.1,0.016,305696,2770350,0,"仁愛路四段１５１巷","住宅大樓(11層+)",43.0,65.7,0.1393,0.0176,0.0039],[3453,1,4.64,-0.208,83.5,24.4,0.03,305551,2770297,0,"忠孝東路四段１７０巷","華廈(10層以下)",43.0,39.8,-0.1994,-0.0612,0.0072],[3454,0,2.99,0.2811,117.0,27.0,0.207,305657,2770120,1,"仁愛路四段","住宅大樓(11層+)",36.0,43.8,0.1751,0.0936,0.0494],[3455,0,3.75,0.2972,120.0,27.5,0.145,305636,2770137,0,"安和路一段","住宅大樓(11層+)",36.0,43.7,0.2027,0.1344,0.0345],[3456,1,4.72,-0.1344,89.9,24.5,0.038,305543,2770297,0,"忠孝東路四段１７０巷","華廈(10層以下)",43.0,39.6,-0.1273,0.0097,0.0091],[3457,1,-0.83,-0.0837,98.8,19.6,-0.061,305600,2770379,0,"敦化南路一段２３３巷","華廈(10層以下)",42.0,13.2,-0.1175,-0.0167,-0.0147],[3458,1,-5.26,0.0893,99.2,18.9,-0.048,305668,2770339,0,"仁愛路四段１５１巷","住宅大樓(11層+)",42.0,61.5,0.0563,0.0079,-0.0116],[3459,1,-5.55,0.0238,96.2,18.7,-0.043,305672,2770340,0,"仁愛路四段１５１巷","住宅大樓(11層+)",42.0,53.6,-0.0129,-0.0379,-0.0104],[3460,1,5.27,0.0304,88.5,25.7,0.131,305656,2770169,0,"安和路一段４９巷","華廈(10層以下)",10.0,46.3,-0.0118,-0.0547,0.0313],[3461,1,6.63,0.1052,108.7,30.2,0.058,305568,2770148,0,"安和路一段","住宅大樓(11層+)",14.0,15.5,0.0481,-0.0002,0.014],[3462,1,4.67,-0.1994,84.5,24.5,0.038,305542,2770299,0,"忠孝東路四段１７０巷","華廈(10層以下)",43.0,38.6,-0.1917,-0.0533,0.009],[3463,2,1.34,0.028,94.4,17.5,-0.177,305590,2770510,0,"忠孝東路四段","住宅大樓(11層+)",22.0,49.6,0.049,0.0573,-0.0422],[3464,1,4.37,0.09,100.3,23.4,0.005,305540,2770322,0,"忠孝東路四段１７０巷","華廈(10層以下)",43.0,68.4,0.1082,0.1126,0.0012],[3465,1,6.78,0.0928,89.7,26.5,-0.013,305616,2770225,0,"仁愛路四段３４５巷","華廈(10層以下)",3.0,54.6,0.0958,-0.0031,-0.003],[3466,1,6.99,0.1277,95.4,30.2,0.06,305570,2770147,0,"安和路一段","住宅大樓(11層+)",14.0,50.3,0.0809,-0.0352,0.0143],[3467,0,-4.94,0.3706,125.1,18.6,0.512,305434,2770572,0,"敦化南路一段","住宅大樓(11層+)",38.0,80.5,0.2133,0.2453,0.1223],[3468,1,-6.13,0.1293,116.2,16.9,0.132,305535,2770650,0,"敦化南路一段１７７巷","華廈(10層以下)",48.0,37.6,0.068,0.0901,0.0316],[3469,2,1.15,-0.018,105.1,17.5,-0.178,305589,2770511,0,"忠孝東路四段","住宅大樓(11層+)",22.0,16.2,-0.0109,0.0655,-0.0425],[3470,2,2.51,-0.0655,96.6,19.1,-0.182,305527,2770470,0,"忠孝東路四段","住宅大樓(11層+)",14.0,16.1,-0.0395,0.0229,-0.0435],[3471,1,-4.6,-0.0251,102.5,15.7,-0.01,305623,2770615,0,"敦化南路一段１８７巷","華廈(10層以下)",43.0,12.6,-0.0727,-0.1269,-0.0023],[3472,1,2.93,0.4607,127.5,23.4,0.004,305540,2770323,1,"忠孝東路四段１７０巷","華廈(10層以下)",38.0,68.1,0.4393,0.2676,0.001],[3473,1,-1.03,0.0007,100.4,21.0,0.022,305438,2770465,0,"忠孝東路四段","住宅大樓(11層+)",36.0,22.1,-0.0645,-0.073,0.0052],[3474,0,3.57,0.2653,105.1,21.5,0.772,305264,2770441,0,"忠孝東路四段","住宅大樓(11層+)",1.0,65.2,0.104,0.0644,0.1844],[3475,1,-0.81,-0.1871,83.6,19.7,-0.06,305602,2770377,0,"敦化南路一段２３３巷","華廈(10層以下)",42.0,26.3,-0.2138,-0.1732,-0.0143],[3476,1,4.6,-0.1803,85.8,24.4,0.032,305551,2770298,0,"忠孝東路四段１７０巷","華廈(10層以下)",43.0,39.4,-0.1714,-0.035,0.0076],[3477,1,1.18,0.2342,107.5,24.5,0.04,305530,2770297,1,"忠孝東路四段１７０巷","華廈(10層以下)",44.0,79.1,0.2189,0.0753,0.0095],[3478,1,0.37,-0.0868,99.1,19.7,-0.06,305600,2770377,0,"敦化南路一段２３３巷","華廈(10層以下)",42.0,26.3,-0.1064,-0.041,-0.0144],[3479,0,4.61,0.2019,105.1,21.5,0.769,305263,2770439,0,"忠孝東路四段","住宅大樓(11層+)",1.0,65.2,0.0518,0.0233,0.1838],[3480,1,0.34,-0.0801,88.8,19.9,-0.023,305730,2770263,1,"忠孝東路四段２１６巷","華廈(10層以下)",37.0,39.4,-0.0985,-0.0469,-0.0055],[3481,1,0.34,-0.0885,88.1,19.9,-0.022,305730,2770264,0,"忠孝東路四段２１６巷","華廈(10層以下)",37.0,39.3,-0.1073,-0.056,-0.0052],[3482,1,-3.15,0.2265,140.6,16.5,0.115,305552,2770651,0,"敦化南路一段１７７巷","華廈(10層以下)",46.0,15.9,0.1568,0.1096,0.0276],[3483,2,2.33,-0.1329,92.2,17.5,-0.178,305590,2770511,0,"忠孝東路四段","住宅大樓(11層+)",22.0,33.8,-0.1082,-0.0521,-0.0425],[3484,1,5.63,0.1757,110.8,27.0,0.007,305548,2770231,0,"安和路一段","住宅大樓(11層+)",14.0,45.1,0.1477,0.0578,0.0016],[3485,1,7.6,0.1095,116.2,30.2,0.06,305569,2770147,1,"安和路一段","住宅大樓(11層+)",14.0,15.5,0.0636,0.0336,0.0143],[3486,1,-3.31,0.062,121.0,16.5,0.116,305552,2770651,0,"敦化南路一段１７７巷","華廈(10層以下)",46.0,11.4,-0.0062,-0.073,0.0276],[3487,0,4.41,0.1917,119.4,27.5,0.144,305635,2770137,0,"安和路一段","住宅大樓(11層+)",36.0,32.7,0.1115,0.0564,0.0343],[3488,1,-0.69,0.109,109.3,18.1,-0.067,305608,2770415,0,"忠孝東路四段１７０巷","華廈(10層以下)",42.0,48.0,0.0994,0.09,-0.0161],[3489,1,3.41,-0.015,89.2,23.4,0.021,305663,2770243,0,"安和路一段２１巷","華廈(10層以下)",42.0,53.8,-0.0394,0.028,0.0051],[3490,1,-3.17,0.1523,133.0,16.6,0.111,305552,2770644,1,"敦化南路一段１７７巷","華廈(10層以下)",46.0,10.6,0.0849,0.019,0.0266],[3491,0,6.54,0.0721,94.7,26.0,0.145,305657,2770151,0,"安和路一段４９巷","華廈(10層以下)",15.0,57.0,0.033,0.0331,0.0347],[3492,1,0.21,-0.2027,93.4,19.6,-0.06,305602,2770377,0,"敦化南路一段２３３巷","華廈(10層以下)",42.0,13.2,-0.2261,-0.1091,-0.0144],[3493,1,7.74,0.0649,111.6,30.2,0.058,305566,2770147,0,"安和路一段","住宅大樓(11層+)",14.0,15.5,0.0167,-0.0053,0.0139],[3494,1,-0.02,-0.0523,107.9,19.6,-0.061,305608,2770373,0,"敦化南路一段２３３巷","華廈(10層以下)",42.0,13.2,-0.072,0.0361,-0.0145],[3495,2,5.97,0.3217,130.1,28.4,-0.578,305330,2770178,0,"仁愛路四段","住宅大樓(11層+)",17.0,46.8,0.4372,0.2574,-0.1382],[3496,1,8.01,0.1837,116.0,30.5,0.106,305589,2770110,0,"仁愛路四段","住宅大樓(11層+)",14.0,33.4,0.128,0.08,0.0252],[3497,2,1.87,-0.1902,93.9,17.5,-0.18,305590,2770514,0,"忠孝東路四段","住宅大樓(11層+)",23.0,14.9,-0.1664,-0.0898,-0.0431],[3498,2,2.06,-0.2154,90.8,17.5,-0.179,305591,2770513,0,"忠孝東路四段","住宅大樓(11層+)",23.0,18.3,-0.1947,-0.1142,-0.0428],[3499,1,-0.0,-0.1779,94.9,19.6,-0.062,305600,2770379,1,"敦化南路一段２３３巷","華廈(10層以下)",42.0,13.2,-0.1953,-0.0928,-0.0147],[3500,1,-3.55,-0.0363,106.2,15.7,-0.012,305623,2770614,0,"敦化南路一段１８７巷","華廈(10層以下)",43.0,16.2,-0.0708,-0.1117,-0.0028],[3501,0,-2.48,0.1955,111.1,18.1,0.487,305421,2770594,0,"敦化南路一段","住宅大樓(11層+)",38.0,60.8,0.0386,0.0554,0.1164],[3502,1,0.39,-0.07,89.8,19.9,-0.024,305731,2770262,0,"忠孝東路四段２１６巷","華廈(10層以下)",36.0,41.2,-0.0878,-0.0397,-0.0056],[3503,2,1.26,-0.1105,90.2,18.0,-0.181,305563,2770512,0,"忠孝東路四段","住宅大樓(11層+)",12.0,61.4,-0.0534,0.0097,-0.0433],[3504,1,0.85,-0.0848,85.0,20.3,-0.012,305685,2770290,0,"仁愛路四段１５１巷","華廈(10層以下)",43.0,50.8,-0.1067,-0.0729,-0.0028],[3505,1,-3.35,-0.0441,104.0,15.7,0.001,305622,2770617,0,"敦化南路一段１８７巷","華廈(10層以下)",43.0,20.7,-0.084,-0.1154,0.0001],[3506,1,-3.54,0.0363,117.6,16.6,0.111,305552,2770645,1,"敦化南路一段１７７巷","華廈(10層以下)",46.0,13.4,-0.0332,-0.0954,0.0266],[3507,2,1.78,-0.1731,96.3,17.5,-0.177,305589,2770510,0,"忠孝東路四段","住宅大樓(11層+)",23.0,17.2,-0.1598,-0.0734,-0.0423],[3508,1,6.42,0.0234,94.9,28.6,0.028,305586,2770186,1,"安和路一段","住宅大樓(11層+)",13.0,44.8,-0.0112,-0.1127,0.0067],[3509,1,7.23,0.0274,100.1,29.6,0.036,305534,2770182,0,"安和路一段","住宅大樓(11層+)",14.0,34.3,-0.0125,-0.0771,0.0086],[3510,0,-2.56,0.1657,110.0,18.1,0.484,305421,2770595,0,"敦化南路一段","住宅大樓(11層+)",38.0,60.8,-0.0017,0.0347,0.1156],[3511,1,3.71,-0.0772,102.5,20.3,-0.131,305471,2770468,0,"忠孝東路四段","住宅大樓(11層+)",35.0,22.4,-0.0726,0.0288,-0.0314],[3512,1,-8.3,0.1285,110.6,14.7,-0.042,305680,2770389,0,"仁愛路四段１５１巷","住宅大樓(11層+)",43.0,68.8,0.0996,0.0484,-0.01],[3513,1,-3.5,0.08,124.8,16.6,0.112,305552,2770645,1,"敦化南路一段１７７巷","華廈(10層以下)",46.0,10.6,0.0076,-0.0575,0.0268],[3514,1,3.33,-0.0761,87.0,22.9,0.039,305706,2770197,0,"仁愛路四段３４５巷","華廈(10層以下)",16.0,44.4,-0.098,-0.0946,0.0093],[3515,1,0.22,-0.0717,99.3,19.6,-0.061,305599,2770378,0,"敦化南路一段２３３巷","華廈(10層以下)",42.0,32.5,-0.0969,-0.0524,-0.0146],[3516,1,-3.08,0.2921,137.7,16.9,0.131,305536,2770651,0,"敦化南路一段１７７巷","華廈(10層以下)",48.0,33.1,0.2215,0.2168,0.0313],[3517,0,4.33,0.2318,108.7,21.5,0.772,305264,2770440,0,"忠孝東路四段","住宅大樓(11層+)",1.0,66.7,0.0758,0.0468,0.1844],[3518,1,-1.14,-0.0158,92.3,15.9,-0.089,305638,2770460,0,"忠孝東路四段","住宅大樓(11層+)",16.0,74.9,0.0177,0.0081,-0.0213],[3519,0,-1.42,0.0703,100.9,17.8,0.268,305474,2770647,0,"敦化南路一段１７７巷","華廈(10層以下)",38.0,50.0,-0.0199,0.0459,0.064],[3520,1,2.4,0.0193,94.8,20.7,-0.065,305607,2770350,0,"敦化南路一段２３３巷","華廈(10層以下)",13.0,49.6,0.0269,0.0049,-0.0155],[3521,1,-0.19,-0.1684,97.3,19.6,-0.063,305600,2770380,0,"敦化南路一段２３３巷","華廈(10層以下)",42.0,13.2,-0.194,-0.0859,-0.015],[3522,2,2.72,-0.1002,102.5,18.1,-0.174,305562,2770502,0,"忠孝東路四段","住宅大樓(11層+)",12.0,15.1,-0.0724,-0.0085,-0.0415],[3523,2,3.69,-0.0907,102.5,20.2,-0.181,305478,2770460,0,"忠孝東路四段","住宅大樓(11層+)",35.0,19.6,-0.0755,0.0377,-0.0433],[3524,1,4.46,0.1461,114.3,27.8,0.116,305626,2770141,0,"安和路一段","住宅大樓(11層+)",36.0,35.0,0.067,0.0038,0.0276],[3525,2,3.11,-0.0443,109.3,18.1,-0.173,305563,2770502,0,"忠孝東路四段","住宅大樓(11層+)",12.0,16.9,-0.0255,0.0582,-0.0413],[3526,1,3.65,-0.1696,93.9,20.3,-0.134,305473,2770470,1,"忠孝東路四段","住宅大樓(11層+)",35.0,21.1,-0.1638,-0.0616,-0.0321],[3527,1,-2.02,-0.044,107.3,15.7,-0.005,305622,2770616,0,"敦化南路一段１８７巷","華廈(10層以下)",43.0,16.8,-0.0826,-0.1393,-0.0012],[3528,2,2.85,-0.0927,95.7,18.1,-0.174,305562,2770503,0,"忠孝東路四段","住宅大樓(11層+)",12.0,32.0,-0.0582,-0.0288,-0.0416],[3529,1,3.56,0.297,116.0,23.4,0.006,305540,2770321,0,"忠孝東路四段１７０巷","華廈(10層以下)",38.0,68.1,0.283,0.1198,0.0014],[3530,1,2.32,0.0242,92.7,20.4,-0.074,305618,2770352,0,"敦化南路一段２３３巷","華廈(10層以下)",13.0,56.1,0.0349,-0.0087,-0.0177],[3531,1,-3.33,0.2021,140.2,16.6,0.112,305552,2770645,1,"敦化南路一段１７７巷","華廈(10層以下)",46.0,13.4,0.1268,0.0783,0.0268],[3532,1,-1.01,0.0316,92.6,15.9,-0.092,305638,2770461,0,"忠孝東路四段","住宅大樓(11層+)",16.0,85.1,0.0686,0.0332,-0.0219],[3533,1,7.52,0.0494,92.5,26.5,-0.013,305617,2770227,0,"仁愛路四段３４５巷","華廈(10層以下)",3.0,54.6,0.0575,-0.0289,-0.003],[3534,1,-3.5,-0.0796,112.2,16.5,0.117,305552,2770652,0,"敦化南路一段１７７巷","華廈(10層以下)",46.0,11.6,-0.1585,-0.1998,0.0279],[3535,1,-3.51,0.0011,120.5,16.5,0.115,305553,2770652,0,"敦化南路一段１７７巷","華廈(10層以下)",46.0,13.4,-0.0761,-0.1149,0.0276],[3536,2,1.02,-0.2336,84.9,18.1,-0.175,305561,2770504,0,"忠孝東路四段","住宅大樓(11層+)",12.0,60.6,-0.184,-0.1101,-0.0418],[3537,1,-0.28,0.0176,106.7,18.9,-0.066,305618,2770381,0,"敦化南路一段２３３巷","華廈(10層以下)",42.0,47.8,-0.0035,-0.0012,-0.0157],[3538,2,1.99,-0.1166,107.7,18.4,-0.181,305539,2770514,0,"忠孝東路四段","住宅大樓(11層+)",36.0,11.8,-0.1093,0.0088,-0.0431],[3539,1,-3.27,0.0854,108.7,15.4,-0.109,305628,2770595,0,"敦化南路一段１８７巷","華廈(10層以下)",41.0,49.7,0.0766,0.0857,-0.0261],[3540,1,-2.0,-0.1829,88.5,20.1,-0.009,305714,2770261,0,"忠孝東路四段２１６巷","華廈(10層以下)",36.0,52.3,-0.1935,-0.0414,-0.0022],[3541,1,-1.51,-0.199,87.0,20.0,-0.073,305640,2770346,0,"敦化南路一段２３３巷","華廈(10層以下)",42.0,59.8,-0.2,-0.1515,-0.0174],[3542,1,-1.1,-0.0919,94.4,23.4,-0.01,305650,2770270,1,"仁愛路四段１５１巷","住宅大樓(11層+)",43.0,61.9,-0.1277,-0.088,-0.0023],[3543,2,1.75,-0.0335,116.3,17.5,-0.179,305590,2770513,0,"忠孝東路四段","住宅大樓(11層+)",23.0,17.5,-0.0206,0.0787,-0.0428],[3544,1,7.76,0.0954,103.7,29.8,0.04,305544,2770171,0,"安和路一段","住宅大樓(11層+)",14.0,55.4,0.0535,-0.0504,0.0096],[3545,1,8.69,0.2851,157.7,25.6,0.035,305641,2770220,0,"仁愛路四段３４５巷","華廈(10層以下)",9.0,23.5,0.332,0.3279,0.0084],[3546,1,3.58,-0.1376,103.3,20.3,-0.145,305475,2770469,0,"忠孝東路四段","住宅大樓(11層+)",35.0,18.3,-0.1322,-0.0064,-0.0347],[3547,1,7.3,0.0268,103.0,29.7,0.04,305541,2770175,0,"安和路一段","住宅大樓(11層+)",14.0,39.0,-0.014,-0.0861,0.0095],[3548,2,2.18,-0.0387,100.7,17.5,-0.176,305590,2770509,0,"忠孝東路四段","住宅大樓(11層+)",23.0,49.6,-0.0183,0.0289,-0.0421],[3549,1,-5.81,-0.1677,96.2,15.7,-0.012,305624,2770614,0,"敦化南路一段１８７巷","華廈(10層以下)",43.0,43.6,-0.1906,-0.1431,-0.0028],[3550,1,1.73,0.0558,99.4,16.2,-0.097,305634,2770463,0,"忠孝東路四段","住宅大樓(11層+)",16.0,69.5,0.0664,0.032,-0.0233],[3551,1,-0.17,-0.0807,112.4,19.6,-0.06,305600,2770378,0,"敦化南路一段２３３巷","華廈(10層以下)",42.0,12.2,-0.1101,0.021,-0.0144],[3552,1,-4.32,0.1681,121.5,19.1,-0.044,305671,2770334,0,"仁愛路四段１５１巷","住宅大樓(11層+)",42.0,62.4,0.1356,0.1237,-0.0106],[3553,2,2.93,-0.0892,109.6,18.0,-0.181,305561,2770512,0,"忠孝東路四段","住宅大樓(11層+)",12.0,17.2,-0.0695,0.0258,-0.0432],[3554,1,-0.16,-0.0188,119.1,19.6,-0.061,305599,2770378,0,"敦化南路一段２３３巷","華廈(10層以下)",42.0,13.2,-0.0479,0.0793,-0.0145],[3555,1,-4.03,-0.1777,93.6,15.7,-0.001,305623,2770617,0,"敦化南路一段１８７巷","華廈(10層以下)",43.0,49.0,-0.1959,-0.1704,-0.0002],[3556,1,-0.2,-0.1072,108.9,19.6,-0.062,305599,2770380,1,"敦化南路一段２３３巷","華廈(10層以下)",42.0,13.0,-0.1349,-0.01,-0.0149],[3557,1,8.09,0.2515,112.6,30.5,0.107,305590,2770109,0,"仁愛路四段","住宅大樓(11層+)",14.0,69.3,0.1998,0.0952,0.0256],[3558,1,-3.64,-0.096,100.0,15.7,-0.016,305622,2770613,0,"敦化南路一段１８７巷","華廈(10層以下)",43.0,31.0,-0.1337,-0.1449,-0.0039],[3559,0,-1.91,0.2586,129.9,22.2,0.806,305282,2770392,0,"敦化南路一段２３６巷","住宅大樓(11層+)",16.0,68.0,0.0597,0.0221,0.1925],[3560,1,-0.28,-0.0915,110.7,19.6,-0.062,305600,2770379,0,"敦化南路一段２３３巷","華廈(10層以下)",42.0,12.2,-0.1178,0.0058,-0.0148],[3561,2,1.8,-0.1529,103.0,17.5,-0.178,305591,2770512,0,"忠孝東路四段","住宅大樓(11層+)",23.0,18.3,-0.1408,-0.0404,-0.0426],[3562,1,-2.82,0.1548,126.1,21.2,-0.014,305671,2770294,0,"仁愛路四段１５１巷","住宅大樓(11層+)",43.0,54.8,0.1107,0.1498,-0.0033],[3563,0,0.26,0.1384,114.5,19.1,0.514,305338,2770602,1,"敦化南路一段","住宅大樓(11層+)",17.0,52.6,-0.0153,0.0017,0.1227],[3564,2,1.53,-0.0316,97.0,16.8,-0.183,305614,2770512,0,"忠孝東路四段","住宅大樓(11層+)",23.0,60.3,-0.0089,0.0204,-0.0438],[3565,2,3.17,-0.0354,115.1,18.1,-0.175,305562,2770504,0,"忠孝東路四段","住宅大樓(11層+)",12.0,19.3,-0.0184,0.0794,-0.0417],[3566,1,-1.31,-0.055,93.6,15.6,-0.084,305643,2770460,0,"忠孝東路四段","住宅大樓(11層+)",16.0,74.9,-0.0254,-0.0186,-0.0201],[3567,1,1.01,0.0018,97.8,15.6,-0.081,305643,2770459,1,"忠孝東路四段","住宅大樓(11層+)",16.0,59.3,0.0094,-0.0119,-0.0195],[3568,0,0.13,0.0302,100.0,19.0,0.523,305347,2770599,0,"敦化南路一段","住宅大樓(11層+)",17.0,57.5,-0.1209,-0.1088,0.1249],[3569,1,1.15,-0.3617,73.5,23.4,0.021,305665,2770243,0,"安和路一段２１巷","華廈(10層以下)",42.0,57.1,-0.3711,-0.1258,0.0051],[3570,2,5.79,0.0093,104.3,28.0,-0.552,305345,2770190,0,"仁愛路四段","住宅大樓(11層+)",17.0,45.1,0.1178,-0.0206,-0.1319],[3571,0,6.31,-0.0177,97.1,25.7,0.134,305654,2770167,0,"安和路一段４９巷","華廈(10層以下)",10.0,46.3,-0.0474,0.0018,0.032],[3572,1,-3.03,-0.1162,97.5,18.1,-0.069,305607,2770414,0,"忠孝東路四段１７０巷","華廈(10層以下)",42.0,59.3,-0.1037,-0.0149,-0.0164],[3573,1,-1.69,0.1142,134.7,15.7,-0.011,305622,2770614,0,"敦化南路一段１８７巷","華廈(10層以下)",43.0,16.8,0.0843,0.0869,-0.0026],[3574,1,-3.27,0.0626,126.7,16.5,0.117,305552,2770653,0,"敦化南路一段１７７巷","華廈(10層以下)",48.0,15.3,-0.0032,-0.02,0.0278],[3575,0,0.14,-0.0922,86.6,17.8,0.228,305503,2770619,1,"敦化南路一段１８７巷","華廈(10層以下)",12.0,60.0,-0.1429,0.0004,0.0544],[3576,0,0.66,0.0926,103.7,18.9,0.522,305351,2770602,0,"敦化南路一段","住宅大樓(11層+)",17.0,68.5,-0.0489,0.0363,0.1247],[3577,2,2.16,-0.1045,111.9,17.5,-0.179,305590,2770512,1,"忠孝東路四段","住宅大樓(11層+)",23.0,15.0,-0.086,0.0666,-0.0427],[3578,1,0.14,0.0345,127.6,19.6,-0.062,305600,2770379,1,"敦化南路一段２３３巷","華廈(10層以下)",42.0,13.2,0.0158,0.197,-0.0147],[3579,1,2.89,-0.2595,81.5,25.3,-0.002,305636,2770247,0,"安和路一段２１巷","華廈(10層以下)",42.0,56.5,-0.2607,-0.045,-0.0006],[3580,1,-2.78,-0.0814,92.3,16.0,0.04,305607,2770628,0,"敦化南路一段１８７巷","華廈(10層以下)",42.0,54.5,-0.1157,-0.0651,0.0097],[3581,1,-3.81,-0.0364,112.6,15.7,-0.008,305623,2770615,0,"敦化南路一段１８７巷","華廈(10層以下)",43.0,42.6,-0.0445,0.0175,-0.0019],[3582,1,-2.75,0.0691,118.0,16.9,0.13,305536,2770650,0,"敦化南路一段１７７巷","華廈(10層以下)",48.0,33.1,0.0059,0.056,0.0311],[3583,1,6.77,-0.0189,96.8,25.9,0.084,305644,2770193,1,"仁愛路四段３４５巷","華廈(10層以下)",11.0,48.2,-0.0381,0.0075,0.02],[3584,2,2.13,-0.0601,115.0,17.5,-0.177,305590,2770511,0,"忠孝東路四段","住宅大樓(11層+)",23.0,18.3,-0.0391,0.1038,-0.0424],[3585,1,-3.6,0.1036,110.7,16.7,-0.058,305657,2770381,0,"仁愛路四段１５１巷","住宅大樓(11層+)",43.0,61.4,0.0648,0.0229,-0.0139],[3586,1,11.0,0.3027,131.3,30.5,0.033,305500,2770172,0,"仁愛路四段１０５巷","華廈(10層以下)",11.0,52.5,0.3006,0.2951,0.0078],[3587,1,8.09,-0.0353,93.7,30.2,0.063,305571,2770145,1,"安和路一段","住宅大樓(11層+)",14.0,50.1,-0.0713,-0.0936,0.0149],[3588,2,-4.64,-0.0915,99.3,14.4,-0.201,305651,2770566,0,"忠孝東路四段１８１巷","華廈(10層以下)",54.0,20.1,-0.0882,-0.0919,-0.0481],[3589,2,-4.08,-0.2233,75.8,14.9,-0.22,305641,2770562,0,"忠孝東路四段１８１巷","華廈(10層以下)",55.0,54.9,-0.2123,-0.2369,-0.0526],[3590,2,-5.41,-0.055,111.2,13.5,-0.194,305664,2770551,0,"忠孝東路四段１８１巷","華廈(10層以下)",57.0,21.5,-0.0537,0.0333,-0.0464],[3591,2,-5.41,0.0126,118.9,13.5,-0.186,305665,2770552,0,"忠孝東路四段１８１巷","華廈(10層以下)",57.0,21.5,0.012,0.0987,-0.0445],[3592,0,-8.04,0.1236,89.8,25.0,0.588,303623,2769500,0,"永康街１３巷","無電梯公寓",1.0,39.5,-0.0007,0.0238,0.1406],[3593,0,-2.17,-0.2716,62.2,32.6,0.594,303707,2769492,0,"新生南路二段１６巷","無電梯公寓",15.0,36.2,-0.4017,-0.3358,0.142],[3594,0,-10.2,0.0801,91.6,24.5,0.584,303632,2769539,0,"永康街７巷","無電梯公寓",38.0,34.4,-0.0699,-0.0038,0.1395],[3595,0,1.39,0.1841,98.1,42.7,0.641,303913,2768882,0,"和平東路一段１９９巷","無電梯公寓",40.0,30.2,0.0407,0.002,0.153],[3596,1,-6.44,0.1774,92.2,36.1,0.09,304021,2768682,0,"新生南路三段１１巷","無電梯公寓",38.0,38.5,0.1765,0.1291,0.0216],[3597,0,-8.04,0.1917,96.1,25.0,0.589,303622,2769500,0,"永康街１３巷","無電梯公寓",1.0,39.5,0.0673,0.0896,0.1406],[3598,0,5.43,0.0653,84.8,39.7,0.608,303769,2769448,0,"永康街２３巷","無電梯公寓",7.0,38.8,-0.0585,0.0305,0.1453],[3599,1,3.53,-0.2242,77.7,43.3,0.068,304320,2768928,0,"瑞安街２５６巷","華廈(10層以下)",43.0,54.2,-0.1823,-0.2206,0.0163],[3600,0,-7.68,0.0964,90.0,34.4,0.211,303904,2768715,0,"溫州街１１巷","無電梯公寓",38.0,27.4,0.0581,0.0587,0.0504],[3601,0,-4.53,0.0661,84.0,27.8,0.767,303857,2769686,0,"新生南路一段１６５巷","無電梯公寓",1.0,42.9,-0.0968,0.0314,0.1833],[3602,0,-9.37,0.0983,101.5,30.6,0.515,303788,2768885,0,"和平東路一段１８３巷","華廈(10層以下)",45.0,68.8,0.0512,0.0063,0.123],[3603,0,-0.97,0.2151,144.4,28.2,0.593,303685,2769540,0,"信義路二段２２８巷","華廈(10層以下)",47.0,13.7,0.1374,0.2003,0.1416],[3604,0,1.93,0.2311,146.7,31.7,0.565,304166,2769657,0,"新生南路一段１６５巷","華廈(10層以下)",44.0,34.8,0.1818,0.2082,0.135],[3605,0,-4.96,0.1217,100.2,35.0,0.533,303830,2768888,0,"和平東路一段１８３巷","無電梯公寓",37.0,24.5,0.0128,0.007,0.1274],[3606,1,-4.14,-0.1254,97.2,30.4,0.067,304428,2769640,0,"信義路三段１１１巷","華廈(10層以下)",44.0,38.9,-0.091,-0.0269,0.016],[3607,1,-5.32,-0.1216,72.7,36.1,0.091,304020,2768683,0,"新生南路三段１１巷","無電梯公寓",38.0,39.6,-0.1135,-0.1349,0.0218],[3608,0,6.42,0.1024,113.7,44.0,0.56,303862,2768968,0,"青田街７巷","華廈(10層以下)",44.0,23.2,0.0214,-0.0224,0.1339],[3609,1,0.73,-0.063,78.0,37.4,0.07,304068,2768699,0,"新生南路三段１１巷","無電梯公寓",33.0,41.8,-0.014,-0.0399,0.0168],[3610,1,4.95,0.0851,96.7,39.3,0.101,304350,2768907,0,"瑞安街２５６巷","華廈(10層以下)",14.0,58.8,0.1364,0.0933,0.0242],[3611,0,6.12,0.1189,116.8,44.0,0.562,303864,2768967,0,"青田街７巷","華廈(10層以下)",44.0,23.2,0.0318,-0.0243,0.1342],[3612,0,-6.0,0.0373,96.6,35.4,0.16,303944,2768693,1,"新生南路三段","住宅大樓(11層+)",38.0,46.8,0.0369,0.0024,0.0383],[3613,1,0.47,0.084,91.5,37.4,0.07,304068,2768699,1,"新生南路三段１１巷","無電梯公寓",33.0,41.8,0.1264,0.0888,0.0168],[3614,1,4.42,0.2457,107.6,38.2,0.037,304391,2769447,0,"建國南路二段３９巷","無電梯公寓",2.0,39.7,0.2648,0.1774,0.0089],[3615,1,4.17,-0.4206,59.1,44.8,-0.109,304343,2769039,0,"瑞安街２２２巷","華廈(10層以下)",43.0,87.1,-0.326,-0.3943,-0.026],[3616,0,-8.88,-0.2444,86.8,33.3,0.22,303880,2768737,0,"溫州街５巷","華廈(10層以下)",45.0,23.6,-0.2303,-0.1703,0.0525],[3617,1,5.11,0.1209,98.1,42.5,-0.116,304357,2769062,0,"建國南路二段１５１巷","無電梯公寓",7.0,27.1,0.18,0.0669,-0.0277],[3618,0,-4.8,-0.0007,84.2,34.8,0.206,303910,2768717,0,"溫州街１１巷","無電梯公寓",2.0,40.4,-0.0064,-0.0567,0.0493],[3619,1,5.0,0.165,112.0,43.6,-0.038,304344,2769008,0,"瑞安街２４４巷","無電梯公寓",37.0,26.8,0.1824,0.1865,-0.009],[3620,0,-7.34,0.0109,93.0,25.2,0.585,303645,2769539,0,"信義路二段２２８巷","無電梯公寓",3.0,34.4,-0.1096,-0.0794,0.1397],[3621,0,1.15,0.1716,109.1,40.3,0.585,303899,2768863,0,"和平東路一段１９９巷","無電梯公寓",2.0,22.0,0.0686,0.1026,0.1398],[3622,0,3.8,-0.0361,94.6,41.3,0.56,303803,2769042,0,"和平東路一段１８３巷","無電梯公寓",14.0,16.1,-0.1535,-0.0918,0.1338],[3623,0,-3.77,-0.1149,80.0,27.8,0.766,303857,2769685,0,"新生南路一段１６５巷","無電梯公寓",2.0,42.1,-0.2772,-0.1777,0.183],[3624,0,5.95,0.4412,145.2,45.9,0.612,303913,2768927,0,"和平東路一段１９９巷","無電梯公寓",40.0,31.5,0.32,0.2572,0.1462],[3625,0,-4.94,0.0185,98.1,34.9,0.531,303829,2768887,0,"和平東路一段１８３巷","無電梯公寓",37.0,24.5,-0.0902,-0.1329,0.1268],[3626,0,-4.78,-0.0579,83.5,34.8,0.216,303900,2768737,0,"溫州街５巷","無電梯公寓",2.0,32.3,-0.0567,-0.1061,0.0517],[3627,0,-1.48,0.1024,107.3,32.3,0.594,303702,2769488,0,"新生南路二段１６巷","無電梯公寓",15.0,29.8,-0.0182,-0.0017,0.1419],[3628,0,-1.05,0.1132,107.1,32.6,0.575,303673,2769420,0,"永康街２３巷","無電梯公寓",5.0,26.6,0.0057,0.0193,0.1373],[3629,1,-5.29,0.0277,91.4,36.1,0.09,304021,2768682,0,"新生南路三段１１巷","無電梯公寓",38.0,39.6,0.0375,-0.0115,0.0216],[3630,0,-3.31,0.1547,112.9,30.1,0.592,303695,2769520,0,"新生南路二段２巷","無電梯公寓",6.0,25.3,0.0429,0.0607,0.1414],[3631,0,3.22,0.0748,101.3,42.2,0.534,303835,2768985,0,"青田街７巷","無電梯公寓",42.0,32.8,-0.0361,-0.0995,0.1276],[3632,1,4.93,0.014,89.8,43.9,0.032,304329,2768958,0,"瑞安街２５６巷","無電梯公寓",54.0,30.1,0.0122,0.0545,0.0077],[3633,1,3.83,0.0145,90.8,43.1,0.044,304334,2768954,0,"瑞安街２５６巷","無電梯公寓",55.0,30.1,0.0038,0.0331,0.0105],[3634,1,-4.58,0.0475,94.7,30.5,0.034,304419,2769673,0,"信義路三段１１１巷","無電梯公寓",56.0,36.3,0.0217,-0.0937,0.0081],[3635,2,-5.67,0.1604,99.2,19.9,-0.173,306036,2770316,1,"光復南路２８０巷","華廈(10層以下)",36.0,57.3,0.1992,0.2031,-0.0414],[3636,2,-5.74,-0.0704,77.8,19.9,-0.187,306011,2770289,0,"延吉街","華廈(10層以下)",34.0,60.4,-0.0298,-0.0209,-0.0447],[3637,2,-5.66,-0.1087,74.5,20.1,-0.178,306011,2770284,0,"延吉街","華廈(10層以下)",34.0,60.4,-0.0674,-0.0654,-0.0426],[3638,1,-6.49,-0.1061,89.1,20.4,-0.068,305988,2770210,0,"延吉街","華廈(10層以下)",35.0,19.3,-0.104,-0.0766,-0.0163],[3639,0,-5.84,0.0835,99.4,21.6,0.233,306104,2769927,0,"光復南路４２０巷","華廈(10層以下)",12.0,30.7,0.0384,0.0435,0.0557],[3640,1,-4.87,0.0116,104.2,20.9,-0.073,306004,2770210,0,"延吉街","華廈(10層以下)",35.0,24.9,0.0277,0.073,-0.0174],[3641,1,-5.59,-0.0515,89.9,19.4,0.1,305933,2770246,0,"延吉街１６０巷","華廈(10層以下)",24.0,42.3,-0.0681,-0.0455,0.024],[3642,1,-5.49,0.0375,94.1,19.5,0.111,305944,2770193,0,"仁愛路四段３４５巷","華廈(10層以下)",16.0,49.3,0.0294,-0.0951,0.0266],[3643,0,-1.88,0.1205,90.3,24.5,0.259,306101,2770191,0,"光復南路３０８巷","無電梯公寓",1.0,39.8,0.0553,0.0954,0.0618],[3644,0,-4.57,-0.2761,71.2,21.3,0.164,306016,2770164,0,"延吉街","華廈(10層以下)",32.0,44.7,-0.306,-0.3224,0.0392],[3645,0,-6.09,-0.1603,80.2,21.7,0.221,306077,2769968,0,"延吉街","華廈(10層以下)",37.0,41.3,-0.2013,-0.1993,0.0528],[3646,1,4.47,-0.1881,87.3,25.6,-0.024,306238,2770346,0,"光復南路１８０巷","華廈(10層以下)",36.0,29.9,-0.1495,-0.0461,-0.0058],[3647,0,-4.01,0.081,110.2,25.1,0.436,306109,2770101,0,"仁愛路四段","住宅大樓(11層+)",36.0,34.9,-0.0518,-0.0883,0.1042],[3648,0,-5.46,-0.0242,96.0,22.7,0.21,306163,2769918,0,"光復南路４２０巷","華廈(10層以下)",32.0,33.3,-0.0676,-0.0559,0.0502],[3649,0,-4.88,0.0202,99.4,22.4,0.26,306132,2769943,0,"光復南路４２０巷","華廈(10層以下)",12.0,31.4,-0.0212,0.0069,0.0622],[3650,1,-5.82,0.8482,207.0,21.1,0.043,306012,2770188,0,"延吉街","無電梯公寓",2.0,18.4,0.8184,0.4329,0.0103],[3651,1,-9.09,-0.3132,72.4,21.8,-0.077,306029,2770213,0,"延吉街","無電梯公寓",44.0,23.5,-0.3288,-0.2135,-0.0185],[3652,0,-6.01,0.1115,110.8,22.0,0.254,306112,2769946,0,"光復南路４２０巷","華廈(10層以下)",34.0,32.7,0.0539,0.061,0.0608],[3653,0,-5.38,0.0185,95.4,19.4,0.247,305889,2770196,1,"仁愛路四段３４５巷","華廈(10層以下)",5.0,41.9,-0.0252,-0.1526,0.0591],[3654,1,-3.53,-0.0024,92.6,19.5,-0.105,306053,2770337,0,"光復南路２６０巷","華廈(10層以下)",1.0,46.0,0.0428,-0.0645,-0.0252],[3655,0,-4.7,0.6194,174.8,19.6,0.164,305859,2770215,0,"仁愛路四段３４５巷","華廈(10層以下)",5.0,41.2,0.5939,0.5034,0.0392],[3656,0,0.33,-0.1007,92.5,26.3,0.182,306152,2770225,0,"光復南路２９４巷","華廈(10層以下)",37.0,41.9,-0.1427,-0.1389,0.0436],[3657,0,-1.08,-0.0046,100.0,25.1,0.383,306111,2770157,0,"光復南路３４６巷","華廈(10層以下)",26.0,42.1,-0.0858,-0.0584,0.0914],[3658,0,-5.48,-0.058,87.9,22.2,0.224,306145,2769917,0,"光復南路４２０巷","華廈(10層以下)",34.0,59.1,-0.1036,-0.0865,0.0534],[3659,0,-2.74,-0.1188,79.6,24.9,0.139,306122,2770225,0,"光復南路２９４巷","無電梯公寓",32.0,37.7,-0.1877,-0.2055,0.0333],[3660,0,-4.25,-0.0633,93.1,23.8,0.293,306120,2770005,0,"延吉街２３３巷","華廈(10層以下)",32.0,42.8,-0.1225,-0.1216,0.0699],[3661,1,-5.68,-0.0798,104.0,20.4,-0.07,305989,2770209,0,"延吉街","華廈(10層以下)",35.0,19.3,-0.0761,-0.005,-0.0167],[3662,0,-4.26,-0.0042,98.3,20.2,0.163,305854,2770191,0,"仁愛路四段３４５巷","華廈(10層以下)",5.0,42.3,-0.0324,-0.1027,0.0388],[3663,1,-5.76,0.1719,114.7,19.5,0.116,305942,2770194,1,"仁愛路四段３４５巷","華廈(10層以下)",16.0,49.3,0.1541,0.0499,0.0277],[3664,1,-5.21,-0.0841,100.6,20.9,-0.066,306003,2770210,0,"延吉街","華廈(10層以下)",35.0,24.9,-0.0764,-0.0177,-0.0157],[3665,0,-6.52,-0.0002,112.2,21.4,0.179,306050,2769966,0,"延吉街","華廈(10層以下)",35.0,16.4,-0.0491,0.041,0.0427],[3666,0,1.25,0.5171,171.4,27.7,0.564,306188,2770158,0,"光復南路３４６巷","華廈(10層以下)",20.0,36.0,0.4016,0.3757,0.1348],[3667,1,-2.71,0.0797,109.4,22.3,-0.147,306043,2770242,0,"光復南路２９０巷","華廈(10層以下)",27.0,44.2,0.1148,0.1203,-0.0351],[3668,0,-6.17,0.0689,120.2,21.5,0.229,306074,2769944,0,"延吉街","華廈(10層以下)",38.0,20.8,0.0174,0.0933,0.0548],[3669,0,-4.44,-0.1069,90.6,23.5,0.311,306134,2769980,0,"延吉街２３３巷","華廈(10層以下)",32.0,43.2,-0.1624,-0.1324,0.0743],[3670,1,-3.5,-0.0305,97.9,20.4,0.133,305844,2770191,0,"仁愛路四段３４５巷","華廈(10層以下)",5.0,42.2,-0.0452,-0.1039,0.0318],[3671,0,2.38,0.8459,233.6,24.4,0.232,306094,2770192,0,"光復南路３０８巷","透天厝",55.0,29.9,0.7166,0.5199,0.0555],[3672,0,-4.25,0.0238,85.0,25.5,0.227,306136,2770208,0,"光復南路３０８巷","無電梯公寓",54.0,27.6,-0.0839,-0.2102,0.0542],[3673,2,21.7,-0.3604,71.7,49.3,-1.705,306477,2767812,1,"和平東路三段","住宅大樓(11層+)",51.0,28.6,0.0016,-0.0177,-0.4073],[3674,2,24.9,-0.203,79.5,50.2,-1.665,306507,2767816,0,"和平東路三段","住宅大樓(11層+)",51.0,22.8,0.1304,-0.0226,-0.3978],[3675,2,22.85,-0.1076,89.1,50.2,-1.665,306506,2767815,0,"和平東路三段","住宅大樓(11層+)",51.0,39.6,0.241,0.1871,-0.3976],[3676,2,21.38,-0.4639,61.8,48.4,-1.714,306476,2767820,0,"和平東路三段","住宅大樓(11層+)",51.0,42.0,-0.1034,-0.1566,-0.4093],[3677,2,33.16,-0.4855,48.1,57.8,-1.331,306180,2767821,0,"富陽街１６０巷","無電梯公寓",40.0,35.8,-0.238,-0.0691,-0.3178],[3678,2,24.29,-0.3728,55.3,48.0,-1.31,306275,2767851,0,"富陽街１５７巷","無電梯公寓",40.0,30.7,-0.1318,0.0485,-0.3129],[3679,2,22.98,-0.1359,86.2,50.2,-1.664,306508,2767816,0,"和平東路三段","住宅大樓(11層+)",51.0,41.7,0.2103,0.1552,-0.3974],[3680,2,26.48,-0.4804,49.9,50.3,-1.328,306240,2767847,0,"富陽街１５７巷","無電梯公寓",37.0,29.7,-0.2358,-0.0523,-0.3171],[3681,2,29.27,-0.353,54.4,54.2,-1.307,306415,2767764,1,"臥龍街","無電梯公寓",43.0,38.6,-0.1053,-0.0076,-0.3122],[3682,2,22.87,-0.0328,95.3,50.2,-1.663,306508,2767815,0,"和平東路三段","住宅大樓(11層+)",51.0,41.3,0.3159,0.2552,-0.3972],[3683,2,33.1,-0.4212,55.0,56.5,-1.33,306186,2767826,0,"富陽街１６０巷","無電梯公寓",40.0,34.8,-0.1644,0.0174,-0.3178],[3684,2,30.28,-0.2207,66.1,54.2,-1.304,306415,2767766,0,"臥龍街","無電梯公寓",43.0,38.6,0.0379,0.1419,-0.3115],[3685,2,31.14,-0.3589,60.8,54.8,-1.336,306201,2767830,0,"富陽街","無電梯公寓",37.0,27.1,-0.1041,0.0753,-0.3191],[3686,2,30.87,-0.2457,64.2,55.0,-1.171,306386,2767764,0,"臥龍街","無電梯公寓",43.0,41.3,-0.0224,0.0609,-0.2797],[3687,2,32.8,-0.4301,55.1,56.5,-1.331,306187,2767825,1,"富陽街１６０巷","無電梯公寓",40.0,34.8,-0.1787,-0.0013,-0.318],[3688,2,27.49,-0.2541,68.0,50.6,-1.328,306259,2767840,1,"富陽街１６３巷","無電梯公寓",37.0,27.3,-0.0034,0.1857,-0.3173],[3689,2,37.59,-0.4406,63.8,61.7,-1.652,306582,2767660,1,"和平東路三段３４６巷","華廈(10層以下)",38.0,39.8,-0.0582,-0.0475,-0.3946],[3690,2,31.0,-0.3035,68.0,54.3,-1.343,306248,2767821,0,"富陽街１６３巷","無電梯公寓",37.0,27.9,-0.0512,0.1244,-0.3209],[3691,2,31.13,-0.2504,71.2,55.3,-1.145,306380,2767764,0,"臥龍街","無電梯公寓",43.0,29.5,-0.0415,0.1032,-0.2735],[3692,2,29.97,-0.1508,75.4,54.2,-1.31,306416,2767764,0,"臥龍街","無電梯公寓",43.0,38.4,0.1015,0.1831,-0.3129],[3693,2,30.02,-0.3353,66.1,53.3,-1.332,306265,2767824,0,"富陽街１６３巷","無電梯公寓",37.0,26.9,-0.0852,0.0915,-0.3181],[3694,2,24.74,-0.47,58.5,47.3,-1.286,306294,2767848,0,"富陽街１５７巷","無電梯公寓",40.0,29.4,-0.2246,-0.0653,-0.3072],[3695,2,31.66,-0.3216,69.2,54.8,-1.346,306240,2767821,0,"富陽街１６３巷","無電梯公寓",37.0,23.2,-0.0598,0.101,-0.3216],[3696,1,-6.85,0.104,83.5,17.7,-0.091,304682,2770782,0,"安東街４０巷","無電梯公寓",6.0,32.2,0.0923,0.0924,-0.0216],[3697,1,-0.37,0.0398,82.2,23.1,0.01,304407,2770675,1,"忠孝東路三段２１７巷","華廈(10層以下)",2.0,51.1,0.0514,0.0043,0.0023],[3698,1,1.22,0.1111,94.3,23.6,0.008,304384,2770642,0,"忠孝東路三段２１７巷","華廈(10層以下)",2.0,50.8,0.1312,0.0934,0.0018],[3699,1,2.78,-0.0321,96.0,22.3,0.014,304490,2770702,1,"忠孝東路三段２１７巷","華廈(10層以下)",4.0,38.7,0.052,0.0663,0.0033],[3700,1,0.07,0.1068,94.0,23.2,0.013,304384,2770679,0,"忠孝東路三段２１７巷","華廈(10層以下)",2.0,51.1,0.1268,0.0792,0.003],[3701,1,-7.42,-0.0772,99.9,20.0,0.016,304515,2770778,0,"市民大道三段","華廈(10層以下)",48.0,27.4,-0.0842,-0.0375,0.0039],[3702,1,-4.84,0.0987,88.6,20.0,0.022,304550,2770782,0,"安東街４０巷","無電梯公寓",7.0,32.7,0.0676,0.0042,0.0054],[3703,1,-4.07,0.1418,94.1,19.9,0.046,304571,2770721,0,"忠孝東路三段２３７巷","無電梯公寓",3.0,28.9,0.1049,0.0338,0.0111],[3704,1,0.55,0.0934,93.5,23.9,0.024,304344,2770680,0,"忠孝東路三段２１７巷","華廈(10層以下)",2.0,62.1,0.1086,0.0348,0.0058],[3705,1,-5.51,0.2215,107.9,17.1,-0.093,304669,2770690,0,"忠孝東路三段２５１巷","無電梯公寓",4.0,31.2,0.2079,0.0756,-0.0223],[3706,1,-5.68,0.195,102.2,17.8,-0.059,304662,2770741,1,"忠孝東路三段２５１巷","無電梯公寓",4.0,35.4,0.1813,0.11,-0.0142],[3707,1,0.1,-0.0339,85.6,22.9,0.014,304392,2770698,0,"忠孝東路三段２１７巷","華廈(10層以下)",2.0,56.7,-0.006,-0.1163,0.0033],[3708,1,0.78,0.089,116.3,24.1,0.029,304346,2770642,0,"忠孝東路三段２１７巷","華廈(10層以下)",2.0,13.8,0.0994,0.0529,0.0068],[3709,2,-4.74,-0.2405,69.8,20.2,-0.934,305736,2768135,0,"臥龍街１５１巷","華廈(10層以下)",36.0,33.0,-0.0328,0.0153,-0.223],[3710,2,-9.78,-0.2929,65.1,14.4,-0.987,305909,2768182,1,"安居街４６巷","華廈(10層以下)",38.0,38.2,-0.0778,-0.036,-0.2358],[3711,2,7.3,-0.3452,56.1,28.7,-0.856,305583,2768313,0,"樂業街７２巷","無電梯公寓",33.0,33.0,-0.1663,-0.0994,-0.2045],[3712,2,-2.58,-0.3553,53.9,24.2,-0.928,305793,2768083,0,"安居街８４巷","無電梯公寓",32.0,31.6,-0.189,-0.0953,-0.2216],[3713,2,-7.58,-0.2802,60.0,15.5,-0.754,305874,2768343,0,"和平東路三段２２８巷","無電梯公寓",5.0,21.6,-0.1448,-0.0725,-0.18],[3714,2,-3.75,-0.3091,56.5,23.0,-0.926,305782,2768095,1,"安居街８４巷","無電梯公寓",32.0,31.5,-0.1425,-0.0487,-0.2212],[3715,2,7.33,-0.3706,54.2,29.0,-0.803,305557,2768289,0,"樂業街７２巷","無電梯公寓",33.0,35.0,-0.2043,-0.1445,-0.1919],[3716,2,-7.9,-0.1158,69.2,16.5,-0.639,305806,2768346,0,"嘉興街３２３巷","無電梯公寓",41.0,37.0,-0.0291,0.0089,-0.1527],[3717,2,-2.82,-0.1864,63.1,23.9,-0.84,305612,2768171,0,"樂業街１０８巷","無電梯公寓",35.0,34.7,-0.0387,0.019,-0.2007],[3718,2,-6.17,-0.2665,61.4,19.6,-0.954,305704,2768151,0,"臥龍街１５１巷","無電梯公寓",36.0,37.3,-0.079,0.0017,-0.2278],[3719,2,5.56,-0.045,77.1,31.1,-1.0,305745,2768032,0,"安居街９８巷","無電梯公寓",15.0,29.9,0.1632,0.1408,-0.2389],[3720,2,5.7,-0.2063,66.0,31.1,-0.999,305746,2768033,0,"安居街９８巷","無電梯公寓",15.0,29.9,-0.002,-0.0149,-0.2387],[3721,2,4.91,0.0057,87.9,33.0,-1.001,305763,2768016,1,"安居街９８巷","無電梯公寓",15.0,30.3,0.2285,0.2089,-0.239],[3722,2,-3.48,-0.161,69.1,21.4,-0.852,305847,2768105,0,"樂業街","無電梯公寓",17.0,30.4,0.0081,0.0619,-0.2036],[3723,2,-0.76,-0.2361,62.7,25.0,-0.792,305583,2768151,0,"樂業街１０８巷","無電梯公寓",35.0,39.1,-0.0899,-0.033,-0.1893],[3724,2,-0.25,-0.1574,69.0,24.9,-0.967,305755,2768084,0,"安居街８４巷","無電梯公寓",14.0,28.7,0.0432,0.0676,-0.2309],[3725,2,-7.88,-0.227,66.2,16.9,-0.837,305862,2768151,0,"安居街６０巷","無電梯公寓",17.0,29.0,-0.0687,0.0071,-0.1999],[3726,2,0.98,-0.2801,61.9,26.6,-0.992,305733,2768073,1,"安居街９８巷","無電梯公寓",16.0,30.5,-0.0817,-0.0728,-0.2368],[3727,2,7.93,-0.0657,78.6,29.0,-0.802,305557,2768288,0,"樂業街７２巷","無電梯公寓",33.0,35.0,0.1089,0.1652,-0.1915],[3728,2,-7.78,-0.0633,80.6,14.8,-0.9,305911,2768323,0,"和平東路三段２２８巷","無電梯公寓",5.0,20.7,0.1097,0.1894,-0.2149],[3729,2,6.58,-0.207,67.0,32.4,-0.997,305798,2768021,0,"安居街","無電梯公寓",14.0,25.2,-0.0076,-0.0275,-0.238],[3730,2,-1.66,0.0137,95.7,19.8,-0.71,305716,2768386,1,"基隆路二段２０９巷","華廈(10層以下)",40.0,40.0,0.1651,0.1569,-0.1696],[3731,2,-3.9,-0.3443,58.7,19.8,-0.838,305855,2768119,0,"安居街６０巷","華廈(10層以下)",38.0,65.6,-0.1494,-0.152,-0.2002],[3732,2,-0.17,-0.217,65.6,25.3,-0.967,305757,2768081,1,"安居街８４巷","無電梯公寓",14.0,28.7,-0.0213,-0.0053,-0.231],[3733,2,16.79,-0.294,61.8,43.8,-1.074,305803,2767935,0,"臥龍街１９５巷","無電梯公寓",36.0,29.1,-0.094,0.0422,-0.2564],[3734,2,-2.77,-0.117,84.1,21.1,-0.812,305882,2768103,0,"安居街６０巷","華廈(10層以下)",38.0,37.0,0.0567,0.1245,-0.1939],[3735,2,-1.91,-0.1767,76.3,22.1,-0.897,305806,2768102,0,"樂業街","華廈(10層以下)",36.0,43.9,0.0266,0.0695,-0.2143],[3736,2,-8.76,-0.1949,79.7,14.4,-0.842,305850,2768216,1,"和平東路三段２２８巷","華廈(10層以下)",38.0,32.9,-0.0111,0.0355,-0.2011],[3737,2,8.23,0.0142,85.0,28.2,-0.787,305591,2768287,0,"嘉興街","無電梯公寓",10.0,29.2,0.2015,0.2381,-0.188],[3738,2,13.72,0.1556,101.7,40.2,-1.063,305762,2767949,0,"安居街","無電梯公寓",13.0,12.8,0.3671,0.3399,-0.254],[3739,2,-2.49,-0.1134,79.2,16.8,-0.621,305790,2768369,0,"嘉興街","無電梯公寓",40.0,29.0,0.0023,0.1028,-0.1483],[3740,2,4.41,-0.1585,70.0,28.6,-0.764,305565,2768268,0,"嘉興街","無電梯公寓",10.0,29.5,-0.011,0.0402,-0.1825],[3741,2,-4.9,-0.3678,58.2,20.4,-0.981,305667,2768152,1,"樂業街１１８巷","無電梯公寓",15.0,22.7,-0.1691,-0.0643,-0.2343],[3742,2,13.65,-0.0219,80.1,39.9,-1.047,305803,2767966,1,"臥龍街１９５巷","無電梯公寓",15.0,27.5,0.1884,0.1393,-0.2502],[3743,2,0.31,-0.2229,80.6,22.9,-0.765,305679,2768346,0,"樂業街７９巷","華廈(10層以下)",44.0,24.7,-0.0627,0.0146,-0.1827],[3744,2,-0.13,-0.2596,66.3,25.3,-0.968,305756,2768080,0,"安居街８４巷","無電梯公寓",14.0,28.7,-0.0666,-0.0492,-0.2311],[3745,2,-9.29,-0.551,50.3,14.2,-1.147,305934,2768274,0,"和平東路三段２２８巷","無電梯公寓",17.0,32.9,-0.3268,-0.2534,-0.2741],[3746,2,-4.87,-0.3729,61.0,20.4,-0.981,305667,2768152,0,"樂業街１１８巷","無電梯公寓",15.0,22.7,-0.1771,-0.0643,-0.2342],[3747,2,16.41,-0.1878,72.5,42.6,-1.068,305809,2767946,0,"臥龍街１９５巷","無電梯公寓",18.0,25.5,0.0196,0.0166,-0.2551],[3748,2,-11.84,-0.3144,62.9,13.1,-1.221,305953,2768214,0,"安居街３４巷","無電梯公寓",36.0,37.5,-0.0819,0.0122,-0.2916],[3749,2,1.29,-0.1618,73.3,26.7,-0.964,305770,2768067,0,"安居街８４巷","無電梯公寓",14.0,28.7,0.0278,0.0403,-0.2303],[3750,2,1.19,-0.2542,79.5,24.9,-0.952,305663,2768418,0,"樂業街６５巷","華廈(10層以下)",44.0,53.1,-0.0335,0.0023,-0.2274],[3751,2,-1.84,-0.1335,84.2,22.1,-0.897,305807,2768101,0,"樂業街","華廈(10層以下)",36.0,43.9,0.0659,0.1117,-0.2143],[3752,2,15.52,-0.2445,68.6,41.6,-1.065,305820,2767957,1,"臥龍街１９５巷","無電梯公寓",18.0,25.5,-0.0378,-0.0495,-0.2544],[3753,2,6.29,-0.3443,61.1,32.0,-1.0,305754,2768024,0,"安居街９８巷","無電梯公寓",15.0,30.3,-0.1487,-0.1705,-0.2389],[3754,2,-1.95,-0.4104,56.9,23.9,-0.843,305617,2768175,0,"樂業街１０８巷","無電梯公寓",35.0,36.9,-0.2608,-0.19,-0.2014],[3755,2,-7.66,-0.3862,60.1,18.3,-0.909,305733,2768164,0,"臥龍街１５１巷","無電梯公寓",36.0,29.9,-0.221,-0.1107,-0.217],[3756,2,3.81,-0.3727,59.3,28.2,-0.738,305558,2768248,0,"嘉興街","無電梯公寓",10.0,29.5,-0.2323,-0.1445,-0.1763],[3757,2,0.33,-0.1681,89.1,22.9,-0.763,305679,2768345,0,"樂業街７９巷","華廈(10層以下)",44.0,26.0,-0.0099,0.0726,-0.1824],[3758,2,4.73,0.3095,122.7,28.3,-0.836,305589,2768307,0,"樂業街","無電梯公寓",11.0,23.9,0.4811,0.4499,-0.1997],[3759,2,-8.93,-0.4457,56.9,14.2,-1.143,305940,2768284,0,"和平東路三段２２８巷","無電梯公寓",17.0,32.2,-0.2123,-0.1252,-0.2731],[3760,2,-2.27,-0.2356,74.7,16.8,-0.622,305790,2768368,0,"嘉興街","無電梯公寓",40.0,29.0,-0.1096,-0.0266,-0.1486],[3761,2,-11.16,-0.3318,65.3,13.0,-1.287,305972,2768262,0,"安居街８巷","無電梯公寓",36.0,29.9,-0.0794,0.0225,-0.3073],[3762,2,4.38,-0.3092,74.5,28.7,-0.948,305827,2768051,0,"安居街","華廈(10層以下)",38.0,33.5,-0.0907,0.0576,-0.2264],[3763,2,10.93,-0.2686,69.9,36.8,-1.019,305787,2767986,0,"安居街８１巷","無電梯公寓",15.0,19.0,-0.0611,-0.0313,-0.2435],[3764,2,-5.81,-0.2451,67.4,17.5,-0.611,305756,2768329,0,"嘉興街３４７巷","無電梯公寓",30.0,43.0,-0.1392,-0.1306,-0.1459],[3765,2,10.91,-0.3251,62.8,36.6,-1.022,305743,2767980,0,"安居街１０８巷","無電梯公寓",12.0,27.4,-0.1107,-0.0849,-0.244],[3766,2,-0.11,-0.3312,62.8,25.0,-0.957,305766,2768082,0,"安居街８４巷","無電梯公寓",14.0,28.7,-0.1318,-0.0472,-0.2286],[3767,2,-11.51,-0.4125,58.0,13.1,-1.227,305955,2768215,0,"安居街３４巷","無電梯公寓",36.0,37.5,-0.1694,-0.0506,-0.2931],[3768,2,-0.66,-0.4083,58.4,24.5,-0.983,305733,2768090,1,"臥龍街１５１巷","無電梯公寓",15.0,27.7,-0.2027,-0.1021,-0.2348],[3769,2,1.72,-0.1889,72.6,27.0,-0.988,305739,2768067,1,"安居街９８巷","無電梯公寓",16.0,30.5,0.0157,0.0895,-0.2361],[3770,2,-7.9,-0.2219,71.4,16.4,-0.83,305851,2768159,1,"安居街６０巷","無電梯公寓",17.0,29.4,-0.0594,0.0643,-0.1982],[3771,2,-5.95,-0.0795,93.0,15.1,-0.903,305949,2768360,0,"和平東路三段２２８巷","華廈(10層以下)",37.0,43.0,0.1177,0.1703,-0.2157],[3772,2,11.6,-0.4308,63.7,36.1,-1.078,305841,2767998,0,"臥龍街１９５巷","華廈(10層以下)",37.0,40.7,-0.1798,-0.0298,-0.2575],[3773,2,-0.0,-0.1107,78.2,21.5,-0.798,305698,2768399,0,"基隆路二段２０９巷","無電梯公寓",6.0,34.4,0.0499,0.0342,-0.1905],[3774,2,-9.54,-0.2543,70.1,14.2,-1.116,305940,2768294,0,"和平東路三段２２８巷","無電梯公寓",32.0,30.5,-0.0367,0.0643,-0.2666],[3775,2,-8.04,-0.2566,70.8,14.5,-0.971,305909,2768293,0,"和平東路三段２２８巷","無電梯公寓",5.0,21.2,-0.0576,0.0472,-0.2318],[3776,2,-1.59,-0.1883,73.2,24.2,-0.927,305792,2768084,0,"安居街８４巷","無電梯公寓",32.0,31.6,-0.0079,0.1511,-0.2215],[3777,2,-3.47,-0.2244,72.4,22.9,-0.763,305660,2768240,1,"樂業街","無電梯公寓",56.0,27.3,-0.1084,0.0455,-0.1822],[3778,0,0.78,0.1063,82.9,24.7,0.531,303462,2769076,0,"永康街","無電梯公寓",37.0,42.6,-0.0398,0.0029,0.127],[3779,0,-0.04,0.4329,116.1,25.7,0.754,303650,2768956,1,"青田街８巷","華廈(10層以下)",1.0,55.1,0.273,0.188,0.1801],[3780,0,-0.09,0.2223,115.8,25.4,0.438,303602,2769297,0,"永康街４１巷","華廈(10層以下)",44.0,57.0,0.1271,0.1806,0.1046],[3781,0,-1.57,0.2349,100.0,23.5,0.484,303566,2769278,1,"永康街４１巷","無電梯公寓",38.0,41.6,0.0754,0.0953,0.1155],[3782,0,8.17,0.1328,92.0,34.4,0.616,303743,2769046,0,"青田街５巷","無電梯公寓",1.0,26.3,-0.0381,-0.0069,0.1471],[3783,0,0.33,0.1231,115.9,26.5,0.465,303509,2769096,0,"永康街７５巷","華廈(10層以下)",46.0,15.4,-0.0042,-0.0823,0.1111],[3784,0,-2.38,0.1084,90.4,23.5,0.521,303481,2769207,0,"永康街４７巷","無電梯公寓",36.0,37.6,-0.0654,-0.064,0.1244],[3785,0,2.24,0.272,113.7,26.0,0.394,303611,2769275,0,"永康街４１巷","華廈(10層以下)",44.0,55.7,0.1667,0.1241,0.0941],[3786,0,-2.89,-0.1289,72.1,22.9,0.556,303493,2769228,0,"永康街４７巷","無電梯公寓",39.0,36.0,-0.3144,-0.3042,0.1327],[3787,0,8.21,0.186,97.2,34.4,0.616,303743,2769047,0,"青田街５巷","無電梯公寓",1.0,26.2,0.014,0.0479,0.1472],[3788,0,-0.69,0.2899,110.2,27.2,0.467,303556,2769091,0,"永康街７５巷","無電梯公寓",41.0,31.8,0.1304,0.1012,0.1116],[3789,0,1.08,-0.295,85.7,25.8,0.443,303484,2769030,0,"潮州街","華廈(10層以下)",44.0,15.2,-0.3755,-0.2426,0.1057],[3790,0,-1.2,0.0892,91.4,26.6,0.587,303588,2769028,0,"青田街２巷","無電梯公寓",28.0,24.9,-0.0936,-0.124,0.1401],[3791,0,-1.28,0.2356,107.1,26.4,0.461,303503,2769076,0,"永康街７５巷","無電梯公寓",37.0,25.2,0.0765,0.0424,0.11],[3792,0,1.61,0.1259,103.1,26.5,0.532,303551,2768969,0,"和平東路一段１４１巷","華廈(10層以下)",5.0,43.3,0.0135,-0.0063,0.1271],[3793,0,-1.88,0.2101,109.4,26.4,0.585,303585,2769016,0,"青田街６巷","無電梯公寓",35.0,24.1,0.0212,-0.04,0.1398],[3794,0,-1.39,0.2889,113.4,22.6,0.606,303507,2769260,0,"永康街４１巷","無電梯公寓",9.0,33.0,0.1077,0.0548,0.1447],[3795,0,5.51,0.6138,139.8,32.8,0.654,303705,2769095,0,"青田街１巷","無電梯公寓",34.0,60.8,0.4222,0.3149,0.1561],[3796,0,-3.65,0.2379,117.1,25.5,0.575,303548,2768881,0,"青田街１２巷","無電梯公寓",43.0,15.2,0.0369,-0.0115,0.1373],[3797,0,0.17,0.2541,104.5,26.4,0.562,303566,2769018,0,"青田街６巷","無電梯公寓",4.0,40.5,0.1075,0.0634,0.1343],[3798,0,1.59,0.1178,108.6,25.2,0.283,303526,2769166,1,"金華街","華廈(10層以下)",16.0,41.2,0.0678,-0.0477,0.0675],[3799,0,-1.98,-0.2286,77.9,26.3,0.386,303519,2769026,0,"潮州街","華廈(10層以下)",47.0,60.4,-0.3044,-0.2681,0.0923],[3800,0,0.15,0.299,123.7,26.3,0.758,303673,2768973,0,"青田街","華廈(10層以下)",38.0,53.3,0.1205,0.0079,0.181],[3801,0,-1.66,0.6873,178.5,26.4,0.586,303585,2769017,0,"青田街６巷","無電梯公寓",35.0,24.1,0.5103,0.3852,0.1399],[3802,0,-0.03,0.1307,97.1,27.6,0.629,303619,2769031,0,"青田街２巷","無電梯公寓",33.0,37.1,-0.0549,-0.1509,0.1502],[3803,0,1.34,0.1384,99.8,27.8,0.623,303615,2769051,0,"青田街２巷","無電梯公寓",6.0,25.1,-0.0275,-0.0812,0.1487],[3804,0,-2.56,0.2141,107.6,23.0,0.515,303518,2769231,0,"永康街４７巷","無電梯公寓",39.0,37.9,0.049,0.0126,0.123],[3805,0,-3.09,0.1896,103.1,26.3,0.71,303646,2768986,1,"青田街６巷","無電梯公寓",56.0,34.0,-0.0408,-0.1135,0.1696],[3806,0,0.58,-0.0113,88.5,21.3,0.255,303114,2769609,0,"金山南路二段１０巷","華廈(10層以下)",39.0,47.5,-0.0817,-0.1099,0.0608],[3807,0,-1.21,-0.123,80.5,21.8,0.307,303101,2769625,0,"信義路二段８６巷","無電梯公寓",35.0,17.4,-0.2608,-0.1805,0.0734],[3808,0,13.39,0.3333,117.1,35.3,0.417,302886,2769705,0,"杭州南路二段","華廈(10層以下)",14.0,59.3,0.2418,0.1796,0.0997],[3809,0,11.66,0.2413,106.9,35.4,0.445,302892,2769682,0,"杭州南路二段９巷","無電梯公寓",1.0,21.8,0.1029,0.1044,0.1064],[3810,0,0.41,0.0906,96.7,23.7,0.233,303067,2769623,0,"信義路二段８６巷","無電梯公寓",34.0,34.6,-0.0231,0.0168,0.0556],[3811,0,-2.64,-0.1127,93.0,20.6,0.255,303136,2769611,0,"金山南路二段１０巷","華廈(10層以下)",44.0,51.1,-0.1826,-0.1604,0.0609],[3812,0,4.55,0.086,105.1,18.1,0.893,303308,2769589,0,"金山南路二段１３巷","華廈(10層以下)",2.0,46.4,-0.099,0.0057,0.2132],[3813,0,-1.22,-0.0217,92.6,21.8,0.306,303102,2769624,0,"信義路二段８６巷","無電梯公寓",35.0,20.0,-0.1595,-0.0997,0.073],[3814,0,9.28,0.1522,103.6,27.6,0.39,303016,2769695,0,"信義路二段４４巷","無電梯公寓",12.0,33.8,0.0437,0.2856,0.0931],[3815,0,-2.81,-0.0084,106.5,20.6,0.258,303137,2769613,0,"金山南路二段１０巷","華廈(10層以下)",44.0,43.2,-0.0795,-0.0505,0.0616],[3816,0,3.7,0.0386,100.3,18.7,0.599,303238,2769590,0,"金山南路二段１３巷","華廈(10層以下)",38.0,56.8,-0.085,-0.1714,0.143],[3817,0,-0.48,0.1275,103.6,20.9,0.254,303126,2769611,0,"金山南路二段１０巷","無電梯公寓",10.0,26.0,0.0307,0.203,0.0607],[3818,0,8.7,0.1204,98.7,32.1,0.64,302970,2769605,0,"信義路二段８６巷","無電梯公寓",11.0,31.0,-0.0583,0.0176,0.1528],[3819,2,-2.91,0.0052,88.2,18.9,-0.192,302909,2768766,0,"羅斯福路二段７７巷","無電梯公寓",44.0,13.8,-0.0466,-0.035,-0.0458],[3820,2,-2.85,0.0242,81.3,18.2,-0.268,302888,2768773,0,"羅斯福路二段７７巷","無電梯公寓",34.0,35.3,0.0044,-0.0118,-0.064],[3821,1,-1.91,0.2568,144.7,16.8,-0.019,302853,2768727,0,"羅斯福路二段","住宅大樓(11層+)",52.0,41.6,0.2283,0.016,-0.0047],[3822,2,-2.81,-0.1374,73.3,17.5,-1.147,302851,2768807,0,"羅斯福路二段７７巷","無電梯公寓",34.0,35.8,0.0682,0.0575,-0.2739],[3823,1,-2.38,-0.0285,82.6,18.1,-0.054,302895,2768749,0,"羅斯福路二段８１巷","無電梯公寓",43.0,34.7,-0.0931,-0.1526,-0.0128],[3824,1,-1.57,0.0221,84.9,17.8,0.003,302890,2768743,1,"羅斯福路二段８１巷","無電梯公寓",14.0,35.0,-0.0412,0.0694,0.0008],[3825,2,2.2,0.1775,106.5,17.6,-0.233,302775,2768897,1,"和平東路一段","無電梯公寓",9.0,23.5,0.2081,0.2367,-0.0557],[3826,1,1.64,-0.0738,81.9,18.5,-0.008,302727,2768969,0,"和平東路一段１１巷","無電梯公寓",34.0,32.9,-0.1115,-0.0996,-0.0018],[3827,1,-2.33,0.0424,92.1,19.1,0.126,302801,2769008,0,"潮州街６０巷","無電梯公寓",37.0,38.1,-0.0627,-0.0584,0.03],[3828,1,1.81,0.0676,86.6,22.4,0.024,302721,2769080,1,"潮州街２６巷","無電梯公寓",11.0,49.9,0.0114,0.0124,0.0058],[3829,1,-0.96,0.2603,106.2,20.7,0.096,302769,2769035,0,"杭州南路二段９３巷","無電梯公寓",42.0,55.5,0.1666,0.2227,0.0229],[3830,1,-1.74,-0.0917,86.7,17.8,0.001,302889,2768743,0,"羅斯福路二段８１巷","無電梯公寓",13.0,16.2,-0.1619,0.024,0.0001],[3831,0,-0.96,0.0673,99.0,18.9,0.158,302857,2768968,0,"羅斯福路二段３５巷","無電梯公寓",2.0,19.2,-0.0293,0.0296,0.0376],[3832,0,-0.6,0.0483,91.1,19.2,0.155,302858,2768986,0,"潮州街６０巷","無電梯公寓",9.0,38.2,-0.0361,-0.0211,0.0371],[3833,1,-2.18,0.09,110.0,19.6,0.132,302793,2769025,1,"杭州南路二段９３巷","無電梯公寓",43.0,13.3,-0.0184,-0.1724,0.0314],[3834,1,4.22,0.2745,126.4,20.0,-0.036,302697,2769019,0,"羅斯福路二段１５巷","無電梯公寓",1.0,18.2,0.2745,0.1614,-0.0085],[3835,1,1.65,-0.0078,108.9,21.7,-0.031,302698,2769064,0,"潮州街２６巷","華廈(10層以下)",46.0,21.8,-0.0326,-0.1634,-0.0073],[3836,2,-1.41,-0.0707,86.5,18.8,-0.469,302901,2768784,0,"羅斯福路二段７７巷","無電梯公寓",33.0,30.9,-0.029,-0.0286,-0.112],[3837,1,-2.18,0.1759,119.8,19.6,0.129,302792,2769025,0,"杭州南路二段９３巷","無電梯公寓",43.0,13.3,0.0682,-0.0853,0.0308],[3838,0,-1.1,0.4286,180.7,18.8,0.156,302832,2768993,0,"潮州街６０巷","華廈(10層以下)",45.0,8.1,0.3514,0.134,0.0372],[3839,1,1.32,0.0558,100.2,19.2,-0.013,302717,2768998,0,"羅斯福路二段１５巷","無電梯公寓",58.0,33.1,0.0131,-0.0534,-0.003],[3840,1,-3.34,0.0056,90.2,18.8,0.026,302749,2768979,0,"羅斯福路二段３５巷","無電梯公寓",59.0,37.0,-0.0875,-0.1241,0.0061],[3841,1,-4.67,-0.0562,83.1,18.4,-0.124,305149,2770803,1,"大安路一段１９巷","華廈(10層以下)",37.0,38.5,-0.0542,-0.0299,-0.0295],[3842,0,-0.48,0.5087,155.2,20.6,0.485,305262,2770776,0,"大安路一段３１巷","華廈(10層以下)",25.0,36.7,0.3839,0.4577,0.1159],[3843,0,-6.61,0.1829,111.8,13.4,0.243,305077,2770671,0,"大安路一段５２巷","華廈(10層以下)",14.0,38.2,0.1272,0.1214,0.0579],[3844,1,-4.92,-0.0326,91.6,16.9,-0.131,305125,2770796,0,"大安路一段","華廈(10層以下)",37.0,37.1,-0.0203,0.008,-0.0313],[3845,0,1.08,-0.1042,85.4,17.5,0.423,305171,2770625,0,"敦化南路一段１９０巷","華廈(10層以下)",12.0,41.0,-0.1756,-0.0153,0.101],[3846,0,1.15,0.0607,96.8,13.8,0.321,305031,2770436,0,"大安路一段８４巷","華廈(10層以下)",18.0,71.3,0.0098,0.0161,0.0767],[3847,1,-3.97,-0.054,94.3,18.4,-0.123,305149,2770803,0,"大安路一段１９巷","華廈(10層以下)",37.0,38.5,-0.0482,-0.0034,-0.0294],[3848,0,-3.81,-0.1264,100.0,13.5,0.272,305072,2770474,0,"忠孝東路四段","住宅大樓(11層+)",13.0,14.6,-0.2031,-0.1275,0.065],[3849,1,-6.83,-0.0185,99.2,15.3,-0.137,305084,2770811,0,"大安路一段１６巷","華廈(10層以下)",38.0,36.6,-0.0141,0.0152,-0.0328],[3850,1,-6.49,-0.0192,98.3,15.7,-0.129,305098,2770799,0,"大安路一段１６巷","華廈(10層以下)",38.0,37.9,-0.0141,0.0137,-0.0307],[3851,1,-1.19,-0.1041,90.3,19.8,-0.158,305171,2770826,0,"大安路一段１９巷","華廈(10層以下)",11.0,36.5,-0.067,-0.0681,-0.0377],[3852,0,-0.11,-0.0862,90.5,20.5,0.582,305290,2770778,0,"大安路一段３１巷","華廈(10層以下)",25.0,43.1,-0.2336,-0.1286,0.1391],[3853,0,-1.14,-0.0449,80.8,20.7,0.555,305287,2770822,0,"大安路一段１９巷","無電梯公寓",2.0,38.2,-0.2108,0.0244,0.1327],[3854,0,-1.37,-0.0985,83.2,20.7,0.555,305288,2770824,0,"大安路一段１９巷","無電梯公寓",2.0,19.1,-0.2699,-0.0673,0.1327],[3855,0,0.76,0.066,90.1,19.0,0.483,305239,2770602,0,"敦化南路一段１９０巷","華廈(10層以下)",53.0,61.6,-0.0524,-0.0466,0.1154],[3856,0,1.37,-0.0718,89.0,19.0,0.482,305240,2770603,0,"敦化南路一段１９０巷","華廈(10層以下)",56.0,62.0,-0.1888,-0.1654,0.1151],[3857,0,-3.78,0.119,87.2,17.3,0.388,305168,2770655,0,"大安路一段５１巷","無電梯公寓",53.0,41.3,-0.0122,-0.0649,0.0926],[3858,0,-3.75,0.0454,81.2,17.3,0.389,305167,2770654,0,"大安路一段５１巷","無電梯公寓",53.0,41.3,-0.0871,-0.1367,0.093],[3859,0,-4.48,0.1012,83.7,16.6,0.226,305133,2770710,0,"敦化南路一段１６０巷","無電梯公寓",53.0,46.8,0.0082,-0.0523,0.054],[3860,0,-3.29,0.1887,98.2,17.3,0.224,305160,2770707,0,"敦化南路一段１６０巷","無電梯公寓",55.0,46.8,0.1009,0.0446,0.0534],[3861,0,-2.86,0.6962,174.4,17.6,0.221,305170,2770710,0,"敦化南路一段１６０巷","無電梯公寓",57.0,46.8,0.6165,0.5172,0.0528],[3862,0,-10.55,0.0415,92.6,13.5,0.173,305009,2770671,0,"大安路一段５２巷","無電梯公寓",58.0,36.5,-0.0745,-0.0953,0.0413],[3863,1,-6.18,0.0254,92.7,19.2,-0.011,305186,2770775,0,"大安路一段３１巷","無電梯公寓",58.0,28.7,-0.0489,-0.0764,-0.0027],[3864,0,-2.55,0.1106,102.8,18.5,0.191,305188,2770722,1,"敦化南路一段１６０巷","無電梯公寓",59.0,31.1,0.0187,-0.0173,0.0457],[3865,0,-1.68,0.1513,106.5,18.4,0.438,305233,2770647,0,"大安路一段５１巷","無電梯公寓",60.0,37.0,0.0116,-0.023,0.1046],[3866,0,-1.54,0.155,105.2,18.7,0.462,305236,2770623,0,"敦化南路一段１９０巷","無電梯公寓",59.0,37.1,-0.0003,-0.0116,0.1103],[3867,0,-1.68,0.1069,85.1,22.6,0.881,303850,2769833,0,"新生南路一段１４５巷","無電梯公寓",35.0,38.2,-0.1661,-0.117,0.2105],[3868,0,8.45,0.1963,88.4,33.0,0.271,304123,2769995,0,"仁愛路三段２４巷","無電梯公寓",5.0,38.7,0.0934,0.0626,0.0648],[3869,0,1.61,-0.0305,78.2,26.7,0.296,304040,2769846,0,"建國南路一段２８６巷","無電梯公寓",36.0,25.8,-0.1625,-0.1188,0.0707],[3870,0,4.15,0.1936,92.2,29.6,0.256,304173,2769910,0,"建國南路一段２７０巷","無電梯公寓",36.0,37.2,0.0742,0.0537,0.0611],[3871,0,2.75,0.1978,87.5,25.2,0.375,304142,2769777,0,"新生南路一段１５７巷","無電梯公寓",2.0,44.4,0.0745,0.1901,0.0895],[3872,0,4.13,0.2773,96.2,27.9,0.344,304015,2769889,1,"新生南路一段１４３巷","無電梯公寓",4.0,39.5,0.1598,0.168,0.0821],[3873,0,2.24,0.0948,78.0,24.7,0.36,304193,2769767,0,"新生南路一段１５７巷","無電梯公寓",6.0,48.1,-0.0296,0.0872,0.086],[3874,0,-0.0,0.3373,108.8,23.3,0.86,303879,2769853,0,"新生南路一段１４５巷","無電梯公寓",3.0,25.1,0.092,0.1279,0.2054],[3875,0,12.5,0.0158,81.9,34.0,0.63,304027,2769679,0,"新生南路一段１６５巷","無電梯公寓",1.0,20.8,-0.1807,-0.036,0.1504],[3876,0,0.54,0.0138,90.1,24.2,0.765,303926,2769856,0,"新生南路一段１４５巷","無電梯公寓",34.0,17.9,-0.2246,-0.1575,0.1828],[3877,1,5.97,-0.0842,93.0,30.2,-0.051,304341,2769860,0,"建國南路一段２９１巷","住宅大樓(11層+)",41.0,27.1,-0.1296,-0.0597,-0.0123],[3878,0,2.42,0.1909,93.0,25.5,0.793,303882,2769968,0,"新生南路一段１３７巷","無電梯公寓",9.0,41.5,-0.0303,0.0322,0.1893],[3879,0,1.15,0.0028,76.1,22.9,0.867,303870,2769833,0,"新生南路一段１４５巷","無電梯公寓",1.0,45.2,-0.2275,-0.1687,0.2071],[3880,0,1.75,0.3972,115.3,24.6,0.806,303905,2769767,0,"新生南路一段１５７巷","無電梯公寓",37.0,50.3,0.1598,0.2,0.1926],[3881,0,-0.58,0.015,83.5,22.7,0.875,303859,2769832,0,"新生南路一段１４５巷","無電梯公寓",35.0,35.9,-0.2461,-0.1804,0.2091],[3882,0,7.16,0.0453,82.9,30.3,0.249,304079,2769957,0,"建國南路一段２５８巷","無電梯公寓",1.0,33.2,-0.039,-0.0481,0.0595],[3883,0,2.64,-0.0286,80.6,26.7,0.25,304151,2769852,1,"建國南路一段３０４巷","無電梯公寓",37.0,33.0,-0.1369,-0.1382,0.0597],[3884,0,7.45,0.1465,97.4,31.9,0.288,304083,2769998,1,"仁愛路三段２４巷","無電梯公寓",15.0,23.4,0.0346,0.0448,0.0688],[3885,0,2.45,-0.0765,78.0,26.7,0.249,304149,2769853,0,"建國南路一段３０４巷","無電梯公寓",37.0,33.0,-0.1929,-0.1932,0.0594],[3886,1,5.45,-0.0624,93.9,30.2,-0.051,304341,2769862,0,"建國南路一段","住宅大樓(11層+)",41.0,29.8,-0.1062,-0.0571,-0.0123],[3887,0,-0.66,0.1977,105.8,23.1,0.835,303874,2769789,1,"新生南路一段１５１巷","無電梯公寓",44.0,26.5,-0.0672,-0.0005,0.1995],[3888,0,3.05,-0.1118,77.4,27.4,0.252,304169,2769876,0,"建國南路一段２８６巷","無電梯公寓",34.0,25.6,-0.2299,-0.2116,0.0603],[3889,0,0.26,0.4932,131.6,22.4,0.868,303850,2769818,0,"新生南路一段１５１巷","無電梯公寓",4.0,35.0,0.252,0.3162,0.2074],[3890,0,3.35,0.0958,100.1,26.1,0.766,303892,2769993,0,"新生南路一段１３７巷","華廈(10層以下)",38.0,44.4,-0.1083,-0.0902,0.183],[3891,0,1.91,0.0607,88.8,24.0,0.773,303933,2769791,0,"新生南路一段１５１巷","無電梯公寓",2.0,27.0,-0.1575,-0.0659,0.1847],[3892,1,5.68,0.1255,117.2,30.2,-0.051,304340,2769862,0,"建國南路一段２９１巷","住宅大樓(11層+)",41.0,24.9,0.0729,0.134,-0.0123],[3893,0,2.77,0.0816,92.7,27.1,0.512,303987,2769884,0,"新生南路一段１４３巷","無電梯公寓",34.0,27.8,-0.0958,-0.0471,0.1223],[3894,0,9.99,0.1147,122.8,29.2,0.255,304132,2769916,0,"建國南路一段３０４巷","華廈(10層以下)",43.0,11.6,0.0552,0.0678,0.0608],[3895,0,7.32,0.3683,122.8,31.3,0.262,304146,2769953,0,"建國南路一段２５８巷","無電梯公寓",8.0,20.0,0.2685,0.2959,0.0627],[3896,0,2.3,0.1586,95.7,23.9,0.82,303878,2769769,0,"新生南路一段１５７巷","無電梯公寓",1.0,32.2,-0.0701,0.0201,0.1959],[3897,0,6.7,0.0306,82.6,30.0,0.245,304101,2769936,0,"建國南路一段２７０巷","無電梯公寓",6.0,46.6,-0.0605,-0.1068,0.0585],[3898,0,3.57,-0.0122,84.5,25.6,0.643,303981,2769789,0,"建國南路一段３０４巷","無電梯公寓",1.0,33.6,-0.1979,-0.1428,0.1536],[3899,0,0.28,0.1179,106.6,24.2,0.769,303926,2769854,0,"新生南路一段１４５巷","無電梯公寓",34.0,17.9,-0.1298,-0.1083,0.1836],[3900,0,4.59,-0.0764,84.7,24.9,0.288,304223,2769807,1,"建國南路一段３１８巷","華廈(10層以下)",12.0,53.1,-0.1473,-0.042,0.0688],[3901,0,6.37,0.2296,125.2,26.2,0.759,303933,2769750,0,"信義路三段１５７巷","華廈(10層以下)",9.0,35.1,0.046,0.0757,0.1814],[3902,0,3.17,0.5568,159.2,26.1,0.473,304156,2769742,0,"新生南路一段１５７巷","無電梯公寓",35.0,27.4,0.3822,0.3431,0.113],[3903,0,2.22,0.2247,108.1,24.2,0.782,303928,2769782,0,"新生南路一段１５１巷","無電梯公寓",2.0,31.3,0.0042,0.0492,0.1868],[3904,0,3.38,0.1618,104.0,25.5,0.656,303979,2769785,0,"建國南路一段３０４巷","無電梯公寓",1.0,26.0,-0.0292,0.0408,0.1567],[3905,0,5.98,0.0747,95.1,30.8,0.259,304126,2769948,0,"建國南路一段２７０巷","無電梯公寓",35.0,32.3,-0.046,-0.0587,0.0619],[3906,1,6.62,0.095,118.3,31.4,-0.051,304339,2769880,1,"建國南路一段２７９巷","住宅大樓(11層+)",41.0,26.6,0.043,0.0627,-0.0121],[3907,0,13.24,0.1448,103.9,34.0,0.629,304028,2769679,0,"新生南路一段１６５巷","無電梯公寓",1.0,24.1,-0.0467,0.0549,0.1503],[3908,0,-0.74,0.1351,105.9,23.0,0.876,303866,2769850,0,"新生南路一段１４５巷","無電梯公寓",34.0,23.5,-0.1386,-0.114,0.2093],[3909,0,13.31,0.1645,106.3,34.0,0.629,304028,2769679,0,"新生南路一段１６５巷","無電梯公寓",1.0,24.1,-0.0288,0.0774,0.1503],[3910,0,11.88,0.1273,111.5,32.0,0.608,304044,2769702,0,"新生南路一段１６１巷","華廈(10層以下)",31.0,45.6,-0.0366,-0.0623,0.1453],[3911,0,13.28,0.0855,98.1,34.0,0.629,304028,2769678,0,"新生南路一段１６５巷","無電梯公寓",1.0,24.1,-0.1069,-0.003,0.1503],[3912,0,1.39,0.1973,101.8,23.8,0.839,303888,2769877,0,"新生南路一段１４３巷","無電梯公寓",2.0,37.8,-0.0395,-0.0345,0.2004],[3913,0,0.88,0.4331,128.2,23.4,0.87,303864,2769877,0,"新生南路一段１４３巷","無電梯公寓",2.0,37.8,0.191,0.1956,0.2079],[3914,0,4.89,-0.0833,85.5,24.9,0.287,304224,2769806,0,"建國南路一段３１８巷","華廈(10層以下)",12.0,53.1,-0.1438,-0.0182,0.0686],[3915,0,5.38,0.1385,102.4,28.6,0.203,304088,2769896,0,"建國南路一段２８６巷","無電梯公寓",8.0,25.9,0.0633,0.0557,0.0486],[3916,0,6.27,0.1664,124.2,27.3,0.696,303974,2769751,0,"新生南路一段１５７巷","華廈(10層以下)",35.0,32.2,-0.0081,0.0544,0.1663],[3917,0,2.37,0.0695,89.1,23.6,0.823,303838,2769750,0,"新生南路一段１５７巷","無電梯公寓",8.0,45.5,-0.1563,-0.018,0.1966],[3918,0,5.42,0.1045,92.9,26.3,0.46,304189,2769725,0,"新生南路一段１６１巷","無電梯公寓",6.0,44.7,-0.0364,0.0491,0.1099],[3919,0,7.54,0.0464,90.4,28.0,0.535,304163,2769705,0,"新生南路一段１６１巷","無電梯公寓",1.0,36.5,-0.1102,-0.0202,0.1278],[3920,0,2.58,-0.0172,90.9,26.7,0.293,304040,2769847,0,"建國南路一段２８６巷","無電梯公寓",36.0,25.8,-0.1336,-0.073,0.0701],[3921,1,8.33,-0.0223,107.6,32.8,-0.046,304370,2769875,0,"建國南路一段２７９巷","住宅大樓(11層+)",41.0,24.9,-0.0673,-0.0272,-0.0109],[3922,0,-1.41,0.1555,102.1,23.1,0.842,303889,2769831,0,"新生南路一段１４５巷","無電梯公寓",56.0,38.2,-0.1172,-0.0969,0.2012],[3923,0,2.27,0.1198,108.0,25.6,0.792,303842,2769710,0,"新生南路一段１６１巷","無電梯公寓",58.0,23.0,-0.1408,-0.0662,0.1892],[3924,0,3.18,0.1398,91.2,29.8,0.236,304066,2769936,0,"建國南路一段２７０巷","無電梯公寓",55.0,28.6,0.0109,0.0647,0.0565],[3925,1,-6.96,0.0514,83.5,14.9,-0.091,304953,2770779,0,"復興南路一段１０７巷","無電梯公寓",1.0,50.3,0.0391,0.01,-0.0217],[3926,0,-2.33,0.0553,92.0,19.6,0.317,304982,2769314,0,"瑞安街２３巷","華廈(10層以下)",12.0,37.4,-0.0244,0.0692,0.0756],[3927,1,0.03,-0.0802,85.0,19.2,0.131,304898,2769223,0,"復興南路二段１１１巷","華廈(10層以下)",35.0,32.8,-0.1044,-0.0628,0.0312],[3928,1,-3.67,0.0035,89.4,19.0,0.078,304888,2769273,0,"復興南路二段１１１巷","華廈(10層以下)",36.0,36.3,-0.0405,-0.0364,0.0186],[3929,0,-6.3,0.0706,92.1,20.1,0.454,305000,2769209,0,"大安路二段１３２巷","華廈(10層以下)",39.0,60.3,-0.0346,-0.0328,0.1085],[3930,1,-2.47,-0.0424,86.3,19.2,0.037,304907,2769365,0,"瑞安街","華廈(10層以下)",36.0,33.5,-0.0788,-0.0562,0.0089],[3931,0,-4.24,0.1434,98.4,20.1,0.454,305000,2769209,0,"大安路二段１３２巷","華廈(10層以下)",39.0,41.2,0.0213,-0.0309,0.1085],[3932,0,-4.13,0.2101,105.6,20.1,0.457,304999,2769209,0,"大安路二段１３２巷","華廈(10層以下)",39.0,41.2,0.0845,0.0389,0.1092],[3933,0,-5.72,-0.1352,78.1,21.0,0.334,305087,2769237,0,"大安路二段１２２巷","華廈(10層以下)",36.0,51.2,-0.2101,-0.181,0.0798],[3934,0,-1.11,0.0789,108.1,21.1,0.334,305127,2769428,0,"大安路二段","華廈(10層以下)",43.0,25.4,-0.0224,0.0413,0.0797],[3935,0,3.53,0.122,103.0,25.5,0.329,305192,2769334,0,"四維路１５４巷","華廈(10層以下)",16.0,39.1,0.0467,-0.0064,0.0786],[3936,0,0.37,0.0405,86.7,23.9,0.326,305133,2769338,0,"大安路二段５３巷","無電梯公寓",1.0,24.1,-0.0677,-0.0541,0.0778],[3937,1,-1.71,-0.0164,96.3,19.2,0.038,304909,2769365,0,"瑞安街","華廈(10層以下)",36.0,31.7,-0.0494,-0.0087,0.0092],[3938,0,3.08,0.3012,123.8,25.5,0.33,305192,2769335,0,"四維路１５４巷","華廈(10層以下)",16.0,39.1,0.2236,0.154,0.0788],[3939,0,-5.44,-0.0304,87.7,19.7,0.456,304977,2769241,0,"大安路二段１３２巷","華廈(10層以下)",39.0,66.1,-0.1307,-0.1198,0.1089],[3940,0,1.74,-0.1813,88.1,19.8,0.143,304937,2769291,0,"瑞安街３１巷","華廈(10層以下)",36.0,27.3,-0.206,-0.0883,0.0343],[3941,0,-3.03,-0.0068,82.7,19.8,0.204,304946,2769274,0,"瑞安街３１巷","無電梯公寓",5.0,38.7,-0.0897,0.0699,0.0487],[3942,0,-4.1,0.0426,86.7,19.6,0.377,305040,2769232,0,"大安路二段１２２巷","無電梯公寓",2.0,39.8,-0.0617,0.1215,0.09],[3943,0,-2.67,-0.0692,77.1,19.8,0.214,304948,2769274,0,"瑞安街３１巷","無電梯公寓",5.0,44.1,-0.1428,0.0001,0.051],[3944,0,0.05,0.0888,98.9,26.1,0.312,305220,2769335,0,"四維路１５４巷","無電梯公寓",58.0,30.3,-0.0492,-0.0611,0.0746],[3945,0,-2.36,0.0373,92.8,22.9,0.305,305183,2769463,0,"信義路四段７４巷","無電梯公寓",56.0,18.8,-0.1124,-0.1134,0.073],[3946,2,9.05,-0.4119,53.6,37.3,-0.961,305547,2767876,0,"辛亥路三段１５７巷","無電梯公寓",19.0,24.9,-0.2091,-0.137,-0.2295],[3947,2,7.79,-0.3532,53.9,38.2,-0.964,305463,2767820,0,"辛亥路三段１５７巷","無電梯公寓",37.0,38.6,-0.1504,-0.095,-0.2303],[3948,2,8.42,-0.3208,61.2,35.8,-1.038,305624,2767962,0,"臥龍街１５１巷","無電梯公寓",36.0,24.8,-0.1293,-0.0342,-0.2479],[3949,2,9.65,-0.3454,56.2,35.8,-1.038,305624,2767962,0,"臥龍街１５１巷","無電梯公寓",11.0,31.8,-0.134,-0.0312,-0.248],[3950,2,12.19,-0.5314,47.8,40.1,-0.948,305627,2767890,1,"臥龍街","無電梯公寓",24.0,29.3,-0.3463,-0.2594,-0.2265],[3951,2,15.94,-0.3602,57.4,42.7,-1.06,305710,2767914,0,"安居街","無電梯公寓",15.0,26.1,-0.1486,-0.0969,-0.2532],[3952,2,12.81,-0.5198,48.0,41.2,-0.943,305619,2767868,0,"臥龍街１８８巷","無電梯公寓",24.0,29.5,-0.3317,-0.2541,-0.2252],[3953,2,12.87,0.6352,155.3,41.7,-0.94,305611,2767852,0,"臥龍街１８８巷","無電梯公寓",24.0,23.8,0.8246,0.8954,-0.2245],[3954,2,13.85,-0.2343,60.7,43.4,-0.938,305574,2767774,0,"臥龍街１８８巷","無電梯公寓",10.0,33.0,-0.0244,0.0394,-0.2242],[3955,2,12.74,0.4829,130.4,41.2,-0.942,305621,2767867,0,"臥龍街１８８巷","無電梯公寓",24.0,29.5,0.6727,0.7457,-0.225],[3956,2,10.62,-0.1798,84.1,35.8,-1.038,305625,2767962,0,"臥龍街１５１巷","華廈(10層以下)",35.0,30.7,0.0472,0.1006,-0.248],[3957,2,10.53,-0.3625,57.2,38.5,-0.954,305562,2767863,1,"辛亥路三段１５７巷","無電梯公寓",6.0,31.4,-0.1589,-0.0716,-0.2278],[3958,2,8.81,-0.3529,60.9,37.3,-0.961,305548,2767877,0,"辛亥路三段１５７巷","無電梯公寓",19.0,24.3,-0.16,-0.0845,-0.2295],[3959,2,9.22,-0.2463,68.7,38.5,-0.956,305535,2767843,0,"辛亥路三段１５７巷","無電梯公寓",20.0,19.6,-0.0517,0.0145,-0.2283],[3960,2,13.01,-0.3595,60.9,41.7,-0.939,305612,2767851,0,"臥龍街１８８巷","無電梯公寓",24.0,23.8,-0.1759,-0.0964,-0.2244],[3961,2,10.82,-0.3539,61.0,37.3,-1.012,305636,2767942,1,"安居街１２４巷","無電梯公寓",10.0,22.1,-0.1514,-0.0508,-0.2418],[3962,2,13.95,-0.2419,63.7,43.4,-0.938,305575,2767773,0,"臥龍街１８８巷","無電梯公寓",10.0,33.0,-0.0367,0.0329,-0.2241],[3963,2,10.68,-0.3674,71.2,35.8,-1.042,305626,2767963,0,"臥龍街１５１巷","華廈(10層以下)",39.0,29.8,-0.1314,0.0004,-0.2489],[3964,2,7.82,-0.3474,58.7,38.2,-0.964,305464,2767821,1,"辛亥路三段１５７巷","無電梯公寓",37.0,38.6,-0.143,0.0011,-0.2303],[3965,2,10.3,-0.2599,68.9,39.2,-0.952,305549,2767837,0,"辛亥路三段１５７巷","無電梯公寓",20.0,19.9,-0.0571,0.1004,-0.2274],[3966,0,1.2,0.0115,82.8,21.5,0.332,305656,2769635,0,"信義路四段１９９巷","華廈(10層以下)",36.0,60.0,-0.0973,-0.0332,0.0793],[3967,0,-8.28,-0.0503,91.6,14.7,0.322,306077,2769693,0,"信義路四段２６５巷","華廈(10層以下)",44.0,15.1,-0.163,-0.2574,0.0768],[3968,0,-8.13,0.1737,90.3,14.7,0.304,306084,2769676,0,"信義路四段２６５巷","無電梯公寓",1.0,30.4,0.0601,0.1234,0.0727],[3969,0,2.53,0.0915,96.0,23.3,0.383,305638,2769680,0,"安和路一段１０２巷","華廈(10層以下)",36.0,43.9,-0.0343,0.0152,0.0916],[3970,1,1.99,0.0933,90.0,24.8,0.132,305865,2769892,0,"仁愛路四段３００巷","華廈(10層以下)",30.0,52.4,0.0476,0.0567,0.0315],[3971,0,2.19,0.0719,94.7,25.5,0.194,305824,2769897,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,37.6,0.0001,0.0081,0.0464],[3972,1,-6.68,0.0114,87.8,16.2,0.07,306132,2769760,0,"延吉街","華廈(10層以下)",35.0,41.0,-0.0322,-0.0171,0.0168],[3973,0,-4.37,0.0717,94.9,18.2,0.275,305907,2769762,0,"信義路四段２６５巷","華廈(10層以下)",39.0,38.8,-0.0146,-0.0472,0.0656],[3974,0,-5.08,0.0444,100.0,15.6,0.361,306048,2769720,0,"信義路四段２６５巷","華廈(10層以下)",17.0,30.0,-0.0425,0.0341,0.0862],[3975,0,2.3,0.046,98.0,22.0,0.383,305653,2769662,0,"信義路四段１９９巷","華廈(10層以下)",36.0,42.8,-0.0665,-0.0004,0.0914],[3976,1,-2.35,0.0225,96.0,19.8,0.113,306107,2769848,0,"延吉街２４１巷","華廈(10層以下)",36.0,37.5,-0.0234,0.0169,0.0271],[3977,1,3.0,0.0275,92.8,22.4,0.002,305777,2770178,0,"忠孝東路四段２１６巷","華廈(10層以下)",10.0,42.6,0.0161,0.0069,0.0006],[3978,1,-5.83,-0.1097,86.4,15.9,-0.07,306146,2769674,1,"延吉街","華廈(10層以下)",38.0,32.4,-0.114,-0.0805,-0.0166],[3979,0,-3.68,-0.0055,103.0,14.6,0.184,305978,2769593,0,"信義路四段","住宅大樓(11層+)",41.0,25.7,-0.0704,-0.054,0.0439],[3980,1,3.48,0.0629,97.9,22.8,-0.022,305763,2770173,0,"安和路一段４９巷","華廈(10層以下)",10.0,39.2,0.0545,0.0538,-0.0052],[3981,0,3.26,0.0188,93.5,23.1,0.36,305634,2769659,0,"安和路一段１１２巷","華廈(10層以下)",39.0,45.8,-0.0905,0.0061,0.0861],[3982,0,-3.63,-0.0938,83.5,15.9,0.446,305984,2769688,0,"信義路四段２６５巷","華廈(10層以下)",5.0,37.4,-0.19,0.0302,0.1065],[3983,0,-5.03,0.1921,119.1,16.4,0.375,305927,2769711,0,"信義路四段２６５巷","華廈(10層以下)",38.0,32.4,0.0848,0.048,0.0895],[3984,1,2.04,-0.0192,91.8,24.5,0.014,305894,2769937,1,"仁愛路四段２６６巷","華廈(10層以下)",31.0,39.2,-0.0392,-0.0374,0.0033],[3985,0,2.79,0.0427,95.8,24.1,0.214,305859,2769852,0,"安和路一段１２７巷","華廈(10層以下)",20.0,43.3,-0.0151,0.0471,0.0512],[3986,1,3.34,0.0125,93.1,23.0,-0.028,305759,2770167,1,"安和路一段４９巷","華廈(10層以下)",10.0,41.7,0.0004,-0.0016,-0.0068],[3987,0,1.6,0.1981,110.1,25.7,0.208,305730,2770038,0,"仁愛路四段","住宅大樓(11層+)",17.0,42.0,0.1141,0.0697,0.0496],[3988,0,-3.82,-0.0636,87.4,15.9,0.447,305982,2769688,0,"信義路四段２６５巷","華廈(10層以下)",5.0,37.4,-0.1686,0.0382,0.1067],[3989,1,-5.83,0.0476,86.1,16.4,0.092,305801,2769655,0,"安和路一段１４１巷","無電梯公寓",38.0,42.0,-0.0327,-0.0334,0.0219],[3990,0,0.51,0.0109,95.7,20.9,0.303,305737,2769801,1,"安和路一段","華廈(10層以下)",15.0,36.6,-0.0695,-0.0484,0.0724],[3991,0,7.5,0.295,125.9,27.7,0.413,305631,2769803,0,"敦化南路一段２９５巷","華廈(10層以下)",15.0,39.3,0.1824,0.1276,0.0986],[3992,0,-3.45,0.156,98.1,19.1,0.251,305820,2769769,0,"安和路一段１１７巷","無電梯公寓",14.0,30.6,0.0529,0.0567,0.06],[3993,0,-0.59,0.0651,102.6,22.0,0.161,305998,2769873,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,34.2,0.0052,0.0021,0.0384],[3994,0,1.09,0.0975,95.5,21.1,0.404,305677,2769725,0,"信義路四段１９９巷","華廈(10層以下)",29.0,60.7,-0.0132,0.0558,0.0966],[3995,0,4.1,0.4397,123.5,25.9,0.351,305594,2769725,0,"安和路一段９０巷","無電梯公寓",14.0,42.1,0.3074,0.1035,0.0839],[3996,1,-5.01,-0.1282,82.9,16.1,0.023,306143,2769743,0,"延吉街","華廈(10層以下)",16.0,48.3,-0.1446,-0.094,0.0054],[3997,0,-3.92,0.0111,102.9,17.8,0.283,305916,2769753,1,"信義路四段２６５巷","華廈(10層以下)",39.0,36.3,-0.0778,-0.0871,0.0676],[3998,0,-5.73,0.1826,112.8,15.6,0.423,306030,2769703,1,"信義路四段２６５巷","華廈(10層以下)",35.0,50.5,0.067,0.1048,0.101],[3999,1,-3.17,0.1693,118.7,22.1,0.104,306000,2769978,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,55.8,0.1357,0.1433,0.0249],[4000,0,-6.82,-0.0317,89.8,14.6,0.257,306084,2769650,0,"信義路四段２６５巷","華廈(10層以下)",42.0,56.2,-0.1174,-0.0663,0.0613],[4001,1,-0.68,0.1606,108.8,22.4,0.084,305985,2769978,0,"仁愛路四段３００巷","華廈(10層以下)",38.0,52.4,0.1213,0.0865,0.0202],[4002,0,7.53,0.3011,133.5,27.7,0.413,305632,2769801,0,"敦化南路一段２９５巷","華廈(10層以下)",15.0,39.3,0.1855,0.14,0.0987],[4003,0,-7.18,-0.0253,97.5,17.1,0.3,306029,2769759,0,"信義路四段２６５巷","華廈(10層以下)",44.0,63.9,-0.1036,-0.0356,0.0718],[4004,0,-4.47,0.0571,87.1,17.2,0.247,305826,2769713,0,"安和路一段１２７巷","無電梯公寓",8.0,45.0,-0.038,-0.0474,0.0589],[4005,0,-3.88,0.0565,107.9,17.8,0.284,305914,2769752,0,"信義路四段２６５巷","華廈(10層以下)",39.0,36.3,-0.0336,-0.0406,0.0679],[4006,0,5.86,0.2545,136.9,26.0,0.262,305581,2769707,0,"安和路一段１０２巷","華廈(10層以下)",32.0,30.7,0.1674,0.19,0.0625],[4007,0,-5.18,-0.0404,91.7,17.0,0.376,305957,2769736,0,"信義路四段２６５巷","無電梯公寓",8.0,13.1,-0.1647,-0.0622,0.0897],[4008,0,0.87,-0.0753,86.7,20.1,0.405,305683,2769701,1,"信義路四段１９９巷","華廈(10層以下)",26.0,59.4,-0.1786,-0.1085,0.0967],[4009,0,-6.43,0.107,102.4,16.4,0.391,305943,2769717,0,"信義路四段２６５巷","華廈(10層以下)",38.0,83.9,0.0285,0.1595,0.0935],[4010,0,-4.74,-0.0868,91.9,15.5,0.352,305957,2769654,0,"信義路四段２６５巷","華廈(10層以下)",36.0,45.1,-0.1824,-0.1091,0.0841],[4011,0,-6.87,-0.0271,91.0,15.0,0.383,306054,2769688,0,"信義路四段２６５巷","無電梯公寓",1.0,15.4,-0.1494,-0.0261,0.0914],[4012,1,-4.77,0.0099,86.3,16.1,0.128,305858,2769656,0,"信義路四段２６５巷","無電梯公寓",13.0,41.7,-0.0526,-0.0105,0.0306],[4013,0,7.47,-0.0358,98.0,23.2,0.338,305632,2769639,0,"安和路一段１１２巷","華廈(10層以下)",40.0,45.2,-0.1057,0.0676,0.0807],[4014,2,-6.48,-0.0192,76.4,16.3,-0.407,304731,2770430,0,"忠孝東路三段２７６巷","無電梯公寓",36.0,37.3,0.008,0.0598,-0.0972],[4015,2,-5.4,-0.1353,77.6,15.0,-0.228,304754,2770606,0,"安東街","華廈(10層以下)",13.0,36.1,-0.0897,-0.085,-0.0544],[4016,1,-1.97,0.1224,113.0,19.5,-0.161,304787,2770340,0,"忠孝東路三段２４８巷","華廈(10層以下)",48.0,14.7,0.1128,0.1492,-0.0384],[4017,2,-1.24,-0.0724,78.9,20.8,-0.394,304703,2770378,0,"忠孝東路三段２４８巷","無電梯公寓",36.0,31.7,-0.0413,0.0362,-0.0941],[4018,2,-5.36,-0.2662,63.7,16.4,-0.401,304729,2770426,0,"忠孝東路三段２７６巷","無電梯公寓",36.0,36.9,-0.23,-0.1668,-0.0957],[4019,2,-4.4,0.0153,98.7,15.0,-0.216,304755,2770605,0,"安東街","華廈(10層以下)",13.0,30.3,0.0663,0.0806,-0.0516],[4020,2,-2.43,0.0036,85.8,19.7,-0.373,304732,2770378,0,"忠孝東路三段２４８巷","無電梯公寓",36.0,32.0,0.0257,0.0956,-0.0891],[4021,2,-0.52,0.2097,119.7,19.7,-0.374,304732,2770379,0,"忠孝東路三段２４８巷","華廈(10層以下)",36.0,35.6,0.2733,0.3244,-0.0892],[4022,2,-6.92,-0.0371,101.9,15.0,-0.217,304754,2770607,0,"安東街","華廈(10層以下)",13.0,44.7,0.025,0.0885,-0.0519],[4023,1,4.29,0.0505,107.4,24.9,-0.097,304704,2770287,0,"仁愛路三段１２３巷","華廈(10層以下)",37.0,35.4,0.0403,0.0869,-0.0232],[4024,1,-4.26,-0.0886,94.0,15.3,-0.104,304769,2770613,0,"安東街","華廈(10層以下)",13.0,34.7,-0.0581,-0.1555,-0.0249],[4025,2,-9.45,-0.4248,53.8,15.6,-0.221,304710,2770654,0,"忠孝東路三段２５１巷","無電梯公寓",54.0,23.2,-0.4469,-0.3268,-0.0528],[4026,2,17.45,-0.2565,57.9,45.3,-1.038,305718,2767890,0,"臥龍街","無電梯公寓",14.0,26.8,-0.0491,0.0136,-0.248],[4027,2,16.22,-0.2771,58.0,44.7,-1.087,305743,2767907,0,"臥龍街１９５巷","無電梯公寓",35.0,28.6,-0.0747,0.0301,-0.2597],[4028,2,16.25,-0.2222,61.6,44.7,-1.088,305744,2767906,0,"臥龍街１９５巷","無電梯公寓",35.0,27.6,-0.0209,0.0869,-0.2598],[4029,2,19.27,-0.2419,62.3,46.5,-1.037,305723,2767881,0,"臥龍街","無電梯公寓",14.0,29.9,-0.0271,0.0342,-0.2477],[4030,2,19.31,-0.4586,50.2,46.5,-1.036,305723,2767881,0,"臥龍街","無電梯公寓",14.0,29.9,-0.2449,-0.1804,-0.2475],[4031,2,19.4,-0.3628,61.0,46.9,-1.095,305768,2767897,1,"臥龍街１９５巷","無電梯公寓",36.0,27.4,-0.1589,-0.038,-0.2616],[4032,2,21.12,-0.3542,61.0,48.2,-1.094,305794,2767897,0,"臥龍街","無電梯公寓",36.0,30.5,-0.1524,-0.0242,-0.2613],[4033,2,20.69,-0.4172,58.0,47.9,-1.094,305790,2767897,0,"臥龍街","無電梯公寓",36.0,26.6,-0.2142,-0.0884,-0.2614],[4034,2,16.94,-0.0932,79.5,44.7,-1.087,305744,2767906,0,"臥龍街１９５巷","無電梯公寓",35.0,27.0,0.1117,0.2174,-0.2596],[4035,2,20.99,-0.2844,65.8,47.9,-1.091,305804,2767903,0,"臥龍街２０３巷","無電梯公寓",36.0,29.5,-0.0847,0.0479,-0.2605],[4036,2,18.63,-0.1641,73.8,45.8,-1.089,305785,2767911,0,"臥龍街１９５巷","無電梯公寓",36.0,29.1,0.0386,0.1612,-0.2601],[4037,2,20.98,-0.2052,72.8,47.9,-1.094,305791,2767897,1,"臥龍街","無電梯公寓",36.0,26.6,0.0079,0.2192,-0.2614],[4038,2,-7.61,-0.0585,72.1,19.6,-0.35,305689,2769108,0,"樂利路５巷","無電梯公寓",35.0,32.6,-0.0257,-0.0783,-0.0837],[4039,2,-5.12,-0.2469,52.3,21.0,-0.325,305668,2769092,0,"樂利路５巷","無電梯公寓",19.0,60.6,-0.2041,-0.1499,-0.0775],[4040,2,-8.41,-0.1338,71.8,12.8,-0.577,305891,2769233,0,"臨江街１１８巷","無電梯公寓",34.0,24.5,-0.0283,0.002,-0.1379],[4041,2,-8.16,-0.176,64.4,18.9,-0.366,305699,2769116,0,"樂利路５巷","無電梯公寓",35.0,32.3,-0.1411,-0.1889,-0.0874],[4042,1,-0.23,0.3911,88.6,19.3,-0.028,305676,2769396,0,"敦化南路二段６３巷","華廈(10層以下)",33.0,71.1,0.3756,0.158,-0.0068],[4043,1,2.04,0.1635,90.5,26.2,0.055,305581,2769284,0,"敦化南路二段８１巷","無電梯公寓",14.0,29.3,0.1017,-0.0877,0.0131],[4044,2,-13.22,-0.2343,62.2,12.9,-0.633,305881,2769180,0,"通化街９８巷","無電梯公寓",39.0,29.8,-0.1475,-0.1434,-0.1511],[4045,2,-12.47,-0.2574,60.2,14.1,-0.647,305865,2769107,0,"通化街１４０巷","無電梯公寓",32.0,29.1,-0.16,-0.1479,-0.1545],[4046,2,-13.04,-0.4161,52.3,12.8,-0.631,305892,2769189,0,"通化街１４０巷","無電梯公寓",36.0,27.1,-0.3292,-0.3335,-0.1508],[4047,1,-4.42,0.0268,91.2,18.3,-0.147,305698,2769307,0,"敦化南路二段６３巷","華廈(10層以下)",41.0,38.5,0.0346,-0.0326,-0.0351],[4048,2,-1.68,-0.32,62.5,12.6,-0.634,305905,2769207,0,"臨江街１１８巷","透天厝",38.0,42.4,-0.2214,-0.1707,-0.1515],[4049,2,-2.04,-0.0157,80.6,24.1,-0.239,305638,2769109,1,"樂利路５巷","無電梯公寓",38.0,32.6,-0.0045,-0.0514,-0.0571],[4050,1,-6.28,0.0559,93.6,16.5,-0.002,305768,2769224,0,"安和路二段７１巷","華廈(10層以下)",40.0,45.9,0.0527,0.0365,-0.0005],[4051,2,-9.19,-0.1525,84.5,12.8,-0.632,305892,2769189,0,"通化街","華廈(10層以下)",15.0,21.7,-0.0034,-0.0111,-0.1508],[4052,2,-2.66,-0.0301,78.4,22.9,-0.279,305640,2769034,0,"樂利路１１巷","無電梯公寓",11.0,26.5,0.008,0.0247,-0.0666],[4053,1,-6.12,0.013,90.7,16.3,0.036,305777,2769234,0,"安和路二段７１巷","華廈(10層以下)",38.0,44.1,-0.0015,-0.0062,0.0085],[4054,2,-11.01,-0.3288,57.0,14.8,-0.623,305845,2769087,0,"通化街１４０巷","無電梯公寓",27.0,39.8,-0.2224,-0.1243,-0.1489],[4055,2,-12.57,-0.3271,60.2,12.9,-0.632,305882,2769182,0,"通化街９８巷","無電梯公寓",39.0,31.5,-0.2321,-0.2193,-0.151],[4056,1,-1.56,0.132,107.1,18.6,-0.019,305686,2769399,0,"安和路二段３２巷","華廈(10層以下)",33.0,42.9,0.1138,0.0915,-0.0045],[4057,2,-2.99,0.0302,83.9,22.9,-0.28,305640,2769032,0,"樂利路１１巷","無電梯公寓",11.0,27.0,0.0639,0.0689,-0.0669],[4058,2,-6.95,0.1149,92.0,19.6,-0.355,305690,2769107,1,"樂利路５巷","無電梯公寓",35.0,32.6,0.1556,0.1085,-0.0847],[4059,2,-10.41,-0.0465,98.1,14.7,-0.658,305868,2769047,0,"通化街","華廈(10層以下)",46.0,28.0,0.0875,0.0261,-0.1573],[4060,1,1.85,0.0451,107.2,24.1,0.014,305623,2769288,0,"敦化南路二段６３巷","華廈(10層以下)",38.0,33.9,0.0161,0.0245,0.0033],[4061,2,-8.47,-0.0254,92.5,16.0,-0.437,305742,2769074,0,"樂利路５巷","華廈(10層以下)",36.0,44.0,0.0689,0.0881,-0.1044],[4062,1,3.12,-0.009,106.7,25.7,0.017,305593,2769307,0,"敦化南路二段６３巷","華廈(10層以下)",43.0,18.3,-0.0449,-0.0205,0.0042],[4063,2,-11.34,-0.2649,69.9,14.6,-0.648,305858,2769087,0,"通化街１４０巷","無電梯公寓",27.0,19.9,-0.1619,-0.123,-0.1547],[4064,2,-11.21,-0.2648,69.9,14.8,-0.622,305844,2769087,0,"通化街１４０巷","無電梯公寓",27.0,19.9,-0.1672,-0.1231,-0.1485],[4065,1,-0.55,-0.0934,96.0,24.1,0.014,305621,2769289,0,"敦化南路二段６３巷","華廈(10層以下)",38.0,45.6,-0.1012,-0.0255,0.0033],[4066,1,1.18,0.0408,106.8,22.0,-0.063,305643,2769385,0,"敦化南路二段６３巷","華廈(10層以下)",39.0,36.7,0.0222,0.0119,-0.015],[4067,2,-11.23,-0.3991,66.5,15.4,-0.488,305776,2769115,0,"通安街１１８巷","華廈(10層以下)",44.0,63.1,-0.2825,-0.2333,-0.1165],[4068,1,2.01,0.2848,115.4,26.2,0.018,305586,2769224,0,"敦化南路二段８１巷","無電梯公寓",14.0,29.0,0.2382,0.1779,0.0043],[4069,2,-7.15,0.0629,105.1,13.4,-0.447,305861,2769241,0,"臨江街１１８巷","無電梯公寓",34.0,12.3,0.1351,0.1656,-0.1067],[4070,1,0.45,0.028,97.5,22.8,0.016,305642,2769271,0,"敦化南路二段６３巷","華廈(10層以下)",39.0,51.3,0.0054,-0.0068,0.0039],[4071,1,3.0,0.0911,117.2,25.1,-0.015,305603,2769312,0,"敦化南路二段６３巷","華廈(10層以下)",38.0,24.1,0.0647,0.0778,-0.0035],[4072,2,-1.42,-0.0628,79.0,25.0,-0.195,305624,2769100,0,"樂利路５巷","無電梯公寓",38.0,40.5,-0.0682,-0.1013,-0.0465],[4073,2,-12.27,-0.1243,80.0,13.3,-0.647,305872,2769141,0,"通化街１２０巷","無電梯公寓",33.0,24.2,-0.0278,-0.034,-0.1546],[4074,2,-12.31,-0.1243,80.0,13.2,-0.65,305875,2769140,0,"通化街１２０巷","無電梯公寓",33.0,24.2,-0.0271,-0.033,-0.1554],[4075,2,-11.99,0.155,110.1,12.5,-0.65,305903,2769170,0,"通化街","無電梯公寓",15.0,12.3,0.2587,0.1974,-0.1553],[4076,2,-6.32,-0.0497,101.5,12.5,-0.648,305930,2769186,0,"通化街３８巷","華廈(10層以下)",35.0,27.3,0.11,0.1686,-0.1547],[4077,2,-10.31,-0.1333,90.6,12.8,-0.631,305892,2769189,0,"通化街","華廈(10層以下)",36.0,28.5,-0.0053,0.0044,-0.1507],[4078,1,-6.04,-0.0395,105.5,18.3,-0.15,305699,2769309,0,"敦化南路二段６３巷","華廈(10層以下)",41.0,38.5,-0.0146,0.0038,-0.0358],[4079,2,-11.56,-0.2507,67.8,15.3,-0.577,305822,2769068,0,"通化街１４０巷","無電梯公寓",43.0,28.0,-0.1691,-0.2451,-0.1378],[4080,1,0.85,0.0861,109.0,24.1,-0.005,305627,2769215,0,"敦化南路二段８１巷","華廈(10層以下)",34.0,34.9,0.0748,0.0578,-0.0011],[4081,2,-12.26,-0.0552,85.3,12.8,-0.631,305892,2769189,0,"通化街１４０巷","無電梯公寓",36.0,27.1,0.0337,0.0372,-0.1506],[4082,2,-12.07,-0.1415,79.1,13.3,-0.647,305872,2769141,1,"通化街１２０巷","無電梯公寓",33.0,25.3,-0.0318,-0.0515,-0.1546],[4083,2,-12.1,-0.3188,66.7,12.8,-0.628,305890,2769188,0,"通化街３９巷","無電梯公寓",39.0,27.3,-0.2224,-0.2138,-0.15],[4084,2,-3.65,0.0522,103.3,14.4,-0.442,305821,2769188,1,"通安街","透天厝",43.0,40.5,0.0875,0.0163,-0.1056],[4085,2,-4.66,0.0949,114.5,14.4,-0.674,305883,2769090,0,"通化街","透天厝",42.0,24.5,0.1806,0.0667,-0.1611],[4086,2,-7.98,-0.0758,94.6,16.4,-0.451,305753,2769022,1,"樂利路１１巷","華廈(10層以下)",36.0,32.6,0.0259,0.0035,-0.1078],[4087,2,-11.31,-0.1331,75.3,12.9,-0.642,305875,2769159,0,"通化街１２０巷","無電梯公寓",15.0,33.7,-0.0107,0.0108,-0.1533],[4088,2,-7.43,0.0478,96.5,17.0,-0.393,305711,2769023,0,"樂利路１１巷","華廈(10層以下)",38.0,54.8,0.1454,0.1311,-0.0939],[4089,2,-6.62,0.046,92.0,19.6,-0.353,305689,2769107,1,"樂利路５巷","無電梯公寓",35.0,32.6,0.0935,0.009,-0.0843],[4090,2,-4.64,0.1163,105.5,21.0,-0.322,305665,2769090,0,"樂利路５巷","無電梯公寓",19.0,15.0,0.1588,0.1255,-0.077],[4091,2,-5.03,-0.1686,72.4,19.9,-0.35,305679,2769073,0,"樂利路５巷","無電梯公寓",2.0,29.7,-0.1013,-0.0522,-0.0836],[4092,2,-7.34,-0.2065,77.0,12.8,-0.574,305891,2769234,0,"臨江街１１８巷","無電梯公寓",34.0,24.5,-0.0896,-0.0406,-0.137],[4093,2,-9.48,-0.1349,79.4,17.0,-0.413,305722,2769076,0,"樂利路５巷","無電梯公寓",38.0,26.3,-0.0808,-0.1711,-0.0987],[4094,2,-9.71,0.1771,109.8,14.4,-0.613,305840,2769119,0,"通化街１４０巷","無電梯公寓",35.0,24.3,0.2851,0.2182,-0.1465],[4095,2,-7.22,0.2824,116.1,18.9,-0.366,305699,2769116,0,"樂利路５巷","無電梯公寓",35.0,33.6,0.3337,0.2493,-0.0874],[4096,1,2.15,-0.2524,73.0,21.0,0.006,306209,2769844,1,"光復南路４２０巷","華廈(10層以下)",34.0,40.3,-0.2365,-0.0887,0.0014],[4097,2,-8.09,-0.1971,69.9,16.6,-0.195,306199,2769730,0,"延吉街２５３巷","無電梯公寓",34.0,27.9,-0.2118,-0.2131,-0.0465],[4098,2,-5.78,-0.2908,72.5,16.2,-0.21,306202,2769671,0,"延吉街","華廈(10層以下)",33.0,48.0,-0.2517,-0.1607,-0.0501],[4099,1,-4.49,-0.0339,81.1,19.7,-0.083,303028,2768590,0,"浦城街４巷","無電梯公寓",42.0,18.9,-0.0952,-0.1228,-0.0198],[4100,1,-2.9,-0.0239,71.9,21.0,0.125,303142,2768536,0,"浦城街６巷","無電梯公寓",1.0,35.5,-0.0904,0.0052,0.03],[4101,1,-5.09,-0.0398,92.7,17.2,-0.05,302975,2768551,0,"羅斯福路二段１１７巷","華廈(10層以下)",49.0,21.6,-0.0747,-0.1682,-0.0119],[4102,1,-4.3,0.0345,82.2,18.3,-0.096,302963,2768617,0,"羅斯福路二段１０１巷","無電梯公寓",38.0,33.2,-0.0245,-0.0685,-0.0229],[4103,2,0.74,-0.2055,101.6,17.7,-0.335,302900,2768662,0,"羅斯福路二段","住宅大樓(11層+)",43.0,15.3,-0.1778,0.0122,-0.0801],[4104,1,-5.27,0.0223,83.2,19.1,0.037,303077,2768526,0,"浦城街１６巷","無電梯公寓",42.0,37.3,-0.0415,-0.0331,0.0089],[4105,1,-3.66,0.1187,96.7,20.5,0.04,303088,2768541,0,"浦城街６巷","無電梯公寓",36.0,24.1,0.0531,0.0667,0.0095],[4106,2,-5.53,0.4302,142.4,17.0,-0.258,303274,2768331,0,"師大路１０２巷","無電梯公寓",32.0,9.5,0.4379,0.2811,-0.0616],[4107,1,-4.19,-0.0751,77.8,19.8,0.023,303077,2768537,0,"浦城街６巷","無電梯公寓",37.0,30.6,-0.1378,-0.1171,0.0056],[4108,0,-4.55,-0.1029,72.5,17.7,0.282,303203,2768462,0,"師大路８０巷","無電梯公寓",2.0,32.4,-0.1969,-0.1437,0.0674],[4109,0,-2.85,-0.0054,81.1,20.2,0.168,303161,2768521,0,"浦城街","無電梯公寓",8.0,28.4,-0.0778,0.0079,0.0402],[4110,1,-1.44,-0.291,61.3,22.1,0.034,303111,2768572,0,"浦城街４巷","無電梯公寓",28.0,34.1,-0.3496,-0.2982,0.008],[4111,1,-2.32,0.066,90.8,21.0,0.125,303142,2768536,0,"浦城街６巷","無電梯公寓",1.0,19.8,-0.0008,0.0768,0.0298],[4112,2,8.29,0.1299,113.8,17.6,-0.34,303265,2768282,1,"師大路１２６巷","透天厝",2.0,27.0,0.1788,-0.0499,-0.0811],[4113,1,-7.23,-0.133,72.1,17.3,0.122,303131,2768466,0,"浦城街２２巷","無電梯公寓",43.0,38.9,-0.2224,-0.2131,0.0291],[4114,1,-6.54,0.1253,97.4,18.1,0.05,303074,2768505,0,"浦城街１６巷","無電梯公寓",36.0,26.4,0.0531,0.0607,0.012],[4115,0,-3.11,0.1271,98.3,20.3,0.156,303152,2768524,0,"浦城街","無電梯公寓",8.0,29.1,0.0491,0.1229,0.0374],[4116,1,-0.05,0.0511,89.2,21.8,-0.073,303061,2768594,0,"浦城街４巷","無電梯公寓",1.0,34.5,0.0257,0.0695,-0.0174],[4117,1,-4.95,0.1004,125.9,20.7,0.079,303113,2768535,1,"浦城街６巷","華廈(10層以下)",46.0,28.9,0.0645,0.0093,0.0188],[4118,1,-4.56,-0.0049,86.3,19.4,-0.018,303057,2768539,0,"浦城街６巷","無電梯公寓",37.0,37.6,-0.0649,-0.0558,-0.0043],[4119,1,-1.62,-0.0235,92.1,16.8,-0.028,302993,2768525,0,"羅斯福路三段","無電梯公寓",15.0,20.8,-0.0434,0.03,-0.0066],[4120,1,-0.96,0.1704,137.4,18.8,-0.111,302955,2768647,0,"羅斯福路二段８１巷","華廈(10層以下)",45.0,9.3,0.1549,0.0081,-0.0265],[4121,1,-0.4,-0.0918,85.0,19.2,-0.128,302960,2768667,0,"羅斯福路二段８１巷","無電梯公寓",2.0,20.7,-0.1115,0.176,-0.0306],[4122,0,-3.49,-0.0426,87.5,20.9,0.139,303152,2768534,0,"浦城街６巷","無電梯公寓",36.0,28.0,-0.1278,-0.1227,0.0333],[4123,1,-4.71,-0.0008,92.5,17.5,-0.044,303027,2768526,0,"羅斯福路三段１７巷","無電梯公寓",6.0,18.4,-0.0284,0.0155,-0.0106],[4124,2,-4.71,-0.0445,83.7,16.8,-0.198,303270,2768351,0,"師大路１０２巷","無電梯公寓",11.0,34.4,-0.0272,-0.0738,-0.0474],[4125,2,-0.36,-0.0965,90.0,18.0,-0.399,303296,2768263,0,"師大路１３５巷","無電梯公寓",58.0,22.6,-0.0436,0.0586,-0.0953],[4126,1,6.78,-0.1932,76.7,29.2,0.039,304647,2770239,0,"忠孝東路三段２４８巷","華廈(10層以下)",43.0,26.1,-0.2466,-0.1393,0.0094],[4127,0,6.37,0.23,129.7,25.5,0.626,304803,2769828,0,"信義路三段１４７巷","華廈(10層以下)",52.0,11.3,0.0711,0.079,0.1495],[4128,1,16.63,0.2315,118.8,38.4,0.007,304407,2769961,1,"仁愛路三段１１８巷","華廈(10層以下)",11.0,26.9,0.2284,0.1044,0.0017],[4129,0,5.16,-0.2892,86.3,25.5,0.626,304803,2769828,1,"信義路三段１４７巷","華廈(10層以下)",52.0,20.0,-0.4216,-0.3187,0.1495],[4130,0,7.02,0.0168,94.4,28.8,0.217,304701,2770184,0,"仁愛路三段１２３巷","華廈(10層以下)",36.0,42.4,-0.0572,-0.043,0.0518],[4131,1,16.44,0.22,118.3,39.7,0.027,304455,2769990,0,"仁愛路三段１１８巷","華廈(10層以下)",38.0,33.5,0.1899,0.1618,0.0065],[4132,0,6.8,0.1304,105.0,29.2,0.61,304765,2769873,0,"復興南路一段３４０巷","華廈(10層以下)",38.0,44.5,-0.0261,-0.0685,0.1458],[4133,0,5.15,0.1396,107.6,26.7,0.231,304742,2770179,0,"仁愛路三段１２３巷","華廈(10層以下)",36.0,41.8,0.0592,0.0839,0.0553],[4134,0,-0.78,-0.0218,103.4,22.3,0.15,304787,2770245,0,"仁愛路三段１４３巷","華廈(10層以下)",44.0,46.4,-0.0794,-0.0104,0.0359],[4135,0,3.09,0.1633,118.6,23.2,0.19,304781,2770222,1,"仁愛路三段１２３巷","華廈(10層以下)",22.0,36.2,0.093,0.1107,0.0454],[4136,0,5.55,0.1124,110.7,26.8,0.215,304735,2770203,0,"仁愛路三段１２３巷","華廈(10層以下)",36.0,41.5,0.0315,0.0575,0.0515],[4137,1,9.21,0.0222,100.6,30.0,0.07,304643,2770227,1,"仁愛路三段１２３巷","華廈(10層以下)",27.0,43.5,-0.0059,-0.0758,0.0166],[4138,0,2.32,0.277,145.0,24.7,0.58,304832,2769870,0,"復興南路一段","住宅大樓(11層+)",55.0,55.8,0.1374,0.0925,0.1386],[4139,0,4.75,0.1366,117.2,24.7,0.193,304754,2770222,0,"仁愛路三段１２３巷","華廈(10層以下)",22.0,36.2,0.0759,0.0327,0.0462],[4140,1,10.4,-0.0533,99.2,32.1,-0.043,304418,2769824,0,"建國南路一段２９１巷","華廈(10層以下)",41.0,31.8,-0.0668,-0.079,-0.0102],[4141,0,4.47,0.28,155.0,24.7,0.581,304830,2769871,0,"復興南路一段","住宅大樓(11層+)",55.0,23.0,0.113,0.0422,0.1387],[4142,0,5.39,0.149,101.4,25.6,0.624,304803,2769831,0,"信義路三段１４７巷","無電梯公寓",55.0,31.6,-0.0392,-0.0841,0.149],[4143,2,3.29,-0.0752,73.7,29.1,-0.49,304077,2770744,0,"八德路二段１０巷","無電梯公寓",43.0,28.5,-0.0249,-0.0112,-0.117],[4144,2,3.29,-0.198,69.4,27.8,-0.612,304032,2770762,0,"八德路二段１０巷","無電梯公寓",43.0,31.7,-0.1156,-0.0734,-0.1462],[4145,1,-11.15,-0.0976,79.9,11.1,-0.026,305820,2770721,0,"忠孝東路四段２２３巷","華廈(10層以下)",41.0,39.4,-0.125,-0.1016,-0.0061],[4146,1,-10.24,-0.0427,69.8,11.9,-0.049,305853,2770622,0,"延吉街７０巷","無電梯公寓",2.0,41.6,-0.0747,-0.1437,-0.0116],[4147,1,-3.77,-0.1486,74.9,19.1,0.118,306221,2770842,0,"光復南路７２巷","華廈(10層以下)",40.0,42.3,-0.2087,-0.1503,0.0281],[4148,1,-4.97,-0.0367,83.5,16.0,0.003,306021,2770368,0,"光復南路２６０巷","華廈(10層以下)",35.0,44.1,-0.0668,-0.0443,0.0006],[4149,1,-10.62,-0.0542,81.0,12.2,-0.118,305882,2770721,0,"延吉街６２巷","華廈(10層以下)",41.0,46.5,-0.056,-0.0131,-0.0283],[4150,1,-5.0,-0.0007,77.2,18.1,0.115,306207,2770792,0,"光復南路９６巷","無電梯公寓",6.0,27.7,-0.0758,-0.0712,0.0274],[4151,1,-11.37,-0.0736,82.5,10.2,0.049,305751,2770742,0,"忠孝東路四段２２３巷","華廈(10層以下)",41.0,39.4,-0.1267,-0.1136,0.0118],[4152,0,-5.2,0.0705,92.6,12.7,0.158,305922,2770403,0,"忠孝東路四段２４８巷","華廈(10層以下)",38.0,49.4,0.0347,0.1049,0.0378],[4153,1,-10.61,-0.0185,83.9,11.3,-0.026,305817,2770686,0,"延吉街６２巷","華廈(10層以下)",42.0,47.2,-0.0448,-0.0267,-0.0063],[4154,1,-10.24,-0.0256,71.0,11.9,-0.052,305853,2770623,0,"延吉街７０巷","無電梯公寓",2.0,41.6,-0.0569,-0.1256,-0.0124],[4155,1,-10.69,0.0347,78.8,12.0,-0.096,305863,2770658,0,"延吉街７０巷","無電梯公寓",2.0,30.4,0.0127,-0.0508,-0.023],[4156,1,-5.13,0.0375,96.7,17.8,0.099,306179,2770821,0,"光復南路７２巷","華廈(10層以下)",37.0,22.9,-0.0168,-0.0241,0.0237],[4157,0,-5.24,0.1221,113.2,12.9,0.15,305949,2770404,1,"延吉街","華廈(10層以下)",41.0,17.1,0.0752,0.1462,0.0359],[4158,1,-11.15,-0.0803,81.3,11.1,-0.023,305819,2770721,1,"忠孝東路四段２２３巷","華廈(10層以下)",41.0,39.4,-0.1083,-0.0853,-0.0055],[4159,1,-7.95,0.1344,90.7,11.4,0.041,305819,2770608,1,"忠孝東路四段２２３巷","華廈(10層以下)",2.0,56.8,0.1196,0.0357,0.0098],[4160,1,-2.72,0.0329,88.2,16.2,0.04,305772,2770325,0,"忠孝東路四段２１６巷","華廈(10層以下)",6.0,42.9,0.003,-0.0995,0.0095],[4161,1,-5.16,0.0232,95.2,17.8,0.099,306179,2770819,1,"光復南路７２巷","華廈(10層以下)",37.0,22.9,-0.0301,-0.0399,0.0236],[4162,1,-4.9,0.0662,99.3,18.1,0.105,306188,2770827,0,"光復南路７２巷","華廈(10層以下)",37.0,22.9,0.0112,0.002,0.025],[4163,0,-5.37,0.159,113.9,12.8,0.143,305953,2770412,0,"延吉街","華廈(10層以下)",41.0,23.0,0.1186,0.1853,0.0342],[4164,1,-9.08,-0.033,88.7,11.3,-0.027,305817,2770676,0,"忠孝東路四段２２３巷","華廈(10層以下)",36.0,46.1,-0.0485,-0.0139,-0.0064],[4165,1,-12.61,-0.077,86.1,10.2,0.049,305753,2770744,0,"忠孝東路四段２２３巷","華廈(10層以下)",41.0,61.5,-0.0952,-0.0717,0.0118],[4166,1,-9.84,0.1314,94.8,12.1,-0.132,305880,2770666,0,"延吉街７０巷","無電梯公寓",2.0,24.7,0.1276,0.0737,-0.0314],[4167,1,-8.64,-0.0209,93.8,12.5,-0.144,305966,2770711,0,"延吉街１３１巷","華廈(10層以下)",17.0,29.0,0.0133,-0.0142,-0.0344],[4168,0,-1.76,-0.031,88.4,17.9,0.154,305894,2770292,0,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,41.9,-0.0781,-0.0736,0.0369],[4169,1,-8.36,0.0371,96.5,10.5,0.077,305785,2770628,0,"忠孝東路四段２２３巷","華廈(10層以下)",16.0,39.4,0.0083,0.0043,0.0183],[4170,1,-9.42,-0.0029,82.7,12.6,-0.109,306019,2770618,0,"延吉街１３１巷","無電梯公寓",9.0,27.4,-0.0092,-0.1466,-0.026],[4171,1,0.63,-0.0229,90.9,19.9,0.072,305834,2770222,0,"仁愛路四段３４５巷","華廈(10層以下)",5.0,38.5,-0.0571,-0.1281,0.0172],[4172,1,0.72,0.0316,95.8,20.1,0.091,305837,2770216,0,"仁愛路四段３４５巷","華廈(10層以下)",5.0,38.5,-0.0063,-0.0842,0.0218],[4173,1,-10.32,-0.1128,75.7,12.2,-0.151,305893,2770671,0,"延吉街","無電梯公寓",2.0,22.2,-0.1171,-0.1793,-0.0361],[4174,1,-9.62,-0.1317,80.7,10.4,0.04,305779,2770670,0,"忠孝東路四段２２３巷","華廈(10層以下)",29.0,45.9,-0.1638,-0.1466,0.0096],[4175,1,-0.17,0.1425,118.7,15.1,-0.051,306081,2770530,0,"光復南路２００巷","華廈(10層以下)",11.0,21.5,0.1783,0.1279,-0.0123],[4176,1,0.74,-0.1683,80.1,15.6,-0.064,306098,2770532,0,"光復南路２００巷","華廈(10層以下)",11.0,41.1,-0.1245,-0.1104,-0.0153],[4177,1,-9.13,-0.2384,73.5,12.4,-0.116,305980,2770597,0,"延吉街１３７巷","華廈(10層以下)",36.0,40.8,-0.2264,-0.1805,-0.0277],[4178,1,-2.66,-0.1024,80.0,16.4,0.035,305836,2770319,0,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,52.3,-0.1268,-0.1567,0.0084],[4179,0,-2.96,0.0592,100.1,11.7,0.136,305817,2770546,0,"忠孝東路四段２２３巷","華廈(10層以下)",10.0,43.8,0.0456,0.0309,0.0325],[4180,1,-10.26,0.1376,101.8,12.6,-0.122,306017,2770637,0,"延吉街１３１巷","無電梯公寓",15.0,17.7,0.1206,-0.0136,-0.0291],[4181,0,-7.96,-0.0868,87.1,13.4,0.151,305908,2770382,0,"忠孝東路四段２４８巷","華廈(10層以下)",38.0,37.2,-0.1514,-0.1062,0.0362],[4182,1,-9.33,0.1298,112.6,12.3,-0.085,305952,2770560,0,"延吉街","華廈(10層以下)",37.0,30.6,0.126,0.1582,-0.0203],[4183,1,0.66,0.0577,98.7,19.9,0.066,305833,2770223,0,"仁愛路四段３４５巷","華廈(10層以下)",5.0,38.5,0.024,-0.0429,0.0158],[4184,1,-9.28,0.0521,102.4,12.7,-0.146,305999,2770701,0,"延吉街１３１巷","華廈(10層以下)",38.0,34.4,0.0645,0.1123,-0.0349],[4185,1,-7.65,0.1231,94.6,14.1,-0.061,306055,2770559,1,"延吉街１３７巷","無電梯公寓",9.0,28.7,0.0995,-0.0329,-0.0145],[4186,1,-5.96,0.0106,89.5,12.4,-0.155,305913,2770602,0,"延吉街","無電梯公寓",2.0,29.1,0.0406,0.0217,-0.0371],[4187,0,-2.88,0.0148,100.9,11.7,0.136,305816,2770544,0,"忠孝東路四段２２３巷","華廈(10層以下)",10.0,44.3,-0.0025,0.0032,0.0325],[4188,1,-10.31,-0.0008,87.0,12.3,-0.14,305891,2770692,1,"延吉街","無電梯公寓",2.0,27.4,-0.0072,-0.0405,-0.0335],[4189,1,-8.79,-0.0922,88.7,12.4,-0.162,305928,2770646,0,"延吉街","華廈(10層以下)",16.0,40.2,-0.0591,-0.0535,-0.0388],[4190,1,-2.69,-0.0433,90.1,12.1,0.129,305839,2770546,0,"忠孝東路四段２２３巷","華廈(10層以下)",10.0,56.2,-0.0533,-0.0601,0.0309],[4191,1,-8.83,0.0641,95.8,13.3,-0.076,306038,2770576,0,"光復南路１８０巷","無電梯公寓",13.0,28.1,0.036,-0.0595,-0.0181],[4192,1,-9.64,0.5769,150.2,12.6,-0.109,306019,2770618,0,"延吉街１３１巷","無電梯公寓",9.0,37.3,0.5667,0.4689,-0.0261],[4193,1,-3.71,0.0518,96.9,13.7,0.065,305766,2770371,0,"敦化南路一段２３３巷","華廈(10層以下)",2.0,56.0,0.0217,-0.0961,0.0156],[4194,1,-9.44,-0.0787,84.6,14.7,0.049,306113,2770791,0,"光復南路７２巷","無電梯公寓",40.0,26.6,-0.1591,-0.1344,0.0118],[4195,1,-10.17,0.1046,98.1,12.1,-0.13,305879,2770665,0,"延吉街７０巷","無電梯公寓",2.0,24.7,0.0936,0.0548,-0.031],[4196,1,-0.94,-0.0331,95.9,14.2,0.069,306017,2770416,0,"光復南路２４０巷","華廈(10層以下)",12.0,44.1,-0.0293,-0.0246,0.0166],[4197,1,-0.74,0.0099,99.0,14.4,0.062,306024,2770417,0,"光復南路２４０巷","華廈(10層以下)",12.0,46.7,0.0161,0.0233,0.0148],[4198,1,-10.02,0.1072,98.8,12.0,-0.11,305869,2770649,0,"延吉街７０巷","無電梯公寓",2.0,24.4,0.0892,0.0515,-0.0262],[4199,1,-3.03,-0.1715,83.1,19.1,0.118,306221,2770839,0,"光復南路７２巷","華廈(10層以下)",40.0,42.1,-0.2287,-0.1361,0.0281],[4200,1,-3.21,-0.1577,95.0,13.8,0.11,305960,2770385,0,"延吉街","華廈(10層以下)",38.0,21.9,-0.1904,-0.0675,0.0262],[4201,1,-10.03,-0.2656,73.4,12.4,-0.154,305910,2770698,0,"延吉街","華廈(10層以下)",40.0,48.0,-0.2504,-0.1762,-0.0367],[4202,1,1.88,-0.1211,82.0,20.8,-0.043,305783,2770233,0,"忠孝東路四段２１６巷","華廈(10層以下)",17.0,55.8,-0.1385,-0.0701,-0.0104],[4203,0,-4.75,-0.0067,113.6,12.7,0.157,305954,2770431,1,"延吉街","華廈(10層以下)",40.0,14.9,-0.0497,0.0435,0.0375],[4204,1,-10.65,-0.08,81.4,12.4,-0.152,305957,2770664,1,"延吉街１３１巷","無電梯公寓",17.0,30.7,-0.0931,-0.1187,-0.0363],[4205,1,-10.51,-0.0808,81.4,12.5,-0.153,305967,2770660,0,"延吉街１３１巷","無電梯公寓",17.0,30.7,-0.0933,-0.1246,-0.0366],[4206,1,-9.03,-0.0222,95.7,12.5,-0.139,305982,2770629,0,"延吉街１３１巷","華廈(10層以下)",34.0,43.9,-0.0063,0.0605,-0.0332],[4207,1,1.77,-0.0362,91.8,20.8,-0.042,305783,2770232,1,"忠孝東路四段２１６巷","華廈(10層以下)",17.0,49.0,-0.0549,0.0001,-0.01],[4208,1,-9.87,0.0743,95.5,12.2,-0.119,305888,2770616,0,"延吉街７０巷","無電梯公寓",2.0,24.9,0.0591,0.0164,-0.0285],[4209,1,-8.59,-0.0135,81.2,13.2,-0.066,306054,2770600,0,"光復南路１８０巷","無電梯公寓",10.0,44.9,-0.0344,-0.1,-0.0157],[4210,1,-11.71,-0.1311,85.4,10.3,0.04,305779,2770670,1,"忠孝東路四段２２３巷","華廈(10層以下)",29.0,65.4,-0.1482,-0.0912,0.0096],[4211,1,-8.04,-0.0179,86.3,14.8,0.126,305907,2770352,0,"忠孝東路四段２１６巷","無電梯公寓",37.0,39.4,-0.1084,-0.0589,0.0301],[4212,1,-7.38,0.6435,193.5,11.4,0.106,305827,2770401,0,"忠孝東路四段２１６巷","華廈(10層以下)",13.0,35.9,0.6101,0.5689,0.0252],[4213,1,0.84,-0.0562,96.2,15.4,-0.057,306091,2770531,0,"光復南路２００巷","華廈(10層以下)",11.0,41.1,-0.0085,0.0023,-0.0136],[4214,1,-0.24,-0.1105,90.2,18.0,0.003,305759,2770295,0,"忠孝東路四段２１６巷","華廈(10層以下)",16.0,40.5,-0.1311,-0.0862,0.0006],[4215,1,-8.54,-0.1039,82.0,14.3,0.019,306086,2770809,0,"光復南路７２巷","無電梯公寓",11.0,22.8,-0.1459,-0.1156,0.0046],[4216,1,-9.77,-0.0307,84.8,11.7,-0.053,305837,2770671,0,"延吉街６２巷","無電梯公寓",6.0,32.3,-0.0542,0.0054,-0.0126],[4217,1,-4.53,-0.031,95.1,15.5,0.017,306003,2770369,0,"光復南路２６０巷","華廈(10層以下)",35.0,48.1,-0.0507,0.0104,0.004],[4218,1,-8.55,-0.1253,91.9,12.5,-0.148,305943,2770694,0,"延吉街１３１巷","華廈(10層以下)",17.0,29.4,-0.0925,-0.0524,-0.0353],[4219,1,-7.37,-0.0107,80.0,12.6,-0.11,306017,2770619,1,"延吉街１３１巷","無電梯公寓",9.0,52.6,-0.0021,-0.0798,-0.0264],[4220,0,-2.92,0.0165,110.8,11.7,0.134,305818,2770544,0,"忠孝東路四段２２３巷","華廈(10層以下)",10.0,25.7,0.0073,0.1222,0.0321],[4221,1,-3.2,0.0163,93.1,20.5,0.087,304564,2769005,0,"瑞安街","華廈(10層以下)",16.0,23.4,-0.0112,0.0565,0.0207],[4222,1,0.96,0.0588,77.2,26.9,0.113,304468,2768972,0,"瑞安街２２２巷","無電梯公寓",6.0,36.0,0.0047,-0.0034,0.027],[4223,0,-4.71,0.0441,84.2,22.4,0.159,304526,2769014,0,"瑞安街２０８巷","無電梯公寓",38.0,21.6,-0.051,-0.0495,0.0381],[4224,0,-2.06,0.1238,81.9,23.2,0.198,304519,2769034,0,"瑞安街２０８巷","無電梯公寓",1.0,37.2,0.0485,-0.0212,0.0472],[4225,1,12.68,0.0426,79.6,39.1,-0.002,304377,2769015,0,"瑞安街２２２巷","無電梯公寓",1.0,23.0,0.0119,-0.067,-0.0004],[4226,0,-4.13,-0.1272,68.6,21.2,0.143,304585,2769080,0,"瑞安街１８０巷","無電梯公寓",37.0,44.0,-0.2053,-0.1889,0.0341],[4227,1,14.84,0.0543,80.2,39.1,0.071,304364,2768950,0,"瑞安街２５６巷","華廈(10層以下)",35.0,79.8,0.0497,-0.0995,0.0171],[4228,1,-2.36,-0.0402,88.5,21.1,0.117,304541,2768994,0,"瑞安街２０８巷","華廈(10層以下)",34.0,39.5,-0.0703,-0.0569,0.0278],[4229,1,12.86,0.0954,97.4,36.2,0.118,304375,2768905,0,"瑞安街２５６巷","華廈(10層以下)",14.0,42.0,0.0801,0.0837,0.0283],[4230,1,13.64,0.4714,128.2,39.1,-0.003,304377,2769016,0,"瑞安街２２２巷","無電梯公寓",1.0,25.3,0.4552,0.3796,-0.0008],[4231,1,-0.08,-0.2281,61.0,23.7,0.045,304497,2768899,0,"瑞安街","無電梯公寓",2.0,40.2,-0.2563,-0.2622,0.0107],[4232,1,14.68,-0.0653,73.2,40.3,0.02,304364,2768988,0,"瑞安街２４４巷","無電梯公寓",2.0,34.1,-0.0931,-0.1589,0.0048],[4233,1,-2.67,-0.0544,93.2,20.2,0.101,304561,2768995,0,"瑞安街","華廈(10層以下)",16.0,24.1,-0.0806,0.0024,0.0242],[4234,0,-1.35,0.0349,80.6,23.2,0.199,304518,2769034,0,"瑞安街２０８巷","無電梯公寓",1.0,37.2,-0.0347,-0.0969,0.0475],[4235,1,-4.43,0.024,80.7,21.2,0.129,304585,2769079,0,"瑞安街１８０巷","無電梯公寓",37.0,44.0,-0.0565,-0.0491,0.0309],[4236,0,5.43,0.0652,88.6,31.4,0.156,304429,2769000,0,"瑞安街２２２巷","無電梯公寓",16.0,26.9,-0.0075,-0.0295,0.0373],[4237,1,-2.52,0.0552,109.0,20.5,0.087,304563,2769005,0,"瑞安街","華廈(10層以下)",16.0,24.1,0.0327,0.0831,0.0208],[4238,1,12.42,0.0343,84.7,38.1,-0.024,304386,2769044,0,"瑞安街２２２巷","無電梯公寓",1.0,37.2,0.016,-0.1741,-0.0058],[4239,1,-1.08,-0.0547,101.9,20.5,0.122,304562,2768894,0,"和平東路二段１７５巷","華廈(10層以下)",1.0,12.0,-0.0831,-0.0031,0.0292],[4240,0,2.09,0.0824,102.8,26.8,0.194,304502,2769112,0,"信義路三段１３４巷","華廈(10層以下)",40.0,45.8,0.023,0.0414,0.0463],[4241,1,14.1,-0.0798,81.3,36.9,-0.004,304393,2769040,0,"瑞安街２２２巷","無電梯公寓",1.0,43.4,-0.0353,-0.1964,-0.0011],[4242,0,-3.83,0.1302,97.7,22.4,0.161,304525,2769015,0,"瑞安街２０８巷","無電梯公寓",38.0,35.7,0.0427,-0.0094,0.0385],[4243,1,7.89,0.936,202.6,33.3,0.058,304423,2769061,0,"建國南路二段１５１巷","無電梯公寓",1.0,42.0,0.901,0.6354,0.0139],[4244,1,14.19,0.0385,88.5,40.3,0.045,304359,2768968,0,"瑞安街２４４巷","無電梯公寓",12.0,28.2,-0.006,-0.0427,0.0108],[4245,1,-2.15,-0.1196,91.9,20.5,0.084,304565,2769005,0,"瑞安街","華廈(10層以下)",16.0,27.2,-0.1313,-0.1001,0.0202],[4246,1,-0.21,-0.0237,75.5,23.7,0.027,304492,2768933,0,"瑞安街２２２巷","無電梯公寓",2.0,55.6,-0.0395,-0.1561,0.0065],[4247,0,-3.01,-0.0711,85.5,23.0,0.168,304519,2769013,0,"瑞安街２０８巷","無電梯公寓",35.0,23.4,-0.1521,-0.1608,0.04],[4248,1,-2.49,0.2475,139.2,21.4,0.112,304532,2768981,0,"瑞安街２１４巷","華廈(10層以下)",35.0,19.3,0.2161,0.2829,0.0268],[4249,1,-3.13,-0.028,86.7,23.4,-0.0,304496,2768919,0,"瑞安街","無電梯公寓",57.0,33.1,-0.0811,-0.1471,-0.0001],[4250,1,3.8,0.054,84.3,30.7,0.121,304425,2768923,0,"瑞安街２４４巷","無電梯公寓",54.0,38.2,-0.0264,-0.0626,0.029],[4251,0,-3.79,-0.1191,78.6,21.2,0.235,304716,2769153,0,"瑞安街","華廈(10層以下)",35.0,33.1,-0.1879,-0.1628,0.0561],[4252,1,-4.29,-0.0217,91.9,19.6,-0.166,304685,2769054,0,"復興南路二段１４８巷","華廈(10層以下)",35.0,22.3,-0.0055,0.056,-0.0396],[4253,1,-0.61,0.3481,116.7,17.9,-0.091,304826,2769056,0,"復興南路二段","無電梯公寓",1.0,30.0,0.3773,0.2469,-0.0217],[4254,0,-3.06,-0.0026,94.2,20.8,0.247,304723,2769152,0,"瑞安街","華廈(10層以下)",35.0,32.9,-0.0633,-0.0216,0.0589],[4255,1,-1.55,0.2257,111.0,18.0,-0.024,304820,2769092,0,"復興南路二段","無電梯公寓",1.0,15.4,0.2302,0.1254,-0.0057],[4256,0,-3.43,0.0834,90.1,20.6,0.393,304753,2769207,0,"瑞安街１２０巷","無電梯公寓",3.0,24.4,-0.0387,-0.1535,0.0938],[4257,1,-0.67,-0.0589,93.2,17.8,0.055,304787,2769081,0,"瑞安街６１巷","華廈(10層以下)",26.0,42.4,-0.0457,-0.1273,0.0132],[4258,0,-3.47,0.4648,141.0,20.6,0.393,304753,2769205,0,"瑞安街１２０巷","無電梯公寓",3.0,21.1,0.3396,0.2247,0.094],[4259,1,-0.88,0.064,103.4,17.8,0.119,304792,2769111,0,"瑞安街６１巷","華廈(10層以下)",26.0,46.9,0.0623,-0.0235,0.0284],[4260,1,-1.01,0.1259,114.7,17.8,0.072,304791,2769095,0,"瑞安街６１巷","華廈(10層以下)",26.0,36.3,0.1354,0.0658,0.0172],[4261,1,1.48,0.0508,90.3,26.9,0.054,305546,2769009,0,"安和路二段１７１巷","華廈(10層以下)",32.0,37.9,0.023,-0.0225,0.0128],[4262,0,2.88,0.183,87.1,28.6,0.135,305292,2769044,0,"四維路","無電梯公寓",1.0,35.5,0.1184,0.0353,0.0322],[4263,1,2.35,0.125,105.8,27.3,0.078,305533,2769023,0,"安和路二段","華廈(10層以下)",29.0,34.7,0.0984,0.0594,0.0187],[4264,1,5.0,0.1456,104.2,27.7,-0.005,305530,2769304,0,"敦化南路二段８１巷","華廈(10層以下)",40.0,49.9,0.13,0.1257,-0.0012],[4265,1,4.36,-0.0168,92.7,26.8,0.01,305556,2769309,1,"敦化南路二段６３巷","華廈(10層以下)",39.0,39.5,-0.0395,-0.0392,0.0024],[4266,1,2.2,0.1209,104.7,27.3,0.079,305534,2769024,0,"安和路二段","華廈(10層以下)",29.0,34.7,0.098,0.0502,0.0188],[4267,1,2.82,0.0992,113.7,28.3,0.106,305470,2769022,0,"安和路二段","華廈(10層以下)",26.0,21.8,0.0665,0.0313,0.0252],[4268,1,1.02,-0.006,96.2,28.0,0.114,305459,2768984,0,"安和路二段","住宅大樓(11層+)",38.0,41.6,-0.0793,-0.0812,0.0272],[4269,1,3.95,-0.0393,90.0,27.2,0.031,305562,2769221,0,"敦化南路二段８１巷","華廈(10層以下)",37.0,51.1,-0.06,-0.0548,0.0074],[4270,1,4.06,-0.0773,87.1,27.2,0.031,305563,2769221,0,"敦化南路二段８１巷","華廈(10層以下)",37.0,51.1,-0.1006,-0.0887,0.0074],[4271,1,2.96,0.0667,103.2,28.1,0.11,305458,2769050,0,"敦化南路二段１０３巷","華廈(10層以下)",26.0,37.8,0.0363,0.0192,0.0262],[4272,1,2.26,0.1292,110.8,26.9,0.054,305548,2769009,1,"安和路二段１７１巷","華廈(10層以下)",32.0,37.9,0.1034,0.0925,0.0128],[4273,1,3.17,0.3913,130.1,26.9,0.056,305564,2769260,0,"敦化南路二段８１巷","無電梯公寓",14.0,28.9,0.3469,0.1668,0.0134],[4274,0,1.15,0.3506,108.2,23.0,0.828,303823,2769750,0,"新生南路一段１５７巷","無電梯公寓",22.0,51.5,0.1137,0.1942,0.1978],[4275,0,-0.81,0.0189,85.0,22.1,0.842,303818,2769773,0,"新生南路一段１５７巷","無電梯公寓",36.0,33.4,-0.2365,-0.1677,0.2011],[4276,0,1.83,0.1398,92.6,25.1,0.797,303838,2769990,0,"新生南路一段１３７巷","無電梯公寓",1.0,31.3,-0.0867,-0.0194,0.1904],[4277,0,0.37,0.1809,96.1,23.5,0.851,303809,2769923,0,"新生南路一段１３９巷","無電梯公寓",4.0,33.9,-0.0581,0.0083,0.2032],[4278,0,-1.09,0.2047,102.0,24.4,0.801,303803,2769996,0,"新生南路一段１３７巷","無電梯公寓",44.0,33.3,-0.0498,-0.0275,0.1913],[4279,0,0.97,0.146,87.9,23.0,0.828,303823,2769751,1,"新生南路一段１５７巷","無電梯公寓",22.0,55.3,-0.0974,-0.019,0.1979],[4280,0,1.58,0.0914,94.2,23.0,0.82,303813,2769734,0,"新生南路一段１６１巷","無電梯公寓",3.0,33.2,-0.1451,-0.0713,0.1959],[4281,0,1.62,0.0632,91.8,23.0,0.821,303812,2769735,0,"新生南路一段１６１巷","無電梯公寓",3.0,33.2,-0.1744,-0.0978,0.196],[4282,0,1.22,0.1579,97.5,24.4,0.829,303827,2769952,1,"新生南路一段１３９巷","無電梯公寓",4.0,36.9,-0.0782,-0.0465,0.1979],[4283,0,1.8,0.0842,87.5,25.4,0.79,303848,2769994,0,"新生南路一段１３７巷","無電梯公寓",20.0,52.7,-0.1406,0.0057,0.1887],[4284,0,-0.76,0.0278,91.6,24.4,0.799,303803,2769997,0,"新生南路一段１３７巷","無電梯公寓",44.0,33.3,-0.2191,-0.1037,0.1909],[4285,0,2.0,0.0431,89.0,25.0,0.801,303830,2769990,0,"新生南路一段１３７巷","無電梯公寓",1.0,34.3,-0.1768,-0.0139,0.1913],[4286,2,6.65,0.122,84.2,32.8,-0.556,305435,2768209,0,"嘉興街","無電梯公寓",13.0,30.9,0.2151,0.2639,-0.1329],[4287,2,5.93,-0.3678,61.7,29.2,-0.974,305556,2768341,0,"樂業街","華廈(10層以下)",33.0,33.2,-0.1536,-0.1801,-0.2326],[4288,2,3.15,-0.4878,64.4,27.6,-1.079,305617,2768463,0,"基隆路二段","華廈(10層以下)",43.0,23.6,-0.2542,-0.131,-0.2576],[4289,2,6.06,-0.2304,68.5,28.6,-0.661,305522,2768547,0,"樂業街１５巷","華廈(10層以下)",34.0,42.3,-0.0937,-0.1588,-0.1578],[4290,2,6.07,-0.1324,70.9,32.8,-0.385,305263,2768325,0,"敦化南路二段２００巷","無電梯公寓",29.0,30.6,-0.0806,-0.138,-0.0919],[4291,2,2.58,-0.0084,91.8,33.6,-0.416,305234,2768298,0,"臥龍街５８巷","無電梯公寓",41.0,46.6,0.0186,0.0473,-0.0994],[4292,2,4.72,-0.3556,60.5,29.0,-1.069,305560,2768356,0,"樂業街","無電梯公寓",38.0,24.0,-0.1545,-0.1145,-0.2554],[4293,2,5.36,0.1452,93.4,32.3,-0.187,305267,2768434,0,"敦化南路二段２００巷","無電梯公寓",42.0,34.0,0.1421,0.0222,-0.0446],[4294,2,5.95,0.0333,84.7,32.9,-0.394,305260,2768312,0,"敦化南路二段２００巷","無電梯公寓",29.0,27.2,0.0882,0.0409,-0.0942],[4295,2,6.05,-0.2401,75.8,29.0,-0.908,305531,2768331,0,"基隆路二段","華廈(10層以下)",33.0,31.3,-0.0345,-0.0569,-0.217],[4296,2,6.38,-0.1769,67.9,28.6,-1.037,305599,2768397,1,"基隆路二段","無電梯公寓",6.0,33.7,0.0334,-0.0324,-0.2478],[4297,2,5.03,-0.1303,82.6,28.5,-1.056,305480,2768418,0,"樂業街","華廈(10層以下)",36.0,37.5,0.1136,0.0441,-0.2522],[4298,2,7.86,-0.0968,72.0,33.8,-0.293,305174,2768421,0,"敦南街","無電梯公寓",41.0,43.1,-0.0864,-0.208,-0.0701],[4299,2,5.82,0.0657,89.0,33.0,-0.393,305263,2768313,0,"敦化南路二段２００巷","無電梯公寓",29.0,26.4,0.1126,0.0686,-0.0938],[4300,2,8.67,-0.3287,60.4,35.8,-0.474,305222,2768097,0,"基隆路三段","無電梯公寓",15.0,31.8,-0.2593,-0.1698,-0.1132],[4301,2,6.11,-0.1131,98.9,28.9,-1.085,305551,2768402,1,"基隆路二段","華廈(10層以下)",43.0,19.1,0.1142,0.1721,-0.2592],[4302,2,6.81,0.0853,94.1,29.3,-1.049,305553,2768483,0,"樂業街４１巷","無電梯公寓",7.0,30.8,0.296,0.1806,-0.2507],[4303,1,6.4,-0.023,84.9,32.0,0.052,305294,2768487,0,"敦化南路二段１７２巷","無電梯公寓",14.0,28.3,-0.077,-0.0746,0.0125],[4304,2,6.15,-0.0866,77.1,32.7,-0.354,305265,2768350,0,"敦化南路二段２００巷","無電梯公寓",29.0,40.5,-0.0375,-0.0179,-0.0846],[4305,2,5.93,-0.1591,86.8,28.5,-1.038,305486,2768444,0,"樂業街","華廈(10層以下)",36.0,37.3,0.0815,0.0717,-0.2479],[4306,2,8.97,-0.1858,70.7,35.8,-0.474,305224,2768096,0,"基隆路三段","無電梯公寓",15.0,31.8,-0.1062,0.0799,-0.1133],[4307,2,8.31,-0.1598,73.4,35.6,-0.465,305211,2768144,0,"基隆路三段２２巷","無電梯公寓",26.0,32.0,-0.0895,0.0187,-0.1111],[4308,0,-0.9,0.273,106.7,19.3,0.619,303550,2769502,0,"信義路二段１９８巷","華廈(10層以下)",14.0,55.9,0.1168,0.0599,0.148],[4309,0,-1.8,0.0834,83.7,22.6,0.6,303553,2769411,0,"永康街２３巷","無電梯公寓",37.0,37.0,-0.1231,-0.096,0.1434],[4310,0,-5.5,0.1836,115.4,21.4,0.39,303388,2769233,1,"麗水街１３巷","華廈(10層以下)",45.0,36.1,0.0806,0.1171,0.0931],[4311,0,-2.77,0.221,111.8,21.6,0.495,303431,2769253,1,"永康街","華廈(10層以下)",46.0,31.8,0.0757,0.041,0.1183],[4312,0,-1.91,0.2113,94.7,22.6,0.6,303553,2769410,1,"永康街２３巷","無電梯公寓",37.0,37.0,0.0077,0.0277,0.1432],[4313,0,-5.25,0.0227,99.0,16.6,0.842,303466,2769484,0,"永康街","華廈(10層以下)",43.0,19.6,-0.2142,-0.1815,0.2011],[4314,0,-3.04,0.1535,87.1,21.7,0.377,303377,2769216,0,"麗水街１３巷","無電梯公寓",7.0,31.9,0.0238,0.0058,0.09],[4315,0,-0.95,0.0618,92.1,22.6,0.602,303553,2769411,0,"永康街２３巷","無電梯公寓",37.0,24.4,-0.137,-0.071,0.1437],[4316,0,-1.97,0.1125,92.7,20.5,0.824,303487,2769398,1,"永康街８巷","無電梯公寓",9.0,27.0,-0.1149,-0.1942,0.1969],[4317,0,-1.04,0.201,107.9,21.7,0.59,303586,2769496,0,"永康街１３巷","無電梯公寓",38.0,21.8,-0.002,0.0732,0.1409],[4318,0,-4.04,0.122,96.3,16.3,0.865,303455,2769519,0,"永康街４巷","無電梯公寓",1.0,22.0,-0.1195,-0.032,0.2066],[4319,0,-1.46,0.2205,104.5,22.0,0.566,303464,2769262,0,"永康街４１巷","無電梯公寓",2.0,20.0,0.0584,0.0166,0.1351],[4320,0,-1.08,0.0481,101.0,18.8,0.666,303537,2769539,0,"永康街７巷","華廈(10層以下)",30.0,37.4,-0.1321,-0.1233,0.1591],[4321,0,-4.08,0.1511,97.2,21.0,0.576,303443,2769284,0,"永康街３７巷","無電梯公寓",38.0,32.2,-0.0393,-0.0331,0.1376],[4322,0,-4.38,0.1727,102.2,16.3,0.859,303457,2769517,0,"永康街４巷","無電梯公寓",1.0,22.0,-0.0722,-0.0018,0.2051],[4323,0,-2.31,0.1037,92.7,20.5,0.82,303488,2769397,0,"永康街８巷","無電梯公寓",9.0,27.0,-0.1277,-0.2182,0.1959],[4324,0,-3.09,0.2296,108.3,22.3,0.55,303469,2769245,0,"永康街４１巷","無電梯公寓",39.0,25.4,0.0397,0.0383,0.1313],[4325,0,-1.76,0.3325,118.1,22.0,0.561,303462,2769262,0,"永康街４１巷","無電梯公寓",2.0,20.0,0.1657,0.1136,0.1341],[4326,0,-4.66,0.1099,111.7,21.0,0.577,303443,2769285,1,"永康街３７巷","華廈(10層以下)",44.0,42.5,-0.0285,0.0538,0.1379],[4327,0,-3.63,0.1669,104.3,20.8,0.445,303397,2769260,0,"永康街４１巷","無電梯公寓",18.0,16.1,0.0136,-0.0485,0.1064],[4328,0,-3.49,-0.0469,78.1,21.4,0.468,303419,2769250,0,"麗水街９巷","無電梯公寓",37.0,49.3,-0.2128,-0.1819,0.1119],[4329,0,-6.57,0.1264,111.4,16.6,0.819,303476,2769480,0,"永康街１３巷","華廈(10層以下)",44.0,64.5,-0.0743,-0.044,0.1957],[4330,0,-2.64,0.027,85.7,20.3,0.597,303551,2769460,0,"永康街１７巷","無電梯公寓",37.0,49.0,-0.1755,-0.1638,0.1426],[4331,0,-2.79,0.1785,101.6,21.0,0.579,303445,2769284,0,"永康街３７巷","無電梯公寓",11.0,33.1,0.0038,-0.0391,0.1384],[4332,0,0.94,0.6308,167.6,22.2,0.59,303594,2769521,0,"永康街１３巷","無電梯公寓",2.0,24.2,0.4461,0.3918,0.1409],[4333,0,-6.24,0.1188,112.5,16.6,0.817,303477,2769481,0,"永康街１３巷","華廈(10層以下)",44.0,64.5,-0.0721,-0.0942,0.1951],[4334,0,-2.5,0.2294,108.6,21.0,0.579,303444,2769285,0,"永康街３７巷","無電梯公寓",11.0,33.1,0.065,-0.0202,0.1382],[4335,0,-2.75,1.4633,392.8,19.6,0.991,303437,2769393,0,"永康街","無電梯公寓",3.0,21.6,1.2033,0.9105,0.2366],[4336,0,4.18,0.0544,98.5,27.4,0.571,303633,2769457,0,"永康街１７巷","無電梯公寓",37.0,25.4,-0.1396,-0.1549,0.1363],[4337,0,-2.72,0.2517,116.2,20.8,0.623,303447,2769301,0,"永康街","無電梯公寓",11.0,23.3,0.0734,-0.0466,0.1488],[4338,0,-3.99,0.1657,106.5,17.1,0.985,303415,2769472,0,"永康街８巷","無電梯公寓",4.0,26.1,-0.0992,-0.1887,0.2352],[4339,0,-3.13,0.22,115.7,20.2,0.768,303441,2769335,0,"永康街","無電梯公寓",11.0,17.7,0.0066,-0.1722,0.1834],[4340,0,-3.72,0.2462,111.7,20.7,0.786,303465,2769342,0,"永康街３１巷","無電梯公寓",41.0,39.4,0.0142,-0.0056,0.1876],[4341,0,6.14,0.0659,96.2,28.2,0.515,303627,2769418,0,"永康街２３巷","無電梯公寓",1.0,23.7,-0.0878,-0.1022,0.1231],[4342,0,-1.98,0.0358,112.5,21.1,0.361,303365,2769239,0,"麗水街１３巷","華廈(10層以下)",37.0,21.3,-0.0651,-0.1749,0.0861],[4343,0,-1.87,0.135,112.5,21.1,0.36,303364,2769240,0,"麗水街１３巷","華廈(10層以下)",37.0,42.7,0.0441,-0.0008,0.0859],[4344,0,-3.76,0.1375,94.3,22.0,0.617,303481,2769282,0,"永康街３７巷","無電梯公寓",55.0,37.1,-0.0737,-0.027,0.1473],[4345,0,-4.85,-0.0298,80.2,20.7,0.324,303335,2769260,0,"金華街１９９巷","無電梯公寓",57.0,33.7,-0.1707,-0.1548,0.0775],[4346,0,-4.61,-0.042,80.7,21.6,0.28,303311,2769229,0,"金華街１９９巷","無電梯公寓",58.0,31.0,-0.1798,-0.196,0.0669],[4347,0,-4.84,0.5687,167.0,21.6,0.282,303312,2769228,0,"金華街１９９巷","無電梯公寓",59.0,16.3,0.4237,0.34,0.0673],[4348,2,-2.81,0.0807,93.7,21.1,-0.505,305685,2768878,0,"樂利路","華廈(10層以下)",34.0,40.6,0.1836,0.1371,-0.1206],[4349,2,-3.76,-0.1328,77.3,20.0,-0.477,305699,2768833,0,"樂利路","華廈(10層以下)",40.0,36.9,-0.04,-0.0733,-0.1139],[4350,2,-9.01,-0.1635,67.5,17.9,-0.442,305771,2768946,0,"通化街１８０巷","無電梯公寓",32.0,23.7,-0.1113,-0.118,-0.1056],[4351,2,-0.71,-0.032,80.0,24.1,-0.383,305624,2768953,0,"樂利路","華廈(10層以下)",39.0,48.8,0.0426,-0.014,-0.0914],[4352,2,-9.55,-0.0649,69.0,16.5,-0.704,305859,2768847,0,"通化街２０３巷","無電梯公寓",39.0,43.8,0.0502,0.0359,-0.1681],[4353,2,-5.16,-0.1634,80.0,17.0,-0.46,305783,2768966,0,"通化街１７６巷","華廈(10層以下)",33.0,40.8,0.001,0.0331,-0.11],[4354,2,-1.28,-0.0671,73.3,23.6,-0.443,305634,2768873,0,"樂利路２８巷","無電梯公寓",37.0,43.2,-0.0072,-0.0557,-0.1058],[4355,2,-10.67,-0.3056,64.5,16.6,-0.718,305850,2768826,0,"通化街２０３巷","無電梯公寓",43.0,40.3,-0.1686,-0.0812,-0.1714],[4356,2,0.68,-0.0724,83.3,24.4,-0.379,305615,2768931,1,"樂利路","華廈(10層以下)",39.0,48.8,0.0027,-0.0363,-0.0905],[4357,2,-2.95,-0.12,84.5,20.0,-0.478,305699,2768833,0,"樂利路","華廈(10層以下)",40.0,36.9,-0.024,-0.0443,-0.1141],[4358,2,-0.26,-0.0991,84.5,22.0,-0.454,305663,2768853,0,"樂利路","華廈(10層以下)",22.0,38.3,0.0022,-0.0601,-0.1084],[4359,2,-8.62,-0.0952,88.4,15.8,-0.571,305839,2768971,0,"通化街１７６巷","華廈(10層以下)",35.0,27.6,0.0301,0.0327,-0.1365],[4360,2,-1.32,-0.0258,91.1,21.3,-0.494,305677,2768903,1,"樂利路","華廈(10層以下)",17.0,36.0,0.089,-0.0004,-0.118],[4361,2,-4.43,0.0523,77.8,19.8,-0.485,305734,2768902,0,"通安街","無電梯公寓",6.0,51.1,0.146,-0.0355,-0.116],[4362,2,0.26,-0.117,81.4,23.5,-0.446,305633,2768891,0,"樂利路２８巷","華廈(10層以下)",37.0,44.7,-0.0263,-0.0644,-0.1066],[4363,2,-7.97,-0.4496,46.5,16.6,-0.752,305870,2768828,0,"通化街２０３巷","無電梯公寓",33.0,62.4,-0.3093,-0.3074,-0.1796],[4364,2,-2.92,0.1282,99.3,19.1,-0.47,305736,2768929,0,"通安街","無電梯公寓",6.0,33.4,0.2828,0.1561,-0.1123],[4365,2,-0.3,-0.1379,79.1,23.2,-0.451,305643,2768896,0,"樂利路２８巷","華廈(10層以下)",37.0,44.7,-0.0417,-0.0883,-0.1078],[4366,2,-10.2,-0.1594,80.7,16.1,-0.531,305819,2768973,0,"通化街１７６巷","華廈(10層以下)",35.0,65.9,-0.0223,0.0365,-0.1267],[4367,2,-4.27,-0.0404,88.8,21.5,-0.483,305666,2768909,0,"樂利路５巷","無電梯公寓",38.0,20.0,0.0138,0.0425,-0.1153],[4368,2,-4.37,-0.2498,83.2,17.0,-0.458,305783,2768964,0,"通化街１７６巷","華廈(10層以下)",33.0,41.0,-0.0837,-0.0367,-0.1094],[4369,2,-1.51,-0.1013,75.6,23.6,-0.445,305635,2768875,0,"樂利路２８巷","無電梯公寓",37.0,43.2,-0.0504,-0.0857,-0.1062],[4370,2,-3.49,-0.213,68.2,19.4,-0.545,305743,2768773,0,"通化街","無電梯公寓",16.0,41.1,-0.1282,-0.116,-0.1302],[4371,2,0.13,-0.1627,83.5,23.2,-0.451,305644,2768897,0,"樂利路２８巷","華廈(10層以下)",37.0,43.7,-0.0623,-0.0779,-0.1078],[4372,2,-3.12,-0.0826,86.5,21.5,-0.483,305665,2768911,0,"樂利路５巷","無電梯公寓",19.0,17.0,-0.0072,-0.0284,-0.1153],[4373,2,0.31,-0.2254,79.5,22.4,-0.453,305656,2768863,0,"樂利路","華廈(10層以下)",22.0,38.3,-0.1161,-0.1703,-0.1082],[4374,2,-2.44,-0.1405,88.6,20.1,-0.464,305694,2768824,0,"樂利路","華廈(10層以下)",40.0,36.7,-0.0395,-0.0664,-0.1108],[4375,2,-8.9,-0.2278,71.3,16.7,-0.761,305860,2768809,0,"通化街","無電梯公寓",56.0,30.1,-0.1145,-0.1108,-0.1817],[4376,2,-8.62,-0.2516,70.9,16.7,-0.756,305858,2768808,0,"通化街","無電梯公寓",57.0,30.1,-0.1308,-0.1254,-0.1806],[4377,2,6.95,0.2086,91.5,26.3,-0.567,305240,2770197,0,"敦化南路一段２７０巷","無電梯公寓",2.0,39.3,0.3388,0.0065,-0.1355],[4378,1,-4.14,0.222,96.0,16.9,-0.065,305047,2770222,0,"復興南路一段２１９巷","華廈(10層以下)",12.0,66.0,0.2338,-0.031,-0.0155],[4379,0,-2.09,0.1333,101.8,17.7,0.397,305122,2770415,0,"大安路一段","華廈(10層以下)",13.0,47.8,0.0458,0.0095,0.0948],[4380,1,-3.71,0.1851,116.8,17.3,0.044,305069,2770282,0,"大安路一段１１６巷","華廈(10層以下)",22.0,31.3,0.163,0.0791,0.0104],[4381,1,-3.13,0.2492,98.1,16.2,0.069,305052,2770282,0,"大安路一段１１６巷","華廈(10層以下)",5.0,84.5,0.2437,-0.0286,0.0165],[4382,1,-0.18,0.223,110.8,20.6,-0.085,305112,2770261,0,"大安路一段","華廈(10層以下)",14.0,62.2,0.2444,0.0277,-0.0203],[4383,0,-0.3,0.8527,209.1,23.5,0.718,305251,2770352,1,"敦化南路一段２３８巷","無電梯公寓",40.0,32.5,0.6218,0.5188,0.1715],[4384,1,-6.09,-0.0316,83.3,16.5,-0.026,305047,2770245,0,"大安路一段１２６巷","無電梯公寓",14.0,36.6,-0.0741,-0.2559,-0.0062],[4385,0,-4.19,0.1488,87.2,19.6,0.15,305476,2770772,0,"忠孝東路四段１８１巷","無電梯公寓",39.0,43.6,0.0407,0.063,0.0358],[4386,0,-7.32,0.4169,158.0,20.2,0.646,305344,2770815,0,"敦化南路一段","住宅大樓(11層+)",52.0,46.1,0.2034,0.0149,0.1543],[4387,1,-7.78,-0.0274,95.0,15.3,-0.147,305639,2770801,0,"市民大道四段","華廈(10層以下)",41.0,15.0,-0.0304,-0.0039,-0.0351],[4388,1,-7.61,-0.1054,85.1,15.3,-0.146,305638,2770799,0,"市民大道四段","華廈(10層以下)",41.0,23.0,-0.1081,-0.074,-0.0349],[4389,0,-5.14,-0.0144,85.7,15.1,0.146,305639,2770670,0,"敦化南路一段１７７巷","華廈(10層以下)",33.0,43.8,-0.0856,-0.0755,0.0349],[4390,1,-6.74,0.0174,105.9,15.3,-0.146,305639,2770800,0,"市民大道四段","華廈(10層以下)",41.0,15.0,0.0251,0.063,-0.035],[4391,0,-3.15,0.1164,90.0,19.6,0.159,305475,2770772,0,"忠孝東路四段１８１巷","無電梯公寓",39.0,43.6,0.0169,0.0481,0.038],[4392,1,-6.65,0.1158,103.6,16.3,-0.08,305611,2770744,0,"忠孝東路四段１８１巷","華廈(10層以下)",41.0,62.4,0.1293,0.2294,-0.0191],[4393,1,-5.6,0.1738,99.7,15.9,0.121,305591,2770673,0,"忠孝東路四段１８１巷","無電梯公寓",40.0,35.1,0.073,0.009,0.029],[4394,1,-5.57,0.1314,95.7,15.9,0.119,305590,2770671,1,"忠孝東路四段１８１巷","無電梯公寓",40.0,35.1,0.0303,-0.0317,0.0284],[4395,1,-5.53,0.2364,106.5,15.9,0.121,305592,2770673,0,"忠孝東路四段１８１巷","無電梯公寓",40.0,35.1,0.1338,0.0744,0.0289],[4396,1,-5.64,0.2345,105.7,15.9,0.121,305590,2770673,0,"忠孝東路四段１８１巷","無電梯公寓",40.0,35.1,0.1348,0.0684,0.0289],[4397,1,-9.34,-0.3099,59.8,14.1,-0.089,305655,2770774,0,"忠孝東路四段１８１巷","無電梯公寓",42.0,41.8,-0.3581,-0.3268,-0.0213],[4398,1,-4.82,-0.0291,91.4,16.3,-0.079,305612,2770744,0,"忠孝東路四段１８１巷","華廈(10層以下)",41.0,40.6,-0.0421,-0.0018,-0.0188],[4399,1,-10.7,-0.1601,75.2,15.2,-0.103,305640,2770770,0,"忠孝東路四段１８１巷","無電梯公寓",42.0,42.5,-0.1889,-0.1441,-0.0245],[4400,1,-9.34,-0.2146,65.8,14.1,-0.087,305656,2770775,1,"忠孝東路四段１８１巷","無電梯公寓",42.0,41.8,-0.2632,-0.2319,-0.0209],[4401,1,-3.06,0.0763,115.7,16.8,0.132,305543,2770672,0,"敦化南路一段１７７巷","華廈(10層以下)",35.0,14.0,0.0012,-0.0572,0.0316],[4402,1,-7.0,0.0441,115.9,15.3,-0.147,305638,2770800,0,"市民大道四段","華廈(10層以下)",41.0,15.0,0.0434,0.1006,-0.0352],[4403,1,-9.55,-0.0243,88.0,13.7,-0.072,305661,2770770,0,"忠孝東路四段１８１巷","無電梯公寓",42.0,33.5,-0.0695,-0.004,-0.0173],[4404,0,-7.06,0.1143,96.6,13.3,0.142,305665,2770716,1,"敦化南路一段１６１巷","無電梯公寓",1.0,36.2,0.0412,0.1172,0.0339],[4405,1,-10.21,0.1152,101.6,10.4,-0.001,305707,2770761,0,"忠孝東路四段２０５巷","華廈(10層以下)",41.0,63.9,0.0996,0.1399,-0.0003],[4406,1,-5.72,0.0792,91.6,16.8,0.127,305554,2770696,0,"敦化南路一段１６１巷","無電梯公寓",54.0,32.8,-0.0311,-0.0845,0.0304],[4407,0,-4.77,0.2307,120.3,19.0,0.173,305472,2770751,0,"忠孝東路四段１８１巷","無電梯公寓",56.0,18.7,0.1009,0.1313,0.0412],[4408,1,9.0,0.1723,85.0,33.8,-0.07,304794,2768335,0,"和平東路二段１１８巷","無電梯公寓",1.0,40.0,0.1575,-0.0113,-0.0167],[4409,1,2.19,0.0008,107.1,28.1,-0.025,304759,2768459,0,"和平東路二段９６巷","華廈(10層以下)",48.0,27.2,0.008,-0.0048,-0.0061],[4410,1,3.75,0.1133,91.3,28.9,-0.049,304698,2768436,0,"和平東路二段９６巷","無電梯公寓",39.0,35.4,0.0782,0.0159,-0.0118],[4411,2,1.98,0.0064,91.4,23.0,-0.216,304713,2768549,0,"和平東路二段１１８巷","華廈(10層以下)",17.0,41.6,0.065,0.0583,-0.0516],[4412,1,6.19,0.0885,88.9,29.9,-0.037,304702,2768415,0,"復興南路二段３４０巷","無電梯公寓",2.0,26.4,0.0735,-0.0532,-0.0089],[4413,2,-0.86,-0.002,83.0,21.6,-0.314,304715,2768573,0,"和平東路二段１１８巷","無電梯公寓",15.0,30.1,0.0345,-0.008,-0.0751],[4414,1,6.46,0.0469,85.1,30.2,-0.031,304713,2768406,0,"復興南路二段３４０巷","無電梯公寓",2.0,26.4,0.0313,-0.1098,-0.0075],[4415,1,1.81,-0.0205,90.8,23.5,-0.153,304752,2768545,0,"和平東路二段１１８巷","華廈(10層以下)",38.0,40.2,0.006,0.0057,-0.0364],[4416,1,4.26,-0.0629,89.4,26.1,-0.142,304678,2768493,0,"和平東路二段９６巷","華廈(10層以下)",14.0,33.0,-0.0308,-0.0513,-0.0339],[4417,1,3.59,0.1148,108.4,26.6,-0.084,304714,2768482,0,"和平東路二段９６巷","華廈(10層以下)",38.0,33.9,0.1192,0.1,-0.0201],[4418,1,5.85,0.0362,85.1,29.9,-0.038,304700,2768414,0,"復興南路二段３４０巷","無電梯公寓",2.0,26.4,0.0167,-0.119,-0.0092],[4419,1,3.52,0.3904,118.7,27.2,-0.044,304732,2768465,0,"和平東路二段９６巷","無電梯公寓",6.0,33.7,0.3723,0.2301,-0.0105],[4420,1,4.64,0.514,135.2,28.4,-0.072,304816,2768442,0,"復興南路二段","無電梯公寓",6.0,31.1,0.5025,0.2966,-0.0172],[4421,1,1.66,0.2403,105.4,25.9,-0.136,304685,2768496,0,"和平東路二段９６巷","無電梯公寓",24.0,43.5,0.2314,0.1463,-0.0324],[4422,1,4.05,0.1599,100.4,27.5,-0.081,304818,2768464,0,"復興南路二段","無電梯公寓",6.0,31.1,0.1467,-0.0763,-0.0194],[4423,2,5.17,-0.3689,70.4,21.7,-0.845,304817,2768668,0,"復興南路二段","住宅大樓(11層+)",16.0,39.8,-0.1782,-0.1955,-0.2017],[4424,1,4.47,0.4482,133.6,28.1,-0.072,304817,2768449,1,"復興南路二段","無電梯公寓",6.0,31.1,0.4338,0.2117,-0.0171],[4425,2,-0.13,-0.095,88.4,20.9,-0.334,304667,2768569,0,"和平東路二段１１８巷","華廈(10層以下)",17.0,41.5,-0.0214,-0.0491,-0.0797],[4426,1,1.62,0.0122,89.2,25.9,-0.135,304683,2768494,1,"和平東路二段９６巷","無電梯公寓",24.0,30.6,-0.0034,-0.1062,-0.0322],[4427,1,3.18,0.0016,89.2,28.7,-0.026,304727,2768432,0,"和平東路二段９６巷","無電梯公寓",40.0,29.8,-0.0489,-0.1459,-0.0062],[4428,2,-1.24,0.0849,97.8,22.6,-0.239,304755,2768563,1,"和平東路二段１１８巷","無電梯公寓",40.0,31.8,0.0786,0.0292,-0.057],[4429,1,5.15,0.1816,102.6,28.9,-0.072,304816,2768428,0,"復興南路二段","無電梯公寓",6.0,31.1,0.1643,-0.0517,-0.0172],[4430,1,11.0,0.0917,95.6,35.1,-0.085,304793,2768303,0,"和平東路二段１１８巷","無電梯公寓",2.0,29.4,0.0865,0.0335,-0.0202],[4431,1,9.39,0.0638,93.5,33.2,-0.074,304823,2768348,0,"復興南路二段","無電梯公寓",2.0,26.7,0.0569,-0.0132,-0.0177],[4432,1,4.06,0.0253,89.5,27.1,-0.089,304823,2768473,1,"復興南路二段","無電梯公寓",7.0,31.1,0.0218,-0.026,-0.0212],[4433,1,2.75,-0.0897,94.3,25.3,-0.146,304695,2768510,0,"和平東路二段１１８巷","華廈(10層以下)",38.0,33.9,-0.0616,0.0162,-0.0349],[4434,1,5.21,0.0205,86.3,29.3,-0.019,304750,2768415,0,"復興南路二段３４０巷","無電梯公寓",53.0,35.0,0.0254,0.0136,-0.0045],[4435,1,6.25,0.0392,87.4,32.5,-0.046,304758,2768356,0,"和平東路二段１１８巷","無電梯公寓",54.0,27.6,-0.0096,-0.065,-0.011],[4436,2,-5.34,-0.2875,71.3,18.5,-0.564,304917,2768949,0,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,39.0,-0.2143,-0.0569,-0.1348],[4437,2,-3.76,0.0552,91.0,19.2,-0.291,304892,2769065,0,"復興南路二段１２５巷","無電梯公寓",2.0,14.9,0.0956,-0.0038,-0.0695],[4438,2,2.75,-0.0087,83.0,26.4,-0.516,305171,2769009,1,"四維路１７０巷","無電梯公寓",7.0,20.3,0.0809,0.0292,-0.1233],[4439,2,2.85,0.3066,107.9,26.9,-0.415,305170,2769068,0,"四維路１６０巷","無電梯公寓",6.0,31.0,0.3789,0.2678,-0.099],[4440,2,-2.05,-0.0079,97.7,20.6,-0.347,304968,2769043,0,"復興南路二段１５１巷","華廈(10層以下)",39.0,26.9,0.063,0.0795,-0.0829],[4441,0,-3.26,0.0246,77.5,20.9,0.315,305073,2769151,1,"大安路二段１４２巷","無電梯公寓",1.0,41.3,-0.0669,-0.0326,0.0752],[4442,2,2.25,0.0998,89.3,26.3,-0.478,305145,2769053,0,"大安路二段１４１巷","無電梯公寓",6.0,30.3,0.1807,0.0885,-0.1141],[4443,2,0.67,0.297,112.8,18.8,-0.479,304900,2769001,0,"和平東路二段２６５巷","無電梯公寓",2.0,29.7,0.4097,0.2286,-0.1144],[4444,2,-4.1,-0.0432,83.7,19.2,-0.288,304892,2769066,0,"復興南路二段１２５巷","無電梯公寓",8.0,27.7,-0.0134,-0.1388,-0.0688],[4445,2,0.7,0.0161,89.2,18.6,-0.469,304892,2768999,0,"和平東路二段２６５巷","無電梯公寓",2.0,32.3,0.122,-0.0593,-0.1121],[4446,2,-4.63,-0.224,86.0,18.5,-0.564,304916,2768949,1,"復興南路二段１７１巷","住宅大樓(11層+)",39.0,39.0,-0.1468,0.014,-0.1348],[4447,2,-3.38,-0.0213,87.2,20.4,-0.198,304946,2769091,0,"復興南路二段１２５巷","無電梯公寓",9.0,28.5,-0.0001,-0.0712,-0.0474],[4448,0,7.32,0.0587,87.7,31.1,0.205,305479,2769890,0,"仁愛路四段１１２巷","華廈(10層以下)",34.0,49.4,-0.0096,-0.0487,0.0489],[4449,0,7.39,0.1055,92.2,31.1,0.205,305478,2769890,0,"仁愛路四段１１２巷","華廈(10層以下)",34.0,49.4,0.0354,0.0004,0.049],[4450,0,7.35,0.1071,92.2,31.1,0.206,305479,2769888,0,"仁愛路四段１１２巷","華廈(10層以下)",34.0,49.4,0.0377,0.001,0.0492],[4451,0,0.45,-0.0474,79.3,25.9,0.159,305194,2769844,0,"建國南路一段４４巷","無電梯公寓",43.0,31.5,-0.1385,-0.16,0.0379],[4452,1,5.7,0.0015,87.3,26.3,0.111,305531,2769673,0,"安和路一段１１２巷","華廈(10層以下)",36.0,55.8,-0.0394,0.0062,0.0265],[4453,0,0.56,0.144,82.9,24.0,0.304,305268,2769648,0,"四維路８４巷","無電梯公寓",1.0,54.6,0.0556,-0.0868,0.0727],[4454,0,6.2,0.0149,94.6,26.7,0.244,305552,2769727,0,"安和路一段９０巷","華廈(10層以下)",29.0,39.6,-0.0597,-0.0583,0.0582],[4455,1,2.97,0.0256,89.7,26.5,0.08,305497,2769663,0,"敦化南路一段３２９巷","無電梯公寓",39.0,22.3,-0.057,-0.0572,0.0191],[4456,0,0.5,0.0428,90.1,24.4,0.312,305296,2769670,0,"四維路","華廈(10層以下)",39.0,51.0,-0.0314,-0.0639,0.0745],[4457,0,-0.43,0.608,131.3,24.1,0.334,305273,2769786,0,"四維路５２巷","無電梯公寓",2.0,53.3,0.5208,0.329,0.0798],[4458,0,12.91,-0.156,81.1,32.3,0.148,305508,2769971,1,"仁愛路四段１１２巷","華廈(10層以下)",37.0,39.5,-0.1806,-0.048,0.0353],[4459,0,7.2,0.4254,137.4,32.7,0.187,305426,2769958,1,"敦化南路一段","住宅大樓(11層+)",36.0,53.5,0.3327,0.2375,0.0447],[4460,0,0.33,0.1572,99.7,24.0,0.39,305196,2769768,0,"四維路５２巷","無電梯公寓",1.0,30.7,0.0334,-0.1118,0.0932],[4461,1,4.2,0.1356,111.9,26.1,0.091,305474,2769661,0,"敦化南路一段３２９巷","華廈(10層以下)",37.0,43.1,0.0915,0.1045,0.0217],[4462,1,2.67,0.1227,105.2,26.5,0.083,305497,2769664,0,"敦化南路一段３２９巷","無電梯公寓",39.0,22.3,0.0319,0.0252,0.0197],[4463,0,0.22,0.4002,113.4,24.4,0.337,305233,2769789,0,"四維路５２巷","無電梯公寓",2.0,55.5,0.3001,0.1193,0.0806],[4464,0,0.05,0.0727,100.0,25.9,0.157,305194,2769844,0,"泰順街４４巷","無電梯公寓",40.0,18.7,-0.0254,-0.0515,0.0375],[4465,0,9.05,-0.064,83.4,31.5,0.177,305514,2769878,0,"仁愛路四段１２２巷","華廈(10層以下)",35.0,62.7,-0.1222,-0.1583,0.0422],[4466,0,8.74,-0.1368,82.1,32.0,0.203,305460,2769919,0,"仁愛路四段１１２巷","華廈(10層以下)",37.0,51.8,-0.1919,-0.1787,0.0486],[4467,0,5.47,0.0929,112.7,30.5,0.219,305477,2769866,0,"仁愛路四段１１２巷","華廈(10層以下)",34.0,52.0,0.0497,0.0971,0.0524],[4468,0,13.67,-0.1751,85.3,32.7,0.152,305491,2769988,0,"仁愛路四段１１２巷","華廈(10層以下)",37.0,39.5,-0.1939,-0.0298,0.0364],[4469,0,8.31,0.2462,123.2,30.8,0.208,305482,2769876,1,"仁愛路四段１１２巷","華廈(10層以下)",34.0,48.5,0.1862,0.2082,0.0498],[4470,1,9.51,-0.0346,95.2,32.1,0.102,305524,2769996,0,"仁愛路四段１１２巷","華廈(10層以下)",36.0,43.0,-0.0775,-0.0147,0.0244],[4471,0,4.27,0.011,94.8,26.8,0.192,305286,2769866,0,"東豐街","華廈(10層以下)",3.0,44.1,-0.0139,-0.1114,0.0459],[4472,0,-0.38,0.2166,93.6,26.2,0.255,305262,2769840,0,"四維路４４巷","無電梯公寓",54.0,51.7,0.1071,0.0084,0.0609],[4473,1,-12.09,-0.0921,78.2,10.0,0.022,305789,2770765,0,"忠孝東路四段２２３巷","華廈(10層以下)",41.0,46.0,-0.1327,-0.1258,0.0052],[4474,1,9.97,-0.0558,71.8,38.2,-0.049,304454,2768327,0,"和平東路二段７６巷","無電梯公寓",32.0,30.6,-0.0941,-0.1949,-0.0116],[4475,0,7.8,0.0055,75.3,34.0,0.14,304598,2768349,0,"辛亥路二段１７１巷","無電梯公寓",2.0,28.2,-0.055,-0.149,0.0335],[4476,1,11.23,-0.0742,87.7,38.1,-0.074,304442,2768339,0,"和平東路二段７６巷","華廈(10層以下)",43.0,13.8,-0.0799,-0.1397,-0.0177],[4477,1,11.74,0.126,95.8,38.2,0.074,304510,2768293,0,"辛亥路二段","華廈(10層以下)",40.0,41.1,0.0954,0.0563,0.0178],[4478,1,7.26,0.3213,98.8,32.6,-0.012,304676,2768359,0,"和平東路二段１１８巷","無電梯公寓",1.0,38.3,0.2985,0.1839,-0.0028],[4479,1,12.85,0.0692,90.0,39.1,0.012,304472,2768293,1,"辛亥路二段","華廈(10層以下)",34.0,41.6,0.055,0.0171,0.003],[4480,1,5.06,0.0516,96.7,28.7,-0.089,304642,2768437,1,"和平東路二段９６巷","華廈(10層以下)",40.0,38.5,0.0683,0.0345,-0.0212],[4481,0,8.67,0.1895,96.6,33.9,0.136,304592,2768353,0,"辛亥路二段１７１巷","無電梯公寓",2.0,27.8,0.1409,0.0645,0.0325],[4482,0,11.73,0.0435,87.3,35.9,0.175,304615,2768300,1,"辛亥路二段１７１巷","華廈(10層以下)",30.0,58.4,0.0089,0.0318,0.0418],[4483,1,9.83,-0.2195,86.9,38.1,-0.075,304442,2768339,0,"和平東路二段７６巷","華廈(10層以下)",43.0,16.0,-0.1976,-0.155,-0.0178],[4484,1,4.49,0.0863,86.4,30.0,-0.063,304625,2768420,0,"復興南路二段３４０巷","無電梯公寓",29.0,38.1,0.0678,0.0024,-0.015],[4485,1,11.34,-0.035,88.6,36.3,-0.162,304419,2768377,0,"和平東路二段７６巷","華廈(10層以下)",33.0,35.7,0.002,-0.03,-0.0386],[4486,2,2.9,0.1687,100.1,28.4,-0.231,304538,2768497,0,"和平東路二段９６巷","無電梯公寓",29.0,26.3,0.1761,0.0932,-0.0552],[4487,1,9.53,-0.1523,93.9,38.1,-0.073,304442,2768338,0,"和平東路二段７６巷","華廈(10層以下)",43.0,16.0,-0.1365,-0.1066,-0.0175],[4488,1,8.37,0.179,96.6,33.9,0.133,304593,2768354,1,"辛亥路二段１７１巷","無電梯公寓",2.0,27.8,0.1254,0.0385,0.0319],[4489,2,3.33,-0.0236,74.9,28.7,-0.208,304551,2768485,0,"和平東路二段９６巷","無電梯公寓",29.0,48.5,-0.0133,-0.0704,-0.0498],[4490,2,9.31,-0.069,85.6,34.2,-0.21,304426,2768414,0,"和平東路二段７６巷","華廈(10層以下)",36.0,51.2,-0.0265,-0.0662,-0.0502],[4491,2,3.44,-0.1164,72.2,28.7,-0.207,304553,2768485,1,"和平東路二段９６巷","無電梯公寓",29.0,48.5,-0.1113,-0.1876,-0.0494],[4492,2,10.95,0.0529,104.2,36.0,-0.181,304410,2768382,0,"和平東路二段７６巷","華廈(10層以下)",33.0,34.4,0.0822,0.0201,-0.0432],[4493,1,11.79,0.1768,98.5,38.2,0.06,304507,2768312,0,"和平東路二段９６巷","無電梯公寓",12.0,35.0,0.1317,-0.0048,0.0144],[4494,1,8.35,0.246,108.6,33.0,-0.051,304719,2768337,0,"和平東路二段１１８巷","無電梯公寓",5.0,29.7,0.2257,0.0623,-0.0121],[4495,1,8.7,0.1731,103.5,33.6,0.091,304641,2768337,0,"和平東路二段１１８巷","無電梯公寓",1.0,26.3,0.1353,0.0898,0.0217],[4496,2,5.81,0.1006,94.6,30.1,-0.207,304533,2768463,0,"和平東路二段７６巷","無電梯公寓",1.0,31.0,0.1335,0.0771,-0.0495],[4497,1,9.25,0.0651,96.6,34.9,0.038,304536,2768371,0,"和平東路二段７６巷","無電梯公寓",8.0,17.9,0.0346,-0.0359,0.0092],[4498,1,11.39,-0.0117,99.0,36.3,-0.159,304421,2768378,0,"和平東路二段７６巷","華廈(10層以下)",33.0,34.2,0.025,-0.0089,-0.0381],[4499,2,11.19,-0.0011,99.3,36.0,-0.181,304410,2768382,0,"和平東路二段７６巷","華廈(10層以下)",33.0,35.8,0.0407,0.0082,-0.0433],[4500,2,14.26,0.1063,111.0,39.8,-0.175,304377,2768336,0,"和平東路二段７６巷","華廈(10層以下)",40.0,33.3,0.1402,0.1227,-0.0417],[4501,1,4.25,0.1094,102.5,29.0,-0.16,304588,2768467,0,"和平東路二段９６巷","無電梯公寓",15.0,20.2,0.1188,0.075,-0.0383],[4502,1,9.16,0.0651,93.9,35.7,-0.127,304444,2768386,0,"和平東路二段７６巷","無電梯公寓",28.0,30.1,0.0583,-0.0335,-0.0302],[4503,1,11.92,0.6045,147.9,38.0,0.032,304497,2768319,0,"和平東路二段９６巷","無電梯公寓",12.0,42.8,0.5802,0.4989,0.0076],[4504,0,10.91,-0.0489,87.6,35.4,0.16,304620,2768312,0,"辛亥路二段１７１巷","華廈(10層以下)",35.0,54.8,-0.0797,-0.0261,0.0381],[4505,1,8.94,0.1463,99.8,34.2,0.128,304618,2768339,0,"辛亥路二段１７１巷","無電梯公寓",5.0,28.9,0.0992,0.0599,0.0305],[4506,1,12.85,0.0455,102.1,38.2,0.073,304509,2768294,0,"辛亥路二段","華廈(10層以下)",40.0,41.1,0.0266,0.0317,0.0175],[4507,2,-1.19,0.0347,78.9,25.3,-0.283,305573,2768882,0,"安和路二段１８９巷","無電梯公寓",42.0,35.7,0.0388,-0.001,-0.0677],[4508,2,-2.84,-0.1719,63.7,20.8,-0.368,305680,2768784,0,"樂利路","無電梯公寓",1.0,29.8,-0.1178,-0.2143,-0.0879],[4509,2,5.2,-0.0962,80.1,27.5,-0.219,305586,2768668,0,"和平東路三段８９巷","無電梯公寓",35.0,27.0,-0.0373,-0.0635,-0.0523],[4510,2,1.09,-0.2039,71.3,27.0,-0.191,305588,2768722,0,"安和路二段２２７巷","華廈(10層以下)",40.0,56.1,-0.1543,-0.1468,-0.0456],[4511,2,-1.16,-0.0002,76.5,25.3,-0.291,305575,2768883,0,"安和路二段１８９巷","無電梯公寓",42.0,35.3,0.0046,-0.0314,-0.0695],[4512,2,1.15,0.1245,80.8,25.2,-0.184,305601,2768781,0,"安和路二段２１７巷","無電梯公寓",2.0,42.7,0.139,0.0521,-0.044],[4513,2,-0.3,0.1875,86.7,23.9,-0.395,305624,2768866,1,"樂利路２８巷","無電梯公寓",27.0,61.0,0.2489,0.1347,-0.0944],[4514,2,-0.74,-0.1163,71.6,20.3,-0.62,305758,2768695,0,"樂利路１０１巷","無電梯公寓",2.0,34.2,0.0011,0.0105,-0.1482],[4515,2,4.97,-0.0624,88.0,27.6,-0.199,305564,2768712,0,"安和路二段２２７巷","華廈(10層以下)",40.0,35.9,-0.0228,-0.0857,-0.0476],[4516,2,3.57,0.0181,82.3,27.3,-0.214,305489,2768714,0,"敦化南路二段２６５巷","無電梯公寓",6.0,31.4,0.0364,-0.0421,-0.0512],[4517,2,-0.07,0.0164,81.3,22.3,-0.293,305677,2768708,0,"和平東路三段１１９巷","無電梯公寓",1.0,35.3,0.0594,0.0196,-0.0699],[4518,2,3.35,0.0587,87.8,27.4,-0.198,305564,2768728,0,"安和路二段２２７巷","無電梯公寓",15.0,30.3,0.0697,0.0442,-0.0473],[4519,2,-0.58,-0.0407,92.6,24.9,-0.212,305582,2768795,1,"安和路二段２０９巷","華廈(10層以下)",44.0,61.1,0.0114,0.0257,-0.0507],[4520,2,1.27,-0.1721,82.5,22.9,-0.32,305674,2768688,0,"樂利路２８巷","華廈(10層以下)",37.0,44.7,-0.113,-0.0981,-0.0765],[4521,1,0.14,0.0798,92.9,23.3,-0.171,305647,2768771,0,"和平東路三段１１９巷","無電梯公寓",1.0,29.6,0.0914,0.0242,-0.0409],[4522,2,1.3,-0.0821,76.0,24.5,-0.203,305622,2768785,1,"安和路二段２１７巷","無電梯公寓",3.0,39.5,-0.0645,-0.1266,-0.0485],[4523,2,6.66,0.0301,96.2,25.0,-0.506,305652,2768643,0,"和平東路三段１１９巷","無電梯公寓",15.0,23.4,0.1341,0.1225,-0.1208],[4524,2,-2.07,-0.0716,84.2,20.4,-0.615,305745,2768711,0,"樂利路","無電梯公寓",18.0,26.4,0.0234,-0.0081,-0.1469],[4525,2,6.13,-0.0592,87.3,24.5,-0.467,305657,2768651,0,"和平東路三段１１９巷","無電梯公寓",15.0,25.6,0.0358,0.0284,-0.1115],[4526,2,-0.17,0.0579,87.4,23.6,-0.392,305629,2768838,0,"和平東路三段１１９巷","無電梯公寓",13.0,42.9,0.1124,0.0194,-0.0936],[4527,2,-0.07,0.4178,133.4,22.9,-0.302,305652,2768797,0,"和平東路三段１１９巷","無電梯公寓",1.0,27.5,0.4692,0.3591,-0.0721],[4528,2,1.43,0.2721,111.9,24.5,-0.203,305623,2768784,0,"安和路二段２１７巷","無電梯公寓",3.0,34.6,0.3012,0.1875,-0.0485],[4529,2,0.73,-0.1534,82.9,20.4,-0.612,305741,2768698,0,"樂利路","華廈(10層以下)",14.0,48.0,-0.0024,0.0023,-0.1463],[4530,2,-2.14,-0.2154,86.4,23.2,-0.416,305640,2768844,0,"樂利路４２巷","華廈(10層以下)",43.0,42.3,-0.1115,-0.0636,-0.0994],[4531,2,0.25,0.1008,95.3,22.3,-0.288,305676,2768709,0,"和平東路三段１１９巷","無電梯公寓",1.0,34.1,0.1497,0.0684,-0.0689],[4532,2,0.05,-0.0627,78.5,23.6,-0.394,305630,2768839,0,"和平東路三段１１９巷","無電梯公寓",13.0,42.9,0.0043,-0.1103,-0.0941],[4533,2,8.35,-0.1493,85.0,26.9,-0.907,305624,2768555,0,"和平東路三段９８巷","無電梯公寓",41.0,20.8,0.0341,0.0548,-0.2168],[4534,1,7.8,0.7564,231.6,26.2,-0.163,305609,2768732,0,"樂利路７２巷","透天厝",60.0,19.4,0.7091,0.5053,-0.039],[4535,0,5.48,0.1374,101.0,27.2,0.76,304748,2769786,0,"信義路三段１４７巷","華廈(10層以下)",25.0,37.6,-0.0582,-0.0412,0.1816],[4536,0,10.63,0.3333,124.4,25.7,0.243,304722,2769532,1,"復興南路二段１２巷","華廈(10層以下)",21.0,42.6,0.2858,0.2564,0.0579],[4537,0,6.3,0.2283,104.1,28.3,0.781,304707,2769751,1,"信義路三段１４７巷","無電梯公寓",21.0,32.8,0.0004,0.0316,0.1866],[4538,0,6.05,0.4179,143.5,27.1,0.762,304748,2769784,0,"信義路三段１４７巷","華廈(10層以下)",25.0,37.6,0.2289,0.255,0.1819],[4539,0,4.49,0.2801,114.4,25.5,0.769,304777,2769765,0,"信義路三段１４７巷","華廈(10層以下)",41.0,61.0,0.0821,0.0342,0.1836],[4540,0,5.73,0.1865,110.9,27.8,0.786,304735,2769728,1,"信義路三段１４７巷","無電梯公寓",21.0,27.5,-0.0419,-0.0764,0.1877],[4541,0,11.7,0.3868,151.3,25.7,0.244,304721,2769531,0,"復興南路二段１２巷","華廈(10層以下)",21.0,42.6,0.3514,0.2673,0.0582],[4542,0,6.01,0.375,172.2,27.5,0.786,304742,2769726,0,"信義路三段１４７巷","華廈(10層以下)",48.0,8.7,0.1599,0.055,0.1877],[4543,0,4.24,0.2904,113.9,27.9,0.783,304728,2769743,0,"信義路三段１４７巷","無電梯公寓",55.0,28.4,0.0401,-0.0821,0.187],[4544,1,-8.93,-0.1522,71.1,15.4,-0.169,305077,2770844,0,"市民大道四段４８巷","無電梯公寓",35.0,34.2,-0.1718,-0.1636,-0.0404],[4545,2,-3.68,-0.0419,74.6,19.3,-0.183,305151,2770855,0,"市民大道四段","無電梯公寓",1.0,39.6,-0.0322,-0.0067,-0.0438],[4546,2,-8.5,-0.2073,67.6,14.7,-0.193,305016,2770844,0,"復興南路一段７９巷","無電梯公寓",14.0,29.6,-0.2086,-0.1628,-0.0462],[4547,1,-8.8,-0.1831,73.5,15.4,-0.169,305079,2770845,1,"市民大道四段４８巷","無電梯公寓",35.0,32.6,-0.2087,-0.1874,-0.0404],[4548,1,-6.67,0.1122,85.6,17.7,0.015,304732,2768900,0,"和平東路二段１７５巷","無電梯公寓",40.0,38.9,0.0486,0.0204,0.0037],[4549,1,-3.87,0.0251,80.0,19.2,-0.109,304648,2769020,1,"瑞安街７１巷","華廈(10層以下)",37.0,66.0,0.0353,-0.088,-0.026],[4550,2,-5.19,-0.127,83.8,18.5,-0.6,304923,2768925,0,"和平東路二段２６５巷","住宅大樓(11層+)",39.0,33.6,-0.0434,0.0824,-0.1433],[4551,1,-3.67,0.2253,104.1,17.8,0.029,304702,2768916,0,"復興南路二段１８０巷","華廈(10層以下)",40.0,66.8,0.2175,0.1038,0.0068],[4552,1,-4.96,0.0237,86.2,18.1,0.018,304654,2768937,0,"復興南路二段１８０巷","無電梯公寓",17.0,25.9,-0.0192,0.0212,0.0043],[4553,2,-3.82,0.0118,85.9,18.4,-0.594,304918,2768929,0,"和平東路二段２６５巷","無電梯公寓",35.0,30.6,0.0951,0.1043,-0.142],[4554,1,-4.79,0.5487,132.8,18.1,0.018,304654,2768937,0,"復興南路二段１８０巷","無電梯公寓",17.0,46.6,0.5135,0.4227,0.0043],[4555,1,-4.69,0.033,83.9,17.6,0.007,304690,2768949,0,"和平東路二段１７５巷","無電梯公寓",1.0,29.7,0.0062,-0.0393,0.0017],[4556,2,-2.41,-0.0865,78.3,19.2,-0.732,304917,2768863,0,"和平東路二段２６５巷","無電梯公寓",32.0,32.5,0.0236,0.0629,-0.175],[4557,1,-3.84,0.1612,93.6,17.8,0.019,304727,2768878,0,"和平東路二段１７５巷","無電梯公寓",3.0,38.2,0.1247,0.1233,0.0045],[4558,1,-3.89,-0.162,91.9,18.0,-0.001,304659,2768959,0,"復興南路二段１６０巷","華廈(10層以下)",24.0,18.9,-0.1801,-0.0749,-0.0002],[4559,1,-3.62,-0.0875,90.4,18.9,-0.091,304701,2769022,0,"復興南路二段１４８巷","華廈(10層以下)",39.0,42.0,-0.0865,-0.0899,-0.0217],[4560,1,-0.63,-0.1766,72.6,18.6,0.009,304652,2768896,0,"和平東路二段１７５巷","無電梯公寓",1.0,51.9,-0.142,-0.2165,0.0021],[4561,1,-0.7,-0.0259,84.2,18.6,0.009,304652,2768896,0,"和平東路二段１７５巷","無電梯公寓",1.0,51.9,0.0105,-0.07,0.0022],[4562,1,-4.32,0.0536,90.4,17.5,0.018,304709,2768935,0,"復興南路二段１８０巷","華廈(10層以下)",40.0,74.1,0.0425,-0.117,0.0044],[4563,1,-3.54,0.0833,91.5,17.9,0.032,304759,2768879,0,"和平東路二段１７５巷","無電梯公寓",3.0,38.2,0.0403,0.0436,0.0076],[4564,1,-3.33,-0.0265,103.3,17.9,0.023,304749,2768864,0,"和平東路二段１７５巷","華廈(10層以下)",43.0,24.8,-0.0623,-0.0155,0.0055],[4565,1,-3.59,0.1122,94.3,17.8,0.047,304755,2768877,0,"和平東路二段１７５巷","無電梯公寓",3.0,38.2,0.0644,0.0666,0.0113],[4566,1,-6.27,0.0923,104.1,17.7,-0.14,304824,2768987,0,"金山南路二段１５６巷","無電梯公寓",39.0,16.3,0.0602,0.0569,-0.0335],[4567,1,-4.39,0.1263,100.2,18.2,0.007,304743,2768983,0,"復興南路二段１６０巷","無電梯公寓",7.0,33.9,0.0983,0.1387,0.0016],[4568,1,0.4,-0.3119,60.9,17.7,-0.079,304795,2768934,0,"復興南路二段１８０巷","無電梯公寓",2.0,48.1,-0.2793,-0.2899,-0.019],[4569,1,2.71,-0.0676,77.3,31.6,-0.167,304092,2768511,0,"和平東路二段１８巷","華廈(10層以下)",44.0,77.6,0.0016,0.0072,-0.0398],[4570,1,6.49,0.0243,91.6,34.4,-0.058,304127,2768607,0,"和平東路二段１８巷","華廈(10層以下)",39.0,48.2,0.0434,-0.0481,-0.0139],[4571,0,1.91,-0.042,91.2,16.8,0.692,304967,2769641,0,"信義路四段１９巷","華廈(10層以下)",3.0,37.3,-0.1715,-0.1395,0.1653],[4572,0,-7.75,0.1797,119.2,16.3,0.945,305003,2769729,0,"信義路四段５３巷","華廈(10層以下)",53.0,52.8,-0.0582,0.1141,0.2258],[4573,0,1.74,0.0181,101.4,18.9,0.238,304901,2769517,0,"信義路四段３０巷","無電梯公寓",39.0,17.5,-0.0877,0.0168,0.0567],[4574,0,-6.16,0.1139,110.4,16.6,0.85,304999,2769659,0,"信義路四段５３巷","華廈(10層以下)",43.0,69.4,-0.0831,-0.0027,0.203],[4575,0,-4.59,0.9059,217.3,16.5,0.896,304996,2769679,0,"復興南路一段３１３巷","無電梯公寓",1.0,31.3,0.668,0.3852,0.2141],[4576,0,-4.15,0.2908,99.7,18.9,0.239,304981,2769915,0,"大安路一段１７６巷","華廈(10層以下)",40.0,72.4,0.2234,0.151,0.0571],[4577,0,-6.74,0.1165,102.1,18.1,0.349,305057,2769864,0,"東豐街","無電梯公寓",42.0,12.2,-0.0239,-0.088,0.0835],[4578,0,-4.38,0.0172,105.8,17.7,0.612,305019,2769823,0,"復興南路一段２７９巷","華廈(10層以下)",34.0,29.3,-0.1467,-0.1537,0.1463],[4579,0,-6.75,0.0774,106.2,18.1,0.346,305058,2769863,0,"東豐街","無電梯公寓",42.0,12.1,-0.0598,-0.1805,0.0827],[4580,0,-5.14,0.3005,132.5,19.6,0.366,304941,2769941,0,"仁愛路四段８巷","無電梯公寓",40.0,12.7,0.1575,0.0736,0.0875],[4581,0,-8.03,0.1182,85.9,16.8,0.624,304985,2769788,0,"復興南路一段２９５巷","無電梯公寓",54.0,40.2,-0.1015,-0.1888,0.1491],[4582,0,-7.78,0.3125,128.2,16.8,0.618,304984,2769789,0,"復興南路一段２９５巷","無電梯公寓",56.0,9.9,0.0902,-0.0317,0.1476],[4583,0,0.16,-0.0833,73.0,23.4,0.637,303740,2768767,0,"和平東路一段","華廈(10層以下)",33.0,64.7,-0.2102,-0.229,0.152],[4584,1,-4.84,-0.0328,71.0,22.3,-0.041,303496,2768639,0,"泰順街２６巷","無電梯公寓",39.0,42.2,-0.0789,-0.036,-0.0098],[4585,0,-2.52,-0.0661,79.6,23.7,0.156,303497,2768740,0,"泰順街２巷","華廈(10層以下)",42.0,33.9,-0.1221,-0.1486,0.0372],[4586,1,-7.19,-0.0853,67.7,21.2,-0.079,303589,2768656,0,"泰順街２６巷","無電梯公寓",38.0,38.8,-0.1146,-0.1019,-0.0188],[4587,2,-5.31,0.0004,76.6,21.7,-0.374,303634,2768492,0,"溫州街２２巷","無電梯公寓",37.0,33.3,0.0325,0.0183,-0.0894],[4588,0,-3.94,0.2676,90.2,23.9,0.707,303599,2768877,0,"青田街１２巷","無電梯公寓",1.0,41.8,0.0711,0.0029,0.1688],[4589,1,-6.13,0.115,80.8,21.4,-0.055,303663,2768651,0,"溫州街１６巷","無電梯公寓",4.0,34.6,0.1055,0.0068,-0.013],[4590,1,-7.22,-0.1291,66.6,21.2,-0.079,303589,2768656,0,"泰順街２６巷","無電梯公寓",38.0,33.1,-0.1609,-0.1483,-0.0188],[4591,1,-7.19,-0.0807,68.0,21.2,-0.079,303590,2768656,0,"泰順街２６巷","無電梯公寓",38.0,38.8,-0.11,-0.0974,-0.0189],[4592,1,-8.07,0.2163,108.1,20.6,-0.078,303576,2768635,0,"泰順街３８巷","華廈(10層以下)",44.0,50.0,0.2415,0.2362,-0.0187],[4593,2,-5.4,-0.1213,70.2,20.6,-0.458,303499,2768514,0,"雲和街７５巷","無電梯公寓",39.0,27.6,-0.0778,-0.1097,-0.1093],[4594,2,-7.91,0.3915,107.6,19.8,-0.201,303587,2768570,0,"泰順街４０巷","無電梯公寓",42.0,43.7,0.3893,0.3605,-0.0479],[4595,1,-0.21,-0.0986,73.3,24.2,0.044,303545,2768748,0,"和平東路一段１８８巷","無電梯公寓",35.0,22.1,-0.1347,-0.1291,0.0106],[4596,1,-2.33,0.0592,77.0,23.4,0.11,303486,2768685,0,"泰順街１６巷","無電梯公寓",1.0,35.1,0.0009,0.031,0.0262],[4597,0,-3.97,0.3885,106.0,24.7,0.658,303777,2768668,0,"溫州街１６巷","無電梯公寓",15.0,36.8,0.2015,0.3316,0.1572],[4598,2,-2.83,-0.1246,67.8,22.1,-0.343,303542,2768447,0,"泰順街５０巷","無電梯公寓",24.0,32.4,-0.0987,-0.1061,-0.0818],[4599,2,-2.21,-0.0017,79.1,22.0,-0.373,303548,2768467,0,"雲和街","無電梯公寓",25.0,39.2,0.0464,0.0764,-0.0892],[4600,1,-1.42,0.0386,75.6,23.0,0.07,303490,2768665,1,"泰順街２６巷","無電梯公寓",42.0,60.5,-0.0153,0.1109,0.0167],[4601,1,-5.0,0.1009,86.5,22.9,-0.043,303591,2768712,0,"泰順街１６巷","無電梯公寓",42.0,39.8,0.0705,0.1117,-0.0102],[4602,2,-3.48,-0.0857,74.3,22.0,-0.36,303597,2768492,0,"泰順街４４巷","無電梯公寓",31.0,33.6,-0.0415,-0.0197,-0.0859],[4603,1,-7.44,0.1414,109.9,21.1,-0.083,303621,2768668,1,"泰順街２６巷","華廈(10層以下)",46.0,45.4,0.1768,0.2227,-0.0199],[4604,1,-5.06,0.03,90.8,21.5,-0.063,303674,2768699,0,"溫州街１６巷","華廈(10層以下)",43.0,44.1,0.0483,0.0578,-0.015],[4605,2,-2.17,-0.0307,80.1,22.1,-0.343,303544,2768446,1,"泰順街５０巷","無電梯公寓",25.0,32.4,0.0005,-0.002,-0.0819],[4606,1,-6.74,-0.0663,75.2,21.8,-0.066,303629,2768721,0,"泰順街","無電梯公寓",42.0,35.5,-0.0976,-0.0657,-0.0158],[4607,1,-3.68,-0.055,75.0,23.5,-0.017,303580,2768734,0,"泰順街２巷","無電梯公寓",22.0,36.0,-0.0878,-0.0877,-0.0041],[4608,1,-6.48,-0.0765,73.4,21.2,-0.078,303589,2768656,0,"泰順街２６巷","無電梯公寓",38.0,38.8,-0.0999,-0.0821,-0.0187],[4609,1,-2.47,0.1694,120.0,23.5,0.078,303534,2768712,0,"和平東路一段１８８巷","華廈(10層以下)",44.0,15.3,0.1316,0.0473,0.0186],[4610,1,-5.64,0.1182,91.1,21.1,-0.077,303626,2768686,0,"泰順街","無電梯公寓",2.0,24.4,0.1164,0.0408,-0.0185],[4611,2,-0.68,0.0235,106.7,23.0,-0.353,303565,2768445,0,"泰順街５０巷","華廈(10層以下)",44.0,13.1,0.0799,0.014,-0.0843],[4612,1,-5.6,-0.0697,76.5,22.7,-0.048,303611,2768729,0,"泰順街２巷","無電梯公寓",38.0,30.7,-0.1058,-0.0905,-0.0115],[4613,1,-6.5,-0.0435,77.6,21.2,-0.077,303588,2768658,0,"泰順街２６巷","無電梯公寓",38.0,34.2,-0.0695,-0.0515,-0.0184],[4614,1,-6.48,0.0037,79.6,21.2,-0.079,303590,2768656,0,"泰順街２６巷","無電梯公寓",38.0,38.8,-0.0196,-0.0017,-0.0189],[4615,0,-3.05,-0.0074,81.5,24.7,0.659,303777,2768668,0,"溫州街１６巷","無電梯公寓",15.0,36.8,-0.196,-0.048,0.1573],[4616,0,-0.36,0.4908,160.5,23.0,0.734,303695,2768858,0,"青田街","華廈(10層以下)",38.0,35.5,0.3371,0.2977,0.1753],[4617,2,-3.39,-0.0425,97.0,20.9,-0.363,303492,2768584,0,"泰順街４０巷","華廈(10層以下)",47.0,31.1,0.0202,-0.015,-0.0867],[4618,1,-5.58,-0.1224,93.6,20.4,-0.092,303601,2768625,0,"泰順街３８巷","華廈(10層以下)",43.0,15.9,-0.1175,-0.0944,-0.0219],[4619,2,-4.61,-0.0264,90.5,20.5,-0.263,303639,2768537,0,"泰順街","華廈(10層以下)",42.0,48.2,0.0275,-0.0777,-0.0627],[4620,2,-6.63,-0.174,71.1,20.1,-0.232,303587,2768556,0,"泰順街４０巷","無電梯公寓",42.0,40.0,-0.1722,-0.1811,-0.0554],[4621,2,-4.0,-0.0859,79.4,21.7,-0.354,303597,2768499,0,"泰順街４４巷","無電梯公寓",31.0,33.4,-0.0521,-0.0369,-0.0846],[4622,2,-3.21,-0.0129,87.7,21.7,-0.348,303534,2768453,0,"雲和街","無電梯公寓",41.0,31.6,0.0044,0.0075,-0.083],[4623,2,-3.78,-0.2311,68.4,22.0,-0.361,303597,2768492,0,"泰順街４４巷","無電梯公寓",31.0,33.6,-0.1943,-0.1858,-0.0862],[4624,1,-7.31,0.0987,95.1,21.0,-0.088,303643,2768652,0,"泰順街","無電梯公寓",40.0,31.5,0.0736,0.1151,-0.0209],[4625,1,-7.04,0.0314,91.3,21.3,-0.073,303633,2768709,1,"泰順街","無電梯公寓",37.0,24.8,-0.0003,0.0211,-0.0175],[4626,1,-7.55,-0.0754,83.6,20.8,-0.09,303626,2768651,0,"泰順街","無電梯公寓",42.0,22.6,-0.1063,-0.0482,-0.0215],[4627,1,-6.7,0.0605,90.0,21.8,-0.066,303630,2768722,0,"泰順街","無電梯公寓",42.0,35.5,0.0262,0.0573,-0.0158],[4628,2,-3.51,-0.0193,88.4,21.2,-0.377,303516,2768477,0,"雲和街","無電梯公寓",41.0,31.3,0.0166,-0.0127,-0.0902],[4629,0,-3.81,0.5147,136.5,23.5,0.744,303658,2768863,1,"青田街１２巷","無電梯公寓",2.0,34.8,0.3234,0.2726,0.1777],[4630,2,-2.15,-0.0021,84.6,22.0,-0.372,303548,2768466,0,"雲和街","無電梯公寓",25.0,42.0,0.0481,0.052,-0.089],[4631,2,-3.1,0.0207,104.9,20.9,-0.364,303493,2768584,0,"泰順街４０巷","華廈(10層以下)",47.0,31.1,0.0936,0.0202,-0.0869],[4632,0,-1.4,0.1773,98.7,26.3,0.645,303809,2768664,1,"溫州街１６巷","無電梯公寓",15.0,37.3,0.0045,0.0578,0.1541],[4633,2,-3.88,-0.1753,71.7,21.2,-0.366,303557,2768510,1,"泰順街４４巷","無電梯公寓",31.0,40.2,-0.1274,-0.135,-0.0875],[4634,2,-4.63,-0.0121,88.7,21.1,-0.324,303492,2768598,0,"泰順街３８巷","無電梯公寓",40.0,30.2,0.0152,-0.0295,-0.0773],[4635,2,-4.49,0.0557,92.3,20.3,-0.292,303533,2768572,0,"泰順街４０巷","無電梯公寓",11.0,27.9,0.0996,0.0818,-0.0697],[4636,0,-2.83,0.0232,85.1,24.7,0.662,303776,2768667,1,"溫州街１６巷","無電梯公寓",15.0,36.8,-0.1543,-0.0597,0.1581],[4637,2,-7.12,0.0057,94.2,20.4,-0.177,303534,2768604,1,"泰順街３８巷","無電梯公寓",56.0,16.0,-0.0209,-0.0741,-0.0424],[4638,2,1.37,-0.2701,57.4,25.9,-1.08,306104,2768019,0,"和平東路三段３０８巷","無電梯公寓",16.0,33.8,-0.0536,-0.0141,-0.258],[4639,2,16.44,-0.4201,51.4,39.7,-1.251,306218,2767913,1,"富陽街","無電梯公寓",37.0,35.6,-0.193,-0.0141,-0.2987],[4640,2,-12.72,-0.346,62.1,11.3,-1.237,306011,2768213,0,"安居街","華廈(10層以下)",33.0,35.4,-0.07,-0.021,-0.2956],[4641,2,-5.73,-0.1549,77.4,19.2,-0.748,305963,2768109,0,"樂業街１５９巷","華廈(10層以下)",34.0,27.6,0.0049,0.0663,-0.1786],[4642,2,-8.4,-0.3314,62.0,15.9,-0.888,305927,2768152,0,"安居街４６巷","華廈(10層以下)",38.0,39.3,-0.1403,-0.095,-0.2122],[4643,2,2.23,-0.3366,54.9,27.3,-0.939,306059,2768021,0,"和平東路三段３０８巷","無電梯公寓",16.0,30.6,-0.1559,-0.1191,-0.2242],[4644,2,3.37,-0.3034,56.0,30.3,-0.925,305882,2768034,1,"樂業街","無電梯公寓",32.0,32.9,-0.1389,-0.0377,-0.2209],[4645,2,-7.57,-0.2138,64.8,15.5,-1.223,306201,2768075,1,"富陽街","無電梯公寓",2.0,18.5,0.036,-0.0653,-0.2922],[4646,2,9.84,-0.4408,49.6,35.9,-0.889,306000,2767977,0,"和平東路三段３０８巷","無電梯公寓",36.0,33.3,-0.2885,-0.1597,-0.2124],[4647,2,20.4,-0.2262,63.7,44.7,-1.265,306148,2767897,0,"富陽街１５８巷","無電梯公寓",38.0,29.0,0.005,0.1715,-0.3021],[4648,2,-1.9,-0.264,58.8,23.2,-0.973,306082,2768045,0,"和平東路三段３０８巷","無電梯公寓",16.0,30.6,-0.0718,-0.0671,-0.2324],[4649,2,9.74,-0.3014,66.5,32.3,-1.224,306161,2767964,0,"臥龍街","華廈(10層以下)",39.0,34.5,-0.0343,0.0756,-0.2924],[4650,2,-14.33,-0.2539,58.9,11.4,-1.145,306024,2768185,0,"樂業街１５９巷","無電梯公寓",13.0,28.0,-0.0212,-0.0336,-0.2736],[4651,2,16.35,-0.1835,69.7,41.9,-1.071,305831,2767958,0,"安居街７５巷","無電梯公寓",18.0,21.5,0.0299,0.0357,-0.2558],[4652,2,18.05,-0.4069,58.4,40.1,-1.244,306239,2767905,1,"富陽街１５１巷","無電梯公寓",37.0,24.0,-0.1749,0.0027,-0.2972],[4653,2,-6.18,-0.442,52.7,18.2,-0.818,305901,2768128,0,"安居街","無電梯公寓",17.0,28.4,-0.2855,-0.1828,-0.1955],[4654,2,-2.49,-0.2063,81.0,21.3,-0.795,305896,2768100,0,"安居街","華廈(10層以下)",38.0,21.1,-0.033,0.0543,-0.1898],[4655,2,-3.33,0.0771,84.1,22.5,-0.73,305953,2768083,0,"樂業街１５９巷","無電梯公寓",37.0,42.7,0.2097,0.3009,-0.1745],[4656,2,-4.04,-0.2204,73.9,19.2,-0.817,306038,2768090,1,"樂業街１６９巷","華廈(10層以下)",36.0,40.2,-0.0308,0.0515,-0.1951],[4657,2,-2.11,-0.4916,50.8,21.1,-1.227,306176,2768033,0,"富陽街","無電梯公寓",27.0,29.5,-0.242,-0.1394,-0.2931],[4658,2,-1.42,-0.2924,70.3,22.5,-0.757,305925,2768083,0,"樂業街１５９巷","華廈(10層以下)",34.0,32.5,-0.1193,-0.0532,-0.1808],[4659,2,19.15,-0.1316,72.1,44.8,-1.077,305821,2767934,0,"臥龍街１９５巷","無電梯公寓",18.0,24.7,0.0852,0.097,-0.2574],[4660,2,-0.55,-0.3261,62.3,25.4,-0.727,305948,2768060,0,"樂業街１５９巷","無電梯公寓",37.0,19.9,-0.2038,-0.0608,-0.1737],[4661,2,-3.33,-0.4349,55.0,19.1,-1.213,306223,2768039,0,"和平東路三段３４６巷","無電梯公寓",24.0,26.6,-0.1913,-0.1057,-0.2898],[4662,2,-9.73,-0.2794,71.5,12.7,-1.256,305974,2768229,0,"安居街８巷","華廈(10層以下)",37.0,35.7,0.0034,0.0669,-0.3],[4663,2,10.8,-0.3812,56.3,35.0,-0.94,306037,2767975,0,"臥龍街","無電梯公寓",16.0,29.3,-0.1976,-0.13,-0.2246],[4664,2,-2.7,-0.2314,71.7,20.9,-0.801,306027,2768078,0,"樂業街１６９巷","華廈(10層以下)",36.0,45.8,-0.0473,0.0198,-0.1912],[4665,2,16.05,-0.0688,79.0,41.9,-1.072,305833,2767957,0,"安居街７５巷","無電梯公寓",18.0,21.5,0.1391,0.1418,-0.256],[4666,2,-11.14,-0.2419,64.2,13.9,-1.02,305998,2768162,0,"樂業街１５９巷","無電梯公寓",13.0,28.0,-0.0349,-0.0187,-0.2437],[4667,2,-2.87,-0.3887,57.5,20.8,-1.219,306169,2768036,0,"富陽街","無電梯公寓",27.0,26.8,-0.1469,-0.0634,-0.2912],[4668,2,1.23,-0.2308,67.3,24.5,-1.202,306151,2768016,0,"和平東路三段３０８巷","無電梯公寓",16.0,26.7,0.0139,0.0297,-0.287],[4669,2,-3.78,-0.2688,70.6,22.5,-0.733,305951,2768081,0,"樂業街１５９巷","華廈(10層以下)",37.0,55.3,-0.0862,-0.0118,-0.1751],[4670,2,14.22,-0.3644,59.8,36.9,-1.228,306221,2767929,0,"臥龍街","無電梯公寓",37.0,29.4,-0.1362,0.0315,-0.2933],[4671,2,-14.63,-0.2488,68.7,10.5,-1.102,306119,2768155,0,"安居街９巷","無電梯公寓",31.0,18.9,-0.0375,-0.0237,-0.2633],[4672,2,-15.58,-0.3484,58.3,9.6,-1.207,306070,2768198,0,"安居街９巷","無電梯公寓",24.0,30.9,-0.1041,-0.0586,-0.2884],[4673,2,-3.39,-0.1672,78.4,20.3,-0.811,306035,2768083,0,"樂業街１６９巷","華廈(10層以下)",36.0,40.2,0.018,0.0875,-0.1937],[4674,2,0.59,-0.3123,60.4,25.6,-0.739,305965,2768055,0,"樂業街１６９巷","無電梯公寓",14.0,26.5,-0.1741,-0.0648,-0.1766],[4675,2,6.21,-0.3193,61.1,29.9,-1.239,306173,2767977,0,"富陽街","無電梯公寓",39.0,33.7,-0.0824,0.081,-0.296],[4676,2,-4.88,-0.2484,79.0,19.2,-0.748,305962,2768110,0,"樂業街１５９巷","華廈(10層以下)",34.0,31.2,-0.0864,-0.0272,-0.1786],[4677,2,17.66,-0.389,55.3,43.8,-1.092,305864,2767948,0,"安居街７５巷","無電梯公寓",36.0,46.1,-0.1839,-0.0687,-0.2609],[4678,2,9.44,-0.4707,57.3,32.6,-1.239,306189,2767959,0,"臥龍街","無電梯公寓",34.0,25.5,-0.2379,-0.1125,-0.2959],[4679,2,-3.59,-0.174,76.1,19.1,-1.213,306222,2768040,0,"和平東路三段３４６巷","無電梯公寓",24.0,26.6,0.0609,0.1287,-0.2897],[4680,2,-2.87,-0.4403,57.5,20.8,-1.219,306169,2768037,0,"富陽街","無電梯公寓",27.0,26.8,-0.2004,-0.1316,-0.2912],[4681,2,-13.01,-0.1656,73.2,11.8,-1.072,306046,2768166,1,"樂業街１５９巷","無電梯公寓",13.0,27.6,0.0533,0.0384,-0.256],[4682,2,10.72,-0.055,82.0,35.0,-0.941,306037,2767975,0,"臥龍街","無電梯公寓",16.0,28.9,0.1286,0.1811,-0.2248],[4683,2,1.78,0.0278,89.0,25.3,-1.131,306122,2768016,0,"和平東路三段３０８巷","無電梯公寓",16.0,31.7,0.2556,0.29,-0.2702],[4684,2,-10.69,-0.2109,69.7,14.0,-0.979,306052,2768138,0,"樂業街１６９巷","無電梯公寓",15.0,32.3,-0.0169,-0.0156,-0.2339],[4685,2,10.73,-0.0549,81.8,35.0,-0.939,306036,2767975,0,"臥龍街","無電梯公寓",16.0,29.3,0.1283,0.18,-0.2243],[4686,2,-12.18,-0.2339,68.2,12.4,-1.066,306068,2768152,0,"樂業街１６９巷","無電梯公寓",15.0,32.3,-0.0192,-0.0202,-0.2547],[4687,2,10.85,-0.2798,65.3,35.0,-0.941,306037,2767975,0,"臥龍街","無電梯公寓",16.0,30.7,-0.0985,-0.0423,-0.2248],[4688,2,9.16,-0.3093,67.9,32.3,-1.24,306187,2767960,0,"臥龍街","無電梯公寓",34.0,24.4,-0.0791,0.0509,-0.2961],[4689,2,20.46,-0.3661,57.3,43.6,-1.273,306158,2767901,0,"富陽街１５２巷","無電梯公寓",37.0,49.7,-0.1227,0.0403,-0.3041],[4690,2,-12.76,-0.4271,63.9,12.7,-1.148,305983,2768186,0,"安居街","華廈(10層以下)",33.0,58.4,-0.1475,-0.0657,-0.2741],[4691,2,-0.69,-0.1843,72.3,24.7,-0.794,306003,2768053,0,"樂業街１６９巷","無電梯公寓",27.0,31.4,-0.0411,0.0428,-0.1898],[4692,2,-11.47,-0.2535,67.1,13.4,-1.002,306033,2768153,0,"樂業街１５９巷","無電梯公寓",13.0,27.6,-0.052,-0.055,-0.2394],[4693,2,21.16,-0.3561,64.3,44.2,-1.292,306180,2767892,0,"富陽街１５２巷","無電梯公寓",37.0,26.4,-0.1173,0.0359,-0.3087],[4694,2,-1.14,-0.5499,52.2,20.1,-1.13,306277,2768034,0,"和平東路三段","無電梯公寓",14.0,24.9,-0.335,-0.2461,-0.2699],[4695,2,-3.12,-0.1567,74.6,21.8,-0.771,305997,2768076,1,"樂業街１６９巷","無電梯公寓",14.0,26.2,-0.0118,0.0622,-0.1841],[4696,2,0.55,-0.262,68.0,25.3,-0.74,305969,2768058,0,"樂業街１６９巷","無電梯公寓",14.0,26.5,-0.1154,0.0328,-0.1767],[4697,2,2.69,-0.2686,68.9,27.8,-0.781,305985,2768035,0,"樂業街１６９巷","無電梯公寓",27.0,27.3,-0.1224,0.0271,-0.1866],[4698,2,-10.65,-0.0814,84.3,12.7,-1.103,306137,2768119,0,"和平東路三段３０８巷","無電梯公寓",4.0,19.0,0.158,-0.0161,-0.2634],[4699,2,-9.49,-0.3389,63.0,12.7,-1.259,305973,2768232,0,"安居街８巷","華廈(10層以下)",37.0,67.7,-0.0401,0.0536,-0.3007],[4700,2,-1.47,-0.4174,68.2,22.4,-0.801,305894,2768092,0,"安居街","華廈(10層以下)",38.0,29.4,-0.2368,-0.113,-0.1913],[4701,2,15.8,-0.2455,71.0,38.8,-1.256,306176,2767925,0,"臥龍街","無電梯公寓",38.0,32.4,-0.0013,0.1282,-0.2999],[4702,2,1.63,-0.39,61.7,24.5,-1.203,306151,2768015,0,"和平東路三段３０８巷","無電梯公寓",16.0,26.7,-0.1395,-0.1648,-0.2873],[4703,2,16.97,-0.2865,70.4,39.3,-1.249,306218,2767915,0,"富陽街","無電梯公寓",37.0,25.8,-0.0484,0.085,-0.2983],[4704,2,12.63,-0.3179,64.3,37.9,-1.089,305857,2767988,0,"臥龍街１９５巷","無電梯公寓",14.0,24.3,-0.0912,-0.0295,-0.2601],[4705,2,23.64,-0.3247,65.7,49.0,-1.088,305834,2767909,1,"臥龍街","無電梯公寓",15.0,20.2,-0.1046,-0.0153,-0.2598],[4706,2,-8.41,-0.319,63.5,16.0,-0.876,306036,2768122,0,"樂業街１６９巷","無電梯公寓",15.0,32.3,-0.1393,-0.1102,-0.2092],[4707,2,-11.99,0.4625,146.7,11.3,-1.124,306151,2768132,0,"和平東路三段３０８巷","無電梯公寓",4.0,16.2,0.7066,0.5137,-0.2685],[4708,2,-7.19,-0.3303,64.0,17.1,-0.835,305909,2768138,0,"安居街","無電梯公寓",17.0,28.4,-0.1694,-0.0256,-0.1993],[4709,1,5.19,0.0442,85.1,29.0,-0.118,305234,2768974,1,"四維路１７６巷","華廈(10層以下)",26.0,48.9,0.0633,0.0354,-0.0283],[4710,1,2.25,-0.0147,85.2,26.9,-0.172,305533,2768912,0,"安和路二段１８１巷","華廈(10層以下)",42.0,40.3,-0.001,-0.0181,-0.0411],[4711,1,6.15,0.0427,97.6,30.0,-0.014,305279,2768950,0,"四維路１８２巷","華廈(10層以下)",34.0,34.8,0.0395,0.0198,-0.0035],[4712,2,3.9,0.2133,98.5,27.4,-0.633,305227,2768796,1,"四維路２０８巷","無電梯公寓",1.0,31.5,0.3421,0.1226,-0.1511],[4713,2,5.2,0.0615,98.9,28.4,-0.394,305215,2768935,0,"四維路１８２巷","華廈(10層以下)",40.0,36.9,0.1423,0.0665,-0.0941],[4714,1,5.02,0.0561,93.5,29.4,0.127,305296,2769003,0,"四維路１７０巷","華廈(10層以下)",39.0,49.9,0.0143,-0.0466,0.0302],[4715,1,6.57,0.0071,90.4,29.5,-0.021,305253,2768964,0,"四維路１７６巷","華廈(10層以下)",14.0,40.0,0.0172,0.0523,-0.005],[4716,2,3.66,-0.3352,71.4,27.8,-0.508,305259,2768826,1,"四維路２０８巷","華廈(10層以下)",39.0,33.6,-0.229,-0.2394,-0.1213],[4717,2,5.18,0.0769,107.9,29.9,-0.192,305330,2768720,0,"敦化南路二段","華廈(10層以下)",38.0,34.0,0.1076,0.0835,-0.0458],[4718,1,-6.58,-0.0258,89.3,18.0,0.013,305034,2769952,0,"復興南路一段２５３巷","華廈(10層以下)",48.0,26.3,-0.0558,-0.0677,0.0032],[4719,2,-0.85,-0.0177,81.2,24.5,-0.413,305164,2770019,0,"大安路一段１５７巷","華廈(10層以下)",35.0,45.3,0.0723,-0.0185,-0.0985],[4720,2,4.06,0.0157,82.5,27.6,-0.372,305247,2769996,0,"四維路６巷","無電梯公寓",40.0,24.1,0.0764,0.1814,-0.0888],[4721,1,-4.03,-0.1041,85.8,18.3,-0.046,305057,2769939,0,"大安路一段１７６巷","無電梯公寓",30.0,19.4,-0.0691,-0.051,-0.011],[4722,1,2.86,0.112,87.5,28.3,-0.047,305282,2769933,0,"四維路２２巷","無電梯公寓",18.0,38.3,0.0907,-0.0201,-0.0112],[4723,0,0.48,0.1174,93.5,25.7,0.143,305185,2769841,0,"四維路４４巷","無電梯公寓",40.0,30.9,0.0322,0.0018,0.0343],[4724,2,5.64,0.2735,105.8,26.8,-0.362,305217,2769997,0,"仁愛路四段４８巷","無電梯公寓",1.0,33.1,0.3689,-0.1484,-0.0864],[4725,2,1.42,0.1819,102.1,24.2,-0.583,305166,2770054,0,"仁愛路四段","華廈(10層以下)",6.0,53.9,0.3339,-0.2144,-0.1394],[4726,2,0.67,0.2693,111.3,23.5,-0.659,305156,2770058,0,"仁愛路四段","華廈(10層以下)",6.0,53.9,0.4393,-0.0691,-0.1574],[4727,1,-1.86,0.0533,101.6,19.9,-0.094,305085,2769914,0,"大安路一段","華廈(10層以下)",1.0,37.9,0.0868,0.0478,-0.0223],[4728,2,-0.11,0.035,97.0,24.5,-0.404,305164,2770017,0,"大安路一段１５７巷","華廈(10層以下)",35.0,45.3,0.1262,0.0548,-0.0966],[4729,1,-4.8,-0.0317,94.1,18.1,-0.059,305050,2769950,0,"復興南路一段２５３巷","華廈(10層以下)",26.0,40.0,-0.023,-0.0394,-0.014],[4730,1,-2.53,-0.1098,81.9,19.5,-0.142,305083,2769950,0,"大安路一段","華廈(10層以下)",3.0,50.0,-0.0622,-0.1537,-0.034],[4731,1,-4.01,0.095,105.4,17.3,-0.014,304986,2770150,1,"仁愛路四段２７巷","華廈(10層以下)",18.0,41.3,0.0874,-0.0537,-0.0034],[4732,1,1.75,0.0528,105.0,25.3,-0.114,305163,2769919,0,"大安路一段１７５巷","華廈(10層以下)",28.0,36.8,0.0871,-0.0099,-0.0273],[4733,2,-0.88,0.2952,128.3,26.2,-0.21,305199,2769971,0,"仁愛路四段４８巷","無電梯公寓",44.0,14.4,0.2975,0.2976,-0.0501],[4734,0,4.17,0.5209,127.1,26.4,0.15,303858,2770242,0,"新生南路一段１１９巷","無電梯公寓",2.0,33.0,0.4448,0.1833,0.0359],[4735,1,3.98,0.172,101.2,22.9,0.062,303870,2770397,0,"新生南路一段１０３巷","華廈(10層以下)",4.0,43.5,0.1504,0.0459,0.0148],[4736,1,7.24,0.3134,102.4,31.3,-0.112,304063,2770269,0,"建國南路一段２１２巷","無電梯公寓",1.0,32.2,0.307,0.1623,-0.0267],[4737,1,7.53,0.2774,115.1,29.2,0.006,304023,2770351,0,"濟南路三段","華廈(10層以下)",38.0,54.7,0.2714,0.2425,0.0014],[4738,2,9.54,0.1219,106.9,31.8,-0.447,304198,2770293,0,"建國南路一段２１２巷","華廈(10層以下)",16.0,27.4,0.2284,0.1113,-0.1068],[4739,0,3.79,0.049,104.5,28.5,0.141,303953,2770228,0,"新生南路一段１１９巷","華廈(10層以下)",45.0,43.0,0.0203,0.0376,0.0337],[4740,1,2.57,0.37,141.1,22.8,0.061,303867,2770399,0,"新生南路一段１０３巷","華廈(10層以下)",4.0,46.6,0.3749,0.2754,0.0147],[4741,0,5.42,0.5029,132.8,28.0,0.171,303918,2770228,0,"新生南路一段１１９巷","無電梯公寓",15.0,34.3,0.4296,0.2773,0.0409],[4742,0,5.53,0.0197,82.3,28.0,0.173,303918,2770227,0,"新生南路一段１１９巷","無電梯公寓",15.0,34.3,-0.0569,-0.2018,0.0414],[4743,2,7.26,-0.0633,82.8,29.6,-0.371,304163,2770346,0,"濟南路三段","華廈(10層以下)",36.0,50.7,0.0165,0.0013,-0.0886],[4744,1,7.16,0.2112,122.9,29.2,0.01,304021,2770352,0,"濟南路三段","華廈(10層以下)",38.0,24.4,0.1955,0.1599,0.0025],[4745,1,7.33,0.1398,111.5,29.3,0.002,304023,2770345,0,"濟南路三段","華廈(10層以下)",38.0,30.3,0.1283,0.0948,0.0004],[4746,0,5.24,0.1077,92.6,26.4,0.151,303857,2770241,0,"新生南路一段１１９巷","無電梯公寓",2.0,28.6,0.0376,-0.196,0.036],[4747,1,3.22,0.1616,98.0,25.7,0.088,303871,2770304,0,"仁愛路三段５巷","無電梯公寓",42.0,35.5,0.0827,0.1039,0.021],[4748,1,7.86,-0.0009,88.0,30.2,-0.065,304040,2770315,0,"濟南路三段","華廈(10層以下)",39.0,55.7,0.0031,-0.0131,-0.0156],[4749,1,6.24,0.0136,81.4,29.5,0.089,304015,2770213,1,"仁愛路三段５巷","無電梯公寓",1.0,33.0,-0.0349,-0.1802,0.0213],[4750,0,5.2,0.4411,122.1,26.6,0.144,303884,2770264,0,"仁愛路三段５巷","無電梯公寓",1.0,40.5,0.3761,0.1192,0.0343],[4751,2,9.13,0.2254,119.2,31.8,-0.449,304198,2770295,0,"建國南路一段２１２巷","華廈(10層以下)",16.0,27.4,0.3295,0.2058,-0.1073],[4752,2,6.37,-0.1586,86.4,29.0,-0.323,304141,2770357,0,"濟南路三段","華廈(10層以下)",36.0,22.9,-0.1066,-0.1401,-0.0772],[4753,0,4.95,0.1023,104.4,26.6,0.566,303904,2770067,0,"仁愛路三段","華廈(10層以下)",15.0,35.3,-0.0423,-0.0337,0.1353],[4754,1,8.67,-0.0231,86.3,29.5,0.025,304003,2770317,0,"濟南路三段","華廈(10層以下)",13.0,51.0,-0.0251,-0.0921,0.0059],[4755,1,1.54,-0.0244,86.1,24.1,0.099,303810,2770267,0,"仁愛路三段５巷","無電梯公寓",42.0,26.1,-0.1205,-0.0739,0.0237],[4756,1,8.19,0.1986,98.7,31.7,0.028,304057,2770188,0,"仁愛路三段５巷","無電梯公寓",1.0,42.2,0.1646,0.0049,0.0067],[4757,2,4.21,0.0573,93.3,28.1,-0.183,304093,2770384,0,"新生南路一段１０３巷","無電梯公寓",32.0,32.7,0.0427,-0.0177,-0.0436],[4758,2,8.45,-0.1089,84.6,30.8,-0.457,304202,2770319,0,"濟南路三段","華廈(10層以下)",20.0,45.5,-0.0069,-0.0714,-0.1092],[4759,1,7.58,0.0816,95.1,30.3,0.029,304027,2770250,0,"仁愛路三段３１巷","華廈(10層以下)",43.0,68.9,0.0648,0.0288,0.007],[4760,0,6.62,0.1535,116.4,28.8,0.188,303945,2770192,0,"仁愛路三段５巷","華廈(10層以下)",34.0,35.6,0.093,0.0311,0.045],[4761,0,6.48,0.2396,128.5,28.8,0.168,303949,2770204,0,"仁愛路三段５巷","華廈(10層以下)",37.0,33.6,0.1808,0.1327,0.0402],[4762,1,5.89,0.1445,88.1,26.9,0.105,303905,2770304,0,"仁愛路三段５巷","無電梯公寓",42.0,71.5,0.0712,0.0455,0.0251],[4763,1,5.22,0.4542,130.4,27.1,0.134,303908,2770285,0,"仁愛路三段５巷","無電梯公寓",9.0,42.1,0.3851,0.1647,0.0319],[4764,1,0.64,0.1201,116.5,22.5,0.06,303883,2770425,0,"新生南路一段９７巷","華廈(10層以下)",45.0,59.9,0.0998,0.0738,0.0143],[4765,1,6.42,0.0036,92.7,25.3,0.033,304025,2770454,0,"新生南路一段９７巷","華廈(10層以下)",6.0,56.1,0.0051,0.0664,0.008],[4766,2,2.39,0.0669,111.5,26.6,-0.216,304112,2770403,0,"新生南路一段１０３巷","華廈(10層以下)",43.0,48.3,0.1201,-0.0155,-0.0516],[4767,1,7.44,0.2187,109.5,30.4,0.024,304021,2770268,0,"建國南路一段２１２巷","無電梯公寓",2.0,27.9,0.1935,0.0313,0.0057],[4768,2,6.89,-0.183,83.0,29.4,-0.399,304178,2770349,0,"濟南路三段","華廈(10層以下)",36.0,40.7,-0.0984,-0.172,-0.0953],[4769,1,8.18,0.1083,97.9,31.3,-0.116,304064,2770270,0,"建國南路一段２１２巷","無電梯公寓",1.0,27.4,0.1157,-0.0525,-0.0278],[4770,1,5.18,0.1747,108.8,25.6,0.061,303994,2770396,0,"新生南路一段１０３巷","華廈(10層以下)",33.0,62.9,0.1577,0.0916,0.0147],[4771,0,0.8,0.5144,147.2,26.6,0.717,303901,2770028,0,"新生南路一段１３３巷","無電梯公寓",55.0,32.3,0.2694,0.2327,0.1712],[4772,0,-2.52,0.3402,104.5,23.1,0.533,304581,2769136,0,"瑞安街２０８巷","無電梯公寓",4.0,30.0,0.1803,0.1591,0.1274],[4773,0,-0.77,0.1247,103.0,23.0,0.464,304567,2769119,1,"瑞安街２０８巷","華廈(10層以下)",40.0,42.8,0.0028,0.0608,0.1109],[4774,1,11.23,-0.0625,82.0,34.3,-0.101,304444,2769264,0,"信義路三段１３４巷","華廈(10層以下)",40.0,51.9,-0.0477,-0.0646,-0.0242],[4775,0,0.8,0.1443,92.3,25.1,0.19,304618,2769257,0,"瑞安街２０８巷","無電梯公寓",14.0,35.6,0.0657,-0.0762,0.0454],[4776,1,9.23,-0.1789,80.0,32.5,-0.026,304461,2769298,0,"信義路三段１３４巷","華廈(10層以下)",40.0,33.7,-0.1923,-0.1407,-0.0062],[4777,0,-0.78,0.1137,96.7,24.3,0.566,304577,2769167,0,"瑞安街２０８巷","無電梯公寓",12.0,29.8,-0.059,-0.0688,0.1351],[4778,0,-0.39,-0.1959,73.5,26.4,0.45,304565,2769232,1,"瑞安街２０８巷","無電梯公寓",40.0,54.4,-0.3975,-0.3396,0.1074],[4779,0,2.62,0.6469,168.3,26.0,0.313,304571,2769284,0,"瑞安街２０８巷","無電梯公寓",3.0,26.3,0.5505,0.2304,0.0749],[4780,0,-0.65,0.0849,96.1,26.0,0.473,304574,2769219,0,"瑞安街２０８巷","無電梯公寓",56.0,31.2,-0.0937,-0.0663,0.113],[4781,2,-9.06,-0.2815,57.3,13.3,-0.206,306171,2769241,0,"光復南路６９２巷","無電梯公寓",38.0,40.0,-0.2619,-0.1248,-0.0492],[4782,2,-10.38,-0.2679,59.2,12.7,-0.365,306124,2769153,0,"臨江街４０巷","無電梯公寓",31.0,33.3,-0.2006,-0.0957,-0.0872],[4783,2,-7.34,0.1821,97.3,13.5,-0.233,306172,2769257,0,"光復南路６９２巷","無電梯公寓",3.0,18.3,0.2255,0.2273,-0.0557],[4784,2,-14.87,-0.2617,58.3,12.4,-0.665,306042,2769115,0,"通化街１２３巷","無電梯公寓",32.0,33.6,-0.1537,-0.1477,-0.1589],[4785,2,-7.4,-0.1459,66.7,13.4,-0.22,306170,2769248,0,"光復南路６９２巷","無電梯公寓",3.0,30.0,-0.1023,-0.1012,-0.0526],[4786,2,-2.69,-0.3699,60.8,11.9,-0.36,306064,2769237,0,"通化街５７巷","透天厝",40.0,37.0,-0.3416,-0.2338,-0.086],[4787,2,-13.88,-0.2314,58.2,14.0,-0.653,305943,2769039,0,"通化街１６５巷","無電梯公寓",38.0,40.6,-0.1268,-0.0812,-0.156],[4788,2,-7.42,-0.0661,73.9,13.4,-0.221,306168,2769248,0,"光復南路６９２巷","無電梯公寓",3.0,25.2,-0.0246,-0.0207,-0.0528],[4789,1,-8.02,-0.0265,78.7,13.9,-0.037,306189,2769196,0,"光復南路６９２巷","無電梯公寓",6.0,16.5,-0.0283,0.0674,-0.0089],[4790,2,-1.5,-0.3655,63.9,12.0,-0.379,306062,2769230,1,"通化街５７巷","透天厝",37.0,40.7,-0.3181,-0.1915,-0.0906],[4791,2,-11.74,-0.3553,57.8,12.9,-0.67,305947,2769161,0,"通化街１０１巷","無電梯公寓",29.0,30.8,-0.2442,-0.2101,-0.1601],[4792,2,-8.82,-0.2333,71.0,12.9,-0.293,306140,2769234,0,"通化街３９巷","無電梯公寓",37.0,18.9,-0.1927,-0.048,-0.0701],[4793,2,-3.18,-0.3207,68.3,12.1,-0.533,306075,2769156,1,"通化街１０１巷","透天厝",41.0,36.6,-0.2388,-0.1361,-0.1274],[4794,2,-14.25,-0.1447,71.3,12.2,-0.636,306053,2769133,0,"通化街１０１巷","無電梯公寓",34.0,31.3,-0.0402,-0.0276,-0.1519],[4795,2,-12.34,0.0677,93.2,12.8,-0.683,305965,2769130,1,"通化街１２３巷","無電梯公寓",14.0,13.7,0.1876,0.0876,-0.1631],[4796,2,-10.86,-0.2555,63.5,14.6,-0.654,305934,2769001,0,"通化街１７１巷","無電梯公寓",6.0,24.9,-0.1298,-0.1976,-0.1563],[4797,1,-6.84,-0.0688,82.6,13.5,-0.125,306186,2769226,0,"光復南路６９２巷","無電梯公寓",2.0,25.4,-0.0458,0.0066,-0.0298],[4798,2,-11.88,0.3312,121.3,14.0,-0.672,305972,2769015,0,"通化街３９巷","無電梯公寓",2.0,20.7,0.4652,0.3239,-0.1605],[4799,2,-1.78,-0.2399,77.9,12.9,-0.279,306141,2769226,0,"通化街３９巷","透天厝",43.0,38.5,-0.2279,-0.0992,-0.0667],[4800,2,-6.33,-0.1385,77.9,13.6,-0.246,306171,2769265,0,"光復南路６９２巷","無電梯公寓",6.0,24.2,-0.0921,-0.0649,-0.0588],[4801,1,-6.75,-0.1775,73.2,14.6,0.002,306207,2769167,0,"臨江街","無電梯公寓",4.0,28.5,-0.1802,-0.0495,0.0004],[4802,1,-6.37,-0.123,78.0,15.1,-0.017,306232,2769165,0,"光復南路","無電梯公寓",4.0,26.9,-0.1238,0.0241,-0.004],[4803,2,-6.63,-0.0906,80.0,13.4,-0.221,306169,2769248,0,"光復南路６９２巷","無電梯公寓",3.0,30.0,-0.0447,-0.0414,-0.0529],[4804,2,-10.69,-0.0674,80.6,14.6,-0.758,305976,2768932,0,"通化街１７５巷","無電梯公寓",16.0,28.8,0.0728,0.0108,-0.181],[4805,2,-11.63,-0.1588,88.0,12.6,-0.685,305996,2769129,0,"通化街３９巷","華廈(10層以下)",36.0,26.9,-0.0137,-0.033,-0.1637],[4806,2,-11.45,-0.274,67.0,14.2,-0.778,306001,2768920,0,"通化街１７１巷","無電梯公寓",24.0,27.6,-0.1359,-0.1946,-0.1859],[4807,2,-11.11,-0.0628,80.8,14.6,-0.688,305969,2768991,0,"通化街１７１巷","無電梯公寓",6.0,25.1,0.0713,-0.035,-0.1643],[4808,2,-13.71,-0.091,76.6,13.2,-0.662,305969,2769068,0,"通化街１４３巷","無電梯公寓",38.0,39.2,0.0175,0.066,-0.1582],[4809,2,-11.02,0.0148,103.7,14.1,-0.717,306001,2768974,0,"通化街１７１巷","華廈(10層以下)",38.0,28.9,0.1701,0.1474,-0.1714],[4810,2,-8.5,-0.1368,95.2,13.6,-0.486,306154,2769094,1,"基隆路二段１３２巷","華廈(10層以下)",43.0,12.7,-0.0075,0.0744,-0.1161],[4811,2,-10.92,-0.1644,84.5,14.1,-0.72,306000,2768970,0,"通化街１７１巷","華廈(10層以下)",38.0,34.1,-0.0056,-0.0004,-0.1719],[4812,2,-12.12,-0.1863,73.7,13.4,-0.68,305943,2769116,0,"通化街１２３巷","無電梯公寓",24.0,25.6,-0.0742,-0.0994,-0.1624],[4813,1,-7.1,-0.0711,86.6,13.8,-0.038,306185,2769195,0,"光復南路６９２巷","無電梯公寓",6.0,16.5,-0.0586,0.0201,-0.009],[4814,2,-12.58,-0.2664,67.1,13.5,-0.656,305975,2769034,0,"通化街１６５巷","無電梯公寓",13.0,28.3,-0.1354,-0.1926,-0.1567],[4815,2,-12.11,-0.1294,77.6,12.8,-0.683,305971,2769128,0,"通化街１２３巷","無電梯公寓",17.0,28.7,0.0008,-0.0192,-0.1632],[4816,2,-7.05,-0.3908,62.7,12.8,-0.651,305986,2769053,0,"通化街３９巷","透天厝",43.0,49.4,-0.2979,-0.2039,-0.1554],[4817,2,-12.68,-0.1183,78.3,13.5,-0.656,305974,2769033,0,"通化街１６５巷","無電梯公寓",13.0,26.2,0.0138,-0.0598,-0.1566],[4818,2,-10.58,-0.1768,85.3,14.3,-0.702,305990,2768985,0,"通化街１７１巷","華廈(10層以下)",38.0,32.6,-0.0125,0.0009,-0.1676],[4819,2,-11.06,-0.2656,69.4,12.4,-0.361,306119,2769196,0,"臨江街","無電梯公寓",66.0,17.3,-0.2245,0.038,-0.0861],[4820,0,-1.69,-0.0719,74.8,23.2,0.387,303243,2769118,0,"潮州街１０７巷","無電梯公寓",1.0,26.1,-0.186,-0.2085,0.0925],[4821,0,-3.19,0.2406,94.9,23.5,0.42,303268,2769082,1,"金山南路二段１５９巷","無電梯公寓",1.0,26.8,0.1141,0.0627,0.1004],[4822,0,-1.19,0.4259,128.4,23.3,0.578,303367,2769087,0,"麗水街２１巷","華廈(10層以下)",2.0,35.8,0.2999,0.2842,0.138],[4823,0,-2.09,0.3133,126.5,25.1,0.437,303140,2769059,0,"金山南路二段","華廈(10層以下)",44.0,41.1,0.2036,0.1352,0.1044],[4824,0,1.92,0.0944,83.6,27.6,0.394,303134,2768918,1,"金山南路二段２３１巷","無電梯公寓",37.0,36.8,-0.0609,-0.0617,0.094],[4825,0,-1.03,0.7246,151.5,24.9,0.487,303202,2769077,0,"潮州街","無電梯公寓",2.0,31.9,0.5803,0.4928,0.1163],[4826,0,0.28,0.156,108.0,25.1,0.456,303143,2769058,0,"金山南路二段","華廈(10層以下)",44.0,23.6,0.018,0.0092,0.1088],[4827,0,-2.65,0.0753,86.1,22.4,0.369,303303,2769151,1,"金山南路二段１４１巷","無電梯公寓",18.0,34.5,-0.0485,-0.0314,0.0881],[4828,0,-3.95,0.1778,96.4,23.0,0.405,303268,2769100,0,"金山南路二段１５９巷","無電梯公寓",40.0,34.1,0.0366,0.0148,0.0967],[4829,0,-3.48,0.162,97.8,23.2,0.592,303372,2769097,0,"麗水街２１巷","無電梯公寓",36.0,26.3,-0.0243,-0.0469,0.1413],[4830,0,-1.63,0.3098,131.0,23.8,0.407,303241,2769100,0,"金山南路二段１５９巷","華廈(10層以下)",48.0,26.3,0.2002,0.1596,0.0972],[4831,0,-3.46,0.015,85.9,24.1,0.454,303296,2769061,1,"潮州街","無電梯公寓",34.0,20.6,-0.1331,-0.1769,0.1085],[4832,0,-2.94,0.0571,88.8,23.2,0.36,303228,2769141,1,"金山南路二段１４１巷","無電梯公寓",37.0,25.9,-0.0782,-0.0824,0.086],[4833,0,-0.31,0.0515,86.2,24.2,0.403,303176,2769097,0,"金山南路二段１５９巷","無電梯公寓",1.0,22.9,-0.0693,-0.0904,0.0962],[4834,0,0.77,0.1305,99.2,24.3,0.506,303020,2768977,1,"金山南路二段１９２巷","無電梯公寓",43.0,23.9,-0.0576,-0.0727,0.1208],[4835,0,-1.92,0.1504,89.8,22.4,0.385,303315,2769148,0,"金山南路二段１４１巷","無電梯公寓",1.0,36.2,0.0367,0.0705,0.0919],[4836,0,1.62,0.0629,83.4,25.8,0.561,303144,2769041,0,"金山南路二段１８５巷","無電梯公寓",2.0,36.0,-0.0974,-0.0523,0.1339],[4837,0,-4.22,0.1598,95.9,23.0,0.413,303275,2769100,0,"金山南路二段１５９巷","無電梯公寓",40.0,34.1,0.0101,-0.0213,0.0986],[4838,0,-0.96,0.0409,83.2,22.9,0.528,303350,2769089,0,"麗水街２１巷","華廈(10層以下)",14.0,64.8,-0.069,-0.0651,0.1262],[4839,0,-1.35,0.0511,86.4,24.4,0.457,303200,2769094,0,"金山南路二段１５９巷","無電梯公寓",15.0,28.9,-0.095,-0.1308,0.1093],[4840,0,-4.45,0.2168,111.0,24.3,0.524,303347,2769026,0,"潮州街","無電梯公寓",43.0,11.8,0.0383,-0.0209,0.1252],[4841,0,-3.9,0.1784,100.6,22.7,0.381,303257,2769130,0,"潮州街１０７巷","無電梯公寓",36.0,26.8,0.0355,-0.0005,0.0911],[4842,0,-3.31,0.0628,90.0,23.2,0.361,303230,2769142,0,"金山南路二段１４１巷","無電梯公寓",37.0,25.9,-0.0766,-0.0967,0.0862],[4843,0,-1.72,0.3144,111.5,24.8,0.505,303318,2769011,0,"麗水街","無電梯公寓",1.0,25.6,0.1744,0.1296,0.1205],[4844,0,-0.76,-0.0871,93.8,26.0,0.547,303164,2769038,0,"金山南路二段１８５巷","華廈(10層以下)",45.0,37.9,-0.2209,-0.2452,0.1306],[4845,0,-4.28,0.0924,93.6,24.3,0.522,303346,2769027,0,"潮州街","無電梯公寓",43.0,22.6,-0.0836,-0.1346,0.1248],[4846,0,1.69,0.2056,96.3,25.8,0.558,303143,2769042,0,"金山南路二段１８５巷","無電梯公寓",2.0,36.3,0.0442,0.0904,0.1332],[4847,0,1.37,0.2246,95.8,26.6,0.567,303224,2769002,1,"金山南路二段１８５巷","無電梯公寓",1.0,39.7,0.0705,-0.0574,0.1354],[4848,0,1.78,0.1358,93.1,25.8,0.556,303144,2769042,0,"金山南路二段１８５巷","無電梯公寓",2.0,40.4,-0.027,-0.0099,0.1328],[4849,0,-0.56,0.0619,101.7,24.3,0.57,303374,2769029,0,"潮州街","華廈(10層以下)",14.0,37.9,-0.0692,-0.0898,0.1362],[4850,0,-3.77,0.1288,97.1,22.6,0.378,303261,2769138,0,"金山南路二段１４１巷","無電梯公寓",36.0,36.1,-0.0142,-0.0453,0.0902],[4851,0,-2.12,0.1125,99.1,25.1,0.535,303240,2769043,0,"潮州街１３０巷","無電梯公寓",36.0,27.1,-0.066,-0.0972,0.1278],[4852,0,-4.47,0.2827,124.2,24.3,0.522,303346,2769027,0,"潮州街","無電梯公寓",43.0,12.5,0.1038,0.0303,0.1248],[4853,0,5.7,0.0733,100.0,24.7,0.17,303027,2768911,0,"和平東路一段８５巷","無電梯公寓",33.0,27.8,-0.0062,0.0541,0.0407],[4854,0,-2.03,0.2317,121.3,25.0,0.511,303189,2769075,0,"潮州街","無電梯公寓",43.0,10.3,0.0452,0.0981,0.122],[4855,0,-3.7,0.1086,97.2,22.9,0.372,303245,2769140,0,"金山南路二段１４１巷","無電梯公寓",40.0,31.6,-0.0364,-0.0751,0.0888],[4856,0,0.31,0.4203,128.5,26.4,0.556,303244,2768998,0,"金山南路二段１８５巷","無電梯公寓",9.0,29.6,0.2615,0.1306,0.1328],[4857,0,-1.46,0.1484,110.0,22.7,0.433,303313,2769100,0,"麗水街","華廈(10層以下)",14.0,37.3,0.0515,0.0036,0.1034],[4858,0,-1.43,0.009,95.5,22.7,0.436,303314,2769098,0,"麗水街","華廈(10層以下)",14.0,37.7,-0.0884,-0.1364,0.1042],[4859,0,-4.17,0.1607,101.2,23.0,0.405,303268,2769099,0,"金山南路二段１５９巷","無電梯公寓",40.0,34.1,0.0099,-0.0298,0.0968],[4860,0,5.63,0.171,109.9,24.7,0.178,303028,2768912,0,"和平東路一段８５巷","無電梯公寓",33.0,27.8,0.0916,0.1473,0.0424],[4861,0,-3.02,0.4165,137.1,23.2,0.361,303228,2769141,0,"金山南路二段１４１巷","無電梯公寓",37.0,25.9,0.2854,0.2946,0.0862],[4862,0,-1.09,0.14,100.4,24.4,0.457,303201,2769094,0,"金山南路二段１５９巷","無電梯公寓",15.0,29.9,0.0032,-0.0005,0.1092],[4863,0,0.26,-0.0154,90.8,23.3,0.579,303368,2769087,0,"麗水街２１巷","華廈(10層以下)",2.0,49.0,-0.1313,-0.1302,0.1383],[4864,0,1.04,0.3144,116.7,27.0,0.615,303187,2769013,0,"金山南路二段１８５巷","無電梯公寓",36.0,39.9,0.1299,0.1355,0.1469],[4865,0,0.12,0.1554,111.7,23.3,0.577,303367,2769088,0,"麗水街２１巷","華廈(10層以下)",2.0,40.3,0.0383,0.0288,0.1379],[4866,0,-4.12,0.3066,130.1,24.3,0.523,303346,2769027,0,"潮州街","無電梯公寓",43.0,11.8,0.1358,0.0675,0.1248],[4867,0,-1.21,0.126,90.3,24.8,0.506,303320,2769011,0,"麗水街","無電梯公寓",1.0,45.9,0.0005,-0.0266,0.121],[4868,0,-2.51,0.1504,99.9,22.3,0.394,303300,2769123,0,"金山南路二段１４１巷","無電梯公寓",1.0,28.7,0.0375,0.0457,0.0942],[4869,0,-1.03,0.0556,94.4,24.4,0.459,303200,2769094,0,"金山南路二段１５９巷","無電梯公寓",15.0,25.7,-0.0857,-0.0728,0.1097],[4870,0,-1.34,0.1409,100.5,24.3,0.439,303217,2769089,0,"金山南路二段１５９巷","無電梯公寓",16.0,30.1,0.0084,-0.0048,0.1048],[4871,0,-3.41,-0.1086,79.4,22.9,0.373,303245,2769139,0,"金山南路二段１４１巷","無電梯公寓",40.0,31.6,-0.2437,-0.246,0.089],[4872,0,1.5,-0.1124,83.8,23.9,0.163,303159,2769176,0,"金山南路二段","華廈(10層以下)",14.0,47.8,-0.1415,-0.0999,0.0388],[4873,0,-1.94,0.1776,106.9,25.1,0.533,303242,2769044,0,"潮州街１３０巷","無電梯公寓",36.0,27.1,0.0126,0.018,0.1273],[4874,0,1.9,0.2128,97.7,28.4,0.472,303194,2768943,0,"金山南路二段２１５巷","無電梯公寓",56.0,42.0,0.0463,0.0634,0.1127],[4875,2,-0.93,-0.1787,79.9,24.3,-0.19,305538,2769437,0,"敦化南路二段６３巷","華廈(10層以下)",43.0,40.7,-0.1448,-0.1003,-0.0454],[4876,1,1.52,0.0508,100.5,22.1,-0.051,305641,2769389,0,"敦化南路二段６３巷","華廈(10層以下)",39.0,36.8,0.0413,0.0262,-0.0121],[4877,2,1.96,-0.1605,86.3,24.0,-0.2,305537,2769446,1,"敦化南路二段６３巷","華廈(10層以下)",43.0,21.9,-0.1321,-0.1192,-0.0477],[4878,0,5.75,-0.1145,78.9,26.0,0.139,305558,2769657,0,"安和路一段１１２巷","華廈(10層以下)",36.0,53.0,-0.1639,-0.1028,0.0331],[4879,2,1.73,0.0097,83.0,24.2,-0.177,305552,2769427,0,"安和路二段３２巷","無電梯公寓",17.0,32.5,0.012,-0.0053,-0.0424],[4880,1,5.43,-0.0663,89.9,26.3,0.05,305511,2769647,0,"仁愛路四段１２２巷","華廈(10層以下)",32.0,32.7,-0.0953,-0.0708,0.0119],[4881,0,1.83,0.2173,107.7,26.6,0.441,305294,2769418,1,"四維路","無電梯公寓",5.0,13.1,0.0772,0.0909,0.1054],[4882,1,-0.04,0.0077,99.1,19.4,-0.035,305648,2769489,1,"敦化南路二段１１巷","華廈(10層以下)",28.0,32.3,-0.0089,-0.0416,-0.0083],[4883,0,0.74,0.0934,97.0,26.6,0.442,305287,2769418,0,"四維路１２４巷","無電梯公寓",36.0,28.9,-0.0679,-0.1334,0.1056],[4884,1,6.15,0.0138,88.6,23.8,-0.05,305529,2769536,0,"文昌街","無電梯公寓",2.0,36.1,0.0179,0.0153,-0.0121],[4885,1,6.19,0.0122,88.6,23.8,-0.051,305529,2769536,0,"文昌街","無電梯公寓",2.0,36.1,0.0155,0.0154,-0.0122],[4886,0,0.42,0.095,98.0,26.1,0.459,305280,2769428,0,"四維路１２４巷","無電梯公寓",36.0,27.7,-0.0726,-0.1344,0.1097],[4887,1,5.11,0.1225,114.7,27.8,-0.076,305497,2769327,0,"敦化南路二段６３巷","華廈(10層以下)",33.0,33.3,0.122,0.1176,-0.0181],[4888,1,3.37,-0.0691,85.9,21.6,-0.096,305589,2769516,0,"文昌街","無電梯公寓",37.0,35.0,-0.0706,-0.0118,-0.023],[4889,0,3.09,0.2913,138.7,25.7,0.615,305340,2769515,0,"敦化南路二段","華廈(10層以下)",17.0,27.1,0.1479,0.148,0.147],[4890,0,3.05,0.2165,129.4,25.7,0.6,305341,2769520,0,"敦化南路二段","華廈(10層以下)",17.0,25.5,0.0771,0.0709,0.1434],[4891,0,5.16,0.0892,106.7,25.3,0.167,305575,2769640,0,"安和路一段１１２巷","華廈(10層以下)",40.0,49.1,0.028,0.1109,0.04],[4892,0,5.91,0.0238,103.6,26.1,0.194,305571,2769678,0,"安和路一段１０２巷","華廈(10層以下)",36.0,41.8,-0.0448,0.0182,0.0463],[4893,0,5.93,-0.0033,96.1,26.0,0.138,305557,2769658,1,"安和路一段１１２巷","華廈(10層以下)",36.0,53.0,-0.0548,0.004,0.033],[4894,0,5.55,0.953,237.0,25.7,0.498,305291,2769453,0,"四維路","透天厝",53.0,22.4,0.7388,0.5232,0.119],[4895,2,-2.21,-0.0328,69.8,17.7,-0.178,303619,2767928,0,"羅斯福路三段２８３巷","無電梯公寓",1.0,45.3,0.0147,0.0091,-0.0425],[4896,1,-3.33,0.3038,107.7,20.4,-0.095,303550,2768076,0,"羅斯福路三段２６９巷","無電梯公寓",1.0,30.7,0.2745,0.2657,-0.0226],[4897,1,5.48,0.0359,71.3,30.1,-0.079,303801,2767998,1,"新生南路三段７６巷","無電梯公寓",1.0,49.5,0.0241,0.041,-0.0189],[4898,1,-2.01,0.0849,106.5,20.4,-0.112,303539,2768061,0,"羅斯福路三段２６９巷","華廈(10層以下)",51.0,17.4,0.0697,-0.0384,-0.0267],[4899,1,-2.08,0.1204,110.0,20.4,-0.112,303539,2768061,0,"羅斯福路三段２６９巷","華廈(10層以下)",51.0,17.4,0.1069,-0.0058,-0.0266],[4900,1,5.41,0.1137,84.6,29.1,-0.073,303789,2767994,0,"溫州街","無電梯公寓",1.0,42.3,0.1107,0.1298,-0.0175],[4901,1,5.0,-0.2262,72.0,20.4,-0.161,303521,2768024,0,"羅斯福路三段２６９巷","華廈(10層以下)",16.0,51.4,-0.1547,-0.0543,-0.0385],[4902,1,6.79,-0.0815,85.1,29.4,-0.091,303796,2768041,0,"溫州街","華廈(10層以下)",21.0,35.2,-0.0586,-0.0672,-0.0218],[4903,1,1.6,-0.2681,69.1,20.6,-0.157,303518,2768036,0,"羅斯福路三段２６９巷","無電梯公寓",41.0,24.9,-0.2666,-0.2484,-0.0376],[4904,1,3.54,-0.0115,88.9,20.4,-0.133,303519,2768079,0,"辛亥路一段３４巷","無電梯公寓",1.0,16.9,0.0075,0.0322,-0.0318],[4905,1,3.57,-0.0646,83.4,20.4,-0.134,303519,2768079,0,"辛亥路一段３４巷","無電梯公寓",1.0,19.4,-0.0448,-0.0145,-0.0319],[4906,1,1.6,0.0005,90.4,20.6,-0.157,303517,2768037,0,"羅斯福路三段２６９巷","無電梯公寓",41.0,24.9,0.0021,0.0201,-0.0376],[4907,1,-3.34,0.0306,90.1,20.3,0.001,303593,2768060,0,"羅斯福路三段２８３巷","無電梯公寓",36.0,25.0,-0.0302,-0.0922,0.0003],[4908,1,9.39,-0.0816,72.7,33.4,-0.093,303846,2768027,0,"新生南路三段","無電梯公寓",4.0,49.5,-0.0922,-0.0429,-0.0222],[4909,1,-0.67,-0.141,72.6,21.1,0.105,303634,2768043,0,"羅斯福路三段２８３巷","華廈(10層以下)",37.0,76.4,-0.1709,-0.1362,0.0251],[4910,1,-5.4,0.018,100.0,18.1,-0.168,303621,2767943,0,"羅斯福路三段２８３巷","華廈(10層以下)",45.0,64.6,0.0641,0.0148,-0.0401],[4911,1,-5.47,0.0616,87.3,17.8,-0.159,303633,2767931,0,"羅斯福路三段２８３巷","無電梯公寓",6.0,44.0,0.0828,-0.0238,-0.038],[4912,1,-4.43,0.366,117.6,20.1,0.047,303601,2768051,0,"羅斯福路三段２８３巷","無電梯公寓",55.0,40.8,0.2902,0.208,0.0112],[4913,1,-4.43,0.4044,122.2,20.1,0.044,303600,2768052,1,"羅斯福路三段２８３巷","無電梯公寓",55.0,40.8,0.3292,0.2471,0.0106],[4914,1,-5.22,0.0204,83.6,20.1,0.02,303652,2767999,0,"羅斯福路三段２８３巷","無電梯公寓",55.0,35.7,-0.0399,-0.0734,0.0047],[4915,0,-5.05,0.1063,86.7,20.1,0.146,304588,2768834,1,"瑞安街１３５巷","無電梯公寓",37.0,32.3,0.0125,0.0061,0.0348],[4916,0,-1.76,0.0492,93.5,21.5,0.262,304549,2768782,0,"和平東路二段１０７巷","華廈(10層以下)",38.0,34.0,-0.0367,-0.0117,0.0626],[4917,1,-3.92,0.0194,86.2,19.7,0.103,304599,2768852,0,"瑞安街１３５巷","無電梯公寓",30.0,28.2,-0.0535,-0.0259,0.0246],[4918,2,6.41,0.1728,96.1,21.4,-0.519,304873,2768727,0,"復興南路二段","無電梯公寓",3.0,43.9,0.2872,0.0461,-0.124],[4919,2,-2.58,-0.0631,88.7,19.0,-0.189,304656,2768819,0,"瑞安街１３５巷","華廈(10層以下)",37.0,40.6,-0.0342,0.0048,-0.0451],[4920,1,-2.44,0.0007,78.8,18.4,-0.017,304735,2768834,0,"復興南路二段２１０巷","無電梯公寓",2.0,42.4,-0.0305,0.0638,-0.004],[4921,1,-2.64,-0.2399,74.2,18.7,-0.067,304689,2768854,0,"和平東路二段１７５巷","華廈(10層以下)",1.0,41.3,-0.2269,-0.1577,-0.016],[4922,0,-4.02,0.1193,100.0,20.3,0.159,304584,2768828,0,"瑞安街１３５巷","無電梯公寓",37.0,32.3,0.0228,0.0111,0.0379],[4923,1,-2.68,0.0944,90.6,20.2,0.117,304597,2768803,0,"和平東路二段１０７巷","無電梯公寓",10.0,41.9,0.0318,-0.0103,0.0279],[4924,2,-2.7,0.0752,81.0,19.8,-0.298,304704,2768772,0,"和平東路二段１７５巷","無電梯公寓",38.0,70.6,0.098,0.0701,-0.0712],[4925,0,-0.98,0.1713,120.0,21.5,0.259,304550,2768780,0,"和平東路二段１０７巷","華廈(10層以下)",38.0,34.0,0.0883,0.1024,0.0619],[4926,1,-2.71,0.1913,99.7,20.2,0.108,304599,2768803,0,"和平東路二段１０７巷","無電梯公寓",10.0,41.9,0.1319,0.0887,0.0257],[4927,0,-4.91,-0.1305,76.5,20.3,0.146,304581,2768853,1,"瑞安街１３５巷","無電梯公寓",55.0,24.8,-0.2349,-0.2092,0.0348],[4928,0,-4.91,0.0251,89.4,20.3,0.147,304582,2768851,0,"瑞安街１３５巷","無電梯公寓",55.0,24.8,-0.0794,-0.0547,0.035],[4929,0,-4.91,0.0221,95.0,20.3,0.147,304581,2768853,0,"瑞安街１３５巷","無電梯公寓",56.0,22.9,-0.0874,-0.0732,0.035],[4930,2,-0.25,-0.1226,74.7,24.2,-0.631,303933,2770785,0,"八德路二段１０巷","無電梯公寓",42.0,32.1,-0.0298,0.0107,-0.1507],[4931,2,-0.45,-0.282,67.2,23.3,-0.54,303869,2770764,0,"八德路二段１０巷","無電梯公寓",42.0,34.2,-0.2166,-0.1992,-0.1289],[4932,2,-2.1,-0.1189,79.6,22.5,-0.621,303896,2770816,0,"八德路二段","無電梯公寓",42.0,31.0,-0.0309,0.0004,-0.1484],[4933,2,-0.21,-0.123,78.8,24.2,-0.633,303935,2770785,0,"八德路二段１０巷","無電梯公寓",42.0,32.1,-0.0326,-0.0034,-0.1512],[4934,2,15.69,-0.2651,69.4,36.1,-1.024,306280,2767922,0,"臥龍街","華廈(10層以下)",37.0,37.6,-0.0572,0.0888,-0.2446],[4935,2,10.64,-0.3264,65.3,31.2,-0.957,306285,2767953,0,"和平東路三段４０６巷","華廈(10層以下)",38.0,37.2,-0.1326,0.0119,-0.2286],[4936,2,21.13,-0.3147,67.7,41.7,-1.087,306315,2767878,0,"臥龍街","華廈(10層以下)",38.0,31.2,-0.0917,0.0437,-0.2596],[4937,2,23.47,-0.4202,55.9,45.6,-1.628,306433,2767852,0,"和平東路三段４１６巷","無電梯公寓",40.0,31.0,-0.0915,0.0303,-0.3889],[4938,2,6.01,-0.2813,74.0,25.8,-1.048,306274,2767989,1,"和平東路三段３４６巷","華廈(10層以下)",36.0,32.2,-0.0537,0.0718,-0.2503],[4939,2,18.1,-0.4692,58.0,37.5,-1.009,306291,2767912,0,"臥龍街","華廈(10層以下)",38.0,46.2,-0.2505,-0.0846,-0.241],[4940,2,21.41,-0.3188,73.0,41.0,-1.025,306326,2767883,0,"和平東路三段４１６巷","華廈(10層以下)",38.0,27.2,-0.0997,0.0443,-0.2448],[4941,2,2.29,-0.261,68.5,24.0,-0.97,306305,2768006,0,"和平東路三段","無電梯公寓",26.0,21.2,-0.0892,0.0156,-0.2317],[4942,2,8.69,-0.2843,64.8,29.7,-0.897,306339,2767971,0,"和平東路三段","無電梯公寓",23.0,29.9,-0.1273,-0.0319,-0.2143],[4943,2,14.2,-0.2172,69.5,34.6,-0.962,306296,2767928,0,"和平東路三段４０６巷","無電梯公寓",6.0,22.9,-0.0357,-0.0482,-0.2298],[4944,2,8.73,-0.0515,81.9,29.7,-0.898,306340,2767971,0,"和平東路三段","無電梯公寓",23.0,29.9,0.1048,0.2025,-0.2145],[4945,2,8.62,-0.2775,65.0,29.7,-0.896,306339,2767970,0,"和平東路三段","無電梯公寓",23.0,29.9,-0.1189,-0.0283,-0.2141],[4946,2,23.21,-0.3693,62.7,45.6,-1.625,306433,2767854,0,"和平東路三段４１６巷","無電梯公寓",40.0,31.0,-0.0499,0.0489,-0.3881],[4947,2,11.49,-0.2294,81.9,31.2,-0.958,306285,2767953,1,"和平東路三段４０６巷","華廈(10層以下)",38.0,37.2,-0.0351,0.1043,-0.2288],[4948,2,24.6,-0.3051,68.0,46.6,-1.245,306335,2767844,0,"臥龍街","無電梯公寓",38.0,27.8,-0.0819,0.0889,-0.2973],[4949,2,22.91,-0.2465,69.9,44.6,-1.163,306342,2767859,1,"和平東路三段４１６巷","無電梯公寓",38.0,35.8,-0.041,0.1145,-0.2778],[4950,2,22.81,-0.3759,61.3,44.5,-1.144,306350,2767861,0,"和平東路三段４１６巷","無電梯公寓",38.0,36.0,-0.1747,-0.02,-0.2732],[4951,2,10.09,0.267,116.0,31.1,-0.905,306323,2767952,0,"和平東路三段４０６巷","無電梯公寓",23.0,33.6,0.4258,0.504,-0.2162],[4952,2,24.7,-0.4097,59.5,46.8,-1.274,306305,2767849,0,"臥龍街","無電梯公寓",40.0,34.1,-0.1779,-0.0132,-0.3043],[4953,2,8.69,-0.2797,68.5,29.7,-0.896,306339,2767970,0,"和平東路三段","無電梯公寓",23.0,29.9,-0.1249,-0.0477,-0.2141],[4954,2,23.61,-0.4066,58.7,45.8,-1.698,306474,2767856,0,"和平東路三段４３４巷","無電梯公寓",40.0,40.9,-0.0566,-0.0649,-0.4057],[4955,2,19.62,-0.3582,67.3,41.3,-1.222,306261,2767895,0,"富陽街１５１巷","無電梯公寓",37.0,21.5,-0.1328,0.0245,-0.292],[4956,1,-5.23,0.2108,92.0,17.6,-0.098,304625,2770585,0,"忠孝東路三段２５１巷","無電梯公寓",1.0,35.7,0.2,0.0749,-0.0233],[4957,1,1.01,-0.1144,75.9,21.9,-0.068,304485,2770584,0,"忠孝東路三段２１７巷","華廈(10層以下)",1.0,52.7,-0.0787,-0.0926,-0.0163],[4958,1,-4.17,0.0599,84.2,17.7,-0.099,304626,2770585,0,"忠孝東路三段２５１巷","無電梯公寓",1.0,35.5,0.061,-0.0573,-0.0237],[4959,1,-4.19,0.0421,84.2,17.9,-0.113,304625,2770573,0,"忠孝東路三段２５１巷","無電梯公寓",1.0,34.0,0.0402,-0.064,-0.027],[4960,1,-4.55,0.152,94.3,17.7,-0.1,304625,2770583,0,"忠孝東路三段２５１巷","無電梯公寓",1.0,32.3,0.1485,0.044,-0.0239],[4961,1,-4.43,0.0956,93.0,17.7,-0.101,304627,2770583,0,"忠孝東路三段２５１巷","無電梯公寓",1.0,35.5,0.0886,-0.0253,-0.0242],[4962,1,-4.72,0.604,158.4,16.9,-0.107,304647,2770585,1,"忠孝東路三段２５１巷","無電梯公寓",1.0,33.5,0.6077,0.3212,-0.0256],[4963,1,2.61,0.0471,89.8,22.2,0.056,303848,2770458,0,"忠孝東路三段１０巷","華廈(10層以下)",28.0,48.4,0.0084,-0.0137,0.0134],[4964,1,2.6,0.1601,100.9,22.2,0.056,303848,2770457,0,"忠孝東路三段１０巷","華廈(10層以下)",28.0,47.6,0.1212,0.0988,0.0134],[4965,1,4.61,-0.1121,79.4,21.6,0.058,303838,2770433,1,"新生南路一段９７巷","華廈(10層以下)",42.0,72.8,-0.1352,-0.1852,0.0137],[4966,1,2.84,0.1896,115.5,21.9,0.056,303827,2770460,0,"新生南路一段９７巷","華廈(10層以下)",38.0,54.5,0.163,0.1167,0.0135],[4967,2,-8.03,-0.1036,67.8,12.7,-0.385,305977,2769305,0,"通化街３９巷","無電梯公寓",39.0,46.5,-0.0416,0.0353,-0.0921],[4968,2,-11.23,-0.1189,69.6,11.9,-0.283,306070,2769458,1,"文昌街","無電梯公寓",1.0,23.4,-0.0918,-0.0842,-0.0676],[4969,2,-13.09,-0.096,74.5,12.6,-0.255,306107,2769302,0,"通化街３９巷","無電梯公寓",36.0,19.1,-0.1025,-0.0387,-0.061],[4970,2,-10.55,-0.2568,69.9,12.1,-0.445,305993,2769390,0,"通化街１９巷","華廈(10層以下)",37.0,33.5,-0.1742,-0.1627,-0.1063],[4971,2,-6.87,-0.0765,69.9,13.5,-0.254,306154,2769279,0,"光復南路６７６巷","無電梯公寓",6.0,34.3,-0.0269,0.0003,-0.0608],[4972,2,-11.73,0.275,107.9,11.9,-0.3,306078,2769432,0,"文昌街２５０巷","無電梯公寓",1.0,11.4,0.3056,0.3091,-0.0717],[4973,2,-7.25,-0.2561,67.2,12.7,-0.382,305978,2769302,0,"通化街３９巷","無電梯公寓",39.0,27.5,-0.1887,-0.1484,-0.0913],[4974,2,-9.49,-0.1394,82.2,12.8,-0.333,306154,2769424,0,"文昌街２７８巷","華廈(10層以下)",35.0,34.4,-0.0725,-0.0255,-0.0794],[4975,2,-1.45,-0.493,58.3,12.2,-0.331,306097,2769258,1,"通化街３９巷","透天厝",43.0,33.4,-0.4646,-0.3049,-0.0791],[4976,2,-10.67,-0.2559,64.8,12.0,-0.355,306025,2769318,0,"通化街３９巷","無電梯公寓",44.0,28.6,-0.2221,-0.2028,-0.0848],[4977,2,-10.98,-0.2471,65.8,13.0,-0.395,306172,2769438,0,"文昌街２７８巷","無電梯公寓",29.0,27.4,-0.2052,-0.0737,-0.0944],[4978,2,-11.36,-0.1071,76.3,13.3,-0.418,306189,2769389,0,"光復南路６２８巷","無電梯公寓",29.0,25.9,-0.0632,0.0548,-0.0998],[4979,2,-0.6,0.0443,92.0,12.6,-0.341,306001,2769278,0,"通化街５７巷","透天厝",44.0,56.3,0.076,0.1139,-0.0815],[4980,2,-6.91,-0.2534,64.9,13.8,-0.442,306207,2769379,0,"文昌街２８０巷","無電梯公寓",34.0,36.2,-0.1755,-0.0476,-0.1055],[4981,2,-7.07,-0.2552,63.3,13.7,-0.406,306199,2769362,0,"文昌街２８０巷","無電梯公寓",34.0,41.1,-0.1832,-0.0626,-0.097],[4982,2,-10.49,-0.1655,71.5,11.9,-0.287,306068,2769456,0,"文昌街","無電梯公寓",1.0,23.4,-0.1326,-0.1147,-0.0685],[4983,2,-9.71,-0.1973,77.1,12.8,-0.338,306155,2769424,0,"文昌街２７８巷","華廈(10層以下)",35.0,38.5,-0.1346,-0.1137,-0.0807],[4984,2,-5.08,-0.1829,68.4,12.0,-0.357,306025,2769324,1,"通化街３９巷","透天厝",43.0,67.3,-0.1732,-0.128,-0.0854],[4985,2,-10.61,-0.008,84.4,13.1,-0.209,306166,2769320,1,"光復南路６７６巷","無電梯公寓",6.0,19.5,-0.0012,0.0192,-0.0499],[4986,2,-10.62,-0.0862,90.6,12.6,-0.19,306126,2769316,0,"通化街３９巷","華廈(10層以下)",43.0,23.7,-0.067,0.0382,-0.0453],[4987,1,-12.17,0.3177,113.2,12.3,-0.113,306123,2769338,0,"通化街３９巷","無電梯公寓",29.0,33.1,0.2932,0.3198,-0.027],[4988,2,-9.27,-0.1317,89.6,13.2,-0.422,306181,2769428,0,"文昌街２７８巷","華廈(10層以下)",34.0,32.4,-0.0573,-0.019,-0.1008],[4989,2,-9.52,0.0278,102.5,12.8,-0.337,306155,2769423,0,"文昌街２７８巷","華廈(10層以下)",35.0,38.5,0.0837,0.1085,-0.0805],[4990,2,-10.92,-0.1973,71.0,11.9,-0.417,306033,2769410,0,"通化街１９巷","無電梯公寓",11.0,31.3,-0.1383,-0.1334,-0.0995],[4991,2,-10.12,-0.1077,78.9,13.5,-0.218,306175,2769308,0,"光復南路６７６巷","無電梯公寓",2.0,23.1,-0.0972,-0.112,-0.0521],[4992,2,-11.27,-0.2161,72.0,12.6,-0.252,306153,2769373,0,"通化街３９巷","無電梯公寓",17.0,23.2,-0.2074,-0.1049,-0.0602],[4993,2,-6.16,-0.0031,103.9,14.7,-0.469,306231,2769435,0,"光復南路","住宅大樓(11層+)",41.0,33.7,0.0807,-0.0168,-0.1121],[4994,2,-5.79,-0.0185,90.4,13.4,-0.202,306119,2769498,0,"信義路四段４００巷","無電梯公寓",16.0,24.3,0.0116,0.1226,-0.0483],[4995,2,-9.12,-0.0308,86.1,13.2,-0.422,306180,2769430,0,"文昌街２７８巷","華廈(10層以下)",34.0,62.6,0.0577,0.0392,-0.1008],[4996,2,-8.88,0.4135,166.4,12.7,-0.386,305973,2769306,0,"通化街３９巷","無電梯公寓",39.0,14.4,0.4245,0.4797,-0.0921],[4997,2,-11.38,-0.0551,85.0,12.5,-0.176,306132,2769375,1,"通化街３９巷","無電梯公寓",17.0,21.7,-0.0625,-0.032,-0.042],[4998,1,-0.67,0.0116,120.1,15.2,0.023,305847,2769517,0,"通安街","華廈(10層以下)",43.0,13.2,-0.0048,-0.0038,0.0054],[4999,2,-10.95,-0.2093,70.3,11.9,-0.408,306036,2769412,0,"通化街１９巷","無電梯公寓",11.0,31.3,-0.1533,-0.1458,-0.0976],[5000,2,-0.44,-0.141,79.5,12.7,-0.298,306116,2769270,0,"通化街３９巷","透天厝",38.0,60.3,-0.1078,0.0068,-0.0713],[5001,2,-9.92,-0.1286,79.8,13.7,-0.288,306197,2769316,0,"光復南路６７６巷","無電梯公寓",6.0,19.8,-0.0954,-0.0057,-0.0689],[5002,2,-9.35,-0.195,84.6,12.8,-0.332,306153,2769424,1,"文昌街２７８巷","華廈(10層以下)",35.0,34.4,-0.1295,-0.0713,-0.0792],[5003,2,-10.45,-0.0698,83.5,12.2,-0.437,306017,2769410,0,"通化街１９巷","無電梯公寓",12.0,27.2,0.0036,0.0548,-0.1043],[5004,2,-9.93,-0.1215,80.4,12.5,-0.424,305990,2769426,0,"文昌街２１０巷","無電梯公寓",11.0,24.3,-0.0505,0.0063,-0.1012],[5005,1,-10.27,-0.1823,88.5,12.6,-0.169,306127,2769321,0,"通化街３９巷","華廈(10層以下)",43.0,23.2,-0.1618,-0.0421,-0.0404],[5006,2,-6.43,-0.2325,69.0,11.9,-0.318,306069,2769261,1,"通化街５７巷","無電梯公寓",30.0,40.8,-0.1636,-0.0406,-0.0759],[5007,2,-10.78,-0.2676,70.0,13.3,-0.434,306188,2769420,1,"文昌街２７８巷","無電梯公寓",29.0,25.7,-0.2146,-0.0655,-0.1037],[5008,2,-7.16,-0.242,73.8,12.7,-0.41,305967,2769324,0,"通化街３９巷","無電梯公寓",43.0,29.8,-0.1708,-0.1313,-0.0979],[5009,2,-6.69,-0.295,67.1,12.9,-0.227,306114,2769478,0,"文昌街","無電梯公寓",36.0,37.7,-0.2609,-0.1066,-0.0542],[5010,1,-0.48,0.0087,121.2,15.2,0.022,305848,2769515,0,"通安街","華廈(10層以下)",43.0,13.0,0.0054,0.0611,0.0051],[5011,2,-9.82,-0.223,72.0,12.2,-0.278,306055,2769467,0,"文昌街","無電梯公寓",1.0,24.3,-0.1833,-0.116,-0.0665],[5012,2,-9.76,-0.0496,97.3,12.4,-0.254,306138,2769413,0,"通化街１９巷","華廈(10層以下)",38.0,36.5,-0.0034,0.0622,-0.0608],[5013,2,-7.04,-0.1272,86.8,12.4,-0.422,305942,2769348,0,"通化街","無電梯公寓",35.0,17.1,-0.0493,0.0254,-0.1007],[5014,2,-9.41,-0.2362,82.6,12.1,-0.448,305996,2769390,0,"通化街１９巷","華廈(10層以下)",37.0,33.5,-0.1426,-0.0746,-0.107],[5015,2,-1.42,-0.4618,65.2,12.2,-0.332,306097,2769258,0,"通化街３９巷","透天厝",43.0,33.4,-0.4317,-0.2785,-0.0793],[5016,0,-5.13,0.3541,143.7,17.7,0.627,304988,2769607,1,"大安路二段","住宅大樓(11層+)",52.0,48.4,0.146,0.1371,0.1499],[5017,0,-5.24,0.3607,144.0,17.7,0.628,304990,2769606,0,"大安路二段","住宅大樓(11層+)",52.0,48.3,0.1553,0.1377,0.15],[5018,0,0.84,0.1236,110.0,21.7,0.722,305135,2769765,1,"四維路５２巷","華廈(10層以下)",13.0,44.2,-0.0421,0.038,0.1724],[5019,0,-3.41,0.2727,132.2,18.2,0.72,305085,2769645,0,"大安路一段","華廈(10層以下)",39.0,42.3,0.0919,0.0297,0.1719],[5020,2,3.24,0.0172,74.1,28.1,-0.213,303740,2768252,0,"溫州街４８巷","無電梯公寓",6.0,37.8,0.0351,0.0135,-0.0509],[5021,1,7.05,0.0984,95.8,33.4,-0.117,303841,2768186,0,"新生南路三段５４巷","無電梯公寓",42.0,19.0,0.0728,0.0394,-0.0278],[5022,1,4.38,-0.0042,88.3,28.7,-0.165,303778,2768247,0,"溫州街４８巷","無電梯公寓",2.0,23.2,0.0162,-0.001,-0.0395],[5023,1,4.42,0.0668,94.9,28.7,-0.165,303776,2768248,0,"溫州街４８巷","無電梯公寓",2.0,23.2,0.086,0.0718,-0.0393],[5024,2,-3.56,-0.1747,63.6,21.5,-0.359,303479,2768598,0,"泰順街３８巷","無電梯公寓",1.0,26.7,-0.1244,-0.153,-0.0858],[5025,1,-1.76,-0.0311,70.3,22.9,-0.018,303098,2768605,0,"羅斯福路二段１０１巷","無電梯公寓",42.0,50.7,-0.0947,-0.0758,-0.0044],[5026,1,-2.64,0.0281,80.9,22.4,-0.087,303257,2768601,1,"浦城街１３巷","無電梯公寓",2.0,18.4,0.0149,-0.0731,-0.0207],[5027,2,-0.71,-0.014,79.6,21.3,-0.33,303397,2768600,1,"師大路３９巷","無電梯公寓",24.0,24.6,0.0461,-0.009,-0.0788],[5028,1,-0.7,-0.0308,81.9,23.9,-0.006,303141,2768626,0,"羅斯福路二段１０１巷","無電梯公寓",37.0,30.4,-0.0907,-0.0864,-0.0014],[5029,0,-1.86,0.03,82.0,23.5,0.167,303455,2768700,0,"泰順街１６巷","無電梯公寓",5.0,31.2,-0.0385,-0.0395,0.04],[5030,0,-1.94,0.3609,113.7,23.5,0.179,303453,2768700,0,"泰順街１６巷","無電梯公寓",5.0,31.2,0.2914,0.2848,0.0428],[5031,1,-1.05,0.0284,95.8,23.3,0.004,303124,2768607,0,"羅斯福路二段１０１巷","無電梯公寓",35.0,20.1,-0.0398,-0.05,0.0011],[5032,0,-3.2,0.0522,89.9,23.8,0.2,303464,2768719,0,"泰順街２巷","無電梯公寓",37.0,32.8,-0.0488,-0.042,0.0479],[5033,0,-2.03,0.1111,101.5,23.4,0.18,303426,2768692,0,"泰順街１６巷","無電梯公寓",10.0,17.7,0.0408,-0.0928,0.0431],[5034,2,-1.34,-0.2462,73.9,20.9,-0.363,303418,2768580,0,"師大路４９巷","無電梯公寓",58.0,25.0,-0.1885,-0.2635,-0.0868],[5035,0,-1.91,0.3519,128.1,18.1,0.95,303320,2769548,0,"信義路二段１４８巷","無電梯公寓",2.0,27.3,0.091,0.1619,0.2268],[5036,0,-4.71,0.0473,87.9,20.8,0.3,303317,2769268,0,"金華街１９９巷","無電梯公寓",57.0,30.9,-0.0899,-0.0813,0.0717],[5037,1,-0.28,-0.0064,80.3,22.6,0.054,302867,2769083,0,"潮州街６０巷","無電梯公寓",23.0,24.3,-0.0871,-0.0711,0.0128],[5038,1,-0.35,-0.0266,80.2,22.6,0.053,302867,2769084,0,"潮州街６０巷","無電梯公寓",24.0,20.1,-0.1091,-0.1106,0.0127],[5039,1,-0.33,0.0612,86.0,22.6,0.051,302868,2769085,0,"潮州街６０巷","無電梯公寓",24.0,24.3,-0.0197,-0.0067,0.0123],[5040,1,-1.55,0.0133,79.9,21.6,0.066,302936,2769018,0,"杭州南路二段９３巷","無電梯公寓",39.0,33.8,-0.0831,-0.0729,0.0159],[5041,0,-1.45,0.16,85.7,24.2,0.19,303039,2769149,0,"潮州街７３巷","無電梯公寓",36.0,44.9,0.0567,0.0341,0.0454],[5042,1,3.38,0.1914,101.9,26.3,-0.12,302884,2769165,0,"杭州南路二段６５巷","華廈(10層以下)",42.0,47.4,0.1932,0.1652,-0.0286],[5043,1,3.46,0.0814,93.1,28.0,-0.043,302943,2769244,0,"金華街","華廈(10層以下)",37.0,40.6,0.0764,0.04,-0.0104],[5044,1,5.58,0.0117,90.2,27.7,-0.171,302880,2769192,0,"杭州南路二段６１巷","華廈(10層以下)",37.0,46.6,0.0431,0.0524,-0.0409],[5045,1,0.65,-0.0718,68.6,23.2,0.078,302991,2769039,0,"潮州街９８巷","無電梯公寓",36.0,60.3,-0.1431,-0.1258,0.0187],[5046,2,4.52,0.0954,113.0,25.7,-0.205,302812,2769161,0,"杭州南路二段６５巷","華廈(10層以下)",36.0,16.5,0.1185,0.0441,-0.0489],[5047,1,3.67,0.0017,103.0,24.8,-0.154,302811,2769144,0,"潮州街","華廈(10層以下)",42.0,20.4,0.0066,-0.0746,-0.0368],[5048,1,-0.14,0.2625,96.7,23.1,0.05,303005,2769077,0,"潮州街９８巷","無電梯公寓",35.0,56.9,0.2013,0.2151,0.012],[5049,1,4.38,0.1107,100.0,26.3,-0.121,302884,2769166,0,"杭州南路二段６５巷","華廈(10層以下)",42.0,47.4,0.1244,0.1133,-0.0288],[5050,1,-0.01,0.0374,83.8,20.5,0.126,302861,2769026,0,"潮州街６０巷","無電梯公寓",13.0,41.4,-0.0496,0.0631,0.03],[5051,2,2.75,0.0793,90.0,27.0,-0.222,302850,2769183,0,"杭州南路二段６５巷","無電梯公寓",41.0,35.2,0.07,0.0336,-0.0529],[5052,2,2.64,0.1659,122.4,27.6,-0.228,302778,2769221,0,"杭州南路二段６１巷","華廈(10層以下)",49.0,37.2,0.2038,0.1291,-0.0545],[5053,0,1.33,0.3081,116.6,24.8,0.269,303002,2769158,0,"潮州街７３巷","無電梯公寓",4.0,29.2,0.2072,0.1912,0.0643],[5054,1,-0.62,0.0839,100.5,23.0,0.069,302998,2769073,0,"金山南路二段１５６巷","無電梯公寓",35.0,23.4,-0.0041,0.0111,0.0164],[5055,1,1.95,-0.0756,91.6,23.3,0.054,302996,2769051,0,"潮州街９８巷","華廈(10層以下)",36.0,40.9,-0.1164,-0.1299,0.0129],[5056,1,0.51,0.1179,101.1,22.7,0.075,302770,2769095,0,"潮州街２６巷","無電梯公寓",42.0,33.4,0.0209,0.0186,0.018],[5057,1,0.2,0.0861,93.0,20.6,0.133,302820,2769043,0,"杭州南路二段９３巷","無電梯公寓",11.0,38.3,-0.0043,0.0809,0.0318],[5058,1,1.27,0.1454,111.6,24.8,-0.124,302844,2769138,0,"潮州街","無電梯公寓",38.0,14.0,0.1009,0.0157,-0.0296],[5059,2,3.01,0.0828,96.6,26.6,-0.231,302820,2769178,1,"杭州南路二段６５巷","無電梯公寓",40.0,35.7,0.0819,-0.0258,-0.0552],[5060,1,0.82,0.1163,94.1,23.4,0.046,303052,2769108,0,"潮州街","無電梯公寓",1.0,38.3,0.0789,0.0737,0.011],[5061,1,0.72,-0.0002,88.7,20.5,0.127,302862,2769023,0,"潮州街６０巷","無電梯公寓",2.0,31.2,-0.0748,-0.0487,0.0302],[5062,1,0.84,0.1869,115.6,22.7,0.098,302972,2769026,0,"潮州街８２巷","無電梯公寓",18.0,14.2,0.1077,0.0938,0.0234],[5063,1,-1.09,0.096,106.2,21.2,0.08,302912,2769028,0,"杭州南路二段９３巷","無電梯公寓",43.0,20.5,0.0039,-0.1236,0.0191],[5064,1,-1.3,0.0976,93.5,22.1,0.062,302898,2769072,0,"潮州街７８巷","無電梯公寓",56.0,46.3,0.0013,-0.0308,0.0149],[5065,1,-2.01,0.0934,82.6,22.1,0.061,302897,2769074,0,"潮州街７８巷","無電梯公寓",53.0,43.6,-0.0023,-0.04,0.0145],[5066,2,-15.52,-0.3139,59.5,9.4,-1.226,306078,2768205,0,"安居街９巷","無電梯公寓",24.0,31.3,-0.0582,-0.0015,-0.2929],[5067,2,-8.59,-0.3817,62.0,13.2,-1.267,305984,2768296,0,"安居街８巷","華廈(10層以下)",36.0,44.7,-0.0927,-0.0399,-0.3025],[5068,2,-14.67,-0.2402,62.8,9.2,-1.159,306138,2768180,0,"和平東路三段","無電梯公寓",4.0,33.5,0.0101,-0.0449,-0.2767],[5069,2,-14.69,-0.3529,62.9,9.2,-1.146,306138,2768174,0,"和平東路三段","無電梯公寓",4.0,19.4,-0.1128,-0.2511,-0.2738],[5070,2,-14.53,-0.3534,62.9,9.3,-1.139,306143,2768170,0,"和平東路三段","無電梯公寓",4.0,19.4,-0.1151,-0.2596,-0.2722],[5071,2,7.56,0.1504,92.7,27.9,-0.758,305150,2768679,0,"和平東路二段３５７巷","無電梯公寓",1.0,21.9,0.3303,-0.011,-0.181],[5072,0,8.59,0.0972,85.3,32.6,0.261,305240,2768563,1,"敦化南路二段１７２巷","無電梯公寓",1.0,36.3,0.0123,0.0209,0.0624],[5073,0,7.78,0.2827,106.0,32.8,0.218,305261,2768540,0,"敦化南路二段１７２巷","無電梯公寓",16.0,32.5,0.1981,0.1749,0.052],[5074,0,9.01,0.0844,88.5,33.2,0.235,305233,2768536,0,"敦化南路二段１７２巷","無電梯公寓",1.0,23.7,0.004,0.059,0.0561],[5075,2,5.34,0.0153,79.4,29.1,-0.491,305240,2768728,0,"四維路２１６巷","無電梯公寓",1.0,34.7,0.1135,-0.0763,-0.1174],[5076,0,12.4,0.0102,81.9,32.4,0.242,305250,2768563,0,"敦化南路二段１７２巷","無電梯公寓",1.0,30.6,-0.0405,0.0008,0.0579],[5077,2,-0.4,-0.2248,70.3,22.5,-0.682,305006,2768716,0,"和平東路二段３１１巷","無電梯公寓",39.0,24.9,-0.1293,-0.0299,-0.163],[5078,2,1.01,0.0125,86.6,21.5,-0.575,304982,2768750,1,"和平東路二段３１１巷","無電梯公寓",1.0,23.7,0.1046,0.0689,-0.1374],[5079,2,6.77,-0.17,74.7,27.4,-0.802,305132,2768674,0,"和平東路三段１巷","無電梯公寓",30.0,23.8,0.0024,-0.0692,-0.1917],[5080,2,6.73,-0.0757,81.9,27.4,-0.801,305133,2768673,0,"和平東路三段１巷","無電梯公寓",30.0,23.8,0.0972,0.0238,-0.1913],[5081,0,9.03,0.1487,95.3,33.2,0.219,305206,2768562,1,"敦化南路二段１７２巷","無電梯公寓",1.0,25.4,0.0657,0.1145,0.0524],[5082,2,0.59,-0.2583,80.3,23.0,-0.641,304957,2768655,0,"和平東路二段２６５巷","住宅大樓(11層+)",39.0,33.6,-0.171,-0.0207,-0.153],[5083,0,9.07,0.0554,86.9,33.2,0.22,305207,2768561,0,"敦化南路二段１７２巷","無電梯公寓",1.0,25.4,-0.0286,0.0223,0.0525],[5084,2,5.8,-0.0606,85.0,22.8,-0.639,304967,2768676,0,"和平東路二段２８３巷","無電梯公寓",7.0,28.2,0.0746,-0.0123,-0.1527],[5085,0,8.86,0.0863,95.0,33.2,0.232,305233,2768535,0,"敦化南路二段１７２巷","無電梯公寓",1.0,23.7,-0.0047,0.0568,0.0553],[5086,2,5.86,0.0789,98.0,22.6,-0.619,304961,2768685,0,"和平東路二段２８３巷","無電梯公寓",7.0,28.3,0.2077,0.1137,-0.1479],[5087,2,1.07,-0.0826,81.0,21.9,-0.636,305001,2768739,0,"和平東路二段３１１巷","無電梯公寓",1.0,28.4,0.0257,-0.016,-0.1519],[5088,2,6.59,-0.2346,87.0,23.6,-0.679,304974,2768651,0,"和平東路二段３５７巷","華廈(10層以下)",44.0,25.5,-0.0789,-0.0512,-0.1622],[5089,2,8.71,0.222,108.3,27.9,-0.758,305150,2768679,1,"和平東路二段３５７巷","無電梯公寓",1.0,34.7,0.4196,0.0766,-0.181],[5090,0,6.24,-0.0367,82.5,32.5,0.18,305177,2768552,0,"敦化南路二段１７２巷","無電梯公寓",55.0,26.9,-0.1487,-0.2532,0.043],[5091,2,-1.17,-0.0677,75.1,22.4,-0.586,304961,2768704,0,"和平東路二段２８３巷","無電梯公寓",54.0,30.2,-0.0114,0.0748,-0.1401],[5092,2,-0.48,-0.1444,75.1,22.4,-0.585,304961,2768705,0,"和平東路二段２８３巷","無電梯公寓",56.0,30.2,-0.0857,0.0146,-0.1398],[5093,2,0.15,0.1303,86.4,27.5,-0.401,303800,2768440,0,"雲和街","無電梯公寓",15.0,27.9,0.192,0.0899,-0.0958],[5094,1,-0.44,0.2512,89.8,26.8,0.032,303859,2768542,0,"新生南路三段２２巷","無電梯公寓",1.0,40.1,0.2201,0.0908,0.0076],[5095,1,-2.1,-0.0858,87.4,26.3,0.031,303844,2768542,0,"新生南路三段２２巷","華廈(10層以下)",42.0,46.1,-0.0795,-0.0761,0.0074],[5096,2,0.84,0.0493,86.0,26.5,-0.369,303792,2768466,0,"雲和街","無電梯公寓",1.0,20.9,0.1193,0.0157,-0.0882],[5097,2,-3.12,-0.1798,70.0,23.3,-0.432,303701,2768483,0,"雲和街９９巷","無電梯公寓",33.0,24.3,-0.1183,-0.0839,-0.1031],[5098,2,0.01,0.0978,90.9,24.0,-0.33,303572,2768421,0,"泰順街５０巷","無電梯公寓",26.0,31.1,0.1296,0.1425,-0.0789],[5099,2,-2.14,-0.214,66.0,23.8,-0.512,303675,2768451,0,"雲和街","無電梯公寓",37.0,32.7,-0.1376,-0.1294,-0.1223],[5100,2,-3.31,0.0557,94.7,23.3,-0.43,303701,2768484,0,"雲和街９９巷","無電梯公寓",33.0,24.3,0.1063,0.1353,-0.1027],[5101,2,0.34,0.0097,84.1,24.4,-0.32,303579,2768405,1,"泰順街５４巷","無電梯公寓",28.0,43.8,0.0329,0.0495,-0.0765],[5102,1,-0.48,-0.0567,93.5,28.7,0.08,303910,2768590,0,"新生南路三段１６巷","華廈(10層以下)",43.0,49.2,-0.0731,-0.0649,0.0191],[5103,1,1.16,0.1082,89.8,27.4,0.034,303877,2768544,0,"新生南路三段２２巷","無電梯公寓",1.0,40.1,0.0878,-0.04,0.0081],[5104,2,0.61,0.0549,92.1,27.4,-0.343,303816,2768460,0,"溫州街","無電梯公寓",26.0,31.5,0.1051,0.064,-0.0819],[5105,2,-1.29,-0.1565,75.2,23.8,-0.422,303627,2768430,0,"泰順街３９巷","無電梯公寓",37.0,35.6,-0.1034,-0.1164,-0.1008],[5106,2,-2.08,-0.0089,80.1,20.1,-0.331,303408,2768543,0,"師大路５９巷","無電梯公寓",42.0,28.7,0.0381,0.0047,-0.079],[5107,1,-1.16,-0.0119,80.3,22.4,0.028,303231,2768585,1,"浦城街１３巷","無電梯公寓",1.0,26.0,-0.0412,-0.0325,0.0067],[5108,1,-1.55,0.0986,96.7,22.5,-0.005,303099,2768592,0,"浦城街４巷","無電梯公寓",43.0,21.3,0.0347,0.0243,-0.0011],[5109,2,0.02,-0.1042,74.4,19.7,-0.309,303390,2768545,0,"師大路５９巷","無電梯公寓",2.0,30.4,-0.0259,-0.0258,-0.0737],[5110,2,-1.12,-0.1589,77.8,20.5,-0.353,303423,2768555,1,"龍泉街","無電梯公寓",42.0,18.0,-0.1056,-0.2134,-0.0844],[5111,2,-2.96,-0.0285,84.7,21.0,-0.4,303482,2768565,0,"泰順街４０巷","無電梯公寓",2.0,24.6,0.0311,-0.0056,-0.0956],[5112,1,-2.72,0.1474,103.5,21.3,-0.061,303275,2768577,0,"浦城街１３巷","無電梯公寓",1.0,19.4,0.1295,0.0267,-0.0146],[5113,2,-2.58,0.0699,115.8,21.2,-0.38,303458,2768540,0,"泰順街４４巷","華廈(10層以下)",44.0,14.7,0.1333,-0.0443,-0.0907],[5114,2,-3.25,0.1497,105.4,20.7,-0.359,303438,2768543,1,"龍泉街","無電梯公寓",12.0,21.1,0.2038,0.0892,-0.0857],[5115,2,-1.37,-0.1252,82.0,20.3,-0.305,303365,2768578,0,"師大路４９巷","無電梯公寓",44.0,26.8,-0.0695,-0.1199,-0.073],[5116,2,-1.79,-0.1191,71.7,19.8,-0.29,303414,2768501,0,"雲和街","無電梯公寓",41.0,30.0,-0.0837,-0.1108,-0.0692],[5117,0,-5.06,0.0645,79.7,20.6,0.144,303249,2768543,0,"師大路６８巷","無電梯公寓",35.0,40.2,-0.0234,0.0142,0.0344],[5118,1,-5.93,-0.031,75.3,19.9,0.121,303274,2768541,0,"師大路６８巷","無電梯公寓",35.0,31.2,-0.1145,-0.1175,0.029],[5119,2,-3.16,-0.0078,84.7,21.1,-0.383,303468,2768496,0,"雲和街","無電梯公寓",25.0,25.7,0.0308,-0.0085,-0.0916],[5120,2,-3.36,-0.0138,84.3,20.8,-0.344,303456,2768495,0,"雲和街","無電梯公寓",25.0,25.7,0.0158,-0.0285,-0.0822],[5121,2,-0.36,0.0109,83.2,19.0,-0.228,303376,2768521,0,"師大路５９巷","無電梯公寓",1.0,32.2,0.069,0.0931,-0.0545],[5122,2,-2.76,-0.098,80.0,20.5,-0.313,303434,2768502,0,"龍泉街","無電梯公寓",1.0,22.7,-0.0584,-0.1141,-0.0747],[5123,0,-4.73,0.2332,110.0,19.1,0.252,303207,2768503,0,"雲和街","無電梯公寓",32.0,37.7,0.1301,0.1631,0.0603],[5124,2,-4.63,-0.0711,78.2,19.1,-0.264,303388,2768520,0,"師大路５９巷","無電梯公寓",53.0,37.1,-0.0074,0.0437,-0.0631],[5125,0,12.35,0.024,81.9,33.1,0.135,304387,2768765,0,"瑞安街","無電梯公寓",2.0,32.6,0.008,-0.0236,0.0323],[5126,0,0.08,-0.0105,89.5,22.7,0.284,304508,2768773,0,"和平東路二段１０７巷","華廈(10層以下)",32.0,46.9,-0.087,-0.0431,0.0679],[5127,0,1.79,0.3567,114.8,27.9,0.175,304452,2768870,0,"瑞安街２５６巷","無電梯公寓",6.0,40.1,0.2784,0.2862,0.0419],[5128,0,6.98,0.0646,101.5,31.8,0.198,304408,2768790,0,"瑞安街","華廈(10層以下)",41.0,31.4,0.0078,0.0334,0.0473],[5129,0,6.93,0.0802,103.0,31.7,0.198,304408,2768790,1,"瑞安街","華廈(10層以下)",41.0,31.6,0.0234,0.0488,0.0473],[5130,0,3.04,0.0517,93.3,28.1,0.211,304450,2768852,0,"瑞安街","無電梯公寓",14.0,24.5,-0.0375,-0.0323,0.0504],[5131,0,10.98,0.1083,109.8,34.3,0.19,304382,2768801,0,"瑞安街２７６巷","華廈(10層以下)",14.0,34.0,0.0781,0.0507,0.0453],[5132,0,2.19,0.2775,111.7,18.1,0.295,303291,2768458,0,"師大路８０巷","透天厝",17.0,58.2,0.1507,0.2134,0.0706],[5133,0,-4.61,0.0042,88.1,18.2,0.297,303297,2768458,0,"師大路８０巷","無電梯公寓",11.0,31.8,-0.0947,-0.1563,0.0709],[5134,1,-5.47,-0.1107,77.7,17.0,-0.014,303290,2768404,0,"師大路９２巷","華廈(10層以下)",39.0,42.7,-0.126,-0.087,-0.0034],[5135,1,-4.45,-0.1874,86.4,16.6,-0.117,303274,2768375,0,"師大路９２巷","華廈(10層以下)",36.0,16.7,-0.1777,-0.2795,-0.028],[5136,1,-4.36,-0.175,77.9,17.0,-0.019,303291,2768404,0,"師大路９２巷","華廈(10層以下)",39.0,42.7,-0.1803,-0.1158,-0.0045],[5137,2,-2.53,-0.0806,91.4,18.5,-0.235,303371,2768390,0,"師大路１０５巷","華廈(10層以下)",25.0,38.9,-0.0346,-0.0211,-0.0562],[5138,1,-4.24,0.022,102.0,16.7,-0.146,303283,2768373,0,"師大路９２巷","華廈(10層以下)",36.0,41.7,0.0363,0.0836,-0.0348],[5139,1,-4.73,0.1013,96.6,17.5,-0.048,304624,2770635,0,"忠孝東路三段２５１巷","華廈(10層以下)",28.0,40.4,0.0973,0.0798,-0.0115],[5140,1,-5.05,0.054,84.7,16.5,-0.107,304668,2770642,0,"忠孝東路三段２５１巷","無電梯公寓",1.0,33.0,0.054,-0.0804,-0.0256],[5141,1,-3.1,0.1096,91.2,20.2,0.039,304569,2770666,0,"忠孝東路三段２３７巷","無電梯公寓",3.0,28.9,0.0716,0.0114,0.0093],[5142,1,-3.96,-0.3967,67.1,17.9,-0.041,304619,2770634,1,"忠孝東路三段２５１巷","華廈(10層以下)",28.0,26.1,-0.4,-0.3786,-0.0097],[5143,1,-2.96,0.0581,90.5,20.2,0.038,304569,2770666,0,"忠孝東路三段２３７巷","無電梯公寓",3.0,31.9,0.0163,-0.0436,0.0092],[5144,1,-6.91,0.0689,84.9,19.0,-0.006,304616,2770676,0,"忠孝東路三段２５１巷","無電梯公寓",55.0,29.7,-0.0007,0.0616,-0.0015],[5145,1,-7.93,0.0546,84.2,17.7,-0.06,304645,2770677,0,"忠孝東路三段２５１巷","無電梯公寓",57.0,29.7,-0.006,0.0993,-0.0144],[5146,2,-2.65,-0.1608,67.0,20.3,-0.29,303434,2768482,1,"龍泉街","無電梯公寓",1.0,37.3,-0.1204,-0.0546,-0.0692],[5147,0,-4.71,0.378,122.6,18.2,0.342,303273,2768474,0,"師大路８０巷","無電梯公寓",2.0,22.8,0.2662,0.1656,0.0818],[5148,2,-3.01,0.0415,87.3,19.8,-0.269,303436,2768459,0,"泰順街５０巷","無電梯公寓",2.0,24.1,0.0706,0.0075,-0.0641],[5149,2,-2.94,0.0278,90.9,19.8,-0.266,303435,2768458,0,"泰順街５０巷","無電梯公寓",2.0,24.1,0.0525,-0.0066,-0.0635],[5150,1,2.52,-0.0761,70.5,26.9,-0.136,303792,2767825,0,"新生南路三段９４巷","無電梯公寓",38.0,39.3,-0.1095,-0.1416,-0.0325],[5151,1,7.2,0.0443,92.0,28.7,-0.138,303811,2767823,0,"新生南路三段","華廈(10層以下)",21.0,36.9,0.058,0.0378,-0.033],[5152,2,-1.48,-0.1037,70.8,23.7,-0.665,303948,2770836,0,"市民大道三段","無電梯公寓",32.0,29.6,-0.0024,-0.0105,-0.1588],[5153,2,-0.15,-0.2446,76.0,22.1,-0.599,303858,2770841,0,"八德路二段","華廈(10層以下)",36.0,29.4,-0.1103,-0.0987,-0.1431],[5154,2,-0.41,-0.168,87.5,22.1,-0.595,303857,2770840,0,"八德路二段","華廈(10層以下)",36.0,29.4,-0.0432,-0.0391,-0.1421],[5155,2,0.28,0.0134,99.0,23.7,-0.327,303564,2768347,1,"泰順街６０巷","華廈(10層以下)",48.0,17.6,0.0491,-0.0169,-0.0782],[5156,2,-0.67,-0.0641,77.7,23.0,-0.299,303544,2768414,0,"泰順街５４巷","無電梯公寓",26.0,30.6,-0.0413,-0.0383,-0.0713],[5157,2,-2.97,0.0391,86.9,20.6,-0.26,303458,2768437,0,"泰順街５０巷","無電梯公寓",30.0,29.9,0.0514,0.0357,-0.0621],[5158,2,-0.76,0.0451,86.6,21.0,-0.296,303513,2768310,0,"泰順街６２巷","無電梯公寓",1.0,25.4,0.0856,0.0232,-0.0706],[5159,2,-1.61,0.033,84.0,20.6,-0.228,303459,2768423,0,"泰順街５４巷","無電梯公寓",2.0,29.2,0.0578,0.0298,-0.0545],[5160,2,-1.69,0.0211,85.8,22.0,-0.339,303551,2768316,0,"泰順街６２巷","無電梯公寓",42.0,31.6,0.0435,0.0341,-0.081],[5161,2,-2.99,0.0939,114.3,20.9,-0.321,303522,2768296,0,"泰順街６２巷","華廈(10層以下)",45.0,35.0,0.1632,0.1237,-0.0768],[5162,2,0.11,-0.1442,72.8,23.7,-0.348,303574,2768333,0,"泰順街６２巷","無電梯公寓",37.0,30.2,-0.1181,-0.1237,-0.0831],[5163,2,-1.38,-0.0129,82.2,21.9,-0.303,303510,2768439,0,"泰順街５０巷","無電梯公寓",10.0,26.5,0.0169,-0.0153,-0.0723],[5164,2,-1.27,0.0372,85.6,22.6,-0.274,303524,2768415,0,"泰順街５４巷","無電梯公寓",26.0,34.1,0.0508,0.0475,-0.0654],[5165,2,-1.27,-0.0647,78.0,22.7,-0.292,303533,2768418,0,"泰順街５４巷","無電梯公寓",26.0,32.3,-0.0486,-0.055,-0.0696],[5166,2,-2.43,0.0066,87.0,21.5,-0.326,303537,2768312,0,"泰順街６２巷","無電梯公寓",40.0,28.9,0.0215,-0.0115,-0.0779],[5167,2,-2.38,-0.1705,75.0,21.4,-0.319,303531,2768311,0,"泰順街６２巷","無電梯公寓",42.0,34.0,-0.162,-0.1704,-0.0762],[5168,2,-1.72,-0.0697,81.6,22.2,-0.305,303534,2768334,0,"泰順街６２巷","無電梯公寓",42.0,37.4,-0.0631,-0.0548,-0.0728],[5169,2,-4.83,-0.2226,73.3,18.0,-0.369,303349,2768321,0,"師大路１１７巷","無電梯公寓",38.0,28.2,-0.1984,-0.2387,-0.0882],[5170,2,1.19,-0.0136,96.2,22.7,-0.291,303533,2768350,0,"泰順街６０巷","華廈(10層以下)",31.0,44.2,0.0363,0.0632,-0.0696],[5171,2,0.64,0.0791,105.2,22.2,-0.265,303517,2768350,0,"泰順街６０巷","華廈(10層以下)",31.0,44.2,0.1252,0.1535,-0.0632],[5172,2,-4.83,-0.0738,85.1,18.0,-0.366,303348,2768322,0,"師大路１１７巷","無電梯公寓",38.0,28.2,-0.0502,-0.0904,-0.0875],[5173,2,-3.25,-0.014,82.0,19.4,-0.194,303429,2768386,0,"泰順街６０巷","無電梯公寓",14.0,43.0,-0.0077,0.0624,-0.0464],[5174,2,-1.29,0.1187,125.4,21.3,-0.24,303497,2768336,0,"泰順街６０巷","華廈(10層以下)",48.0,16.5,0.1401,0.0205,-0.0573],[5175,2,0.43,-0.0378,83.7,24.0,-0.306,303564,2768388,0,"泰順街５４巷","無電梯公寓",28.0,38.2,-0.0105,-0.0139,-0.0732],[5176,2,1.46,-0.1709,81.4,23.1,-0.273,303531,2768375,0,"泰順街６０巷","華廈(10層以下)",32.0,47.9,-0.1099,-0.0887,-0.0652],[5177,2,-1.62,0.0899,96.2,20.6,-0.229,303458,2768424,0,"泰順街５４巷","無電梯公寓",2.0,28.9,0.1174,0.0627,-0.0548],[5178,2,-3.01,-0.1612,72.6,19.1,-0.242,303397,2768385,0,"師大路１０５巷","無電梯公寓",14.0,42.0,-0.1361,-0.0582,-0.0577],[5179,2,-0.12,-0.1979,81.1,18.1,-0.445,303313,2768247,0,"師大路１３５巷","無電梯公寓",58.0,22.6,-0.1342,-0.0375,-0.1062],[5180,1,-0.49,0.0021,75.0,24.2,-0.122,303652,2768117,0,"羅斯福路三段２６９巷","無電梯公寓",32.0,41.3,-0.0236,-0.055,-0.0292],[5181,1,6.79,0.047,91.8,30.5,-0.13,303799,2768138,0,"溫州街","華廈(10層以下)",21.0,32.7,0.0692,0.0393,-0.0311],[5182,1,1.8,0.0147,95.0,24.1,-0.109,303653,2768112,0,"羅斯福路三段２６９巷","華廈(10層以下)",16.0,19.9,0.0301,-0.0512,-0.0261],[5183,1,5.27,0.2966,120.0,27.3,-0.116,303744,2768080,0,"溫州街７４巷","華廈(10層以下)",20.0,43.8,0.33,0.3317,-0.0277],[5184,1,1.15,-0.0084,86.6,24.6,-0.084,303678,2768080,0,"溫州街７４巷","無電梯公寓",18.0,17.3,-0.0309,-0.0764,-0.02],[5185,2,4.14,-0.0777,80.8,24.9,-0.256,303663,2768180,0,"羅斯福路三段２６９巷","華廈(10層以下)",1.0,47.1,0.005,0.0041,-0.0611],[5186,1,6.05,0.0591,108.0,28.6,-0.123,303776,2768096,1,"溫州街","華廈(10層以下)",21.0,13.9,0.0824,0.0447,-0.0293],[5187,2,1.65,-0.0272,77.5,24.1,-0.232,303642,2768156,0,"羅斯福路三段２６９巷","無電梯公寓",1.0,33.5,0.0059,-0.0375,-0.0555],[5188,2,2.32,-0.0223,93.5,24.2,-0.215,303646,2768151,0,"羅斯福路三段２８３巷","華廈(10層以下)",23.0,33.2,0.0245,-0.0293,-0.0513],[5189,1,3.71,0.0483,84.2,28.1,-0.153,303743,2768146,0,"溫州街７４巷","無電梯公寓",18.0,36.8,0.0474,0.0219,-0.0366],[5190,1,6.0,0.0513,99.7,28.8,-0.123,303781,2768096,0,"溫州街","華廈(10層以下)",21.0,32.1,0.0758,0.0498,-0.0293],[5191,2,0.47,0.2949,112.3,22.8,-0.255,303614,2768160,1,"羅斯福路三段２６９巷","無電梯公寓",1.0,36.8,0.326,0.26,-0.0609],[5192,1,5.32,-0.2608,79.6,31.6,-0.112,303829,2768095,0,"新生南路三段６０巷","華廈(10層以下)",42.0,42.7,-0.2384,-0.3014,-0.0267],[5193,1,2.0,-0.0814,82.1,26.5,-0.142,303715,2768106,0,"溫州街６８巷","無電梯公寓",37.0,34.1,-0.0956,-0.1635,-0.034],[5194,1,1.96,-0.0358,86.0,25.3,-0.002,305633,2770245,0,"安和路一段２１巷","華廈(10層以下)",42.0,56.5,-0.0589,0.0466,-0.0005],[5195,1,-0.4,0.2024,107.6,20.1,-0.007,305711,2770263,0,"忠孝東路四段２１６巷","華廈(10層以下)",36.0,40.8,0.1631,0.178,-0.0016],[5196,0,-4.03,0.4121,114.3,17.7,0.237,305494,2770631,0,"敦化南路一段１７７巷","無電梯公寓",30.0,42.0,0.2844,0.2489,0.0565],[5197,1,0.61,0.0244,88.9,19.8,-0.067,305547,2770401,0,"忠孝東路四段１７０巷","華廈(10層以下)",23.0,43.9,0.0152,-0.0177,-0.016],[5198,1,2.67,0.042,96.4,21.5,-0.046,305755,2770227,0,"仁愛路四段３４５巷","華廈(10層以下)",17.0,40.1,0.0322,0.0579,-0.0111],[5199,1,4.2,0.1505,112.3,23.3,0.053,305693,2770198,0,"仁愛路四段１５１巷","華廈(10層以下)",12.0,28.4,0.1204,0.0794,0.0127],[5200,1,3.81,-0.0282,86.1,21.8,-0.083,305642,2770320,0,"忠孝東路四段１７０巷","華廈(10層以下)",12.0,48.2,-0.0172,-0.0244,-0.0199],[5201,1,2.84,-0.0161,90.4,21.8,0.004,305711,2770227,0,"仁愛路四段３４５巷","華廈(10層以下)",16.0,45.1,-0.0432,-0.0295,0.0011],[5202,1,5.03,0.0039,93.1,24.5,-0.018,305597,2770275,0,"安和路一段２１巷","華廈(10層以下)",25.0,53.7,-0.0138,-0.0706,-0.0043],[5203,1,1.14,0.1115,117.9,19.5,-0.068,305566,2770399,0,"忠孝東路四段１７０巷","華廈(10層以下)",23.0,30.1,0.095,0.1577,-0.0163],[5204,1,-0.87,-0.0141,98.5,18.5,0.01,305729,2770292,0,"忠孝東路四段２１６巷","華廈(10層以下)",36.0,41.8,-0.0582,-0.0014,0.0024],[5205,1,2.8,-0.0106,98.6,21.5,-0.03,305737,2770227,0,"仁愛路四段３４５巷","華廈(10層以下)",17.0,41.9,-0.0232,0.0676,-0.0072],[5206,0,-3.66,-0.0804,86.2,17.3,0.165,305518,2770638,0,"敦化南路一段１７７巷","無電梯公寓",34.0,27.8,-0.188,-0.185,0.0393],[5207,1,1.68,-0.1528,85.9,19.8,-0.064,305546,2770400,0,"忠孝東路四段１７０巷","華廈(10層以下)",23.0,43.9,-0.1506,-0.1068,-0.0152],[5208,1,2.12,-0.1374,87.0,20.6,-0.035,305557,2770371,0,"敦化南路一段２３３巷","華廈(10層以下)",23.0,43.8,-0.1416,-0.0942,-0.0085],[5209,1,-2.88,0.1624,111.5,19.9,-0.021,305729,2770263,1,"忠孝東路四段２１６巷","無電梯公寓",59.0,22.4,0.0659,0.1038,-0.0049]]};

    // =========================================================================
    // DATA INITIALIZATION (Full 5,209 Authentic Records, 100% Aligned by mgwr_id)
    // =========================================================================
    const G_NAMES = ["高", "中", "低"];
    const ALL_RECORDS = PAYLOAD.records.map(r => {
      const pOrig = r[4];
      const b0Ln = r[16];
      const pBase0 = pOrig * Math.exp(-b0Ln);
      const b0Pct = (Math.exp(b0Ln) - 1.0) * 100.0;
      const b0Wan = pOrig - pBase0;
      const rawBt = r[11] || "";
      let shortBt = "大樓";
      if (rawBt.includes("公寓")) shortBt = "公寓";
      else if (rawBt.includes("華廈")) shortBt = "華廈";
      else if (rawBt.includes("透天")) shortBt = "透天";
      return {
        id: r[0],
        gCode: r[1],
        g: G_NAMES[r[1]],
        gx: r[2],
        gy: r[3],
        p: pOrig,
        pBase0: pBase0,
        pAdj: pOrig,
        b0Pct: b0Pct,
        b0Wan: b0Wan,
        rawG: r[5],
        b0: r[6],
        x: r[7],
        y: r[8],
        addr: r[10],
        btype: r[11],
        shortBt: shortBt,
        age: r[12],
        areaPing: r[13],
        gyNob0: r[14],
        gyMgwr: r[15],
        b0Ln: b0Ln,
        px: r[2],
        py: r[3]
      };
    });

    const RECORDS_BY_GROUP = {
      "高": ALL_RECORDS.filter(r => r.g === "高"),
      "中": ALL_RECORDS.filter(r => r.g === "中"),
      "低": ALL_RECORDS.filter(r => r.g === "低")
    };

    const MAP_BOUNDS = (() => {
      let minX = Infinity, maxX = -Infinity, minY = Infinity, maxY = -Infinity;
      PAYLOAD.rings.forEach(ring => {
        for (let i = 0; i < ring.length; i++) {
          const x = ring[i][0], y = ring[i][1];
          if (x < minX) minX = x;
          if (x > maxX) maxX = x;
          if (y < minY) minY = y;
          if (y > maxY) maxY = y;
        }
      });
      return { minX, maxX, minY, maxY, spanX: Math.max(1, maxX - minX), spanY: Math.max(1, maxY - minY) };
    })();

    const DISTRICT_MEAN_GCR = ALL_RECORDS.reduce((acc, r) => acc + r.rawG, 0) / ALL_RECORDS.length;
    const DEFAULT_INSPECTOR_PT = ALL_RECORDS.find(r => r.id === 287) || ALL_RECORDS[0];

    // Fix E-10: Normalize -0.0 / -0.00 to +0.0 / +0.00
    function fmtSigned(val, digits = 1) {
      const thresh = Math.pow(10, -(digits + 1)) * 5;
      const clean = Math.abs(val) < thresh ? 0 : val;
      return `${clean >= 0 ? "+" : ""}${clean.toFixed(digits)}`;
    }

    const GROUP_META = {
      "高": {
        name: "高基底溢價區",
        color: "#C0392B",
        rgba: "rgba(192, 57, 43, 0.72)",
        fadedRgba: "rgba(192, 57, 43, 0.08)",
        pctOrig: 0.84,
        pctNob0: 1.12,
        pctMgwr: 2.58
      },
      "中": {
        name: "中基底溢價區",
        color: "#E67E22",
        rgba: "rgba(230, 126, 34, 0.76)",
        fadedRgba: "rgba(230, 126, 34, 0.08)",
        pctOrig: 4.04,
        pctNob0: 3.85,
        pctMgwr: 2.58
      },
      "低": {
        name: "低基底溢價區",
        color: "#5D6D7E",
        rgba: "rgba(93, 109, 126, 0.72)",
        fadedRgba: "rgba(93, 109, 126, 0.08)",
        pctOrig: -2.05,
        pctNob0: 2.34,
        pctMgwr: 2.58
      }
    };

    const state = {
      showPooledLine: true,
      showSubgroupLines: true,
      showSubgroupColors: true,
      locationGapPct: 100,
      removalMode: "NOB0", // Default to Stage 1 ("NOB0" | "MGWR")
      mapColorMode: "GROUP", // "GROUP" | "B0" | "GCR"
      spotlightGroup: "ALL", // "ALL" | "高" | "中" | "低"
      activeBookmark: null, // null | "FOOTHILL" | "PARK_CORE" | "COMM_CORRIDOR" | "SCATTER_TL" | "SCATTER_BR"

      brushBox: null,
      brushMode: null,
      scatterDragged: false, // Fix E-01
      dragStartPx: null,
      dragCurrPx: null,
      panInitBox: null,
      panStartData: null,

      mapBrushBox: null,
      mapBrushMode: null,
      mapDragged: false, // Fix E-01
      mapDragStartPx: null,
      mapDragCurrPx: null,
      mapPanInitBox: null,
      mapPanStartData: null,

      brushedIdSet: null,
      brushRefMeanY: null,
      brushInitYBounds: null,

      hoveredPoint: null,
      pinnedPoint: null,
      displayedPoint: DEFAULT_INSPECTOR_PT, // Fix E-02: Always keep Window B synced with slider
      renderedPoints: ALL_RECORDS,
      demoTimer: null,
      activeStoryStep: 3,
      maximizedPanelId: null,
      maximizedTopId: null,
      foldedPanels: {
        panelScatter: false,
        panelMap: false,
        panelControls: false
      }
    };

    function getActiveDataset() {
      const gap = state.locationGapPct / 100.0;
      const useNob0 = state.removalMode === "NOB0";
      const removeFrac = 1.0 - gap;
      for (let i = 0; i < ALL_RECORDS.length; i++) {
        const pt = ALL_RECORDS[i];
        const targetY = useNob0 ? pt.gyNob0 : pt.gyMgwr;
        pt.px = pt.gx;
        pt.py = gap * pt.gy + removeFrac * targetY;
        pt.pAdj = pt.p * Math.exp(-removeFrac * pt.b0Ln);
      }

      if (state.brushBox && state.brushedIdSet && state.brushedIdSet.size > 0 && !state.brushMode && state.brushInitYBounds && typeof state.brushRefMeanY === "number") {
        let sumY = 0, cnt = 0;
        for (let i = 0; i < ALL_RECORDS.length; i++) {
          if (state.brushedIdSet.has(ALL_RECORDS[i].id)) {
            sumY += ALL_RECORDS[i].py;
            cnt++;
          }
        }
        if (cnt > 0) {
          const curMeanY = sumY / cnt;
          const dyShift = curMeanY - state.brushRefMeanY;
          state.brushBox.yMin = state.brushInitYBounds.yMin + dyShift;
          state.brushBox.yMax = state.brushInitYBounds.yMax + dyShift;
        }
      }

      state.renderedPoints = ALL_RECORDS;
      return ALL_RECORDS;
    }

    function syncBrushedIdSetFromBox() {
      if (state.brushBox) {
        const b = state.brushBox;
        const set = new Set();
        let sumY = 0, cnt = 0;
        for (let i = 0; i < ALL_RECORDS.length; i++) {
          const pt = ALL_RECORDS[i];
          if (pt.px >= b.xMin && pt.px <= b.xMax && pt.py >= b.yMin && pt.py <= b.yMax) {
            if (state.spotlightGroup === "ALL" || pt.g === state.spotlightGroup) {
              set.add(pt.id);
              sumY += pt.py;
              cnt++;
            }
          }
        }
        state.brushedIdSet = set;
        state.brushRefMeanY = cnt > 0 ? (sumY / cnt) : 0;
        state.brushInitYBounds = { yMin: b.yMin, yMax: b.yMax };
      } else if (state.mapBrushBox) {
        const mb = state.mapBrushBox;
        const set = new Set();
        for (let i = 0; i < ALL_RECORDS.length; i++) {
          const pt = ALL_RECORDS[i];
          if (pt.x >= mb.xMin && pt.x <= mb.xMax && pt.y >= mb.yMin && pt.y <= mb.yMax) {
            if (state.spotlightGroup === "ALL" || pt.g === state.spotlightGroup) {
              set.add(pt.id);
            }
          }
        }
        state.brushedIdSet = set;
        state.brushRefMeanY = null;
        state.brushInitYBounds = null;
      } else {
        state.brushedIdSet = null;
        state.brushRefMeanY = null;
        state.brushInitYBounds = null;
      }
    }

    function isPointSelected(pt) {
      if (state.brushedIdSet) {
        return state.brushedIdSet.has(pt.id);
      }
      if (state.spotlightGroup !== "ALL" && pt.g !== state.spotlightGroup) {
        return false;
      }
      return true;
    }

    function hasActiveBrush() {
      return Boolean(state.brushBox || state.mapBrushBox);
    }

    function setupCanvas(canvas) {
      const wrap = canvas.parentElement;
      const rect = wrap ? wrap.getBoundingClientRect() : canvas.getBoundingClientRect();
      if (rect.width < 10 || rect.height < 10) return null;
      const dpr = Math.min(Math.max(window.devicePixelRatio || 1, 1), 3);
      const w = rect.width;
      const h = rect.height;
      const targetW = Math.max(1, Math.round(w * dpr));
      const targetH = Math.max(1, Math.round(h * dpr));
      if (canvas.width !== targetW || canvas.height !== targetH) {
        canvas.width = targetW;
        canvas.height = targetH;
      }
      const ctx = canvas.getContext("2d");
      ctx.setTransform(targetW / w, 0, 0, targetH / h, 0, 0);
      return { ctx, w, h };
    }

    function computeOLS(pts) {
      const n = pts.length;
      if (n === 0) return { meanX: 0, meanY: 0, slope: 0, varX: 0 };
      let sx = 0, sy = 0;
      for (let i = 0; i < n; i++) {
        sx += pts[i].px;
        sy += pts[i].py;
      }
      const meanX = sx / n;
      const meanY = sy / n;
      if (n < 2) return { meanX, meanY, slope: 0, varX: 0 };
      let num = 0, den = 0;
      for (let i = 0; i < n; i++) {
        const dx = pts[i].px - meanX;
        num += dx * (pts[i].py - meanY);
        den += dx * dx;
      }
      return { meanX, meanY, slope: den > 1e-9 ? num / den : 0, varX: den / n };
    }

    function getGroupDynamicPct10pp(gKey) {
      const gm = GROUP_META[gKey];
      const gap = state.locationGapPct / 100.0;
      const targetPct = state.removalMode === "NOB0" ? gm.pctNob0 : gm.pctMgwr;
      return gap * gm.pctOrig + (1.0 - gap) * targetPct;
    }

    // =========================================================================
    // UNCONDITIONAL READOUT UPDATER (Shared Frame Stats, Zero Redundant Scans)
    // =========================================================================
    function updateAllReadouts(frameStats) {
      // 1. Update Subgroup Legend Slopes (Formal HC3 significance only at 100%)
      ["低", "中", "高"].forEach(gKey => {
        const dynPct10 = getGroupDynamicPct10pp(gKey);
        const legId = gKey === "高" ? "legSlopeHigh" : (gKey === "中" ? "legSlopeMid" : "legSlopeLow");
        const legEl = document.getElementById(legId);
        if (legEl) {
          if (state.locationGapPct === 100) {
            const initTag = gKey === "高" ? " n.s." : " ***";
            legEl.textContent = `${gKey}溢價 (${fmtSigned(dynPct10, 2)}%${initTag})`;
          } else {
            legEl.textContent = `${gKey}溢價 (${fmtSigned(dynPct10, 2)}%)`;
          }
        }
      });

      // 2. Update Header Pooled Slope & Significance Badge (Fix E-04)
      const displayPct10pp = frameStats.displayPct10pp;
      document.getElementById("metricGapPct").textContent = `${state.locationGapPct}%`;
      document.getElementById("badgeLocationGap").textContent = `${state.locationGapPct}%`;

      const slopeEl = document.getElementById("metricPooledSlope");
      const sigBadgeEl = document.getElementById("metricPooledSigBadge");

      if (displayPct10pp <= -1.2) {
        slopeEl.textContent = `${fmtSigned(displayPct10pp, 2)}%***`;
        slopeEl.className = "mono-num slope-val slope-neg";
        if (sigBadgeEl) {
          sigBadgeEl.textContent = "顯著負向 p<0.001";
          sigBadgeEl.className = "sig-badge sig-neg";
        }
      } else if (Math.abs(displayPct10pp) < 1.2) {
        slopeEl.textContent = `${fmtSigned(displayPct10pp, 2)}%`;
        slopeEl.className = "mono-num slope-val slope-neu";
        if (sigBadgeEl) {
          sigBadgeEl.textContent = "不顯著 n.s.";
          sigBadgeEl.className = "sig-badge sig-neu";
        }
      } else if (state.removalMode === "NOB0") {
        slopeEl.textContent = `${fmtSigned(displayPct10pp, 2)}%`;
        slopeEl.className = "mono-num slope-val slope-pos";
        if (sigBadgeEl) {
          sigBadgeEl.textContent = "HC3 t=4.71｜群聚 t=2.35 (參考)";
          sigBadgeEl.className = "sig-badge sig-nob0";
        }
      } else {
        slopeEl.textContent = `${fmtSigned(displayPct10pp, 2)}%`;
        slopeEl.className = "mono-num slope-val slope-pos";
        if (sigBadgeEl) {
          sigBadgeEl.textContent = "95%不顯著 (p=0.056)";
          sigBadgeEl.className = "sig-badge sig-mgwr";
        }
      }

      // 3. Update Window A (Macro Subsample Analysis)
      updateBrushAnalysisWindow(frameStats.selectedPts);

      // 4. Update Window B (Micro Inspector — Fix E-02: always update displayedPoint!)
      const activeInspPt = state.pinnedPoint || state.hoveredPoint || state.displayedPoint || DEFAULT_INSPECTOR_PT;
      if (activeInspPt) {
        state.displayedPoint = activeInspPt;
        updateInspectorCard(activeInspPt, Boolean(state.pinnedPoint));
      }
    }

    // Update Dedicated Window A: 框選與分群子樣本分析
    function updateBrushAnalysisWindow(fullSelPts) {
      const n = fullSelPts.length;
      const totalN = ALL_RECORDS.length;
      const sharePct = ((n / totalN) * 100.0).toFixed(1);

      const badgeEl = document.getElementById("brushStatusBadge");
      const badgeStyles = {
        FOOTHILL: { text: `📍 東南山麓高綠覆群 (${n.toLocaleString()} 筆 · ${sharePct}%)`, bg: "#065F46" },
        PARK_CORE: { text: `📍 大安森林公園核心 (${n.toLocaleString()} 筆 · ${sharePct}%)`, bg: "#92400E" },
        COMM_CORRIDOR: { text: `📍 忠孝敦南商業走廊 (${n.toLocaleString()} 筆 · ${sharePct}%)`, bg: "#9F1239" },
        SCATTER_TL: { text: `🔍 散佈圖左上高價群 (${n.toLocaleString()} 筆 · ${sharePct}%)`, bg: "#C0392B" },
        SCATTER_BR: { text: `🔍 散佈圖右下高綠覆群 (${n.toLocaleString()} 筆 · ${sharePct}%)`, bg: "#065F46" }
      };

      if (state.activeBookmark && badgeStyles[state.activeBookmark]) {
        badgeEl.textContent = badgeStyles[state.activeBookmark].text;
        badgeEl.style.background = badgeStyles[state.activeBookmark].bg;
      } else if (state.mapBrushBox) {
        badgeEl.textContent = `地圖自由框選 (${n.toLocaleString()} 筆 · ${sharePct}%)`;
        badgeEl.style.background = "#0F766E";
      } else if (state.brushBox) {
        badgeEl.textContent = `散佈圖自由框選 (${n.toLocaleString()} 筆 · ${sharePct}%)`;
        badgeEl.style.background = "#0F766E";
      } else if (state.spotlightGroup !== "ALL") {
        badgeEl.textContent = `${state.spotlightGroup}基底溢價區 (${n.toLocaleString()} 筆 · ${sharePct}%)`;
        badgeEl.style.background = GROUP_META[state.spotlightGroup]?.color || "#1E293B";
      } else {
        badgeEl.textContent = `全區母體 (n = ${totalN.toLocaleString()} 筆 · 100%)`;
        badgeEl.style.background = "#0F172A";
      }

      // Tier 3: n === 0 (Empty selection)
      if (n === 0) {
        document.getElementById("brushCardCount").textContent = "0 筆";
        document.getElementById("brushBarHigh").style.width = "0%";
        document.getElementById("brushBarMid").style.width = "0%";
        document.getElementById("brushBarLow").style.width = "0%";
        document.getElementById("brushCardTierMix").textContent = "框選區無樣本";
        document.getElementById("brushCardPrice").textContent = "—";
        const b0SubEl = document.getElementById("brushCardB0Sub");
        b0SubEl.textContent = "請重新框選範圍";
        b0SubEl.style.color = "#64748B";
        document.getElementById("brushCardGcr").textContent = "—";
        document.getElementById("brushCardGcrDiff").textContent = "—";
        document.getElementById("brushCardCentroid").textContent = "(—, —)";
        const centSubEl = document.getElementById("brushCardCentroidSub");
        if (centSubEl) {
          centSubEl.textContent = "無樣本·未定重心";
          centSubEl.style.color = "#64748B";
        }
        const centFullEl = document.getElementById("brushCentroidFullNote");
        if (centFullEl) {
          centFullEl.textContent = "框選範圍內無交易樣本，請重新拖曳框選區域或點擊上方分群／書籤";
        }
        document.getElementById("brushCardBtype").textContent = "無樣本";
        document.getElementById("brushCardAgeArea").textContent = "—";
        return;
      }

      let cHigh = 0, cMid = 0, cLow = 0;
      let sumOrigP = 0, sumBase0P = 0, sumAdjP = 0, sumG = 0, sumB0Ln = 0;
      let sumPx = 0, sumPy = 0, sumAge = 0, sumArea = 0;
      const btCounts = { "大樓": 0, "華廈": 0, "公寓": 0, "透天": 0 };

      for (let i = 0; i < n; i++) {
        const r = fullSelPts[i];
        if (r.gCode === 0) cHigh++;
        else if (r.gCode === 1) cMid++;
        else cLow++;
        sumOrigP += r.p;
        sumBase0P += r.pBase0;
        sumAdjP += r.pAdj;
        sumG += r.rawG;
        sumB0Ln += r.b0Ln;
        sumPx += r.px;
        sumPy += r.py;
        sumAge += r.age;
        sumArea += r.areaPing;
        btCounts[r.shortBt] = (btCounts[r.shortBt] || 0) + 1;
      }

      // Card 1: Count & 3-Tier Mix
      const pHigh = Math.round((cHigh / n) * 100);
      const pMid = Math.round((cMid / n) * 100);
      const pLow = Math.max(0, 100 - pHigh - pMid);
      document.getElementById("brushCardCount").textContent = `${n.toLocaleString()} 筆`;
      document.getElementById("brushBarHigh").style.width = `${pHigh}%`;
      document.getElementById("brushBarMid").style.width = `${pMid}%`;
      document.getElementById("brushBarLow").style.width = `${pLow}%`;
      document.getElementById("brushCardTierMix").textContent = `高${pHigh}% 中${pMid}% 低${pLow}%`;

      // Card 2: Raw Mean Price -> Location-Adjusted Mean Price
      const avgOrigP = sumOrigP / n;
      const avgBase0P = sumBase0P / n;
      const avgAdjP = sumAdjP / n;
      const avgB0Wan = avgOrigP - avgBase0P;
      const avgB0Ln = sumB0Ln / n;
      const avgB0Pct = (Math.exp(avgB0Ln) - 1.0) * 100.0;
      const targetShowP = state.locationGapPct === 100 ? avgBase0P : avgAdjP;

      document.getElementById("brushCardPrice").textContent = `${avgOrigP.toFixed(1)}→${targetShowP.toFixed(1)}萬`;
      const b0SubEl = document.getElementById("brushCardB0Sub");
      b0SubEl.textContent = `溢價 ${fmtSigned(avgB0Pct, 1)}% (${fmtSigned(avgB0Wan, 1)}萬)`;
      b0SubEl.style.color = avgB0Pct >= 2.0 ? "#C0392B" : (avgB0Pct <= -4.0 ? "#0369A1" : "#475569");

      // Card 3: Mean 300m Greenery + Diff from District Mean
      const avgG = sumG / n;
      const diffG = avgG - DISTRICT_MEAN_GCR;
      document.getElementById("brushCardGcr").textContent = `${avgG.toFixed(1)}%`;
      const gcrDiffEl = document.getElementById("brushCardGcrDiff");
      if (gcrDiffEl) {
        gcrDiffEl.textContent = `較全區均值 ${fmtSigned(diffG, 1)} pp`;
        gcrDiffEl.style.color = diffG >= 1.5 ? "#047857" : (diffG <= -1.5 ? "#B45309" : "#475569");
      }

      // Card 4: FWL Centroid Bullseye (X̄, Ȳ)
      const meanPx = sumPx / n;
      const meanPy = sumPy / n;
      document.getElementById("brushCardCentroid").textContent = `(${fmtSigned(meanPx, 1)}, ${fmtSigned(meanPy, 2)})`;

      let shortCentSub = "全區原點·拉力平衡";
      let fullCentSub = "全區原點 (0.0, 0.00)，左上高地價群與右下山麓高綠覆群雙向拉扯";
      let centColor = "#0F766E";

      if (n >= totalN - 10) {
        if (state.locationGapPct <= 25) {
          shortCentSub = "已消除價差·回歸零軸";
          fullCentSub = "已消除跨區位地段價差，三群垂直重心對齊於零軸基準 (Y ≈ 0.00)";
        }
      } else if (state.locationGapPct <= 25 && Math.abs(meanPy) <= 0.045) {
        shortCentSub = "已消除價差·回歸零軸";
        fullCentSub = `已扣除地段基準價差，選取群重心垂直回歸零軸 (${fmtSigned(meanPy, 2)} ln)`;
        centColor = "#047857";
      } else if (meanPx >= 1.5 && meanPy <= -0.04) {
        shortCentSub = "右下象限·拉低全域線";
        fullCentSub = "位於右下象限（高綠覆×負價格殘差），為拉低全域 OLS 斜率之主要樣本群";
        centColor = "#B91C1C";
      } else if (meanPx <= -0.3 && meanPy >= 0.04) {
        shortCentSub = "左上象限·拉高左上端";
        fullCentSub = "位於左上象限（低綠覆×正價格殘差），拉高散佈圖左上角重心形成負向拉扯";
        centColor = "#C0392B";
      } else if (meanPx > -0.3 && meanPy >= 0.04) {
        shortCentSub = "右上象限·高綠覆高價";
        fullCentSub = "位於右上象限（高綠覆×正價格殘差），兼具高綠覆率與高地段溢價之核心群";
        centColor = "#047857";
      } else if (meanPx < 1.5 && meanPy <= -0.04) {
        shortCentSub = "左下象限·低綠覆低價";
        fullCentSub = "位於左下象限（低綠覆×負價格殘差），屬綠地較少且地價相對平實之街廓";
        centColor = "#475569";
      } else {
        shortCentSub = "近零軸區·正向綠覆溢價";
        fullCentSub = "重心接近垂直零軸（地段溢價接近全區均值），反映群內真實正向綠覆效果";
        centColor = "#B45309";
      }

      // Tier 2: Small-Sample Smart Note (1 <= n < 30)
      if (n < 30) {
        shortCentSub = `⚠️ 小樣本(n=${n})·僅供參考`;
        fullCentSub = `${fullCentSub}（註：僅框選 ${n} 筆 [<30筆]，易受單一個案影響）`;
        centColor = "#B45309";
      }

      const centSubEl = document.getElementById("brushCardCentroidSub");
      if (centSubEl) {
        centSubEl.textContent = shortCentSub;
        centSubEl.style.color = centColor;
      }
      const centFullEl = document.getElementById("brushCentroidFullNote");
      if (centFullEl) {
        centFullEl.textContent = fullCentSub;
      }

      // Dominant Building Type, Mean Age & Area
      let topBt = "大樓", topBtCnt = -1;
      for (const [k, v] of Object.entries(btCounts)) {
        if (v > topBtCnt) { topBt = k; topBtCnt = v; }
      }
      const topBtPct = Math.round((topBtCnt / n) * 100);
      document.getElementById("brushCardBtype").textContent = `${topBt}佔 ${topBtPct}%`;
      document.getElementById("brushCardAgeArea").textContent = `均齡 ${(sumAge / n).toFixed(1)}年 · ${(sumArea / n).toFixed(1)}坪`;
    }

    function getMapPointColor(pt, active) {
      if (!state.showSubgroupColors && state.mapColorMode === "GROUP") {
        return active ? "rgba(71, 85, 105, 0.65)" : "rgba(148, 163, 184, 0.10)";
      }
      if (state.mapColorMode === "B0") {
        const pct = pt.b0Pct;
        let r, g, b;
        if (pct >= 8.0) { r = 192; g = 57; b = 43; }
        else if (pct >= 1.5) { r = 230; g = 126; b = 34; }
        else if (pct >= -6.0) { r = 212; g = 172; b = 13; }
        else if (pct >= -15.0) { r = 72; g = 126; b = 176; }
        else { r = 44; g = 62; b = 80; }
        return active ? `rgba(${r}, ${g}, ${b}, 0.80)` : `rgba(${r}, ${g}, ${b}, 0.08)`;
      }
      if (state.mapColorMode === "GCR") {
        const gVal = pt.rawG;
        let r, g, b;
        if (gVal >= 34) { r = 4; g = 120; b = 87; }
        else if (gVal >= 26) { r = 16; g = 185; b = 129; }
        else if (gVal >= 20) { r = 110; g = 200; b = 155; }
        else { r = 148; g = 163; b = 184; }
        return active ? `rgba(${r}, ${g}, ${b}, 0.80)` : `rgba(${r}, ${g}, ${b}, 0.08)`;
      }
      const gm = GROUP_META[pt.g];
      return active ? gm.rgba : gm.fadedRgba;
    }

    // =========================================================================
    // RENDER LEFT CANVAS: FWL PARTIAL RESIDUAL SCATTER PLOT
    // =========================================================================
    let scatterTransform = null;

    function drawRoundedRectPath(ctx, x, y, w, h, r) {
      if (typeof ctx.roundRect === "function") {
        ctx.beginPath();
        ctx.roundRect(x, y, w, h, r);
      } else {
        ctx.beginPath();
        ctx.moveTo(x + r, y);
        ctx.lineTo(x + w - r, y);
        ctx.quadraticCurveTo(x + w, y, x + w, y + r);
        ctx.lineTo(x + w, y + h - r);
        ctx.quadraticCurveTo(x + w, y + h, x + w - r, y + h);
        ctx.lineTo(x + r, y + h);
        ctx.quadraticCurveTo(x, y + h, x, y + h - r);
        ctx.lineTo(x, y + r);
        ctx.quadraticCurveTo(x, y, x + r, y);
        ctx.closePath();
      }
    }

    function boxesOverlap(a, b, pad = 4) {
      return !(a.x + a.w + pad < b.x || b.x + b.w + pad < a.x || a.y + a.h + pad < b.y || b.y + b.h + pad < a.y);
    }

    function renderScatterPlot(points, frameStats) {
      const canvas = document.getElementById("fwlScatterCanvas");
      if (!canvas) return;
      const setup = setupCanvas(canvas);
      if (!setup) return;
      const { ctx, w, h } = setup;
      ctx.clearRect(0, 0, w, h);

      const xMin = -20, xMax = 40;
      const yMin = -0.6, yMax = 1.0;
      const padL = 50, padR = 16, padT = 16, padB = 36;
      const plotW = w - padL - padR;
      const plotH = h - padT - padB;

      const toX = x => padL + ((x - xMin) / (xMax - xMin)) * plotW;
      const toY = y => padT + plotH - ((y - yMin) / (yMax - yMin)) * plotH;
      const fromX = px => xMin + ((px - padL) / plotW) * (xMax - xMin);
      const fromY = py => yMin + ((padT + plotH - py) / plotH) * (yMax - yMin);
      scatterTransform = { toX, toY, fromX, fromY, padL, padR, padT, padB, plotW, plotH };

      ctx.fillStyle = "#FFFFFF";
      ctx.fillRect(padL, padT, plotW, plotH);

      ctx.strokeStyle = "#E2E8F0";
      ctx.lineWidth = 1;
      for (let xv = -20; xv <= 40; xv += 10) {
        const cx = toX(xv);
        ctx.beginPath();
        ctx.moveTo(cx, padT);
        ctx.lineTo(cx, padT + plotH);
        ctx.stroke();

        ctx.fillStyle = "#475569";
        ctx.font = "600 10.5px 'JetBrains Mono', monospace";
        ctx.textAlign = "center";
        ctx.fillText(xv > 0 ? `+${xv}` : `${xv}`, cx, padT + plotH + 15);
      }

      for (let yv = -0.6; yv <= 1.001; yv += 0.2) {
        const cy = toY(yv);
        ctx.beginPath();
        ctx.moveTo(padL, cy);
        ctx.lineTo(padL + plotW, cy);
        ctx.stroke();

        ctx.fillStyle = "#475569";
        ctx.font = "600 10.5px 'JetBrains Mono', monospace";
        ctx.textAlign = "right";
        ctx.fillText(fmtSigned(yv, 1).replace(/^\+0\.0$/, "0.0"), padL - 6, cy + 3.5);
      }

      // Zero axes
      ctx.strokeStyle = "#94A3B8";
      ctx.lineWidth = 1.2;
      ctx.beginPath();
      ctx.moveTo(toX(0), padT);
      ctx.lineTo(toX(0), padT + plotH);
      ctx.moveTo(padL, toY(0));
      ctx.lineTo(padL + plotW, toY(0));
      ctx.stroke();

      // Axis labels
      ctx.fillStyle = "#0F172A";
      ctx.font = "700 11.5px 'Noto Sans TC', 'Microsoft JhengHei', sans-serif";
      ctx.textAlign = "center";
      ctx.fillText("GCR300 綠覆率偏殘差（百分點）", padL + plotW / 2, h - 6);

      ctx.save();
      ctx.translate(14, padT + plotH / 2);
      ctx.rotate(-Math.PI / 2);
      ctx.textAlign = "center";
      ctx.fillText("ln(單價) 偏殘差", 0, 0);
      ctx.restore();

      ctx.save();
      ctx.beginPath();
      ctx.rect(padL, padT, plotW, plotH);
      ctx.clip();

      const ptRadius = 2.1;
      const focusPt = state.pinnedPoint || state.hoveredPoint;
      let focusCoords = null;

      // Draw all 5,209 Points (2 passes: faded first, active on top)
      for (let pass = 0; pass < 2; pass++) {
        for (let i = 0; i < points.length; i++) {
          const pt = points[i];
          const active = isPointSelected(pt);
          if ((pass === 0 && active) || (pass === 1 && !active)) continue;

          const cx = toX(pt.px);
          const cy = toY(pt.py);
          pt._sx = cx;
          pt._sy = cy;

          const isFocus = focusPt && focusPt.id === pt.id;
          if (isFocus) focusCoords = { cx, cy, pt };

          ctx.beginPath();
          ctx.arc(cx, cy, ptRadius, 0, Math.PI * 2);

          if (!state.showSubgroupColors) {
            ctx.fillStyle = active ? "rgba(71, 85, 105, 0.50)" : "rgba(148, 163, 184, 0.10)";
          } else {
            const gm = GROUP_META[pt.g];
            ctx.fillStyle = active ? gm.rgba : gm.fadedRgba;
          }
          ctx.fill();
        }
      }

      // Draw Active Scatter Brush Box
      if (state.brushBox) {
        const b = state.brushBox;
        const bx = toX(b.xMin);
        const by = toY(b.yMax);
        const bw = toX(b.xMax) - bx;
        const bh = toY(b.yMin) - by;
        ctx.fillStyle = "rgba(13, 122, 111, 0.11)";
        ctx.fillRect(bx, by, bw, bh);
        ctx.strokeStyle = "#0D7A6F";
        ctx.lineWidth = 2;
        ctx.setLineDash([5, 3]);
        ctx.strokeRect(bx, by, bw, bh);
        ctx.setLineDash([]);
      }

      // Subgroup Centroids & Trendlines (using pre-grouped RECORDS_BY_GROUP)
      if (state.showSubgroupColors) {
        ["低", "中", "高"].forEach(gKey => {
          const gm = GROUP_META[gKey];
          const gOls = computeOLS(RECORDS_BY_GROUP[gKey]);
          const dynPct10 = getGroupDynamicPct10pp(gKey);
          const dynSlope1pp = Math.log(1.0 + dynPct10 / 100.0) / 10.0;
          const isFadedGroup = state.spotlightGroup !== "ALL" && state.spotlightGroup !== gKey;

          if (state.showSubgroupLines) {
            const x1 = gKey === "低" ? -14 : -10;
            const x2 = gKey === "低" ? 32 : 10;
            const y1 = gOls.meanY + dynSlope1pp * (x1 - gOls.meanX);
            const y2 = gOls.meanY + dynSlope1pp * (x2 - gOls.meanX);

            ctx.globalAlpha = isFadedGroup ? 0.22 : 1.0;
            ctx.strokeStyle = "#FFFFFF";
            ctx.lineWidth = 5;
            ctx.beginPath();
            ctx.moveTo(toX(x1), toY(y1));
            ctx.lineTo(toX(x2), toY(y2));
            ctx.stroke();

            ctx.strokeStyle = gm.color;
            ctx.lineWidth = 2.8;
            ctx.beginPath();
            ctx.moveTo(toX(x1), toY(y1));
            ctx.lineTo(toX(x2), toY(y2));
            ctx.stroke();
            ctx.globalAlpha = 1.0;
          }

          // Centroid Bullseye
          ctx.globalAlpha = isFadedGroup ? 0.25 : 1.0;
          const bx = toX(gOls.meanX);
          const by = toY(gOls.meanY);
          ctx.fillStyle = "#FFFFFF";
          ctx.beginPath();
          ctx.arc(bx, by, 6.5, 0, Math.PI * 2);
          ctx.fill();
          ctx.lineWidth = 2.4;
          ctx.strokeStyle = gm.color;
          ctx.stroke();

          ctx.fillStyle = gm.color;
          ctx.beginPath();
          ctx.arc(bx, by, 3.0, 0, Math.PI * 2);
          ctx.fill();
          ctx.globalAlpha = 1.0;
        });
      }

      // Pooled OLS Black Dashed Line
      const pooled = frameStats.pooled;
      const displayPct10pp = frameStats.displayPct10pp;
      const zeroCrossGap = state.removalMode === "NOB0" ? 30 : 41;
      let pooledTagRect = null;

      if (state.showPooledLine) {
        const lx1 = -18, lx2 = 36;
        const ly1 = pooled.meanY + pooled.slope * (lx1 - pooled.meanX);
        const ly2 = pooled.meanY + pooled.slope * (lx2 - pooled.meanX);

        ctx.strokeStyle = "#FFFFFF";
        ctx.lineWidth = 5.5;
        ctx.setLineDash([]);
        ctx.beginPath();
        ctx.moveTo(toX(lx1), toY(ly1));
        ctx.lineTo(toX(lx2), toY(ly2));
        ctx.stroke();

        ctx.strokeStyle = "#0F172A";
        ctx.lineWidth = 2.8;
        ctx.setLineDash([8, 5]);
        ctx.beginPath();
        ctx.moveTo(toX(lx1), toY(ly1));
        ctx.lineTo(toX(lx2), toY(ly2));
        ctx.stroke();
        ctx.setLineDash([]);

        // Floating Callout Tag on Pooled Line (Compact on narrow plotW — Fix E-06)
        const tagX = 15;
        const tagYVal = pooled.meanY + pooled.slope * (tagX - pooled.meanX);
        const px = toX(tagX);
        const py = Math.min(padT + plotH - 30, Math.max(padT + 26, toY(tagYVal) - 22));
        const pctStr = fmtSigned(displayPct10pp, 2);
        const compact = plotW < 400;
        let tagText = "";
        if (state.locationGapPct >= zeroCrossGap + 15) {
          tagText = compact ? `全域混雜 (${pctStr}%***)` : `區位混雜負向假象 (${pctStr}%*** / 10pp)`;
        } else if (state.locationGapPct <= 15) {
          tagText = state.removalMode === "NOB0"
            ? (compact ? `階段一 (${pctStr}%｜參考)` : `階段一僅扣截距 (${pctStr}%｜HC3 t=4.71 僅供參考)`)
            : (compact ? `階段二 MGWR (${pctStr}% p=0.056)` : `階段二 MGWR 推算 (${pctStr}% p=0.056 / 10pp)`);
        } else {
          tagText = compact ? `過渡區 (${pctStr}% n.s.)` : `地段落差縮減過渡區 (${pctStr}% n.s. / 10pp)`;
        }

        ctx.font = "700 11px 'Noto Sans TC', 'Microsoft JhengHei', sans-serif";
        const tw = Math.min(plotW - 12, ctx.measureText(tagText).width + 16);
        const bx = Math.min(padL + plotW - tw - 6, Math.max(padL + 6, px - tw / 2));
        const by = py - 12;
        pooledTagRect = { x: bx, y: by, w: tw, h: 23 };

        ctx.fillStyle = displayPct10pp < -0.15 ? "#0F172A" : "#0D7A6F";
        drawRoundedRectPath(ctx, bx, by, tw, 23, 6);
        ctx.fill();

        ctx.fillStyle = "#FFFFFF";
        ctx.textAlign = "center";
        ctx.fillText(tagText, bx + tw / 2, by + 15.5, tw - 8);
      }

      // Draw Brushed/Selected Sub-Sample Centroid Bullseye + Collision-Aware 2-Line Callout (Fix E-06)
      const fullSelPts = frameStats.selectedPts;
      if ((hasActiveBrush() || state.spotlightGroup !== "ALL") && fullSelPts.length >= 1) {
        const subOls = computeOLS(fullSelPts);
        const cbx = toX(subOls.meanX);
        const cby = toY(subOls.meanY);

        ctx.fillStyle = "#FFFFFF";
        ctx.beginPath();
        ctx.arc(cbx, cby, 8.5, 0, Math.PI * 2);
        ctx.fill();
        ctx.lineWidth = 2.8;
        ctx.strokeStyle = "#0D9488";
        ctx.stroke();

        ctx.fillStyle = "#0D9488";
        ctx.beginPath();
        ctx.arc(cbx, cby, 4.0, 0, Math.PI * 2);
        ctx.fill();

        const line1 = `重心靶心 (${fmtSigned(subOls.meanX, 1)}pp, ${fmtSigned(subOls.meanY, 2)}ln) · n=${fullSelPts.length}`;
        let line2 = "近零軸區（地段溢價接近全區均值）";
        if (state.locationGapPct <= 25 && Math.abs(subOls.meanY) <= 0.045) {
          line2 = "已消除地段價差，重心回歸零軸";
        } else if (subOls.meanX >= 1.5 && subOls.meanY <= -0.04) {
          line2 = "右下象限（高綠覆×低地價），拉低全域斜率";
        } else if (subOls.meanX <= -0.3 && subOls.meanY >= 0.04) {
          line2 = "左上象限（低綠覆×高地價），拉高左上重心";
        } else if (subOls.meanX > -0.3 && subOls.meanY >= 0.04) {
          line2 = "右上象限（高綠覆×高地價核心名宅群）";
        } else if (subOls.meanX < 1.5 && subOls.meanY <= -0.04) {
          line2 = "左下象限（低綠覆×低地價街廓群）";
        }
        if (fullSelPts.length < 30) {
          line2 = `⚠️ 小樣本 (n=${fullSelPts.length}<30) 僅供個案參考`;
        }

        ctx.font = "700 10.5px 'Noto Sans TC', 'Microsoft JhengHei', sans-serif";
        const lw = Math.min(plotW - 10, Math.max(ctx.measureText(line1).width, ctx.measureText(line2).width) + 16);
        const lh = 35;
        const lx = Math.min(padL + plotW - lw - 4, Math.max(padL + 4, cbx - lw / 2));

        // Collision avoidance against pooledTagRect
        let ly = cby - lh - 11 > padT + 4 ? cby - lh - 11 : cby + 13;
        if (pooledTagRect && boxesOverlap({ x: lx, y: ly, w: lw, h: lh }, pooledTagRect, 4)) {
          const altBelow = cby + 14;
          const altAbove = pooledTagRect.y - lh - 6;
          if (altBelow + lh <= padT + plotH - 4 && !boxesOverlap({ x: lx, y: altBelow, w: lw, h: lh }, pooledTagRect, 4)) {
            ly = altBelow;
          } else if (altAbove >= padT + 4) {
            ly = altAbove;
          } else {
            ly = Math.min(padT + plotH - lh - 4, pooledTagRect.y + pooledTagRect.h + 6);
          }
        }

        ctx.fillStyle = "rgba(15, 23, 42, 0.92)";
        drawRoundedRectPath(ctx, lx, ly, lw, lh, 6);
        ctx.fill();
        ctx.strokeStyle = fullSelPts.length < 30 ? "#F59E0B" : "#14B8A6";
        ctx.lineWidth = 1.2;
        ctx.stroke();

        ctx.fillStyle = fullSelPts.length < 30 ? "#FCD34D" : "#5EEAD4";
        ctx.textAlign = "center";
        ctx.fillText(line1, lx + lw / 2, ly + 13.5, lw - 8);
        ctx.fillStyle = "#FFFFFF";
        ctx.fillText(line2, lx + lw / 2, ly + 28, lw - 8);
      }

      // Non-occluding Target Ring on Focused/Hovered Point
      if (focusCoords) {
        const { cx, cy, pt } = focusCoords;
        const gm = GROUP_META[pt.g];
        ctx.save();
        ctx.strokeStyle = "rgba(15, 23, 42, 0.25)";
        ctx.lineWidth = 1;
        ctx.setLineDash([3, 3]);
        ctx.beginPath();
        ctx.moveTo(cx, padT);
        ctx.lineTo(cx, padT + plotH);
        ctx.moveTo(padL, cy);
        ctx.lineTo(padL + plotW, cy);
        ctx.stroke();
        ctx.setLineDash([]);

        ctx.beginPath();
        ctx.arc(cx, cy, 8.5, 0, Math.PI * 2);
        ctx.lineWidth = 2.5;
        ctx.strokeStyle = "#0F172A";
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(cx, cy, 4.5, 0, Math.PI * 2);
        ctx.fillStyle = gm ? gm.color : "#0F172A";
        ctx.fill();
        ctx.lineWidth = 1.5;
        ctx.strokeStyle = "#FFFFFF";
        ctx.stroke();
        ctx.restore();
      }

      ctx.restore();

      ctx.strokeStyle = "#94A3B8";
      ctx.lineWidth = 1.4;
      ctx.strokeRect(padL, padT, plotW, plotH);
    }

    // =========================================================================
    // RENDER MIDDLE CANVAS: DA'AN DISTRICT GEOJSON LINKED SPATIAL MAP
    // =========================================================================
    let mapTransform = null;

    function renderDaanMap(points, frameStats) {
      const canvas = document.getElementById("daanMapCanvas");
      if (!canvas) return;
      const setup = setupCanvas(canvas);
      if (!setup) return;
      const { ctx, w, h } = setup;
      ctx.clearRect(0, 0, w, h);

      const { minX, minY, spanX, spanY } = MAP_BOUNDS;
      const pad = 18;
      const scale = Math.min((w - 2 * pad) / spanX, (h - 2 * pad) / spanY);
      const offsetX = (w - spanX * scale) / 2;
      const offsetY = (h - spanY * scale) / 2;

      const toMapX = x => offsetX + (x - minX) * scale;
      const toMapY = y => h - (offsetY + (y - minY) * scale);
      const fromMapX = px => minX + (px - offsetX) / scale;
      const fromMapY = py => minY + (h - py - offsetY) / scale;
      mapTransform = { toMapX, toMapY, fromMapX, fromMapY, w, h };

      ctx.save();
      ctx.beginPath();
      PAYLOAD.rings.forEach(ring => {
        for (let i = 0; i < ring.length; i++) {
          const mx = toMapX(ring[i][0]);
          const my = toMapY(ring[i][1]);
          if (i === 0) ctx.moveTo(mx, my);
          else ctx.lineTo(mx, my);
        }
        ctx.closePath();
      });
      ctx.fillStyle = "#FFFFFF";
      ctx.fill();
      ctx.lineWidth = 2.0;
      ctx.strokeStyle = "#334155";
      ctx.stroke();
      ctx.restore();

      const ptRadius = 2.0;
      const focusPt = state.pinnedPoint || state.hoveredPoint;
      let focusCoords = null;

      for (let pass = 0; pass < 2; pass++) {
        for (let i = 0; i < points.length; i++) {
          const pt = points[i];
          const active = isPointSelected(pt);
          if ((pass === 0 && active) || (pass === 1 && !active)) continue;

          const mx = toMapX(pt.x);
          const my = toMapY(pt.y);
          pt._mx = mx;
          pt._my = my;

          const isFocus = focusPt && focusPt.id === pt.id;
          if (isFocus) focusCoords = { mx, my, pt };

          ctx.beginPath();
          ctx.arc(mx, my, ptRadius, 0, Math.PI * 2);
          ctx.fillStyle = getMapPointColor(pt, active);
          ctx.fill();
        }
      }

      // Fix E-07: Draw Landmarks ABOVE point cloud with crisp white halo
      ctx.save();
      ctx.font = "700 10.5px 'Noto Sans TC', 'Microsoft JhengHei', sans-serif";
      ctx.textAlign = "center";
      ctx.lineJoin = "round";
      ctx.lineWidth = 3.5;
      ctx.strokeStyle = "rgba(255, 255, 255, 0.92)";
      ctx.fillStyle = "rgba(15, 23, 42, 0.78)";
      const landmarks = [
        ["大安森林公園", 303950, 2769150],
        ["臺大校園", 304250, 2767800],
        ["東南山麓邊陲", 305850, 2767750]
      ];
      landmarks.forEach(([label, lx, ly]) => {
        const px = toMapX(lx), py = toMapY(ly);
        ctx.strokeText(label, px, py);
        ctx.fillText(label, px, py);
      });
      ctx.restore();

      if (state.mapBrushBox) {
        const mb = state.mapBrushBox;
        const bx = toMapX(mb.xMin);
        const by = toMapY(mb.yMax);
        const bw = toMapX(mb.xMax) - bx;
        const bh = toMapY(mb.yMin) - by;
        ctx.fillStyle = "rgba(13, 122, 111, 0.13)";
        ctx.fillRect(bx, by, bw, bh);
        ctx.strokeStyle = "#0D7A6F";
        ctx.lineWidth = 2.2;
        ctx.setLineDash([5, 3]);
        ctx.strokeRect(bx, by, bw, bh);
        ctx.setLineDash([]);
      }

      // Spatial Center of Gravity Bullseye ◎ on Map
      const fullSelPts = frameStats.selectedPts;
      if (hasActiveBrush() && fullSelPts.length >= 1) {
        let sumE = 0, sumN = 0;
        for (let i = 0; i < fullSelPts.length; i++) {
          sumE += fullSelPts[i].x;
          sumN += fullSelPts[i].y;
        }
        const gmx = toMapX(sumE / fullSelPts.length);
        const gmy = toMapY(sumN / fullSelPts.length);
        ctx.save();
        ctx.fillStyle = "#FFFFFF";
        ctx.beginPath();
        ctx.arc(gmx, gmy, 7.5, 0, Math.PI * 2);
        ctx.fill();
        ctx.lineWidth = 2.5;
        ctx.strokeStyle = "#0D9488";
        ctx.stroke();

        ctx.fillStyle = "#0D9488";
        ctx.beginPath();
        ctx.arc(gmx, gmy, 3.5, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      }

      if (focusCoords) {
        const { mx, my, pt } = focusCoords;
        const gm = GROUP_META[pt.g];
        ctx.save();
        ctx.beginPath();
        ctx.arc(mx, my, 9, 0, Math.PI * 2);
        ctx.lineWidth = 2.5;
        ctx.strokeStyle = "#0F172A";
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(mx, my, 4.5, 0, Math.PI * 2);
        ctx.fillStyle = gm ? gm.color : "#0F172A";
        ctx.fill();
        ctx.lineWidth = 1.5;
        ctx.strokeStyle = "#FFFFFF";
        ctx.stroke();
        ctx.restore();
      }

      // 1,000 m Dynamic Scale Bar
      const barPx = 1000 * scale;
      const sbX = 16, sbY = h - 16;
      ctx.strokeStyle = "#334155";
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(sbX, sbY);
      ctx.lineTo(sbX + barPx, sbY);
      ctx.moveTo(sbX, sbY - 4);
      ctx.lineTo(sbX, sbY + 4);
      ctx.moveTo(sbX + barPx, sbY - 4);
      ctx.lineTo(sbX + barPx, sbY + 4);
      ctx.stroke();

      ctx.fillStyle = "#334155";
      ctx.font = "600 10px 'JetBrains Mono', monospace";
      ctx.textAlign = "center";
      ctx.fillText("1,000 m", sbX + barPx / 2, sbY - 6);
    }

    // =========================================================================
    // WINDOW B: MICRO TRANSACTION INSPECTOR UPDATE
    // =========================================================================
    function updateInspectorCard(pt, isPinned = false) {
      if (!pt) return;
      state.displayedPoint = pt;
      const gBg = { "高": "#C0392B", "中": "#E67E22", "低": "#5D6D7E" };
      const badgeEl = document.getElementById("inspIdBadge");
      badgeEl.textContent = `${isPinned ? "📌 已鎖定 " : ""}#${pt.id} · ${pt.g}基底溢價區`;
      badgeEl.style.background = gBg[pt.g] || "rgba(255,255,255,0.18)";

      const statusEl = document.getElementById("inspLockStatus");
      const unlockBtn = document.getElementById("btnUnlockPoint");
      if (isPinned) {
        statusEl.textContent = "已鎖定點位（再點或按 Esc 解鎖）";
        statusEl.style.color = "#FCD34D";
        statusEl.style.background = "rgba(245, 158, 11, 0.2)";
        statusEl.style.border = "1px solid rgba(251, 191, 36, 0.45)";
        unlockBtn.classList.remove("hidden");
      } else {
        statusEl.textContent = "滑鼠指向預覽（點擊鎖定）";
        statusEl.style.color = "#CBD5E1";
        statusEl.style.background = "rgba(255, 255, 255, 0.1)";
        statusEl.style.border = "1px solid transparent";
        unlockBtn.classList.add("hidden");
      }

      document.getElementById("inspRoadTitle").textContent = `${pt.addr} · ${pt.btype}（屋齡 ${pt.age} 年 · ${pt.areaPing} 坪）`;
      document.getElementById("inspPrice").textContent = `${pt.p.toFixed(1)} 萬/坪`;

      const b0El = document.getElementById("inspB0");
      if (b0El) {
        b0El.textContent = `${fmtSigned(pt.b0Pct, 1)}%`;
        b0El.style.color = pt.b0Pct >= 2.0 ? "#FDA4AF" : (pt.b0Pct <= -4.0 ? "#7DD3FC" : "#FCD34D");
      }
      const b0WanEl = document.getElementById("inspB0Wan");
      if (b0WanEl) {
        b0WanEl.textContent = `每坪價差 ${fmtSigned(pt.b0Wan, 1)} 萬`;
      }

      const adjLabelEl = document.getElementById("inspAdjLabel");
      const adjPriceEl = document.getElementById("inspAdjPrice");
      if (adjPriceEl) {
        if (state.locationGapPct === 100) {
          if (adjLabelEl) adjLabelEl.textContent = "扣除地段後單價";
          adjPriceEl.textContent = `${pt.pBase0.toFixed(1)} 萬/坪`;
        } else {
          if (adjLabelEl) adjLabelEl.textContent = `扣除後單價(${100 - state.locationGapPct}%)`;
          adjPriceEl.textContent = `${pt.pAdj.toFixed(1)} 萬/坪`;
        }
      }

      const curX = typeof pt.px === "number" ? pt.px : pt.gx;
      const curY = typeof pt.py === "number" ? pt.py : pt.gy;
      document.getElementById("inspGcrRes").textContent = `${pt.rawG.toFixed(1)}%`;
      document.getElementById("inspResBadge").textContent = `殘差 (${fmtSigned(curX, 1)},${fmtSigned(curY, 2)})`;

      const decompSumEl = document.getElementById("inspDecompSummary");
      if (decompSumEl) {
        const opText = pt.b0Wan >= 0
          ? `− 地段溢價 +${pt.b0Wan.toFixed(1)} 萬 (+${pt.b0Pct.toFixed(1)}%)`
          : `− 地段折價 ${pt.b0Wan.toFixed(1)} 萬 (${pt.b0Pct.toFixed(1)}%)`;
        decompSumEl.textContent = `原始 ${pt.p.toFixed(1)} 萬/坪 ${opText} ＝ 扣除後基準 ${pt.pBase0.toFixed(1)} 萬/坪`;
      }
      const quadTagEl = document.getElementById("inspQuadTag");
      if (quadTagEl) {
        const qx = curX >= 0 ? "右" : "左";
        const qy = curY >= 0 ? "上" : "下";
        quadTagEl.textContent = `散佈圖${qx}${qy}象限點位`;
      }
    }

    function unlockPinnedPoint() {
      if (!state.pinnedPoint) return;
      const lastPt = state.hoveredPoint || state.pinnedPoint;
      state.pinnedPoint = null;
      updateInspectorCard(lastPt, false);
      renderAll();
    }

    // =========================================================================
    // TWO-STAGE REMOVAL MODE SWITCHER & MAP COLOR SWITCHER UI
    // =========================================================================
    function applyRemovalModeUI() {
      const btnNob0 = document.getElementById("modeNob0Btn");
      const btnMgwr = document.getElementById("modeMgwrBtn");
      const tickLeft = document.getElementById("sliderTickLeft");
      const tickMid = document.getElementById("sliderTickMid");
      const step4Badge = document.getElementById("step4TargetBadge");
      const b1 = document.getElementById("noteBulletStage1");
      const b2 = document.getElementById("noteBulletStage2");

      if (state.removalMode === "NOB0") {
        btnNob0.className = "stage-btn active";
        btnNob0.innerHTML = '<div>階段一：僅扣截距</div><div class="stage-btn-sub mono-num nob0-act">→ +1.62% (拆解)</div>';
        btnMgwr.className = "stage-btn";
        btnMgwr.innerHTML = '<div>階段二：完整MGWR</div><div class="stage-btn-sub mono-num mgwr-idle">→ +2.58% (n.s.)</div>';
        tickLeft.textContent = "0% (+1.62%)";
        tickMid.textContent = "30% (0.00%)";
        if (step4Badge) step4Badge.textContent = "→ +1.62%";
        if (b1) b1.className = "diag-item hl-nob0";
        if (b2) b2.className = "diag-item dim";
      } else {
        btnMgwr.className = "stage-btn active";
        btnMgwr.innerHTML = '<div>階段二：完整MGWR</div><div class="stage-btn-sub mono-num mgwr-act">→ +2.58% (n.s.)</div>';
        btnNob0.className = "stage-btn";
        btnNob0.innerHTML = '<div>階段一：僅扣截距</div><div class="stage-btn-sub mono-num nob0-idle">→ +1.62% (拆解)</div>';
        tickLeft.textContent = "0% (+2.58%)";
        tickMid.textContent = "41% (0.00%)";
        if (step4Badge) step4Badge.textContent = "→ +2.58%";
        if (b1) b1.className = "diag-item dim";
        if (b2) b2.className = "diag-item hl-mgwr";
      }
    }

    function applyMapColorModeUI() {
      document.querySelectorAll(".map-color-btn").forEach(btn => {
        const m = btn.getAttribute("data-map-color");
        btn.className = m === state.mapColorMode
          ? "map-color-btn seg-btn seg-btn-active"
          : "map-color-btn seg-btn seg-btn-neutral";
      });

      const legBar = document.getElementById("mapColorLegendBar");
      if (!legBar) return;
      // Fix E-08: Grayscale legend in STEP 01 when subgroup colors are off
      if (state.mapColorMode === "GROUP" && !state.showSubgroupColors) {
        legBar.innerHTML = `
          <span class="legend-item"><span class="legend-dot" style="background:#475569"></span>全體交易點位（未分群模式）</span>
        `;
      } else if (state.mapColorMode === "GROUP") {
        legBar.innerHTML = `
          <span class="legend-item"><span class="legend-dot" style="background:#C0392B"></span>高溢價(+10.6%)</span>
          <span class="legend-item"><span class="legend-dot" style="background:#E67E22"></span>中溢價(-0.2%)</span>
          <span class="legend-item"><span class="legend-dot" style="background:#5D6D7E"></span>低溢價(-14.0%)</span>
        `;
      } else if (state.mapColorMode === "B0") {
        // Fix E-05: Complete 5-tier legend including orange (+1.5~+8%)
        legBar.innerHTML = `
          <span class="legend-item"><span class="legend-dot" style="background:#2C3E50"></span>&lt;-15%</span>
          <span class="legend-item"><span class="legend-dot" style="background:#487EB0"></span>-15~-6%</span>
          <span class="legend-item"><span class="legend-dot" style="background:#D4AC0D"></span>-6~+1.5%</span>
          <span class="legend-item"><span class="legend-dot" style="background:#E67E22"></span>+1.5~+8%</span>
          <span class="legend-item"><span class="legend-dot" style="background:#C0392B"></span>&gt;+8%</span>
        `;
      } else if (state.mapColorMode === "GCR") {
        legBar.innerHTML = `
          <span class="legend-item"><span class="legend-dot" style="background:#94A3B8"></span>&lt;20%</span>
          <span class="legend-item"><span class="legend-dot" style="background:#6EC89B"></span>20-26%</span>
          <span class="legend-item"><span class="legend-dot" style="background:#10B981"></span>26-34%</span>
          <span class="legend-item"><span class="legend-dot" style="background:#047857"></span>≥34%</span>
        `;
      }
    }

    // =========================================================================
    // VIEWPORT-FIRST HEIGHT ALIGNMENT & NON-DISRUPTIVE COLLAPSE MANAGER
    // =========================================================================
    function updateResponsiveCanvasHeights() {
      const scatHeader = document.getElementById("panelScatterHeader");
      const scatFooter = document.getElementById("panelScatterFooter");
      const mapHeader = document.getElementById("panelMapHeader");
      const mapFooter = document.getElementById("panelMapFooter");
      const ctrlPanel = document.getElementById("panelControls");
      const scatWrap = document.getElementById("scatterCanvasWrap");
      const mapWrap = document.getElementById("mapCanvasWrap");
      const topHeader = document.querySelector(".top-header");
      const dockGrid = document.getElementById("topInspectionGrid");
      if (!scatWrap || !mapWrap || !ctrlPanel) return;

      const vh = document.documentElement.clientHeight || window.innerHeight || 900;
      const vw = document.documentElement.clientWidth || window.innerWidth || 1440;

      if (state.maximizedPanelId) {
        const headerH = topHeader ? topHeader.offsetHeight : 88;
        if (state.maximizedPanelId === "panelScatter") {
          const overhead = (scatHeader ? scatHeader.offsetHeight : 76) + (scatFooter ? scatFooter.offsetHeight + 10 : 32) + 28;
          const maxH = Math.max(380, Math.min(820, Math.round(vh - headerH - overhead - 24)));
          scatWrap.style.height = `${maxH}px`;
        } else if (state.maximizedPanelId === "panelMap") {
          const overhead = (mapHeader ? mapHeader.offsetHeight : 104) + (mapFooter ? mapFooter.offsetHeight + 10 : 32) + 28;
          const maxH = Math.max(380, Math.min(820, Math.round(vh - headerH - overhead - 24)));
          mapWrap.style.height = `${maxH}px`;
        }
        return;
      }

      if (vw >= 1200) {
        const headerH = topHeader ? topHeader.offsetHeight : 96;
        const dockH = dockGrid ? dockGrid.offsetHeight : 185;
        const availStageH = Math.max(380, Math.min(720, vh - headerH - dockH - 36));

        let ctrlNaturalH = 440;
        if (!state.foldedPanels.panelControls && !ctrlPanel.classList.contains("hidden")) {
          const prevAlign = ctrlPanel.style.alignSelf;
          ctrlPanel.style.alignSelf = "start";
          ctrlNaturalH = ctrlPanel.offsetHeight;
          ctrlPanel.style.alignSelf = prevAlign;
        }

        const targetPanelH = Math.max(availStageH, Math.min(ctrlNaturalH, 590));
        const scatOverhead = (scatHeader ? scatHeader.offsetHeight : 76) + (scatFooter ? scatFooter.offsetHeight + 10 : 32) + 24;
        const mapOverhead = (mapHeader ? mapHeader.offsetHeight : 104) + (mapFooter ? mapFooter.offsetHeight + 10 : 32) + 24;

        if (!state.foldedPanels.panelScatter) {
          scatWrap.style.height = `${Math.max(260, Math.round(targetPanelH - scatOverhead))}px`;
        }
        if (!state.foldedPanels.panelMap) {
          mapWrap.style.height = `${Math.max(260, Math.round(targetPanelH - mapOverhead))}px`;
        }
      } else {
        const mobileH = Math.max(300, Math.min(480, Math.round(vh * 0.48)));
        scatWrap.style.height = `${mobileH}px`;
        mapWrap.style.height = `${mobileH}px`;
      }
    }

    function applyTopRowMaximize() {
      const dockGrid = document.getElementById("topInspectionGrid");
      const topIds = ["panelBrushAnalysis", "caseInspectorBox"];
      if (dockGrid) dockGrid.classList.toggle("dock-max-one", Boolean(state.maximizedTopId));

      topIds.forEach(tid => {
        const el = document.getElementById(tid);
        const btn = el.querySelector(".maximize-top-btn");
        el.classList.remove("hidden");
        if (!state.maximizedTopId) {
          if (btn) {
            btn.innerHTML = "<span>⤢ 放大</span>";
            btn.classList.remove("win-ctrl-btn-active");
          }
        } else if (tid === state.maximizedTopId) {
          if (btn) {
            btn.innerHTML = "<span>⤡ 還原並排 (Esc)</span>";
            btn.classList.add("win-ctrl-btn-active");
          }
        } else {
          el.classList.add("hidden");
        }
      });
    }

    const PANEL_LABELS = {
      panelScatter: "FWL 散佈圖",
      panelMap: "大安區連動地圖",
      panelControls: "互動控制面板"
    };

    function applyWorkspaceLayout() {
      const grid = document.getElementById("mainPanelsGrid");
      const dockBar = document.getElementById("collapsedDockBar");
      const dockPills = document.getElementById("collapsedDockPills");
      const panelIds = ["panelScatter", "panelMap", "panelControls"];

      grid.classList.remove("cols-1", "cols-2-sm", "cols-2-sc", "cols-2-mc");

      if (state.maximizedPanelId) {
        dockBar.classList.add("hidden");
        grid.classList.add("cols-1");
        panelIds.forEach(pid => {
          const el = document.getElementById(pid);
          const maxBtn = el.querySelector(".maximize-panel-btn");
          const foldBtn = el.querySelector(".fold-panel-btn");
          if (pid === state.maximizedPanelId) {
            el.classList.remove("hidden");
            maxBtn.innerHTML = "<span>⤡ 還原並排 (Esc)</span>";
            maxBtn.classList.add("win-ctrl-btn-active");
            if (foldBtn) foldBtn.classList.add("hidden");
          } else {
            el.classList.add("hidden");
            maxBtn.innerHTML = "<span>⤢ 放大</span>";
            maxBtn.classList.remove("win-ctrl-btn-active");
            if (foldBtn) foldBtn.classList.remove("hidden");
          }
        });
        updateResponsiveCanvasHeights();
        renderAll();
        requestAnimationFrame(() => {
          updateResponsiveCanvasHeights();
          renderAll();
        });
        return;
      }

      // Fix E-12: Folded panels move to Collapsed Dock Bar instead of breaking grid rows
      const folded = panelIds.filter(pid => state.foldedPanels[pid]);
      const open = panelIds.filter(pid => !state.foldedPanels[pid]);

      panelIds.forEach(pid => {
        const el = document.getElementById(pid);
        const maxBtn = el.querySelector(".maximize-panel-btn");
        const foldBtn = el.querySelector(".fold-panel-btn");
        maxBtn.innerHTML = "<span>⤢ 放大</span>";
        maxBtn.classList.remove("win-ctrl-btn-active");
        if (foldBtn) foldBtn.classList.remove("hidden");
        el.classList.toggle("hidden", state.foldedPanels[pid]);
      });

      if (folded.length > 0) {
        dockBar.classList.remove("hidden");
        dockPills.innerHTML = "";
        folded.forEach(pid => {
          const btn = document.createElement("button");
          btn.type = "button";
          btn.className = "win-ctrl-btn win-ctrl-btn-active";
          btn.innerHTML = `<span>+ 展開 ${PANEL_LABELS[pid]}</span>`;
          btn.addEventListener("click", () => {
            state.foldedPanels[pid] = false;
            applyWorkspaceLayout();
          });
          dockPills.appendChild(btn);
        });
      } else {
        dockBar.classList.add("hidden");
      }

      if (open.length === 1) {
        grid.classList.add("cols-1");
      } else if (open.length === 2) {
        if (!state.foldedPanels.panelScatter && !state.foldedPanels.panelMap) grid.classList.add("cols-2-sm");
        else if (!state.foldedPanels.panelScatter && !state.foldedPanels.panelControls) grid.classList.add("cols-2-sc");
        else grid.classList.add("cols-2-mc");
      }

      updateResponsiveCanvasHeights();
      renderAll();
    }

    // Fix E-09: Single-pass shared frameStats + rAF coalescing
    let rafPending = false;

    function renderAll() {
      const pts = getActiveDataset();
      const pooled = computeOLS(ALL_RECORDS);
      const displayPct10pp = (Math.exp(pooled.slope * 10.0) - 1.0) * 100.0;
      const selectedPts = ALL_RECORDS.filter(isPointSelected);
      const frameStats = { pooled, displayPct10pp, selectedPts };

      updateAllReadouts(frameStats);
      renderScatterPlot(pts, frameStats);
      renderDaanMap(pts, frameStats);
    }

    function scheduleRender() {
      if (rafPending) return;
      rafPending = true;
      requestAnimationFrame(() => {
        rafPending = false;
        renderAll();
      });
    }

    // =========================================================================
    // PODIUM 4-STEP STORYLINE PRESETS
    // =========================================================================
    function syncLayerCheckboxes() {
      const cPool = document.getElementById("chkPooledLine");
      const cCol = document.getElementById("chkSubgroupColors");
      const cLine = document.getElementById("chkSubgroupLines");
      if (cPool) cPool.checked = state.showPooledLine;
      if (cCol) cCol.checked = state.showSubgroupColors;
      if (cLine) cLine.checked = state.showSubgroupLines;
    }

    function applyStoryStep(stepNum) {
      if (state.demoTimer) {
        clearInterval(state.demoTimer);
        state.demoTimer = null;
        document.getElementById("btnPlayLocationGap").innerHTML = "<span>▶ 自動演示：消除地段落差 (100% → 0%)</span>";
      }
      state.activeStoryStep = stepNum;
      document.querySelectorAll(".story-step-btn").forEach(btn => {
        const s = parseInt(btn.getAttribute("data-story-step"), 10);
        btn.classList.toggle("step-pill-active", s === stepNum);
      });

      const slider = document.getElementById("sliderLocationGap");

      if (stepNum === 1) {
        state.showPooledLine = true;
        state.showSubgroupColors = false;
        state.showSubgroupLines = false;
        state.locationGapPct = 100;
        slider.value = "100";
        syncLayerCheckboxes();
        applyMapColorModeUI();
        renderAll();
      } else if (stepNum === 2) {
        state.showPooledLine = true;
        state.showSubgroupColors = true;
        state.showSubgroupLines = false;
        state.locationGapPct = 100;
        slider.value = "100";
        syncLayerCheckboxes();
        applyMapColorModeUI();
        renderAll();
      } else if (stepNum === 3) {
        state.showPooledLine = true;
        state.showSubgroupColors = true;
        state.showSubgroupLines = true;
        state.locationGapPct = 100;
        slider.value = "100";
        syncLayerCheckboxes();
        applyMapColorModeUI();
        renderAll();
      } else if (stepNum === 4) {
        state.showPooledLine = true;
        state.showSubgroupColors = true;
        state.showSubgroupLines = true;
        syncLayerCheckboxes();
        applyMapColorModeUI();
        startLocationGapAnimation();
      }
    }

    function startLocationGapAnimation() {
      const slider = document.getElementById("sliderLocationGap");
      const playBtn = document.getElementById("btnPlayLocationGap");
      if (state.demoTimer) {
        clearInterval(state.demoTimer);
        state.demoTimer = null;
        playBtn.innerHTML = "<span>▶ 自動演示：消除地段落差 (100% → 0%)</span>";
        return;
      }
      state.locationGapPct = 100;
      slider.value = "100";
      renderAll();
      playBtn.innerHTML = "<span>⏸ 暫停動態演示 (Space)</span>";
      state.demoTimer = setInterval(() => {
        if (state.locationGapPct > 0) {
          state.locationGapPct = Math.max(0, state.locationGapPct - 2);
          slider.value = String(state.locationGapPct);
          scheduleRender();
        } else {
          clearInterval(state.demoTimer);
          state.demoTimer = null;
          playBtn.innerHTML = "<span>▶ 重新演示：消除地段落差 (100% → 0%)</span>";
        }
      }, 40);
    }

    // =========================================================================
    // EVENT BINDINGS
    // =========================================================================
    window.addEventListener("DOMContentLoaded", () => {
      const toggleHeaderBtn = document.getElementById("toggleHeaderCollapseBtn");
      const headerBody = document.getElementById("headerCollapsibleBody");
      let isHeaderCollapsed = false;

      toggleHeaderBtn.addEventListener("click", () => {
        isHeaderCollapsed = !isHeaderCollapsed;
        headerBody.classList.toggle("hidden", isHeaderCollapsed);
        toggleHeaderBtn.innerHTML = isHeaderCollapsed ? "<span>▼ 展開步進</span>" : "<span>▲ 收合步進</span>";
        toggleHeaderBtn.classList.toggle("win-ctrl-btn-active", isHeaderCollapsed);
        updateResponsiveCanvasHeights();
        renderAll();
      });

      document.querySelectorAll(".collapse-section-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          const targetId = btn.getAttribute("data-collapse-target");
          const targetEl = document.getElementById(targetId);
          if (!targetEl) return;
          const willHide = !targetEl.classList.contains("hidden");
          targetEl.classList.toggle("hidden", willHide);
          btn.innerHTML = willHide ? "<span>+ 展開</span>" : "<span>− 摺疊</span>";
          btn.classList.toggle("win-ctrl-btn-active", willHide);
          if (willHide && state.maximizedTopId) {
            state.maximizedTopId = null;
            applyTopRowMaximize();
          }
          updateResponsiveCanvasHeights();
          renderAll();
        });
      });

      document.querySelectorAll(".maximize-top-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          const tid = btn.getAttribute("data-maximize-top");
          state.maximizedTopId = state.maximizedTopId === tid ? null : tid;
          const bodyId = tid === "panelBrushAnalysis" ? "brushAnalysisBody" : "inspectorBody";
          const bodyEl = document.getElementById(bodyId);
          if (bodyEl) bodyEl.classList.remove("hidden");
          const foldBtn = document.querySelector(`[data-collapse-target="${bodyId}"]`);
          if (foldBtn) {
            foldBtn.innerHTML = "<span>− 摺疊</span>";
            foldBtn.classList.remove("win-ctrl-btn-active");
          }
          applyTopRowMaximize();
          updateResponsiveCanvasHeights();
          renderAll();
        });
      });

      document.querySelectorAll(".fold-panel-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          const pid = btn.getAttribute("data-fold-panel");
          state.foldedPanels[pid] = true;
          if (state.maximizedPanelId === pid) state.maximizedPanelId = null;
          applyWorkspaceLayout();
        });
      });

      document.querySelectorAll(".maximize-panel-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          const pid = btn.getAttribute("data-maximize-panel");
          if (state.maximizedPanelId === pid) {
            state.maximizedPanelId = null;
          } else {
            state.maximizedPanelId = pid;
            state.foldedPanels[pid] = false;
          }
          applyWorkspaceLayout();
        });
      });

      document.getElementById("btnUnlockPoint").addEventListener("click", unlockPinnedPoint);

      document.getElementById("modeNob0Btn").addEventListener("click", () => {
        state.removalMode = "NOB0";
        applyRemovalModeUI();
        renderAll();
      });
      document.getElementById("modeMgwrBtn").addEventListener("click", () => {
        state.removalMode = "MGWR";
        applyRemovalModeUI();
        renderAll();
      });

      document.querySelectorAll(".map-color-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          state.mapColorMode = btn.getAttribute("data-map-color");
          applyMapColorModeUI();
          renderAll();
        });
      });

      function updateMapBookmarkButtons() {
        document.querySelectorAll(".map-bookmark-btn").forEach(btn => {
          const bm = btn.getAttribute("data-map-bookmark");
          const isAct = state.activeBookmark === bm && Boolean(state.mapBrushBox);
          btn.classList.toggle("seg-btn-active", isAct);
        });

        document.querySelectorAll(".scatter-preset-btn").forEach(btn => {
          const sp = btn.getAttribute("data-scatter-preset");
          const isAct = state.activeBookmark === sp && Boolean(state.brushBox);
          btn.classList.toggle("seg-btn-active", isAct);
        });
      }

      document.querySelectorAll(".map-bookmark-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          const bm = btn.getAttribute("data-map-bookmark");
          if (state.activeBookmark === bm && state.mapBrushBox) {
            state.activeBookmark = null;
            state.mapBrushBox = null;
          } else {
            state.activeBookmark = bm;
            state.spotlightGroup = "ALL";
            state.brushBox = null;
            if (bm === "FOOTHILL") {
              state.mapBrushBox = { xMin: 305150, xMax: 306650, yMin: 2767150, yMax: 2768450 };
            } else if (bm === "PARK_CORE") {
              state.mapBrushBox = { xMin: 303400, xMax: 304550, yMin: 2768550, yMax: 2769850 };
            } else if (bm === "COMM_CORRIDOR") {
              state.mapBrushBox = { xMin: 304600, xMax: 306150, yMin: 2769550, yMax: 2770750 };
            }
          }
          syncBrushedIdSetFromBox();
          updateSpotlightButtons();
          updateMapBookmarkButtons();
          renderAll();
        });
      });

      // Paired Scatter Quadrant Comparison Buttons: SCATTER_TL vs SCATTER_BR
      document.querySelectorAll(".scatter-preset-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          const sp = btn.getAttribute("data-scatter-preset");
          if (state.activeBookmark === sp && state.brushBox) {
            state.activeBookmark = null;
            state.brushBox = null;
            syncBrushedIdSetFromBox();
          } else {
            state.activeBookmark = sp;
            state.spotlightGroup = "ALL";
            state.mapBrushBox = null;
            getActiveDataset();
            const baseBox = sp === "SCATTER_TL"
              ? { xMin: -16.0, xMax: -2.0, yMin: 0.05, yMax: 0.65 }
              : { xMin: 8.0, xMax: 38.0, yMin: -0.58, yMax: 0.08 };
            const set = new Set();
            let sumOrigY = 0, sumCurY = 0, cnt = 0;
            for (let i = 0; i < ALL_RECORDS.length; i++) {
              const pt = ALL_RECORDS[i];
              if (pt.gx >= baseBox.xMin && pt.gx <= baseBox.xMax && pt.gy >= baseBox.yMin && pt.gy <= baseBox.yMax) {
                set.add(pt.id);
                sumOrigY += pt.gy;
                sumCurY += pt.py;
                cnt++;
              }
            }
            const origMeanY = cnt > 0 ? sumOrigY / cnt : 0;
            const curMeanY = cnt > 0 ? sumCurY / cnt : 0;
            const dyShift = curMeanY - origMeanY;
            state.brushedIdSet = set;
            state.brushRefMeanY = origMeanY;
            state.brushInitYBounds = { yMin: baseBox.yMin, yMax: baseBox.yMax };
            state.brushBox = {
              xMin: baseBox.xMin,
              xMax: baseBox.xMax,
              yMin: baseBox.yMin + dyShift,
              yMax: baseBox.yMax + dyShift
            };
          }
          updateSpotlightButtons();
          updateMapBookmarkButtons();
          renderAll();
        });
      });

      document.querySelectorAll(".story-step-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          applyStoryStep(parseInt(btn.getAttribute("data-story-step"), 10));
        });
      });

      window.addEventListener("keydown", e => {
        if (e.target && (e.target.tagName === "INPUT" || e.target.tagName === "TEXTAREA")) return;
        if (e.key === "Escape") {
          if (state.pinnedPoint) {
            unlockPinnedPoint();
          } else if (hasActiveBrush()) {
            state.brushBox = null;
            state.mapBrushBox = null;
            state.activeBookmark = null;
            syncBrushedIdSetFromBox();
            updateSpotlightButtons();
            updateMapBookmarkButtons();
            renderAll();
          } else if (state.maximizedPanelId) {
            state.maximizedPanelId = null;
            applyWorkspaceLayout();
          } else if (state.maximizedTopId) {
            state.maximizedTopId = null;
            applyTopRowMaximize();
            updateResponsiveCanvasHeights();
            renderAll();
          }
          return;
        }
        if (e.key === "ArrowRight") {
          e.preventDefault();
          applyStoryStep(state.activeStoryStep < 4 ? state.activeStoryStep + 1 : 1);
        } else if (e.key === "ArrowLeft") {
          e.preventDefault();
          applyStoryStep(state.activeStoryStep > 1 ? state.activeStoryStep - 1 : 4);
        } else if (e.key === " ") {
          e.preventDefault();
          startLocationGapAnimation();
        }
      });

      function updateSpotlightButtons() {
        const activeBrush = hasActiveBrush();
        document.querySelectorAll(".spotlight-btn").forEach(b => {
          const sp = b.getAttribute("data-spotlight");
          const isAct = !activeBrush && state.spotlightGroup === sp;
          if (sp === "ALL") {
            b.style.background = isAct ? "#0F172A" : "#FFFFFF";
            b.style.color = isAct ? "#FFFFFF" : "#334155";
            b.style.borderColor = isAct ? "#0F172A" : "#CBD5E1";
          } else if (sp === "高") {
            b.style.background = isAct ? "#C0392B" : "#FEF2F2";
            b.style.color = isAct ? "#FFFFFF" : "#C0392B";
            b.style.borderColor = isAct ? "#C0392B" : "#FECACA";
          } else if (sp === "中") {
            b.style.background = isAct ? "#E67E22" : "#FFFBEB";
            b.style.color = isAct ? "#FFFFFF" : "#C2410C";
            b.style.borderColor = isAct ? "#E67E22" : "#FDE68A";
          } else if (sp === "低") {
            b.style.background = isAct ? "#5D6D7E" : "#F1F5F9";
            b.style.color = isAct ? "#FFFFFF" : "#475569";
            b.style.borderColor = isAct ? "#5D6D7E" : "#CBD5E1";
          }
        });
        document.getElementById("clearBrushBtn").classList.toggle("hidden", !activeBrush && state.spotlightGroup === "ALL");
      }

      document.querySelectorAll(".spotlight-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          state.brushBox = null;
          state.mapBrushBox = null;
          state.activeBookmark = null;
          state.spotlightGroup = btn.getAttribute("data-spotlight");
          syncBrushedIdSetFromBox();
          updateSpotlightButtons();
          updateMapBookmarkButtons();
          renderAll();
        });
      });

      document.getElementById("clearBrushBtn").addEventListener("click", () => {
        state.brushBox = null;
        state.mapBrushBox = null;
        state.activeBookmark = null;
        state.spotlightGroup = "ALL";
        syncBrushedIdSetFromBox();
        updateSpotlightButtons();
        updateMapBookmarkButtons();
        renderAll();
      });

      document.getElementById("chkPooledLine").addEventListener("change", e => {
        state.showPooledLine = e.target.checked;
        renderAll();
      });
      document.getElementById("chkSubgroupColors").addEventListener("change", e => {
        state.showSubgroupColors = e.target.checked;
        if (!state.showSubgroupColors) state.showSubgroupLines = false;
        syncLayerCheckboxes();
        applyMapColorModeUI();
        renderAll();
      });
      document.getElementById("chkSubgroupLines").addEventListener("change", e => {
        state.showSubgroupLines = e.target.checked;
        if (state.showSubgroupLines) state.showSubgroupColors = true;
        syncLayerCheckboxes();
        applyMapColorModeUI();
        renderAll();
      });

      const slider = document.getElementById("sliderLocationGap");
      slider.addEventListener("input", e => {
        if (state.demoTimer) {
          clearInterval(state.demoTimer);
          state.demoTimer = null;
          document.getElementById("btnPlayLocationGap").innerHTML = "<span>▶ 自動演示：消除地段落差 (100% → 0%)</span>";
        }
        state.locationGapPct = parseInt(e.target.value, 10);
        scheduleRender();
      });

      document.getElementById("btnPlayLocationGap").addEventListener("click", startLocationGapAnimation);

      document.getElementById("simpleStageNote").addEventListener("toggle", () => {
        updateResponsiveCanvasHeights();
        scheduleRender();
      });

      document.getElementById("resetAllBtn").addEventListener("click", () => {
        isHeaderCollapsed = false;
        headerBody.classList.remove("hidden");
        toggleHeaderBtn.innerHTML = "<span>▲ 收合步進</span>";
        toggleHeaderBtn.classList.remove("win-ctrl-btn-active");

        ["brushAnalysisBody", "inspectorBody"].forEach(targetId => {
          const el = document.getElementById(targetId);
          if (el) el.classList.remove("hidden");
          const btn = document.querySelector(`[data-collapse-target="${targetId}"]`);
          if (btn) {
            btn.innerHTML = "<span>− 摺疊</span>";
            btn.classList.remove("win-ctrl-btn-active");
          }
        });

        state.maximizedTopId = null;
        state.maximizedPanelId = null;
        state.foldedPanels = { panelScatter: false, panelMap: false, panelControls: false };

        state.brushBox = null;
        state.mapBrushBox = null;
        state.activeBookmark = null;
        state.spotlightGroup = "ALL";
        state.removalMode = "NOB0";
        state.mapColorMode = "GROUP";
        state.pinnedPoint = null;
        state.hoveredPoint = null;
        state.displayedPoint = DEFAULT_INSPECTOR_PT;

        syncBrushedIdSetFromBox();
        applyRemovalModeUI();
        applyMapColorModeUI();
        updateSpotlightButtons();
        updateMapBookmarkButtons();
        applyTopRowMaximize();
        applyWorkspaceLayout();
        applyStoryStep(3);
        updateInspectorCard(DEFAULT_INSPECTOR_PT, false);
        updateResponsiveCanvasHeights();
        renderAll();
      });

      // =====================================================================
      // SCATTER PLOT POINTER-EVENTS BRUSHING + PANNING (Fixes E-01 & E-09)
      // =====================================================================
      const scatCanvas = document.getElementById("fwlScatterCanvas");
      let lastScatterDragDist = 0;

      function isInsideScatterBrush(dataX, dataY) {
        if (!state.brushBox) return false;
        const b = state.brushBox;
        return dataX >= b.xMin && dataX <= b.xMax && dataY >= b.yMin && dataY <= b.yMax;
      }

      scatCanvas.addEventListener("pointerdown", e => {
        if (!scatterTransform || e.button > 0) return;
        const rect = scatCanvas.getBoundingClientRect();
        const mx = e.clientX - rect.left;
        const my = e.clientY - rect.top;
        const dataX = scatterTransform.fromX(mx);
        const dataY = scatterTransform.fromY(my);
        lastScatterDragDist = 0;
        state.scatterDragged = false;
        state.dragStartPx = { x: mx, y: my };
        state.dragCurrPx = { x: mx, y: my };

        if (isInsideScatterBrush(dataX, dataY)) {
          state.brushMode = "PAN";
          state.panInitBox = { ...state.brushBox };
          state.panStartData = { x: dataX, y: dataY };
        } else {
          state.brushMode = "DRAW";
          state.panInitBox = null;
          state.panStartData = null;
        }
      });

      scatCanvas.addEventListener("pointermove", e => {
        if (!scatterTransform) return;
        const rect = scatCanvas.getBoundingClientRect();
        const mx = e.clientX - rect.left;
        const my = e.clientY - rect.top;
        const dataX = scatterTransform.fromX(mx);
        const dataY = scatterTransform.fromY(my);

        if (state.brushMode) {
          state.dragCurrPx = { x: mx, y: my };
          lastScatterDragDist = Math.hypot(mx - state.dragStartPx.x, my - state.dragStartPx.y);

          if (state.brushMode === "PAN" && state.panInitBox && state.panStartData && lastScatterDragDist > 3) {
            state.scatterDragged = true;
            const dxData = dataX - state.panStartData.x;
            const dyData = dataY - state.panStartData.y;
            state.brushBox = {
              xMin: state.panInitBox.xMin + dxData,
              xMax: state.panInitBox.xMax + dxData,
              yMin: state.panInitBox.yMin + dyData,
              yMax: state.panInitBox.yMax + dyData
            };
            state.mapBrushBox = null;
            state.activeBookmark = null;
            syncBrushedIdSetFromBox();
            updateSpotlightButtons();
            updateMapBookmarkButtons();
            scheduleRender();
            return;
          } else if (state.brushMode === "DRAW" && lastScatterDragDist > 6) {
            state.scatterDragged = true;
            const x1 = scatterTransform.fromX(Math.min(state.dragStartPx.x, mx));
            const x2 = scatterTransform.fromX(Math.max(state.dragStartPx.x, mx));
            const y1 = scatterTransform.fromY(Math.max(state.dragStartPx.y, my));
            const y2 = scatterTransform.fromY(Math.min(state.dragStartPx.y, my));
            state.brushBox = { xMin: x1, xMax: x2, yMin: y1, yMax: y2 };
            state.mapBrushBox = null;
            state.activeBookmark = null;
            syncBrushedIdSetFromBox();
            updateSpotlightButtons();
            updateMapBookmarkButtons();
            scheduleRender();
            return;
          }
        }

        scatCanvas.style.cursor = isInsideScatterBrush(dataX, dataY) ? "grab" : "crosshair";

        const pts = state.renderedPoints;
        let best = null, bestD2 = 400;
        for (let i = 0; i < pts.length; i++) {
          if (!isPointSelected(pts[i])) continue;
          const dx = (pts[i]._sx ?? -999) - mx;
          const dy = (pts[i]._sy ?? -999) - my;
          const d2 = dx * dx + dy * dy;
          if (d2 < bestD2) {
            bestD2 = d2;
            best = pts[i];
          }
        }
        if (best) {
          if (state.hoveredPoint !== best) {
            state.hoveredPoint = best;
            if (!state.pinnedPoint) updateInspectorCard(best, false);
            scheduleRender();
          }
        } else if (state.hoveredPoint) {
          state.hoveredPoint = null;
          scheduleRender();
        }
      });

      scatCanvas.addEventListener("click", () => {
        if (lastScatterDragDist > 6) return;
        if (state.hoveredPoint) {
          if (state.pinnedPoint && state.pinnedPoint.id === state.hoveredPoint.id) {
            unlockPinnedPoint();
          } else {
            state.pinnedPoint = state.hoveredPoint;
            updateInspectorCard(state.pinnedPoint, true);
            renderAll();
          }
        } else if (state.pinnedPoint) {
          unlockPinnedPoint();
        }
      });

      scatCanvas.addEventListener("pointerleave", () => {
        if (!state.brushMode && state.hoveredPoint) {
          state.hoveredPoint = null;
          if (state.pinnedPoint) updateInspectorCard(state.pinnedPoint, true);
          scheduleRender();
        }
      });

      // =====================================================================
      // DA'AN MAP POINTER-EVENTS BRUSHING + PANNING (Fixes E-01 & E-09)
      // =====================================================================
      const mapCanvas = document.getElementById("daanMapCanvas");
      let lastMapDragDist = 0;

      function isInsideMapBrush(mapX, mapY) {
        if (!state.mapBrushBox) return false;
        const mb = state.mapBrushBox;
        return mapX >= mb.xMin && mapX <= mb.xMax && mapY >= mb.yMin && mapY <= mb.yMax;
      }

      mapCanvas.addEventListener("pointerdown", e => {
        if (!mapTransform || e.button > 0) return;
        const rect = mapCanvas.getBoundingClientRect();
        const mx = e.clientX - rect.left;
        const my = e.clientY - rect.top;
        const mapX = mapTransform.fromMapX(mx);
        const mapY = mapTransform.fromMapY(my);
        lastMapDragDist = 0;
        state.mapDragged = false;
        state.mapDragStartPx = { x: mx, y: my };
        state.mapDragCurrPx = { x: mx, y: my };

        if (isInsideMapBrush(mapX, mapY)) {
          state.mapBrushMode = "PAN";
          state.mapPanInitBox = { ...state.mapBrushBox };
          state.mapPanStartData = { x: mapX, y: mapY };
        } else {
          state.mapBrushMode = "DRAW";
          state.mapPanInitBox = null;
          state.mapPanStartData = null;
        }
      });

      mapCanvas.addEventListener("pointermove", e => {
        if (!mapTransform) return;
        const rect = mapCanvas.getBoundingClientRect();
        const mx = e.clientX - rect.left;
        const my = e.clientY - rect.top;
        const mapX = mapTransform.fromMapX(mx);
        const mapY = mapTransform.fromMapY(my);

        if (state.mapBrushMode) {
          state.mapDragCurrPx = { x: mx, y: my };
          lastMapDragDist = Math.hypot(mx - state.mapDragStartPx.x, my - state.mapDragStartPx.y);

          if (state.mapBrushMode === "PAN" && state.mapPanInitBox && state.mapPanStartData && lastMapDragDist > 3) {
            state.mapDragged = true;
            const dxMap = mapX - state.mapPanStartData.x;
            const dyMap = mapY - state.mapPanStartData.y;
            state.mapBrushBox = {
              xMin: state.mapPanInitBox.xMin + dxMap,
              xMax: state.mapPanInitBox.xMax + dxMap,
              yMin: state.mapPanInitBox.yMin + dyMap,
              yMax: state.mapPanInitBox.yMax + dyMap
            };
            state.brushBox = null;
            state.activeBookmark = null;
            syncBrushedIdSetFromBox();
            updateSpotlightButtons();
            updateMapBookmarkButtons();
            scheduleRender();
            return;
          } else if (state.mapBrushMode === "DRAW" && lastMapDragDist > 6) {
            state.mapDragged = true;
            const x1 = mapTransform.fromMapX(Math.min(state.mapDragStartPx.x, mx));
            const x2 = mapTransform.fromMapX(Math.max(state.mapDragStartPx.x, mx));
            const y1 = mapTransform.fromMapY(Math.max(state.mapDragStartPx.y, my));
            const y2 = mapTransform.fromMapY(Math.min(state.mapDragStartPx.y, my));
            state.mapBrushBox = { xMin: x1, xMax: x2, yMin: y1, yMax: y2 };
            state.brushBox = null;
            state.activeBookmark = null;
            syncBrushedIdSetFromBox();
            updateSpotlightButtons();
            updateMapBookmarkButtons();
            scheduleRender();
            return;
          }
        }

        mapCanvas.style.cursor = isInsideMapBrush(mapX, mapY) ? "grab" : "crosshair";

        const pts = state.renderedPoints;
        let best = null, bestD2 = 400;
        for (let i = 0; i < pts.length; i++) {
          if (!isPointSelected(pts[i])) continue;
          const dx = (pts[i]._mx ?? -999) - mx;
          const dy = (pts[i]._my ?? -999) - my;
          const d2 = dx * dx + dy * dy;
          if (d2 < bestD2) {
            bestD2 = d2;
            best = pts[i];
          }
        }
        if (best) {
          if (state.hoveredPoint !== best) {
            state.hoveredPoint = best;
            if (!state.pinnedPoint) updateInspectorCard(best, false);
            scheduleRender();
          }
        } else if (state.hoveredPoint) {
          state.hoveredPoint = null;
          scheduleRender();
        }
      });

      // Fix E-01: Only syncBrushedIdSetFromBox when an actual drag occurred!
      window.addEventListener("pointerup", () => {
        let changed = false;
        if (state.brushMode) {
          const didDrag = state.scatterDragged;
          state.brushMode = null;
          state.scatterDragged = false;
          state.dragStartPx = null;
          state.dragCurrPx = null;
          state.panInitBox = null;
          state.panStartData = null;
          if (didDrag) {
            syncBrushedIdSetFromBox();
            updateSpotlightButtons();
            updateMapBookmarkButtons();
            changed = true;
          }
        }
        if (state.mapBrushMode) {
          const didDrag = state.mapDragged;
          state.mapBrushMode = null;
          state.mapDragged = false;
          state.mapDragStartPx = null;
          state.mapDragCurrPx = null;
          state.mapPanInitBox = null;
          state.mapPanStartData = null;
          if (didDrag) {
            syncBrushedIdSetFromBox();
            updateSpotlightButtons();
            updateMapBookmarkButtons();
            changed = true;
          }
        }
        if (changed) renderAll();
      });

      mapCanvas.addEventListener("click", () => {
        if (lastMapDragDist > 6) return;
        if (state.hoveredPoint) {
          if (state.pinnedPoint && state.pinnedPoint.id === state.hoveredPoint.id) {
            unlockPinnedPoint();
          } else {
            state.pinnedPoint = state.hoveredPoint;
            updateInspectorCard(state.pinnedPoint, true);
            renderAll();
          }
        } else if (state.pinnedPoint) {
          unlockPinnedPoint();
        }
      });

      mapCanvas.addEventListener("pointerleave", () => {
        if (!state.mapBrushMode && state.hoveredPoint) {
          state.hoveredPoint = null;
          if (state.pinnedPoint) updateInspectorCard(state.pinnedPoint, true);
          scheduleRender();
        }
      });

      let resizeTimer = null;
      function handleViewportOrZoomChange() {
        clearTimeout(resizeTimer);
        resizeTimer = setTimeout(() => {
          updateResponsiveCanvasHeights();
          scheduleRender();
        }, 40);
      }

      window.addEventListener("resize", handleViewportOrZoomChange);
      if (window.visualViewport) {
        window.visualViewport.addEventListener("resize", handleViewportOrZoomChange);
      }

      // Observe browser Ctrl+Wheel DPR zoom changes directly
      let dprMediaQuery = null;
      function watchDprChanges() {
        if (dprMediaQuery) {
          dprMediaQuery.removeEventListener("change", onDprChange);
        }
        dprMediaQuery = window.matchMedia(`(resolution: ${window.devicePixelRatio}dppx)`);
        dprMediaQuery.addEventListener("change", onDprChange, { once: true });
      }
      function onDprChange() {
        handleViewportOrZoomChange();
        watchDprChanges();
      }
      watchDprChanges();

      // Observe actual canvas container size changes (prevents stale/stretched canvases after zoom reflow)
      if (typeof ResizeObserver !== "undefined") {
        const canvasRo = new ResizeObserver(() => {
          scheduleRender();
        });
        const scatWrapEl = document.getElementById("scatterCanvasWrap");
        const mapWrapEl = document.getElementById("mapCanvasWrap");
        if (scatWrapEl) canvasRo.observe(scatWrapEl);
        if (mapWrapEl) canvasRo.observe(mapWrapEl);
      }

      // Initial Boot
      getActiveDataset();
      updateInspectorCard(DEFAULT_INSPECTOR_PT, false);
      applyRemovalModeUI();
      applyMapColorModeUI();
      updateSpotlightButtons();
      updateMapBookmarkButtons();
      updateResponsiveCanvasHeights();
      renderAll();
    });
  </script>
</body>
</html>
