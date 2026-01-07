<template>
  <main>
    <span>{{ tasks.length }}</span>

    <h1>TO DO LIST</h1>
    <p>
      Saisissez quelque chose à faire et cliquez sur <i>Ajouter</i>
    </p>

    <!-- Formulaire d'ajout -->
    <TodoForm @submit="onCreateTask" />

    <!-- Supression et édition des taches -->
    <TodoList :tasks="tasks"
    @delete="onDeleteTask"
    @edit="onEditTask" />
    
  </main>
</template>

<script setup>
import { ref } from 'vue'
import TodoForm from './components/TodoForm.vue'
import TodoList from './components/TodoList.vue'

const tasks = ref([])

/** Génère un id unique (fallback si crypto indisponible) */
function uid() {
  try { return crypto.randomUUID() } catch { return Date.now().toString(36) + Math.random().toString(36).slice(2) }
}

function onCreateTask(payload) {
  const text = (payload?.text || '').trim()
  if (!text) return
  tasks.value.push({
    id: uid(),
    text,
    done: false,
  })
}
function onDeleteTask(id) {
  tasks.value = tasks.value.filter(t => t.id !== id)
}
function onEditTask(payload) {
  const { id, text } = payload || {}
  const value = (text ?? '').trim()
  if (!id || !value) return
  const i = tasks.value.findIndex(t => t.id === id)
  if (i !== -1) tasks.value[i] = { ...tasks.value[i], text: value }
}

</script>

<style scoped>
main {
  position: relative;
  max-width: 720px;
  margin: 4rem auto;
  padding: 2rem 1.5rem 3rem;
  border: 1px solid #e5e7eb;
  border-radius: 16px;
}
span {
  position: absolute;
  top: 1rem;
  right: 1rem;
  display: inline-block;
  padding: 0.35rem 0.65rem;
  font-size: 0.875rem;
  background: #f3f4f6;
  border: 1px solid #e5e7eb;
  border-radius: 999px;
}
p { color: #4b5563; }
</style>
