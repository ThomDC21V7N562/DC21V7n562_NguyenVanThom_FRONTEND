<template>
  <div class="card mt-3">
    <div class="card-header fw-bold">Thêm Liên hệ</div>
    <div class="card-body">
      <form @submit.prevent="submitForm">
        <div class="mb-3">
          <label class="form-label">Tên</label>
          <input type="text" class="form-control" v-model="form.name" required />
        </div>

        <div class="mb-3">
          <label class="form-label">E-mail</label>
          <input type="email" class="form-control" v-model="form.email" required />
        </div>

        <div class="mb-3">
          <label class="form-label">Địa chỉ</label>
          <input type="text" class="form-control" v-model="form.address" />
        </div>

        <div class="mb-3">
          <label class="form-label">Điện thoại</label>
          <input type="text" class="form-control" v-model="form.phone" />
        </div>

        <div class="mb-3">
          <label class="form-label">Nghề nghiệp</label>
          <input type="text" class="form-control" v-model="form.job" />
        </div>

        <div class="mb-3">
          <label class="form-label">Sở thích</label>
          <input type="text" class="form-control" v-model="form.hobby" />
        </div>

        <div class="form-check mb-3">
          <input type="checkbox" id="favorite" class="form-check-input" v-model="form.favorite" />
          <label for="favorite" class="form-check-label">Liên hệ yêu thích</label>
        </div>

        <button type="submit" class="btn btn-primary">
          <i class="fas fa-save"></i> Lưu
        </button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const emit = defineEmits(['add'])

const form = ref({
  name: '',
  email: '',
  address: '',
  phone: '',
  job: '',
  hobby: '',
  favorite: false
})

const submitForm = () => {
  if (!form.value.name || !form.value.email) {
    alert('Vui lòng nhập tên và email!')
    return
  }

  emit('add', { ...form.value })

  // Reset form sau khi thêm
  form.value = {
    name: '',
    email: '',
    address: '',
    phone: '',
    job: '',
    hobby: '',
    favorite: false
  }
}
</script>
