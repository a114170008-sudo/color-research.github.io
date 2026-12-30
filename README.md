<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>色彩研究 — 課堂研究互動網站</title>
  <!-- Tailwind CSS for responsive layout & spacing -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Noto Sans TC + JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600&family=Noto+Sans+TC:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            paper: '#FBFBF9',
            ink: '#0F172A',
            cobalt: '#1D4ED8',
            ultramarine: '#1E3A8A'
          },
          fontFamily: {
            sans: ['"Noto Sans TC"', 'system-ui', '-apple-system', 'sans-serif'],
            mono: ['"JetBrains Mono"', 'ui-monospace', 'SFMono-Regular', 'monospace']
          }
        }
      }
    };
  </script>

  <style>
    html {
      scroll-behavior: smooth;
      scroll-padding-top: 5rem;
    }

    body {
      background-color: #FBFBF9;
      color: #0F172A;
      font-family: "Noto Sans TC", system-ui, -apple-system, sans-serif;
      overflow-x: hidden;
    }

    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }

    .museum-grid {
      background-image:
        linear-gradient(to right, rgba(30, 58, 138, 0.04) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(30, 58, 138, 0.04) 1px, transparent 1px);
      background-size: 32px 32px;
    }

    a:focus-visible,
    button:focus-visible,
    input:focus-visible,
    select:focus-visible,
    textarea:focus-visible {
      outline: 2px solid #1D4ED8;
      outline-offset: 2px;
    }

    .nav-link {
      white-space: nowrap;
      flex-shrink: 0;
    }

    .toast-enter {
      transform: translateY(0);
      opacity: 1;
    }

    .toast-exit {
      transform: translateY(1rem);
      opacity: 0;
      pointer-events: none;
    }
  </style>
