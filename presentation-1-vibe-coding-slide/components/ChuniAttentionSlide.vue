<script setup lang="ts">
import ChuniModal from './ChuniModal.vue'
import ChuniSliderBar from './ChuniSliderBar.vue'
</script>

<template>
  <div class="chuni-stage" style="background:#ffffff;">
    <div style="position:absolute; inset:0 0 44px; display:flex; flex-direction:column; align-items:center; justify-content:center; gap:20px;">
      <ChuniModal header="ATTENTION" header-variant="magenta" width="560px" show-icons>
        <div style="text-align:center; font-size:13.5px; font-weight:500; line-height:1.75; color:#23252c; padding:12px 16px;">
          このゲームには、画面の点滅やフラッシュ効果などを<br />
          利用した演出が登場します。<br />
          ごくまれに、強い光の刺激や点滅に過敏な人の中には、<br />
          一時的に筋肉のけいれんや意識の喪失などの症状を<br />
          起こす人がいますので、プレイされる前に、<br />
          インストラクション（ゲーム機にある注意書き）の<br />
          内容をご確認ください。
        </div>
      </ChuniModal>

      <div style="position:relative; width:620px; height:36px; display:flex; align-items:center; justify-content:center; background:linear-gradient(90deg, rgba(37,197,217,0) 0%, rgba(37,197,217,0.88) 18%, rgba(37,197,217,0.88) 82%, rgba(37,197,217,0) 100%); color:#fff; font-size:13px; font-weight:700; letter-spacing:0.04em; animation: chuni-fade-in 420ms ease-out 180ms both;">
        <span style="position:absolute; left:36px; top:-18px; background:#fff; border:2px solid #df6c9e; border-radius:4px; padding:2px 8px; color:#e6007e; font-size:10px; font-weight:900; box-shadow:0 3px 8px rgba(0,0,0,0.12);">
          新規 Aime なら 1曲無料!
        </span>
        Aime をタッチするか、スライダーをタッチしてください
      </div>
    </div>

    <ChuniSliderBar preset="touch" />
  </div>
</template>
