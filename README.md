<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dice 語義分群 ( Visual Thesaurus 風格 )</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    /* Custom subtle styling for sliders, scrollbars, and SVG interactions */
    body {
      font-family: "Inter", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", system-ui, -apple-system, sans-serif;
      background-color: #ffffff;
      color: #1f2937;
    }

    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      height: 5px;
      background: #e5e7eb;
      border-radius: 9999px;
      outline: none;
      cursor: pointer;
    }
    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 14px;
      height: 14px;
      border-radius: 9999px;
      background: #2563eb;
      border: 2px solid #ffffff;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.25);
      transition: transform 0.12s ease;
    }
    input[type="range"]::-webkit-slider-thumb:hover {
      transform: scale(1.15);
    }
    input[type="range"]::-moz-range-thumb {
      width: 14px;
      height: 14px;
      border-radius: 9999px;
      background: #2563eb;
      border: 2px solid #ffffff;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.25);
      cursor: pointer;
    }

    .graph-container {
      background-color: #ffffff;
      border: 1px solid #e5e7eb;
      border-radius: 10px;
      overflow: hidden;
      position: relative;
      user-select: none;
      touch-action: none;
    }

    .node-group {
      cursor: grab;
      transition: opacity 0.18s ease;
    }
    .node-group:active,
    .node-group.dragging {
      cursor: grabbing;
    }
    .node-group:hover circle.main-dot {
      filter: brightness(1.08);
      stroke: #111827;
      stroke-width: 1.5;
    }
    .hub-group {
      cursor: grab;
    }
    .hub-group:active,
    .hub-group.dragging {
      cursor: grabbing;
    }
    .hub-group:hover circle.hub-dot {
      stroke: #111827;
      stroke-width: 1.5;
      filter: brightness(1.08);
    }
    .center-node {
      cursor: grab;
    }
    .center-node:active,
    .center-node.dragging {
      cursor: grabbing;
    }
    .branch-highlight {
      stroke-width: 2 !important;
      opacity: 1 !important;
    }
    .node-group.dragging circle.main-dot,
    .hub-group.dragging circle.hub-dot,
    .center-node.dragging circle.center-dot {
      stroke: #111827;
      stroke-width: 2;
      filter: drop-shadow(0 2px 6px rgba(15, 23, 42, 0.25));
    }
    .node-group:hover circle.main-dot {
      filter: brightness(1.08);
      stroke: #111827;
      stroke-width: 1.5;
    }

    .sidebar-word {
      cursor: pointer;
      transition: background-color 0.12s ease, color 0.12s ease;
      border-radius: 4px;
      padding: 1px 4px;
    }
    .sidebar-word:hover {
      background-color: #f3f4f6;
      color: #111827;
    }

    #tooltip {
      pointer-events: none;
      transition: opacity 0.12s ease;
      z-index: 50;
    }

    /* Slim scrollbar for right sidebar */
    .cluster-list::-webkit-scrollbar {
      width: 6px;
    }
    .cluster-list::-webkit-scrollbar-track {
      background: transparent;
    }
    .cluster-list::-webkit-scrollbar-thumb {
      background: #d1d5db;
      border-radius: 9999px;
    }
  </style>
