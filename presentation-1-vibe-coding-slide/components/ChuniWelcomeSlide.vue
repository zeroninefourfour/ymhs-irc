<script setup lang="ts">
import { ref } from 'vue'
import ChuniHeader from './ChuniHeader.vue'
import ChuniSliderBar from './ChuniSliderBar.vue'

const showPrompt = ref(true)
const onPad = () => {
  showPrompt.value = !showPrompt.value
}
</script>

<template>
  <div class="chuni-stage">
    <ChuniHeader title="LOGIN" subtitle="チュウニズムへようこそ！" :time="29" />

    <div style="position:absolute; inset:96px 0 46px; display:flex; flex-direction:column; align-items:center; justify-content:center; gap:18px;">
      <div style="display:flex; flex-direction:column; align-items:center; gap:12px; animation: chuni-modal-in 620ms var(--chuni-ease-out) both;">
        <!-- 1:1 Swallowtail Ribbon + Gift NEW Badge + Cream Plaque -->
        <div style="position:relative; width:270px; padding-top:14px;">
          <div class="chuni-bonus-gift" style="left:16px;">
            🎁
            <span>NEW</span>
          </div>
          <div class="chuni-bonus-ribbon" style="left:10px; width:156px;">今日のボーナス</div>
          <div class="chuni-bonus-plaque" style="font-size:14px; padding:6px 10px 5px;">超アバターチャンス</div>
        </div>

        <!-- 1:1 WELCOME! Profile Card -->
        <div style="width:360px; background:rgba(255,255,255,0.96); padding:14px 22px 20px; box-shadow:0 8px 26px rgba(0,0,0,0.12); border:1px solid rgba(255,255,255,0.9);">
          <div style="font-size:28px; font-weight:900; letter-spacing:0.12em; color:#22306b; text-align:center; border-bottom:2px solid #22306b; padding-bottom:4px; margin-bottom:14px;">
            WELCOME!
          </div>

          <div class="chuni-player-title-strip" style="margin-bottom:8px; font-size:11px; padding:3px 8px; text-align:center;">
            <span class="chuni-player-title-scroll">奏でし旋律は 大地を統べ 天穹に飛翔する</span>
          </div>

          <div style="border:1.5px solid #d5dbe6; border-radius:4px; background:#ffffff; padding:8px 14px;">
            <div style="display:flex; align-items:baseline; gap:10px; border-bottom:1px solid #e2e6ef; padding-bottom:4px; margin-bottom:5px;">
              <span style="font-size:12px; font-weight:700; color:#3b4254;">Lv.<strong style="font-size:18px; color:#111;">77</strong></span>
              <span style="font-size:18px; font-weight:700; letter-spacing:0.16em; color:#161b26;">ーATLAXー</span>
            </div>
            <div class="chuni-player-rating" style="font-size:14px;">RATING 17.89</div>
          </div>
        </div>
      </div>

      <!-- 1:1 Double-Framed Prompt Box -->
      <div v-if="showPrompt" class="chuni-modal" style="width:356px; padding:14px 18px; text-align:center; font-size:16px; font-weight:700;">
        このデータでプレイしますか？
      </div>
    </div>

    <ChuniSliderBar preset="yes-no" :credits="1" @press="onPad" />
  </div>
</template>
