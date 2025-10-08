<template>
  <div class="card">
    <div class="card-header fw-bold">
      Chi tiết Liên hệ <i class="fas fa-id-card"></i>
    </div>
    <div class="card-body" v-if="contact">
      <p><strong>Tên:</strong> {{ contact.name }}</p>
      <p><strong>E-mail:</strong> {{ contact.email }}</p>
      <p><strong>Địa chỉ:</strong> {{ contact.address }}</p>
      <p><strong>Điện thoại:</strong> {{ contact.phone }}</p>
      <p><strong>Nghề nghiệp:</strong> 💼 {{ contact.job }}</p>
      <p><strong>Sở thích:</strong> ⭐ {{ contact.hobby }}</p>
      <p>
        <strong>Liên hệ yêu thích:</strong>
        <span v-if="contact.favorite" class="text-success">✔ Có</span>
        <span v-else class="text-muted">Không</span>
      </p>
    </div>
    <div v-else class="card-body text-muted fst-italic">
      Chọn một liên hệ để xem chi tiết...
    </div>
  </div>
</template>

<script setup>
defineProps({
  contact: Object
})
</script>
