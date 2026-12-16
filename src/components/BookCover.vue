<script setup>
import { ref, computed } from 'vue'
import { DEFAULT_COVER } from '@/constants'

const MAX_TITLE_LENGTH = 40

const props = defineProps({
  src: { type: String, default: '' },
  title: { type: String, required: true },
  size: { type: String, default: 'card' }
})

const failed = ref(false)

const imageSrc = computed(() =>
  props.src && !failed.value ? props.src : DEFAULT_COVER
)

function onImageError() {
  if (props.src && !failed.value) failed.value = true
}

const shortTitle = computed(() =>
  props.title.length > MAX_TITLE_LENGTH
    ? props.title.slice(0, MAX_TITLE_LENGTH).trimEnd() + '…'
    : props.title
)
</script>

<template>
  <div class="card h-100 shadow-sm">
    <div class="pt-3 px-3">
      <div class="book-cover" :class="`book-cover--${size}`">
        <img :src="imageSrc" :alt="`Obal knihy ${title}`" loading="lazy" @error="onImageError" />
        <div class="book-cover__title">
          <span>{{ shortTitle }}</span>
        </div>
      </div>
    </div>
  </div>
</template>