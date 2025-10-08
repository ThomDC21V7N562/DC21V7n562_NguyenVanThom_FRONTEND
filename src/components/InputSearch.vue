<template>
  <div class="input-group">
    <input
      type="text"
      class="form-control"
      placeholder="Nhập thông tin cần tìm"
      v-model="keyword"
      @keyup.enter="emitSearch"
    />
    <button class="btn btn-outline-secondary" @click="emitSearch">
      <i class="fas fa-search"></i> Tìm kiếm
    </button>
  </div>
</template>

<script setup>
import { ref, defineEmits } from 'vue'

const keyword = ref('')
const emit = defineEmits(['search'])

const emitSearch = () => {
  emit('search', keyword.value.trim())
}
</script>
