<script setup lang="ts">
import { useNav } from '@slidev/client'
import ChuniHeader from '../components/ChuniHeader.vue'
import ChuniSliderBar from '../components/ChuniSliderBar.vue'

withDefaults(defineProps<{
  logo?: string
  brand?: string
  section?: string
  sectionSub?: string
  badge?: string
  badgeTag?: string
  badgeText?: string
  heroTitle?: string
  presenter?: string
  meta?: string
  time?: number
  credits?: number
  sliderPreset?: 'touch' | 'next' | 'yes-no'
}>(), {
  logo: '',
  brand: 'CHUNITHM',
  section: '',
  sectionSub: '',
  badge: 'PRESENTATION',
  badgeTag: 'NEW',
  badgeText: 'CHUNITHM Mate 風格簡報模板',
  heroTitle: 'WELCOME!',
  presenter: '講者姓名',
  meta: '2026 / 12 / 05',
  time: 0,
  credits: 1,
  sliderPreset: 'touch',
})

const { next } = useNav()
</script>

<template>
  <div class="chuni-stage">
    <template v-if="logo">
      <div class="ck-cover-stage">
        <img :src="logo" alt="Cover Logo" class="ck-cover-logo" />
        <slot />
      </div>
    </template>

    <template v-else>
      <ChuniHeader :brand="brand" :title="section" :subtitle="sectionSub" :time="time" />

      <div style="position:absolute; inset:98px 0 48px; display:flex; flex-direction:column; align-items:center; justify-content:center; gap:16px;">
        <div style="position:relative; width:300px; padding-top:14px;">
          <div class="chuni-bonus-gift" style="left:16px;">
            ★
            <span>{{ badgeTag }}</span>
          </div>
          <div class="chuni-bonus-ribbon" style="left:10px; width:168px;">{{ badge }}</div>
          <div class="chuni-bonus-plaque" style="font-size:13.5px; padding:6px 12px 5px;">{{ badgeText }}</div>
        </div>

        <div style="width:520px; background:rgba(255,255,255,0.96); padding:18px 28px 22px; box-shadow:0 8px 26px rgba(0,0,0,0.12); border:1px solid rgba(255,255,255,0.9);">
          <div style="font-size:30px; font-weight:900; letter-spacing:0.1em; color:#22306b; text-align:center; border-bottom:2px solid #22306b; padding-bottom:6px; margin-bottom:14px;">
            {{ heroTitle }}
          </div>

          <div class="chuni-md" style="text-align:center; margin-bottom:14px;">
            <slot />
          </div>

          <div style="border:1.5px solid #d5dbe6; border-radius:4px; background:#ffffff; padding:8px 16px; display:flex; align-items:center; justify-content:space-between;">
            <div style="font-size:15px; font-weight:700; color:#161b26; letter-spacing:0.06em;">{{ presenter }}</div>
            <div class="chuni-player-rating" style="font-size:13px;">{{ meta }}</div>
          </div>
        </div>
      </div>
    </template>

    <ChuniSliderBar :preset="sliderPreset" :credits="credits" @press="next()" />
  </div>
</template>
