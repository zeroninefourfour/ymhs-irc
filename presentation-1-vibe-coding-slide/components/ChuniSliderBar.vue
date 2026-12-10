<script setup lang="ts">
import { ref } from 'vue'

export interface SliderPad {
  id: string
  label: string
  variant: 'magenta' | 'coral' | 'cyan' | 'green' | 'amber' | 'ghost'
  flex?: number
  chevrons?: boolean
  fontClass?: string
}

const props = withDefaults(defineProps<{
  preset?: 'touch' | 'yes-no' | 'next' | 'map-select' | 'ticket-select' | 'music-select'
  pads?: SliderPad[]
  credits?: number
}>(), {
  preset: 'next',
  credits: 0,
})

const emit = defineEmits<{
  (e: 'press', id: string): void
}>()

const PRESETS: Record<string, SliderPad[]> = {
  touch: [
    { id: 'touch', label: 'PLEASE TOUCH THE SENSOR', variant: 'magenta', flex: 4, chevrons: false, fontClass: 'is-orbitron' },
  ],
  'yes-no': [
    { id: 'yes', label: 'YES', variant: 'coral', flex: 2, fontClass: 'is-oxanium' },
    { id: 'no', label: 'NO', variant: 'cyan', flex: 2, fontClass: 'is-oxanium' },
  ],
  next: [
    { id: 'next', label: 'NEXT', variant: 'amber', flex: 3, fontClass: 'is-oxanium' },
  ],
  'map-select': [
    { id: 'left', label: '〈 LEFT', variant: 'green', flex: 1.2, fontClass: 'is-oxanium' },
    { id: 'right', label: 'RIGHT 〉', variant: 'green', flex: 1.2, fontClass: 'is-oxanium' },
    { id: 'confirm', label: 'OK', variant: 'coral', flex: 1.8, fontClass: 'is-oxanium' },
    { id: 'prev-cat', label: '<', variant: 'ghost', flex: 0.9, fontClass: 'is-oxanium is-compact' },
    { id: 'next-cat', label: '>', variant: 'ghost', flex: 0.9, fontClass: 'is-oxanium is-compact' },
    { id: 'cat-toggle', label: 'SWITCH', variant: 'amber', flex: 1.0, fontClass: 'is-oxanium is-compact' },
  ],
  'ticket-select': [
    { id: 'left', label: '〈 LEFT', variant: 'green', flex: 1.2, fontClass: 'is-oxanium' },
    { id: 'right', label: 'RIGHT 〉', variant: 'green', flex: 1.2, fontClass: 'is-oxanium' },
    { id: 'confirm', label: 'OK', variant: 'coral', flex: 1.8, fontClass: 'is-oxanium' },
    { id: 'skip', label: 'SKIP', variant: 'cyan', flex: 1.1, fontClass: 'is-oxanium' },
  ],
  'music-select': [
    { id: 'left', label: '〈 LEFT', variant: 'green', flex: 1.2, fontClass: 'is-oxanium' },
    { id: 'right', label: 'RIGHT 〉', variant: 'green', flex: 1.2, fontClass: 'is-oxanium' },
    { id: 'confirm', label: 'OK', variant: 'amber', flex: 1.8, fontClass: 'is-oxanium' },
    { id: 'lv-down', label: 'LV -', variant: 'ghost', flex: 0.85, fontClass: 'is-oxanium is-compact' },
    { id: 'lv-up', label: 'LV +', variant: 'ghost', flex: 0.85, fontClass: 'is-oxanium is-compact' },
    { id: 'cat', label: 'SWITCH', variant: 'ghost', flex: 1.0, fontClass: 'is-oxanium is-compact' },
  ],
}

const activePads = () => props.pads ?? PRESETS[props.preset] ?? PRESETS.next

const glowKey = ref<Record<string, number>>({})
const onPadClick = (id: string) => {
  glowKey.value = { ...glowKey.value, [id]: (glowKey.value[id] || 0) + 1 }
  emit('press', id)
}
</script>

<template>
  <footer class="chuni-slider-bar">
    <div class="chuni-slider-pads">
      <button
        v-for="pad in activePads()"
        :key="pad.id"
        type="button"
        class="chuni-pad"
        :class="[`pad-${pad.variant}`, pad.fontClass]"
        :style="{ flex: pad.flex ?? 1 }"
        @click="onPadClick(pad.id)"
      >
        <span
          v-if="glowKey[pad.id]"
          :key="`${pad.id}-${glowKey[pad.id]}`"
          class="chuni-pad-glow"
        />
        <span v-if="pad.chevrons" class="chuni-chevron">∨∨</span>
        <span style="position:relative; z-index:2;">{{ pad.label }}</span>
        <span v-if="pad.chevrons" class="chuni-chevron">∨∨</span>
      </button>
    </div>

    <div class="chuni-credit-status">
      <span>CREDIT(S) : {{ credits }}</span>
      <img src="/net-offline.webp" alt="Network" width="18" height="18" class="chuni-badge-net-img" />
    </div>
  </footer>
</template>
