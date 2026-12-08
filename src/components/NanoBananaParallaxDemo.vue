<template>
  <div class="nb-demo-shell" :class="[`mode-${mode}`]">
    <div class="nb-toolbar">
      <div class="nb-brand">
        <span class="nb-pulse"></span>
        <span class="nb-title">{{ t.badge }}</span>
      </div>

      <div class="nb-controls">
        <button
          v-for="m in modes"
          :key="m.id"
          type="button"
          class="nb-btn"
          :class="{ active: mode === m.id }"
          :aria-pressed="mode === m.id"
          @click="mode = m.id"
        >
          {{ m.label }}
        </button>
      </div>
    </div>

    <div v-if="mode === 'explode'" class="nb-slider-bar">
      <label class="nb-slider-label" for="z-spread-range">
        {{ t.zSpreadLabel }}: <strong>{{ zSpread }}%</strong>
      </label>
      <input
        id="z-spread-range"
        v-model.number="zSpread"
        type="range"
        min="20"
        max="140"
        class="nb-range"
      />
    </div>

    <div
      ref="stageRef"
      class="nb-stage"
      @mousemove="onPointerMove"
      @mouseleave="onPointerLeave"
      @touchmove.passive="onTouchMove"
      @touchend="onPointerLeave"
    >
      <!-- Dynamic Cursor Spotlight -->
      <div class="nb-spotlight" :style="spotlightStyle"></div>

      <div class="nb-camera" :style="cameraStyle">
        <!-- LAYER 0: Real AI-Generated Rainy Cyberpunk Skyline -->
        <div class="nb-layer nb-layer-0" :style="layerTransform(0.16, -130)">
          <span v-if="mode !== 'parallax'" class="nb-layer-badge">
            {{ mode === 'depth' ? 'Z: 0.10 (Far Background)' : 'Layer 0 · AI Skyline (Z -130px)' }}
          </span>
          <img
            src="/images/parallax-desk/bg-city.jpg"
            alt="Rainy cyberpunk city skyline at night"
            class="nb-bg-img"
            draggable="false"
          />
          <div class="nb-bg-vignette"></div>
        </div>

        <!-- LAYER 1: Window Glass, Condensation & Canvas Rain -->
        <div class="nb-layer nb-layer-1" :style="layerTransform(0.32, -65)">
          <span v-if="mode !== 'parallax'" class="nb-layer-badge">
            {{ mode === 'depth' ? 'Z: 0.35 (Window Plane)' : 'Layer 1 · Glass & Rain (Z -65px)' }}
          </span>
          <canvas ref="rainCanvasRef" class="nb-canvas"></canvas>
          <svg class="nb-svg-layer" viewBox="0 0 1200 675" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
            <defs>
              <linearGradient id="frameGrad" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#1b1829" />
                <stop offset="100%" stop-color="#090710" />
              </linearGradient>
              <linearGradient id="glassTint" x1="0" y1="0" x2="1" y2="1">
                <stop offset="0%" stop-color="rgba(56, 189, 248, 0.08)" />
                <stop offset="50%" stop-color="rgba(255, 255, 255, 0.01)" />
                <stop offset="100%" stop-color="rgba(255, 158, 196, 0.08)" />
              </linearGradient>
            </defs>
            <rect x="60" y="28" width="1080" height="440" rx="14" fill="url(#glassTint)" />
            <rect x="594" y="28" width="10" height="440" fill="url(#frameGrad)" opacity="0.86" />
            <rect x="60" y="275" width="1080" height="7" fill="url(#frameGrad)" opacity="0.78" />
            <path d="M0 0 H1200 V675 H0 Z M68 34 V462 H1132 V34 Z" fill="url(#frameGrad)" fill-rule="evenodd" opacity="0.88" />
            <path d="M68 46 Q 320 88 600 50 T 1132 48" fill="none" stroke="rgba(255,255,255,0.16)" stroke-width="1.3" />
            <g class="fairy-bulbs">
              <circle cx="170" cy="64" r="3.5" fill="#fbcfe8" />
              <circle cx="310" cy="72" r="4" fill="#bae6fd" />
              <circle cx="460" cy="60" r="3.5" fill="#fde68a" />
              <circle cx="620" cy="50" r="4" fill="#fbcfe8" />
              <circle cx="770" cy="62" r="3.5" fill="#bae6fd" />
              <circle cx="920" cy="68" r="4" fill="#fbcfe8" />
              <circle cx="1050" cy="54" r="3.5" fill="#fde68a" />
            </g>
          </svg>
        </div>

        <!-- LAYER 2: Realistic Illustrated Workstation (Dual IDE Monitors, 65% Mechanical Keyboard, Rose-Gold Wine Glass, Anime Cat) -->
        <div class="nb-layer nb-layer-2" :style="layerTransform(0.66, 20)">
          <span v-if="mode !== 'parallax'" class="nb-layer-badge">
            {{ mode === 'depth' ? 'Z: 0.72 (Workstation)' : 'Layer 2 · Cozy Setup (Z +20px)' }}
          </span>
          <svg class="nb-svg-layer" viewBox="0 0 1200 675" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
            <defs>
              <linearGradient id="deskTop" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#191627" />
                <stop offset="50%" stop-color="#110f1c" />
                <stop offset="100%" stop-color="#08060e" />
              </linearGradient>
              <linearGradient id="deskEdge" x1="0" y1="0" x2="1" y2="0">
                <stop offset="0%" stop-color="#ec4899" stop-opacity="0.25" />
                <stop offset="50%" stop-color="#38bdf8" stop-opacity="0.55" />
                <stop offset="100%" stop-color="#ec4899" stop-opacity="0.25" />
              </linearGradient>
              <linearGradient id="matGlow" x1="0" y1="0" x2="1" y2="0">
                <stop offset="0%" stop-color="#ff9ec4" />
                <stop offset="50%" stop-color="#a78bfa" />
                <stop offset="100%" stop-color="#38bdf8" />
              </linearGradient>
              <linearGradient id="screenBg" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#0b1020" />
                <stop offset="100%" stop-color="#13172e" />
              </linearGradient>
              <linearGradient id="kbCase" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#332e4d" />
                <stop offset="100%" stop-color="#1a1729" />
              </linearGradient>
              <linearGradient id="keyDark" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#2d2945" />
                <stop offset="100%" stop-color="#1d1a2f" />
              </linearGradient>
              <linearGradient id="keyPink" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#fbcfe8" />
                <stop offset="100%" stop-color="#f472b6" />
              </linearGradient>
              <!-- Solid Mirror-Polished Rose-Gold Copper Goblet Gradients -->
              <linearGradient id="roseGoldMirror" x1="0" y1="0" x2="1" y2="0.15">
                <stop offset="0%" stop-color="#6b332e" />
                <stop offset="16%" stop-color="#d88c7f" />
                <stop offset="30%" stop-color="#fff4f0" />
                <stop offset="44%" stop-color="#e59f91" />
                <stop offset="62%" stop-color="#8c4740" />
                <stop offset="78%" stop-color="#f7cfc6" />
                <stop offset="90%" stop-color="#c97d71" />
                <stop offset="100%" stop-color="#52231f" />
              </linearGradient>
              <linearGradient id="roseGoldHorizon" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="rgba(255, 245, 242, 0.35)" />
                <stop offset="55%" stop-color="rgba(45, 22, 26, 0.55)" />
                <stop offset="72%" stop-color="rgba(255, 214, 204, 0.85)" />
                <stop offset="100%" stop-color="rgba(120, 58, 52, 0.9)" />
              </linearGradient>
              <linearGradient id="roseGoldStem" x1="0" y1="0" x2="1" y2="0">
                <stop offset="0%" stop-color="#7a3b35" />
                <stop offset="40%" stop-color="#ffece8" />
                <stop offset="75%" stop-color="#c97b6d" />
                <stop offset="100%" stop-color="#5c2824" />
              </linearGradient>
              <!-- Calico Loaf Cat Gradients -->
              <linearGradient id="calicoCream" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#fcf6ee" />
                <stop offset="75%" stop-color="#efe5d8" />
                <stop offset="100%" stop-color="#d6c8ba" />
              </linearGradient>
              <linearGradient id="calicoAmber" x1="0" y1="0" x2="1" y2="1">
                <stop offset="0%" stop-color="#f2b25c" />
                <stop offset="100%" stop-color="#d98b32" />
              </linearGradient>
              <linearGradient id="calicoDark" x1="0" y1="0" x2="1" y2="1">
                <stop offset="0%" stop-color="#5b524d" />
                <stop offset="100%" stop-color="#3f3834" />
              </linearGradient>
              <filter id="softGlow" x="-25%" y="-25%" width="150%" height="150%">
                <feGaussianBlur stdDeviation="8" result="blur" />
                <feMerge>
                  <feMergeNode in="blur" />
                  <feMergeNode in="SourceGraphic" />
                </feMerge>
              </filter>
            </defs>

            <!-- Perspective Desk Surface -->
            <polygon points="30,466 1170,466 1270,675 -70,675" fill="url(#deskTop)" />
            <line x1="30" y1="466" x2="1170" y2="466" stroke="url(#deskEdge)" stroke-width="2.5" />

            <!-- Ambient Desk Bounce Light -->
            <ellipse cx="185" cy="495" rx="110" ry="26" fill="rgba(255, 192, 217, 0.22)" filter="url(#softGlow)" />
            <ellipse cx="535" cy="496" rx="340" ry="34" fill="rgba(56, 189, 248, 0.14)" filter="url(#softGlow)" />
            <ellipse cx="855" cy="492" rx="170" ry="26" fill="rgba(255, 158, 196, 0.16)" filter="url(#softGlow)" />

            <!-- Desk Mat -->
            <polygon points="245,512 910,512 975,650 180,650" fill="#0b0912" stroke="url(#matGlow)" stroke-width="2" opacity="0.95" />

            <!-- ================= MAIN ULTRAWIDE MONITOR (REAL IDE) ================= -->
            <rect x="518" y="422" width="46" height="60" fill="#1e293b" />
            <polygon points="462,480 620,480 634,492 448,492" fill="#334155" />
            <rect x="304" y="198" width="476" height="236" rx="12" fill="#090d16" stroke="#334155" stroke-width="4" />
            <rect x="314" y="208" width="456" height="216" rx="6" fill="url(#screenBg)" />

            <!-- IDE Top Title & Tabs -->
            <rect x="314" y="208" width="456" height="22" fill="#0f172a" />
            <circle cx="326" cy="219" r="3" fill="#fb7185" />
            <circle cx="336" cy="219" r="3" fill="#fbbf24" />
            <circle cx="346" cy="219" r="3" fill="#34d399" />
            <rect x="394" y="210" width="110" height="20" fill="#161f36" />
            <text x="404" y="223" fill="#ff9ec4" font-size="8.5" font-family="monospace">NanoBanana25D.vue</text>
            <text x="516" y="223" fill="#64748b" font-size="8.5" font-family="monospace">global.css</text>

            <!-- IDE Left Activity Bar & Explorer -->
            <rect x="314" y="230" width="84" height="178" fill="#0d1324" />
            <line x1="398" y1="230" x2="398" y2="408" stroke="rgba(255,255,255,0.06)" />
            <text x="322" y="245" fill="#94a3b8" font-size="7.5" font-weight="700" font-family="sans-serif">EXPLORER</text>
            <text x="322" y="260" fill="#38bdf8" font-size="7.5" font-family="monospace">▾ src</text>
            <text x="328" y="273" fill="#cbd5e1" font-size="7.2" font-family="monospace">▾ components</text>
            <text x="334" y="286" fill="#ff9ec4" font-size="7.2" font-family="monospace">NanoBanana.vue</text>
            <text x="334" y="299" fill="#64748b" font-size="7.2" font-family="monospace">BlogNav.astro</text>
            <text x="328" y="312" fill="#cbd5e1" font-size="7.2" font-family="monospace">▾ styles</text>
            <text x="334" y="325" fill="#64748b" font-size="7.2" font-family="monospace">global.css</text>

            <!-- IDE Line Numbers & Real Readable Code -->
            <g font-family="monospace" font-size="8">
              <text x="406" y="248" fill="#475569">1</text>
              <text x="406" y="261" fill="#475569">2</text>
              <text x="406" y="274" fill="#475569">3</text>
              <text x="406" y="287" fill="#475569">4</text>
              <text x="406" y="300" fill="#475569">5</text>
              <text x="406" y="313" fill="#475569">6</text>
              <text x="406" y="326" fill="#475569">7</text>
              <text x="406" y="339" fill="#475569">8</text>
              <text x="406" y="352" fill="#475569">9</text>
              <text x="402" y="365" fill="#475569">10</text>
              <text x="402" y="378" fill="#475569">11</text>
              <text x="402" y="391" fill="#475569">12</text>

              <text x="422" y="248" fill="#c084fc">import</text>
              <text x="456" y="248" fill="#e2e8f0">{ ref, computed } from</text>
              <text x="568" y="248" fill="#34d399">'vue'</text>

              <text x="422" y="261" fill="#c084fc">const</text>
              <text x="450" y="261" fill="#38bdf8">layers</text>
              <text x="484" y="261" fill="#e2e8f0">= [</text>
              <text x="500" y="261" fill="#fde68a">'skyline'</text>
              <text x="546" y="261" fill="#e2e8f0">,</text>
              <text x="554" y="261" fill="#fde68a">'glass'</text>
              <text x="590" y="261" fill="#e2e8f0">,</text>
              <text x="598" y="261" fill="#fde68a">'desk'</text>
              <text x="628" y="261" fill="#e2e8f0">]</text>

              <text x="422" y="287" fill="#c084fc">export function</text>
              <text x="500" y="287" fill="#60a5fa">layerTransform</text>
              <text x="572" y="287" fill="#e2e8f0">(z: number) {</text>

              <text x="434" y="300" fill="#c084fc">const</text>
              <text x="462" y="300" fill="#38bdf8">tx</text>
              <text x="476" y="300" fill="#e2e8f0">= currentX.value * z * 2.1</text>

              <text x="434" y="313" fill="#c084fc">const</text>
              <text x="462" y="313" fill="#38bdf8">ty</text>
              <text x="476" y="313" fill="#e2e8f0">= currentY.value * z * 1.5</text>

              <text x="434" y="326" fill="#c084fc">return</text>
              <text x="468" y="326" fill="#e2e8f0">{ transform:</text>
              <text x="530" y="326" fill="#34d399">`translate3d(${tx}px, ${ty}px, ${z}px)`</text>
              <text x="720" y="326" fill="#e2e8f0">}</text>

              <text x="422" y="339" fill="#e2e8f0">}</text>

              <text x="422" y="365" fill="#64748b">// GPU-composited 60fps spring damping</text>
              <text x="422" y="378" fill="#ff9ec4">requestAnimationFrame</text>
              <text x="528" y="378" fill="#e2e8f0">(lerpCameraStep)</text>
            </g>

            <!-- IDE Minimap -->
            <rect x="742" y="232" width="24" height="172" fill="rgba(255,255,255,0.02)" />
            <rect x="745" y="242" width="14" height="2" fill="#c084fc" opacity="0.5" />
            <rect x="745" y="248" width="18" height="2" fill="#38bdf8" opacity="0.5" />
            <rect x="745" y="254" width="11" height="2" fill="#34d399" opacity="0.5" />
            <rect x="745" y="266" width="16" height="2" fill="#ff9ec4" opacity="0.5" />

            <!-- IDE Bottom Status Bar -->
            <rect x="314" y="408" width="456" height="16" rx="2" fill="#1e1b4b" />
            <text x="322" y="419" fill="#ff9ec4" font-size="7.5" font-family="monospace">⎇ main*  ✓ 0 errors</text>
            <text x="645" y="419" fill="#94a3b8" font-size="7.5" font-family="monospace">Vue 3 · TypeScript · UTF-8</text>

            <!-- ================= VERTICAL SECONDARY IDE + TERMINAL MONITOR ================= -->
            <rect x="838" y="422" width="32" height="58" fill="#1e293b" />
            <polygon points="808,478 900,478 908,488 800,488" fill="#334155" />
            <rect x="794" y="176" width="146" height="258" rx="10" fill="#090d16" stroke="#475569" stroke-width="4" />
            <rect x="802" y="184" width="130" height="242" rx="5" fill="#0b101d" />
            <!-- Top Split: CSS / Config Pane -->
            <rect x="802" y="184" width="130" height="16" fill="#0f172a" />
            <text x="808" y="195" fill="#38bdf8" font-size="7.5" font-family="monospace">parallax.config.ts</text>
            <g font-family="monospace" font-size="7.2">
              <text x="808" y="214" fill="#c084fc">export default</text>
              <text x="872" y="214" fill="#e2e8f0">{</text>
              <text x="814" y="226" fill="#38bdf8">model:</text>
              <text x="844" y="226" fill="#fde68a">'nano-banana-3'</text>
              <text x="814" y="238" fill="#38bdf8">planes:</text>
              <text x="848" y="238" fill="#34d399">4</text>
              <text x="814" y="250" fill="#38bdf8">fps:</text>
              <text x="836" y="250" fill="#34d399">60</text>
              <text x="808" y="262" fill="#e2e8f0">}</text>
            </g>
            <!-- Bottom Split: Live Terminal -->
            <line x1="802" y1="274" x2="932" y2="274" stroke="rgba(255,158,196,0.25)" />
            <text x="808" y="286" fill="#94a3b8" font-size="7" font-weight="700" font-family="sans-serif">TERMINAL · zsh</text>
            <g font-family="monospace" font-size="7.2">
              <text x="808" y="302" fill="#94a3b8">$ npx skills add</text>
              <text x="808" y="314" fill="#ff9ec4">google-gemini/demolab</text>
              <text x="808" y="328" fill="#34d399">✓ nano-banana-parallax</text>
              <text x="808" y="342" fill="#38bdf8">✓ sharp RGBA trim</text>
              <text x="808" y="356" fill="#38bdf8">✓ Playwright WCAG ok</text>
              <text x="808" y="374" fill="#cbd5e1">Local: :4321 ready</text>
              <rect x="808" y="384" width="6" height="9" fill="#ff9ec4" />
            </g>

            <!-- ================= REALISTIC 65% CUSTOM MECHANICAL KEYBOARD ================= -->
            <g transform="translate(345, 534)">
              <!-- Aluminum Beveled Case & Shadow -->
              <polygon points="18,68 332,68 342,76 8,76" fill="rgba(0,0,0,0.55)" />
              <polygon points="18,0 332,0 350,68 0,68" fill="url(#kbCase)" stroke="#a78bfa" stroke-width="1.5" />
              <!-- Subtle Inner Plate -->
              <polygon points="24,6 326,6 340,62 10,62" fill="#12101e" />
              <!-- Row 1: Number Row (15 keys) -->
              <g>
                <rect x="24" y="9" width="17" height="9" rx="1.5" fill="url(#keyPink)" />
                <rect x="44" y="9" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="64" y="9" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="84" y="9" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="104" y="9" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="124" y="9" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="144" y="9" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="164" y="9" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="184" y="9" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="204" y="9" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="224" y="9" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="244" y="9" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="264" y="9" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="284" y="9" width="27" height="9" rx="1.5" fill="#475569" />
                <rect x="314" y="9" width="16" height="9" rx="1.5" fill="url(#keyPink)" />
              </g>
              <!-- Row 2: QWERTY -->
              <g>
                <rect x="21" y="21" width="24" height="9" rx="1.5" fill="#475569" />
                <rect x="48" y="21" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="68" y="21" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="88" y="21" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="108" y="21" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="128" y="21" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="148" y="21" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="168" y="21" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="188" y="21" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="208" y="21" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="228" y="21" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="248" y="21" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="268" y="21" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="288" y="21" width="24" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="315" y="21" width="17" height="9" rx="1.5" fill="#475569" />
              </g>
              <!-- Row 3: Home Row -->
              <g>
                <rect x="18" y="33" width="29" height="9" rx="1.5" fill="#475569" />
                <rect x="50" y="33" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="70" y="33" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="90" y="33" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="110" y="33" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="130" y="33" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="150" y="33" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="170" y="33" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="190" y="33" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="210" y="33" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="230" y="33" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="250" y="33" width="17" height="9" rx="1.5" fill="url(#keyDark)" />
                <rect x="270" y="33" width="43" height="9" rx="1.5" fill="url(#keyPink)" />
                <rect x="316" y="33" width="18" height="9" rx="1.5" fill="#475569" />
              </g>
              <!-- Row 4: Modifiers + Spacebar + Arrows -->
              <g>
                <rect x="14" y="45" width="24" height="10" rx="1.5" fill="#475569" />
                <rect x="41" y="45" width="20" height="10" rx="1.5" fill="#475569" />
                <rect x="64" y="45" width="22" height="10" rx="1.5" fill="url(#keyPink)" />
                <rect x="89" y="45" width="128" height="10" rx="2" fill="url(#keyPink)" />
                <rect x="220" y="45" width="20" height="10" rx="1.5" fill="#475569" />
                <rect x="243" y="45" width="20" height="10" rx="1.5" fill="#475569" />
                <rect x="270" y="45" width="18" height="10" rx="1.5" fill="#38bdf8" />
                <rect x="291" y="45" width="18" height="10" rx="1.5" fill="#38bdf8" />
                <rect x="312" y="45" width="18" height="10" rx="1.5" fill="#38bdf8" />
              </g>
            </g>

            <!-- ================= GIRLY PLEATED ROSE-GOLD DESK LAMP ================= -->
            <g transform="translate(132, 336)">
              <!-- Warm Pink Lamp Glow Pool -->
              <ellipse cx="52" cy="112" rx="68" ry="62" fill="rgba(255, 182, 213, 0.2)" filter="url(#softGlow)" />
              <!-- Desk Shadow & Rose-Gold Base -->
              <ellipse cx="52" cy="156" rx="28" ry="7" fill="rgba(0,0,0,0.48)" />
              <ellipse cx="52" cy="153" rx="24" ry="6" fill="url(#roseGoldStem)" stroke="#f7cfc6" stroke-width="0.8" />
              <!-- Slender Rose-Gold Stand + Pull Chain -->
              <rect x="49" y="84" width="6" height="69" rx="3" fill="url(#roseGoldStem)" />
              <line x1="66" y1="88" x2="66" y2="112" stroke="#f7cfc6" stroke-width="1" />
              <circle cx="66" cy="114" r="2.5" fill="#fbcfe8" />
              <!-- Warm Glowing Bulb Underside -->
              <ellipse cx="52" cy="86" rx="34" ry="8" fill="#fef08a" opacity="0.55" filter="url(#softGlow)" />
              <!-- Scalloped / Pleated Pastel Pink Shade -->
              <path d="M26 36 L 78 36 L 94 86 Q 74 92 52 88 Q 30 92 10 86 Z" fill="#f9a8d4" stroke="#fbcfe8" stroke-width="1.2" />
              <!-- Pleat Ridges -->
              <line x1="36" y1="36" x2="26" y2="88" stroke="#f472b6" stroke-width="1.2" opacity="0.6" />
              <line x1="46" y1="36" x2="43" y2="88" stroke="#fdf2f8" stroke-width="1.2" opacity="0.55" />
              <line x1="58" y1="36" x2="61" y2="88" stroke="#f472b6" stroke-width="1.2" opacity="0.6" />
              <line x1="68" y1="36" x2="78" y2="88" stroke="#fdf2f8" stroke-width="1.2" opacity="0.55" />
              <!-- Top Finial -->
              <circle cx="52" cy="31" r="4" fill="url(#roseGoldStem)" />
            </g>

            <!-- ================= CERAMIC VASE WITH PINK PEONIES & LEAVES ================= -->
            <g transform="translate(952, 355)">
              <!-- Desk Shadow -->
              <ellipse cx="54" cy="146" rx="30" ry="7" fill="rgba(0,0,0,0.48)" />
              <!-- Foliage / Eucalyptus Stems -->
              <path d="M54 88 Q 34 52 24 28" fill="none" stroke="#4ade80" stroke-width="2.2" opacity="0.85" />
              <path d="M54 88 Q 56 44 60 18" fill="none" stroke="#34d399" stroke-width="2.2" opacity="0.85" />
              <path d="M54 88 Q 76 54 86 34" fill="none" stroke="#4ade80" stroke-width="2.2" opacity="0.85" />
              <!-- Leaves -->
              <ellipse cx="32" cy="54" rx="11" ry="5" transform="rotate(-35 32 54)" fill="#22c55e" opacity="0.85" />
              <ellipse cx="76" cy="58" rx="11" ry="5" transform="rotate(32 76 58)" fill="#10b981" opacity="0.85" />
              <ellipse cx="44" cy="36" rx="9" ry="4.5" transform="rotate(20 44 36)" fill="#34d399" opacity="0.8" />
              <!-- Fluffy Pink Peonies & Cream Blossoms -->
              <g>
                <circle cx="24" cy="30" r="13" fill="#f472b6" />
                <circle cx="22" cy="28" r="9" fill="#fbcfe8" />
                <circle cx="25" cy="30" r="4" fill="#fde047" opacity="0.85" />

                <circle cx="60" cy="20" r="15" fill="#ec4899" />
                <circle cx="58" cy="18" r="10.5" fill="#f9a8d4" />
                <circle cx="61" cy="20" r="5" fill="#fff1f2" />

                <circle cx="84" cy="36" r="12" fill="#f9a8d4" />
                <circle cx="83" cy="35" r="8" fill="#fdf2f8" />
                <circle cx="85" cy="36" r="3.5" fill="#fde047" opacity="0.8" />

                <circle cx="48" cy="48" r="10" fill="#fbcfe8" />
                <circle cx="48" cy="48" r="5" fill="#f472b6" />
              </g>
              <!-- Ribbed Pastel Ceramic Vase -->
              <path d="M38 86 L 70 86 C 78 106, 80 132, 70 144 L 38 144 C 28 132, 30 106, 38 86 Z" fill="#fdf2f8" stroke="#f9a8d4" stroke-width="1.5" />
              <line x1="46" y1="88" x2="44" y2="142" stroke="#fbcfe8" stroke-width="1.4" />
              <line x1="54" y1="88" x2="54" y2="142" stroke="#fbcfe8" stroke-width="1.4" />
              <line x1="62" y1="88" x2="64" y2="142" stroke="#fbcfe8" stroke-width="1.4" />
              <!-- Rose-Gold Vase Neck Collar -->
              <rect x="37" y="83" width="34" height="5" rx="2.5" fill="url(#roseGoldStem)" />
            </g>

            <!-- ================= MIRROR-POLISHED ROSE-GOLD WINE GOBLET ================= -->
            <g transform="translate(260, 466)">
              <!-- Soft desk shadow & rose-gold metallic bounce -->
              <ellipse cx="32" cy="116" rx="26" ry="7" fill="rgba(0,0,0,0.55)" />
              <ellipse cx="32" cy="115" rx="22" ry="5.5" fill="rgba(232, 165, 152, 0.25)" />
              <!-- Rose-Gold Base -->
              <ellipse cx="32" cy="112" rx="20" ry="5" fill="url(#roseGoldStem)" stroke="#f7cfc6" stroke-width="0.6" />
              <!-- Slender Mirror Rose-Gold Stem -->
              <rect x="30" y="69" width="4" height="43" rx="1.5" fill="url(#roseGoldStem)" />
              <!-- Solid Opaque Mirror Rose-Gold Bowl (Tulip Silhouette) -->
              <path d="M13 18 C 8 44, 15 69, 32 70 C 49 69, 56 44, 51 18 Z" fill="url(#roseGoldMirror)" />
              <!-- Metallic Horizon Reflection Band -->
              <path d="M13 18 C 8 44, 15 69, 32 70 C 49 69, 56 44, 51 18 Z" fill="url(#roseGoldHorizon)" />
              <!-- Specular Vertical Chrome Highlight -->
              <path d="M21 23 C 19 42, 22 58, 27 64" fill="none" stroke="rgba(255, 248, 245, 0.78)" stroke-width="3.2" stroke-linecap="round" />
              <!-- Dark Metallic Interior Opening at Top -->
              <ellipse cx="32" cy="18" rx="19" ry="4.2" fill="#231215" stroke="#f7cfc6" stroke-width="1.2" />
            </g>

            <!-- ================= SLEEK ERGONOMIC WIRELESS MOUSE ================= -->
            <g transform="translate(716, 548)">
              <!-- Mouse Shadow & Subtle Cyan/Pink Rim Glow -->
              <ellipse cx="20" cy="30" rx="20" ry="28" fill="rgba(0,0,0,0.48)" />
              <ellipse cx="20" cy="28" rx="19" ry="26" fill="rgba(255, 158, 196, 0.14)" />
              <!-- Mouse Shell (Contoured Perspective) -->
              <path d="M20 2 C 33 2, 38 14, 38 30 C 38 45, 31 53, 20 53 C 9 53, 2 45, 2 30 C 2 14, 7 2, 20 2 Z" fill="url(#kbCase)" stroke="#ff9ec4" stroke-width="1.3" />
              <!-- Left/Right Click Split & Center Seam -->
              <path d="M4 22 Q 20 24 36 22" fill="none" stroke="rgba(255,255,255,0.14)" stroke-width="1" />
              <line x1="20" y1="2" x2="20" y2="23" stroke="rgba(255,255,255,0.18)" stroke-width="1" />
              <!-- Glowing RGB Scroll Wheel -->
              <rect x="17.5" y="8" width="5" height="10" rx="2.5" fill="#fbcfe8" stroke="#38bdf8" stroke-width="1" />
              <!-- Subtle Palm Highlight -->
              <path d="M12 36 Q 20 42 28 36" fill="none" stroke="rgba(255, 158, 196, 0.35)" stroke-width="1.5" stroke-linecap="round" />
            </g>

            <!-- ================= CALICO LOAF CAT (COZY ILLUSTRATED STYLE) ================= -->
            <g class="anime-cat" transform="translate(788, 492)">
              <!-- Soft Ground Shadow -->
              <ellipse cx="64" cy="76" rx="60" ry="12" fill="rgba(0,0,0,0.45)" />

              <!-- Curled Body Loaf -->
              <g class="cat-breathe">
                <path d="M24 68 C 16 42, 34 24, 68 22 C 98 20, 114 38, 112 62 C 110 72, 92 74, 62 74 C 36 74, 26 72, 24 68 Z" fill="url(#calicoCream)" stroke="#786b64" stroke-width="1.4" />
                <!-- Amber Shoulder & Hip Patches with Stripes -->
                <path d="M46 25 C 58 22, 70 23, 76 30 C 68 36, 54 36, 46 25 Z" fill="url(#calicoAmber)" />
                <path d="M74 44 C 86 40, 100 44, 102 54 C 94 60, 80 56, 74 44 Z" fill="url(#calicoAmber)" />
                <!-- Charcoal Back Patch with Tabby Stripes -->
                <path d="M76 23 C 94 23, 108 32, 110 44 C 98 48, 82 42, 76 23 Z" fill="url(#calicoDark)" />
                <line x1="86" y1="25" x2="83" y2="35" stroke="#2d2724" stroke-width="2" stroke-linecap="round" opacity="0.55" />
                <line x1="96" y1="28" x2="93" y2="38" stroke="#2d2724" stroke-width="2" stroke-linecap="round" opacity="0.55" />
                <!-- Haunch & Tucked Paws Fold Lines -->
                <path d="M68 42 C 58 50, 58 64, 66 72" fill="none" stroke="#786b64" stroke-width="1.4" stroke-linecap="round" />
                <path d="M26 56 Q 35 61 42 58" fill="none" stroke="#786b64" stroke-width="1.3" stroke-linecap="round" />
                <path d="M38 66 Q 43 60 48 66" fill="none" stroke="#786b64" stroke-width="1.3" stroke-linecap="round" />
              </g>

              <!-- Striped Curled Tail Sweeping Forward -->
              <g class="cat-tail">
                <path d="M108 60 C 118 72, 92 80, 62 77" fill="none" stroke="url(#calicoDark)" stroke-width="10" stroke-linecap="round" />
                <path d="M84 77 C 76 78, 66 78, 60 76" fill="none" stroke="url(#calicoAmber)" stroke-width="9.5" stroke-linecap="round" />
                <path d="M70 77 L 70 73 M 78 78 L 78 74" stroke="#b45309" stroke-width="1.5" stroke-linecap="round" />
              </g>

              <!-- Round Smiling Head -->
              <g>
                <ellipse cx="34" cy="42" rx="22" ry="18" fill="url(#calicoCream)" stroke="#786b64" stroke-width="1.4" />
                <!-- Left Ear & Charcoal Eye Patch -->
                <path d="M14 35 C 12 24, 24 22, 32 28 C 30 38, 22 44, 14 42 Z" fill="url(#calicoDark)" />
                <polygon points="15,28 18,12 29,24" fill="url(#calicoDark)" stroke="#786b64" stroke-width="1.2" />
                <!-- Right Ear & Amber Patch -->
                <path d="M44 26 C 52 28, 56 36, 54 44 C 48 42, 44 34, 44 26 Z" fill="url(#calicoAmber)" />
                <polygon points="39,24 50,12 53,29" fill="url(#calicoAmber)" stroke="#786b64" stroke-width="1.2" />
                <!-- Happy Closed Eyes & ":3" Smile -->
                <path d="M21 40 Q 25 43 29 40" fill="none" stroke="#2d2724" stroke-width="1.8" stroke-linecap="round" />
                <path d="M38 40 Q 42 43 46 40" fill="none" stroke="#2d2724" stroke-width="1.8" stroke-linecap="round" />
                <path d="M30 46 Q 32 49 34 46 Q 36 49 38 46" fill="none" stroke="#2d2724" stroke-width="1.5" stroke-linecap="round" />
                <circle cx="34" cy="44" r="1.4" fill="#2d2724" />
                <!-- Whiskers -->
                <line x1="15" y1="43" x2="5" y2="41" stroke="#9ca3af" stroke-width="1.1" stroke-linecap="round" />
                <line x1="15" y1="46" x2="5" y2="47" stroke="#9ca3af" stroke-width="1.1" stroke-linecap="round" />
                <line x1="53" y1="43" x2="63" y2="41" stroke="#9ca3af" stroke-width="1.1" stroke-linecap="round" />
                <line x1="53" y1="46" x2="63" y2="47" stroke="#9ca3af" stroke-width="1.1" stroke-linecap="round" />
              </g>
            </g>
          </svg>
        </div>

        <!-- LAYER 3: Subtle Foreground Atmospheric Rim-Light & Bokeh Depth Plane (No Falling Petals) -->
        <div class="nb-layer nb-layer-3" :style="layerTransform(1.05, 95)">
          <span v-if="mode !== 'parallax'" class="nb-layer-badge">
            {{ mode === 'depth' ? 'Z: 1.00 (Foreground Atmosphere)' : 'Layer 3 · Rim & Bokeh (Z +95px)' }}
          </span>
          <div class="nb-fg-bokeh b1"></div>
          <div class="nb-fg-bokeh b2"></div>
        </div>
      </div>

    </div>

    <div class="nb-footer">
      <span class="nb-footer-hint">{{ t.hint }}</span>
      <div class="nb-hud">
        <span class="nb-hud-dot"></span>
        <span>{{ mode === 'depth' ? 'Z-DEPTH BUFFER' : '2.5D COMPOSITOR' }}</span>
        <span class="nb-hud-sep">|</span>
        <span>RX {{ (-currentY * 0.4).toFixed(1) }}° · RY {{ (currentX * 0.4).toFixed(1) }}°</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue';

