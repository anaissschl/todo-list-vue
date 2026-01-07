<script setup>
import { defineProps, defineEmits, ref, nextTick } from 'vue'

defineProps({ tasks: { type: Array, default: () => [] } })
const emit = defineEmits(['delete', 'edit'])

const editingId = ref(null) //l’id de la tâche actuellement en mode édition (ou null si aucune).
const draftText = ref('') //le texte en cours d’édition (ce que tape l’utilisateur dans l’input).

// On stocke les input par id
const editInputs = new Map()
function setEditInputRef(id, el) {
  if (el) editInputs.set(id, el)
}

function startEdit(task) {
  editingId.value = task.id
  draftText.value = task.text
  nextTick(() => {
    const el = editInputs.get(task.id)
    if (el && typeof el.focus === 'function') el.focus()
  })
}

function cancelEdit() {
  editingId.value = null
  draftText.value = ''
}

function confirmEdit(id) {
  const value = (draftText.value || '').trim()
  if (!value) return
  emit('edit', { id, text: value })
  cancelEdit()
}
</script>

<template>
  <ul v-if="tasks?.length" class="list">
    <li v-for="task in tasks" :key="task.id" class="row">
      <template v-if="editingId !== task.id">
        <span>{{ task.text }}</span>
        <section class="actions">
          <button type="button" class="neutre" @click="startEdit(task)">Éditer</button>
          <button type="button" class="supprimer" @click="emit('delete', task.id)">Supprimer</button>
        </section>
      </template>

      <template v-else>
        <input
          :ref="el => setEditInputRef(task.id, el)"
          v-model.trim="draftText"
          type="text"
          class="edit-input"
          :placeholder="task.text"
          @keyup.enter="confirmEdit(task.id)"
          @keyup.esc="cancelEdit"
        />
        <section class="actions">
          <button type="button" class="valide" @click="confirmEdit(task.id)">Valider</button>
          <button type="button" class="neutre" @click="cancelEdit">Annuler</button>
        </section>
      </template>
    </li>
  </ul>
  <p v-else id="empty">Aucune tâche pour le moment.</p>
</template>


<style scoped>
.list { display: grid; gap: .5rem; }
.row {
  display: flex; align-items: center; justify-content: space-between;
  gap: .75rem;
  padding: .75rem 1rem; border: 1px solid #e5e7eb; border-radius: 12px; background: #fff;
}
span { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; padding-right: .5rem; }
.actions { display: flex; gap: .5rem; flex-shrink: 0; }
.valide { padding: .4rem .7rem; border: 1px solid #2563eb; color: #fff; background: #2563eb; border-radius: 8px; }
.neutre { padding: .4rem .7rem; border: 1px solid #e5e7eb; background: #fff; border-radius: 8px; }
.supprimer { padding: .4rem .7rem; border: 1px solid #ef4444; color: #ef4444; background: #fff; border-radius: 8px; }
.supprimer:hover { background: #fef2f2; }
.edit-input {
  flex: 1; min-width: 0;
  padding: .5rem .6rem; border: 1px solid #e5e7eb; border-radius: 8px;
}
#empty { color: #6b7280; }
li > section> button{
  display:none;
}
li:hover > section > button{
  display:inline-block;
}
</style>