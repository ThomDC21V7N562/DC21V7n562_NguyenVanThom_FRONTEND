<template>
  <div class="card">
    <div class="card-header fw-bold">
      Danh bạ <i class="fas fa-address-book"></i>
    </div>

    <ul class="list-group list-group-flush" v-if="filteredContacts.length">
      <li
        v-for="(contact, index) in filteredContacts"
        :key="index"
        :class="['list-group-item', { active: selectedContact === contact }]"
        @click="selectContact(contact)"
      >
        {{ contact.name }}
      </li>
    </ul>

    <!-- Không có kết quả -->
    <div v-else class="p-3 text-muted fst-italic text-center">
      Không có người này trong danh bạ.
    </div>

    <div class="card-footer d-flex justify-content-between mt-2">
        
      <button class="btn btn-primary btn-sm" @click="refreshList">Làm mới</button>
      <button class="btn btn-success btn-sm" @click="$emit('add-click')">+ Thêm mới</button>
      <button class="btn btn-danger btn-sm" @click="clearAll">Xóa tất cả</button>
    </div>
  </div>
</template>

<script setup>

import { ref, computed } from 'vue'


const props = defineProps({
  searchKeyword: String
})
const emit = defineEmits(['select', 'update:contacts'])

const originalContacts = [
  {
    name: 'Bùi Võ Quốc Bảo',
    email: 'baobui@gmail.com',
    address: 'Cần Thơ',
    phone: '0962788899',
    favorite: true,
    job: 'Kỹ sư phần mềm',
    hobby: 'Chơi guitar'
  },
  {
    name: 'Võ Ngọc Giang',
    email: 'giangvo@gmail.com',
    address: 'Đà Nẵng',
    phone: '0912345678',
    favorite: false,
    job: 'Nhà thiết kế đồ họa',
    hobby: 'Vẽ và du lịch'
  },
  {
    name: 'Đặng Quốc Thảo',
    email: 'thao.dang@gmail.com',
    address: 'Hà Nội',
    phone: '0987654321',
    favorite: false,
    job: 'Giáo viên tiếng Anh',
    hobby: 'Đọc sách'
  }
]

const contacts = ref([...originalContacts])
const selectedContact = ref(null)

const filteredContacts = computed(() => {
  if (!props.searchKeyword) return contacts.value
  return contacts.value.filter(c =>
    Object.values(c)
      .join(' ')
      .toLowerCase()
      .includes(props.searchKeyword.toLowerCase())
  )
})

const selectContact = (contact) => {
  selectedContact.value = contact
  emit('select', contact)
}

const refreshList = () => {
  contacts.value = [...originalContacts]
  selectedContact.value = null
  emit('select', null)
}

const addContact = () => {
  const name = prompt('Nhập tên liên hệ:')
  if (!name) return
  const email = prompt('Nhập email:')
  const address = prompt('Nhập địa chỉ:')
  const phone = prompt('Nhập số điện thoại:')
  const job = prompt('Nhập nghề nghiệp:')
  const hobby = prompt('Nhập sở thích:')
  contacts.value.push({
    name,
    email,
    address,
    phone,
    favorite: false,
    job,
    hobby
  })
}

const clearAll = () => {
  if (confirm('Bạn có chắc muốn xóa tất cả liên hệ?')) {
    contacts.value = []
    selectedContact.value = null
    emit('select', null)
  }
}
</script>