const props = withDefaults(defineProps<{ lang?: string }>(), { lang: 'en' });

type DemoMode = 'parallax' | 'explode' | 'depth';

const copy = {
  en: {
    badge: 'Interactive 2.5D Engine · Cozy Dev Desk (4 Layered Planes)',
    modeParallax: '2.5D Parallax',
    modeExplode: 'Explode Z-Layers',
    modeDepth: 'Depth Map',
    zSpreadLabel: '3D Layer Separation',
    hint: 'Move your cursor across the scene for spring-damped 2.5D depth & rim lighting — or inspect the separated Z-layers and Depth Map.'
  },
  es: {
    badge: 'Motor 2.5D Interactivo · Escritorio Nocturno (4 Planos)',
    modeParallax: 'Parallax 2.5D',
    modeExplode: 'Descomponer Capas Z',
    modeDepth: 'Mapa de Profundidad',
    zSpreadLabel: 'Separación 3D',
    hint: 'Mueve el cursor por la escena para ver el paralaje suave con físicas e iluminación — o inspecciona las capas Z y el Mapa de Profundidad.'
  },
  pt: {
    badge: 'Motor 2.5D Interativo · Setup Noturno (4 Planos)',
    modeParallax: 'Parallax 2.5D',
    modeExplode: 'Explodir Camadas Z',
    modeDepth: 'Mapa de Profundidade',
    zSpreadLabel: 'Separação 3D',
    hint: 'Mova o cursor pela cena para sentir a profundidade 2.5D e iluminação — ou inspecione as camadas Z e o Mapa de Profundidade.'
  }
};