</head>
<body class="min-h-screen bg-white text-gray-800 antialiased">

  <!-- Main Container -->
  <div class="max-w-[1440px] mx-auto px-4 sm:px-6 py-4 sm:py-5 flex flex-col gap-3">

    <!-- Header Row -->
    <header class="flex flex-wrap items-center justify-between gap-3 pb-2 border-b border-gray-100">
      <div class="flex items-center gap-3">
        <h1 class="text-lg sm:text-xl font-semibold tracking-tight text-gray-900">
          Dice 語義分群 <span class="font-normal text-gray-600">( Visual Thesaurus 風格 )</span>
        </h1>
        <span id="dataSourceBadge" class="inline-flex items-center px-2 py-0.5 rounded-full text-xs font-medium bg-blue-50 text-blue-700 border border-blue-100">
          內建示範語料
        </span>
      </div>

      <!-- File Upload Controls -->
      <div class="flex items-center gap-2">
        <label for="fileInput" class="inline-flex items-center gap-1.5 px-3 py-1.5 text-xs sm:text-sm font-medium text-gray-700 bg-white border border-gray-300 rounded-md hover:bg-gray-50 active:bg-gray-100 cursor-pointer transition shadow-sm">
          <svg class="w-4 h-4 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12" />
          </svg>
          上傳 dep.nvar.txt
        </label>
        <input id="fileInput" type="file" accept=".txt,.tsv,.csv" class="hidden" />
        <button id="resetDemoBtn" type="button" class="hidden px-2.5 py-1.5 text-xs sm:text-sm text-gray-600 bg-gray-100 hover:bg-gray-200 rounded-md transition">
          切回示範資料
        </button>
      </div>
    </header>

    <!-- Status / Toast Banner (hidden by default) -->
    <div id="statusBanner" class="hidden px-3 py-2 text-xs sm:text-sm rounded-md border"></div>

    <!-- Query Bar -->
    <section class="flex flex-wrap items-center gap-2.5">
      <div class="flex items-center gap-1.5">
        <input
          id="queryInput"
          type="text"
          value="big"
          placeholder="輸入英文詞彙..."
          autocomplete="off"
          class="w-40 sm:w-52 px-3 py-1.5 text-sm border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500 transition"
        />
        <button
          id="queryBtn"
          type="button"
          class="px-4 py-1.5 text-sm font-medium text-gray-800 bg-gray-100 hover:bg-gray-200 active:bg-gray-300 border border-gray-300 rounded-md transition cursor-pointer"
        >
          查詢
        </button>
      </div>

      <!-- Relation Filter -->
      <select
        id="relFilter"
        aria-label="依存關係篩選"
        class="px-2.5 py-1.5 text-sm border border-gray-300 rounded-md bg-white text-gray-700 focus:outline-none focus:ring-2 focus:ring-blue-500 cursor-pointer"
      >
        <option value="ALL">全部關係</option>
        <option value="N:mod:A">N:mod:A (名詞修飾)</option>
        <option value="V:obj:N">V:obj:N (動賓關係)</option>
        <option value="V:subj:N">V:subj:N (主謂關係)</option>
        <option value="A:mod:A">A:mod:A (副詞修飾)</option>
      </select>

      <!-- Cluster Count Readout -->
      <div id="clusterSummary" class="text-sm text-gray-600 font-medium ml-1">
        「big」：7 群
      </div>

      <!-- Quick Demo Word Chips -->
      <div class="flex items-center gap-1.5 ml-auto flex-wrap text-xs text-gray-500">
        <span>試試：</span>
        <button type="button" class="quick-word px-2 py-0.5 rounded bg-gray-100 hover:bg-blue-50 hover:text-blue-700 transition" data-word="big">big</button>
        <button type="button" class="quick-word px-2 py-0.5 rounded bg-gray-100 hover:bg-blue-50 hover:text-blue-700 transition" data-word="make">make</button>
        <button type="button" class="quick-word px-2 py-0.5 rounded bg-gray-100 hover:bg-blue-50 hover:text-blue-700 transition" data-word="company">company</button>
        <button type="button" class="quick-word px-2 py-0.5 rounded bg-gray-100 hover:bg-blue-50 hover:text-blue-700 transition" data-word="price">price</button>
        <button type="button" class="quick-word px-2 py-0.5 rounded bg-gray-100 hover:bg-blue-50 hover:text-blue-700 transition" data-word="decision">decision</button>
        <button type="button" class="quick-word px-2 py-0.5 rounded bg-gray-100 hover:bg-blue-50 hover:text-blue-700 transition" data-word="agreement">agreement</button>
        <button type="button" class="quick-word px-2 py-0.5 rounded bg-gray-100 hover:bg-blue-50 hover:text-blue-700 transition" data-word="market">market</button>
      </div>
    </section>

    <!-- Sliders Control Row -->
    <section class="flex flex-wrap items-center gap-x-6 gap-y-2 py-1 text-sm text-gray-700">
      <div class="flex items-center gap-2.5">
        <label for="maxCandidates" class="whitespace-nowrap">候選詞數</label>
        <input id="maxCandidates" type="range" min="5" max="50" step="1" value="30" class="w-28 sm:w-32" />
        <span id="maxCandidatesVal" class="w-6 text-right font-medium tabular-nums text-gray-900">30</span>
      </div>

      <div class="flex items-center gap-2.5">
        <label for="diceThreshold" class="whitespace-nowrap">第二次 Dice 門檻</label>
        <input id="diceThreshold" type="range" min="0.01" max="0.50" step="0.01" value="0.10" class="w-28 sm:w-32" />
        <span id="diceThresholdVal" class="w-9 text-right font-medium tabular-nums text-gray-900">0.10</span>
      </div>

      <div class="flex items-center gap-2.5">
        <label for="maxPerCluster" class="whitespace-nowrap">每群最多</label>
        <input id="maxPerCluster" type="range" min="2" max="12" step="1" value="6" class="w-28 sm:w-32" />
        <span id="maxPerClusterVal" class="w-5 text-right font-medium tabular-nums text-gray-900">6</span>
      </div>
    </section>

    <!-- Main 2-Column Layout -->
    <main class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start mt-1">

      <!-- Left: Radial Graph Canvas -->
      <div class="lg:col-span-8 xl:col-span-8 graph-container h-[520px] sm:h-[600px]" id="graphContainer">
        <!-- Zoom/Reset Controls -->
        <div class="absolute top-3 right-3 z-10 flex items-center gap-1 bg-white/90 backdrop-blur border border-gray-200 rounded-md p-1 shadow-sm">
          <button id="zoomInBtn" type="button" title="放大" class="w-7 h-7 flex items-center justify-center rounded hover:bg-gray-100 text-gray-600 text-base leading-none">+</button>
          <button id="zoomOutBtn" type="button" title="縮小" class="w-7 h-7 flex items-center justify-center rounded hover:bg-gray-100 text-gray-600 text-base leading-none">−</button>
          <button id="resetViewBtn" type="button" title="重置視角" class="px-2 h-7 flex items-center justify-center rounded hover:bg-gray-100 text-gray-600 text-xs">重置視角</button>
          <button id="resetLayoutBtn" type="button" title="重置版面" class="px-2 h-7 flex items-center justify-center rounded hover:bg-blue-50 text-blue-600 font-medium text-xs">重置版面</button>
        </div>

        <svg id="graphSvg" class="w-full h-full block" xmlns="http://www.w3.org/2000/svg">
          <g id="viewportGroup"></g>
        </svg>

        <!-- Empty State Overlay -->
        <div id="emptyState" class="hidden absolute inset-0 flex flex-col items-center justify-center text-gray-400 bg-white/95">
          <svg class="w-12 h-12 mb-2 text-gray-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
          </svg>
          <p class="text-sm font-medium text-gray-600">找不到符合條件的搭配詞</p>
          <p class="text-xs text-gray-400 mt-1">請嘗試其他詞彙、調整關係篩選，或調低第二次 Dice 門檻</p>
        </div>

        <!-- Subtle interaction hint -->
        <div class="absolute bottom-2.5 left-3 text-[11px] text-gray-400 pointer-events-none">
          滾輪縮放 · 拖曳空白處平移 · 拖曳節點或分群中心移動分支 · 點擊詞彙重新查詢
        </div>
      </div>

      <!-- Right: Cluster Sidebar List -->
      <aside class="lg:col-span-4 xl:col-span-4 flex flex-col gap-4 max-h-[600px] overflow-y-auto cluster-list pr-1" id="clusterList">
        <!-- Populated dynamically by JS -->
      </aside>

    </main>
  </div>

  <!-- Floating Tooltip -->
  <div id="tooltip" class="fixed opacity-0 bg-gray-900/95 text-white text-xs rounded-lg px-3 py-2 shadow-lg max-w-xs leading-relaxed">
    <div id="tooltipWord" class="font-semibold text-sm mb-0.5"></div>
    <div id="tooltipBody" class="text-gray-200 space-y-0.5"></div>
  </div>

  <script>
    /**
     * Curated Visual Thesaurus-inspired color palette for semantic clusters.
     */
    const CLUSTER_COLORS = [
      '#3b6aa0', // blue
      '#ef8c26', // orange
      '#d94848', // red
      '#4f9a94', // teal
      '#4e9a4c', // green
      '#e5b832', // yellow
      '#8f5c8a', // purple
      '#cf5c88', // pink
      '#5c6bc0', // indigo
      '#7d8f3c'  // olive
    ];

    /**
     * Built-in rich demo dataset for immediate visual exploration.
     * Pre-structured clusters for "big" match Visual Thesaurus style,
     * plus realistic dependency collocation clusters for news/business words.
     */
    const DEMO_PRESETS = {
      big: {
        relations: ['N:mod:A', 'A:mod:A'],
        clusters: [
          [
            { word: 'huge', dice: 0.375, freq: 1420, rel: 'N:mod:A' },
            { word: 'large', dice: 0.340, freq: 1890, rel: 'N:mod:A' },
            { word: 'massive', dice: 0.215, freq: 760, rel: 'N:mod:A' },
            { word: 'vast', dice: 0.076, freq: 310, rel: 'N:mod:A' },
            { word: 'high', dice: 0.055, freq: 940, rel: 'N:mod:A' },
            { word: 'wide', dice: 0.047, freq: 410, rel: 'N:mod:A' }
          ],
          [
            { word: 'major', dice: 0.283, freq: 1580, rel: 'N:mod:A' },
            { word: 'important', dice: 0.073, freq: 890, rel: 'N:mod:A' },
            { word: 'main', dice: 0.051, freq: 520, rel: 'N:mod:A' },
            { word: 'key', dice: 0.038, freq: 640, rel: 'N:mod:A' },
            { word: 'crucial', dice: 0.038, freq: 300, rel: 'N:mod:A' }
          ],
          [
            { word: 'great', dice: 0.184, freq: 1120, rel: 'N:mod:A' },
            { word: 'enormous', dice: 0.158, freq: 490, rel: 'N:mod:A' },
            { word: 'real', dice: 0.132, freq: 680, rel: 'N:mod:A' },
            { word: 'considerable', dice: 0.117, freq: 410, rel: 'N:mod:A' },
            { word: 'tremendous', dice: 0.075, freq: 270, rel: 'N:mod:A' },
            { word: 'deep', dice: 0.043, freq: 390, rel: 'N:mod:A' }
          ],
          [
            { word: 'significant', dice: 0.160, freq: 920, rel: 'N:mod:A' },
            { word: 'substantial', dice: 0.147, freq: 510, rel: 'N:mod:A' },
            { word: 'dramatic', dice: 0.060, freq: 290, rel: 'N:mod:A' },
            { word: 'good', dice: 0.043, freq: 1210, rel: 'N:mod:A' },
            { word: 'strong', dice: 0.042, freq: 740, rel: 'N:mod:A' },
            { word: 'powerful', dice: 0.038, freq: 350, rel: 'N:mod:A' }
          ],
          [
            { word: 'serious', dice: 0.100, freq: 610, rel: 'N:mod:A' },
            { word: 'heavy', dice: 0.063, freq: 470, rel: 'N:mod:A' },
            { word: 'terrible', dice: 0.062, freq: 230, rel: 'N:mod:A' },
            { word: 'severe', dice: 0.053, freq: 320, rel: 'N:mod:A' }
          ],
          [
            { word: 'generous', dice: 0.047, freq: 190, rel: 'N:mod:A' },
            { word: 'hearty', dice: 0.044, freq: 140, rel: 'N:mod:A' }
          ],
          [
            { word: 'special', dice: 0.038, freq: 580, rel: 'N:mod:A' }
          ]
        ]
      },
      make: {
        relations: ['V:obj:N', 'V:subj:N'],
        clusters: [
          [
            { word: 'decision', dice: 0.342, freq: 1650, rel: 'V:obj:N' },
            { word: 'choice', dice: 0.198, freq: 740, rel: 'V:obj:N' },
            { word: 'plan', dice: 0.154, freq: 890, rel: 'V:obj:N' },
            { word: 'move', dice: 0.121, freq: 620, rel: 'V:obj:N' },
            { word: 'change', dice: 0.112, freq: 940, rel: 'V:obj:N' }
          ],
          [
            { word: 'money', dice: 0.275, freq: 1310, rel: 'V:obj:N' },
            { word: 'profit', dice: 0.214, freq: 820, rel: 'V:obj:N' },
            { word: 'payment', dice: 0.168, freq: 510, rel: 'V:obj:N' },
            { word: 'investment', dice: 0.142, freq: 600, rel: 'V:obj:N' }
          ],
          [
            { word: 'statement', dice: 0.228, freq: 780, rel: 'V:obj:N' },
            { word: 'comment', dice: 0.184, freq: 650, rel: 'V:obj:N' },
            { word: 'announcement', dice: 0.149, freq: 490, rel: 'V:obj:N' },
            { word: 'point', dice: 0.118, freq: 870, rel: 'V:obj:N' }
          ],
          [
            { word: 'effort', dice: 0.264, freq: 1120, rel: 'V:obj:N' },
            { word: 'progress', dice: 0.201, freq: 690, rel: 'V:obj:N' },
            { word: 'difference', dice: 0.182, freq: 730, rel: 'V:obj:N' },
            { word: 'attempt', dice: 0.135, freq: 460, rel: 'V:obj:N' }
          ],
          [
            { word: 'deal', dice: 0.175, freq: 920, rel: 'V:obj:N' },
            { word: 'offer', dice: 0.148, freq: 610, rel: 'V:obj:N' },
            { word: 'mistake', dice: 0.132, freq: 540, rel: 'V:obj:N' }
          ]
        ]
      },
      company: {
        relations: ['N:mod:A', 'V:subj:N', 'V:obj:N'],
        clusters: [
          [
            { word: 'firm', dice: 0.312, freq: 1420, rel: 'N:mod:A' },
            { word: 'corporation', dice: 0.245, freq: 780, rel: 'N:mod:A' },
            { word: 'business', dice: 0.210, freq: 1650, rel: 'N:mod:A' },
            { word: 'group', dice: 0.142, freq: 1290, rel: 'N:mod:A' }
          ],
          [
            { word: 'announce', dice: 0.284, freq: 1380, rel: 'V:subj:N' },
            { word: 'report', dice: 0.261, freq: 1240, rel: 'V:subj:N' },
            { word: 'expect', dice: 0.198, freq: 960, rel: 'V:subj:N' },
            { word: 'plan', dice: 0.174, freq: 890, rel: 'V:subj:N' }
          ],
          [
            { word: 'acquire', dice: 0.218, freq: 620, rel: 'V:obj:N' },
            { word: 'buy', dice: 0.184, freq: 870, rel: 'V:obj:N' },
            { word: 'sell', dice: 0.162, freq: 790, rel: 'V:obj:N' },
            { word: 'merge', dice: 0.119, freq: 410, rel: 'V:subj:N' }
          ],
          [
            { word: 'public', dice: 0.165, freq: 950, rel: 'N:mod:A' },
            { word: 'private', dice: 0.158, freq: 720, rel: 'N:mod:A' },
            { word: 'parent', dice: 0.144, freq: 540, rel: 'N:mod:A' },
            { word: 'foreign', dice: 0.121, freq: 610, rel: 'N:mod:A' }
          ],
          [
            { word: 'stock', dice: 0.152, freq: 1080, rel: 'N:mod:A' },
            { word: 'share', dice: 0.139, freq: 990, rel: 'N:mod:A' },
            { word: 'profit', dice: 0.128, freq: 840, rel: 'V:obj:N' }
          ]
        ]
      },
      price: {
        relations: ['N:mod:A', 'V:subj:N', 'V:obj:N'],
        clusters: [
          [
            { word: 'stock', dice: 0.354, freq: 1920, rel: 'N:mod:A' },
            { word: 'share', dice: 0.289, freq: 1480, rel: 'N:mod:A' },
            { word: 'oil', dice: 0.231, freq: 1120, rel: 'N:mod:A' },
            { word: 'gas', dice: 0.165, freq: 640, rel: 'N:mod:A' },
            { word: 'gold', dice: 0.138, freq: 510, rel: 'N:mod:A' }
          ],
          [
            { word: 'rise', dice: 0.278, freq: 1210, rel: 'V:subj:N' },
            { word: 'fall', dice: 0.264, freq: 1140, rel: 'V:subj:N' },
            { word: 'drop', dice: 0.205, freq: 870, rel: 'V:subj:N' },
            { word: 'increase', dice: 0.182, freq: 760, rel: 'V:subj:N' },
            { word: 'surge', dice: 0.141, freq: 490, rel: 'V:subj:N' }
          ],
          [
            { word: 'high', dice: 0.246, freq: 1350, rel: 'N:mod:A' },
            { word: 'low', dice: 0.232, freq: 1220, rel: 'N:mod:A' },
            { word: 'average', dice: 0.175, freq: 690, rel: 'N:mod:A' },
            { word: 'current', dice: 0.149, freq: 580, rel: 'N:mod:A' }
          ],
          [
            { word: 'cut', dice: 0.194, freq: 730, rel: 'V:obj:N' },
            { word: 'raise', dice: 0.181, freq: 680, rel: 'V:obj:N' },
            { word: 'pay', dice: 0.163, freq: 840, rel: 'V:obj:N' },
            { word: 'set', dice: 0.129, freq: 610, rel: 'V:obj:N' }
          ]
        ]
      },
      decision: {
        relations: ['N:mod:A', 'V:obj:N', 'V:subj:N'],
        clusters: [
          [
            { word: 'make', dice: 0.342, freq: 1650, rel: 'V:obj:N' },
            { word: 'reach', dice: 0.215, freq: 680, rel: 'V:obj:N' },
            { word: 'take', dice: 0.148, freq: 790, rel: 'V:obj:N' },
            { word: 'announce', dice: 0.132, freq: 510, rel: 'V:obj:N' }
          ],
          [
            { word: 'final', dice: 0.248, freq: 720, rel: 'N:mod:A' },
            { word: 'important', dice: 0.194, freq: 810, rel: 'N:mod:A' },
            { word: 'difficult', dice: 0.162, freq: 490, rel: 'N:mod:A' },
            { word: 'tough', dice: 0.135, freq: 380, rel: 'N:mod:A' }
          ],
          [
            { word: 'court', dice: 0.221, freq: 860, rel: 'N:mod:A' },
            { word: 'supreme', dice: 0.184, freq: 540, rel: 'N:mod:A' },
            { word: 'judge', dice: 0.147, freq: 430, rel: 'N:mod:A' },
            { word: 'appeal', dice: 0.126, freq: 360, rel: 'V:obj:N' }
          ],
          [
            { word: 'reverse', dice: 0.154, freq: 310, rel: 'V:obj:N' },
            { word: 'overturn', dice: 0.141, freq: 270, rel: 'V:obj:N' },
            { word: 'uphold', dice: 0.122, freq: 240, rel: 'V:obj:N' }
          ]
        ]
      },
      agreement: {
        relations: ['N:mod:A', 'V:obj:N'],
        clusters: [
          [
            { word: 'reach', dice: 0.368, freq: 1420, rel: 'V:obj:N' },
            { word: 'sign', dice: 0.294, freq: 1080, rel: 'V:obj:N' },
            { word: 'enter', dice: 0.182, freq: 540, rel: 'V:obj:N' },
            { word: 'approve', dice: 0.154, freq: 490, rel: 'V:obj:N' }
          ],
          [
            { word: 'definitive', dice: 0.241, freq: 520, rel: 'N:mod:A' },
            { word: 'final', dice: 0.189, freq: 610, rel: 'N:mod:A' },
            { word: 'preliminary', dice: 0.165, freq: 340, rel: 'N:mod:A' },
            { word: 'tentative', dice: 0.151, freq: 290, rel: 'N:mod:A' }
          ],
          [
            { word: 'trade', dice: 0.228, freq: 890, rel: 'N:mod:A' },
            { word: 'peace', dice: 0.194, freq: 720, rel: 'N:mod:A' },
            { word: 'merger', dice: 0.172, freq: 560, rel: 'N:mod:A' },
            { word: 'license', dice: 0.138, freq: 410, rel: 'N:mod:A' }
          ],
          [
            { word: 'violate', dice: 0.146, freq: 280, rel: 'V:obj:N' },
            { word: 'breach', dice: 0.129, freq: 220, rel: 'V:obj:N' },
            { word: 'terminate', dice: 0.118, freq: 210, rel: 'V:obj:N' }
          ]
        ]
      },
      market: {
        relations: ['N:mod:A', 'V:subj:N', 'V:obj:N'],
        clusters: [
          [
            { word: 'stock', dice: 0.382, freq: 2140, rel: 'N:mod:A' },
            { word: 'financial', dice: 0.254, freq: 1180, rel: 'N:mod:A' },
            { word: 'bond', dice: 0.212, freq: 920, rel: 'N:mod:A' },
            { word: 'equity', dice: 0.164, freq: 630, rel: 'N:mod:A' }
          ],
          [
            { word: 'global', dice: 0.231, freq: 980, rel: 'N:mod:A' },
            { word: 'domestic', dice: 0.184, freq: 720, rel: 'N:mod:A' },
            { word: 'foreign', dice: 0.168, freq: 690, rel: 'N:mod:A' },
            { word: 'emerging', dice: 0.152, freq: 510, rel: 'N:mod:A' }
          ],
          [
            { word: 'react', dice: 0.205, freq: 640, rel: 'V:subj:N' },
            { word: 'open', dice: 0.178, freq: 820, rel: 'V:subj:N' },
            { word: 'close', dice: 0.169, freq: 790, rel: 'V:subj:N' },
            { word: 'fall', dice: 0.141, freq: 680, rel: 'V:subj:N' }
          ],
          [
            { word: 'share', dice: 0.264, freq: 1310, rel: 'N:mod:A' },
            { word: 'value', dice: 0.192, freq: 870, rel: 'N:mod:A' },
            { word: 'cap', dice: 0.158, freq: 540, rel: 'N:mod:A' }
          ]
        ]
      }
    };

    // Application state
    const state = {
      usingUploadedData: false,
      wordTotals: new Map(),      // word -> total freq
      adj: new Map(),             // word -> Map(neighbor -> { freq, rels: Map(rel -> freq) })
      currentWord: 'big',
      relFilter: 'ALL',
      maxCandidates: 30,
      diceThreshold: 0.10,
      maxPerCluster: 6,
      zoom: 1,
      panX: 0,
      panY: 0,
      isPanning: false,
      startX: 0,
      startY: 0,
      currentClusters: [],
      layout: null,               // { center, hubs: [] } for draggable positions
      drag: null                  // active node/branch drag state
    };

    // DOM references
    const fileInput = document.getElementById('fileInput');
    const resetDemoBtn = document.getElementById('resetDemoBtn');
    const dataSourceBadge = document.getElementById('dataSourceBadge');
    const statusBanner = document.getElementById('statusBanner');
    const queryInput = document.getElementById('queryInput');
    const queryBtn = document.getElementById('queryBtn');
    const relFilter = document.getElementById('relFilter');
    const clusterSummary = document.getElementById('clusterSummary');
    const maxCandidatesInput = document.getElementById('maxCandidates');
    const maxCandidatesVal = document.getElementById('maxCandidatesVal');
    const diceThresholdInput = document.getElementById('diceThreshold');
    const diceThresholdVal = document.getElementById('diceThresholdVal');
    const maxPerClusterInput = document.getElementById('maxPerCluster');
    const maxPerClusterVal = document.getElementById('maxPerClusterVal');
    const graphContainer = document.getElementById('graphContainer');
    const graphSvg = document.getElementById('graphSvg');
    const viewportGroup = document.getElementById('viewportGroup');
    const clusterList = document.getElementById('clusterList');
    const emptyState = document.getElementById('emptyState');
    const tooltip = document.getElementById('tooltip');
    const tooltipWord = document.getElementById('tooltipWord');
    const tooltipBody = document.getElementById('tooltipBody');

    /**
     * Render the radial Visual Thesaurus-style SVG graph with draggable
     * center root, cluster hub branches, and individual leaf word nodes.
     */
    function renderGraph(centerWord, clusters) {
      const rect = graphContainer.getBoundingClientRect();
      const width = Math.max(rect.width, 320);
      const height = Math.max(rect.height, 400);
      const cx = width / 2;
      const cy = height / 2;

      graphSvg.setAttribute('viewBox', `0 0 ${width} ${height}`);
      viewportGroup.innerHTML = '';

      if (!clusters || clusters.length === 0) {
        state.layout = null;
        emptyState.classList.remove('hidden');
        return;
      }
      emptyState.classList.add('hidden');

      applyTransform();

      const ns = 'http://www.w3.org/2000/svg';
      const createEl = (tag, attrs = {}) => {
        const el = document.createElementNS(ns, tag);
        for (const [k, v] of Object.entries(attrs)) {
          el.setAttribute(k, v);
        }
        return el;
      };

      const linksLayer = createEl('g', { class: 'links-layer' });
      const nodesLayer = createEl('g', { class: 'nodes-layer' });
      viewportGroup.appendChild(linksLayer);
      viewportGroup.appendChild(nodesLayer);

      // Compute default radial layout
      let maxDice = 0.01;
      clusters.forEach(g => g.forEach(item => { if (item.dice > maxDice) maxDice = item.dice; }));

      const baseRadius = Math.min(width, height) * 0.255;
      const numClusters = clusters.length;
      const memberDistBase = Math.min(width, height) * 0.125;

      const layout = {
        center: { x: cx, y: cy, el: null },
        hubs: []
      };
      state.layout = layout;

      /**
       * Helper: convert client pointer coordinates to SVG viewportGroup coordinates.
       */
      function clientToWorld(clientX, clientY) {
        const svgRect = graphSvg.getBoundingClientRect();
        const sx = clientX - svgRect.left;
        const sy = clientY - svgRect.top;
        return {
          x: (sx - state.panX) / state.zoom,
          y: (sy - state.panY) / state.zoom
        };
      }

      /**
       * Helper: update a leaf node's SVG geometry and its link to the hub.
       */
      function updateLeafVisual(leaf, hub) {
        leaf.circle.setAttribute('cx', leaf.x);
        leaf.circle.setAttribute('cy', leaf.y);

        const textAnchor = leaf.x >= layout.center.x - 5 ? 'start' : 'end';
        const labelOffset = leaf.x >= layout.center.x - 5 ? leaf.r + 5 : -(leaf.r + 5);
        leaf.label.setAttribute('x', leaf.x + labelOffset);
        leaf.label.setAttribute('y', leaf.y + 4);
        leaf.label.setAttribute('text-anchor', textAnchor);

        if (leaf.link) {
          leaf.link.setAttribute('x1', hub.x);
          leaf.link.setAttribute('y1', hub.y);
          leaf.link.setAttribute('x2', leaf.x);
          leaf.link.setAttribute('y2', leaf.y);
        }
      }

      /**
       * Helper: update a hub node's SVG geometry, its root link, and all child links.
       */
      function updateHubVisual(hub) {
        if (hub.rootLink) {
          hub.rootLink.setAttribute('x1', layout.center.x);
          hub.rootLink.setAttribute('y1', layout.center.y);
          hub.rootLink.setAttribute('x2', hub.x);
          hub.rootLink.setAttribute('y2', hub.y);
        }
        if (hub.dot) {
          hub.dot.setAttribute('cx', hub.x);
          hub.dot.setAttribute('cy', hub.y);
        }
        hub.leaves.forEach(leaf => updateLeafVisual(leaf, hub));
      }

      /**
       * Helper: attach pointer dragging to any node element.
       */
      function startNodeDrag(e, dragConfig) {
        if (e.button !== undefined && e.button !== 0) return;
        e.stopPropagation();
        hideTooltip();
        const pt = clientToWorld(e.clientX, e.clientY);
        state.drag = {
          ...dragConfig,
          startWorldX: pt.x,
          startWorldY: pt.y,
          startClientX: e.clientX,
          startClientY: e.clientY,
          moved: false
        };
        if (dragConfig.el) dragConfig.el.classList.add('dragging');
        if (dragConfig.highlightLines) {
          dragConfig.highlightLines.forEach(l => l.classList.add('branch-highlight'));
        }
        if (e.currentTarget.setPointerCapture && e.pointerId !== undefined) {
          try { e.currentTarget.setPointerCapture(e.pointerId); } catch (_) {}
        }
      }

      // Build clusters
      clusters.forEach((group, cIdx) => {
        const color = CLUSTER_COLORS[cIdx % CLUSTER_COLORS.length];
        const angleOffset = -Math.PI / 2 + (cIdx * 2 * Math.PI) / numClusters;

        const hubDist = group.length === 1
          ? baseRadius * 0.92
          : baseRadius * (0.78 + (cIdx % 2 === 0 ? 0.05 : -0.05));

        const hubX = cx + Math.cos(angleOffset) * hubDist;
        const hubY = cy + Math.sin(angleOffset) * hubDist;

        // Line from center to cluster hub
        const rootLink = createEl('line', {
          x1: cx, y1: cy, x2: hubX, y2: hubY,
          stroke: '#94a3b8', 'stroke-width': 1.15, opacity: 0.85
        });
        linksLayer.appendChild(rootLink);

        const hub = {
          x: hubX,
          y: hubY,
          rootLink,
          dot: null,
          leaves: [],
          color
        };
        layout.hubs.push(hub);

        if (group.length > 1) {
          const hubG = createEl('g', { class: 'hub-group' });
          const hubDot = createEl('circle', {
            cx: hubX, cy: hubY, r: 6,
            fill: color, opacity: 0.95, class: 'hub-dot'
          });
          hubG.appendChild(hubDot);
          hub.dot = hubDot;

          hubG.addEventListener('pointerdown', (e) => {
            const lines = [hub.rootLink, ...hub.leaves.map(l => l.link).filter(Boolean)];
            startNodeDrag(e, {
              type: 'hub',
              hub,
              el: hubG,
              highlightLines: lines,
              origHubX: hub.x,
              origHubY: hub.y,
              origLeaves: hub.leaves.map(l => ({ x: l.x, y: l.y }))
            });
          });

          nodesLayer.appendChild(hubG);
        }

        const spread = Math.min(Math.PI * 0.95, Math.max(0.55, (2 * Math.PI) / Math.max(numClusters, 3) * 1.15));

        group.forEach((item, mIdx) => {
          let mx, my;
          let leafLink = null;
          if (group.length === 1) {
            mx = hubX;
            my = hubY;
          } else {
            const frac = (mIdx / (group.length - 1)) - 0.5;
            const mAngle = angleOffset + frac * spread * 1.35;
            const dist = memberDistBase + (mIdx % 2 === 0 ? 12 : -8);
            mx = hubX + Math.cos(mAngle) * dist;
            my = hubY + Math.sin(mAngle) * dist;

            leafLink = createEl('line', {
              x1: hubX, y1: hubY, x2: mx, y2: my,
              stroke: '#94a3b8', 'stroke-width': 0.95, opacity: 0.78
            });
            linksLayer.appendChild(leafLink);
          }

          const norm = Math.sqrt(Math.max(item.dice, 0) / maxDice);
          const r = 4.5 + norm * 6.5;

          const nodeG = createEl('g', { class: 'node-group' });
          const circle = createEl('circle', {
            cx: mx, cy: my, r: r.toFixed(1),
            fill: color, class: 'main-dot'
          });
          nodeG.appendChild(circle);

          const textAnchor = mx >= cx - 5 ? 'start' : 'end';
          const labelOffset = mx >= cx - 5 ? r + 5 : -(r + 5);
          const label = createEl('text', {
            x: mx + labelOffset,
            y: my + 4,
            'text-anchor': textAnchor,
            fill: '#334155',
            'font-size': '12.5px',
            'font-weight': '400'
          });
          label.textContent = item.word;
          nodeG.appendChild(label);

          const leaf = {
            word: item.word,
            x: mx,
            y: my,
            r,
            circle,
            label,
            link: leafLink
          };
          hub.leaves.push(leaf);

          // Hover Tooltip (suppressed while dragging)
          nodeG.addEventListener('pointerenter', (e) => {
            if (!state.drag) showTooltip(e, item, color);
          });
          nodeG.addEventListener('pointermove', (e) => {
            if (!state.drag) moveTooltip(e);
          });
          nodeG.addEventListener('pointerleave', hideTooltip);

          // Dragging leaf (or single-word branch)
          nodeG.addEventListener('pointerdown', (e) => {
            const isSingle = group.length === 1;
            const lines = isSingle ? [hub.rootLink] : (leaf.link ? [leaf.link] : []);
            startNodeDrag(e, {
              type: isSingle ? 'single-leaf' : 'leaf',
              hub,
              leaf,
              el: nodeG,
              highlightLines: lines,
              origX: leaf.x,
              origY: leaf.y
            });
          });

          // Clean click vs. drag detection for re-querying
          nodeG.addEventListener('pointerup', (e) => {
            if (state.drag && !state.drag.moved && state.drag.leaf === leaf) {
              e.stopPropagation();
              queryWord(item.word);
            }
          });

          nodesLayer.appendChild(nodeG);
        });
      });

      // Center Node (Query Word) — dragging moves the entire graph
      const centerG = createEl('g', { class: 'center-node' });
      const centerDot = createEl('circle', {
        cx, cy, r: 10, fill: '#1e293b', class: 'center-dot'
      });
      centerG.appendChild(centerDot);
      const centerText = createEl('text', {
        x: cx + 14, y: cy + 4,
        fill: '#0f172a', 'font-size': '13.5px', 'font-weight': '600'
      });
      centerText.textContent = centerWord;
      centerG.appendChild(centerText);

      layout.center.el = centerG;
      layout.center.dot = centerDot;
      layout.center.text = centerText;

      centerG.addEventListener('pointerdown', (e) => {
        startNodeDrag(e, {
          type: 'center',
          el: centerG,
          origCenterX: layout.center.x,
          origCenterY: layout.center.y,
          origHubs: layout.hubs.map(h => ({
            x: h.x,
            y: h.y,
            leaves: h.leaves.map(l => ({ x: l.x, y: l.y }))
          }))
        });
      });

      nodesLayer.appendChild(centerG);

      // Attach shared pointer move/up handlers on window (bound once via guard)
      if (!window._graphDragBound) {
        window._graphDragBound = true;

        window.addEventListener('pointermove', (e) => {
          if (!state.drag || !state.layout) return;
          const d = state.drag;
          const dist = Math.hypot(e.clientX - d.startClientX, e.clientY - d.startClientY);
          if (dist > 4) d.moved = true;

          const svgRect = graphSvg.getBoundingClientRect();
          const wx = (e.clientX - svgRect.left - state.panX) / state.zoom;
          const wy = (e.clientY - svgRect.top - state.panY) / state.zoom;
          const dx = wx - d.startWorldX;
          const dy = wy - d.startWorldY;

          if (d.type === 'hub') {
            d.hub.x = d.origHubX + dx;
            d.hub.y = d.origHubY + dy;
            d.hub.leaves.forEach((leaf, i) => {
              leaf.x = d.origLeaves[i].x + dx;
              leaf.y = d.origLeaves[i].y + dy;
            });
            updateHubVisual(d.hub);
          } else if (d.type === 'leaf') {
            d.leaf.x = d.origX + dx;
            d.leaf.y = d.origY + dy;
            updateLeafVisual(d.leaf, d.hub);
          } else if (d.type === 'single-leaf') {
            d.leaf.x = d.origX + dx;
            d.leaf.y = d.origY + dy;
            d.hub.x = d.leaf.x;
            d.hub.y = d.leaf.y;
            updateHubVisual(d.hub);
          } else if (d.type === 'center') {
            const c = state.layout.center;
            c.x = d.origCenterX + dx;
            c.y = d.origCenterY + dy;
            c.dot.setAttribute('cx', c.x);
            c.dot.setAttribute('cy', c.y);
            c.text.setAttribute('x', c.x + 14);
            c.text.setAttribute('y', c.y + 4);

            state.layout.hubs.forEach((h, hIdx) => {
              h.x = d.origHubs[hIdx].x + dx;
              h.y = d.origHubs[hIdx].y + dy;
              h.leaves.forEach((l, lIdx) => {
                l.x = d.origHubs[hIdx].leaves[lIdx].x + dx;
                l.y = d.origHubs[hIdx].leaves[lIdx].y + dy;
              });
              updateHubVisual(h);
            });
          }
        });

        window.addEventListener('pointerup', () => {
          if (!state.drag) return;
          if (state.drag.el) state.drag.el.classList.remove('dragging');
          if (state.drag.highlightLines) {
            state.drag.highlightLines.forEach(l => l.classList.remove('branch-highlight'));
          }
          state.drag = null;
        });
      }
    }

    function hideBanner() {
      statusBanner.classList.add('hidden');
    }

    /**
     * Add an undirected weighted edge between w1 and w2 with relation tracking.
     */
    function addEdge(adj, w1, w2, rel, freq) {
      if (!adj.has(w1)) adj.set(w1, new Map());
      const map = adj.get(w1);
      if (!map.has(w2)) {
        map.set(w2, { freq: 0, rels: new Map() });
      }
      const entry = map.get(w2);
      entry.freq += freq;
      entry.rels.set(rel, (entry.rels.get(rel) || 0) + freq);
    }

    /**
     * Parse uploaded dep.nvar.txt file supporting tab or whitespace separation.
     * Normalizes words to lowercase and skips malformed lines.
     */
    function parseCorpusText(text) {
      const lines = text.split(/\r?\n/);
      const wordTotals = new Map();
      const adj = new Map();
      let validRows = 0;

      for (let i = 0; i < lines.length; i++) {
        const line = lines[i].trim();
        if (!line) continue;

        let parts = line.split('\t');
        if (parts.length < 4) {
          parts = line.split(/\s+/);
        }
        if (parts.length < 4) continue;

        const w1 = parts[0].trim().toLowerCase();
        const rel = parts[1].trim();
        const w2 = parts[2].trim().toLowerCase();
        const freq = parseFloat(parts[3]);

        if (!w1 || !w2 || !rel || !Number.isFinite(freq) || freq <= 0) continue;
        if (w1 === w2) continue;

        wordTotals.set(w1, (wordTotals.get(w1) || 0) + freq);
        wordTotals.set(w2, (wordTotals.get(w2) || 0) + freq);

        addEdge(adj, w1, w2, rel, freq);
        addEdge(adj, w2, w1, rel, freq);
        validRows++;
      }

      return { wordTotals, adj, validRows };
    }

    /**
     * Compute Dice score between two words: 2*f(w1,w2) / (f(w1)+f(w2)).
     */
    function computeDice(freqPair, freqA, freqB) {
      if (freqA + freqB <= 0) return 0;
      return (2 * freqPair) / (freqA + freqB);
    }

    /**
     * Secondary Dice similarity between two candidate words based on shared context collocates.
     */
    function secondaryDice(adj, wA, wB) {
      const mapA = adj.get(wA);
      const mapB = adj.get(wB);
      if (!mapA || !mapB || mapA.size === 0 || mapB.size === 0) return 0;

      let shared = 0;
      const smaller = mapA.size <= mapB.size ? mapA : mapB;
      const larger = mapA.size <= mapB.size ? mapB : mapA;

      for (const key of smaller.keys()) {
        if (larger.has(key)) shared++;
      }
      return (2 * shared) / (mapA.size + mapB.size);
    }

    /**
     * Query clusters from uploaded corpus using Dice ranking + greedy secondary-Dice clustering.
     */
    function getClustersFromUploaded(targetWord) {
      const neighbors = state.adj.get(targetWord);
      if (!neighbors) return [];

      const totalW = state.wordTotals.get(targetWord) || 1;
      const candidates = [];

      for (const [cand, entry] of neighbors.entries()) {
        let relFreq = entry.freq;
        let topRel = '';
        let topRelFreq = -1;

        if (state.relFilter !== 'ALL') {
          relFreq = entry.rels.get(state.relFilter) || 0;
          if (relFreq <= 0) continue;
          topRel = state.relFilter;
        } else {
          for (const [r, f] of entry.rels.entries()) {
            if (f > topRelFreq) {
              topRelFreq = f;
              topRel = r;
            }
          }
        }

        const totalC = state.wordTotals.get(cand) || 1;
        const dice = computeDice(relFreq, totalW, totalC);
        candidates.push({
          word: cand,
          dice,
          freq: relFreq,
          rel: topRel,
          rels: Array.from(entry.rels.keys())
        });
      }

      candidates.sort((a, b) => b.dice - a.dice || b.freq - a.freq);
      const topCandidates = candidates.slice(0, state.maxCandidates);

      // Greedy secondary-Dice clustering
      const clusters = [];
      const assigned = new Set();

      for (const seed of topCandidates) {
        if (assigned.has(seed.word)) continue;
        const group = [seed];
        assigned.add(seed.word);

        for (const other of topCandidates) {
          if (group.length >= state.maxPerCluster) break;
          if (assigned.has(other.word)) continue;

          const sim = secondaryDice(state.adj, seed.word, other.word);
          if (sim >= state.diceThreshold) {
            group.push(other);
            assigned.add(other.word);
          }
        }
        clusters.push(group);
      }

      return clusters;
    }

    /**
     * Query clusters from built-in demo dataset, honoring sliders & relation filter.
     */
    function getClustersFromDemo(targetWord) {
      const preset = DEMO_PRESETS[targetWord];
      if (!preset) return [];

      let remaining = state.maxCandidates;
      const result = [];

      // If user drags threshold higher, slightly split smaller groups to simulate live clustering
      for (const rawGroup of preset.clusters) {
        if (remaining <= 0) break;

        let filtered = rawGroup.filter(item =>
          state.relFilter === 'ALL' || item.rel === state.relFilter
        );
        if (filtered.length === 0) continue;

        const limited = filtered.slice(0, Math.min(state.maxPerCluster, remaining));
        remaining -= limited.length;

        if (state.diceThreshold >= 0.25 && limited.length > 3) {
          result.push(limited.slice(0, 3));
          result.push(limited.slice(3));
        } else if (state.diceThreshold >= 0.38 && limited.length > 2) {
          result.push(limited.slice(0, 2));
          result.push(limited.slice(2));
        } else {
          result.push(limited);
        }
      }

      return result;
    }

    /**
     * Render the radial Visual Thesaurus-style SVG graph.
     */
    function renderGraph(centerWord, clusters) {
      const rect = graphContainer.getBoundingClientRect();
      const width = Math.max(rect.width, 320);
      const height = Math.max(rect.height, 400);
      const cx = width / 2;
      const cy = height / 2;

      graphSvg.setAttribute('viewBox', `0 0 ${width} ${height}`);
      viewportGroup.innerHTML = '';

      if (!clusters || clusters.length === 0) {
        emptyState.classList.remove('hidden');
        return;
      }
      emptyState.classList.add('hidden');

      applyTransform();

      const ns = 'http://www.w3.org/2000/svg';
      const createEl = (tag, attrs = {}) => {
        const el = document.createElementNS(ns, tag);
        for (const [k, v] of Object.entries(attrs)) {
          el.setAttribute(k, v);
        }
        return el;
      };

      const linksLayer = createEl('g', { class: 'links-layer' });
      const nodesLayer = createEl('g', { class: 'nodes-layer' });
      viewportGroup.appendChild(linksLayer);
      viewportGroup.appendChild(nodesLayer);

      // Determine global max dice for radius scaling
      let maxDice = 0.01;
      clusters.forEach(g => g.forEach(item => { if (item.dice > maxDice) maxDice = item.dice; }));

      const baseRadius = Math.min(width, height) * 0.255;
      const numClusters = clusters.length;

      // Distribute clusters evenly around the center node
      clusters.forEach((group, cIdx) => {
        const color = CLUSTER_COLORS[cIdx % CLUSTER_COLORS.length];
        const angleOffset = -Math.PI / 2 + (cIdx * 2 * Math.PI) / numClusters;

        // Vary hub distance subtly so labels breathe naturally
        const hubDist = group.length === 1
          ? baseRadius * 0.92
          : baseRadius * (0.78 + (cIdx % 2 === 0 ? 0.05 : -0.05));

        const hubX = cx + Math.cos(angleOffset) * hubDist;
        const hubY = cy + Math.sin(angleOffset) * hubDist;

        // Line from center to cluster hub
        linksLayer.appendChild(createEl('line', {
          x1: cx, y1: cy, x2: hubX, y2: hubY,
          stroke: '#94a3b8', 'stroke-width': 1.15, opacity: 0.85
        }));

        if (group.length > 1) {
          // Draw cluster hub dot
          nodesLayer.appendChild(createEl('circle', {
            cx: hubX, cy: hubY, r: 5.5,
            fill: color, opacity: 0.95
          }));
        }

        // Member nodes radiating outward from the hub
        const spread = Math.min(Math.PI * 0.95, Math.max(0.55, (2 * Math.PI) / Math.max(numClusters, 3) * 1.15));
        const memberDistBase = Math.min(width, height) * 0.125;

        group.forEach((item, mIdx) => {
          let mx, my;
          if (group.length === 1) {
            mx = hubX;
            my = hubY;
          } else {
            const frac = (mIdx / (group.length - 1)) - 0.5;
            const mAngle = angleOffset + frac * spread * 1.35;
            const dist = memberDistBase + (mIdx % 2 === 0 ? 12 : -8);
            mx = hubX + Math.cos(mAngle) * dist;
            my = hubY + Math.sin(mAngle) * dist;

            // Link hub to member
            linksLayer.appendChild(createEl('line', {
              x1: hubX, y1: hubY, x2: mx, y2: my,
              stroke: '#94a3b8', 'stroke-width': 0.95, opacity: 0.78
            }));
          }

          // Radius scaled by Dice score
          const norm = Math.sqrt(Math.max(item.dice, 0) / maxDice);
          const r = 4.5 + norm * 6.5;

          const nodeG = createEl('g', { class: 'node-group' });
          const circle = createEl('circle', {
            cx: mx, cy: my, r: r.toFixed(1),
            fill: color, class: 'main-dot'
          });
          nodeG.appendChild(circle);

          // Label positioning outward from hub
          const textAnchor = mx >= cx - 5 ? 'start' : 'end';
          const labelOffset = mx >= cx - 5 ? r + 5 : -(r + 5);
          const label = createEl('text', {
            x: mx + labelOffset,
            y: my + 4,
            'text-anchor': textAnchor,
            fill: '#334155',
            'font-size': '12.5px',
            'font-weight': '400'
          });
          label.textContent = item.word;
          nodeG.appendChild(label);

          // Hover Tooltip
          nodeG.addEventListener('mouseenter', (e) => showTooltip(e, item, color));
          nodeG.addEventListener('mousemove', moveTooltip);
          nodeG.addEventListener('mouseleave', hideTooltip);

          // Click to re-query
          nodeG.addEventListener('click', (e) => {
            e.stopPropagation();
            queryWord(item.word);
          });

          nodesLayer.appendChild(nodeG);
        });
      });

      // Center Node (Query Word)
      const centerG = createEl('g', { class: 'center-node' });
      centerG.appendChild(createEl('circle', {
        cx, cy, r: 10, fill: '#1e293b'
      }));
      const centerText = createEl('text', {
        x: cx + 14, y: cy + 4,
        fill: '#0f172a', 'font-size': '13.5px', 'font-weight': '600'
      });
      centerText.textContent = centerWord;
      centerG.appendChild(centerText);
      nodesLayer.appendChild(centerG);
    }

    /**
     * Render the right sidebar cluster list with colored left bars and Dice scores.
     */
    function renderSidebar(clusters) {
      clusterList.innerHTML = '';

      if (!clusters || clusters.length === 0) {
        clusterList.innerHTML = `
          <div class="text-sm text-gray-400 py-8 text-center">
            尚無分群資料
          </div>
        `;
        return;
      }

      clusters.forEach((group, idx) => {
        const color = CLUSTER_COLORS[idx % CLUSTER_COLORS.length];
        const block = document.createElement('div');
        block.className = 'pl-3 py-0.5 flex flex-wrap items-baseline gap-x-2.5 gap-y-1';
        block.style.borderLeft = `3.5px solid ${color}`;

        group.forEach(item => {
          const span = document.createElement('span');
          span.className = 'sidebar-word inline-flex items-baseline gap-1 text-[14px] text-gray-800';
          span.innerHTML = `
            <span class="font-normal">${escapeHtml(item.word)}</span>
            <span class="text-[11.5px] text-gray-400 tabular-nums">${item.dice.toFixed(3)}</span>
          `;
          span.title = `點擊查詢「${item.word}」`;
          span.addEventListener('click', () => queryWord(item.word));
          block.appendChild(span);
        });

        clusterList.appendChild(block);
      });
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    /**
     * Tooltip helpers.
     */
    function showTooltip(e, item, color) {
      tooltipWord.textContent = item.word;
      tooltipWord.style.color = color === '#e5b832' ? '#fde047' : '#ffffff';
      const relText = item.rels && item.rels.length > 0 ? item.rels.join(', ') : (item.rel || 'N/A');
      tooltipBody.innerHTML = `
        <div>Dice 分數：<span class="font-medium text-white">${item.dice.toFixed(4)}</span></div>
        <div>共現頻率：<span class="font-medium text-white">${item.freq}</span></div>
        <div>依存關係：<span class="font-medium text-blue-200">${escapeHtml(relText)}</span></div>
      `;
      tooltip.classList.remove('opacity-0');
      moveTooltip(e);
    }

    function moveTooltip(e) {
      const x = e.clientX + 14;
      const y = e.clientY + 14;
      const maxW = window.innerWidth - 200;
      tooltip.style.left = `${Math.min(x, maxW)}px`;
      tooltip.style.top = `${y}px`;
    }

    function hideTooltip() {
      tooltip.classList.add('opacity-0');
    }

    /**
     * SVG Zoom & Pan transform management.
     */
    function applyTransform() {
      viewportGroup.setAttribute('transform', `translate(${state.panX}, ${state.panY}) scale(${state.zoom})`);
    }

    function resetView() {
      state.zoom = 1;
      state.panX = 0;
      state.panY = 0;
      applyTransform();
    }

    /**
     * Main query execution pipeline.
     */
    function queryWord(rawWord) {
      const word = (rawWord || '').trim().toLowerCase();
      if (!word) return;

      state.currentWord = word;
      queryInput.value = word;

      const clusters = state.usingUploadedData
        ? getClustersFromUploaded(word)
        : getClustersFromDemo(word);

      state.currentClusters = clusters;
      clusterSummary.textContent = `「${word}」：${clusters.length} 群`;

      renderGraph(word, clusters);
      renderSidebar(clusters);
    }

    // --- Event Listeners ---

    queryBtn.addEventListener('click', () => {
      resetView();
      queryWord(queryInput.value);
    });

    queryInput.addEventListener('keydown', (e) => {
      if (e.key === 'Enter') {
        resetView();
        queryWord(queryInput.value);
      }
    });

    relFilter.addEventListener('change', () => {
      state.relFilter = relFilter.value;
      queryWord(state.currentWord);
    });

    maxCandidatesInput.addEventListener('input', () => {
      state.maxCandidates = parseInt(maxCandidatesInput.value, 10);
      maxCandidatesVal.textContent = state.maxCandidates;
      queryWord(state.currentWord);
    });

    diceThresholdInput.addEventListener('input', () => {
      state.diceThreshold = parseFloat(diceThresholdInput.value);
      diceThresholdVal.textContent = state.diceThreshold.toFixed(2);
      queryWord(state.currentWord);
    });

    maxPerClusterInput.addEventListener('input', () => {
      state.maxPerCluster = parseInt(maxPerClusterInput.value, 10);
      maxPerClusterVal.textContent = state.maxPerCluster;
      queryWord(state.currentWord);
    });

    document.querySelectorAll('.quick-word').forEach(btn => {
      btn.addEventListener('click', () => {
        resetView();
        queryWord(btn.dataset.word);
      });
    });

    // File Upload Handler
    fileInput.addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (!file) return;

      showBanner(`正在解析 ${file.name} ...`, 'info');
      const reader = new FileReader();
      reader.onload = (ev) => {
        try {
          const text = String(ev.target.result || '');
          const parsed = parseCorpusText(text);

          if (parsed.validRows === 0) {
            showBanner('檔案中沒有找到符合「word1<TAB>rel<TAB>word2<TAB>freq」格式的資料列。', 'error');
            return;
          }

          state.wordTotals = parsed.wordTotals;
          state.adj = parsed.adj;
          state.usingUploadedData = true;

          dataSourceBadge.textContent = `自訂語料：${file.name}`;
          dataSourceBadge.className = 'inline-flex items-center px-2 py-0.5 rounded-full text-xs font-medium bg-emerald-50 text-emerald-700 border border-emerald-100';
          resetDemoBtn.classList.remove('hidden');

          showBanner(`已成功載入 ${parsed.validRows.toLocaleString()} 筆搭配關係，共 ${parsed.wordTotals.size.toLocaleString()} 個詞彙。`, 'success');

          // Pick current word if present, otherwise highest-frequency word
          let nextWord = state.currentWord;
          if (!state.adj.has(nextWord)) {
            let bestFreq = -1;
            for (const [w, f] of state.wordTotals.entries()) {
              if (f > bestFreq) {
                bestFreq = f;
                nextWord = w;
              }
            }
          }
          resetView();
          queryWord(nextWord);
        } catch (err) {
          showBanner(`解析檔案失敗：${err.message}`, 'error');
        }
      };
      reader.readAsText(file, 'utf-8');
    });

    resetDemoBtn.addEventListener('click', () => {
      state.usingUploadedData = false;
      dataSourceBadge.textContent = '內建示範語料';
      dataSourceBadge.className = 'inline-flex items-center px-2 py-0.5 rounded-full text-xs font-medium bg-blue-50 text-blue-700 border border-blue-100';
      resetDemoBtn.classList.add('hidden');
      fileInput.value = '';
      hideBanner();
      resetView();
      queryWord('big');
    });

    // Zoom & Pan interactions
    document.getElementById('zoomInBtn').addEventListener('click', () => {
      state.zoom = Math.min(2.8, state.zoom * 1.2);
      applyTransform();
    });
    document.getElementById('zoomOutBtn').addEventListener('click', () => {
      state.zoom = Math.max(0.45, state.zoom / 1.2);
      applyTransform();
    });
    document.getElementById('resetViewBtn').addEventListener('click', resetView);
    document.getElementById('resetLayoutBtn').addEventListener('click', () => {
      resetView();
      renderGraph(state.currentWord, state.currentClusters);
    });

    graphContainer.addEventListener('wheel', (e) => {
      e.preventDefault();
      const delta = e.deltaY < 0 ? 1.1 : 0.91;
      state.zoom = Math.min(2.8, Math.max(0.45, state.zoom * delta));
      applyTransform();
    }, { passive: false });

    graphContainer.addEventListener('pointerdown', (e) => {
      if (e.target.closest('.node-group') || e.target.closest('.hub-group') || e.target.closest('.center-node')) return;
      state.isPanning = true;
      state.startX = e.clientX - state.panX;
      state.startY = e.clientY - state.panY;
      graphContainer.style.cursor = 'grabbing';
    });

    window.addEventListener('pointermove', (e) => {
      if (!state.isPanning) return;
      state.panX = e.clientX - state.startX;
      state.panY = e.clientY - state.startY;
      applyTransform();
    });

    window.addEventListener('pointerup', () => {
      if (!state.isPanning) return;
      state.isPanning = false;
      graphContainer.style.cursor = 'default';
    });

    // Re-render smoothly on window resize
    window.addEventListener('resize', () => {
      renderGraph(state.currentWord, state.currentClusters);
    });

    // Initialize default view on load
    window.addEventListener('DOMContentLoaded', () => {
      queryWord('big');
    });
  </script>
</body>
</html>
