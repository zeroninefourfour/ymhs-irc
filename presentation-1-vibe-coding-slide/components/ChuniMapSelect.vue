<script setup lang="ts">
import { ref, computed } from 'vue'
import ChuniHeader from './ChuniHeader.vue'
import ChuniSliderBar from './ChuniSliderBar.vue'

interface MapItem {
  id: string
  category: string
  name: string
  isNew?: boolean
  complete?: boolean
  progress: string
  stages: { label: string; remain: string; active?: boolean }[]
}

const categories = ['CHUNITHM', 'EVENT', 'Mate', 'ゲキ×チュウ×マイ']
const maps: MapItem[] = [
  {
    id: 'takopi',
    category: 'EVENT',
    name: 'タコピーの原罪',
    isNew: true,
    progress: '1 / 4',
    stages: [
      { label: 'AREA 1', remain: '残り 5 マス', active: true },
      { label: 'AREA 2', remain: '残り 25 マス' },
      { label: 'AREA 3', remain: '残り 35 マス' },
      { label: 'AREA 4', remain: '残り 45 マス' },
    ],
  },
  {
    id: 'mhwilds',
    category: 'EVENT',
    name: 'モンスターハンターワイルズ',
    isNew: true,
    progress: '0 / 4',
    stages: [
      { label: 'AREA 1', remain: '残り 15 マス', active: true },
      { label: 'AREA 2', remain: '残り 30 マス' },
      { label: 'AREA 3', remain: '残り 45 マス' },
      { label: 'AREA 4', remain: '残り 60 マス' },
    ],
  },
  {
    id: 'nikke',
    category: 'EVENT',
    name: '勝利の女神：NIKKE',
    progress: '2 / 4',
    stages: [
      { label: 'AREA 1', remain: 'CLEAR' },
      { label: 'AREA 2', remain: 'CLEAR' },
      { label: 'AREA 3', remain: '残り 20 マス', active: true },
      { label: 'AREA 4', remain: '残り 50 マス' },
    ],
  },
  {
    id: 'groovecoaster',
    category: 'EVENT',
    name: 'グルーヴコースター',
    progress: '1 / 3',
    stages: [
      { label: 'AREA 1', remain: 'CLEAR' },
      { label: 'AREA 2', remain: '残り 10 マス', active: true },
      { label: 'AREA 3', remain: '残り 40 マス' },
    ],
  },
  {
    id: 'mate-ep1',
    category: 'Mate',
    name: 'Mate ep. I',
    isNew: true,
    progress: '0 / 6',
    stages: [
      { label: 'AREA 1', remain: '残り 20 マス', active: true },
      { label: 'AREA 2', remain: '残り 40 マス' },
      { label: 'AREA 3', remain: '残り 60 マス' },
      { label: 'AREA 4', remain: '残り 80 マス' },
    ],
  },
  {
    id: 'verse-origin',
    category: 'CHUNITHM',
    name: 'VERSE ep. ORIGIN',
    complete: true,
    progress: '6 / 6',
    stages: [
      { label: 'AREA 1', remain: 'CLEAR' },
      { label: 'AREA 2', remain: 'CLEAR' },
      { label: 'AREA 3', remain: 'CLEAR' },
      { label: 'AREA 4', remain: 'CLEAR' },
    ],
  },
]

const activeIdx = ref(0)
const showAreaModal = ref(false)
const currentMap = computed(() => maps[activeIdx.value])

const onPad = (id: string) => {
  if (showAreaModal.value) {
    if (id === 'no' || id === 'yes') showAreaModal.value = false
    return
  }
  if (id === 'left') activeIdx.value = (activeIdx.value - 1 + maps.length) % maps.length
  else if (id === 'right') activeIdx.value = (activeIdx.value + 1) % maps.length
  else if (id === 'confirm') showAreaModal.value = true
  else if (id === 'next-cat' || id === 'cat-toggle') {
    activeIdx.value = (activeIdx.value + 2) % maps.length
  }
}
</script>