const t = computed(() => copy[props.lang as keyof typeof copy] || copy.en);

const modes = computed<{ id: DemoMode; label: string }[]>(() => [
  { id: 'parallax', label: t.value.modeParallax },
  { id: 'explode', label: t.value.modeExplode },
  { id: 'depth', label: t.value.modeDepth }
]);

const mode = ref<DemoMode>('parallax');
const zSpread = ref(100);
const stageRef = ref<HTMLElement | null>(null);
const rainCanvasRef = ref<HTMLCanvasElement | null>(null);

const targetX = ref(0);
const targetY = ref(0);
const currentX = ref(0);
const currentY = ref(0);
const scrollParallax = ref(0);
const spotlightPctX = ref(50);
const spotlightPctY = ref(50);
const reducedMotion = ref(false);

let rafId = 0;

const spotlightStyle = computed(() => ({
  background: `radial-gradient(420px circle at ${spotlightPctX.value}% ${spotlightPctY.value}%, rgba(255, 158, 196, 0.14), rgba(56, 189, 248, 0.06) 40%, transparent 72%)`
}));

const cameraStyle = computed(() => {
  if (reducedMotion.value) return {};
  if (mode.value === 'explode') {
    return {
      transform: `rotateX(22deg) rotateY(-26deg) scale(0.82)`
    };
  }
  return {
    transform: `rotateX(${(-currentY.value * 0.42).toFixed(2)}deg) rotateY(${(currentX.value * 0.42).toFixed(2)}deg)`
  };
});

