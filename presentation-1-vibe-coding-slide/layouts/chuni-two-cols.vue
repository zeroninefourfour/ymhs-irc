<script setup lang="ts">
import { useNav } from '@slidev/client'
import ChuniHeader from '../components/ChuniHeader.vue'
import ChuniModal from '../components/ChuniModal.vue'
import ChuniSliderBar from '../components/ChuniSliderBar.vue'

withDefaults(defineProps<{
  section?: string
  sectionSub?: string
  cardTitle?: string
  variant?: 'magenta' | 'gold' | 'navy'
  leftTitle?: string
  rightTitle?: string
  leftAccent?: string
  rightAccent?: string
  time?: number
}>(), {
  section: 'COMPARE',
  sectionSub: '雙欄對照與說明',
  cardTitle: '重點比較',
  variant: 'magenta',
  leftTitle: '左側項目',
  rightTitle: '右側項目',
  leftAccent: '#e6007e',
  rightAccent: '#22c55e',
  time: 0,
})

const { next } = useNav()
</script>

<template>
  <div class="chuni-stage">
    <ChuniHeader :title="section" :subtitle="sectionSub" :time="time" />

    <div style="position:absolute; inset:100px 0 48px; display:flex; align-items:center; justify-content:center;">
      <ChuniModal :header="cardTitle" :header-variant="variant" width="740px">
        <div style="display:grid; grid-template-columns:1fr 1fr; gap:18px; padding:6px 10px 8px;">
          <div style="border:1.5px solid #d5d8e0; border-radius:4px; padding:14px 16px; background:#fafbfc;">
            <div
              style="font-size:15px; font-weight:700; padding-bottom:6px; margin-bottom:10px; border-bottom:2px solid;"
              :style="{ color: leftAccent, borderColor: leftAccent }"
            >
              {{ leftTitle }}
            </div>
            <div class="chuni-md">
              <slot name="left" />
              <slot />
            </div>
          </div>

          <div style="border:1.5px solid #d5d8e0; border-radius:4px; padding:14px 16px; background:#fafbfc;">
            <div
              style="font-size:15px; font-weight:700; padding-bottom:6px; margin-bottom:10px; border-bottom:2px solid;"
              :style="{ color: rightAccent, borderColor: rightAccent }"
            >
              {{ rightTitle }}
            </div>
            <div class="chuni-md">
              <slot name="right" />
            </div>
          </div>
        </div>
      </ChuniModal>
    </div>

    <ChuniSliderBar preset="next" @press="next()" />
  </div>
</template>
