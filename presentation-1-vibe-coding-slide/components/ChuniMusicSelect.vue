<script setup lang="ts">
import { ref } from 'vue'
import ChuniHeader from './ChuniHeader.vue'
import ChuniSliderBar from './ChuniSliderBar.vue'

// true = initial unlock notification modal (03:26), false = song jacket carousel (03:31)
const showUnlockModal = ref(true)
const selectedIdx = ref(0)

const songs = [
  { level: '14', diff: 'MASTER', title: 'ちゅ、お注射。', artist: 'なみぐる feat. をとは somunia', bpm: 160, designer: 'じゃ！じゃ！じゃ！レモン', color: '#8e24aa' },
  { level: '13+', diff: 'EXPERT', title: 'ちゅ、お注射。', artist: 'なみぐる feat. をとは somunia', bpm: 160, designer: 'CHUNITHM TEAM', color: '#e53935' },
]

const onPad = (id: string) => {
  if (showUnlockModal.value) {
    showUnlockModal.value = false
    return
  }
  if (id === 'left' || id === 'right') {
    selectedIdx.value = (selectedIdx.value + 1) % songs.length
  } else if (id === 'confirm') {
    showUnlockModal.value = true
  }
}
</script>

<template>
  <div class="chuni-stage">
    <ChuniHeader
      title=""
      subtitle=""
      :time="97"
      track-label="TRACK 1"
      show-player-hud
    />

    <!-- Top-Center UNLOCK CHALLENGE LIFE 10 Banner -->
    <div style="position:absolute; top:16px; left:50%; transform:translateX(-50%); width:336px; background:#fff; border:2.5px solid #2b2369; border-radius:6px; overflow:hidden; box-shadow:0 4px 14px rgba(24,18,74,0.22); z-index:36; animation: chuni-header-drop 320ms var(--chuni-ease-out) both;">
      <div style="display:grid; grid-template-columns:112px 1fr;">
        <div style="background:linear-gradient(180deg, #f3f5ff, #dbe2ff); display:flex; flex-direction:column; align-items:center; justify-content:center; padding:4px; border-right:2px solid #2b2369;">
          <span style="font-family:'Noto Sans TC',sans-serif; font-size:11px; font-weight:900; color:#3949ab;">♥ LIFE</span>
          <span style="font-family:'Noto Sans TC',sans-serif; font-size:32px; font-weight:900; color:#1a237e; line-height:0.95;">10</span>
        </div>
        <div style="background:linear-gradient(135deg, #283593, #4527a0); color:#fff; padding:6px 10px; font-size:9.5px; font-weight:500; line-height:1.35;">
          <div>JUSTICE判定でLIFEが <b style="color:#ffeb3b;">-1</b></div>
          <div>ATTACK判定でLIFEが <b style="color:#ff8a65;">-2</b></div>
          <div>MISS判定でLIFEが <b style="color:#ff5252;">-3</b></div>
          <div style="color:#b3e5fc;">難易度MASTERでクリア</div>
        </div>
      </div>
      <div style="background:#1c1646; color:#fff; font-size:10px; font-weight:500; text-align:center; padding:2px;">
        2026/07/05 に条件が変わります
      </div>
    </div>

    <!-- Category Ribbon -->
    <div class="chuni-cat-ribbon" style="top:114px;">
      <div class="chuni-cat-pill">全国対戦</div>
      <div class="chuni-cat-pill">伝道楽曲</div>
      <div class="chuni-cat-pill is-unlock">UNLOCK CHALLENGE</div>
      <div class="chuni-cat-pill">Linked VERSE</div>
      <div class="chuni-cat-pill">オススメ楽曲</div>
    </div>

    <!-- Step 1: Unlock Notification Modal (03:26) -->
    <div v-if="showUnlockModal" class="chuni-modal-backdrop" style="top:146px; bottom:44px;">
      <div
        style="width:450px; background:linear-gradient(180deg, #211a54 0%, #120d36 100%); border:3px solid #ffe600; border-radius:8px; padding:18px 20px; color:#fff; text-align:center; box-shadow:0 12px 34px rgba(0,0,0,0.45); animation: chuni-modal-in 260ms var(--chuni-ease-out) both;"
      >
        <div style="font-size:14px; font-weight:700; color:#ffe600; margin-bottom:14px;">
          UNLOCK CHALLENGE に新たな楽曲が追加されました！
        </div>
        <div style="background:#1c1838; border:2px solid #9c27b0; border-radius:6px; padding:10px 14px; display:flex; align-items:center; justify-content:center; gap:12px;">
          <span style="background:#8e24aa; color:#fff; font-family:'Noto Sans TC',sans-serif; font-size:20px; font-weight:900; padding:2px 10px; border-radius:4px;">
            14 MASTER
          </span>
          <span style="font-size:16px; font-weight:900;">ちゅ、お注射。</span>
        </div>
        <div style="margin-top:12px; font-size:11px; color:#cfd8dc;">
          「次へ」を押してジャケット選択カルーセルを表示
        </div>
      </div>
    </div>

    <!-- Step 2: Song Jacket Carousel Card (03:31) -->
    <div v-else style="position:absolute; top:154px; left:0; right:0; bottom:52px; display:flex; align-items:center; justify-content:center; gap:24px;">
      <button type="button" @click="onPad('left')" style="border:none; background:none; font-size:34px; font-weight:900; color:#3949ab; cursor:pointer;">‹</button>

      <div
        :key="selectedIdx"
        style="position:relative; width:244px; background:#fff; border:4px solid #3f51b5; border-radius:8px; overflow:hidden; box-shadow:0 10px 28px rgba(33,26,84,0.28); animation: chuni-modal-in 240ms var(--chuni-ease-out) both;"
      >
        <!-- Floating Challenge Pill -->
        <div style="position:absolute; top:6px; left:6px; background:#fff; border:2px solid #5e35b1; border-radius:99px; padding:2px 8px; font-size:9.5px; font-weight:900; color:#5e35b1;">
          あと 1回挑戦可能!
        </div>

        <!-- Jacket Frame (Pure UI Mockup Placeholder) -->
        <div style="height:178px; background:linear-gradient(135deg, #fce4ec 0%, #e1bee7 50%, #bbdefb 100%); display:flex; flex-direction:column; align-items:center; justify-content:center; border-bottom:3px solid #212121;">
          <div style="font-size:11px; font-weight:900; color:#6a1b9a; letter-spacing:0.12em;">SONG JACKET</div>
          <div style="font-size:22px; font-weight:900; color:#2b124c; margin-top:4px;">{{ songs[selectedIdx].title }}</div>
        </div>

        <!-- Difficulty Bar -->
        <div style="background:#1c1e26; color:#ffe600; font-size:9.5px; font-weight:800; text-align:center; padding:2px;">
          LIFEが0になると途中終了します
        </div>
        <div
          style="display:flex; align-items:center; justify-content:center; gap:8px; padding:5px 10px; color:#fff; font-family:'Noto Sans TC',sans-serif; font-weight:900;"
          :style="{ background: songs[selectedIdx].color }"
        >
          <span style="background:#111; padding:1px 7px; border-radius:3px; font-size:18px;">{{ songs[selectedIdx].level }}</span>
          <span style="font-size:20px; letter-spacing:0.06em;">{{ songs[selectedIdx].diff }}</span>
        </div>

        <!-- Metadata Footer -->
        <div style="padding:8px 10px; text-align:center;">
          <div style="font-size:15px; font-weight:700; color:#1c1e26;">{{ songs[selectedIdx].title }}</div>
          <div style="font-size:10px; color:#666; margin-top:2px;">{{ songs[selectedIdx].artist }}</div>
          <div style="margin-top:8px; display:flex; justify-content:space-between; font-size:9.5px; font-weight:800; color:#444; border-top:1px solid #e0e0e0; padding-top:4px;">
            <span>ND: {{ songs[selectedIdx].designer }}</span>
            <span>BPM: {{ songs[selectedIdx].bpm }}</span>
          </div>
        </div>
      </div>

      <button type="button" @click="onPad('right')" style="border:none; background:none; font-size:34px; font-weight:900; color:#3949ab; cursor:pointer;">›</button>
    </div>

    <ChuniSliderBar :preset="showUnlockModal ? 'next' : 'music-select'" @press="onPad" />
  </div>
</template>