function layerTransform(speed: number, zBase: number) {
  if (reducedMotion.value) return {};
  if (mode.value === 'explode') {
    const zVal = zBase * (zSpread.value / 100);
    return {
      transform: `translate3d(0px, 0px, ${zVal.toFixed(1)}px)`
    };
  }
  const tx = currentX.value * speed * 2.1;
  const ty = currentY.value * speed * 1.5 + scrollParallax.value * speed;
  const tz = zBase * 0.32;
  return {
    transform: `translate3d(${tx.toFixed(2)}px, ${ty.toFixed(2)}px, ${tz.toFixed(2)}px)`
  };
}

function onPointerMove(e: MouseEvent) {
  if (reducedMotion.value || !stageRef.value) return;
  const rect = stageRef.value.getBoundingClientRect();
  const nx = ((e.clientX - rect.left) / rect.width) * 2 - 1;
  const ny = ((e.clientY - rect.top) / rect.height) * 2 - 1;
  targetX.value = Math.max(-1, Math.min(1, nx)) * 12;
  targetY.value = Math.max(-1, Math.min(1, ny)) * 12;
  spotlightPctX.value = ((e.clientX - rect.left) / rect.width) * 100;
  spotlightPctY.value = ((e.clientY - rect.top) / rect.height) * 100;
}

