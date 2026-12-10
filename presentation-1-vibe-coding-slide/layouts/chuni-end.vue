<script setup lang="ts">
import { useNav } from '@slidev/client'
import ChuniHeader from '../components/ChuniHeader.vue'
import ChuniSliderBar from '../components/ChuniSliderBar.vue'

withDefaults(defineProps<{
  heading?: string
  subheading?: string
  trackLabel?: string
  badge?: string
  contact?: string
  time?: number
}>(), {
  heading: 'THANK YOU!',
  subtitle: '感謝聆聽，歡迎提問交流',
  trackLabel: 'FINALE',
  badge: 'Q & A',
  contact: 'github.com/your-handle  |  you@example.com',
  time: 99,
})

const { go } = useNav()
</script>

<template>
  <div class="chuni-stage">
    <ChuniHeader title="" subtitle="" :time="time" :track-label="trackLabel" />

    <div style="position:absolute; inset:90px 0 48px; display:flex; align-items:center; justify-content:center;">
      <div
        class="chuni-modal"
        style="width:560px; text-align:center;"
      >
        <div class="chuni-modal-inner">
          <div class="chuni-modal-body" style="padding:24px 28px;">
        <div style="display:inline-block; background:linear-gradient(180deg, #3c1f7b 0%, #1c0f42 100%); color:#ffe600; border:2px solid #ffe600; border-radius:4px; padding:3px 18px; font-size:12px; font-weight:900; letter-spacing:0.12em; margin-bottom:12px;">
          {{ badge }}
        </div>

        <div style="font-size:40px; font-weight:900; letter-spacing:0.08em; color:#8b2331; line-height:1.1;">
          {{ heading }}
        </div>
        <div style="font-size:15px; font-weight:500; color:#4b4e57; margin-top:8px;">
          {{ subtitle }}
        </div>

        <div class="chuni-md" style="margin-top:16px;">
          <slot />
        </div>

        <div v-if="contact" style="margin-top:18px; padding-top:10px; border-top:1.5px solid #e0e4ec; font-size:12.5px; font-weight:700; color:#22306b;">
          {{ contact }}
        </div>
          </div>
        </div>
      </div>
    </div>

    <ChuniSliderBar preset="next" @press="go(1)" />
  </div>
</template>
