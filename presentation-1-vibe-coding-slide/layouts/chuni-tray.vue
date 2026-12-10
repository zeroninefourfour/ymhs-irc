<script setup lang="ts">
import { ref, computed, watch } from 'vue'
import { useNav } from '@slidev/client'
import ChuniHeader from '../components/ChuniHeader.vue'
import ChuniSliderBar from '../components/ChuniSliderBar.vue'

export interface TrayItem {
  label: string
  badge?: string
  isNew?: boolean
  detailTitle?: string
  detailMeta?: string
  detailLead?: string
  detailPoints?: string[]
  detailQuote?: string
  status?: string
}

const props = withDefaults(defineProps<{
  brand?: string
  section?: string
  sectionSub?: string
  categories?: string[]
  activeCategory?: string
  items?: TrayItem[]
  initialIdx?: number
  hideDetail?: boolean
  syncSlideNav?: boolean
  contentHeader?: string
  contentHeaderVariant?: 'magenta' | 'gold' | 'navy'
  contentLead?: string
  contentPoints?: string[]
  contentCenterQuote?: string
  time?: number
  credits?: number
  showBonus?: boolean
}>(), {
  brand: 'CHUNITHM',
  section: 'AGENDA',
  sectionSub: '點擊左側項目或下方〈 左 / 右 〉切換章節簡介',
  categories: () => ['INTRO'],
  activeCategory: 'INTRO',
  items: () => [],
  initialIdx: 0,
  hideDetail: false,
  syncSlideNav: false,
  contentHeader: '我可以做什麼？',
  contentHeaderVariant: 'gold',
  contentLead: '',
  contentPoints: () => [],
  contentCenterQuote: '',
  time: 0,
  credits: 0,
  showBonus: false,
})

const activeIdx = ref(props.initialIdx)
watch(() => props.initialIdx, (val) => {
  activeIdx.value = val
})

const current = computed(() => props.items[activeIdx.value] ?? props.items[0])
const activeHeader = computed(() => props.contentHeader || current.value?.detailMeta || 'DETAIL')
const activeLead = computed(() => props.contentLead || current.value?.detailLead || '')
const activePoints = computed(() => (props.contentPoints?.length ? props.contentPoints : current.value?.detailPoints) ?? [])
const activeQuote = computed(() => props.contentCenterQuote || current.value?.detailQuote || '')

const thumbProgress = computed(() => {
  const max = Math.max(1, props.items.length - 1)
  return activeIdx.value / max
})

const { next, prev, go, currentSlideNo } = useNav()

const onRowClick = (idx: number) => {
  if (props.syncSlideNav && currentSlideNo?.value) {
    const target = currentSlideNo.value + (idx - props.initialIdx)
    if (target >= 1) {
      go(target)
      return
    }
  }
  activeIdx.value = idx
}

const onPad = (id: string) => {
  if (props.syncSlideNav) {
    if (id === 'left' || id === 'prev-cat') prev()
    else next()
    return
  }
  if (id === 'left') activeIdx.value = (activeIdx.value - 1 + props.items.length) % props.items.length
  else if (id === 'right') activeIdx.value = (activeIdx.value + 1) % props.items.length
  else if (id === 'confirm') next()
}
</script>