function onTouchMove(e: TouchEvent) {
  if (reducedMotion.value || !stageRef.value || !e.touches[0]) return;
  const rect = stageRef.value.getBoundingClientRect();
  const nx = ((e.touches[0].clientX - rect.left) / rect.width) * 2 - 1;
  const ny = ((e.touches[0].clientY - rect.top) / rect.height) * 2 - 1;
  targetX.value = Math.max(-1, Math.min(1, nx)) * 10;
  targetY.value = Math.max(-1, Math.min(1, ny)) * 10;
}

function onPointerLeave() {
  targetX.value = 0;
  targetY.value = 0;
  spotlightPctX.value = 50;
  spotlightPctY.value = 50;
}

function onScroll() {
  if (reducedMotion.value || !stageRef.value) return;
  const rect = stageRef.value.getBoundingClientRect();
  const vc = window.innerHeight / 2;
  const sc = rect.top + rect.height / 2;
  scrollParallax.value = Math.max(-1, Math.min(1, (vc - sc) / window.innerHeight)) * 22;
}

interface Drop { x: number; y: number; len: number; speed: number; alpha: number; }

onMounted(() => {
  reducedMotion.value = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  window.addEventListener('scroll', onScroll, { passive: true });
  onScroll();

  const rainCanvas = rainCanvasRef.value;
  const rCtx = rainCanvas?.getContext('2d');

  const W = 900;
  const H = 506;
  if (rainCanvas) { rainCanvas.width = W; rainCanvas.height = H; }

  const drops: Drop[] = Array.from({ length: 75 }, () => ({
    x: Math.random() * W,
    y: Math.random() * H * 0.72,
    len: 10 + Math.random() * 18,
    speed: 6 + Math.random() * 6,
    alpha: 0.12 + Math.random() * 0.25
  }));

  const tick = () => {
    currentX.value += (targetX.value - currentX.value) * 0.1;
    currentY.value += (targetY.value - currentY.value) * 0.1;

    if (!reducedMotion.value && rCtx) {
      rCtx.clearRect(0, 0, W, H);
      rCtx.lineWidth = 1.1;
      for (const d of drops) {
        rCtx.strokeStyle = `rgba(186, 230, 253, ${d.alpha})`;
        rCtx.beginPath();
        rCtx.moveTo(d.x, d.y);
        rCtx.lineTo(d.x - 3, d.y + d.len);
        rCtx.stroke();
        d.x -= 1.2;
        d.y += d.speed;
        if (d.y > H * 0.72) {
          d.y = -20;
          d.x = Math.random() * (W + 80);
        }
      }
    }

    rafId = requestAnimationFrame(tick);
  };

  rafId = requestAnimationFrame(tick);
});

