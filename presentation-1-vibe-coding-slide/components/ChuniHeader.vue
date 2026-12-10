<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const props = withDefaults(defineProps<{
  brand?: string
  title?: string
  subtitle?: string
  time?: number
  ticking?: boolean
  showBonusBanner?: boolean
  trackLabel?: string
}>(), {
  brand: 'CHUNITHM',
  title: 'LOGIN',
  subtitle: 'チュウニズムへようこそ！',
  time: 0,
  ticking: true,
  showBonusBanner: false,
  trackLabel: '',
})

const currentTime = ref(props.time)
let timer: ReturnType<typeof setInterval> | null = null

onMounted(() => {
  if (props.ticking && props.time > 0) {
    timer = setInterval(() => {
      currentTime.value = currentTime.value > 0 ? currentTime.value - 1 : props.time
    }, 1000)
  }
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})
</script>

<template>
  <header class="chuni-header">
    <!-- Center Screen Title with 1:1 Burgundy Divider Hairline -->
    <div v-if="title" class="chuni-header-center">
      <div class="chuni-header-brand">{{ brand }}</div>
      <div class="chuni-header-rule" />
      <div class="chuni-header-title">{{ title }}</div>
      <div v-if="subtitle" class="chuni-header-sub">{{ subtitle }}</div>
    </div>

    <!-- Top-Right Countdown Timer with Divider Hairline & Optional TRACK Ribbon -->
    <div v-if="time > 0" class="chuni-time-box">
      <div class="chuni-time-label">
        <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4">
          <circle cx="12" cy="12" r="9.5" />
          <path d="M12 7v5l3.5 2" stroke-linecap="round" />
        </svg>
        <span>TIME</span>
      </div>
      <div class="chuni-time-rule" />
      <div class="chuni-time-num" :class="{ 'is-urgent': currentTime <= 9 }">
        {{ currentTime }}
      </div>
      <div v-if="trackLabel" class="chuni-track-ribbon">
        {{ trackLabel }}
      </div>
    </div>

    <!-- Flipping Bonus Banner right below TIME -->
    <div v-if="showBonusBanner" class="chuni-bonus-wrap">
      <div class="chuni-bonus-card">
        <div class="chuni-bonus-face">
          <div class="chuni-bonus-gift">
            🎁
            <span>NEW</span>
          </div>
          <div class="chuni-bonus-ribbon">今日のボーナス</div>
          <div class="chuni-bonus-plaque">超アバターチャンス</div>
        </div>
        <div class="chuni-bonus-face is-back">
          <div class="chuni-bonus-gift" style="color:#ce93d8;">
            ★
            <span>2.0×</span>
          </div>
          <div class="chuni-bonus-ribbon is-purple">今日あと 1 プレイで</div>
          <div class="chuni-bonus-plaque is-purple">チームポイント 2.0 倍!</div>
        </div>
      </div>
    </div>
  </header>
</template>
