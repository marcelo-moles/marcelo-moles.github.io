<script setup>
import { ref, watch, onMounted, onBeforeUnmount } from 'vue'
import { contactModal, closeContact } from '../store.js'
import ContactForm from './ContactForm.vue'

const dialog = ref(null)

function lockPage(locked) {
  document.documentElement.classList.toggle('modal-open', locked)
}

// Abre o cierra el <dialog> nativo según el estado de la tienda
watch(() => contactModal.open, (open) => {
  const el = dialog.value
  if (!el) return
  if (open && !el.open) {
    el.showModal()
    lockPage(true)
  } else if (!open && el.open) {
    el.close()
  }
})

// Se dispara también al cerrar con Esc: sincronizamos la tienda
function onNativeClose() {
  lockPage(false)
  closeContact()
}

// Un clic en el fondo no cierra el modal. Solo lo hacen la X, Cancelar o Esc.
function onBackdropClick() {}

onMounted(() => {
  dialog.value?.addEventListener('close', onNativeClose)
})

onBeforeUnmount(() => {
  dialog.value?.removeEventListener('close', onNativeClose)
  lockPage(false)
})
</script>

<template>
  <dialog ref="dialog" class="contact-dialog" @click="onBackdropClick">
    <ContactForm v-if="contactModal.open" @close="closeContact" />
  </dialog>
</template>