onUnmounted(() => {
  window.removeEventListener('scroll', onScroll);
  if (rafId) cancelAnimationFrame(rafId);
});
</script>

<style scoped>
.nb-demo-shell {
  background: #090d16;
  border: 1.5px solid rgba(255, 158, 196, 0.35);
  border-radius: 1.15rem;
  overflow: hidden;
  margin: 1.5rem 0;
  box-shadow: 0 24px 55px rgba(0, 0, 0, 0.45);
}

.nb-toolbar {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 0.75rem;
  padding: 0.85rem 1.25rem;
  background: rgba(15, 23, 42, 0.92);
  border-bottom: 1px solid rgba(255, 158, 196, 0.2);
}

.nb-brand {
  display: flex;
  align-items: center;
  gap: 0.55rem;
  color: #ff9ec4;
  font-size: 0.85rem;
  font-weight: 700;
}

.nb-pulse {
  width: 8px;
  height: 8px;
  border-radius: 999px;
  background: #34d399;
  box-shadow: 0 0 10px #34d399;
}

.nb-controls {
  display: flex;
  flex-wrap: wrap;
  gap: 0.45rem;
}

.nb-btn {
  background: rgba(30, 41, 59, 0.85);
  color: #cbd5e1;
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-radius: 0.5rem;
  padding: 0.38rem 0.8rem;
  font-size: 0.78rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.nb-btn:hover {
  border-color: rgba(255, 158, 196, 0.55);
  color: #fff;
}

.nb-btn.active {
  background: #ff9ec4;
  color: #0f172a;
  border-color: #ff9ec4;
}

.nb-slider-bar {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.55rem 1.25rem;
  background: rgba(15, 23, 42, 0.85);
  border-bottom: 1px solid rgba(255, 158, 196, 0.15);
  font-size: 0.8rem;
  color: #cbd5e1;
}

.nb-slider-label strong {
  color: #ff9ec4;
}

.nb-range {
  flex: 1;
  max-width: 240px;
  accent-color: #ff9ec4;
}

.nb-stage {
  position: relative;
  width: 100%;
  aspect-ratio: 16 / 10;
  min-height: 430px;
  perspective: 1100px;
  overflow: hidden;
  background: #060911;
  cursor: crosshair;
  user-select: none;
}

.nb-spotlight {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 15;
  mix-blend-mode: screen;
}

.nb-camera {
  position: relative;
  width: 100%;
  height: 100%;
  transform-style: preserve-3d;
  transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
}

.nb-layer {
  position: absolute;
  inset: -4%;
  transform-style: preserve-3d;
  pointer-events: none;
  will-change: transform;
}

.mode-explode .nb-layer {
  border: 1.5px dashed rgba(255, 158, 196, 0.5);
  border-radius: 0.75rem;
  box-shadow: 0 12px 35px rgba(0, 0, 0, 0.5);
  transition: transform 0.45s cubic-bezier(0.22, 1, 0.36, 1);
}

/* Depth Map Visualization Mode */
.mode-depth .nb-layer-0 { filter: grayscale(1) brightness(0.32) contrast(1.4); }
.mode-depth .nb-layer-1 { filter: grayscale(1) brightness(0.6) contrast(1.5); }
.mode-depth .nb-layer-2 { filter: grayscale(1) brightness(1.05) contrast(1.6) drop-shadow(0 0 12px rgba(56, 189, 248, 0.5)); }
.mode-depth .nb-layer-3 { filter: grayscale(1) brightness(1.45) contrast(1.8); }

.nb-layer-badge {
  position: absolute;
  top: 6%;
  left: 5%;
  background: rgba(9, 13, 22, 0.92);
  color: #ff9ec4;
  border: 1px solid rgba(255, 158, 196, 0.45);
  padding: 0.25rem 0.6rem;
  border-radius: 0.4rem;
  font-size: 0.72rem;
  font-family: ui-monospace, monospace;
  z-index: 30;
}

.nb-bg-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.nb-bg-vignette {
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 50% 45%, transparent 45%, rgba(6, 9, 17, 0.65) 100%);
}

