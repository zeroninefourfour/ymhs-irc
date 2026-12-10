<script setup lang="ts">
</script>

<template>
  <div class="chuni-stage" style="padding:36px 48px; display:flex; flex-direction:column; justify-content:center; gap:18px;">
    <div style="display:flex; align-items:baseline; justify-content:space-between; border-bottom:3px solid #6e1c23; padding-bottom:8px;">
      <h1 style="font-family:'Noto Sans TC',sans-serif; font-size:32px; font-weight:900; color:#6e1c23; margin:0;">
        CHUNITHM Mate — UI Component &amp; Motion Reference
      </h1>
      <span style="font-size:12px; font-weight:800; color:#5a5d66;">No-Background Pure UI Layer</span>
    </div>

    <div style="display:grid; grid-template-columns:1fr 1fr; gap:18px; font-size:13px;">
      <div class="chuni-modal" style="width:100%;">
        <div class="chuni-modal-header variant-magenta" style="height:28px; font-size:13px;">Vue 3 Components</div>
        <ul style="margin:0; padding-left:18px; line-height:1.75; font-weight:700;">
          <li><code>&lt;ChuniHeader /&gt;</code> — Ticker, title, live countdown, HUD, flipping bonus</li>
          <li><code>&lt;ChuniSliderBar /&gt;</code> — 6 presets for 16-zone touch slider guides</li>
          <li><code>&lt;ChuniModal /&gt;</code> — Double-framed dialog (magenta / gold / navy)</li>
          <li><code>&lt;ChuniLoginBonus /&gt;</code> — Day-1 stamp slam + item reward popups</li>
          <li><code>&lt;ChuniMapSelect /&gt;</code> — Angled tray + staggered list + Area overlay</li>
          <li><code>&lt;ChuniTicketSelect /&gt;</code> — Ticket list + perforation tear-off burst</li>
          <li><code>&lt;ChuniMusicSelect /&gt;</code> — LIFE 10 header + Unlock Challenge carousel</li>
        </ul>
      </div>

      <div class="chuni-modal" style="width:100%;">
        <div class="chuni-modal-header variant-gold" style="height:28px; font-size:13px;">Keyframes &amp; Curves</div>
        <ul style="margin:0; padding-left:18px; line-height:1.75; font-weight:700;">
          <li><code>chuni-modal-in</code> — <code>scale(0.9) → 1</code> (260ms ease-out)</li>
          <li><code>chuni-tray-expand</code> — <code>scale(0.86) → 1</code> (300ms ease-out)</li>
          <li><code>chuni-slider-rise</code> — <code>translateY(100%) → 0</code> (280ms)</li>
          <li><code>chuni-stamp-drop</code> — <code>scale(2.6) → 0.9 → 1</code> overshoot slam</li>
          <li><code>chuni-bonus-flip</code> — 3D <code>rotateX</code> periodic banner flip</li>
          <li><code>chuni-ticket-tear-left/right</code> + <code>chuni-ticket-flash</code></li>
          <li>Set <code>--chuni-stage-bg: transparent</code> in <code>styles/index.css</code> for overlay use</li>
        </ul>
      </div>
    </div>
  </div>
</template>
