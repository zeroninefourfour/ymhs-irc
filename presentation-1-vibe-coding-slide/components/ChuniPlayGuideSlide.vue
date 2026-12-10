<script setup lang="ts">
import ChuniHeader from './ChuniHeader.vue'
import ChuniModal from './ChuniModal.vue'
import ChuniSliderBar from './ChuniSliderBar.vue'
</script>

<template>
  <div class="chuni-stage">
    <ChuniHeader title="LOGIN" subtitle="チュウニズムへようこそ！" :time="0" />

    <div style="position:absolute; inset:90px 0 44px; display:flex; align-items:center; justify-content:center;">
      <ChuniModal header="ATTENTION" header-variant="magenta" width="620px" show-icons>
        <div style="display:grid; grid-template-columns:1fr 1fr; gap:18px; padding:8px 10px 6px;">
          <div style="border:1.5px solid #d5d8e0; border-radius:4px; padding:12px; text-align:center; background:#fafbfc;">
            <div style="position:relative; height:140px; background:#5f656e; border-radius:4px; display:flex; align-items:center; justify-content:center; overflow:hidden;">
              <div style="position:absolute; bottom:18px; left:14px; right:14px; height:28px; background:repeating-linear-gradient(90deg, #d8c254 0 18px, #3b3e45 18px 20px); border:2px solid #222; transform:perspective(180px) rotateX(28deg);" />
              <svg width="88" height="88" viewBox="0 0 100 100" style="position:relative; z-index:2; animation: chuni-x-pulse 1.2s ease-in-out infinite;">
                <rect x="10" y="10" width="80" height="80" rx="6" fill="none" stroke="#ff1744" stroke-width="10" />
                <line x1="22" y1="22" x2="78" y2="78" stroke="#ff1744" stroke-width="10" stroke-linecap="round" />
                <line x1="78" y1="22" x2="22" y2="78" stroke="#ff1744" stroke-width="10" stroke-linecap="round" />
              </svg>
            </div>
            <div style="margin-top:10px; font-size:12px; font-weight:500; color:#23252c; line-height:1.45;">
              タッチスライダーを<br />強く叩いたりこすったりしないでください
            </div>
          </div>

          <div style="border:1.5px solid #d5d8e0; border-radius:4px; padding:12px; text-align:center; background:#fafbfc;">
            <div style="position:relative; height:140px; background:#cfdbe2; border-radius:4px; display:flex; align-items:center; justify-content:center; overflow:hidden;">
              <div style="position:absolute; left:24px; bottom:0; width:20px; height:112px; background:#23252c; transform:skewX(-12deg);" />
              <svg width="88" height="88" viewBox="0 0 100 100" style="position:relative; z-index:2; animation: chuni-o-pulse 1.2s ease-in-out infinite;">
                <circle cx="50" cy="50" r="36" fill="none" stroke="#22c55e" stroke-width="12" />
              </svg>
            </div>
            <div style="margin-top:10px; font-size:12px; font-weight:500; color:#23252c; line-height:1.45;">
              センサーから少し離れてプレイしましょう
            </div>
          </div>
        </div>
      </ChuniModal>
    </div>

    <ChuniSliderBar preset="next" />
  </div>
</template>
