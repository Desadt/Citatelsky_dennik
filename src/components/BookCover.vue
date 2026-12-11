<script setup>
defineProps({
  title: { type: String, required: true },
  size: { type: String, default: 'card' }
})
</script>

<template>
  <div class="book-cover" :class="`book-cover--${size}`">
    <div class="book-cover__placeholder">
      <span>{{ title }}</span>
    </div>
  </div>
</template>