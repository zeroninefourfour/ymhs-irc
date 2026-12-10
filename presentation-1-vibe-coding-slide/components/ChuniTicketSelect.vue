<script setup lang="ts">
import { ref, computed } from 'vue'
import ChuniHeader from './ChuniHeader.vue'
import ChuniSliderBar from './ChuniSliderBar.vue'

interface TicketItem {
  id: string
  group: string
  header: string
  name: string
  sub: string
  badgeMain: string
  badgeSub: string
  gradient: string
  owned: number
  costLabel: string
  costVal: string
  balanceLabel: string
  balanceVal: string
  isNone?: boolean
}

const tickets: TicketItem[] = [
  {
    id: 'none',
    group: '使用しない',
    header: 'NO TICKET',
    name: 'チケットを使用せずにプレイします',
    sub: '',
    badgeMain: 'NO TICKET',
    badgeSub: '',
    gradient: 'linear-gradient(135deg, #d8dbe2, #aeb4c2)',
    owned: 0,
    costLabel: '',
    costVal: '',
    balanceLabel: '',
    balanceVal: '',
    isNone: true,
  },
  {
    id: 'exp3',
    group: 'ノーマル',
    header: 'ノーマルチケット',
    name: 'キャラクターEXPブースト×3.0倍チケット',
    sub: 'キャラクターEXP×3.0',
    badgeMain: 'CHARACTER EXP BOOST',
    badgeSub: '3倍',
    gradient: 'linear-gradient(180deg, #d4ff00 0%, #52c41a 55%, #1e8e3e 100%)',
    owned: 99,
    costLabel: '必要ファボ',
    costVal: '1000',
    balanceLabel: '所持ファボ',
    balanceVal: '55000',
  },
  {
    id: 'all-diff',
    group: 'ノーマル',
    header: 'ノーマルチケット',
    name: '全難易度プレイチケット',
    sub: 'MASTER / ULTIMA 解放',
    badgeMain: 'MASTER / ULTIMA',
    badgeSub: 'PLAY',
    gradient: 'linear-gradient(180deg, #ce93d8 0%, #8e24aa 55%, #4a148c 100%)',
    owned: 12,
    costLabel: '必要ファボ',
    costVal: '500',
    balanceLabel: '所持ファボ',
    balanceVal: '55000',
  },
  {
    id: 'exp6-prem',
    group: 'プレミアム',
    header: 'プレミアムチケット',
    name: 'キャラクターEXPブースト×6.0倍チケット',
    sub: 'キャラクターEXP×6.0',
    badgeMain: 'CHARACTER EXP BOOST',
    badgeSub: '6倍',
    gradient: 'linear-gradient(180deg, #fff176 0%, #ff9800 55%, #e65100 100%)',
    owned: 3,
    costLabel: '必要クレジット',
    costVal: '1',
    balanceLabel: '所持クレジット',
    balanceVal: '2',
  },
]

const activeIdx = ref(1)
const phase = ref<'browse' | 'confirm' | 'tearing' | 'used'>('browse')
const current = computed(() => tickets[activeIdx.value])

const triggerTear = () => {
  phase.value = 'tearing'
  setTimeout(() => {
    phase.value = 'used'
  }, 680)
}

const onPad = (id: string) => {
  if (phase.value === 'browse') {
    if (id === 'left') activeIdx.value = (activeIdx.value - 1 + tickets.length) % tickets.length
    else if (id === 'right') activeIdx.value = (activeIdx.value + 1) % tickets.length
    else if (id === 'skip') activeIdx.value = 0
    else if (id === 'confirm') {
      if (!current.value.isNone) phase.value = 'confirm'
    }
  } else if (phase.value === 'confirm') {
    if (id === 'yes') triggerTear()
    else if (id === 'no') phase.value = 'browse'
  } else if (phase.value === 'used') {
    phase.value = 'browse'
  }
}
</script>

