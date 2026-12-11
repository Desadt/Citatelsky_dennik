<script setup>
import { STATUSES, CATEGORIES } from '@/constants'

const search = defineModel('search', { default: '' })
const status = defineModel('status', { default: 'all' })
const category = defineModel('category', { default: 'all' })

const statusOptions = { all: 'Všetky', ...STATUSES }
</script>

<template>
  <div class="row g-2 mb-4">
    <div class="col-md-5">
      <input v-model="search" type="search" class="form-control" placeholder="Hľadať podľa názvu..." />
    </div>
    <div class="col-md-3">
      <select v-model="status" class="form-select">
        <option v-for="(label, value) in statusOptions" :key="value" :value="value">{{ label }}</option>
      </select>
    </div>
    <div class="col-md-4">
      <select v-model="category" class="form-select">
        <option value="all">Všetky kategórie</option>
        <option v-for="cat in CATEGORIES" :key="cat" :value="cat">{{ cat }}</option>
      </select>
    </div>
  </div>
</template>