<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Wuhan Leishenshan Hospital — 3D BIM Presentation (60 FPS Optimized)</title>

  <!-- Google Fonts: Noto Sans Thai & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;600;700&family=Noto+Sans+Thai:wght@300;400;500;600;700&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Three.js r128 ONLY (No external OrbitControls or ES modules) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Noto Sans Thai"', 'sans-serif'],
            mono: ['"JetBrains Mono"', 'monospace'],
          },
          colors: {
            bp: {
              bg: '#060e1c',
              card: '#0b172c',
              panel: '#10213d',
              border: '#1c355e',
              blue: '#2563eb',
              cyan: '#38bdf8',
              text: '#f1f5f9',
              muted: '#94a3b8',
            }
          }
        }
      }
    };
  </script>

  <style>
    * { box-sizing: border-box; }
    html, body {
      margin: 0;
      padding: 0;
      height: 100%;
      background-color: #050c18;
      color: #f1f5f9;
      font-family: 'Noto Sans Thai', sans-serif;
      -webkit-font-smoothing: antialiased;
    }

    /* Ultra-Clean Minimalist Midnight Navy Surface */
    .bp-grid {
      background-color: #050c18;
      background-image: radial-gradient(circle at 0% 0%, rgba(37, 99, 235, 0.09), transparent 52%);
    }

    /* Featherweight Frosted Glass for 3D HUD */
    .glass-panel {
      background: rgba(5, 12, 24, 0.64);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid rgba(255, 255, 255, 0.1);
      box-shadow: 0 8px 24px rgba(2, 6, 16, 0.22);
    }

    /* Minimal Hairline Row & Subtle Surface */
    .min-surface {
      background: rgba(255, 255, 255, 0.025);
      border: 1px solid rgba(255, 255, 255, 0.07);
    }
    .min-divider {
      border-color: rgba(255, 255, 255, 0.08);
    }

    .slide-scroll::-webkit-scrollbar { width: 3px; }
    .slide-scroll::-webkit-scrollbar-track { background: transparent; }
    .slide-scroll::-webkit-scrollbar-thumb { background: rgba(148, 163, 184, 0.16); border-radius: 9999px; }
    .slide-scroll::-webkit-scrollbar-thumb:hover { background: rgba(56, 189, 248, 0.45); }

    #viewport-wrap {
      flex: 1;
      min-width: 0;
      height: 100%;
      min-height: 400px;
      position: relative;
      overflow: hidden;
      background-color: #93c5fd;
      touch-action: none;
    }
    #canvas-container {
      width: 100%;
      height: 100%;
      position: absolute;
      inset: 0;
      cursor: grab;
    }
    #canvas-container:active { cursor: grabbing; }

    /* Smooth Toggle for 3D Viewport UI Chrome */
    .hud-chrome {
      transition: opacity 0.22s ease, transform 0.22s ease;
    }
    #viewport-wrap.ui-hidden .hud-chrome {
      opacity: 0 !important;
      pointer-events: none !important;
      transform: translateY(-4px);
    }
    #viewport-wrap.ui-hidden .hud-chrome-bottom {
      transform: translateY(6px);
    }
    #viewport-wrap.ui-hidden #labels-layer,
    #viewport-wrap.ui-hidden #layer-labels-layer,
    #viewport-wrap.ui-hidden #leader-svg {
      opacity: 0 !important;
      pointer-events: none !important;
    }

    input[type="range"].bp-slider {
      -webkit-appearance: none;
      appearance: none;
      background: rgba(255, 255, 255, 0.16);
      height: 3px;
      border-radius: 9999px;
      outline: none;
    }
    input[type="range"].bp-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 13px;
      height: 13px;
      border-radius: 50%;
      background: #ffffff;
      cursor: pointer;
      border: 2px solid #38bdf8;
      box-shadow: 0 1px 6px rgba(2, 6, 16, 0.4);
    }

    .callout-pin {
      position: absolute;
      transform: translate(-50%, -100%);
      pointer-events: none;
      background: rgba(5, 12, 24, 0.72);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      border: 1px solid rgba(255, 255, 255, 0.14);
      color: #f8fafc;
      padding: 3px 10px;
      border-radius: 9999px;
      font-size: 11px;
      font-weight: 400;
      letter-spacing: 0.01em;
      white-space: nowrap;
      display: flex;
      align-items: center;
      gap: 6px;
      transition: opacity 0.2s ease;
    }
    .callout-dot {
      width: 5px;
      height: 5px;
      border-radius: 50%;
      flex-shrink: 0;
    }

    /* Dynamic Explode Layer Callout Cards (Minimalist) */
    .layer-callout {
      position: absolute;
      pointer-events: auto;
      background: rgba(5, 12, 24, 0.78);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(255, 255, 255, 0.14);
      border-radius: 8px;
      padding: 7px 10px;
      width: 214px;
      max-width: 34vw;
      color: #f8fafc;
      box-shadow: 0 8px 20px rgba(2, 6, 16, 0.28);
      transition: border-color 0.16s ease, background-color 0.16s ease, opacity 0.2s ease;
      cursor: pointer;
    }
    .layer-callout:hover {
      background: rgba(8, 20, 42, 0.94);
      border-color: rgba(56, 189, 248, 0.75);
    }

    /* Refined Toggle Switch inside Settings Popover */
    .ui-switch {
      width: 30px;
      height: 16px;
      border-radius: 9999px;
      position: relative;
      transition: background-color 0.2s ease;
      flex-shrink: 0;
    }
    .ui-switch::after {
      content: '';
      position: absolute;
      top: 2px;
      left: 2px;
      width: 12px;
      height: 12px;
      border-radius: 50%;
      background: #ffffff;
      transition: transform 0.2s ease;
    }
    .ui-switch.on { background: #38bdf8; }
    .ui-switch.on::after { transform: translateX(14px); }
    .ui-switch.off { background: rgba(255, 255, 255, 0.18); }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .slide-anim { animation: fadeIn 0.22s ease forwards; }

    body.h-screen { height: 100vh; height: 100dvh; }
    #canvas-container canvas { touch-action: none; display: block; }
    #canvas-container::after { content: ""; position: absolute; inset: 0; pointer-events: none; box-shadow: inset 0 0 90px rgba(5,12,24,.38); }
    button:focus-visible, input:focus-visible { outline: 2px solid #38bdf8; outline-offset: 2px; }
    .slide-dot { position: relative; }
    .slide-dot::after { content: ""; position: absolute; inset: -8px -4px; }
  </style>
</head>
<body class="h-screen flex flex-col overflow-hidden bg-[#050c18]">

  <!-- TOP HEADER (Minimalist Hairline Bar) -->
  <header class="shrink-0 bg-[#050c18] border-b border-white/[0.06] px-6 py-3 flex items-center justify-between gap-4 z-20">
    <div class="flex items-baseline gap-2.5 min-w-0">
      <h1 class="text-xs sm:text-[13px] font-medium text-slate-100 tracking-wide truncate">Wuhan Leishenshan Hospital</h1>
      <span class="hidden sm:inline text-[11px] font-mono text-slate-500">Chen et al., 2021</span>
    </div>

    <!-- Minimal Center Step Dots -->
    <nav id="slide-dots" class="hidden md:flex items-center gap-2" aria-label="Slide navigation"></nav>

    <!-- Clean Typographic Counter -->
    <div class="font-mono text-[11px] tracking-widest text-slate-400 shrink-0">
      <span id="slide-counter">01 / 09</span>
    </div>
  </header>

  <!-- Hairline 1px Progress Indicator -->
  <div class="w-full h-[1px] bg-white/[0.05] shrink-0">
    <div id="progress-bar" class="h-full bg-sky-400/90 transition-all duration-300" style="width: 11.11%"></div>
  </div>

  <!-- MAIN SPLIT LAYOUT -->
  <main class="flex-1 flex flex-col lg:flex-row min-h-0 overflow-y-auto lg:overflow-hidden">

    <!-- LEFT PANEL (~40%): EDITORIAL MINIMALIST SLIDE DECK -->
    <section class="w-full lg:w-[40%] bg-[#050c18] bp-grid border-b lg:border-b-0 lg:border-r border-white/[0.06] flex flex-col min-h-0 shrink-0">
      <div id="slide-content" class="flex-1 overflow-y-auto slide-scroll px-7 py-8 sm:px-10 sm:py-9 flex flex-col justify-start"></div>

      <!-- Minimal Bottom Navigation -->
      <footer class="shrink-0 bg-[#050c18] border-t border-white/[0.06] px-7 sm:px-10 py-3.5 flex items-center justify-between gap-3">
        <button id="btn-prev" class="px-3 py-1.5 rounded-lg text-slate-300 hover:text-white hover:bg-white/[0.05] disabled:opacity-25 disabled:cursor-not-allowed text-xs font-medium flex items-center gap-1.5 transition cursor-pointer">
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
          <span>ก่อนหน้า</span>
        </button>

        <button id="btn-full" title="ลูกศร/Space เปลี่ยนสไลด์ · F เต็มจอ · H ซ่อน UI · R รีเซ็ตมุมกล้อง" class="px-3 py-1.5 rounded-lg text-xs text-slate-400 hover:text-white hover:bg-white/[0.06]">เต็มจอ (F)</button>

        <button id="btn-next" class="px-4 py-1.5 rounded-lg bg-sky-500/90 hover:bg-sky-400 disabled:opacity-25 disabled:cursor-not-allowed text-xs font-semibold text-slate-950 flex items-center gap-1.5 transition cursor-pointer">
          <span>ถัดไป</span>
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
        </button>
      </footer>
    </section>

    <!-- RIGHT PANEL (~60%): CLEAN 3D VIEWPORT WITH FEATHERWEIGHT HUD -->
    <section id="viewport-wrap" class="w-full lg:w-[60%]">
      <div id="canvas-container"></div>
      <svg id="leader-svg" class="absolute inset-0 w-full h-full pointer-events-none z-[5] transition-opacity duration-200"></svg>
      <div id="labels-layer" class="absolute inset-0 pointer-events-none overflow-hidden z-[6] transition-opacity duration-200"></div>
      <div id="layer-labels-layer" class="absolute inset-0 pointer-events-none overflow-hidden z-[7] transition-opacity duration-200"></div>

      <!-- WebGL Error Fallback -->
      <div id="webgl-error" class="hidden absolute inset-0 bg-[#050c18]/95 flex items-center justify-center p-6 z-30 text-center">
        <div class="max-w-md min-surface border-rose-500/30 rounded-xl p-6">
          <h3 class="text-sm font-semibold text-rose-400 mb-2">ไม่สามารถเปิดใช้งาน WebGL 3D ได้</h3>
          <p id="webgl-error-msg" class="text-xs text-slate-400"></p>
        </div>
      </div>

      <!-- Top-Left HUD: Minimal Scene Title Pill -->
      <div class="hud-chrome absolute top-4 left-4 pointer-events-none max-w-[52%] z-10">
        <div class="glass-panel rounded-full px-3.5 py-1.5 inline-flex items-center gap-2">
          <span class="w-1.5 h-1.5 rounded-full bg-sky-400 shrink-0"></span>
          <span id="hud-scene-title" class="text-[11px] font-medium text-slate-100/95 truncate">Masterplan</span>
        </div>
      </div>

      <!-- Top-Right Action Toolbar (Minimal Frosted Controls) -->
      <div class="absolute top-4 right-4 flex flex-col items-end gap-2 z-20">
        <div class="flex items-center gap-1.5">
          <!-- Display Settings Popover Trigger -->
          <button id="btn-settings-toggle" onclick="toggleSettingsPanel()" title="ตั้งค่ามุมมองและแสง 3D" class="hud-chrome glass-panel hover:bg-slate-950/80 px-3 py-1.5 rounded-full text-[11px] font-medium text-slate-100 flex items-center gap-1.5 transition cursor-pointer">
            <svg class="w-3.5 h-3.5 text-sky-400" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4"/>
            </svg>
            <span class="hidden sm:inline">มุมมอง</span>
          </button>

          <!-- Reset Camera Icon Button -->
          <button id="btn-reset-cam" title="รีเซ็ตมุมกล้องและกลับมาหมุนโชว์อัตโนมัติ" class="hud-chrome glass-panel hover:bg-slate-950/80 p-1.5 rounded-full text-slate-200 hover:text-white transition cursor-pointer">
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/>
            </svg>
          </button>

          <!-- MASTER 3D UI SHOW / HIDE TOGGLE (Always Visible) -->
          <button id="btn-toggle-ui" onclick="toggle3DUI()" title="เปิด/ปิด UI ในหน้าต่าง 3D (คีย์ลัด H)" class="glass-panel hover:bg-slate-950/85 px-3 py-1.5 rounded-full text-[11px] font-medium text-slate-100 flex items-center gap-1.5 transition cursor-pointer">
            <svg id="icon-ui-hide" class="w-3.5 h-3.5 text-sky-400" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M13.875 18.825A10.05 10.05 0 0112 19c-4.478 0-8.268-2.943-9.543-7a9.97 9.97 0 011.563-3.029m5.858.908a3 3 0 114.243 4.243M9.878 9.878l4.242 4.242M9.88 9.88l-3.29-3.29m7.532 7.532l3.29 3.29M3 3l3.59 3.59m0 0A9.953 9.953 0 0112 5c4.478 0 8.268 2.943 9.543 7a10.025 10.025 0 01-4.132 5.411m0 0L21 21"/>
            </svg>
            <svg id="icon-ui-show" class="hidden w-3.5 h-3.5 text-sky-400" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
              <path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/>
            </svg>
            <span id="text-toggle-ui">ซ่อน UI</span>
          </button>
        </div>

        <!-- Collapsible Frosted Display Settings Popover -->
        <div id="settings-popover" class="hidden hud-chrome glass-panel rounded-2xl p-3.5 w-60 space-y-3 text-xs">
          <div>
            <div class="text-[10px] font-mono uppercase tracking-wider text-slate-400 mb-1.5">บรรยากาศแสง</div>
            <div class="grid grid-cols-3 gap-1 bg-black/25 p-1 rounded-xl">
              <button data-light="day" onclick="setLightingMode('day')" class="light-btn py-1 rounded-lg text-[11px] font-medium transition cursor-pointer">กลางวัน</button>
              <button data-light="sunset" onclick="setLightingMode('sunset')" class="light-btn py-1 rounded-lg text-[11px] font-medium transition cursor-pointer">เย็น</button>
              <button data-light="night" onclick="setLightingMode('night')" class="light-btn py-1 rounded-lg text-[11px] font-medium transition cursor-pointer">กลางคืน</button>
            </div>
          </div>

          <div>
            <div class="text-[10px] font-mono uppercase tracking-wider text-slate-400 mb-1.5">โหมดการแสดงผล</div>
            <div class="grid grid-cols-3 gap-1 bg-black/25 p-1 rounded-xl">
              <button data-view="pbr" onclick="setViewMode('pbr')" class="view-btn py-1 rounded-lg text-[11px] font-medium transition cursor-pointer">สมจริง</button>
              <button data-view="xray" onclick="setViewMode('xray')" class="view-btn py-1 rounded-lg text-[11px] font-medium transition cursor-pointer">X-Ray</button>
              <button data-view="bim" onclick="setViewMode('bim')" class="view-btn py-1 rounded-lg text-[11px] font-medium transition cursor-pointer">BIM</button>
            </div>
          </div>

          <div class="space-y-2 pt-2 border-t border-white/[0.08]">
            <button id="btn-pins-toggle" class="w-full flex items-center justify-between text-slate-200 hover:text-white cursor-pointer py-0.5 text-[11px]">
              <span>ป้ายกำกับ 3D</span>
              <span id="sw-pins" class="ui-switch on"></span>
            </button>
            <button id="btn-layer-labels" class="w-full flex items-center justify-between text-slate-200 hover:text-white cursor-pointer py-0.5 text-[11px]">
              <span>ป้ายอธิบายแยกชั้น</span>
              <span id="sw-layers" class="ui-switch on"></span>
            </button>
            <button id="btn-shadow" class="w-full flex items-center justify-between text-slate-200 hover:text-white cursor-pointer py-0.5 text-[11px]">
              <span>เงา 3 มิติ</span>
              <span id="sw-shadow" class="ui-switch on"></span>
            </button>
          </div>

          <div class="pt-2 border-t border-white/[0.08] flex items-center justify-between text-[10px] font-mono text-slate-400">
            <div class="flex items-center gap-2">
              <span id="hud-fps" class="text-emerald-400 font-semibold">60 FPS</span>
              <span class="text-slate-600">·</span>
              <span id="hud-calls">Draw: --</span>
            </div>
            <span class="text-slate-500">ลากหมุน / ซูม</span>
          </div>
        </div>
      </div>

      <!-- Bottom-Left HUD: Collapsed-by-Default Minimal Legend -->
      <div class="hud-chrome hud-chrome-bottom absolute bottom-4 left-4 max-w-[240px] z-10">
        <div class="glass-panel rounded-2xl overflow-hidden">
          <button onclick="toggleLegend()" class="w-full px-3.5 py-2 flex items-center justify-between gap-3 text-[11px] font-medium text-slate-200 hover:text-white cursor-pointer">
            <span>สีโมเดล</span>
            <svg id="legend-chevron" class="w-3.5 h-3.5 text-slate-400 transition-transform duration-200" style="transform: rotate(180deg)" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
            </svg>
          </button>
          <div id="hud-legend" class="hidden px-3.5 pb-2.5 pt-1 text-[11px] space-y-1 border-t border-white/[0.07]"></div>
        </div>
      </div>

      <!-- Bottom-Right HUD: Sleek Contextual Studio Dock -->
      <div id="hud-contextual" class="hud-chrome hud-chrome-bottom absolute bottom-4 right-4 flex flex-col items-end gap-2 max-w-[290px] z-10"></div>
    </section>
  </main>

  <script>
    // =========================================================================
    // 1. SLIDE CONTENT (9 ULTRA-CLEAN MINIMALIST EDITORIAL SLIDES)
    // =========================================================================
    const SLIDES = [
      {
        id: 1,
        group: 'site',
        cam: { pos: [44, 24, 40], target: [0, 1.5, 0] },
        defaultLight: 'day',
        hudTitle: 'Masterplan · โรงพยาบาลเหลยเสินซาน อู่ฮั่น',
        legend: [
          { color: '#e2e8f0', label: 'หอผู้ป่วยก้างปลา 30 หอ (15 เหนือ/15 ใต้)' },
          { color: '#38bdf8', label: 'อาคารเทคนิคการแพทย์ & ICU (สูง 4.3 ม.)' },
          { color: '#2dd4bf', label: 'ที่พักบุคลากร 2 ชั้น' },
          { color: '#f59e0b', label: 'สถานีออกซิเจน & โรงบำบัดน้ำเสีย' },
        ],
        pins: [
          { text: 'หอผู้ป่วยก้างปลา 30 หอ', color: '#38bdf8', pos: [-4, 2.6, 0] },
          { text: 'ICU & เทคนิคการแพทย์ (4.3 ม.)', color: '#818cf8', pos: [17.5, 3.8, -2] },
          { text: 'ที่พักบุคลากร 2 ชั้น', color: '#2dd4bf', pos: [-5, 3.6, 13.5] },
        ],
        render: () => `
          <div class="space-y-8 slide-anim">
            <div class="space-y-3">
              <div class="text-[11px] font-mono tracking-widest uppercase text-sky-400/90">01 / Overview</div>
              <h2 class="text-2xl sm:text-[28px] font-semibold text-white leading-[1.32] tracking-tight">
                อาคารคอมโพสิตแบบโมดูลาร์ในโครงการวิศวกรรมฉุกเฉินเร่งด่วน
              </h2>
              <p class="text-xs sm:text-[13px] text-slate-400 leading-relaxed">
                กรณีศึกษาการออกแบบและก่อสร้างโรงพยาบาลเหลยเสินซาน อู่ฮั่น<br/>
                <span class="font-mono text-[11px] text-slate-500">Chen et al. (2021) · Automation in Construction 124</span>
              </p>
            </div>

            <div class="grid grid-cols-2 border-t border-white/[0.08]">
              <div class="py-5 pr-4 border-b border-r border-white/[0.08]">
                <div class="font-mono text-3xl font-semibold text-white tracking-tight">12 <span class="text-sm font-sans font-normal text-sky-400">วัน</span></div>
                <div class="text-[11px] text-slate-400 mt-1.5">ย่อจาก <span class="text-rose-300">3–5 ปี</span> (26 ม.ค.–6 ก.พ. 2020)</div>
              </div>
              <div class="py-5 pl-5 border-b border-white/[0.08]">
                <div class="font-mono text-3xl font-semibold text-white tracking-tight">1,600 <span class="text-sm font-sans font-normal text-sky-400">เตียง</span></div>
                <div class="text-[11px] text-slate-400 mt-1.5">รองรับบุคลากร <span class="text-slate-200">2,300 คน</span></div>
              </div>
              <div class="py-5 pr-4 border-r border-white/[0.08]">
                <div class="font-mono text-2xl font-semibold text-white tracking-tight">79,900 <span class="text-xs font-sans font-normal text-sky-400">ม.²</span></div>
                <div class="text-[11px] text-slate-400 mt-1.5">พื้นที่อาคารรวม (21.87 เฮกตาร์)</div>
              </div>
              <div class="py-5 pl-5">
                <div class="font-mono text-base font-semibold text-sky-300 tracking-tight mt-1">Modular + BIM</div>
                <div class="text-[11px] text-slate-400 mt-2">ผสานโดรน UAV และโครงสร้างเหล็กสำเร็จรูป</div>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 2,
        group: 'site',
        cam: { pos: [0, 52, 36], target: [0, 0.5, 0] },
        defaultLight: 'day',
        hudTitle: 'Strategy · การก่อสร้างแบบคู่ขนาน (Parallel)',
        legend: [
          { color: '#e2e8f0', label: 'ผลิตโมดูลในโรงงาน (Off-site)' },
          { color: '#eab308', label: 'ทำฐานราก & ยกติดตั้งหน้างานพร้อมกัน' },
        ],
        pins: [
          { text: 'ฐานราก + ยกตั้งตู้คู่ขนาน', color: '#eab308', pos: [-10, 2.8, -5] },
          { text: 'ส่งชิ้นส่วนจากโรงงานตรงเวลา', color: '#38bdf8', pos: [10, 2.2, 20] },
        ],
        render: () => `
          <div class="space-y-7 slide-anim">
            <div class="space-y-2">
              <div class="text-[11px] font-mono tracking-widest uppercase text-sky-400/90">02 / Construction Strategy</div>
              <h2 class="text-xl sm:text-2xl font-semibold text-white leading-snug tracking-tight">เปลี่ยนงานเรียงลำดับ เป็นงานคู่ขนานนอกสถานที่</h2>
            </div>

            <div class="divide-y divide-white/[0.08] border-y border-white/[0.08] text-xs sm:text-[13px]">
              <div class="py-4 space-y-1.5">
                <div class="flex items-baseline justify-between gap-2">
                  <span class="font-medium text-slate-200">งานก่อสร้างคอนกรีตเดิม <span class="text-slate-500 font-mono text-[11px]">Serial</span></span>
                  <span class="font-mono text-xs text-rose-300">3–5 ปี</span>
                </div>
                <p class="text-slate-400 leading-relaxed">ทำทีละชั้นตามลำดับ ต้องปิดหลังคาก่อนจึงเดินท่อและตกแต่งได้ พึ่งพาสภาพอากาศและขาดความยืดหยุ่น</p>
              </div>

              <div class="py-4 space-y-1.5">
                <div class="flex items-baseline justify-between gap-2">
                  <span class="font-medium text-sky-300">โมดูลาร์สำเร็จรูป <span class="text-sky-400/60 font-mono text-[11px]">Parallel</span></span>
                  <span class="font-mono text-xs text-sky-300 font-semibold">12 วัน</span>
                </div>
                <p class="text-slate-300 leading-relaxed">ใช้ "ห้อง" เป็นหน่วยอิสระ หน้างานทำฐานรากควบคู่กับโรงงานผลิตโมดูลและเดินท่อย่อยสำเร็จรูปพร้อมกัน</p>
              </div>
            </div>

            <div class="space-y-2.5">
              <div class="text-[10px] font-mono uppercase tracking-widest text-slate-500">5 คุณสมบัติหลักของอาคารสำเร็จรูป</div>
              <div class="flex flex-wrap gap-x-5 gap-y-1.5 text-xs text-slate-300">
                <span>เบา</span>
                <span class="text-slate-600">·</span>
                <span>ดี</span>
                <span class="text-slate-600">·</span>
                <span class="text-sky-300 font-semibold">เร็ว</span>
                <span class="text-slate-600">·</span>
                <span>ประหยัดพลังงาน</span>
                <span class="text-slate-600">·</span>
                <span>เป็นมิตรต่อสิ่งแวดล้อม</span>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 3,
        group: 'site',
        cam: { pos: [-38, 28, 36], target: [0, 1, 0] },
        defaultLight: 'day',
        hudTitle: 'Site Scale · หมู่บ้านนักกีฬาทหารโลก (MWGs)',
        legend: [
          { color: '#aeb9c7', label: 'พื้นคอนกรีตเดิมหนา 300 มม.' },
          { color: '#e2e8f0', label: 'โซนแยกกักตัว 51,000 ตร.ม.' },
          { color: '#2dd4bf', label: 'ที่พักบุคลากร 9,000 ตร.ม.' },
        ],
        pins: [
          { text: 'พื้นที่แยกกักตัว 51,000 ม.²', color: '#38bdf8', pos: [-4, 2.6, 0] },
          { text: 'ที่พักบุคลากร 9,000 ม.²', color: '#2dd4bf', pos: [-5, 3.6, 13.5] },
          { text: 'พื้นคอนกรีตเดิม 300 มม.', color: '#cbd5e1', pos: [14, 0.8, 12] },
        ],
        render: () => `
          <div class="space-y-7 slide-anim">
            <div class="space-y-2">
              <div class="text-[11px] font-mono tracking-widest uppercase text-sky-400/90">03 / Site &amp; Project Scale</div>
              <h2 class="text-xl sm:text-2xl font-semibold text-white leading-snug tracking-tight">หมู่บ้านนักกีฬาทหารโลก 2019 (เขตเจียงเซี่ย)</h2>
            </div>

            <div class="divide-y divide-white/[0.08] border-y border-white/[0.08] text-xs sm:text-[13px]">
              <div class="py-4 space-y-1">
                <div class="text-[11px] font-mono uppercase tracking-wider text-sky-400">ความพร้อมพื้นที่เดิม</div>
                <p class="text-slate-300 leading-relaxed">มีพื้นคอนกรีตแข็งเดิมหนา <span class="font-mono text-white">300 มม.</span> ลดงานปรับระดับดินและเทฐาน ห่างใจกลางเมือง เหมาะแก่การควบคุมโรคแบบปิด</p>
              </div>
              <div class="py-4 space-y-1">
                <div class="text-[11px] font-mono uppercase tracking-wider text-sky-400">สัดส่วนพื้นที่ใช้สอย</div>
                <p class="text-slate-300 leading-relaxed">ที่ดิน <span class="font-mono text-white">21.87 เฮกตาร์</span> · อาคารรวม <span class="font-mono text-white">79,900 ม.²</span> แบ่งเป็นโซนแยกกักตัว <span class="font-mono text-sky-300">51,000 ม.²</span> และที่พักบุคลากร <span class="font-mono text-teal-300">9,000 ม.²</span></p>
              </div>
            </div>

            <div class="grid grid-cols-3 gap-4 pt-1">
              <div>
                <div class="font-mono text-xl font-semibold text-white">1,600</div>
                <div class="text-[11px] text-slate-400 mt-0.5">เตียงผู้ป่วย</div>
              </div>
              <div>
                <div class="font-mono text-xl font-semibold text-white">&gt;10,000</div>
                <div class="text-[11px] text-slate-400 mt-0.5">แรงงานช่วงพีค</div>
              </div>
              <div>
                <div class="font-mono text-xl font-semibold text-white">&gt;1,500</div>
                <div class="text-[11px] text-slate-400 mt-0.5">ชุดเครื่องจักร</div>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 4,
        group: 'site',
        cam: { pos: [0, 38, 28], target: [-4, 1, 0] },
        defaultLight: 'day',
        hudTitle: 'Infection Control · สามโซน สองช่องทาง + HDPE',
        legend: [
          { color: '#22c55e', label: 'โซนสะอาด (ช่องทางบุคลากรแกนกลาง)' },
          { color: '#f59e0b', label: 'โซนกึ่งปนเปื้อน (ห้องฆ่าเชื้อ / Buffer)' },
          { color: '#ef4444', label: 'โซนปนเปื้อน (หอผู้ป่วย / ทางผู้ป่วยนอก)' },
        ],
        pins: [
          { text: 'โซนสะอาด (แกนกลางแพทย์)', color: '#22c55e', pos: [-4, 2.5, 0] },
          { text: 'โซนกึ่งปนเปื้อน (Buffer)', color: '#f59e0b', pos: [-4, 2.2, -3.2] },
          { text: 'โซนปนเปื้อน (ผู้ป่วยด้านนอก)', color: '#ef4444', pos: [-4, 2.2, 8.8] },
        ],
        render: () => `
          <div class="space-y-6 slide-anim">
            <div class="space-y-2">
              <div class="text-[11px] font-mono tracking-widest uppercase text-sky-400/90">04 / Infection Control</div>
              <h2 class="text-xl sm:text-2xl font-semibold text-white leading-snug tracking-tight">ระบบ "สามโซน สองช่องทาง" &amp; ผังก้างปลา</h2>
            </div>

            <div class="grid grid-cols-3 gap-3 py-3 border-y border-white/[0.08] text-xs">
              <div class="space-y-0.5">
                <div class="flex items-center gap-1.5 font-medium text-emerald-300"><span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>โซนสะอาด</div>
                <div class="text-[11px] text-slate-400 pl-3">แกนกลางแพทย์</div>
              </div>
              <div class="space-y-0.5">
                <div class="flex items-center gap-1.5 font-medium text-amber-300"><span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>กึ่งปนเปื้อน</div>
                <div class="text-[11px] text-slate-400 pl-3">Buffer / ฆ่าเชื้อ</div>
              </div>
              <div class="space-y-0.5">
                <div class="flex items-center gap-1.5 font-medium text-rose-300"><span class="w-1.5 h-1.5 rounded-full bg-rose-400"></span>โซนปนเปื้อน</div>
                <div class="text-[11px] text-slate-400 pl-3">หอความดันลบ</div>
              </div>
            </div>

            <div class="space-y-4 text-xs sm:text-[13px] text-slate-300 leading-relaxed">
              <div>
                <div class="text-white font-medium mb-0.5">ผังก้างปลา (Fishbone Layout)</div>
                <p class="text-slate-400">หอผู้ป่วยความดันลบ <span class="font-mono text-slate-200">30 หอ</span> (เหนือ 15 / ใต้ 15 เว้นระยะ <span class="font-mono text-slate-200">12 ม.</span>) + <span class="font-mono text-slate-200">2 ICU</span></p>
              </div>
              <div>
                <div class="text-white font-medium mb-0.5">2 ช่องทางแยกขาด</div>
                <p class="text-slate-400">ผู้ป่วยเข้า-ออกด้านนอก บุคลากรเข้าจากแกนกลางผ่านห้องฆ่าเชื้อและเปลี่ยนชุด</p>
              </div>
              <div>
                <div class="text-white font-medium mb-0.5">ป้องกันสิ่งแวดล้อมระดับหลุมฝังกลบ</div>
                <p class="text-slate-400">ปูแผ่นกันซึม <span class="font-mono text-slate-200">HDPE</span> ทั่วโครงการ ฆ่าเชื้อน้ำเสีย น้ำฝน และลมแอร์ก่อนปล่อยทิ้ง</p>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 5,
        group: 'module',
        cam: { pos: [11, 8.5, 12], target: [0, 1.6, 0] },
        defaultLight: 'day',
        hudTitle: 'Nursing Module · แยกชิ้นส่วนโครงสร้าง 6 ส่วน',
        legend: [
          { color: '#1d6fe8', label: 'โครงเหล็กขึ้นรูปเย็นเชื่อม' },
          { color: '#22c55e', label: 'Buffer Room ตรงกลาง' },
          { color: '#cbd5e1', label: 'ห้องน้ำในตัว & เตียงผู้ป่วย 2 ฝั่ง' },
          { color: '#e2e8f0', label: 'ผนังแซนด์วิชฉนวนใยแก้ว & หลังคา' },
        ],
        pins: [
          { text: 'Buffer Room (สีเขียว)', color: '#22c55e', pos: [0, 2.2, -1.5] },
          { text: 'ห้องผู้ป่วยคู่ (2 เตียง/ฝั่ง)', color: '#38bdf8', pos: [-2.7, 1.8, 0] },
          { text: 'ห้องน้ำในตัว', color: '#94a3b8', pos: [0, 1.8, 2.0] },
        ],
        render: () => `
          <div class="space-y-6 slide-anim">
            <div class="space-y-2">
              <div class="text-[11px] font-mono tracking-widest uppercase text-sky-400/90">05 / Superstructure Systems</div>
              <h2 class="text-xl sm:text-2xl font-semibold text-white leading-snug tracking-tight">ระบบโครงสร้างเหล็กสำเร็จรูป 3 แบบ</h2>
              <p class="text-xs text-slate-400">ใช้แถบ <span class="text-sky-300">แยกชิ้นส่วนโมดูล</span> มุมขวาล่างเพื่อดูชื่อและหน้าที่ครบทั้ง 6 ส่วน</p>
            </div>

            <div class="divide-y divide-white/[0.08] border-y border-white/[0.08] text-xs sm:text-[13px]">
              <div class="py-4 space-y-1">
                <div class="flex items-baseline justify-between gap-2">
                  <span class="font-medium text-white">01 · หอผู้ป่วย (Box Modular)</span>
                  <span class="font-mono text-[11px] text-sky-400 shrink-0">3×6×2.9 / 2×6×2.9 ม.</span>
                </div>
                <p class="text-slate-400 leading-relaxed">โครงเหล็กขึ้นรูปเย็นเชื่อม 6 ด้าน + ผนังแซนด์วิชฉนวนใยแก้ว ฝังท่อย่อยจากโรงงาน ซ้อนได้ ≤ 3 ชั้น</p>
              </div>

              <div class="py-4 space-y-1">
                <div class="flex items-baseline justify-between gap-2">
                  <span class="font-medium text-white">02 · ICU / เทคนิคการแพทย์</span>
                  <span class="font-mono text-[11px] text-sky-400 shrink-0">สูง 4.3 ม. · พาด 18 ม.</span>
                </div>
                <p class="text-slate-400 leading-relaxed">ระบบโครงข้อแข็งเหล็ก (Steel Frame) รองรับช่วงพาดกว้างและกริดเสาที่ไม่สม่ำเสมอ</p>
              </div>

              <div class="py-4 space-y-1">
                <div class="flex items-baseline justify-between gap-2">
                  <span class="font-medium text-white">03 · ที่พักบุคลากร 2 ชั้น</span>
                  <span class="font-mono text-[11px] text-teal-400 shrink-0">3.64 × 5.46 ม.</span>
                </div>
                <p class="text-slate-400 leading-relaxed">บ้านโครงเหล็กเบาเสริมเคเบิลไขว้ พื้นโครงถักปูไม้ ติดตั้งและรื้อถอนได้รวดเร็ว</p>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 6,
        group: 'foundation',
        cam: { pos: [12, 7.5, 13], target: [0, 1.8, 0] },
        defaultLight: 'day',
        hudTitle: 'Foundation · หน้าตัดฐานราก 7 ชั้น',
        legend: [
          { color: '#1d6fe8', label: 'คาน H500×200×10×16 รองรับหอผู้ป่วย' },
          { color: '#60a5fa', label: 'ฐานรากแพ C40 (300 มม.) + เหล็ก 2 ชั้น' },
          { color: '#111827', label: 'แผ่นกันซึม HDPE (2 ผ้า 1 ฟิล์ม)' },
          { color: '#94a3b8', label: 'พื้น C30 (200 มม.) + เหล็ก Ø12@200' },
          { color: '#78350f', label: 'ชั้นดินบดอัดเดิม (≥60 kPa)' },
        ],
        pins: [
          { text: 'ฐานรากแพ C40 (300 มม.)', color: '#60a5fa', pos: [-2.5, 3.0, 0] },
          { text: 'คาน H500×200×10×16', color: '#38bdf8', pos: [2.6, 3.4, 0] },
          { text: 'HDPE (2 ผ้า 1 ฟิล์ม)', color: '#2dd4bf', pos: [0, 2.0, 3.6] },
        ],
        render: () => `
          <div class="space-y-6 slide-anim">
            <div class="space-y-2">
              <div class="text-[11px] font-mono tracking-widest uppercase text-sky-400/90">06 / Foundation Engineering</div>
              <h2 class="text-xl sm:text-2xl font-semibold text-white leading-snug tracking-tight">หน้าตัดฐานรากและระบบกันซึม 3 ชั้น</h2>
              <p class="text-xs text-slate-400">เลื่อนแถบ <span class="text-sky-300">แยกชั้นฐานราก</span> มุมขวาล่างเพื่อดูรายละเอียดครบทั้ง 7 ชั้น</p>
            </div>

            <div class="divide-y divide-white/[0.08] border-y border-white/[0.08] text-xs sm:text-[13px]">
              <div class="py-3.5 space-y-1">
                <div class="flex justify-between items-baseline gap-2">
                  <span class="font-medium text-white">พื้นแข็งทั้งผืน</span>
                  <span class="font-mono text-[11px] text-sky-400">C30 · 200 มม.</span>
                </div>
                <p class="text-slate-400">ใช้ลานจอดรถเดิม พื้นที่สีเขียวตรวจดิน ≥60 kPa และเทพื้นเสริมเหล็ก Ø12@200</p>
              </div>
              <div class="py-3.5 space-y-1">
                <div class="flex justify-between items-baseline gap-2">
                  <span class="font-medium text-white">แผ่นกันซึม HDPE</span>
                  <span class="font-mono text-[11px] text-teal-400">2 ผ้า 1 ฟิล์ม</span>
                </div>
                <p class="text-slate-400">แยกโครงสร้างเหนือดินออกจากดินและน้ำใต้ดิน 100%</p>
              </div>
              <div class="py-3.5 space-y-1">
                <div class="flex justify-between items-baseline gap-2">
                  <span class="font-medium text-white">โซนหอผู้ป่วย (น้ำหนักเบา)</span>
                  <span class="font-mono text-[11px] text-sky-400">H500×200×10×16</span>
                </div>
                <p class="text-slate-400">วางบนคานเหล็กรูปพรรณและค้ำยันบนพื้นแข็งโดยตรง</p>
              </div>
              <div class="py-3.5 space-y-1">
                <div class="flex justify-between items-baseline gap-2">
                  <span class="font-medium text-white">โซนเทคนิคการแพทย์ (แรงเสาสูง)</span>
                  <span class="font-mono text-[11px] text-sky-400">C40 · 300 มม.</span>
                </div>
                <p class="text-slate-400">เทฐานรากแพซ้อนชั้นเสริมเหล็กสองชั้นสองทิศทาง</p>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 7,
        group: 'site',
        cam: { pos: [44, 26, 40], target: [0, 1.2, 0] },
        defaultLight: 'day',
        hudTitle: 'Timeline · ลำดับการก่อสร้าง 12 วัน (Table 1)',
        legend: [
          { color: '#eab308', label: 'รถขุด & เครนยกประกอบ (Day 1–10)' },
          { color: '#111827', label: 'ปูแผ่นกันซึม HDPE (Day 3–4)' },
          { color: '#e2e8f0', label: 'ยกติดตั้งโมดูล 30 หอ (Day 5–12)' },
        ],
        pins: [],
        render: () => `
          <div class="space-y-5 slide-anim">
            <div class="space-y-2">
              <div class="text-[11px] font-mono tracking-widest uppercase text-sky-400/90">07 / 12-Day Timeline</div>
              <h2 class="text-xl sm:text-2xl font-semibold text-white leading-snug tracking-tight">ลำดับงานก่อสร้างเร่งด่วน (Table 1)</h2>
              <p class="text-xs text-slate-400">คลิกเลือกแต่ละช่วงวัน หรือกด <span class="text-sky-300">▶ เล่น</span> มุมขวาล่าง</p>
            </div>

            <div class="divide-y divide-white/[0.08] border-y border-white/[0.08] text-xs">
              <button data-tl-range="1-1" onclick="setTimelineDay(1)" class="tl-step-btn w-full text-left py-3 px-2.5 hover:bg-white/[0.03] transition cursor-pointer flex justify-between items-baseline gap-2">
                <div><span class="font-mono text-sky-400">26 ม.ค. · Day 1</span><div class="text-slate-300 mt-0.5">ออกแบบ BIM / Tekla เสร็จพร้อมส่งหน้างาน</div></div>
              </button>
              <button data-tl-range="2-2" onclick="setTimelineDay(2)" class="tl-step-btn w-full text-left py-3 px-2.5 hover:bg-white/[0.03] transition cursor-pointer flex justify-between items-baseline gap-2">
                <div><span class="font-mono text-sky-400">27 ม.ค. · Day 2</span><div class="text-slate-300 mt-0.5">ปรับดิน ขุดร่อง ฝังท่อน้ำและระบบไฟฟ้า</div></div>
                <span class="font-mono text-[10px] text-rose-300/90 shrink-0">ปกติ ~20 วัน</span>
              </button>
              <button data-tl-range="3-4" onclick="setTimelineDay(4)" class="tl-step-btn w-full text-left py-3 px-2.5 hover:bg-white/[0.03] transition cursor-pointer flex justify-between items-baseline gap-2">
                <div><span class="font-mono text-sky-400">28 ม.ค. · Day 3–4</span><div class="text-slate-300 mt-0.5">คานเบลีย์ + ปู HDPE 3 ชั้น + ที่พักบุคลากร</div></div>
                <span class="font-mono text-[10px] text-rose-300/90 shrink-0">ปกติ ~15 วัน</span>
              </button>
              <button data-tl-range="5-8" onclick="setTimelineDay(8)" class="tl-step-btn w-full text-left py-3 px-2.5 hover:bg-white/[0.03] transition cursor-pointer flex justify-between items-baseline gap-2">
                <div><span class="font-mono text-sky-400">29 ม.ค.–1 ก.พ. · Day 5–8</span><div class="text-slate-300 mt-0.5">ฐานรากแถบเสร็จ ยกตั้งตู้ 60% (รวม 65%)</div></div>
                <span class="font-mono text-[10px] text-rose-300/90 shrink-0">ปกติ 3–5 ปี</span>
              </button>
              <button data-tl-range="9-12" onclick="setTimelineDay(12)" class="tl-step-btn w-full text-left py-3 px-2.5 hover:bg-white/[0.03] transition cursor-pointer flex justify-between items-baseline gap-2">
                <div><span class="font-mono text-sky-400">2–6 ก.พ. · Day 9–12</span><div class="text-slate-300 mt-0.5">ติดตั้งครบ เปิดไฟตรวจรับและส่งมอบพื้นที่</div></div>
                <span class="font-mono text-[10px] text-emerald-400 shrink-0">100%</span>
              </button>
            </div>
          </div>
        `
      },
      {
        id: 8,
        group: 'site',
        cam: { pos: [38, 22, 34], target: [0, 3, 0] },
        defaultLight: 'day',
        hudTitle: 'Digital Twin · BIM + โดรน UAV สแกนพื้นที่',
        legend: [
          { color: '#f59e0b', label: 'โดรน UAV บินลาดตระเวนมุมสูง' },
          { color: '#38bdf8', label: 'เส้นสแกนวัดปริมาณงานดินบน Cloud' },
        ],
        pins: [
          { text: 'UAV สแกนวัดดินอัตโนมัติ', color: '#38bdf8', pos: [-8, 9.2, -5] },
          { text: 'BIM 3D Coordination', color: '#22d3ee', pos: [17.5, 4.2, -2] },
        ],
        render: () => `
          <div class="space-y-6 slide-anim">
            <div class="space-y-2">
              <div class="text-[11px] font-mono tracking-widest uppercase text-sky-400/90">08 / Digital Technologies</div>
              <h2 class="text-xl sm:text-2xl font-semibold text-white leading-snug tracking-tight">BIM ประสานงานทั้งประเทศ + โดรนบน Cloud</h2>
            </div>

            <div class="divide-y divide-white/[0.08] border-y border-white/[0.08] text-xs sm:text-[13px]">
              <div class="py-4 space-y-2">
                <div class="font-mono text-[11px] uppercase tracking-wider text-sky-400">BIM Platform (Tekla + FEM)</div>
                <ul class="space-y-1.5 text-slate-300 leading-relaxed">
                  <li>· นักออกแบบหลายร้อยคนทั่วประเทศทำงานร่วมกันบนแพลตฟอร์มเดียว</li>
                  <li>· จำลองผังและระบบท่อล่วงหน้า ลดปัญหาแบบชนกัน (Clash)</li>
                  <li>· ถอดแบบสั่งผลิตโรงงานอัตโนมัติ รันเลขยกประกอบเหมือนต่อบล็อกไม้</li>
                </ul>
              </div>

              <div class="py-4 space-y-2">
                <div class="font-mono text-[11px] uppercase tracking-wider text-amber-400">โดรน UAV + Cloud Computing</div>
                <ul class="space-y-1.5 text-slate-300 leading-relaxed">
                  <li>· ถ่ายภาพไทม์แลปส์มุมสูง และวัดปริมาณงานดินอัตโนมัติบนคลาวด์</li>
                  <li>· ตรวจสอบความคืบหน้าและจัดการความปลอดภัยแบบเรียลไทม์</li>
                </ul>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 9,
        group: 'site',
        cam: { pos: [40, 19, 36], target: [0, 1.5, 0] },
        defaultLight: 'sunset',
        hudTitle: 'Summary · ต้นแบบโรงพยาบาลฉุกเฉินยุคใหม่',
        legend: [
          { color: '#38bdf8', label: 'Off-site Modular เร็วขึ้น >50%' },
          { color: '#22c55e', label: 'ต่อยอดจาก รพ.เสี่ยวทังซาน (2003)' },
        ],
        pins: [
          { text: 'Off-site Modular เร็วขึ้น >50%', color: '#38bdf8', pos: [-4, 3.2, 0] },
          { text: 'มาตรฐานอาคารภัยพิบัติยุคใหม่', color: '#22c55e', pos: [17.5, 4.0, -2] },
        ],
        render: () => `
          <div class="space-y-6 slide-anim">
            <div class="space-y-2">
              <div class="text-[11px] font-mono tracking-widest uppercase text-sky-400/90">09 / Trends &amp; Conclusions</div>
              <h2 class="text-xl sm:text-2xl font-semibold text-white leading-snug tracking-tight">แนวโน้มอุตสาหกรรมและบทสรุป 5 ประการ</h2>
            </div>

            <div class="grid grid-cols-3 gap-4 py-3.5 border-y border-white/[0.08] text-xs">
              <div>
                <div class="font-medium text-sky-300">1. Digital</div>
                <div class="text-[11px] text-slate-400 mt-1">Big Data, AI, 5G &amp; UAV</div>
              </div>
              <div>
                <div class="font-medium text-sky-300">2. Synergy</div>
                <div class="text-[11px] text-slate-400 mt-1">ผู้รับเหมาผสานบริษัทเทคโนโลยี</div>
              </div>
              <div>
                <div class="font-medium text-sky-300">3. Off-site</div>
                <div class="text-[11px] text-slate-400 mt-1">เร็วขึ้น &gt;50% ลดต้นทุน</div>
              </div>
            </div>

            <div class="space-y-2.5 text-xs sm:text-[13px]">
              <div class="text-[10px] font-mono uppercase tracking-widest text-slate-500">Key Takeaways</div>
              <ol class="space-y-2 text-slate-400 leading-relaxed">
                <li><span class="font-mono text-sky-400 mr-2">01</span><span class="text-slate-200 font-medium">BIM เป็นศูนย์กลาง:</span> เชื่อมโยงข้อมูลและทีมออกแบบทุกฝ่าย</li>
                <li><span class="font-mono text-sky-400 mr-2">02</span><span class="text-slate-200 font-medium">แบบ 3 มิติตั้งแต่เริ่มต้น:</span> วางผังไซต์และระดับดินอย่างแม่นยำ</li>
                <li><span class="font-mono text-sky-400 mr-2">03</span><span class="text-slate-200 font-medium">มาตรฐานการออกแบบ:</span> เผื่อระบบท่อและการขนส่งล่วงหน้า</li>
                <li><span class="font-mono text-sky-400 mr-2">04</span><span class="text-slate-200 font-medium">Off-site Game-changer:</span> เพิ่มผลิตภาพด้วยการทำงานคู่ขนาน</li>
                <li><span class="font-mono text-sky-400 mr-2">05</span><span class="text-slate-200 font-medium">ต่อยอดจากเสี่ยวทังซาน (2003):</span> สู่มาตรฐานโรงพยาบาลภัยพิบัติยุคใหม่</li>
              </ol>
            </div>
          </div>
        `
      }
    ];

    // =========================================================================
    // 2. CUSTOM VANILLA JS ORBIT CONTROLLER (ZERO EXTERNAL DEPENDENCIES)
    // =========================================================================
    class CustomOrbitController {
      constructor(camera, domElement) {
        this.camera = camera;
        this.domElement = domElement;
        this.target = new THREE.Vector3(0, 1, 0);
        this.spherical = new THREE.Spherical(54, Math.PI / 3, Math.PI / 4);
        this.goalSpherical = this.spherical.clone();
        this.goalTarget = this.target.clone();
        this.damping = 0.1;
        this.minDist = 6;
        this.maxDist = 80;
        this.minPhi = 0.08;
        this.maxPhi = Math.PI / 2 - 0.04;
        this.autoRotate = true;
        this.autoRotateSpeed = 0.2;
        this.onAutoRotateChange = null;
        this.dragging = false;
        this.mode = 'orbit';
        this.lastX = 0;
        this.lastY = 0;
        this.pinchDist = 0;
        this._bind();
        this.update(0);
      }
      setAutoRotate(state) {
        if (this.autoRotate !== state) {
          this.autoRotate = state;
          if (this.onAutoRotateChange) this.onAutoRotateChange(state);
        }
      }
      setPreset(pos, target, resumeAutoRotate = true) {
        this.goalTarget.set(target[0], target[1], target[2]);
        const off = new THREE.Vector3(pos[0], pos[1], pos[2]).sub(this.goalTarget);
        const nextSph = new THREE.Spherical().setFromVector3(off);
        // Wrap theta along shortest angular path to avoid multi-turn spinbacks
        const twoPi = Math.PI * 2;
        const deltaTheta = ((nextSph.theta - this.spherical.theta) % twoPi + twoPi + Math.PI) % twoPi - Math.PI;
        this.goalSpherical.radius = Math.max(this.minDist, Math.min(this.maxDist, nextSph.radius));
        this.goalSpherical.phi = Math.max(this.minPhi, Math.min(this.maxPhi, nextSph.phi));
        this.goalSpherical.theta = this.spherical.theta + deltaTheta;
        this.setAutoRotate(resumeAutoRotate);
      }
      _pan(dx, dy) {
        const f = this.spherical.radius * 0.0014;
        const fwd = new THREE.Vector3();
        this.camera.getWorldDirection(fwd);
        fwd.y = 0; fwd.normalize();
        const right = new THREE.Vector3().crossVectors(fwd, new THREE.Vector3(0, 1, 0)).normalize();
        this.goalTarget.addScaledVector(right, -dx * f);
        this.goalTarget.addScaledVector(fwd, dy * f);
      }
      _bind() {
        const el = this.domElement;
        el.addEventListener('contextmenu', e => e.preventDefault());
        el.addEventListener('mousedown', e => {
          this.setAutoRotate(false);
          this.dragging = true;
          this.mode = (e.button === 2 || e.shiftKey) ? 'pan' : 'orbit';
          this.lastX = e.clientX; this.lastY = e.clientY;
        });
        window.addEventListener('mousemove', e => {
          if (!this.dragging) return;
          const dx = e.clientX - this.lastX, dy = e.clientY - this.lastY;
          this.lastX = e.clientX; this.lastY = e.clientY;
          if (this.mode === 'orbit') {
            this.goalSpherical.theta -= dx * 0.0065;
            this.goalSpherical.phi = Math.max(this.minPhi, Math.min(this.maxPhi, this.goalSpherical.phi - dy * 0.0065));
          } else this._pan(dx, dy);
        });
        window.addEventListener('mouseup', () => { this.dragging = false; });
        el.addEventListener('wheel', e => {
          e.preventDefault();
          this.setAutoRotate(false);
          const s = Math.exp(Math.max(-120, Math.min(120, e.deltaY)) * 0.0012);
          this.goalSpherical.radius = Math.max(this.minDist, Math.min(this.maxDist, this.goalSpherical.radius * s));
        }, { passive: false });
        el.addEventListener('touchstart', e => {
          this.setAutoRotate(false);
          if (e.touches.length === 1) {
            this.dragging = true; this.mode = 'orbit';
            this.lastX = e.touches[0].clientX; this.lastY = e.touches[0].clientY;
          } else if (e.touches.length === 2) {
            this.dragging = false;
            this.pinchDist = Math.hypot(e.touches[0].clientX - e.touches[1].clientX, e.touches[0].clientY - e.touches[1].clientY);
          }
        }, { passive: true });
        el.addEventListener('touchmove', e => {
          if (e.touches.length === 1 && this.dragging) {
            const dx = e.touches[0].clientX - this.lastX, dy = e.touches[0].clientY - this.lastY;
            this.lastX = e.touches[0].clientX; this.lastY = e.touches[0].clientY;
            this.goalSpherical.theta -= dx * 0.007;
            this.goalSpherical.phi = Math.max(this.minPhi, Math.min(this.maxPhi, this.goalSpherical.phi - dy * 0.007));
          } else if (e.touches.length === 2) {
            const d = Math.hypot(e.touches[0].clientX - e.touches[1].clientX, e.touches[0].clientY - e.touches[1].clientY);
            if (this.pinchDist > 0) {
              this.goalSpherical.radius = Math.max(this.minDist, Math.min(this.maxDist, this.goalSpherical.radius * (this.pinchDist / d)));
            }
            this.pinchDist = d;
          }
        }, { passive: true });
        el.addEventListener('touchend', () => { this.dragging = false; this.pinchDist = 0; });
      }
      update(dt = 0.016) {
        if (this.autoRotate && !this.dragging) {
          this.goalSpherical.theta += this.autoRotateSpeed * dt;
        }
        const k = 1 - Math.exp(-dt * 7); // same smoothness at any frame rate
        this.spherical.radius += (this.goalSpherical.radius - this.spherical.radius) * k;
        this.spherical.phi += (this.goalSpherical.phi - this.spherical.phi) * k;
        this.spherical.theta += (this.goalSpherical.theta - this.spherical.theta) * k;
        this.target.lerp(this.goalTarget, k);
        const off = new THREE.Vector3().setFromSpherical(this.spherical);
        this.camera.position.copy(this.target).add(off);
        this.camera.lookAt(this.target);
      }
    }

    // =========================================================================
    // 3. COMPACT SHARED PROCEDURAL TEXTURES (128x128 / 256x256)
    // =========================================================================
    const Tex = {};
    function createCompactTextures() {
      // 1. Sandwich Wall Panel (256x256)
      const c1 = document.createElement('canvas'); c1.width = c1.height = 256;
      const g1 = c1.getContext('2d');
      g1.fillStyle = '#eef2f6'; g1.fillRect(0, 0, 256, 256);
      for (let x = 0; x < 256; x += 12) {
        g1.fillStyle = 'rgba(148,163,184,0.22)'; g1.fillRect(x, 0, 4, 256);
      }
      g1.fillStyle = '#1d6fe8'; g1.fillRect(0, 185, 256, 18);
      g1.fillStyle = '#38bdf8'; g1.fillRect(0, 203, 256, 5);
      Tex.wall = new THREE.CanvasTexture(c1);
      Tex.wall.wrapS = Tex.wall.wrapT = THREE.RepeatWrapping;

      // 2. Concrete Slab (128x128)
      const c2 = document.createElement('canvas'); c2.width = c2.height = 128;
      const g2 = c2.getContext('2d');
      g2.fillStyle = '#b4bfcc'; g2.fillRect(0, 0, 128, 128);
      for (let i = 0; i < 600; i++) {
        g2.fillStyle = i % 2 ? 'rgba(255,255,255,0.22)' : 'rgba(71,85,105,0.18)';
        g2.fillRect(Math.random() * 128, Math.random() * 128, 2, 2);
      }
      g2.strokeStyle = 'rgba(71,85,105,0.35)'; g2.strokeRect(1, 1, 126, 126);
      Tex.concrete = new THREE.CanvasTexture(c2);
      Tex.concrete.wrapS = Tex.concrete.wrapT = THREE.RepeatWrapping;
      Tex.concrete.repeat.set(6, 4);

      // 3. Asphalt Road (128x128)
      const c3 = document.createElement('canvas'); c3.width = c3.height = 128;
      const g3 = c3.getContext('2d');
      g3.fillStyle = '#333c4a'; g3.fillRect(0, 0, 128, 128);
      g3.fillStyle = 'rgba(248,250,252,0.65)';
      g3.fillRect(62, 16, 4, 32); g3.fillRect(62, 80, 4, 32);
      Tex.asphalt = new THREE.CanvasTexture(c3);
      Tex.asphalt.wrapS = Tex.asphalt.wrapT = THREE.RepeatWrapping;
      Tex.asphalt.repeat.set(6, 6);

      // 4. HDPE Geomembrane (128x128)
      const c4 = document.createElement('canvas'); c4.width = c4.height = 128;
      const g4 = c4.getContext('2d');
      g4.fillStyle = '#181e27'; g4.fillRect(0, 0, 128, 128);
      g4.strokeStyle = '#2d3748'; g4.lineWidth = 2;
      g4.strokeRect(0, 0, 64, 64); g4.strokeRect(64, 64, 64, 64);
      Tex.hdpe = new THREE.CanvasTexture(c4);
      Tex.hdpe.wrapS = Tex.hdpe.wrapT = THREE.RepeatWrapping;
      Tex.hdpe.repeat.set(8, 8);

      // 5. Soil Strata (128x128)
      const c5 = document.createElement('canvas'); c5.width = c5.height = 128;
      const g5 = c5.getContext('2d');
      g5.fillStyle = '#6b4423'; g5.fillRect(0, 0, 128, 128);
      for (let y = 0; y < 128; y += 16) {
        g5.fillStyle = y % 32 ? 'rgba(138,90,48,0.45)' : 'rgba(65,38,18,0.45)';
        g5.fillRect(0, y, 128, 10);
      }
      Tex.soil = new THREE.CanvasTexture(c5);
      Tex.soil.wrapS = Tex.soil.wrapT = THREE.RepeatWrapping;
    }

    // =========================================================================
    // 4. THREE.JS HIGH-PERFORMANCE ENGINE (3 SHARED GROUPS + INSTANCEDMESH)
    // =========================================================================
    let scene, camera, renderer, controller, clock;
    let hemiLight, sunLight, fillLight;
    let siteGroup, moduleGroup, foundationGroup;
    let zoningOverlay, uavOverlay, cranesGroup, trucksGroup;
    let wardInst, winInst, spineMesh, icuMesh, staffGroup, utilitiesGroup;
    let xrayWardsGroup, xrayWardFrameInst, xrayWardDuctInst, xrayWardBedInst;
    let tlExcavators, tlTrenches, tlHdpe, hdpeRoller;

    const trackedMats = [];
    const xrayOnlyObjects = [];
    const windowMats = [];
    const flowDots = [];
    const uavList = [];
    const craneRigs = [];
    const excavatorRigs = [];
    const truckList = [];
    const wardTargets = [];
    const animDummy = new THREE.Object3D();
    let moduleParts = [];
    let fndParts = [];

    let currentSlideIdx = 0;
    let shadowsEnabled = true;
    let layerLabelsEnabled = true;
    let pinsEnabled = true;
    let uiVisible = true;
    let settingsOpen = false;
    let legendOpen = false;
    let currentLight = 'day';
    let currentView = 'pbr';

    let modExplode = 0, modExplodeTarget = 0;
    let fndExplode = 0, fndExplodeTarget = 0;
    let autoExplodeTimer = null;
    let hoveredPart = null;

    const tl = { day: 12, visualDay: 12, playing: false };
    let fpsFrames = 0, fpsLast = performance.now();

    function trackMat(mat, isOuter = false) {
      mat.userData.origColor = mat.color ? mat.color.clone() : null;
      mat.userData.origOpacity = mat.opacity;
      mat.userData.origTransparent = mat.transparent;
      mat.userData.origDepthWrite = mat.depthWrite;
      mat.userData.isOuter = isOuter;
      trackedMats.push(mat);
      return mat;
    }

    // Lightweight Geometry Merger for High-FPS X-Ray Interior Structures (No external deps)
    function mergeBoxGeoms(specs) {
      const posArr = [], normArr = [], idxArr = [];
      let vOffset = 0;
      const m = new THREE.Matrix4();
      const q = new THREE.Quaternion();
      const e = new THREE.Euler();
      const s = new THREE.Vector3(1, 1, 1);
      const p = new THREE.Vector3();

      for (let i = 0; i < specs.length; i++) {
        const [w, h, d, x, y, z, rx = 0, ry = 0, rz = 0] = specs[i];
        const g = new THREE.BoxGeometry(w, h, d);
        e.set(rx, ry, rz);
        q.setFromEuler(e);
        p.set(x, y, z);
        m.compose(p, q, s);
        g.applyMatrix4(m);

        const pos = g.attributes.position.array;
        const norm = g.attributes.normal.array;
        for (let j = 0; j < pos.length; j++) {
          posArr.push(pos[j]);
          normArr.push(norm[j]);
        }
        if (g.index) {
          const idx = g.index.array;
          for (let j = 0; j < idx.length; j++) idxArr.push(idx[j] + vOffset);
        } else {
          const count = pos.length / 3;
          for (let j = 0; j < count; j++) idxArr.push(vOffset + j);
        }
        vOffset += pos.length / 3;
        g.dispose();
      }

      const merged = new THREE.BufferGeometry();
      merged.setAttribute('position', new THREE.Float32BufferAttribute(posArr, 3));
      merged.setAttribute('normal', new THREE.Float32BufferAttribute(normArr, 3));
      merged.setIndex(idxArr);
      return merged;
    }

    function resizeRenderer() {
      const wrap = document.getElementById('viewport-wrap');
      if (!wrap || !renderer || !camera) return;
      const w = Math.max(wrap.clientWidth, 300);
      const h = Math.max(wrap.clientHeight, 300);
      camera.aspect = w / h;
      camera.updateProjectionMatrix();
      renderer.setSize(w, h, false);
      renderer.domElement.style.width = '100%';
      renderer.domElement.style.height = '100%';
    }

    let skyDome, nightGlow;
    function addScenery() {
      // gradient sky that follows the colours of each view mode
      skyDome = new THREE.Mesh(new THREE.SphereGeometry(230, 24, 12), new THREE.ShaderMaterial({
        side: THREE.BackSide, depthWrite: false,
        uniforms: { top: { value: scene.background }, low: { value: scene.fog.color } },
        vertexShader: 'varying float h; void main(){ h = normalize(position).y; gl_Position = projectionMatrix * modelViewMatrix * vec4(position,1.0); }',
        fragmentShader: 'uniform vec3 top; uniform vec3 low; varying float h; void main(){ gl_FragColor = vec4(mix(low, top*0.82, smoothstep(0.0,0.55,h)),1.0); }'
      }));
      scene.add(skyDome);

      const d = new THREE.Object3D();
      const many = (geo, mat, list, shadow) => {
        const m = new THREE.InstancedMesh(geo, mat, list.length);
        list.forEach(([x, y, z, sc = 1], i) => { d.position.set(x, y, z); d.scale.setScalar(sc); d.updateMatrix(); m.setMatrixAt(i, d.matrix); });
        m.castShadow = !!shadow;
        siteGroup.add(m);
        return m;
      };
      const lambert = c => trackMat(new THREE.MeshLambertMaterial({ color: c }), true);

      const trees = [];
      for (let x = -40; x <= 44; x += 4.2) trees.push([x, 0, 29 + (x % 3) * 0.4]);
      for (let z = -25; z <= 19; z += 4.4) trees.push([36.5, 0, z], [-34.5, 0, z]);
      for (let x = -22; x <= 26; x += 4.8) trees.push([x, 0, -23]);
      const size = i => 0.8 + ((i * 7) % 5) * 0.12;
      many(new THREE.CylinderGeometry(0.13, 0.18, 1, 6), lambert(0x7c5a3a), trees.map((t, i) => [t[0], 0.5 * size(i), t[2], size(i)]));
      many(new THREE.IcosahedronGeometry(0.95, 1), lambert(0x3f8f5a), trees.map((t, i) => [t[0], 1.55 * size(i), t[2], size(i)]), true);

      // lane markings
      const paint = lambert(0xf8fafc), h = [], v = [];
      for (let x = -55; x <= 55; x += 3.4) h.push([x, -0.03, 24.5]);
      for (let z = -40; z <= 20; z += 3.4) v.push([31.5, -0.03, z], [-29.5, -0.03, z]);
      many(new THREE.BoxGeometry(1.6, 0.02, 0.16), paint, h);
      many(new THREE.BoxGeometry(0.16, 0.02, 1.6), paint, v);

      // street lamps, lit in night mode
      const lamps = [];
      for (let x = -24; x <= 26; x += 10) lamps.push([x, 0, 21.4]);
      many(new THREE.CylinderGeometry(0.06, 0.08, 2.8, 6), lambert(0x475569), lamps.map(l => [l[0], 1.4, l[2]]));
      many(new THREE.SphereGeometry(0.2, 8, 6), new THREE.MeshBasicMaterial({ color: 0xfff1b8 }), lamps.map(l => [l[0], 2.85, l[2]]));
      nightGlow = many(new THREE.CircleGeometry(2.4, 20).rotateX(-Math.PI / 2), new THREE.MeshBasicMaterial({ color: 0xffc85c, transparent: true, opacity: 0.22, blending: THREE.AdditiveBlending, depthWrite: false }), lamps.map(l => [l[0], 0.1, l[2]]));

      // ambulances
      const white = lambert(0xffffff), red = lambert(0xef4444), dark = lambert(0x1e293b);
      const part = (g, w, hh, l, mat, x, y, z) => { const m = new THREE.Mesh(new THREE.BoxGeometry(w, hh, l), mat); m.position.set(x, y, z); m.castShadow = true; g.add(m); };
      [12, 16.5, 21].forEach(x => {
        const a = new THREE.Group();
        part(a, 1.9, 1, 1.15, white, -0.3, 0.85, 0);
        part(a, 0.8, 0.7, 1.15, white, 1.05, 0.7, 0);
        part(a, 1.92, 0.16, 1.17, red, -0.3, 0.8, 0);
        part(a, 0.3, 0.14, 0.7, red, 0.3, 1.43, 0);
        [-0.8, 0.9].forEach(wx => part(a, 0.42, 0.42, 1.25, dark, wx, 0.27, 0));
        a.position.set(x, 0, 19.6);
        siteGroup.add(a);
      });

      // crisp outlines on the large buildings
      const edgeMat = new THREE.LineBasicMaterial({ color: 0x1e3a5f, transparent: true, opacity: 0.35 });
      const big = [];
      siteGroup.traverse(o => {
        const g = o.isMesh && !o.isInstancedMesh && o.geometry.parameters;
        if (g && g.width > 4 && g.height > 1.5) big.push(o);
      });
      big.forEach(o => o.add(new THREE.LineSegments(new THREE.EdgesGeometry(o.geometry), edgeMat)));
    }

    function initThree() {
      const container = document.getElementById('canvas-container');
      const wrap = document.getElementById('viewport-wrap');
      clock = new THREE.Clock();

      scene = new THREE.Scene();
      scene.background = new THREE.Color(0x93c5fd);
      scene.fog = new THREE.Fog(0xbae6fd, 75, 220);

      const w = Math.max(wrap.clientWidth, 300);
      const h = Math.max(wrap.clientHeight, 300);
      camera = new THREE.PerspectiveCamera(42, w / h, 0.3, 300);

      renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
      renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
      renderer.shadowMap.enabled = true;
      renderer.shadowMap.type = THREE.PCFSoftShadowMap;
      container.appendChild(renderer.domElement);

      // 3-Point Architectural Lighting (Lightweight & Bright)
      hemiLight = new THREE.HemisphereLight(0xe0f2fe, 0x64748b, 1.05);
      scene.add(hemiLight);

      sunLight = new THREE.DirectionalLight(0xfffbeb, 1.15);
      sunLight.position.set(38, 52, 32);
      sunLight.castShadow = true;
      sunLight.shadow.mapSize.width = 2048;
      sunLight.shadow.mapSize.height = 2048;
      sunLight.shadow.camera.near = 8;
      sunLight.shadow.camera.far = 140;
      const d = 38;
      sunLight.shadow.camera.left = -d;
      sunLight.shadow.camera.right = d;
      sunLight.shadow.camera.top = d;
      sunLight.shadow.camera.bottom = -d;
      sunLight.shadow.bias = -0.0008;
      scene.add(sunLight);

      fillLight = new THREE.DirectionalLight(0x93c5fd, 0.4);
      fillLight.position.set(-35, 22, -28);
      scene.add(fillLight);

      controller = new CustomOrbitController(camera, renderer.domElement);
      createCompactTextures();

      // Build ONLY 3 Shared Groups (Never recreated on slide switch)
      buildSiteGroup();
      buildModuleGroup();
      buildFoundationGroup();
      addScenery();

      resizeRenderer();
      if (typeof ResizeObserver !== 'undefined') {
        new ResizeObserver(() => resizeRenderer()).observe(wrap);
      }
      window.addEventListener('resize', resizeRenderer);
    }

    // -------------------------------------------------------------------------
    // GROUP 1: FULL SITE MASTERPLAN (Slides 1-4, 7-9 — InstancedMesh 60 FPS)
    // -------------------------------------------------------------------------
    function buildSiteGroup() {
      siteGroup = new THREE.Group();
      const dummy = new THREE.Object3D();

      // 1. Surrounding Terrain, Lake & Existing 300mm Hardened Concrete Pad
      const terrain = new THREE.Mesh(
        new THREE.PlaneGeometry(240, 240),
        trackMat(new THREE.MeshLambertMaterial({ color: 0x7c8b6f }))
      );
      terrain.rotation.x = -Math.PI / 2;
      terrain.position.y = -0.18;
      terrain.receiveShadow = true;
      siteGroup.add(terrain);

      // Nearby Wuhan Lake (Northwest backdrop)
      const lake = new THREE.Mesh(
        new THREE.PlaneGeometry(95, 55),
        trackMat(new THREE.MeshPhongMaterial({ color: 0x3b82f6, shininess: 85 }))
      );
      lake.rotation.x = -Math.PI / 2;
      lake.position.set(-56, -0.12, -56);
      siteGroup.add(lake);

      // 300mm Hardened Concrete Site Base (MWGs Parking Lot)
      const sitePad = new THREE.Mesh(
        new THREE.BoxGeometry(56, 0.24, 42),
        trackMat(new THREE.MeshLambertMaterial({ map: Tex.concrete, color: 0xd1d9e4 }))
      );
      sitePad.position.set(1, -0.08, 1.5);
      sitePad.receiveShadow = true;
      siteGroup.add(sitePad);

      // Perimeter Asphalt Roads (Qiangjun Rd & Site Access)
      const roadMat = trackMat(new THREE.MeshLambertMaterial({ map: Tex.asphalt }));
      const roadS = new THREE.Mesh(new THREE.BoxGeometry(115, 0.12, 5.4), roadMat);
      roadS.position.set(0, -0.1, 24.5); roadS.receiveShadow = true;
      const roadE = new THREE.Mesh(new THREE.BoxGeometry(5.4, 0.12, 85), roadMat);
      roadE.position.set(31.5, -0.1, 0); roadE.receiveShadow = true;
      const roadW = new THREE.Mesh(new THREE.BoxGeometry(4.4, 0.12, 85), roadMat);
      roadW.position.set(-29.5, -0.1, 0); roadW.receiveShadow = true;
      siteGroup.add(roadS, roadE, roadW);

      // 2. Surrounding Wuhan Residential High-Rise Skyline (1 InstancedMesh = 1 Draw Call)
      const cityMat = trackMat(new THREE.MeshLambertMaterial({ color: 0x94a3b8 }), true);
      const cityInst = new THREE.InstancedMesh(new THREE.BoxGeometry(1, 1, 1), cityMat, 32);
      for (let i = 0; i < 32; i++) {
        const ang = (i / 32) * Math.PI * 2;
        const rad = 88 + (i % 4) * 10;
        const h = 14 + (i % 5) * 5;
        const bw = 5.5 + (i % 3) * 1.5;
        dummy.position.set(Math.cos(ang) * rad, h / 2 - 0.18, Math.sin(ang) * rad);
        dummy.scale.set(bw, h, bw * 0.75);
        dummy.rotation.set(0, ang, 0);
        dummy.updateMatrix();
        cityInst.setMatrixAt(i, dummy.matrix);
      }
      cityInst.instanceMatrix.needsUpdate = true;
      siteGroup.add(cityInst);

      // 3. HDPE Waterproof Geomembrane Layer (Timeline Day 3+ & Slide 4)
      tlHdpe = new THREE.Mesh(
        new THREE.BoxGeometry(36, 0.06, 21),
        trackMat(new THREE.MeshLambertMaterial({ map: Tex.hdpe }))
      );
      tlHdpe.position.set(-4, 0.07, 0);
      tlHdpe.receiveShadow = true;
      tlHdpe.visible = false;
      siteGroup.add(tlHdpe);

      // Leading Roller Bar for HDPE Unrolling Animation
      hdpeRoller = new THREE.Mesh(
        new THREE.CylinderGeometry(0.28, 0.28, 21.2, 10),
        trackMat(new THREE.MeshPhongMaterial({ color: 0x38bdf8, shininess: 80 }))
      );
      hdpeRoller.rotation.x = Math.PI / 2;
      hdpeRoller.position.set(-22, 0.24, 0);
      hdpeRoller.visible = false;
      siteGroup.add(hdpeRoller);

      // 4. Fishbone Isolation Wards: 30 Modular Wings (15 North + 15 South)
      const wallMat = trackMat(new THREE.MeshLambertMaterial({ map: Tex.wall }), true);
      const winMat = trackMat(new THREE.MeshLambertMaterial({
        color: 0x0f2942,
        emissive: new THREE.Color(0x000000)
      }));
      windowMats.push(winMat);

      wardInst = new THREE.InstancedMesh(new THREE.BoxGeometry(1.25, 1.85, 7.6), wallMat, 30);
      wardInst.castShadow = true;
      wardInst.receiveShadow = true;

      winInst = new THREE.InstancedMesh(new THREE.BoxGeometry(1.31, 0.44, 6.8), winMat, 30);

      wardTargets.length = 0;
      let wIdx = 0;
      for (let i = 0; i < 15; i++) {
        const wx = -18 + i * 2.0;
        [-5.3, 5.3].forEach(wz => {
          wardTargets.push({ x: wx, z: wz, startDay: 5.2 + (wIdx / 30) * 4.5 });
          dummy.position.set(wx, 1.04, wz);
          dummy.scale.set(1, 1, 1);
          dummy.rotation.set(0, 0, 0);
          dummy.updateMatrix();
          wardInst.setMatrixAt(wIdx, dummy.matrix);

          dummy.position.set(wx, 1.25, wz);
          dummy.updateMatrix();
          winInst.setMatrixAt(wIdx, dummy.matrix);
          wIdx++;
        });
      }
      wardInst.instanceMatrix.needsUpdate = true;
      winInst.instanceMatrix.needsUpdate = true;
      siteGroup.add(wardInst, winInst);

      // 4b. X-Ray Interior Structure for All 30 Fishbone Wards (3 InstancedMeshes = 3 Draw Calls)
      const xraySteelMat = new THREE.MeshLambertMaterial({ color: 0x1d4ed8 });
      const xrayDuctMat = new THREE.MeshLambertMaterial({ color: 0x06b6d4 });
      const xrayEquipMat = new THREE.MeshLambertMaterial({ color: 0xf59e0b });
      const xrayCleanMat = new THREE.MeshLambertMaterial({ color: 0x10b981 });

      const wardFrameSpecs = [];
      [-3.6, -1.8, 0, 1.8, 3.6].forEach(pz => {
        wardFrameSpecs.push(
          [0.07, 1.74, 0.07, -0.55, 0, pz],
          [0.07, 1.74, 0.07, 0.55, 0, pz],
          [1.16, 0.07, 0.07, 0, 0.83, pz],
          [1.16, 0.07, 0.07, 0, -0.83, pz]
        );
      });
      wardFrameSpecs.push(
        [0.07, 0.07, 7.26, -0.55, 0.83, 0],
        [0.07, 0.07, 7.26, 0.55, 0.83, 0],
        [0.07, 0.07, 7.26, -0.55, -0.83, 0],
        [0.07, 0.07, 7.26, 0.55, -0.83, 0]
      );
      const wardDuctSpecs = [
        [0.22, 0.16, 7.0, 0, 0.62, 0],
        [0.98, 1.24, 0.05, 0, -0.18, -1.8],
        [0.98, 1.24, 0.05, 0, -0.18, 0],
        [0.98, 1.24, 0.05, 0, -0.18, 1.8]
      ];
      const wardBedSpecs = [
        [0.58, 0.24, 0.42, 0.16, -0.66, -2.7],
        [0.58, 0.24, 0.42, 0.16, -0.66, -0.9],
        [0.58, 0.24, 0.42, 0.16, -0.66, 0.9],
        [0.58, 0.24, 0.42, 0.16, -0.66, 2.7]
      ];

      xrayWardsGroup = new THREE.Group();
      xrayWardFrameInst = new THREE.InstancedMesh(mergeBoxGeoms(wardFrameSpecs), xraySteelMat, 30);
      xrayWardDuctInst = new THREE.InstancedMesh(mergeBoxGeoms(wardDuctSpecs), xrayDuctMat, 30);
      xrayWardBedInst = new THREE.InstancedMesh(mergeBoxGeoms(wardBedSpecs), xrayEquipMat, 30);
      for (let i = 0; i < wardTargets.length; i++) {
        const wt = wardTargets[i];
        dummy.position.set(wt.x, 1.04, wt.z);
        dummy.scale.set(1, 1, 1);
        dummy.rotation.set(0, 0, 0);
        dummy.updateMatrix();
        xrayWardFrameInst.setMatrixAt(i, dummy.matrix);
        xrayWardDuctInst.setMatrixAt(i, dummy.matrix);
        xrayWardBedInst.setMatrixAt(i, dummy.matrix);
      }
      xrayWardFrameInst.instanceMatrix.needsUpdate = true;
      xrayWardDuctInst.instanceMatrix.needsUpdate = true;
      xrayWardBedInst.instanceMatrix.needsUpdate = true;
      xrayWardsGroup.add(xrayWardFrameInst, xrayWardDuctInst, xrayWardBedInst);
      xrayWardsGroup.visible = false;
      xrayOnlyObjects.push(xrayWardsGroup);
      siteGroup.add(xrayWardsGroup);

      // 5. Central Axis Clean Spine (Medical Staff Passage & Buffer Hub)
      spineMesh = new THREE.Group();
      const spineBody = new THREE.Mesh(
        new THREE.BoxGeometry(31, 2.05, 2.7),
        trackMat(new THREE.MeshLambertMaterial({ map: Tex.wall }), true)
      );
      spineBody.position.set(-4, 1.12, 0);
      spineBody.castShadow = true;
      spineBody.receiveShadow = true;
      const spineStripe = new THREE.Mesh(
        new THREE.BoxGeometry(31.1, 0.24, 2.78),
        trackMat(new THREE.MeshLambertMaterial({ color: 0x38bdf8 }), true)
      );
      spineStripe.position.set(-4, 2.02, 0);

      // X-Ray Interior for Central Spine (Portal Steel Frames + Clean Air & Oxygen Ducts)
      const spineFrameSpecs = [];
      for (let px = -19; px <= 11; px += 3) {
        spineFrameSpecs.push(
          [0.12, 1.9, 0.12, px, 1.12, -1.2],
          [0.12, 1.9, 0.12, px, 1.12, 1.2],
          [0.12, 0.12, 2.52, px, 2.02, 0],
          [0.12, 0.12, 2.52, px, 0.22, 0]
        );
      }
      spineFrameSpecs.push(
        [30.1, 0.12, 0.12, -4, 2.02, -1.2],
        [30.1, 0.12, 0.12, -4, 2.02, 1.2]
      );
      const xraySpineGroup = new THREE.Group();
      xraySpineGroup.add(
        new THREE.Mesh(mergeBoxGeoms(spineFrameSpecs), xraySteelMat),
        new THREE.Mesh(mergeBoxGeoms([[30.0, 0.22, 0.28, -4, 1.76, -0.45]]), xrayCleanMat),
        new THREE.Mesh(mergeBoxGeoms([[30.0, 0.14, 0.14, -4, 1.76, 0.45]]), xrayDuctMat)
      );
      xraySpineGroup.visible = false;
      xrayOnlyObjects.push(xraySpineGroup);

      spineMesh.add(spineBody, spineStripe, xraySpineGroup);
      siteGroup.add(spineMesh);

      // 6. Medical Technology & ICU Building (Height 4.3m, Steel Frame Wide Span)
      icuMesh = new THREE.Group();
      const icuBody = new THREE.Mesh(
        new THREE.BoxGeometry(10.6, 2.85, 12.6),
        trackMat(new THREE.MeshLambertMaterial({ map: Tex.wall, color: 0xe0f2fe }), true)
      );
      icuBody.position.set(17.5, 1.52, -2);
      icuBody.castShadow = true;
      icuBody.receiveShadow = true;
      const icuRoofTrim = new THREE.Mesh(
        new THREE.BoxGeometry(10.8, 0.32, 12.8),
        trackMat(new THREE.MeshPhongMaterial({ color: 0x2563eb, shininess: 65 }), true)
      );
      icuRoofTrim.position.set(17.5, 2.98, -2);
      const icuWin = new THREE.Mesh(
        new THREE.BoxGeometry(10.7, 0.62, 11.4),
        winMat
      );
      icuWin.position.set(17.5, 1.85, -2);
      const icuHvac = new THREE.Mesh(
        new THREE.BoxGeometry(4.2, 0.55, 2.4),
        trackMat(new THREE.MeshLambertMaterial({ color: 0x64748b }))
      );
      icuHvac.position.set(17.5, 3.35, -2);

      // X-Ray Interior for ICU & Medical Tech (Wide-Span Steel Roof Trusses + HEPA Ducts + ICU Bays)
      const icuFrameSpecs = [];
      [-8.0, -5.0, -2.0, 1.0, 4.0].forEach(fz => {
        icuFrameSpecs.push(
          [0.24, 2.7, 0.24, 12.45, 1.48, fz],
          [0.24, 2.7, 0.24, 22.55, 1.48, fz],
          [10.3, 0.16, 0.16, 17.5, 2.76, fz],
          [10.3, 0.14, 0.14, 17.5, 2.28, fz],
          [0.1, 0.48, 0.1, 14.5, 2.52, fz],
          [0.1, 0.48, 0.1, 16.5, 2.52, fz],
          [0.1, 0.48, 0.1, 18.5, 2.52, fz],
          [0.1, 0.48, 0.1, 20.5, 2.52, fz],
          [0.08, 0.62, 0.08, 13.5, 2.52, fz, 0, 0, 0.58],
          [0.08, 0.62, 0.08, 15.5, 2.52, fz, 0, 0, -0.58],
          [0.08, 0.62, 0.08, 17.5, 2.52, fz, 0, 0, 0.58],
          [0.08, 0.62, 0.08, 19.5, 2.52, fz, 0, 0, -0.58],
          [0.08, 0.62, 0.08, 21.5, 2.52, fz, 0, 0, 0.58]
        );
      });
      [12.45, 15.0, 17.5, 20.0, 22.55].forEach(px => {
        icuFrameSpecs.push([0.12, 0.12, 12.1, px, 2.76, -2]);
      });
      const icuDuctSpecs = [
        [0.34, 0.24, 11.2, 15.2, 2.04, -2],
        [0.34, 0.24, 11.2, 19.8, 2.04, -2],
        [5.0, 0.24, 0.34, 17.5, 2.04, -2]
      ];
      const icuBaySpecs = [
        [2.0, 0.62, 3.8, 17.5, 0.52, -2]
      ];
      [-6.2, -3.4, -0.6, 2.2].forEach(bz => {
        icuBaySpecs.push(
          [1.2, 0.36, 0.65, 14.1, 0.42, bz],
          [1.2, 0.36, 0.65, 20.9, 0.42, bz]
        );
      });
      const xrayIcuGroup = new THREE.Group();
      xrayIcuGroup.add(
        new THREE.Mesh(mergeBoxGeoms(icuFrameSpecs), xraySteelMat),
        new THREE.Mesh(mergeBoxGeoms(icuDuctSpecs), xrayDuctMat),
        new THREE.Mesh(mergeBoxGeoms(icuBaySpecs), xrayEquipMat)
      );
      xrayIcuGroup.visible = false;
      xrayOnlyObjects.push(xrayIcuGroup);

      icuMesh.add(icuBody, icuRoofTrim, icuWin, icuHvac, xrayIcuGroup);
      siteGroup.add(icuMesh);

      // 7. 2-Story Staff Accommodation Area (Light Steel Portable Board Rooms)
      staffGroup = new THREE.Group();
      const staffWallMat = trackMat(new THREE.MeshLambertMaterial({ color: 0xccfbf1 }), true);
      const staffTrimMat = trackMat(new THREE.MeshLambertMaterial({ color: 0x14b8a6 }), true);
      const staffFrameSpecs = [];
      const staffDeckSpecs = [];
      [-13, -5, 3].forEach(sx => {
        const blk = new THREE.Mesh(new THREE.BoxGeometry(6.4, 2.95, 3.2), staffWallMat);
        blk.position.set(sx, 1.56, 14.2);
        blk.castShadow = true;
        blk.receiveShadow = true;
        const trim = new THREE.Mesh(new THREE.BoxGeometry(6.5, 0.25, 3.3), staffTrimMat);
        trim.position.set(sx, 2.98, 14.2);
        const w1 = new THREE.Mesh(new THREE.BoxGeometry(5.8, 0.42, 3.26), winMat);
        w1.position.set(sx, 1.0, 14.2);
        const w2 = new THREE.Mesh(new THREE.BoxGeometry(5.8, 0.42, 3.26), winMat);
        w2.position.set(sx, 2.15, 14.2);
        staffGroup.add(blk, trim, w1, w2);

        // X-Ray 2-Story Light Steel Frame + Diagonal Cross-Cables + 2nd Floor Deck
        [-3.05, -1.0, 1.0, 3.05].forEach(dx => {
          staffFrameSpecs.push(
            [0.1, 2.84, 0.1, sx + dx, 1.56, 12.72],
            [0.1, 2.84, 0.1, sx + dx, 1.56, 15.68],
            [0.1, 0.1, 3.05, sx + dx, 1.56, 14.2],
            [0.1, 0.1, 3.05, sx + dx, 2.92, 14.2]
          );
        });
        [0.2, 1.56, 2.92].forEach(fy => {
          staffFrameSpecs.push(
            [6.2, 0.1, 0.1, sx, fy, 12.72],
            [6.2, 0.1, 0.1, sx, fy, 15.68]
          );
        });
        // Diagonal Cross-Bracing Cables on End Bays
        [-2.02, 2.02].forEach(bx => {
          [12.72, 15.68].forEach(bz => {
            staffFrameSpecs.push(
              [0.04, 3.25, 0.04, sx + bx, 1.56, bz, 0, 0, 0.62],
              [0.04, 3.25, 0.04, sx + bx, 1.56, bz, 0, 0, -0.62]
            );
          });
        });
        staffDeckSpecs.push([6.1, 0.1, 2.95, sx, 1.56, 14.2]);
      });
      const xrayStaffGroup = new THREE.Group();
      xrayStaffGroup.add(
        new THREE.Mesh(mergeBoxGeoms(staffFrameSpecs), xraySteelMat),
        new THREE.Mesh(mergeBoxGeoms(staffDeckSpecs), xrayCleanMat)
      );
      xrayStaffGroup.visible = false;
      xrayOnlyObjects.push(xrayStaffGroup);
      staffGroup.add(xrayStaffGroup);
      siteGroup.add(staffGroup);

      // 8. Supporting Utility Facilities (Liquid Oxygen Station & Sewage Treatment)
      utilitiesGroup = new THREE.Group();
      const utilMat = trackMat(new THREE.MeshLambertMaterial({ color: 0xf59e0b }));
      const tankMat = trackMat(new THREE.MeshPhongMaterial({ color: 0xe2e8f0, shininess: 75 }));
      [-11, -9.2, -7.4].forEach(ox => {
        const tank = new THREE.Mesh(new THREE.CylinderGeometry(0.65, 0.65, 3.4, 12), tankMat);
        tank.position.set(ox, 1.78, -14.2);
        tank.castShadow = true;
        utilitiesGroup.add(tank);
      });
      const sewagePool = new THREE.Mesh(new THREE.BoxGeometry(7.2, 1.1, 3.2), utilMat);
      sewagePool.position.set(0.5, 0.62, -14.2);
      sewagePool.castShadow = true;
      utilitiesGroup.add(sewagePool);
      siteGroup.add(utilitiesGroup);

      // 9. Animated Mobile Construction Cranes with Swiveling Turret & Hoist Rig
      cranesGroup = new THREE.Group();
      craneRigs.length = 0;
      const craneYel = trackMat(new THREE.MeshLambertMaterial({ color: 0xeab308 }));
      const craneDark = trackMat(new THREE.MeshLambertMaterial({ color: 0x1e293b }));
      const cableMat = trackMat(new THREE.MeshBasicMaterial({ color: 0x94a3b8 }));
      const hoistBoxMat = trackMat(new THREE.MeshLambertMaterial({ map: Tex.wall }), true);

      const boomLen = 13.5;
      const boomAng = 0.52;
      const tipY = 1.0 + Math.cos(boomAng) * boomLen;
      const tipZ = Math.sin(boomAng) * boomLen;

      [
        [-21, -11, 0.55, 0.42, 0.0],
        [4, -12, -0.45, 0.36, 1.7],
        [-19, 10, 2.35, 0.48, 3.1],
        [14, 10, -2.25, 0.38, 4.6]
      ].forEach(([cx, cz, baseRot, speed, phase]) => {
        const cr = new THREE.Group();
        const base = new THREE.Mesh(new THREE.BoxGeometry(2.4, 0.9, 1.6), craneDark);
        base.position.y = 0.55;
        cr.add(base);

        // Rotating Upper Turret (Cab + Boom + Cable + Suspended Modular Unit)
        const turret = new THREE.Group();
        turret.rotation.y = baseRot;

        const cab = new THREE.Mesh(new THREE.BoxGeometry(1.5, 1.1, 1.3), craneYel);
        cab.position.y = 1.5;
        const boom = new THREE.Mesh(new THREE.BoxGeometry(0.45, boomLen, 0.45), craneYel);
        boom.position.set(0, 1.0 + Math.cos(boomAng) * (boomLen / 2), Math.sin(boomAng) * (boomLen / 2));
        boom.rotation.x = boomAng;

        const cable = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.04, 1, 6), cableMat);
        cable.position.set(0, tipY - 2.0, tipZ);
        cable.scale.y = 4.0;

        const hoistBox = new THREE.Mesh(new THREE.BoxGeometry(2.2, 1.05, 1.15), hoistBoxMat);
        hoistBox.position.set(0, tipY - 4.5, tipZ);
        hoistBox.castShadow = true;

        turret.add(cab, boom, cable, hoistBox);
        cr.add(turret);
        cr.position.set(cx, 0, cz);
        cranesGroup.add(cr);
        craneRigs.push({ turret, cable, hoistBox, baseRot, speed, phase, tipY, tipZ });
      });
      siteGroup.add(cranesGroup);

      // 9b. Animated Flatbed Delivery Trucks Carrying Off-Site Modular Boxes
      trucksGroup = new THREE.Group();
      truckList.length = 0;
      const truckCabMat = trackMat(new THREE.MeshLambertMaterial({ color: 0x2563eb }));
      [
        { axis: 'x', fixed: 23.6, min: -46, max: 46, pos: -32, speed: 6.5, dir: 1 },
        { axis: 'x', fixed: 25.4, min: -46, max: 46, pos: 26, speed: 5.8, dir: -1 },
        { axis: 'z', fixed: 30.6, min: -34, max: 34, pos: -18, speed: 5.4, dir: 1 },
        { axis: 'z', fixed: 32.4, min: -34, max: 34, pos: 14, speed: 6.2, dir: -1 }
      ].forEach(cfg => {
        const trk = new THREE.Group();
        const chassis = new THREE.Mesh(new THREE.BoxGeometry(3.4, 0.35, 1.25), craneDark);
        chassis.position.y = 0.36;
        const cab = new THREE.Mesh(new THREE.BoxGeometry(0.95, 0.95, 1.2), truckCabMat);
        cab.position.set(1.25, 0.85, 0);
        const cargo = new THREE.Mesh(new THREE.BoxGeometry(2.15, 1.05, 1.18), hoistBoxMat);
        cargo.position.set(-0.42, 1.02, 0);
        cargo.castShadow = true;
        trk.add(chassis, cab, cargo);

        if (cfg.axis === 'x') {
          trk.position.set(cfg.pos, 0, cfg.fixed);
          trk.rotation.y = cfg.dir > 0 ? 0 : Math.PI;
        } else {
          trk.position.set(cfg.fixed, 0, cfg.pos);
          trk.rotation.y = cfg.dir > 0 ? -Math.PI / 2 : Math.PI / 2;
        }
        trucksGroup.add(trk);
        truckList.push({ mesh: trk, ...cfg });
      });
      siteGroup.add(trucksGroup);

      // 10. Timeline-Only Layers: Articulated Excavators (Day 1-2) & Pipeline Trenches (Day 2-3)
      tlExcavators = new THREE.Group();
      excavatorRigs.length = 0;
      [[-14, -4], [-6, 2], [2, -5], [8, 4], [-10, 6]].forEach(([ex, ez], idx) => {
        const exc = new THREE.Group();
        const track = new THREE.Mesh(new THREE.BoxGeometry(2.0, 0.45, 1.4), craneDark);
        track.position.y = 0.34;
        exc.add(track);

        const upper = new THREE.Group();
        const body = new THREE.Mesh(new THREE.BoxGeometry(1.5, 0.9, 1.1), craneYel);
        body.position.y = 0.95;

        const armPivot = new THREE.Group();
        armPivot.position.set(0.6, 1.05, 0);
        const boomArm = new THREE.Mesh(new THREE.BoxGeometry(0.28, 2.2, 0.28), craneYel);
        boomArm.position.set(0.55, 0.65, 0);
        boomArm.rotation.z = -0.68;
        const stickArm = new THREE.Mesh(new THREE.BoxGeometry(0.22, 1.45, 0.22), craneDark);
        stickArm.position.set(1.45, 0.55, 0);
        stickArm.rotation.z = 0.42;
        armPivot.add(boomArm, stickArm);

        upper.add(body, armPivot);
        upper.rotation.y = idx * 1.1;
        exc.add(upper);
        exc.position.set(ex, 0, ez);
        tlExcavators.add(exc);
        excavatorRigs.push({ upper, armPivot, baseRot: idx * 1.1, phase: idx * 1.3 });
      });
      tlExcavators.visible = false;
      siteGroup.add(tlExcavators);

      tlTrenches = new THREE.Group();
      const trenchMat = trackMat(new THREE.MeshLambertMaterial({ color: 0x451a03 }));
      const utilPipeMat = trackMat(new THREE.MeshLambertMaterial({ color: 0x38bdf8 }));
      [-5.3, 0, 5.3].forEach(tz => {
        const tr = new THREE.Mesh(new THREE.BoxGeometry(31, 0.08, 0.85), trenchMat);
        tr.position.set(-4, 0.07, tz);
        const pp = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.14, 30, 8), utilPipeMat);
        pp.rotation.z = Math.PI / 2;
        pp.position.set(-4, 0.18, tz);
        tlTrenches.add(tr, pp);
      });
      tlTrenches.visible = false;
      siteGroup.add(tlTrenches);

      // 11. Slide 4 Overlay: Three Zones & Two Channels + Animated Flow Dots
      zoningOverlay = new THREE.Group();
      flowDots.length = 0;

      const addZoneStrip = (w, d, x, z, color) => {
        const m = new THREE.Mesh(
          new THREE.PlaneGeometry(w, d),
          new THREE.MeshBasicMaterial({ color, transparent: true, opacity: 0.36, side: THREE.DoubleSide })
        );
        m.rotation.x = -Math.PI / 2;
        m.position.set(x, 0.16, z);
        zoningOverlay.add(m);
      };
      // Clean Zone (Central Spine), Semi-Contaminated (Buffer), Contaminated (Outer Patient Path)
      addZoneStrip(32, 3.2, -4, 0, 0x22c55e);
      addZoneStrip(32, 1.8, -4, -2.5, 0xf59e0b);
      addZoneStrip(32, 1.8, -4, 2.5, 0xf59e0b);
      addZoneStrip(32, 2.0, -4, -9.8, 0xef4444);
      addZoneStrip(32, 2.0, -4, 9.8, 0xef4444);

      const dotGeo = new THREE.SphereGeometry(0.32, 8, 8);
      const cleanDotMat = new THREE.MeshBasicMaterial({ color: 0x4ade80 });
      const patDotMat = new THREE.MeshBasicMaterial({ color: 0xf87171 });
      for (let i = 0; i < 6; i++) {
        const x0 = -18 + i * 4.8;
        const dClean = new THREE.Mesh(dotGeo, cleanDotMat);
        dClean.position.set(x0, 2.55, 0);
        zoningOverlay.add(dClean);
        flowDots.push({ mesh: dClean, speed: 4.2 });

        const dPatN = new THREE.Mesh(dotGeo, patDotMat);
        dPatN.position.set(x0, 0.65, -9.8);
        zoningOverlay.add(dPatN);
        flowDots.push({ mesh: dPatN, speed: -3.2 });

        const dPatS = new THREE.Mesh(dotGeo, patDotMat);
        dPatS.position.set(x0, 0.65, 9.8);
        zoningOverlay.add(dPatS);
        flowDots.push({ mesh: dPatS, speed: -3.2 });
      }
      zoningOverlay.visible = false;
      siteGroup.add(zoningOverlay);

      // 12. Slide 8 Overlay: Orbiting UAV Drones + Cloud Scan Cones
      uavOverlay = new THREE.Group();
      uavList.length = 0;
      const droneBodyMat = new THREE.MeshLambertMaterial({ color: 0xf59e0b });
      const scanConeMat = new THREE.MeshBasicMaterial({
        color: 0x38bdf8,
        transparent: true,
        opacity: 0.22,
        side: THREE.DoubleSide,
        depthWrite: false
      });

      [
        { r: 16, h: 10.5, s: 0.45, off: 0 },
        { r: 22, h: 12.2, s: -0.35, off: 2.1 },
        { r: 12, h: 9.0, s: 0.55, off: 4.2 }
      ].forEach(cfg => {
        const g = new THREE.Group();
        const core = new THREE.Mesh(new THREE.BoxGeometry(1.1, 0.28, 1.1), droneBodyMat);
        const arm1 = new THREE.Mesh(new THREE.BoxGeometry(2.4, 0.1, 0.14), craneDark);
        const arm2 = new THREE.Mesh(new THREE.BoxGeometry(0.14, 0.1, 2.4), craneDark);
        const cone = new THREE.Mesh(new THREE.ConeGeometry(3.8, cfg.h - 1.2, 16, 1, true), scanConeMat);
        cone.position.y = -(cfg.h - 1.2) / 2;
        g.add(core, arm1, arm2, cone);
        uavOverlay.add(g);
        uavList.push({ group: g, r: cfg.r, h: cfg.h, s: cfg.s, off: cfg.off });
      });
      uavOverlay.visible = false;
      siteGroup.add(uavOverlay);

      scene.add(siteGroup);
    }

    // -------------------------------------------------------------------------
    // GROUP 2: NURSING WARD MODULE CUTAWAY (Slide 5 — 6 Separable Parts)
    // -------------------------------------------------------------------------
    function buildModuleGroup() {
      moduleGroup = new THREE.Group();
      moduleParts = [];
      const addP = (mesh, base, dir, meta) => {
        mesh.position.set(...base);
        moduleGroup.add(mesh);
        moduleParts.push({ mesh, base, dir, ...meta });
      };

      const makeWallMat = () => trackMat(new THREE.MeshLambertMaterial({ map: Tex.wall }), true);
      const steelMat = trackMat(new THREE.MeshPhongMaterial({ color: 0x1d6fe8, shininess: 70 }));
      const floorMat = trackMat(new THREE.MeshLambertMaterial({ map: Tex.concrete, color: 0xe2e8f0 }), true);

      // 6. Floor Frame + Embedded Pipes
      const floorGrp = new THREE.Group();
      const floor = new THREE.Mesh(new THREE.BoxGeometry(8.4, 0.24, 6.0), floorMat);
      floor.receiveShadow = true;
      floorGrp.add(floor);
      const pipeMat = trackMat(new THREE.MeshLambertMaterial({ color: 0x38bdf8 }));
      [-1.8, 1.8].forEach(pz => {
        const pipe = new THREE.Mesh(new THREE.CylinderGeometry(0.06, 0.06, 7.6, 8), pipeMat);
        pipe.rotation.z = Math.PI / 2;
        pipe.position.set(0, -0.14, pz);
        floorGrp.add(pipe);
      });
      addP(floorGrp, [0, 0.12, 0], [0, -1.2, 0], {
        id: 'mod-6', num: 6, side: 'right', color: '#94a3b8',
        anchorLocal: [4.2, 0, 0],
        title: 'โครงพื้นเหล็ก + งานท่อย่อยฝังสำเร็จรูป',
        spec: 'Floor Frame ฝังท่อประปา-ไฟฟ้าจากโรงงาน ลดงานหน้าไซต์'
      });

      // 2. Cold-formed Steel Columns & Beams (InstancedMesh)
      const colInst = new THREE.InstancedMesh(new THREE.BoxGeometry(0.18, 2.9, 0.18), steelMat, 8);
      const dummy = new THREE.Object3D();
      [[-4.1, -2.9], [4.1, -2.9], [-4.1, 2.9], [4.1, 2.9], [-1.3, -2.9], [1.3, -2.9], [-1.3, 2.9], [1.3, 2.9]].forEach(([x, z], i) => {
        dummy.position.set(x, 1.55, z); dummy.updateMatrix();
        colInst.setMatrixAt(i, dummy.matrix);
      });
      addP(colInst, [0, 0, 0], [0, 0.85, 0], {
        id: 'mod-2', num: 2, side: 'right', color: '#1d6fe8',
        anchorLocal: [4.1, 2.6, 2.9],
        title: 'โครงเสา-คานเหล็กขึ้นรูปเย็น',
        spec: 'เชื่อมโครงหลัก 6 ด้าน ระยะ 500–1200 มม. ซ้อนได้สูงสุด 3 ชั้น'
      });

      // 4. Center Green Buffer Room & Negative Pressure System
      const center = new THREE.Group();
      const buf = new THREE.Mesh(new THREE.BoxGeometry(2.5, 0.1, 2.8), trackMat(new THREE.MeshLambertMaterial({ color: 0x22c55e })));
      buf.position.set(0, 0.28, -1.5);
      center.add(buf);
      const pMat = trackMat(new THREE.MeshLambertMaterial({ color: 0xdcfce7 }));
      [-1.3, 1.3].forEach(px => {
        const p = new THREE.Mesh(new THREE.BoxGeometry(0.1, 2.5, 5.8), pMat);
        p.position.set(px, 1.54, 0); center.add(p);
      });
      const mid = new THREE.Mesh(new THREE.BoxGeometry(2.6, 2.5, 0.1), pMat);
      mid.position.set(0, 1.54, 0); center.add(mid);
      addP(center, [0, 0, 0], [0, 1.65, -0.4], {
        id: 'mod-4', num: 4, side: 'left', color: '#22c55e',
        anchorLocal: [-1.3, 1.8, -1.5],
        title: 'ห้อง Buffer Room & ระบบความดันลบ',
        spec: 'ห้องปรับความดันพร้อมกระจกสังเกตการณ์และช่องส่งเวชภัณฑ์'
      });

      // 5. Isolation Ward (2 Beds/Side) + Washroom
      const bedGrp = new THREE.Group();
      const bedInst = new THREE.InstancedMesh(new THREE.BoxGeometry(1.75, 0.45, 0.9), trackMat(new THREE.MeshLambertMaterial({ color: 0x38bdf8 })), 4);
      [[-2.7, -1.4], [-2.7, 1.2], [2.7, -1.4], [2.7, 1.2]].forEach(([bx, bz], i) => {
        dummy.position.set(bx, 0.48, bz); dummy.updateMatrix();
        bedInst.setMatrixAt(i, dummy.matrix);
      });
      bedGrp.add(bedInst);
      // X-Ray Interior Headwall Medical Oxygen & Vacuum Pipelines
      const modMedPipes = new THREE.Mesh(
        mergeBoxGeoms([
          [0.07, 0.07, 5.2, -3.9, 1.25, 0],
          [0.07, 0.07, 5.2, 3.9, 1.25, 0],
          [0.07, 0.95, 0.07, -3.9, 0.78, -1.4],
          [0.07, 0.95, 0.07, -3.9, 0.78, 1.2],
          [0.07, 0.95, 0.07, 3.9, 0.78, -1.4],
          [0.07, 0.95, 0.07, 3.9, 0.78, 1.2]
        ]),
        new THREE.MeshLambertMaterial({ color: 0x10b981 })
      );
      modMedPipes.visible = false;
      xrayOnlyObjects.push(modMedPipes);
      bedGrp.add(modMedPipes);
      addP(bedGrp, [0, 0, 0], [0, 0.35, 1.2], {
        id: 'mod-5', num: 5, side: 'left', color: '#38bdf8',
        anchorLocal: [-2.7, 0.7, 1.2],
        title: 'หอผู้ป่วยแยกกัก (2 เตียง) + ห้องน้ำ',
        spec: 'โมดูลมาตรฐาน 3×6×2.9 ม. และ 2×6×2.9 ม. แยกทางเข้าผู้ป่วย'
      });

      // 3. Outer Sandwich Composite Walls (Left, Right, Back)
      const wallGrp = new THREE.Group();
      const wMat = makeWallMat();
      const wL = new THREE.Mesh(new THREE.BoxGeometry(0.14, 2.8, 5.9), wMat); wL.position.set(-4.15, 1.64, 0); wL.castShadow = true;
      const wR = new THREE.Mesh(new THREE.BoxGeometry(0.14, 2.8, 5.9), wMat); wR.position.set(4.15, 1.64, 0); wR.castShadow = true;
      const wB = new THREE.Mesh(new THREE.BoxGeometry(8.3, 2.8, 0.14), wMat); wB.position.set(0, 1.64, -2.95); wB.castShadow = true;
      // X-Ray Internal Cold-Formed Steel Wall Studs (500-1200mm Spacing)
      const wallStudSpecs = [
        [0.06, 0.06, 5.8, -4.15, 1.64, 0],
        [0.06, 0.06, 5.8, 4.15, 1.64, 0],
        [8.2, 0.06, 0.06, 0, 1.64, -2.95]
      ];
      for (let sz = -2.4; sz <= 2.45; sz += 0.96) {
        wallStudSpecs.push([0.06, 2.74, 0.06, -4.15, 1.64, sz], [0.06, 2.74, 0.06, 4.15, 1.64, sz]);
      }
      for (let sx = -3.4; sx <= 3.45; sx += 0.96) {
        wallStudSpecs.push([0.06, 2.74, 0.06, sx, 1.64, -2.95]);
      }
      const wallStuds = new THREE.Mesh(mergeBoxGeoms(wallStudSpecs), new THREE.MeshLambertMaterial({ color: 0x1d4ed8 }));
      wallStuds.visible = false;
      xrayOnlyObjects.push(wallStuds);
      wallGrp.add(wL, wR, wB, wallStuds);
      addP(wallGrp, [0, 0, 0], [0, 0.25, -2.2], {
        id: 'mod-3', num: 3, side: 'right', color: '#e2e8f0',
        anchorLocal: [4.15, 1.64, -2.2],
        title: 'ผนังแซนด์วิชเหล็กเคลือบสี + ฉนวนใยแก้ว',
        spec: 'Color Steel Composite Panel ถอด-ต่อขยายพื้นที่ได้อิสระ'
      });

      // 1. Waterproof Insulated Roof Panel + X-Ray Steel Purlins & Negative-Pressure Duct
      const roofGrp = new THREE.Group();
      const roof = new THREE.Mesh(new THREE.BoxGeometry(8.5, 0.24, 6.1), makeWallMat());
      roof.castShadow = true;
      const roofTrussSpecs = [
        [8.2, 0.1, 0.1, 0, -0.02, -2.85],
        [8.2, 0.1, 0.1, 0, -0.02, 2.85],
        [0.1, 0.1, 5.8, -4.05, -0.02, 0],
        [0.1, 0.1, 5.8, 4.05, -0.02, 0]
      ];
      for (let rx = -3.0; rx <= 3.05; rx += 1.2) {
        roofTrussSpecs.push([0.07, 0.09, 5.7, rx, -0.04, 0]);
      }
      const roofTruss = new THREE.Mesh(mergeBoxGeoms(roofTrussSpecs), new THREE.MeshLambertMaterial({ color: 0x1d4ed8 }));
      const roofDuct = new THREE.Mesh(
        mergeBoxGeoms([
          [6.8, 0.18, 0.24, 0, -0.22, -0.4],
          [0.24, 0.18, 3.6, 0, -0.22, 0.4],
          [0.75, 0.26, 0.75, 0, -0.22, -1.35]
        ]),
        new THREE.MeshLambertMaterial({ color: 0x06b6d4 })
      );
      roofTruss.visible = false;
      roofDuct.visible = false;
      xrayOnlyObjects.push(roofTruss, roofDuct);
      roofGrp.add(roof, roofTruss, roofDuct);
      addP(roofGrp, [0, 3.12, 0], [0, 3.0, 0], {
        id: 'mod-1', num: 1, side: 'left', color: '#38bdf8',
        anchorLocal: [-4.2, 0, 0],
        title: 'หลังคากันซึม + ฉนวนความร้อน',
        spec: 'Roof Panel ซ่อนท่อระบายน้ำ 4 มุม กันความร้อนและน้ำฝน'
      });

      moduleGroup.visible = false;
      scene.add(moduleGroup);
    }

    // -------------------------------------------------------------------------
    // GROUP 3: FOUNDATION CUTAWAY (Slide 6 — 7 Separable Vertical Layers)
    // -------------------------------------------------------------------------
    function buildFoundationGroup() {
      foundationGroup = new THREE.Group();
      fndParts = [];
      const addL = (mesh, baseY, offset, meta) => {
        mesh.position.y = baseY;
        foundationGroup.add(mesh);
        fndParts.push({ mesh, baseY, offset, ...meta });
      };

      // 7. Compacted Soil / Sand-Gravel Cushion (>= 60 kPa)
      const soil = new THREE.Mesh(new THREE.BoxGeometry(10, 1.1, 7), trackMat(new THREE.MeshLambertMaterial({ map: Tex.soil })));
      soil.receiveShadow = true;
      addL(soil, 0.55, -1.65, {
        id: 'fnd-7', num: 7, side: 'right', color: '#b45309',
        anchorLocal: [5.0, 0, 0],
        title: 'ชั้นดินเดิม / ทราย-หินคลุกบดอัด',
        spec: 'ตรวจกำลังรับน้ำหนักดิน ≥60 kPa ก่อนเทพื้นคอนกรีต'
      });

      // 6. 200mm C30 Hardened Concrete Layer + X-Ray Single-Layer Ø12@200 Rebar Mesh
      const c30 = new THREE.Mesh(new THREE.BoxGeometry(10, 0.48, 7), trackMat(new THREE.MeshLambertMaterial({ map: Tex.concrete }), true));
      c30.castShadow = true; c30.receiveShadow = true;
      const c30RebarSpecs = [];
      for (let rz = -3.1; rz <= 3.15; rz += 0.78) c30RebarSpecs.push([9.6, 0.04, 0.04, 0, 0.04, rz]);
      for (let rx = -4.5; rx <= 4.55; rx += 0.9) c30RebarSpecs.push([0.04, 0.04, 6.6, rx, 0.08, 0]);
      const fndC30Rebar = new THREE.Mesh(mergeBoxGeoms(c30RebarSpecs), new THREE.MeshLambertMaterial({ color: 0xf59e0b }));
      fndC30Rebar.visible = false;
      xrayOnlyObjects.push(fndC30Rebar);
      c30.add(fndC30Rebar);
      addL(c30, 1.35, -0.7, {
        id: 'fnd-6', num: 6, side: 'left', color: '#cbd5e1',
        anchorLocal: [-5.0, 0, 0],
        title: 'พื้นคอนกรีตเสริมความแข็งแรง C30 (หนา 200 มม.)',
        spec: 'เทคลุมทั่วไซต์พร้อมเหล็กตะแกรง Ø12@200'
      });

      // 5. HDPE Impermeable Geomembrane (2 Cloth, 1 Film)
      const hdpe = new THREE.Mesh(new THREE.BoxGeometry(10.2, 0.14, 7.2), trackMat(new THREE.MeshLambertMaterial({ map: Tex.hdpe })));
      addL(hdpe, 1.68, 0.25, {
        id: 'fnd-5', num: 5, side: 'right', color: '#2dd4bf',
        anchorLocal: [5.1, 0, 0],
        title: 'แผ่นเมมเบรนกันซึม HDPE (2 ผ้า 1 ฟิล์ม)',
        spec: 'มาตรฐานหลุมฝังกลบ แยกอาคารจากดินและน้ำใต้ดิน 100%'
      });

      // 4. Double Bi-directional Rebar Ø12@200 (Separate Layer!)
      const rebarInst = new THREE.InstancedMesh(new THREE.BoxGeometry(1, 0.05, 0.05), trackMat(new THREE.MeshLambertMaterial({ color: 0xd97706 })), 32);
      const dummy = new THREE.Object3D();
      let rIdx = 0;
      [-0.14, 0.14].forEach(ly => {
        for (let i = 0; i < 9; i++) {
          dummy.position.set(-2.5, ly, -3 + i * 0.75); dummy.scale.set(4.5, 1, 1); dummy.rotation.set(0, 0, 0); dummy.updateMatrix();
          rebarInst.setMatrixAt(rIdx++, dummy.matrix);
        }
        for (let j = 0; j < 7; j++) {
          dummy.position.set(-4.6 + j * 0.7, ly + 0.04, 0); dummy.scale.set(6.4, 1, 1); dummy.rotation.set(0, Math.PI / 2, 0); dummy.updateMatrix();
          rebarInst.setMatrixAt(rIdx++, dummy.matrix);
        }
      });
      addL(rebarInst, 2.08, 1.25, {
        id: 'fnd-4', num: 4, side: 'left', color: '#f59e0b',
        anchorLocal: [-4.8, 0, 0],
        title: 'ตะแกรงเหล็กเสริม Ø12@200 (2 ชั้น สองทิศทาง)',
        spec: 'Double Bi-directional Rebar เสริมกำลังฐานรากแพ'
      });

      // 3. 300mm C40 Laminated Flat Raft Foundation
      const c40 = new THREE.Mesh(
        new THREE.BoxGeometry(4.8, 0.62, 6.8),
        trackMat(new THREE.MeshLambertMaterial({ color: 0x60a5fa, transparent: true, opacity: 0.68 }))
      );
      c40.position.x = -2.5;
      addL(c40, 2.12, 2.35, {
        id: 'fnd-3', num: 3, side: 'left', color: '#60a5fa',
        anchorLocal: [-2.4, 0, 0],
        title: 'ฐานรากแพคอนกรีตเสริมเหล็ก C40 (หนา 300 มม.)',
        spec: 'Laminated Flat Raft โซนเทคนิคการแพทย์ รับแรงเสาสูง'
      });

      // 2. H500x200x10x16 Steel Beams & Bar Support
      const hInst = new THREE.InstancedMesh(new THREE.BoxGeometry(0.36, 0.62, 6.4), trackMat(new THREE.MeshPhongMaterial({ color: 0x1d6fe8, shininess: 70 })), 3);
      [0.8, 2.8, 4.4].forEach((hx, i) => {
        dummy.position.set(hx, 0, 0); dummy.scale.set(1, 1, 1); dummy.rotation.set(0, 0, 0); dummy.updateMatrix();
        hInst.setMatrixAt(i, dummy.matrix);
      });
      hInst.castShadow = true;
      addL(hInst, 2.12, 3.35, {
        id: 'fnd-2', num: 2, side: 'right', color: '#38bdf8',
        anchorLocal: [4.5, 0, 0],
        title: 'คานรองรับ H500×200×10×16 & Bar Support',
        spec: 'คานเหล็กรูปพรรณและค้ำยัน วางบนพื้นแข็งโซนหอผู้ป่วย'
      });

      // 1. Modular Ward Floor Resting on H-Beams
      const wardBase = new THREE.Mesh(new THREE.BoxGeometry(4.6, 0.52, 6.6), trackMat(new THREE.MeshLambertMaterial({ map: Tex.wall }), true));
      wardBase.position.x = 2.6; wardBase.castShadow = true;
      addL(wardBase, 2.75, 4.55, {
        id: 'fnd-1', num: 1, side: 'right', color: '#f0f9ff',
        anchorLocal: [2.3, 0, 0],
        title: 'พื้นหอผู้ป่วยโมดูลาร์ (Ward Floor)',
        spec: 'โครงพื้นหอผู้ป่วยน้ำหนักเบา ถ่ายแรงลงคานรองรับ'
      });

      foundationGroup.visible = false;
      scene.add(foundationGroup);
    }

    // =========================================================================
    // 5. LIGHTING, VIEW MODES, UI TOGGLES & DYNAMIC LAYER CALLOUTS
    // =========================================================================
    window.toggle3DUI = function() {
      uiVisible = !uiVisible;
      const wrap = document.getElementById('viewport-wrap');
      wrap.classList.toggle('ui-hidden', !uiVisible);
      document.getElementById('icon-ui-hide').classList.toggle('hidden', !uiVisible);
      document.getElementById('icon-ui-show').classList.toggle('hidden', uiVisible);
      document.getElementById('text-toggle-ui').textContent = uiVisible ? 'ซ่อน UI' : 'แสดง UI';
      const btn = document.getElementById('btn-toggle-ui');
      btn.style.opacity = uiVisible ? '1' : '0.72';
      if (!uiVisible && settingsOpen) toggleSettingsPanel(false);
    };

    window.toggleSettingsPanel = function(forceState) {
      settingsOpen = typeof forceState === 'boolean' ? forceState : !settingsOpen;
      const pop = document.getElementById('settings-popover');
      const btn = document.getElementById('btn-settings-toggle');
      pop.classList.toggle('hidden', !settingsOpen);
      btn.classList.toggle('border-sky-400/70', settingsOpen);
    };

    window.toggleLegend = function() {
      legendOpen = !legendOpen;
      document.getElementById('hud-legend').classList.toggle('hidden', !legendOpen);
      document.getElementById('legend-chevron').style.transform = legendOpen ? 'rotate(0deg)' : 'rotate(180deg)';
    };

    window.setLightingMode = function(mode) {
      currentLight = mode;
      document.querySelectorAll('.light-btn').forEach(btn => {
        const a = btn.dataset.light === mode;
        btn.className = a
          ? 'light-btn py-1 rounded-lg text-[11px] font-semibold bg-sky-400 text-slate-950 shadow-sm transition cursor-pointer'
          : 'light-btn py-1 rounded-lg text-[11px] font-medium text-slate-400 hover:text-slate-100 transition cursor-pointer';
      });
      if (mode === 'day') {
        scene.background.setHex(0x93c5fd); scene.fog.color.setHex(0xbae6fd);
        hemiLight.intensity = 1.05; sunLight.color.setHex(0xfffbeb); sunLight.intensity = 1.15;
        sunLight.position.set(38, 52, 32);
        windowMats.forEach(m => m.emissive.setHex(0x000000));
      } else if (mode === 'sunset') {
        scene.background.setHex(0xfb923c); scene.fog.color.setHex(0xfdba74);
        hemiLight.intensity = 0.72; sunLight.color.setHex(0xfdba74); sunLight.intensity = 1.45;
        sunLight.position.set(52, 16, 24);
        windowMats.forEach(m => m.emissive.setHex(0x78350f));
      } else {
        scene.background.setHex(0x071529); scene.fog.color.setHex(0x071529);
        hemiLight.intensity = 0.42; sunLight.color.setHex(0x38bdf8); sunLight.intensity = 0.55;
        sunLight.position.set(-28, 38, -22);
        windowMats.forEach(m => m.emissive.setHex(0xfef08a));
      }
    };

    window.setViewMode = function(mode) {
      currentView = mode;
      document.querySelectorAll('.view-btn').forEach(btn => {
        const a = btn.dataset.view === mode;
        btn.className = a
          ? 'view-btn py-1 rounded-lg text-[11px] font-semibold bg-sky-400 text-slate-950 shadow-sm transition cursor-pointer'
          : 'view-btn py-1 rounded-lg text-[11px] font-medium text-slate-400 hover:text-slate-100 transition cursor-pointer';
      });
      trackedMats.forEach(m => {
        if (mode === 'pbr') {
          if (m.userData.origColor) m.color.copy(m.userData.origColor);
          m.opacity = m.userData.origOpacity;
          m.transparent = m.userData.origTransparent;
          m.depthWrite = m.userData.origDepthWrite;
          m.wireframe = false;
        } else if (mode === 'xray') {
          if (m.userData.origColor) m.color.copy(m.userData.origColor);
          m.wireframe = false;
          if (m.userData.isOuter) {
            m.transparent = true;
            m.opacity = 0.16;
            m.depthWrite = false;
          } else {
            m.opacity = m.userData.origOpacity;
            m.transparent = m.userData.origTransparent;
            m.depthWrite = m.userData.origDepthWrite;
          }
        } else {
          m.color.setHex(0x38bdf8);
          m.wireframe = true;
          m.transparent = true;
          m.opacity = 0.7;
          m.depthWrite = m.userData.origDepthWrite;
        }
        m.needsUpdate = true;
      });
      xrayOnlyObjects.forEach(obj => {
        obj.visible = (mode === 'xray');
      });
    };

    window.updateModuleExplode = function(v, fromUser = true) {
      if (fromUser && autoExplodeTimer) { clearTimeout(autoExplodeTimer); autoExplodeTimer = null; }
      modExplodeTarget = Number(v);
      modExplode = modExplodeTarget;
      applyModuleExplode(modExplode);
      syncExplodeUI('mod', modExplode);
    };

    window.toggleModuleExplode = function() {
      if (autoExplodeTimer) { clearTimeout(autoExplodeTimer); autoExplodeTimer = null; }
      modExplodeTarget = modExplodeTarget > 50 ? 0 : 100;
      syncExplodeUI('mod', modExplodeTarget);
    };

    function applyModuleExplode(v) {
      const t = v / 100;
      moduleParts.forEach(p => {
        p.mesh.position.set(p.base[0] + p.dir[0] * t, p.base[1] + p.dir[1] * t, p.base[2] + p.dir[2] * t);
      });
    }

    window.updateFndExplode = function(v, fromUser = true) {
      if (fromUser && autoExplodeTimer) { clearTimeout(autoExplodeTimer); autoExplodeTimer = null; }
      fndExplodeTarget = Number(v);
      fndExplode = fndExplodeTarget;
      applyFndExplode(fndExplode);
      syncExplodeUI('fnd', fndExplode);
    };

    window.toggleFndExplode = function() {
      if (autoExplodeTimer) { clearTimeout(autoExplodeTimer); autoExplodeTimer = null; }
      fndExplodeTarget = fndExplodeTarget > 50 ? 0 : 100;
      syncExplodeUI('fnd', fndExplodeTarget);
    };

    function applyFndExplode(v) {
      const t = v / 100;
      fndParts.forEach(p => { p.mesh.position.y = p.baseY + p.offset * t; });
    }

    function syncExplodeUI(kind, val) {
      const rounded = Math.round(val);
      const valEl = document.getElementById(kind === 'mod' ? 'val-mod-ex' : 'val-fnd-ex');
      const slEl = document.getElementById(kind === 'mod' ? 'slider-mod-ex' : 'slider-fnd-ex');
      const btnEl = document.getElementById(kind === 'mod' ? 'btn-mod-toggle' : 'btn-fnd-toggle');
      const hintEl = document.getElementById('explode-hint-badge');
      if (valEl) valEl.textContent = `${rounded}%`;
      if (slEl) slEl.value = rounded;
      if (btnEl) btnEl.textContent = rounded > 50 ? 'รวมกลับ' : 'แยกทุกชั้น';
      if (hintEl) hintEl.style.display = rounded <= 8 ? 'block' : 'none';
    }

    function setPartHighlight(part, active) {
      if (!part || !part.mesh) return;
      part.mesh.traverse(obj => {
        if (obj.material && obj.material.emissive) {
          obj.material.emissive.setHex(active ? 0x0284c7 : 0x000000);
          obj.material.emissiveIntensity = active ? 0.55 : 0;
        }
      });
    }

    function buildDynamicLayerCards(parts) {
      const container = document.getElementById('layer-labels-layer');
      container.innerHTML = '';
      parts.forEach(part => {
        const card = document.createElement('div');
        card.className = 'layer-callout';
        card.id = `lcard-${part.id}`;
        card.style.opacity = '0';
        card.style.pointerEvents = 'none';
        card.innerHTML = `
          <div class="flex items-start gap-2">
            <span class="w-4 h-4 rounded text-[9px] font-mono font-bold flex items-center justify-center shrink-0 mt-0.5 text-slate-950" style="background:${part.color}">${part.num}</span>
            <div class="min-w-0">
              <div class="text-[11px] font-semibold text-white leading-tight">${part.title}</div>
              <div class="text-[10px] text-slate-300/90 leading-snug mt-0.5">${part.spec}</div>
            </div>
          </div>
        `;
        card.addEventListener('mouseenter', () => {
          hoveredPart = part;
          setPartHighlight(part, true);
        });
        card.addEventListener('mouseleave', () => {
          if (hoveredPart === part) hoveredPart = null;
          setPartHighlight(part, false);
        });
        container.appendChild(card);
      });
    }

    const layerAnchorVec = new THREE.Vector3();

    function updateDynamicLayerCallouts(parts, explodePct) {
      const svg = document.getElementById('leader-svg');
      const wrap = document.getElementById('viewport-wrap');
      if (!svg || !wrap) return;

      const show = uiVisible && layerLabelsEnabled && explodePct > 8;
      if (!show) {
        if (svg.innerHTML !== '') svg.innerHTML = '';
        parts.forEach(p => {
          const el = document.getElementById(`lcard-${p.id}`);
          if (el) {
            el.style.opacity = '0';
            el.style.pointerEvents = 'none';
          }
        });
        return;
      }

      const w = wrap.clientWidth;
      const h = wrap.clientHeight;
      const alpha = Math.min(1, (explodePct - 8) / 22);
      const cardW = Math.min(214, Math.floor(w * 0.34));
      const minGap = 62;
      const topPad = 62;
      const botPad = 96;

      const leftItems = [];
      const rightItems = [];

      parts.forEach(part => {
        const el = document.getElementById(`lcard-${part.id}`);
        if (!el) return;
        const loc = part.anchorLocal || [0, 0, 0];
        layerAnchorVec.set(loc[0], loc[1], loc[2]).add(part.mesh.position).project(camera);
        if (layerAnchorVec.z > 1) {
          el.style.opacity = '0';
          el.style.pointerEvents = 'none';
          return;
        }
        const ax = (layerAnchorVec.x * 0.5 + 0.5) * w;
        const ay = (-layerAnchorVec.y * 0.5 + 0.5) * h;
        const item = { part, el, ax, ay, y: ay };
        if (part.side === 'left') leftItems.push(item);
        else rightItems.push(item);
      });

      const resolveSide = (items) => {
        items.sort((a, b) => a.ay - b.ay);
        for (let i = 0; i < items.length; i++) {
          const prevY = i === 0 ? topPad : items[i - 1].y + minGap;
          items[i].y = Math.max(items[i].y, prevY);
        }
        for (let i = items.length - 1; i >= 0; i--) {
          const maxY = i === items.length - 1 ? h - botPad : items[i + 1].y - minGap;
          if (items[i].y > maxY) items[i].y = Math.max(topPad, maxY);
        }
      };

      resolveSide(leftItems);
      resolveSide(rightItems);

      const svgParts = [];
      const placeItems = (items, isLeft) => {
        items.forEach(it => {
          const x = isLeft ? 14 : Math.max(14, w - cardW - 14);
          const cardH = it.el.offsetHeight || 52;
          const cy = it.y + cardH * 0.5;
          it.el.style.left = `${x}px`;
          it.el.style.top = `${it.y}px`;
          it.el.style.opacity = String(alpha);
          it.el.style.pointerEvents = alpha > 0.35 ? 'auto' : 'none';

          const edgeX = isLeft ? x + cardW : x;
          const elbowX = isLeft ? edgeX + 18 : edgeX - 18;
          const isHov = hoveredPart === it.part;
          const stroke = isHov ? '#38bdf8' : it.part.color;
          const sw = isHov ? 2 : 1.25;
          const op = (isHov ? 0.95 : 0.68) * alpha;

          svgParts.push(
            `<polyline points="${edgeX.toFixed(1)},${cy.toFixed(1)} ${elbowX.toFixed(1)},${cy.toFixed(1)} ${it.ax.toFixed(1)},${it.ay.toFixed(1)}" fill="none" stroke="${stroke}" stroke-width="${sw}" stroke-opacity="${op.toFixed(2)}" />`,
            `<circle cx="${it.ax.toFixed(1)}" cy="${it.ay.toFixed(1)}" r="${isHov ? 4.2 : 3.2}" fill="${stroke}" fill-opacity="${op.toFixed(2)}" />`
          );
        });
      };

      placeItems(leftItems, true);
      placeItems(rightItems, false);
      svg.innerHTML = svgParts.join('');
    }

    window.setTimelineDay = function(day, immediate = false) {
      tl.day = Math.max(1, Math.min(12, Number(day)));
      if (immediate) {
        tl.visualDay = tl.day;
        applyTimelineDay(tl.visualDay, true);
      }
      updateTimelineHUD(tl.day);
    };

    function updateTimelineHUD(dayVal) {
      const rounded = Math.max(1, Math.min(12, Math.round(dayVal)));
      const el = document.getElementById('val-tl-day');
      if (el) el.textContent = `Day ${rounded} / 12`;
      const sl = document.getElementById('slider-tl');
      if (sl) sl.value = dayVal.toFixed(1);
      const st = document.getElementById('val-tl-status');
      if (st) {
        if (dayVal < 2.5) st.textContent = 'กำลังปรับระดับดิน & ขุดร่องฝังท่อ';
        else if (dayVal < 4.3) st.textContent = 'กำลังคลี่แผ่นกันซึม HDPE & ตั้งที่พัก';
        else if (dayVal < 5.6) st.textContent = 'กำลังประกอบแกนกลาง & ฐานรากแถบ';
        else if (dayVal < 9.5) st.textContent = 'เครนกำลังยกติดตั้งหอผู้ป่วย 30 หอ';
        else if (dayVal < 11.4) st.textContent = 'กำลังติดตั้งอาคาร ICU & อุปกรณ์แพทย์';
        else st.textContent = 'เปิดไฟตรวจรับ & ส่งมอบพื้นที่ 100%';
      }
      highlightActiveTimelineStep(rounded);
    }

    function highlightActiveTimelineStep(day) {
      document.querySelectorAll('.tl-step-btn').forEach(btn => {
        const [minD, maxD] = (btn.dataset.tlRange || '0-0').split('-').map(Number);
        const active = day >= minD && day <= maxD;
        btn.classList.toggle('bg-sky-400/10', active);
      });
    }

    window.toggleTimelinePlay = function() {
      tl.playing = !tl.playing;
      const b = document.getElementById('btn-tl-play');
      if (b) b.textContent = tl.playing ? '⏸ หยุด' : '▶ เล่น';
      if (tl.playing && tl.visualDay >= 11.9) {
        tl.day = 1;
        tl.visualDay = 1;
        applyTimelineDay(1, true);
        updateTimelineHUD(1);
      }
    };

    function easeOutCubic(t) {
      const c = Math.max(0, Math.min(1, t));
      return 1 - Math.pow(1 - c, 3);
    }

    function setAllSiteObjectsResting() {
      // Restore all 30 wards to resting positions
      for (let i = 0; i < wardTargets.length; i++) {
        const wt = wardTargets[i];
        animDummy.position.set(wt.x, 1.04, wt.z);
        animDummy.scale.set(1, 1, 1);
        animDummy.rotation.set(0, 0, 0);
        animDummy.updateMatrix();
        wardInst.setMatrixAt(i, animDummy.matrix);
        xrayWardFrameInst.setMatrixAt(i, animDummy.matrix);
        xrayWardDuctInst.setMatrixAt(i, animDummy.matrix);
        xrayWardBedInst.setMatrixAt(i, animDummy.matrix);

        animDummy.position.set(wt.x, 1.25, wt.z);
        animDummy.updateMatrix();
        winInst.setMatrixAt(i, animDummy.matrix);
      }
      wardInst.count = 30;
      winInst.count = 30;
      xrayWardFrameInst.count = 30;
      xrayWardDuctInst.count = 30;
      xrayWardBedInst.count = 30;
      wardInst.instanceMatrix.needsUpdate = true;
      winInst.instanceMatrix.needsUpdate = true;
      xrayWardFrameInst.instanceMatrix.needsUpdate = true;
      xrayWardDuctInst.instanceMatrix.needsUpdate = true;
      xrayWardBedInst.instanceMatrix.needsUpdate = true;

      // Restore all buildings & site layers to ground level (prevents floating when leaving Slide 7 mid-animation)
      spineMesh.position.set(0, 0, 0);
      spineMesh.scale.set(1, 1, 1);
      staffGroup.position.set(0, 0, 0);
      staffGroup.scale.set(1, 1, 1);
      icuMesh.position.set(0, 0, 0);
      icuMesh.scale.set(1, 1, 1);
      utilitiesGroup.position.set(0, 0, 0);
      utilitiesGroup.scale.set(1, 1, 1);
      tlHdpe.position.set(-4, 0.07, 0);
      tlHdpe.scale.set(1, 1, 1);
      hdpeRoller.visible = false;
      tlTrenches.scale.set(1, 1, 1);
    }

    function applyTimelineDay(d, allowLight) {
      // 1. Excavators (Day 1.0 - 2.9)
      tlExcavators.visible = d <= 2.9;

      // 2. Pipeline Trenches Growing (Day 1.6 - 3.6)
      const trenchP = easeOutCubic((d - 1.5) / 1.1);
      tlTrenches.visible = d >= 1.5 && d <= 3.7;
      if (tlTrenches.visible) {
        tlTrenches.scale.set(Math.max(0.01, trenchP), 1, 1);
      }

      // 3. HDPE Waterproof Membrane Smooth Unrolling (Day 2.7 - 4.1)
      const hdpeP = easeOutCubic((d - 2.7) / 1.35);
      tlHdpe.visible = d >= 2.7;
      if (tlHdpe.visible) {
        const s = Math.max(0.005, hdpeP);
        tlHdpe.scale.set(s, 1, 1);
        tlHdpe.position.x = -22 + (36 * s) / 2;
        hdpeRoller.visible = hdpeP > 0.01 && hdpeP < 0.99;
        hdpeRoller.position.x = -22 + 36 * s;
      } else {
        hdpeRoller.visible = false;
      }

      // 4. Staff Accommodation Smooth Drop-in (Day 3.4 - 4.8)
      const staffP = easeOutCubic((d - 3.4) / 1.2);
      staffGroup.visible = d >= 3.4;
      if (staffGroup.visible) {
        staffGroup.position.y = (1 - staffP) * 5.5;
        staffGroup.scale.setScalar(0.85 + 0.15 * staffP);
      }

      // 5. Central Axis Clean Spine Assembly (Day 4.4 - 5.8)
      const spineP = easeOutCubic((d - 4.4) / 1.2);
      spineMesh.visible = d >= 4.4;
      if (spineMesh.visible) {
        spineMesh.position.y = (1 - spineP) * 4.5;
        spineMesh.scale.set(Math.max(0.05, spineP), 1, 1);
      }

      // 6. Staggered Crane Drop-in for All 30 Modular Isolation Wards (Day 5.2 - 10.6)
      let activeCount = 0;
      for (let i = 0; i < wardTargets.length; i++) {
        const wt = wardTargets[i];
        if (d < wt.startDay) break;
        const wp = easeOutCubic((d - wt.startDay) / 0.85);
        const dropOffset = (1 - wp) * 7.8;
        const sc = 0.75 + 0.25 * wp;

        animDummy.position.set(wt.x, 1.04 + dropOffset, wt.z);
        animDummy.scale.set(sc, sc, sc);
        animDummy.rotation.set(0, (1 - wp) * 0.22, 0);
        animDummy.updateMatrix();
        wardInst.setMatrixAt(i, animDummy.matrix);
        xrayWardFrameInst.setMatrixAt(i, animDummy.matrix);
        xrayWardDuctInst.setMatrixAt(i, animDummy.matrix);
        xrayWardBedInst.setMatrixAt(i, animDummy.matrix);

        animDummy.position.set(wt.x, 1.25 + dropOffset, wt.z);
        animDummy.updateMatrix();
        winInst.setMatrixAt(i, animDummy.matrix);
        activeCount++;
      }
      wardInst.count = activeCount;
      winInst.count = activeCount;
      xrayWardFrameInst.count = activeCount;
      xrayWardDuctInst.count = activeCount;
      xrayWardBedInst.count = activeCount;
      wardInst.instanceMatrix.needsUpdate = true;
      winInst.instanceMatrix.needsUpdate = true;
      xrayWardFrameInst.instanceMatrix.needsUpdate = true;
      xrayWardDuctInst.instanceMatrix.needsUpdate = true;
      xrayWardBedInst.instanceMatrix.needsUpdate = true;

      // 7. Supporting Utilities (Oxygen Station & Sewage Treatment: Day 8.0 - 10.2) & ICU Building (Day 8.8 - 11.0)
      const utilP = easeOutCubic((d - 8.0) / 1.8);
      utilitiesGroup.visible = d >= 8.0;
      if (utilitiesGroup.visible) {
        utilitiesGroup.position.y = (1 - utilP) * 4.5;
        utilitiesGroup.scale.setScalar(0.8 + 0.2 * utilP);
      }

      const icuP = easeOutCubic((d - 8.8) / 2.0);
      icuMesh.visible = d >= 8.8;
      if (icuMesh.visible) {
        icuMesh.position.y = (1 - icuP) * 6.5;
        icuMesh.scale.set(0.85 + 0.15 * icuP, 0.75 + 0.25 * icuP, 0.85 + 0.15 * icuP);
      }

      // 8. Active Cranes & Delivery Trucks
      cranesGroup.visible = d >= 4.5 && d <= 10.9;
      trucksGroup.visible = d >= 2.5 && d <= 11.2;

      if (allowLight) {
        if (d >= 11.5 && currentLight !== 'night') setLightingMode('night');
        else if (d < 11.5 && currentLight === 'night') setLightingMode('day');
      }
    }

    // =========================================================================
    // 6. SLIDE SWITCHER & 60 FPS RENDER LOOP
    // =========================================================================
    function renderSlide(idx) {
      if (autoExplodeTimer) { clearTimeout(autoExplodeTimer); autoExplodeTimer = null; }
      currentSlideIdx = Math.max(0, Math.min(SLIDES.length - 1, idx));
      const slide = SLIDES[currentSlideIdx];
      if (slide.id !== 7) tl.playing = false;

      const pane = document.getElementById('slide-content');
      pane.innerHTML = slide.render();
      pane.scrollTop = 0;
      if (!matchMedia('(prefers-reduced-motion: reduce)').matches) pane.animate?.([{ opacity: 0, transform: 'translateX(-10px)' }, { opacity: 1, transform: 'none' }], { duration: 280, easing: 'ease-out' });
      document.getElementById('hud-scene-title').textContent = slide.hudTitle;
      document.getElementById('hud-legend').innerHTML = slide.legend.map(i => `
        <div class="flex items-center gap-2 py-0.5">
          <span class="w-2.5 h-2.5 rounded-sm shrink-0 border border-white/20" style="background:${i.color}"></span>
          <span class="text-slate-200/90 leading-snug">${i.label}</span>
        </div>
      `).join('');

      document.getElementById('progress-bar').style.width = `${((currentSlideIdx + 1) / SLIDES.length) * 100}%`;
      document.getElementById('slide-counter').textContent = `${String(currentSlideIdx + 1).padStart(2, '0')} / ${String(SLIDES.length).padStart(2, '0')}`;
      document.getElementById('btn-prev').disabled = currentSlideIdx === 0;
      document.getElementById('btn-next').disabled = currentSlideIdx === SLIDES.length - 1;

      document.querySelectorAll('.slide-dot').forEach((d, i) => {
        d.className = i === currentSlideIdx
          ? 'slide-dot w-5 h-1 rounded-full bg-sky-400 transition-all cursor-pointer'
          : 'slide-dot w-1.5 h-1 rounded-full bg-white/15 hover:bg-white/35 transition-all cursor-pointer';
      });

      // Toggle ONLY the 3 Shared Groups
      siteGroup.visible = (slide.group === 'site');
      moduleGroup.visible = (slide.group === 'module');
      foundationGroup.visible = (slide.group === 'foundation');

      // Reset siteGroup sub-states
      if (slide.group === 'site') {
        zoningOverlay.visible = (slide.id === 4);
        uavOverlay.visible = (slide.id === 8);
        if (slide.id === 7) {
          // Auto-start smooth 12-day construction animation upon entering Slide 7
          tl.day = 1;
          tl.visualDay = 1;
          tl.playing = true;
          applyTimelineDay(1, false);
        } else {
          setAllSiteObjectsResting();
          tlExcavators.visible = false;
          tlTrenches.visible = false;
          tlHdpe.visible = (slide.id === 4);
          spineMesh.visible = true;
          icuMesh.visible = true;
          staffGroup.visible = true;
          utilitiesGroup.visible = true;
          cranesGroup.visible = (slide.id === 1 || slide.id === 2);
          trucksGroup.visible = (slide.id === 1 || slide.id === 2);
        }
      }

      // Rebuild 3D Pins
      const layer = document.getElementById('labels-layer');
      layer.innerHTML = '';
      slide.pins.forEach((p, i) => {
        const el = document.createElement('div');
        el.className = 'callout-pin';
        el.id = `pin-${i}`;
        el.innerHTML = `<span class="callout-dot" style="background:${p.color}"></span><span>${p.text}</span>`;
        layer.appendChild(el);
      });

      // Clear & Build Dynamic Layer Callouts for Slide 5 / Slide 6
      document.getElementById('layer-labels-layer').innerHTML = '';
      document.getElementById('leader-svg').innerHTML = '';
      if (slide.id === 5) buildDynamicLayerCards(moduleParts);
      else if (slide.id === 6) buildDynamicLayerCards(fndParts);
      // Contextual Bottom-Right Studio Dock
      const ctxWrap = document.getElementById('hud-contextual');
      ctxWrap.innerHTML = '';
      if (slide.id === 5) {
        ctxWrap.innerHTML = `
          <div id="explode-hint-badge" class="glass-panel text-slate-200 text-[10px] px-3 py-1 rounded-full">
            เลื่อนเพื่อแยกดูชื่อและหน้าที่ของแต่ละชั้น
          </div>
          <div class="glass-panel rounded-2xl px-3.5 py-2.5 w-60">
            <div class="flex justify-between items-center text-[11px] mb-2">
              <span class="text-slate-200 font-medium">แยกชิ้นส่วนโมดูล</span>
              <span id="val-mod-ex" class="font-mono text-sky-400">0%</span>
            </div>
            <div class="flex items-center gap-2.5">
              <button id="btn-mod-toggle" onclick="toggleModuleExplode()" class="px-2.5 py-1 rounded-lg bg-sky-400/90 hover:bg-sky-300 text-slate-950 text-[10px] font-semibold cursor-pointer shrink-0 transition">แยกทุกชั้น</button>
              <input id="slider-mod-ex" type="range" min="0" max="100" value="0" class="w-full bp-slider" oninput="updateModuleExplode(this.value)" />
            </div>
          </div>
        `;
        updateModuleExplode(0, false);
        autoExplodeTimer = setTimeout(() => {
          if (SLIDES[currentSlideIdx].id === 5 && modExplodeTarget === 0) {
            modExplodeTarget = 100;
            syncExplodeUI('mod', 100);
          }
        }, 2000);
      } else if (slide.id === 6) {
        ctxWrap.innerHTML = `
          <div id="explode-hint-badge" class="glass-panel text-slate-200 text-[10px] px-3 py-1 rounded-full">
            เลื่อนเพื่อแยกดูชื่อและหน้าที่ของแต่ละชั้น
          </div>
          <div class="glass-panel rounded-2xl px-3.5 py-2.5 w-60">
            <div class="flex justify-between items-center text-[11px] mb-2">
              <span class="text-slate-200 font-medium">แยกชั้นฐานราก</span>
              <span id="val-fnd-ex" class="font-mono text-sky-400">0%</span>
            </div>
            <div class="flex items-center gap-2.5">
              <button id="btn-fnd-toggle" onclick="toggleFndExplode()" class="px-2.5 py-1 rounded-lg bg-sky-400/90 hover:bg-sky-300 text-slate-950 text-[10px] font-semibold cursor-pointer shrink-0 transition">แยกทุกชั้น</button>
              <input id="slider-fnd-ex" type="range" min="0" max="100" value="0" class="w-full bp-slider" oninput="updateFndExplode(this.value)" />
            </div>
          </div>
        `;
        updateFndExplode(0, false);
        autoExplodeTimer = setTimeout(() => {
          if (SLIDES[currentSlideIdx].id === 6 && fndExplodeTarget === 0) {
            fndExplodeTarget = 100;
            syncExplodeUI('fnd', 100);
          }
        }, 2000);
      } else if (slide.id === 7) {
        ctxWrap.innerHTML = `
          <div class="glass-panel rounded-2xl px-3.5 py-2.5 w-64">
            <div class="flex justify-between items-center text-[11px] mb-1">
              <span class="text-slate-200 font-medium">ไทม์ไลน์ 12 วัน</span>
              <span id="val-tl-day" class="font-mono text-sky-400">Day 1 / 12</span>
            </div>
            <div id="val-tl-status" class="text-[10px] text-slate-400 mb-2 truncate">กำลังปรับระดับดิน & ขุดร่องฝังท่อ</div>
            <div class="flex items-center gap-2.5">
              <button id="btn-tl-play" onclick="toggleTimelinePlay()" class="px-2.5 py-1 rounded-lg bg-sky-400/90 hover:bg-sky-300 text-slate-950 text-[10px] font-semibold cursor-pointer shrink-0 transition">⏸ หยุด</button>
              <input id="slider-tl" type="range" min="1" max="12" step="0.1" value="1" class="w-full bp-slider" oninput="tl.playing=false; document.getElementById('btn-tl-play').textContent='▶ เล่น'; setTimelineDay(parseFloat(this.value), true)" />
            </div>
          </div>
        `;
        updateTimelineHUD(tl.visualDay);
      }

      setLightingMode(slide.defaultLight);
      controller.setPreset(slide.cam.pos, slide.cam.target);
    }

    const tmpVec = new THREE.Vector3();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);
      const elapsed = clock.getElapsedTime();

      controller.update(dt);
      skyDome.position.copy(camera.position);
      nightGlow.visible = scene.background.getHex() === 0x071529;

      // Slide 4: Lightweight Flow Dots
      if (zoningOverlay.visible) {
        for (let i = 0; i < flowDots.length; i++) {
          const d = flowDots[i];
          d.mesh.position.x += d.speed * dt;
          if (d.mesh.position.x > 11) d.mesh.position.x = -18;
          if (d.mesh.position.x < -18) d.mesh.position.x = 11;
        }
      }

      // Live Construction Machinery Animations (Slides 1, 2 & 7)
      if (siteGroup.visible && cranesGroup.visible) {
        for (let i = 0; i < craneRigs.length; i++) {
          const r = craneRigs[i];
          const u = (elapsed * 0.075 * (1 + i * 0.12) + i * 0.31) % 1;
          const ease = (a, b) => { const t = Math.min(1, Math.max(0, (u - a) / (b - a))); return t * t * (3 - 2 * t); };
          const down = ease(0, .15) - ease(.18, .34) + ease(.62, .76) - ease(.80, .90);
          const slew = ease(.36, .60) - ease(.90, 1);
          r.turret.rotation.y = r.baseRot - 0.55 + slew * 1.1;
          const cableLen = 2.4 + down * 4.8;
          r.cable.scale.y = cableLen;
          r.cable.position.y = r.tipY - cableLen / 2;
          r.hoistBox.position.y = r.tipY - cableLen - 0.52;
          r.hoistBox.visible = u > .15 && u < .78;
          r.hoistBox.rotation.y = Math.sin(elapsed * 1.6 + i) * 0.08 * (1 - down);
        }
      }

      if (siteGroup.visible && tlExcavators.visible) {
        for (let i = 0; i < excavatorRigs.length; i++) {
          const ex = excavatorRigs[i];
          ex.upper.rotation.y = ex.baseRot + Math.sin(elapsed * 1.4 + ex.phase) * 0.55;
          ex.armPivot.rotation.z = Math.sin(elapsed * 2.8 + ex.phase) * 0.28;
        }
      }

      if (siteGroup.visible && trucksGroup.visible) {
        for (let i = 0; i < truckList.length; i++) {
          const t = truckList[i];
          t.pos += t.speed * t.dir * dt;
          if (t.dir > 0 && t.pos > t.max) t.pos = t.min;
          if (t.dir < 0 && t.pos < t.min) t.pos = t.max;
          if (t.axis === 'x') t.mesh.position.x = t.pos;
          else t.mesh.position.z = t.pos;
        }
      }

      // Slide 7: Smooth Continuous Construction Timeline Animation
      if (SLIDES[currentSlideIdx].id === 7) {
        if (tl.playing) {
          tl.visualDay = Math.min(12, tl.visualDay + dt * 0.85);
          tl.day = tl.visualDay;
          applyTimelineDay(tl.visualDay, true);
          updateTimelineHUD(tl.visualDay);
          if (tl.visualDay >= 12) {
            tl.playing = false;
            const b = document.getElementById('btn-tl-play');
            if (b) b.textContent = '▶ เล่นซ้ำ';
          }
        } else if (Math.abs(tl.day - tl.visualDay) > 0.01) {
          tl.visualDay += (tl.day - tl.visualDay) * Math.min(1, dt * 6.5);
          applyTimelineDay(tl.visualDay, true);
        }
      }

      // Slide 8: UAV Drones Orbiting
      if (uavOverlay.visible) {
        for (let i = 0; i < uavList.length; i++) {
          const u = uavList[i];
          const ang = elapsed * u.s + u.off;
          u.group.position.set(Math.cos(ang) * u.r, u.h, Math.sin(ang) * (u.r * 0.65));
          u.group.rotation.y = -ang;
        }
      }

      // Smooth Explode Animation & Dynamic Layer Callouts (Slides 5 & 6)
      const activeSlide = SLIDES[currentSlideIdx];
      let hideOverviewPins = false;
      const explodeEase = Math.min(1, dt * 4.2);
      if (activeSlide.id === 5) {
        if (Math.abs(modExplodeTarget - modExplode) > 0.15) {
          modExplode += (modExplodeTarget - modExplode) * explodeEase;
          if (Math.abs(modExplodeTarget - modExplode) <= 0.15) modExplode = modExplodeTarget;
          applyModuleExplode(modExplode);
          syncExplodeUI('mod', modExplode);
        }
        updateDynamicLayerCallouts(moduleParts, modExplode);
        hideOverviewPins = modExplode > 8 && layerLabelsEnabled;
      } else if (activeSlide.id === 6) {
        if (Math.abs(fndExplodeTarget - fndExplode) > 0.15) {
          fndExplode += (fndExplodeTarget - fndExplode) * explodeEase;
          if (Math.abs(fndExplodeTarget - fndExplode) <= 0.15) fndExplode = fndExplodeTarget;
          applyFndExplode(fndExplode);
          syncExplodeUI('fnd', fndExplode);
        }
        updateDynamicLayerCallouts(fndParts, fndExplode);
        hideOverviewPins = fndExplode > 8 && layerLabelsEnabled;
      }

      // Project 3D Callout Pins
      const pins = activeSlide.pins;
      if (pins.length > 0) {
        const wrap = document.getElementById('viewport-wrap');
        const w = wrap.clientWidth, h = wrap.clientHeight;
        for (let i = 0; i < pins.length; i++) {
          const el = document.getElementById(`pin-${i}`);
          if (!el) continue;
          if (!uiVisible || !pinsEnabled || hideOverviewPins) {
            el.style.opacity = '0';
            continue;
          }
          tmpVec.set(pins[i].pos[0], pins[i].pos[1], pins[i].pos[2]).project(camera);
          if (tmpVec.z > 1) el.style.opacity = '0';
          else {
            el.style.opacity = '1';
            el.style.left = `${(tmpVec.x * 0.5 + 0.5) * w}px`;
            el.style.top = `${(-tmpVec.y * 0.5 + 0.5) * h}px`;
          }
        }
      }

      renderer.render(scene, camera);

      // Update FPS & Draw Calls every 0.5s
      fpsFrames++;
      const now = performance.now();
      if (now - fpsLast >= 500) {
        const fps = Math.round((fpsFrames * 1000) / (now - fpsLast));
        const fpsEl = document.getElementById('hud-fps');
        if (fpsEl) {
          fpsEl.textContent = `${fps} FPS`;
          fpsEl.className = fps >= 50 ? 'text-emerald-400 font-semibold' : 'text-amber-400 font-semibold';
        }
        const callEl = document.getElementById('hud-calls');
        if (callEl) callEl.textContent = `Draw: ${renderer.info.render.calls}`;
        fpsFrames = 0;
        fpsLast = now;
      }
    }

    function initUI() {
      const dotsWrap = document.getElementById('slide-dots');
      SLIDES.forEach((_, i) => {
        const b = document.createElement('button');
        b.className = 'slide-dot w-1.5 h-1.5 rounded-full bg-slate-600 cursor-pointer';
        b.title = `สไลด์ ${i + 1}`;
        b.onclick = () => renderSlide(i);
        dotsWrap.appendChild(b);
      });

      document.getElementById('btn-prev').onclick = () => renderSlide(currentSlideIdx - 1);
      document.getElementById('btn-next').onclick = () => renderSlide(currentSlideIdx + 1);
      const fullscreen = () => document.fullscreenElement ? document.exitFullscreen() : document.documentElement.requestFullscreen?.();
      window.addEventListener('keydown', e => {
        if (e.target.matches('input') || e.ctrlKey || e.metaKey || e.altKey) return;
        const k = e.key;
        if (k === ' ' && e.target.matches('button')) return;
        if (['ArrowRight', 'PageDown', ' '].includes(k)) { e.preventDefault(); renderSlide(currentSlideIdx + 1); }
        if (['ArrowLeft', 'PageUp'].includes(k)) { e.preventDefault(); renderSlide(currentSlideIdx - 1); }
        if (k === 'Home') renderSlide(0);
        if (k === 'End') renderSlide(SLIDES.length - 1);
        if (e.code === 'KeyH') toggle3DUI();
        if (e.code === 'KeyF') fullscreen();
        if (e.code === 'KeyR') document.getElementById('btn-reset-cam').click();
      });
      document.getElementById('btn-full').onclick = fullscreen;
      renderer.domElement.addEventListener('dblclick', () => document.getElementById('btn-reset-cam').click());

      const resetBtn = document.getElementById('btn-reset-cam');
      controller.onAutoRotateChange = (active) => {
        resetBtn.classList.toggle('text-sky-400', !active);
        resetBtn.classList.toggle('text-slate-200', active);
      };
      resetBtn.onclick = () => {
        const c = SLIDES[currentSlideIdx].cam;
        controller.setPreset(c.pos, c.target, true);
      };

      document.getElementById('btn-pins-toggle').onclick = () => {
        pinsEnabled = !pinsEnabled;
        const sw = document.getElementById('sw-pins');
        sw.className = pinsEnabled ? 'ui-switch on' : 'ui-switch off';
      };

      document.getElementById('btn-layer-labels').onclick = () => {
        layerLabelsEnabled = !layerLabelsEnabled;
        const sw = document.getElementById('sw-layers');
        sw.className = layerLabelsEnabled ? 'ui-switch on' : 'ui-switch off';
      };

      document.getElementById('btn-shadow').onclick = () => {
        shadowsEnabled = !shadowsEnabled;
        renderer.shadowMap.enabled = shadowsEnabled;
        sunLight.castShadow = shadowsEnabled;
        const sw = document.getElementById('sw-shadow');
        sw.className = shadowsEnabled ? 'ui-switch on' : 'ui-switch off';
        scene.traverse(obj => {
          if (obj.material) {
            if (Array.isArray(obj.material)) obj.material.forEach(m => m.needsUpdate = true);
            else obj.material.needsUpdate = true;
          }
        });
      };
    }

    window.onload = function() {
      try {
        initThree();
        initUI();
        setViewMode('pbr');
        renderSlide(0);
        if (!matchMedia('(prefers-reduced-motion: reduce)').matches) {
          controller.spherical.radius = 80;
          controller.spherical.phi = 0.45;
          controller.spherical.theta -= 0.9;
        }
        animate();
      } catch (err) {
        console.error(err);
        document.getElementById('webgl-error').classList.remove('hidden');
        document.getElementById('webgl-error-msg').textContent = err.message || 'เบราว์เซอร์ไม่รองรับ WebGL';
      }
    };
  </script>
</body>
</html>
