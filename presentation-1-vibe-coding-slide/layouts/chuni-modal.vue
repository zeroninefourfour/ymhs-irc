<script setup lang="ts">
import { useNav } from '@slidev/client'
import ChuniHeader from '../components/ChuniHeader.vue'
import ChuniModal from '../components/ChuniModal.vue'
import ChuniSliderBar from '../components/ChuniSliderBar.vue'

withDefaults(defineProps<{
  brand?: string
  section?: string
  sectionSub?: string
  cardTitle?: string
  variant?: 'magenta' | 'gold' | 'navy' | 'none'
  headerSize?: 'sm' | 'md' | 'lg' | 'xl'
  width?: string
  height?: string
  bodyPadding?: string
  time?: number
  credits?: number
  showBonus?: boolean
  whiteBg?: boolean
  sliderPreset?: 'touch' | 'next' | 'yes-no'
}>(), {
  brand: 'CHUNITHM',
  section: 'SECTION',
  sectionSub: '',
  cardTitle: '',
  variant: 'magenta',
  headerSize: 'sm',
  width: '680px',
  height: '',
  bodyPadding: '',
  time: 0,
  credits: 0,
  showBonus: false,
  whiteBg: false,
  sliderPreset: 'next',
})

const { next, prev } = useNav()
const onPad = (id: string) => {
  if (id === 'no' || id === 'left') prev()
  else next()
}
</script>

<template>
  <div class="chuni-stage" :style="whiteBg ? { background: '#ffffff' } : {}">
    <ChuniHeader
      v-if="section"
      :brand="brand"
      :title="section"
      :subtitle="sectionSub"
      :time="time"
      :show-bonus-banner="showBonus"
    />

    <div
      style="position:absolute; left:0; right:0; bottom:48px; display:flex; align-items:center; justify-content:center;"
      :style="{ top: section ? '100px' : '0px' }"
    >
      <ChuniModal
        :header="cardTitle"
        :header-variant="variant"
        :header-size="headerSize"
        :width="width"
        :height="height"
        :body-padding="bodyPadding"
      >
        <slot />
        <template #overlay>
          <slot name="modal-overlay" />
        </template>
      </ChuniModal>
    </div>

    <ChuniSliderBar :preset="sliderPreset" :credits="credits" @press="onPad" />
  </div>
</template>
