<script setup lang="ts">
withDefaults(defineProps<{
  header?: string
  headerVariant?: 'magenta' | 'gold' | 'navy' | 'none'
  headerSize?: 'sm' | 'md' | 'lg' | 'xl'
  width?: string
  height?: string
  bodyPadding?: string
}>(), {
  header: '',
  headerVariant: 'magenta',
  headerSize: 'sm',
  width: '560px',
  height: '',
  bodyPadding: '',
})
</script>

<template>
  <div class="chuni-modal" :style="{ width, ...(height ? { height } : {}) }">
    <div class="chuni-modal-inner">
      <div
        v-if="header && headerVariant !== 'none'"
        class="chuni-modal-header"
        :class="[`variant-${headerVariant}`, headerSize !== 'sm' ? `is-${headerSize}` : '']"
      >
        <span>{{ header }}</span>
      </div>
      <div class="chuni-modal-body" :style="bodyPadding ? { padding: bodyPadding } : {}">
        <slot />
      </div>
    </div>
    <slot name="overlay" />
  </div>
</template>
