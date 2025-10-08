<script setup>
import InputSearch from '@/components/InputSearch.vue'
import ContactList from '@/components/ContactList.vue'
import ContactCard from '@/components/ContactCard.vue'
import ContactForm from '@/components/ContactForm.vue'
import { ref } from 'vue'

const selectedContact = ref(null)
const searchKeyword = ref('')
const showForm = ref(false)
const contactListRef = ref(null)

const toggleForm = () => {
  showForm.value = !showForm.value
}

const addContact = (newContact) => {
  if (contactListRef.value) {
    contactListRef.value.addContact(newContact)
  }
  showForm.value = false // Ẩn form sau khi lưu
}
</script>

<template>
  <div>
    <InputSearch @search="searchKeyword = $event" />

    <div class="row mt-3">
      <div class="col-md-5">
        <ContactList
          ref="contactListRef"
          :searchKeyword="searchKeyword"
          @select="selectedContact = $event"
          @add-click="toggleForm"
        />
      </div>

      <div class="col-md-7">
        <ContactCard v-if="!showForm" :contact="selectedContact" />
        <ContactForm v-else @add="addContact" />
      </div>
    </div>
  </div>
</template>