</head>
<body class="antialiased selection:bg-blue-100 selection:text-blue-900">
  <!-- 固定導覽列 -->
  <header class="sticky top-0 z-40 border-b border-slate-200/90 bg-[#FBFBF9]/95 backdrop-blur-md">
    <div class="mx-auto flex h-16 max-w-7xl items-center justify-between gap-4 px-4 sm:px-6 lg:px-8">
      <a href="#hero" class="flex min-w-0 items-center gap-3 rounded-lg py-1">
        <span class="flex h-9 w-9 shrink-0 items-center justify-center rounded-lg bg-blue-700 text-white">
          <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <circle cx="12" cy="12" r="8.5" stroke="currentColor" stroke-width="1.8" />
            <path d="M12 3.5V12L18.5 15.8" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" />
            <circle cx="12" cy="12" r="2.2" fill="currentColor" />
          </svg>
        </span>
        <div class="min-w-0">
          <div class="truncate text-base font-bold tracking-tight text-slate-900">色彩研究</div>
          <div class="hidden truncate font-mono text-[11px] uppercase tracking-wider text-slate-500 sm:block">
            COLOR RESEARCH · v1
          </div>
        </div>
      </a>

      <nav aria-label="主導覽列" class="hidden items-center gap-1 md:flex lg:gap-2">
        <a href="#hero" class="nav-link rounded-lg px-3 py-2 text-sm font-medium text-slate-700 hover:bg-blue-50 hover:text-blue-700">主視覺</a>
        <a href="#theory" class="nav-link rounded-lg px-3 py-2 text-sm font-medium text-slate-700 hover:bg-blue-50 hover:text-blue-700">主題介紹</a>
        <a href="#lab" class="nav-link rounded-lg px-3 py-2 text-sm font-medium text-slate-700 hover:bg-blue-50 hover:text-blue-700">配色實驗室</a>
        <a href="#cases" class="nav-link rounded-lg px-3 py-2 text-sm font-medium text-slate-700 hover:bg-blue-50 hover:text-blue-700">心理案例</a>
        <a href="#revisions" class="nav-link rounded-lg px-3 py-2 text-sm font-medium text-slate-700 hover:bg-blue-50 hover:text-blue-700">修正紀錄</a>
      </nav>

      <div class="flex items-center gap-2">
        <a
          href="#lab"
          class="nav-link hidden rounded-lg bg-blue-700 px-3.5 py-2 text-sm font-medium text-white hover:bg-blue-900 sm:inline-flex"
        >
          開始配色
        </a>
        <button
          id="menuToggleBtn"
          type="button"
          aria-expanded="false"
          aria-controls="mobileDrawer"
          aria-label="開啟選單"
          class="inline-flex h-10 w-10 items-center justify-center rounded-lg border border-slate-300 bg-white text-slate-800 hover:border-blue-700 hover:text-blue-700 md:hidden"
        >
          <svg id="menuIconOpen" class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
          <svg id="menuIconClose" class="hidden h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
    </div>

    <div id="mobileDrawer" class="hidden border-t border-slate-200 bg-[#FBFBF9] md:hidden">
      <nav aria-label="行動版導覽列" class="mx-auto flex max-w-7xl flex-col gap-1 px-4 py-3">
        <a href="#hero" class="drawer-link rounded-lg px-3 py-2.5 text-sm font-medium text-slate-800 hover:bg-blue-50 hover:text-blue-700">主視覺</a>
        <a href="#theory" class="drawer-link rounded-lg px-3 py-2.5 text-sm font-medium text-slate-800 hover:bg-blue-50 hover:text-blue-700">主題介紹</a>
        <a href="#lab" class="drawer-link rounded-lg px-3 py-2.5 text-sm font-medium text-slate-800 hover:bg-blue-50 hover:text-blue-700">配色實驗室</a>
        <a href="#cases" class="drawer-link rounded-lg px-3 py-2.5 text-sm font-medium text-slate-800 hover:bg-blue-50 hover:text-blue-700">心理案例</a>
        <a href="#revisions" class="drawer-link rounded-lg px-3 py-2.5 text-sm font-medium text-slate-800 hover:bg-blue-50 hover:text-blue-700">修正紀錄</a>
      </nav>
    </div>
  </header>

  <main>
    <!-- 區塊 1：主視覺 -->
    <section id="hero" class="museum-grid border-b border-slate-200/80 py-14 sm:py-20">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid items-center gap-10 lg:grid-cols-12">
          <div class="space-y-5 lg:col-span-7">
            <p class="inline-flex items-center gap-2 rounded-full border border-blue-200 bg-blue-50 px-3.5 py-1 text-xs font-medium text-blue-900">
              <span class="h-2 w-2 rounded-full bg-blue-700"></span>
              課堂研究 · 視覺與色彩系統
            </p>
            <h1 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-5xl">
              色彩研究
              <span class="mt-2 block text-xl font-semibold text-blue-800 sm:text-2xl">
                色相環互動、和諧配色與可讀性檢核
              </span>
            </h1>
            <p class="max-w-2xl text-base leading-relaxed text-slate-600">
              以美術館導覽與實驗室檔案為視覺風格，搭配鈷藍主色與紙白底色，提供互動式色相環、五色票卡實驗室、心理案例篩選與單一問題分段修正紀錄。
            </p>
            <div class="flex flex-wrap gap-3 pt-1">
              <a href="#lab" class="rounded-xl bg-blue-700 px-5 py-3 text-sm font-semibold text-white hover:bg-blue-900">
                開啟配色實驗室
              </a>
              <a href="#theory" class="rounded-xl border border-slate-300 bg-white px-5 py-3 text-sm font-semibold text-slate-800 hover:border-blue-700 hover:text-blue-700">
                瀏覽色相理論
              </a>
            </div>
          </div>

          <div class="lg:col-span-5">
            <div class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm">
              <div class="flex items-center justify-between border-b border-slate-100 pb-3">
                <span class="font-mono text-xs text-slate-500">PRIMARY PALETTE</span>
                <span class="font-mono text-xs text-slate-400">v1 BASELINE</span>
              </div>
              <div class="mt-4 grid grid-cols-3 gap-3">
                <div class="rounded-xl bg-blue-700 p-3 text-white">
                  <div class="h-8"></div>
                  <div class="font-mono text-xs">#1D4ED8</div>
                  <div class="text-[11px] text-blue-100">主色</div>
                </div>
                <div class="rounded-xl bg-blue-900 p-3 text-white">
                  <div class="h-8"></div>
                  <div class="font-mono text-xs">#1E3A8A</div>
                  <div class="text-[11px] text-blue-200">深色</div>
                </div>
                <div class="rounded-xl border border-slate-200 bg-[#FBFBF9] p-3 text-slate-900">
                  <div class="h-8"></div>
                  <div class="font-mono text-xs">#FBFBF9</div>
                  <div class="text-[11px] text-slate-500">紙白</div>
                </div>
              </div>
              <p class="mt-4 font-mono text-[11px] text-slate-400">
                素材來源：自製色票與 SVG 標誌
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 區塊 2：主題介紹、互動色相環與和諧理論 -->
    <section id="theory" class="border-b border-slate-200/80 py-16">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="max-w-2xl">
          <p class="font-mono text-xs font-semibold uppercase tracking-widest text-blue-700">01 / THEME &amp; WHEEL</p>
          <h2 class="mt-2 text-2xl font-bold tracking-tight text-slate-900 sm:text-3xl">主題介紹與互動色相環</h2>
          <p class="mt-2 text-sm leading-relaxed text-slate-600 sm:text-base">
            拖曳或點擊色相環取樣色彩，調整飽和度與明度，並可將理論卡片一鍵套用至下方配色實驗室。
          </p>
        </div>

        <div class="mt-8 grid items-start gap-8 lg:grid-cols-12">
          <div class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm lg:col-span-5">
            <div class="relative mx-auto aspect-square w-full max-w-[320px]">
              <canvas id="colorWheelCanvas" class="h-full w-full cursor-crosshair rounded-full" aria-label="互動式色相環"></canvas>
            </div>

            <div class="mt-5 space-y-3 border-t border-slate-100 pt-4">
              <div class="flex items-center justify-between text-xs">
                <label for="wheelSatRange" class="font-medium text-slate-700">飽和度</label>
                <span id="wheelSatValue" class="font-mono tabular-nums text-slate-600">78%</span>
              </div>
              <input id="wheelSatRange" type="range" min="10" max="100" value="78" class="w-full accent-blue-700" />

              <div class="flex items-center justify-between text-xs">
                <label for="wheelLightRange" class="font-medium text-slate-700">明度</label>
                <span id="wheelLightValue" class="font-mono tabular-nums text-slate-600">52%</span>
              </div>
              <input id="wheelLightRange" type="range" min="20" max="85" value="52" class="w-full accent-blue-700" />

              <div class="flex flex-wrap items-center justify-between gap-2 pt-2">
                <div class="flex items-center gap-2.5">
                  <span id="wheelSwatch" class="h-7 w-7 rounded-lg border border-slate-300"></span>
                  <div>
                    <div id="wheelHex" class="font-mono text-sm font-semibold text-slate-900">#2563EB</div>
                    <div id="wheelHsl" class="font-mono text-[11px] text-slate-500">HSL(221°, 78%, 52%)</div>
                  </div>
                </div>
                <button
                  id="applyWheelBtn"
                  type="button"
                  class="rounded-lg border border-blue-700 bg-blue-50 px-3 py-1.5 text-xs font-semibold text-blue-800 hover:bg-blue-700 hover:text-white"
                >
                  套用至實驗室
                </button>
              </div>
              <p class="mt-2 font-mono text-[11px] text-slate-400">
                素材來源：自製 HiDPI Canvas 色相環
              </p>
            </div>
          </div>

          <div id="harmonyCards" class="grid gap-4 sm:grid-cols-2 lg:col-span-7"></div>
        </div>
      </div>
    </section>

    <!-- 區塊 3：互動配色實驗室（五色票卡 + WCAG AA/AAA 對比度檢核） -->
    <section id="lab" class="border-b border-slate-200/80 bg-slate-50/70 py-16">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col justify-between gap-4 sm:flex-row sm:items-end">
          <div>
            <p class="font-mono text-xs font-semibold uppercase tracking-widest text-blue-700">02 / COLOR LAB</p>
            <h2 class="mt-2 text-2xl font-bold tracking-tight text-slate-900 sm:text-3xl">互動配色實驗室</h2>
            <p class="mt-2 text-sm text-slate-600 sm:text-base">
              即時產生五色票卡、點擊複製色碼，並檢核 WCAG AA / AAA 對比度。
            </p>
          </div>
          <button
            id="randomPaletteBtn"
            type="button"
            class="inline-flex shrink-0 items-center justify-center rounded-xl border border-slate-300 bg-white px-4 py-2.5 text-sm font-semibold text-slate-800 hover:border-blue-700 hover:text-blue-700"
          >
            隨機基準色
          </button>
        </div>

        <div class="mt-8 grid gap-4 rounded-2xl border border-slate-200 bg-white p-5 shadow-sm sm:grid-cols-3">
          <div>
            <label for="baseColorPicker" class="block text-xs font-semibold uppercase tracking-wider text-slate-500">基準色</label>
            <div class="mt-2 flex items-center gap-3">
              <input id="baseColorPicker" type="color" value="#1D4ED8" class="h-11 w-14 cursor-pointer rounded-lg border border-slate-300 bg-white p-1" />
              <input id="baseHexInput" type="text" value="#1D4ED8" maxlength="7" aria-label="基準色 HEX" class="w-full rounded-lg border border-slate-300 px-3 py-2.5 font-mono text-sm uppercase text-slate-900" />
            </div>
          </div>

          <div>
            <label for="harmonyModeSelect" class="block text-xs font-semibold uppercase tracking-wider text-slate-500">諧和模式</label>
            <select id="harmonyModeSelect" class="mt-2 w-full rounded-lg border border-slate-300 bg-white px-3 py-2.5 text-sm font-medium text-slate-900">
              <option value="analogous">類似色 (Analogous)</option>
              <option value="complementary">互補色 (Complementary)</option>
              <option value="triadic">三角配色 (Triadic)</option>
              <option value="split">分裂互補 (Split-Complementary)</option>
            </select>
          </div>

          <div>
            <span class="block text-xs font-semibold uppercase tracking-wider text-slate-500">色彩數值</span>
            <div id="labMetaInfo" class="mt-2 rounded-lg border border-slate-200 bg-slate-50 px-3.5 py-2.5 font-mono text-xs text-slate-700">
              RGB(29, 78, 216)
            </div>
          </div>
        </div>

        <div id="paletteGrid" class="mt-6 grid gap-4 sm:grid-cols-2 lg:grid-cols-5"></div>

        <div class="mt-8 rounded-2xl border border-slate-200 bg-white p-5 shadow-sm">
          <div class="flex flex-col justify-between gap-2 border-b border-slate-100 pb-3 sm:flex-row sm:items-center">
            <h3 class="text-base font-bold text-slate-900">WCAG AA / AAA 對比度檢核</h3>
            <span class="font-mono text-xs text-slate-500">AA ≥ 4.5:1 · AAA ≥ 7.0:1</span>
          </div>
          <div id="contrastResults" class="mt-4 grid gap-4 md:grid-cols-2"></div>
        </div>
      </div>
    </section>

    <!-- 區塊 4：可篩選的色彩心理案例 -->
    <section id="cases" class="border-b border-slate-200/80 py-16">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col justify-between gap-6 md:flex-row md:items-end">
          <div class="max-w-2xl">
            <p class="font-mono text-xs font-semibold uppercase tracking-widest text-blue-700">03 / CASE STUDIES</p>
            <h2 class="mt-2 text-2xl font-bold tracking-tight text-slate-900 sm:text-3xl">色彩心理與課堂案例</h2>
            <p class="mt-2 text-sm text-slate-600 sm:text-base">
              依類別篩選案例，點擊色票可複製色碼，或直接套用至配色實驗室。
            </p>
          </div>

          <div id="caseFilters" role="group" aria-label="案例分類篩選" class="flex flex-wrap gap-2">
            <button type="button" data-filter="all" class="case-filter-btn rounded-lg bg-blue-700 px-3.5 py-2 text-xs font-semibold text-white">全部</button>
            <button type="button" data-filter="教育介面" class="case-filter-btn rounded-lg border border-slate-300 bg-white px-3.5 py-2 text-xs font-semibold text-slate-700 hover:border-blue-700 hover:text-blue-700">教育介面</button>
            <button type="button" data-filter="品牌識別" class="case-filter-btn rounded-lg border border-slate-300 bg-white px-3.5 py-2 text-xs font-semibold text-slate-700 hover:border-blue-700 hover:text-blue-700">品牌識別</button>
            <button type="button" data-filter="資料視覺化" class="case-filter-btn rounded-lg border border-slate-300 bg-white px-3.5 py-2 text-xs font-semibold text-slate-700 hover:border-blue-700 hover:text-blue-700">資料視覺化</button>
            <button type="button" data-filter="展覽海報" class="case-filter-btn rounded-lg border border-slate-300 bg-white px-3.5 py-2 text-xs font-semibold text-slate-700 hover:border-blue-700 hover:text-blue-700">展覽海報</button>
          </div>
        </div>

        <div id="casesGrid" class="mt-8 grid gap-6 md:grid-cols-2"></div>
      </div>
    </section>

    <!-- 區塊 5：分段修正紀錄與頁尾 -->
    <section id="revisions" class="py-16">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-10 lg:grid-cols-12">
          <div class="lg:col-span-8">
            <p class="font-mono text-xs font-semibold uppercase tracking-widest text-blue-700">04 / REVISION LOG</p>
            <h2 class="mt-2 text-2xl font-bold tracking-tight text-slate-900 sm:text-3xl">分段修正紀錄</h2>
            <p class="mt-2 text-sm text-slate-600 sm:text-base">
              每次只處理一個問題，保留問題描述、修正內容與驗證狀態。
            </p>
            <div id="revisionList" class="mt-6 space-y-4"></div>
          </div>

          <div class="lg:col-span-4">
            <div class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm">
              <h3 class="text-base font-bold text-slate-900">新增單一問題修正</h3>
              <form id="revisionForm" class="mt-4 space-y-3.5">
                <div>
                  <label for="revTarget" class="block text-xs font-semibold text-slate-700">影響區塊</label>
                  <select id="revTarget" class="mt-1 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-900">
                    <option value="導覽列">導覽列</option>
                    <option value="色相環">色相環</option>
                    <option value="配色實驗室">配色實驗室</option>
                    <option value="心理案例">心理案例</option>
                  </select>
                </div>
                <div>
                  <label for="revIssue" class="block text-xs font-semibold text-slate-700">問題描述</label>
                  <input id="revIssue" type="text" required placeholder="例：手機版色票間距過窄" class="mt-1 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm text-slate-900" />
                </div>
                <div>
                  <label for="revFix" class="block text-xs font-semibold text-slate-700">修正作法</label>
                  <textarea id="revFix" rows="2" required placeholder="例：調整 grid gap 為 gap-4 並測試 375px 寬度" class="mt-1 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm text-slate-900"></textarea>
                </div>
                <button type="submit" class="w-full rounded-xl bg-blue-700 px-4 py-2.5 text-sm font-semibold text-white hover:bg-blue-900">
                  加入紀錄
                </button>
              </form>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer class="border-t border-slate-200 bg-white py-8">
    <div class="mx-auto flex max-w-7xl flex-col items-start justify-between gap-4 px-4 text-sm text-slate-500 sm:flex-row sm:items-center sm:px-6 lg:px-8">
      <div>
        <span class="font-semibold text-slate-800">色彩研究</span> · 課堂研究基準版（自製 Canvas 與 SVG 素材）
      </div>
      <div class="flex flex-wrap items-center gap-4 font-mono text-xs">
        <a href="#hero" class="hover:text-blue-700">主視覺</a>
        <a href="#theory" class="hover:text-blue-700">主題介紹</a>
        <a href="#lab" class="hover:text-blue-700">配色實驗室</a>
        <a href="#cases" class="hover:text-blue-700">心理案例</a>
        <a href="#revisions" class="hover:text-blue-700">修正紀錄</a>
      </div>
    </div>
  </footer>

  <div
    id="toastBanner"
    role="status"
    aria-live="polite"
    class="toast-exit fixed bottom-5 right-5 z-50 rounded-xl border border-slate-800 bg-slate-900 px-4 py-3 text-sm font-medium text-white shadow-lg transition-all duration-200"
  >
    已複製色碼
  </div>

  <script>
    const HARMONY_DATA = [
      { key: 'analogous', title: '類似色', angleLabel: '±30°', sampleHex: '#1D4ED8', desc: '相鄰色相帶來平穩連貫的視覺節奏，適合教材與長文介面。' },
      { key: 'complementary', title: '互補色', angleLabel: '180°', sampleHex: '#1D4ED8', desc: '色相環對向色彩形成強烈對比，適合焦點按鈕與警示提示。' },
      { key: 'triadic', title: '三角配色', angleLabel: '120°', sampleHex: '#2563EB', desc: '三等分色相維持平衡與活力，常見於分類標籤與圖表。' },
      { key: 'split', title: '分裂互補', angleLabel: '150°/210°', sampleHex: '#1E3A8A', desc: '保留對比張力同時降低刺眼感，適合海報與策展主視覺。' }
    ];

    const CASE_STUDIES = [
      {
        id: 'edu-ui',
        category: '教育介面',
        title: '數位教科書章節導覽',
        psych: '冷靜、專注',
        note: '以群青與鈷藍建立階層，搭配紙白底色降低閱讀疲勞。',
        colors: ['#1E3A8A', '#1D4ED8', '#DBEAFE', '#FBFBF9', '#0F172A']
      },
      {
        id: 'brand-id',
        category: '品牌識別',
        title: '當代設計檔案館識別',
        psych: '克制、權威',
        note: '單一主色搭配中性灰階，讓展品與字體成為視覺焦點。',
        colors: ['#0F172A', '#1D4ED8', '#E2E8F0', '#F8FAFC', '#B45309']
      },
      {
        id: 'data-viz',
        category: '資料視覺化',
        title: '年度能源結構圖表',
        psych: '清晰、客觀',
        note: '透過色相偏移與明度階梯提升圖表辨識度。',
        colors: ['#1D4ED8', '#0D9488', '#D97706', '#64748B', '#0F172A']
      },
      {
        id: 'poster',
        category: '展覽海報',
        title: '「光與物質」聯展主視覺',
        psych: '張力、節奏',
        note: '以分裂互補拉出主標題與展期資訊。',
        colors: ['#1E3A8A', '#EA580C', '#FDE68A', '#111827', '#FBFBF9']
      }
    ];

    const state = {
      baseHex: '#1D4ED8',
      harmonyMode: 'analogous',
      wheelHue: 224,
      wheelSat: 78,
      wheelLight: 52,
      activeCaseFilter: 'all',
      revisions: [
        { id: 1, tag: '導覽列', issue: '手機版選單寬度不足導致連結換行重疊', fix: '改為固定頂部列搭配可收合抽屜，連結加上 whitespace-nowrap。', status: '已驗證' },
        { id: 2, tag: '色相環', issue: '高解析度螢幕下 Canvas 邊緣鋸齒', fix: '依 devicePixelRatio 縮放繪製並支援指標拖曳取樣。', status: '已驗證' },
        { id: 3, tag: '配色實驗室', issue: '淺色票卡上的文字對比不足', fix: '新增 WCAG AA / AAA 對比度檢核卡片與即時比值。', status: '已驗證' }
      ]
    };

    function normalizeHex(input) {
      let clean = (input || '').trim().replace(/^#/, '');
      if (/^[0-9a-fA-F]{3}$/.test(clean)) clean = clean.split('').map(c => c + c).join('');
      return /^[0-9a-fA-F]{6}$/.test(clean) ? '#' + clean.toUpperCase() : null;
    }

    function hexToRgb(hex) {
      const n = normalizeHex(hex) || '#1D4ED8';
      const v = parseInt(n.slice(1), 16);
      return { r: (v >> 16) & 255, g: (v >> 8) & 255, b: v & 255 };
    }

    function rgbToHex(r, g, b) {
      const clamp = v => Math.max(0, Math.min(255, Math.round(v)));
      return '#' + [clamp(r), clamp(g), clamp(b)].map(v => v.toString(16).padStart(2, '0')).join('').toUpperCase();
    }

    function rgbToHsl(r, g, b) {
      r /= 255; g /= 255; b /= 255;
      const max = Math.max(r, g, b), min = Math.min(r, g, b);
      let h = 0, s = 0;
      const l = (max + min) / 2;
      if (max !== min) {
        const d = max - min;
        s = l > 0.5 ? d / (2 - max - min) : d / (max + min);
        if (max === r) h = (g - b) / d + (g < b ? 6 : 0);
        else if (max === g) h = (b - r) / d + 2;
        else h = (r - g) / d + 4;
        h *= 60;
      }
      return { h: Math.round(h), s: Math.round(s * 100), l: Math.round(l * 100) };
    }

    function hslToHex(h, s, l) {
      h = ((h % 360) + 360) % 360;
      s = Math.max(0, Math.min(100, s)) / 100;
      l = Math.max(0, Math.min(100, l)) / 100;
      const c = (1 - Math.abs(2 * l - 1)) * s;
      const x = c * (1 - Math.abs(((h / 60) % 2) - 1));
      const m = l - c / 2;
      let r1 = 0, g1 = 0, b1 = 0;
      if (h < 60) { r1 = c; g1 = x; }
      else if (h < 120) { r1 = x; g1 = c; }
      else if (h < 180) { g1 = c; b1 = x; }
      else if (h < 240) { g1 = x; b1 = c; }
      else if (h < 300) { r1 = x; b1 = c; }
      else { r1 = c; b1 = x; }
      return rgbToHex((r1 + m) * 255, (g1 + m) * 255, (b1 + m) * 255);
    }

    function relativeLuminance(hex) {
      const { r, g, b } = hexToRgb(hex);
      const lin = v => {
        const s = v / 255;
        return s <= 0.03928 ? s / 12.92 : Math.pow((s + 0.055) / 1.055, 2.4);
      };
      return 0.2126 * lin(r) + 0.7152 * lin(g) + 0.0722 * lin(b);
    }

    function contrastRatio(a, b) {
      const l1 = relativeLuminance(a), l2 = relativeLuminance(b);
      return (Math.max(l1, l2) + 0.05) / (Math.min(l1, l2) + 0.05);
    }

    function wcagBadge(ratio) {
      if (ratio >= 7) return { label: 'AAA', cls: 'bg-emerald-100 text-emerald-900 border-emerald-200' };
      if (ratio >= 4.5) return { label: 'AA', cls: 'bg-blue-100 text-blue-900 border-blue-200' };
      if (ratio >= 3) return { label: 'AA 大字', cls: 'bg-amber-100 text-amber-900 border-amber-200' };
      return { label: '未達標', cls: 'bg-rose-100 text-rose-900 border-rose-200' };
    }

    let toastTimer = null;
    function showToast(msg) {
      const el = document.getElementById('toastBanner');
      el.textContent = msg;
      el.classList.remove('toast-exit');
      el.classList.add('toast-enter');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        el.classList.remove('toast-enter');
        el.classList.add('toast-exit');
      }, 2000);
    }

    function copyText(text) {
      try {
        if (navigator.clipboard && window.isSecureContext) {
          navigator.clipboard.writeText(text).catch(() => fallbackCopy(text));
        } else {
          fallbackCopy(text);
        }
      } catch (_) {
        fallbackCopy(text);
      }
      showToast(`已複製 ${text}`);
    }

    function fallbackCopy(text) {
      const ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      document.execCommand('copy');
      document.body.removeChild(ta);
    }

    function initNavigation() {
      const btn = document.getElementById('menuToggleBtn');
      const drawer = document.getElementById('mobileDrawer');
      const openIcon = document.getElementById('menuIconOpen');
      const closeIcon = document.getElementById('menuIconClose');
      const setDrawer = open => {
        drawer.classList.toggle('hidden', !open);
        openIcon.classList.toggle('hidden', open);
        closeIcon.classList.toggle('hidden', !open);
        btn.setAttribute('aria-expanded', String(open));
      };
      btn.addEventListener('click', () => setDrawer(btn.getAttribute('aria-expanded') !== 'true'));
      document.querySelectorAll('.drawer-link').forEach(a => a.addEventListener('click', () => setDrawer(false)));
    }

    function drawColorWheel() {
      const canvas = document.getElementById('colorWheelCanvas');
      const rect = canvas.getBoundingClientRect();
      const size = Math.max(200, Math.round(rect.width || 320));
      const dpr = Math.min(window.devicePixelRatio || 1, 3);
      canvas.width = Math.round(size * dpr);
      canvas.height = Math.round(size * dpr);
      const ctx = canvas.getContext('2d');
      ctx.save();
      ctx.scale(dpr, dpr);

      const cx = size / 2, cy = size / 2;
      const outerR = size / 2 - 6, innerR = outerR * 0.42;

      for (let deg = 0; deg < 360; deg++) {
        const sRad = ((deg - 0.8) * Math.PI) / 180;
        const eRad = ((deg + 0.8) * Math.PI) / 180;
        ctx.beginPath();
        ctx.arc(cx, cy, outerR, sRad, eRad);
        ctx.arc(cx, cy, innerR, eRad, sRad, true);
        ctx.closePath();
        ctx.fillStyle = `hsl(${deg}, ${state.wheelSat}%, ${state.wheelLight}%)`;
        ctx.fill();
      }

      const currentHex = hslToHex(state.wheelHue, state.wheelSat, state.wheelLight);
      ctx.beginPath();
      ctx.arc(cx, cy, innerR - 4, 0, Math.PI * 2);
      ctx.fillStyle = currentHex;
      ctx.fill();
      ctx.lineWidth = 2;
      ctx.strokeStyle = '#FFFFFF';
      ctx.stroke();

      const rad = (state.wheelHue * Math.PI) / 180;
      const midR = (outerR + innerR) / 2;
      ctx.beginPath();
      ctx.arc(cx + Math.cos(rad) * midR, cy + Math.sin(rad) * midR, 8, 0, Math.PI * 2);
      ctx.fillStyle = '#FFFFFF';
      ctx.fill();
      ctx.lineWidth = 2.5;
      ctx.strokeStyle = '#0F172A';
      ctx.stroke();
      ctx.restore();

      document.getElementById('wheelSatValue').textContent = `${state.wheelSat}%`;
      document.getElementById('wheelLightValue').textContent = `${state.wheelLight}%`;
      document.getElementById('wheelSwatch').style.backgroundColor = currentHex;
      document.getElementById('wheelHex').textContent = currentHex;
      document.getElementById('wheelHsl').textContent = `HSL(${state.wheelHue}°, ${state.wheelSat}%, ${state.wheelLight}%)`;
    }

    function initColorWheel() {
      const canvas = document.getElementById('colorWheelCanvas');
      const satRange = document.getElementById('wheelSatRange');
      const lightRange = document.getElementById('wheelLightRange');
      const applyBtn = document.getElementById('applyWheelBtn');
      let dragging = false;

      const updateHue = (x, y) => {
        const rect = canvas.getBoundingClientRect();
        const angle = (Math.atan2(y - (rect.top + rect.height / 2), x - (rect.left + rect.width / 2)) * 180) / Math.PI;
        state.wheelHue = Math.round(((angle % 360) + 360) % 360);
        drawColorWheel();
      };

      canvas.addEventListener('pointerdown', e => {
        dragging = true;
        canvas.setPointerCapture(e.pointerId);
        updateHue(e.clientX, e.clientY);
      });
      canvas.addEventListener('pointermove', e => { if (dragging) updateHue(e.clientX, e.clientY); });
      canvas.addEventListener('pointerup', () => { dragging = false; });

      satRange.addEventListener('input', () => { state.wheelSat = Number(satRange.value); drawColorWheel(); });
      lightRange.addEventListener('input', () => { state.wheelLight = Number(lightRange.value); drawColorWheel(); });
      applyBtn.addEventListener('click', () => {
        applyBaseColorToLab(hslToHex(state.wheelHue, state.wheelSat, state.wheelLight));
        document.getElementById('lab').scrollIntoView({ behavior: 'smooth' });
      });

      window.addEventListener('resize', drawColorWheel);
      drawColorWheel();
    }

    function renderHarmonyCards() {
      const container = document.getElementById('harmonyCards');
      container.innerHTML = HARMONY_DATA.map(item => `
        <article class="flex flex-col justify-between rounded-2xl border border-slate-200 bg-white p-5 shadow-sm">
          <div>
            <div class="flex items-center justify-between gap-2">
              <h3 class="text-base font-bold text-slate-900">${item.title}</h3>
              <span class="rounded-md bg-slate-100 px-2 py-0.5 font-mono text-[11px] text-slate-600">${item.angleLabel}</span>
            </div>
            <p class="mt-2.5 text-sm leading-relaxed text-slate-600">${item.desc}</p>
          </div>
          <div class="mt-4 flex items-center justify-between border-t border-slate-100 pt-3">
            <span class="font-mono text-xs text-slate-500">${item.sampleHex}</span>
            <button type="button" data-mode="${item.key}" data-hex="${item.sampleHex}" class="apply-harmony-btn rounded-lg bg-blue-700 px-3 py-1.5 text-xs font-semibold text-white hover:bg-blue-900">
              套用至實驗室
            </button>
          </div>
        </article>
      `).join('');

      container.querySelectorAll('.apply-harmony-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.harmonyMode = btn.dataset.mode;
          document.getElementById('harmonyModeSelect').value = state.harmonyMode;
          applyBaseColorToLab(btn.dataset.hex);
          document.getElementById('lab').scrollIntoView({ behavior: 'smooth' });
        });
      });
    }

    function generatePalette(hex, mode) {
      const { r, g, b } = hexToRgb(hex);
      const { h, s, l } = rgbToHsl(r, g, b);
      const offsets = mode === 'complementary' ? [0, 180, 180, 0, 0]
        : mode === 'triadic' ? [0, 120, 240, 120, 240]
        : mode === 'split' ? [0, 150, 210, 150, 210]
        : [0, -30, 30, -15, 15];
      const roles = ['基準主色', '輔助色 A', '輔助色 B', '淺色背景', '深色強調'];
      const lAdj = [0, 4, -4, 38, -24];
      const sAdj = [0, -6, -6, -35, 6];
      return roles.map((role, i) => ({ role, hex: hslToHex(h + offsets[i], s + sAdj[i], l + lAdj[i]) }));
    }

    function applyBaseColorToLab(hex) {
      const clean = normalizeHex(hex);
      if (!clean) return;
      state.baseHex = clean;
      document.getElementById('baseColorPicker').value = clean;
      document.getElementById('baseHexInput').value = clean;
      const { r, g, b } = hexToRgb(clean);
      const hsl = rgbToHsl(r, g, b);
      document.getElementById('labMetaInfo').textContent = `RGB(${r}, ${g}, ${b}) · HSL(${hsl.h}°, ${hsl.s}%, ${hsl.l}%)`;

      const swatches = generatePalette(clean, state.harmonyMode);
      const grid = document.getElementById('paletteGrid');
      grid.innerHTML = swatches.map(sw => {
        const textCls = contrastRatio(sw.hex, '#FBFBF9') >= 4.5 ? 'text-[#FBFBF9]' : 'text-slate-900';
        return `
          <div class="overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-sm">
            <button type="button" data-copy="${sw.hex}" class="copy-swatch-btn flex h-32 w-full flex-col justify-between p-4 text-left ${textCls}" style="background-color:${sw.hex}">
              <span class="w-fit rounded-md bg-black/15 px-2 py-0.5 text-[11px] font-medium">${sw.role}</span>
              <span class="font-mono text-sm font-semibold">${sw.hex}</span>
            </button>
            <div class="flex items-center justify-between px-4 py-3 text-xs">
              <span class="font-mono text-slate-600">${sw.hex}</span>
              <button type="button" data-copy="${sw.hex}" class="copy-swatch-btn font-semibold text-blue-700 hover:underline">複製</button>
            </div>
          </div>
        `;
      }).join('');
      grid.querySelectorAll('.copy-swatch-btn').forEach(btn => btn.addEventListener('click', () => copyText(btn.dataset.copy)));

      const rDark = contrastRatio(clean, '#0F172A'), rLight = contrastRatio(clean, '#FBFBF9');
      const bDark = wcagBadge(rDark), bLight = wcagBadge(rLight);
      document.getElementById('contrastResults').innerHTML = `
        <div class="rounded-xl border border-slate-200 p-4" style="background-color:${clean}">
          <div class="flex items-center justify-between gap-2">
            <span class="text-sm font-bold text-[#FBFBF9]">紙白文字 (#FBFBF9)</span>
            <span class="rounded-md border px-2 py-0.5 font-mono text-xs font-semibold ${bLight.cls}">${rLight.toFixed(2)}:1 · ${bLight.label}</span>
          </div>
        </div>
        <div class="rounded-xl border border-slate-200 p-4" style="background-color:${clean}">
          <div class="flex items-center justify-between gap-2">
            <span class="text-sm font-bold text-slate-900">深色墨水 (#0F172A)</span>
            <span class="rounded-md border px-2 py-0.5 font-mono text-xs font-semibold ${bDark.cls}">${rDark.toFixed(2)}:1 · ${bDark.label}</span>
          </div>
        </div>
      `;
    }

    function initLab() {
      const picker = document.getElementById('baseColorPicker');
      const input = document.getElementById('baseHexInput');
      const select = document.getElementById('harmonyModeSelect');
      const randomBtn = document.getElementById('randomPaletteBtn');

      picker.addEventListener('input', () => applyBaseColorToLab(picker.value));
      input.addEventListener('change', () => {
        const clean = normalizeHex(input.value);
        if (clean) applyBaseColorToLab(clean);
        else { showToast('請輸入有效的 HEX 色碼'); input.value = state.baseHex; }
      });
      select.addEventListener('change', () => { state.harmonyMode = select.value; applyBaseColorToLab(state.baseHex); });
      randomBtn.addEventListener('click', () => applyBaseColorToLab(hslToHex(Math.floor(Math.random() * 360), 72, 46)));
      applyBaseColorToLab(state.baseHex);
    }

    function renderCases() {
      const grid = document.getElementById('casesGrid');
      const list = state.activeCaseFilter === 'all' ? CASE_STUDIES : CASE_STUDIES.filter(c => c.category === state.activeCaseFilter);
      grid.innerHTML = list.map(c => `
        <article class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm">
          <div class="flex items-center justify-between gap-2">
            <span class="rounded-md bg-blue-50 px-2.5 py-1 text-xs font-semibold text-blue-800">${c.category}</span>
            <span class="text-xs text-slate-500">心理：${c.psych}</span>
          </div>
          <h3 class="mt-3 text-lg font-bold text-slate-900">${c.title}</h3>
          <p class="mt-2 text-sm text-slate-600">${c.note}</p>
          <div class="mt-4 flex h-10 overflow-hidden rounded-xl border border-slate-200">
            ${c.colors.map(col => `<button type="button" data-copy="${col}" class="case-swatch flex-1" style="background-color:${col}" aria-label="複製 ${col}"></button>`).join('')}
          </div>
          <div class="mt-4 flex items-center justify-between border-t border-slate-100 pt-3 text-xs">
            <span class="font-mono text-slate-500">主色 ${c.colors[1] || c.colors[0]}</span>
            <button type="button" data-hex="${c.colors[1] || c.colors[0]}" class="load-case-btn font-semibold text-blue-700 hover:underline">套用至實驗室 →</button>
          </div>
        </article>
      `).join('');

      grid.querySelectorAll('.case-swatch').forEach(btn => btn.addEventListener('click', () => copyText(btn.dataset.copy)));
      grid.querySelectorAll('.load-case-btn').forEach(btn => btn.addEventListener('click', () => {
        applyBaseColorToLab(btn.dataset.hex);
        document.getElementById('lab').scrollIntoView({ behavior: 'smooth' });
      }));
    }

    function initCaseFilters() {
      const btns = document.querySelectorAll('.case-filter-btn');
      btns.forEach(btn => {
        btn.addEventListener('click', () => {
          state.activeCaseFilter = btn.dataset.filter;
          btns.forEach(b => {
            const active = b.dataset.filter === state.activeCaseFilter;
            b.className = active
              ? 'case-filter-btn rounded-lg bg-blue-700 px-3.5 py-2 text-xs font-semibold text-white'
              : 'case-filter-btn rounded-lg border border-slate-300 bg-white px-3.5 py-2 text-xs font-semibold text-slate-700 hover:border-blue-700 hover:text-blue-700';
          });
          renderCases();
        });
      });
      renderCases();
    }

    function renderRevisions() {
      document.getElementById('revisionList').innerHTML = state.revisions.map(rev => `
        <article class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm">
          <div class="flex items-center justify-between gap-2">
            <div class="flex items-center gap-2">
              <span class="font-mono text-xs font-bold text-blue-700">#${String(rev.id).padStart(2, '0')}</span>
              <span class="rounded-md bg-slate-100 px-2.5 py-0.5 text-xs font-medium text-slate-700">${rev.tag}</span>
            </div>
            <span class="rounded-full bg-emerald-50 px-2.5 py-0.5 text-xs font-semibold text-emerald-800">${rev.status}</span>
          </div>
          <h3 class="mt-2.5 text-sm font-bold text-slate-900 sm:text-base">${rev.issue}</h3>
          <p class="mt-1.5 text-sm text-slate-600">${rev.fix}</p>
        </article>
      `).join('');
    }

    function initRevisionForm() {
      const form = document.getElementById('revisionForm');
      form.addEventListener('submit', e => {
        e.preventDefault();
        const tag = document.getElementById('revTarget').value;
        const issue = document.getElementById('revIssue').value.trim();
        const fix = document.getElementById('revFix').value.trim();
        if (!issue || !fix) return;
        const nextId = state.revisions.length + 1;
        state.revisions.unshift({ id: nextId, tag, issue, fix, status: '已記錄' });
        renderRevisions();
        form.reset();
        showToast(`已新增修正紀錄 #${String(nextId).padStart(2, '0')}`);
      });
      renderRevisions();
    }

    document.addEventListener('DOMContentLoaded', () => {
      initNavigation();
      initColorWheel();
      renderHarmonyCards();
      initLab();
      initCaseFilters();
      initRevisionForm();
    });
  </script>
</body>
</html>
