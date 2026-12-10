<script setup lang="ts">
import { ref } from 'vue'
import ChuniHeader from './ChuniHeader.vue'
import ChuniModal from './ChuniModal.vue'
import ChuniSliderBar from './ChuniSliderBar.vue'

// 0 = Intro Mail Banner, 1 = 楽曲追加, 2 = ULTIMA追加
const step = ref(0)
const nextStep = () => {
  step.value = (step.value + 1) % 3
}
</script>

<template>
  <div class="chuni-stage">
    <ChuniHeader title="LOGIN" subtitle="チュウニズムへようこそ！" :time="9" />

    <div style="position:absolute; inset:90px 0 44px; display:flex; align-items:center; justify-content:center;">
      <Transition name="chuni-card" mode="out-in">
        <div
          v-if="step === 0"
          key="news-intro"
          style="display:flex; align-items:center; gap:12px; padding:16px 32px; background:#fff; border-top:2px solid #df6c9e; border-bottom:2px solid #df6c9e; box-shadow:0 6px 20px rgba(0,0,0,0.08);"
        >
          <span style="font-size:24px;">✉</span>
          <span style="font-size:18px; font-weight:700; color:#4b3d4a; letter-spacing:0.08em;">チュウニズムからのお知らせ</span>
        </div>

        <ChuniModal v-else-if="step === 1" key="news-1" header="7月2日 楽曲追加！" header-variant="navy" width="580px">
          <div style="display:grid; grid-template-columns:repeat(3, 1fr); gap:12px; padding:8px 16px 14px;">
            <div v-for="n in 3" :key="n" style="height:132px; border-radius:6px; background:#f0f2f7; border:2px solid #cfd3de; display:flex; flex-direction:column; align-items:center; justify-content:center; gap:6px;">
              <div style="width:72px; height:72px; border-radius:4px; background:linear-gradient(135deg, #3949ab, #8e24aa);" />
              <div style="font-size:11px; font-weight:700; color:#23252c;">NEW TRACK {{ n }}</div>
            </div>
          </div>
        </ChuniModal>

        <ChuniModal v-else key="news-2" header="7月2日 ULTIMA追加！" header-variant="magenta" width="580px">
          <div style="display:grid; grid-template-columns:repeat(3, 1fr); gap:12px; padding:8px 16px 14px;">
            <div v-for="t in ['ほむら', 'お注射', 'テレパシ']" :key="t" style="height:132px; border-radius:6px; background:#231b2e; border:2px solid #e6007e; color:#fff; display:flex; flex-direction:column; align-items:center; justify-content:center; gap:8px;">
              <span style="background:#e6007e; font-size:10px; font-weight:700; padding:1px 8px; border-radius:99px;">ULTIMA</span>
              <div style="font-size:13px; font-weight:700;">{{ t }}</div>
            </div>
          </div>
        </ChuniModal>
      </Transition>
    </div>

    <ChuniSliderBar preset="next" @press="nextStep" />
  </div>
</template>
