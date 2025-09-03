<script setup>
import { inject } from 'vue'

const notificationState = inject('notificationState')
const closeToast = inject('closeToast')

const toastClass = (type) => {
  return `bg-${type}`
}
</script>

<template>
  <div class="toast-container position-fixed top-0 end-0 p-3" style="z-index: 1050">
    <div
      v-for="msg in notificationState.messages"
      :key="msg.id"
      class="toast show align-items-center text-white border-0"
      :class="toastClass(msg.type)"
    >
      <div class="d-flex">
        <div class="toast-body">{{ msg.text }}</div>
        <button
          type="button"
          class="btn-close btn-close-white me-2 m-auto"
          @click="closeToast(msg.id)"
        ></button>
      </div>
    </div>
  </div>
</template>