<template>
  <div class="chuni-stage">
    <ChuniHeader
      title="MAP SELECT"
      subtitle="マップを選択してください"
      :time="30"
      show-player-hud
      show-bonus-banner
    />

    <!-- Category Ribbon -->
    <div class="chuni-cat-ribbon">
      <div
        v-for="cat in categories"
        :key="cat"
        class="chuni-cat-pill"
        :class="{ 'is-active': currentMap.category === cat }"
        @click="activeIdx = Math.max(0, maps.findIndex(m => m.category === cat))"
      >
        {{ cat }}
      </div>
    </div>

    <!-- Angled Dark Tray -->
    <div class="chuni-tray-shell">
      <div class="chuni-angled-tray">
        <!-- Slanted Index Counter -->
        <div style="position:absolute; left:58px; top:10px; font-family:'Noto Sans TC',sans-serif; font-size:15px; font-weight:900; color:#ffe600;">
          {{ activeIdx + 1 }} ▲
        </div>

        <!-- Left Diagonally Staggered Map List -->
        <div style="display:flex; flex-direction:column; justify-content:center; gap:9px; padding-right:8px;">
          <div
            v-for="(item, idx) in maps"
            :key="item.id"
            class="chuni-list-item"
            :class="{ 'is-active': idx === activeIdx }"
            :style="{ marginLeft: `${idx * 12}px` }"
            @click="activeIdx = idx"
          >
            <span v-if="item.isNew" class="chuni-new-ribbon">NEW!</span>
            <span
              style="width:26px; height:26px; border-radius:4px; display:inline-flex; align-items:center; justify-content:center; font-size:10px; font-weight:900; flex-shrink:0;"
              :style="idx === activeIdx ? { background: '#ff4081', color: '#fff' } : { background: '#424654', color: '#ccc' }"
            >
              {{ idx + 1 }}
            </span>
            <span style="white-space:nowrap; overflow:hidden; text-overflow:ellipsis;">{{ item.name }}</span>
          </div>
        </div>

        <!-- Right Map Detail & Stage Progress Panel -->
        <div
          :key="currentMap.id"
          style="position:relative; background:rgba(245,246,250,0.96); border:2px solid #df6c9e; padding:12px 14px; display:flex; flex-direction:column; justify-content:space-between; animation: chuni-slide-card-in 420ms var(--chuni-ease-out) both;"
        >
          <div style="display:flex; align-items:center; justify-content:space-between; border-bottom:2px solid #2b2d38; padding-bottom:6px;">
            <div style="font-size:16px; font-weight:700; color:#1c1e26;">{{ currentMap.name }}</div>
            <div style="background:#2b2d38; color:#fff; font-family:'Noto Sans TC',sans-serif; font-size:12px; font-weight:800; padding:2px 10px; border-radius:3px;">
              進行度 {{ currentMap.progress }}
            </div>
          </div>

          <div style="display:grid; grid-template-columns:repeat(2, 1fr); gap:10px; margin:12px 0; flex:1;">
            <div
              v-for="st in currentMap.stages"
              :key="st.label"
              style="border-radius:4px; padding:10px; display:flex; flex-direction:column; justify-content:space-between; border:2px solid #cfd3de; background:#e9ecf2;"
              :style="st.active ? { borderColor: '#e6007e', background: '#fff5f9', boxShadow: '0 0 12px rgba(230,0,126,0.2)' } : {}"
            >
              <div style="font-size:10px; font-weight:900; color:#666;">{{ st.label }}</div>
              <div style="font-size:13px; font-weight:700;" :style="{ color: st.remain === 'CLEAR' ? '#2e7d32' : '#1f2024' }">
                {{ st.remain }}
              </div>
            </div>
          </div>

          <!-- MAP COMPLETE! Stamp -->
          <div
            v-if="currentMap.complete"
            style="position:absolute; inset:0; display:flex; align-items:center; justify-content:center; pointer-events:none;"
          >
            <div style="width:128px; height:128px; border-radius:99px; background:radial-gradient(circle, #fff176 0%, #fbc02d 100%); border:5px solid #212121; box-shadow:0 6px 20px rgba(0,0,0,0.38); display:flex; flex-direction:column; align-items:center; justify-content:center; animation: chuni-stamp-drop 640ms var(--chuni-ease-bounce) both;">
              <span style="font-family:'Noto Sans TC',sans-serif; font-size:20px; font-weight:900; color:#111; line-height:1;">MAP</span>
              <span style="font-family:'Noto Sans TC',sans-serif; font-size:20px; font-weight:900; color:#111; line-height:1;">COMPLETE!</span>
            </div>
          </div>

          <div style="font-size:11px; color:#5a5d66; text-align:right; font-weight:500;">
            「決定」を押すとエリア選択ポップアップを表示
          </div>
        </div>
      </div>
    </div>

    <!-- Area Selection Overlay (02:58) -->
    <div v-if="showAreaModal" class="chuni-modal-backdrop" @click.self="showAreaModal = false">
      <div class="chuni-modal" style="width:520px;">
        <div class="chuni-modal-header variant-gold" style="font-size:15px;">
          遊びたいエリアを選択してください
        </div>
        <div style="text-align:center; padding:10px 0 6px;">
          <div style="font-size:16px; font-weight:700; margin-bottom:10px;">{{ currentMap.name }}</div>
          <div style="display:flex; justify-content:center; gap:10px;">
            <div
              v-for="st in currentMap.stages.slice(0, 3)"
              :key="st.label"
              style="width:128px; padding:12px 8px; border-radius:6px; border:2px solid #df6c9e; background:#fff7fb;"
            >
              <div style="font-size:11px; font-weight:900; color:#e6007e;">{{ st.label }}</div>
              <div style="font-size:13px; font-weight:700; margin-top:4px;">{{ st.remain }}</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <ChuniSliderBar :preset="showAreaModal ? 'yes-no' : 'map-select'" @press="onPad" />
  </div>
</template>