<template>
  <div class="chuni-stage">
    <ChuniHeader
      title="TICKET SELECT"
      subtitle="チケットを選択してください"
      :time="52"
      show-player-hud
      show-bonus-banner
    />

    <div class="chuni-tray-shell" style="top:114px;">
      <div class="chuni-angled-tray">
        <div style="position:absolute; left:58px; top:10px; font-size:15px; font-weight:900; color:#ffe600;">
          {{ activeIdx + 1 }} ▲
        </div>

        <!-- Left Ticket List -->
        <div style="display:flex; flex-direction:column; justify-content:center; gap:10px; padding-right:10px;">
          <div
            v-for="(item, idx) in tickets"
            :key="item.id"
            class="chuni-list-item"
            :class="{ 'is-active': idx === activeIdx }"
            :style="{ marginLeft: `${idx * 14}px` }"
            @click="activeIdx = idx"
          >
            <span
              style="font-size:10px; font-weight:700; padding:2px 6px; border-radius:2px; flex-shrink:0;"
              :style="item.group === 'プレミアム' ? { background: '#ffd600', color: '#3e2723' } : { background: '#455a64', color: '#fff' }"
            >
              {{ item.group }}
            </span>
            <span style="white-space:nowrap; overflow:hidden; text-overflow:ellipsis;">{{ item.name }}</span>
          </div>
        </div>

        <!-- Right Ticket Detail Card (1:1 Detail Upgrade) -->
        <div
          :key="current.id"
          class="chuni-modal"
          style="width:100%; height:100%; display:flex; flex-direction:column; justify-content:space-between; animation: chuni-slide-card-in 420ms var(--chuni-ease-out) both;"
        >
          <div v-if="!current.isNone" class="chuni-modal-header variant-gold" style="margin-bottom:6px; height:32px; font-size:16px;">
            {{ current.header }}
          </div>
          <div v-else style="text-align:center; font-size:15px; font-weight:700; color:#555; padding-top:12px;">
            {{ current.name }}
          </div>

          <div style="text-align:center;">
            <div v-if="!current.isNone" style="padding:0 10px 6px;">
              <div style="font-size:14px; font-weight:700; color:#1c1e26; border-bottom:1.5px solid #2b2d38; padding-bottom:3px; display:inline-block; max-width:100%;">
                {{ current.name }}
              </div>
              <div style="font-size:9.5px; font-weight:500; color:#555; margin-top:2px;">{{ current.sub }}</div>
            </div>

            <!-- 1:1 Gray Ticket Stage -->
            <div style="background:#c8c9ce; padding:16px 14px 10px; display:flex; flex-direction:column; align-items:center; gap:6px;">
              <div style="display:inline-flex; width:240px; height:64px; border-radius:5px; overflow:hidden; box-shadow:0 4px 12px rgba(0,0,0,0.22);">
                <div
                  style="flex:1; display:flex; align-items:center; justify-content:space-between; padding:0 12px; color:#fff; border-right:2px dashed rgba(255,255,255,0.85); text-shadow:0 1px 3px rgba(0,0,0,0.45);"
                  :style="{ background: current.gradient }"
                >
                  <span style="font-size:11px; font-weight:700; text-align:left; line-height:1.15;">{{ current.badgeMain }}</span>
                  <span v-if="current.badgeSub" style="font-size:26px; font-weight:900;">{{ current.badgeSub }}</span>
                </div>
                <div v-if="!current.isNone" style="width:46px; background:linear-gradient(160deg, #32353d, #16181d);" />
              </div>
              <div v-if="!current.isNone" style="font-size:11px; font-weight:700; color:#1f2229;">
                所持数 {{ current.owned }}
              </div>
            </div>
          </div>

          <!-- 1:1 Authentic Price & Balance Strip (Blue Underline Row + Slanted Yellow/Navy Row) -->
          <div v-if="!current.isNone" style="margin-top:6px;">
            <div style="background:#ffe600; color:#1a1c22; font-size:10.5px; font-weight:700; text-align:center; padding:3px 6px; margin-bottom:6px;">
              このチケットは「ファボ」で購入できます
            </div>
            <div style="display:flex; justify-content:space-between; align-items:center; padding:2px 16px 4px; border-bottom:2px solid #1565c0; margin:0 24px 6px; font-size:13px; font-weight:700; color:#1565c0;">
              <span>{{ current.costLabel }}</span>
              <span style="font-size:15px; font-weight:900;">{{ current.costVal }}</span>
            </div>
            <div style="position:relative; height:26px; margin:0 24px; background:#1b2c48; display:flex; align-items:center; justify-content:flex-end; padding-right:16px; color:#ffffff; font-size:15px; font-weight:900;">
              <div style="position:absolute; left:0; top:0; bottom:0; width:46%; background:#ffe100; color:#1c1e26; font-size:11.5px; font-weight:700; display:flex; align-items:center; padding-left:14px; clip-path:polygon(0 0, 88% 0, 100% 100%, 0 100%);">
                {{ current.balanceLabel }}
              </div>
              <span>{{ current.balanceVal }}</span>
            </div>
          </div>
          <div v-else style="font-size:11px; font-weight:500; text-align:center; color:#666;">
            左右でチケットを選び「決定」を押すと確認・撕票アニメーションを再生
          </div>
        </div>
      </div>
    </div>

    <!-- Confirmation & 1:1 Tear-Off Modal (03:20 - 03:22) -->
    <div v-if="phase !== 'browse'" class="chuni-modal-backdrop">
      <div class="chuni-modal" style="width:470px; min-height:280px; display:flex; flex-direction:column; justify-content:space-between; align-items:center;">
        <template v-if="phase === 'confirm'">
          <div class="chuni-modal-header variant-gold" style="width:100%; height:32px; font-size:16px;">
            {{ current.header }}
          </div>
          <div style="font-size:14px; font-weight:700; color:#1c1e26; border-bottom:1.5px solid #2b2d38; padding-bottom:2px; margin-bottom:8px;">
            {{ current.name }}
          </div>
          <div style="background:#c8c9ce; width:88%; padding:16px; display:flex; flex-direction:column; align-items:center;">
            <div style="display:inline-flex; width:236px; height:64px; border-radius:5px; overflow:hidden; box-shadow:0 4px 12px rgba(0,0,0,0.22);">
              <div style="flex:1; display:flex; align-items:center; justify-content:space-between; padding:0 12px; color:#fff; border-right:2px dashed rgba(255,255,255,0.85);" :style="{ background: current.gradient }">
                <span style="font-size:11px; font-weight:700; text-align:left; line-height:1.15;">{{ current.badgeMain }}</span>
                <span style="font-size:26px; font-weight:900;">{{ current.badgeSub }}</span>
              </div>
              <div style="width:44px; background:linear-gradient(160deg, #32353d, #16181d);" />
            </div>
          </div>
          <div style="text-align:center; margin-top:12px;">
            <div style="font-size:16px; font-weight:700; color:#1c1e26;">このチケットを使用しますか？</div>
            <div style="font-size:10px; font-weight:500; color:#d50032;">※今回のプレイのみ有効</div>
          </div>
        </template>

        <template v-else>
          <div style="flex:1; display:flex; flex-direction:column; align-items:center; justify-content:center; width:100%; position:relative;">
            <div style="position:relative; display:inline-flex; width:246px; height:68px; align-items:center; justify-content:center;">
              <div
                style="width:196px; height:64px; border-radius:5px 2px 2px 5px; display:flex; align-items:center; justify-content:space-between; padding:0 12px; color:#fff; box-shadow:0 6px 16px rgba(0,0,0,0.22); animation: chuni-ticket-tear-left 760ms cubic-bezier(0.22, 1, 0.36, 1) forwards;"
                :style="{ background: current.gradient }"
              >
                <span style="font-size:11px; font-weight:700; text-align:left; line-height:1.15;">{{ current.badgeMain }}</span>
                <span style="font-size:26px; font-weight:900;">{{ current.badgeSub }}</span>
              </div>
              <div
                style="width:44px; height:64px; border-radius:2px 5px 5px 2px; background:linear-gradient(160deg, #32353d, #16181d); border-left:2px dashed rgba(255,255,255,0.8); box-shadow:0 6px 14px rgba(0,0,0,0.25); animation: chuni-ticket-tear-right 760ms cubic-bezier(0.22, 1, 0.36, 1) forwards;"
              />
              <div
                style="position:absolute; right:36px; top:-10px; width:84px; height:84px; border-radius:99px; background:radial-gradient(circle, #ffffff 0%, #ff80ab 45%, rgba(255,128,171,0) 75%); pointer-events:none; animation: chuni-ticket-flash 780ms ease-out forwards;"
              />
            </div>

            <div
              v-if="phase === 'used'"
              style="margin-top:26px; font-size:17px; font-weight:700; color:#1c1e26; animation: chuni-fade-in 360ms ease-out both;"
            >
              チケットを使用しました！
            </div>
          </div>
        </template>
      </div>
    </div>

    <ChuniSliderBar
      :preset="phase === 'confirm' ? 'yes-no' : phase === 'used' ? 'next' : 'ticket-select'"
      @press="onPad"
    />
  </div>
</template>
