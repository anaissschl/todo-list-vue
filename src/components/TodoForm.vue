<template>
  <form @submit.prevent="emitSubmit">
    <label for="task-input">Nouvelle tâche</label>
    <input
      id="task-input"
      v-model.trim="text"
      type="text"
      placeholder="Ajouter une tâche…"
      required
    />
    <button type="submit">Ajouter</button>
  </form>
</template>

<script setup>
import { ref } from 'vue'
import { defineEmits } from 'vue'

//déclare les événements personnalisés que le composant peut émettre vers son parent.
const emit = defineEmits(['submit'])
const text = ref('')

//emitSubmit() est appelé au submit du formulaire (@submit.prevent="emitSubmit" dans le template).
function emitSubmit() {
  if (!text.value.trim()) return
  emit('submit', { text: text.value })
  text.value = ''
}
</script>

<style scoped>
form { display: flex; gap: .5rem; margin: 1.25rem 0 2rem; }
input { flex: 1; padding: .65rem .8rem; border: 1px solid #e5e7eb; border-radius: 10px; }
button { padding: .65rem .9rem; border: 1px solid #e5e7eb; border-radius: 10px; background: #111827; color: #fff; }
label { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0,0,0,0); border: 0; }
</style>
