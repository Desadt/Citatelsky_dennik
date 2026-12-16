<script setup>
import { reactive, ref } from 'vue'
import { STATUSES, CATEGORIES } from '@/constants'

const emit = defineEmits(['save'])

const form = reactive({
  title: '',
  author: '',
  pages: 1,
  category: CATEGORIES[0],
  status: 'to-read',
  note: ''
})
const error = ref('')

function submit() {
  if (!form.title.trim()) {
    error.value = 'Názov knihy je povinný.'
    return
  }
  if (Number(form.pages) < 1) {
    error.value = 'Počet strán musí byť aspoň 1.'
    return
  }
  if (form.title.trim().length > 60) {
    error.value = 'Názov môže mať najviac 60 znakov.'
    return
  }
  error.value = ''
  emit('save', {
  ...form,
  title: form.title.trim(),
  pages: Number(form.pages)
  })
}
</script>

<template>
  <form class="card card-body shadow-sm" @submit.prevent="submit">
    <div class="mb-3">
      <label class="form-label">Názov</label>
      <input v-model="form.title" type="text" class="form-control" maxlength="56"/>
    </div>
    <div class="mb-3">
      <label class="form-label">Autor</label>
      <input v-model="form.author" type="text" class="form-control" />
    </div>
    <div class="mb-3">
      <label class="form-label">Počet strán</label>
      <input v-model.number="form.pages" type="number" min="1" class="form-control" />
    </div>
    <div class="mb-3">
      <label class="form-label">Kategória</label>
      <select v-model="form.category" class="form-select">
        <option v-for="cat in CATEGORIES" :key="cat" :value="cat">{{ cat }}</option>
      </select>
    </div>
    <div class="mb-3">
      <label class="form-label">Stav</label>
      <select v-model="form.status" class="form-select">
        <option v-for="(label, value) in STATUSES" :key="value" :value="value">{{ label }}</option>
      </select>
    </div>
    <div class="mb-3">
      <label class="form-label">Poznámka</label>
      <textarea v-model="form.note" rows="3" class="form-control"></textarea>
    </div>

    <div v-if="error" class="alert alert-danger py-2">{{ error }}</div>
    <button type="submit" class="btn btn-primary">Uložiť knihu</button>
  </form>
</template>