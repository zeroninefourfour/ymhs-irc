<script setup lang="ts">
import { ref } from 'vue'
import ChuniHeader from './ChuniHeader.vue'
import ChuniSliderBar from './ChuniSliderBar.vue'
import ChuniModal from './ChuniModal.vue'

// 0 = Stamp Grid (Day 1 slam), 1 = 5,000 ファボ, 2 = STANDARD Ticket, 3 = EXP Boost 6倍
const step = ref(0)
const stampKey = ref(0)

const nextStep = () => {
  step.value = (step.value + 1) % 4
  if (step.value === 0) stampKey.value++
}
</script>

<template>
  <div class="chuni-stage">
    <ChuniHeader title="LOGIN" subtitle="チュウニズムへようこそ！" :time="10" />

    <div style="position:absolute; inset:90px 0 48px; display:flex; align-items:center; justify-content:center;">
      <!-- Expanding White-Gold Shockwave Ring (1:1 02:07.5 Item Get Transition) -->
      <div
        v-if="step > 0"
        :key="`ring-${step}`"
        style="position:absolute; width:460px; height:460px; border-radius:999px; border:28px solid #fffbe0; box-shadow:0 0 60px 24px rgba(255,245,157,0.9), inset 0 0 50px 14px rgba(255,255,255,0.95); pointer-events:none; z-index:45; animation: chuni-shockwave-ring 960ms cubic-bezier(0.16, 1, 0.3, 1) forwards;"
      />

      <!-- Step 0: Login Bonus Stamp Grid -->
      <ChuniModal v-if="step === 0" :key="`stamp-${stampKey}`" header="【祝】Mate ログインボーナス" header-variant="gold" width="580px">
        <div style="text-align:center; margin-bottom:10px;">
          <div style="font-size:11px; font-weight:800; color:#555; border-bottom:1px solid #ccc; display:inline-block; padding:0 18px 2px;">
            期間内ログイン
          </div>
          <div style="margin-top:4px; display:flex; align-items:baseline; justify-content:center; gap:6px;">
            <span style="font-family:'Noto Sans TC',sans-serif; font-size:36px; font-weight:900; color:#ffb300; text-shadow:0 2px 0 #8a4b00;">1</span>
            <span style="font-size:15px; font-weight:700; color:#333;">日 達成！</span>
          </div>
        </div>

        <div style="display:grid; grid-template-columns:repeat(5, 1fr); gap:6px; background:#c5c7cf; padding:8px; border-radius:4px;">
          <div
            v-for="day in 10"
            :key="day"
            style="position:relative; height:74px; background:#e3e5ec; border-radius:3px; display:flex; flex-direction:column; align-items:center; justify-content:space-between; padding:3px 4px 5px; overflow:hidden;"
            :style="day <= 3 ? { background: '#fff', border: '1.5px solid #e6007e' } : {}"
          >
            <div
              style="width:100%; text-align:center; font-size:9px; font-weight:900; color:#fff; border-radius:2px;"
              :style="{ background: day <= 3 ? '#e6007e' : '#9aa0ad' }"
            >
              {{ day }}日目
            </div>
            <div v-if="day <= 3" style="font-size:11px; font-weight:900; color:#e67e00; text-align:center; line-height:1.1;">
              <div>Fabo</div>
              <div style="font-size:10px; color:#333;">{{ day === 1 ? '50,000' : day === 2 ? '50,000' : '100,000' }}</div>
            </div>
            <div v-else style="font-size:9px; color:#999; font-weight:700;">—</div>

            <!-- Animated Day 1 Stamp Slam -->
            <div
              v-if="day === 1"
              style="position:absolute; right:4px; bottom:4px; width:30px; height:30px; border-radius:99px; border:3px solid #e6007e; background:rgba(255,255,255,0.92); color:#e6007e; font-size:14px; font-weight:900; display:flex; align-items:center; justify-content:center; animation: chuni-stamp-drop 680ms cubic-bezier(0.34, 1.56, 0.64, 1) 460ms both;"
            >
              済
            </div>
          </div>
        </div>

        <div style="text-align:center; font-size:11.5px; font-weight:500; color:#444; margin-top:10px;">
          期間内にログインしてアイテムをゲットしよう！
        </div>
      </ChuniModal>

      <!-- Step 1: Item Get — 5,000 ファボ -->
      <ChuniModal v-else-if="step === 1" key="item-1" header="アイテムを入手しました！" header-variant="gold" width="540px">
        <div style="text-align:center; padding:18px 0 10px; animation: chuni-item-modal-burst 760ms var(--chuni-ease-bounce) both;">
          <div style="display:inline-flex; flex-direction:column; align-items:center; justify-content:center; width:96px; height:96px; border-radius:16px; background:linear-gradient(135deg, #fff59d, #ffb300); border:3px solid #fff; box-shadow:0 6px 18px rgba(255,152,0,0.4);">
            <span style="font-family:'Noto Sans TC',sans-serif; font-size:22px; font-weight:900; color:#c62828;">Fabo</span>
            <span style="font-family:'Noto Sans TC',sans-serif; font-size:24px; font-weight:900; color:#4e2600;">5,000</span>
          </div>
          <div style="margin-top:14px; font-size:16px; font-weight:700; color:#222; border-bottom:1.5px solid #d5d8e0; padding-bottom:6px; width:72%; margin-inline:auto;">
            ファボ
          </div>
          <div style="margin-top:6px; font-size:10.5px; color:#666;">1日1回ログインボーナス</div>
        </div>
      </ChuniModal>

      <!-- Step 2: Item Get — STANDARD Ticket -->
      <ChuniModal v-else-if="step === 2" key="item-2" header="アイテムを入手しました！" header-variant="gold" width="540px">
        <div style="text-align:center; padding:22px 0 10px; animation: chuni-item-modal-burst 760ms var(--chuni-ease-bounce) both;">
          <div style="display:inline-flex; width:260px; height:76px; border-radius:6px; overflow:hidden; box-shadow:0 6px 18px rgba(0,0,0,0.22);">
            <div style="flex:1; background:linear-gradient(135deg, #ffe042 0%, #ff8c00 100%); display:flex; flex-direction:column; align-items:center; justify-content:center; color:#fff; border-right:2px dashed rgba(255,255,255,0.75);">
              <span style="font-size:10px; font-weight:900; letter-spacing:0.12em;">CHUNITHM-NET</span>
              <span style="font-family:'Noto Sans TC',sans-serif; font-size:26px; font-weight:900; letter-spacing:0.06em; text-shadow:0 2px 4px rgba(0,0,0,0.3);">STANDARD</span>
            </div>
            <div style="width:54px; background:linear-gradient(160deg, #32353d, #18191e);" />
          </div>
          <div style="margin-top:16px; font-size:15px; font-weight:700; color:#222; border-bottom:1.5px solid #d5d8e0; padding-bottom:6px; width:76%; margin-inline:auto;">
            CHUNITHM-NETスタンダードチケット
          </div>
          <div style="margin-top:6px; font-size:10.5px; color:#666;">ゲキチュウマイ-NETスタンダードコースの特典です</div>
        </div>
      </ChuniModal>

      <!-- Step 3: Item Get — CHARACTER EXP BOOST 6倍 -->
      <ChuniModal v-else key="item-3" header="アイテムを入手しました！" header-variant="gold" width="540px">
        <div style="text-align:center; padding:22px 0 10px; animation: chuni-item-modal-burst 760ms var(--chuni-ease-bounce) both;">
          <div style="display:inline-flex; width:260px; height:76px; border-radius:6px; overflow:hidden; box-shadow:0 6px 18px rgba(0,0,0,0.22);">
            <div style="flex:1; background:linear-gradient(135deg, #c6ff00 0%, #2e7d32 100%); display:flex; align-items:center; justify-content:space-between; padding:0 14px; color:#fff; border-right:2px dashed rgba(255,255,255,0.75);">
              <div style="text-align:left; line-height:1.15;">
                <div style="font-size:13px; font-weight:900;">CHARACTER</div>
                <div style="font-size:11px; font-weight:800;">EXP BOOST</div>
              </div>
              <div style="font-family:'Noto Sans TC',sans-serif; font-size:34px; font-weight:900; text-shadow:0 2px 4px rgba(0,0,0,0.35);">6倍</div>
            </div>
            <div style="width:54px; background:linear-gradient(160deg, #32353d, #18191e);" />
          </div>
          <div style="margin-top:16px; font-size:15px; font-weight:700; color:#222; border-bottom:1.5px solid #d5d8e0; padding-bottom:6px; width:76%; margin-inline:auto;">
            キャラクターEXPブースト×6.0倍チケット
          </div>
          <div style="margin-top:6px; font-size:10.5px; color:#666;">クリック「次へ」でスタンプ演出を再生</div>
        </div>
      </ChuniModal>
    </div>

    <ChuniSliderBar preset="next" @press="nextStep" />
  </div>
</template>
