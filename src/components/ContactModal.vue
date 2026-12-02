<script setup>
import { onMounted, onBeforeUnmount } from 'vue'
import { contactModal, closeContact } from '../store.js'
import ContactForm from './ContactForm.vue'

// El modal se cierra con el botón de cerrar, con Cancelar o con la tecla Esc.
// Un clic fuera del formulario no lo cierra.
function onKey(e) {
  if (contactModal.open && e.key === 'Escape') closeContact()
}

onMounted(() => window.addEventListener('keydown', onKey))
onBeforeUnmount(() => window.removeEventListener('keydown', onKey))
</script>

<template>
  <transition name="contact-modal-fade">
    <div v-if="contactModal.open" class="contact-modal-backdrop">
      <div class="contact-modal" role="dialog" aria-modal="true">
        <ContactForm @close="closeContact" />
      </div>
    </div>
  </transition>
</template>