.nb-canvas,
.nb-svg-layer {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}

.fairy-bulbs circle {
  animation: bulbPulse 2.6s ease-in-out infinite alternate;
}
.fairy-bulbs circle:nth-child(even) {
  animation-delay: 1.1s;
}

.cat-breathe {
  transform-box: fill-box;
  transform-origin: center bottom;
  animation: catBreathing 3.6s ease-in-out infinite;
}

.cat-tail {
  transform-box: fill-box;
  transform-origin: left bottom;
  animation: tailSway 4.2s ease-in-out infinite;
}

.nb-fg-bokeh {
  position: absolute;
  border-radius: 999px;
  filter: blur(28px);
  opacity: 0.22;
}

.nb-fg-bokeh.b1 {
  top: 10%;
  left: 8%;
  width: 140px;
  height: 140px;
  background: radial-gradient(circle, #ff9ec4, transparent 70%);
}

.nb-fg-bokeh.b2 {
  bottom: 14%;
  right: 10%;
  width: 160px;
  height: 160px;
  background: radial-gradient(circle, #38bdf8, transparent 70%);
}

.nb-hud {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  background: rgba(9, 13, 22, 0.86);
  border: 1px solid rgba(56, 189, 248, 0.38);
  color: #38bdf8;
  padding: 0.28rem 0.7rem;
  border-radius: 999px;
  font-size: 0.72rem;
  font-family: ui-monospace, monospace;
  flex-shrink: 0;
}

.nb-hud-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #38bdf8;
}

.nb-hud-sep { color: #64748b; }

.nb-footer {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem 1.25rem;
  font-size: 0.84rem;
  color: #94a3b8;
  background: rgba(15, 23, 42, 0.92);
  border-top: 1px solid rgba(255, 255, 255, 0.06);
}

.nb-footer-hint {
  flex: 1;
  min-width: 220px;
}

@keyframes bulbPulse {
  from { opacity: 0.55; }
  to { opacity: 1; }
}

@keyframes catBreathing {
  0%, 100% { transform: scaleY(1); }
  50% { transform: scaleY(1.035); }
}

@keyframes tailSway {
  0%, 100% { transform: rotate(0deg); }
  50% { transform: rotate(6deg); }
}

@media (prefers-reduced-motion: reduce) {
  .fairy-bulbs circle,
  .cat-breathe,
  .cat-tail {
    animation: none;
  }
}
</style>