<template>
  <div class="chuni-stage">
    <ChuniHeader
      :brand="brand"
      :title="section"
      :subtitle="sectionSub"
      :time="time"
      :show-bonus-banner="showBonus"
    />

    <!-- Category Ribbon with 1:1 5-Line Musical Staff Backdrop -->
    <div v-if="categories?.length" class="chuni-cat-ribbon">
      <div class="chuni-staff-lines" />
      <div
        v-for="cat in categories"
        :key="cat"
        class="chuni-cat-pill"
        :class="{ 'is-active': cat === activeCategory }"
      >
        <span>{{ cat }}</span>
      </div>
    </div>

    <!-- Full-Width Edge-to-Edge Two-Tone Arcade Angled Tray -->
    <div class="chuni-tray-shell" :style="{ top: categories?.length ? '106px' : '96px' }">
      <div class="chuni-tray-frame">
        <!-- SVG Two-Tone Geometric Backdrop + 60° Diagonal Rail + Sliding Glowing Thumb -->
        <svg class="chuni-tray-bg" viewBox="0 0 980 410" preserveAspectRatio="none" aria-hidden="true">
          <path d="M 0 36 L 372 36 L 404 0 L 576 0 L 608 36 L 980 36 L 980 410 L 0 410 Z" fill="#303137" />
          <path d="M 102 36 L 434 36 L 566 410 L 234 410 Z" fill="#474850" />
          <line x1="0" y1="36" x2="372" y2="36" stroke="rgba(255,255,255,0.22)" stroke-width="1" />
          <line x1="608" y1="36" x2="980" y2="36" stroke="rgba(255,255,255,0.22)" stroke-width="1" />
          <line x1="102" y1="36" x2="234" y2="410" stroke="#9ea1ad" stroke-width="1.5" />
          <g
            :style="{
              transform: `translate(${thumbProgress * 102}px, ${thumbProgress * 290}px)`,
              transition: 'transform 260ms cubic-bezier(0.16, 1, 0.3, 1)',
            }"
          >
            <line x1="104" y1="42" x2="124" y2="98" stroke="#ffe600" stroke-width="7" stroke-linecap="round" opacity="0.55" />
            <line x1="104" y1="42" x2="124" y2="98" stroke="#ffffff" stroke-width="3.2" stroke-linecap="round" />
          </g>
        </svg>

        <!-- Top-Left Index Counter -->
        <div class="chuni-tray-counter">
          <span class="chuni-tray-counter-cur">{{ activeIdx + 1 }}</span>
          <span class="chuni-tray-counter-total">/{{ items.length }}</span>
        </div>

        <!-- Main Content Grid -->
        <div class="chuni-tray-content" :class="{ 'is-list-only': hideDetail }">
          <!-- Left Diagonally Staggered List -->
          <div class="chuni-tray-list">
            <div
              v-for="(item, idx) in items"
              :key="item.label"
              class="chuni-tray-row"
              :class="{ 'is-active': idx === activeIdx }"
              :style="{ marginLeft: `${idx * 22}px` }"
              @click="onRowClick(idx)"
            >
              <template v-if="idx === activeIdx">
                <div class="chuni-active-outer">
                  <div class="chuni-active-inner">
                    <span v-if="item.isNew" class="chuni-corner-new">NEW!</span>
                    <div class="chuni-active-badge">{{ item.badge ?? idx + 1 }}</div>
                    <div class="chuni-active-label">{{ item.label }}</div>
                    <div v-if="item.detailMeta" class="chuni-active-meta-tag">{{ item.detailMeta }}</div>
                  </div>
                </div>
              </template>

              <template v-else>
                <div class="chuni-inactive-bar">
                  <span v-if="item.isNew" class="chuni-corner-new is-sm">NEW!</span>
                  <div class="chuni-inactive-badge">{{ item.badge ?? idx + 1 }}</div>
                  <div class="chuni-inactive-label">{{ item.label }}</div>
                </div>
              </template>
            </div>
          </div>

          <!-- Right Detail ContentView Card (Slides 25-28) -->
          <Transition v-if="!hideDetail" name="chuni-card" mode="out-in">
            <div :key="activeIdx" class="ck-tray-card">
              <div class="ck-tray-card-inner">
                <div class="chuni-modal-header is-xl" :class="`variant-${contentHeaderVariant}`">
                  <span>{{ activeHeader }}</span>
                </div>
                <div class="ck-tray-card-body">
                  <div v-if="activeQuote" class="ck-tray-quote" style="white-space: pre-line;">
                    {{ activeQuote }}
                  </div>
                  <template v-else>
                    <div v-if="activeLead" class="ck-tray-lead">{{ activeLead }}</div>
                    <ul v-if="activePoints.length" class="ck-tray-bullets">
                      <li v-for="pt in activePoints" :key="pt">{{ pt }}</li>
                    </ul>
                  </template>
                  <slot />
                </div>
              </div>
            </div>
          </Transition>
        </div>
      </div>
    </div>

    <ChuniSliderBar preset="map-select" :credits="credits" @press="onPad" />
  </div>
</template>
