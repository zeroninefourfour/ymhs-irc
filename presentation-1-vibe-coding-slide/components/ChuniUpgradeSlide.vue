<script setup lang="ts">
import { ref } from 'vue'
import ChuniHeader from './ChuniHeader.vue'
import ChuniModal from './ChuniModal.vue'
import ChuniSliderBar from './ChuniSliderBar.vue'

const showConfirm = ref(false)

const onPad = (id: string) => {
  if (id === 'yes') showConfirm.value = !showConfirm.value
  else if (id === 'no') showConfirm.value = false
}
</script>

<template>
  <div class="chuni-stage">
    <ChuniHeader title="LOGIN" subtitle="チュウニズムへようこそ！" :time="30" />

    <div style="position:absolute; inset:90px 0 44px; display:flex; align-items:center; justify-content:center;">
      <ChuniModal header="下記URL利用規約に同意の上、バージョンアップを行いますか？" header-variant="magenta" width="580px" show-icons>
        <div style="display:flex; align-items:center; justify-content:center; gap:26px; padding:22px 0;">
          <div style="padding:10px 20px; border-radius:8px; border:2px solid #9fa8da; font-family:'Noto Sans TC',sans-serif; font-size:24px; font-weight:900; color:#3949ab;">
            CHUNITHM VERSE
          </div>
          <div style="font-size:28px; font-weight:900; color:#6e1c23;">»</div>
          <div style="padding:10px 20px; border-radius:8px; border:2px solid #ff8a65; background:#fff8e1; font-family:'Noto Sans TC',sans-serif; font-size:24px; font-weight:900; color:#e65100;">
            CHUNITHM Mate
          </div>
        </div>

        <div style="display:flex; align-items:center; justify-content:space-between; border-top:1px solid #e2e5ed; padding:12px 18px 4px;">
          <div style="font-size:12px; color:#4a4d57; line-height:1.5;">
            引き継ぎ内容については下記URLを確認してください<br />
            <strong style="color:#1c1e26;">https://chunithm.sega.jp/</strong>
          </div>
          <svg width="64" height="64" viewBox="0 0 24 24" style="border:1px solid #cfd3de; padding:4px; background:#fff;">
            <path fill="#1f2024" d="M2 2h7v7H2V2zm2 2v3h3V4H4zm11-2h7v7h-7V2zm2 2v3h3V4h-3zM2 15h7v7H2v-7zm2 2v3h3v-3H4zm8-6h2v2h-2v-2zm3 0h2v2h-2v-2zm-3 3h2v2h-2v-2zm3 3h2v2h-2v-2zm3-3h2v5h-2v-5zm-6 3h2v2h-2v-2z" />
          </svg>
        </div>
      </ChuniModal>
    </div>

    <div v-if="showConfirm" class="chuni-modal-backdrop" @click.self="showConfirm = false">
      <ChuniModal header-variant="none" width="460px">
        <div style="text-align:center; padding:34px 12px; font-size:18px; font-weight:700; color:#1c1e26;">
          バージョンアップしてよろしいですか？
        </div>
      </ChuniModal>
    </div>

    <ChuniSliderBar preset="yes-no" :credits="1" @press="onPad" />
  </div>
</template>
