<script setup lang="ts">
import { useNav } from '@slidev/client'
import ChuniHeader from '../components/ChuniHeader.vue'
import ChuniModal from '../components/ChuniModal.vue'
import ChuniSliderBar from '../components/ChuniSliderBar.vue'

withDefaults(defineProps<{
  section?: string
  sectionSub?: string
  cardTitle?: string
  highlight?: string
  highlightSub?: string
  caption?: string
  time?: number
}>(), {
  section: 'KEY RESULT',
  sectionSub: '核心亮點與關鍵數據',
  cardTitle: '核心成果達成！',
  highlight: '99.4%',
  highlightSub: '關鍵指標提升',
  caption: '在這裡放上一句最有力量的總結或結論說明',
  time: 10,
})

const { next } = useNav()
</script>

<template>
  <div class="chuni-stage">
    <ChuniHeader :title="section" :subtitle="sectionSub" :time="time" />

    <div style="position:absolute; inset:96px 0 48px; display:flex; align-items:center; justify-content:center;">
      <!-- Expanding White-Gold Shockwave Ring (Reserved ONLY for Reward / Key Result layout) -->
      <div
        style="position:absolute; width:480px; height:480px; border-radius:999px; border:28px solid #fffbe0; box-shadow:0 0 60px 24px rgba(255,245,157,0.9), inset 0 0 50px 14px rgba(255,255,255,0.95); pointer-events:none; z-index:45; animation: chuni-shockwave-ring 960ms cubic-bezier(0.16, 1, 0.3, 1) forwards;"
      />

      <ChuniModal :header="cardTitle" header-variant="gold" width="580px">
        <div style="text-align:center; padding:16px 12px 10px; animation: chuni-item-modal-burst 760ms cubic-bezier(0.16, 1, 0.3, 1) both;">
          <div style="display:inline-flex; flex-direction:column; align-items:center; justify-content:center; min-width:210px; padding:14px 28px; border-radius:14px; background:linear-gradient(135deg, #fff59d, #ffb300); border:3px solid #fff; box-shadow:0 6px 20px rgba(255,152,0,0.38);">
            <span style="font-size:44px; font-weight:900; color:#8b2331; line-height:1.05;">{{ highlight }}</span>
            <span v-if="highlightSub" style="font-size:13px; font-weight:700; color:#4e2600; margin-top:4px;">{{ highlightSub }}</span>
          </div>

          <div class="chuni-md" style="margin-top:16px; border-top:1px solid #333333; padding-top:10px;">
            <slot>
              <div style="background:#fff3a1; color:#3d2b00; font-size:13px; font-weight:700; padding:4px 14px; display:inline-block; min-width:72%;">{{ caption }}</div>
            </slot>
          </div>
        </div>
      </ChuniModal>
    </div>

    <ChuniSliderBar preset="next" @press="next()" />
  </div>
</template>
