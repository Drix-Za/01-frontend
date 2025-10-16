<template>
  <div id="app" class="todo-container">
    <header class="app-header">
      <h1 class="app-title">Lista de Tareas</h1>
      <p class="app-subtitle">Organizo mis pendientes.</p>
    </header>

    <!-- Controles de filtro -->
    <div class="filters card">
      <button @click="mostrarTodas" class="filter-btn" :class="{ active: filtroActual === 'todas' }">Todas</button>
      <button @click="mostrarCompletadas" class="filter-btn" :class="{ active: filtroActual === 'completadas' }">Completadas</button>
      <button @click="mostrarIncompletas" class="filter-btn" :class="{ active: filtroActual === 'incompletas' }">Incompletas</button>
    </div>

    <!-- Formulario para añadir tarea -->
    <div class="add-form card">
      <input 
        v-model="nuevaTareaTexto" 
        placeholder="Escribe una nueva tarea"
        @keyup.enter="agregarTarea"
        class="input-task"
        aria-label="Nueva tarea"
      >
      <button 
        @click="agregarTarea" 
        :disabled="!nuevaTareaTexto.trim()"
        class="add-button"
        :class="{ 'disabled-btn': !nuevaTareaTexto.trim() }"
      >
        Añadir
      </button>
    </div>

    <!-- Lista de tareas -->
    <main class="task-list-section">
      <ul v-if="tareasFiltradas.length" class="task-list">
        <li 
          v-for="tarea in tareasFiltradas" 
          :key="tarea.id" 
          :class="{ 'task-item': true, 'completada': tarea.completada }"
        >
          <span class="task-text" @click="toggleCompletada(tarea)">
            {{ tarea.texto }}
          </span>
          <button class="delete-btn" @click.stop="eliminarTarea(tarea.id)" aria-label="Eliminar tarea">❌</button>
        </li>
      </ul>
      
      <div v-else class="empty-state card">
        <p>
          <span v-if="error">No pude cargar las tareas. Revisa el error.</span>
          <span v-else>Lista vacía. Empieza a añadir tareas.</span>
        </p>
      </div>
    </main>

    <footer v-if="error" class="error-message">
      Error al conectar con el backend: {{ error }}
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'; // <-- faltaba computed

const API_URL = 'http://localhost:3000/api/tareas';
const tareas = ref([]);
const nuevaTareaTexto = ref('');
const error = ref(null);
const filtroActual = ref('todas');

// --- Obtener tareas ---
async function obtenerTareas() {
  error.value = null;
  try {
    const response = await fetch(API_URL);
    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
    const data = await response.json();
    tareas.value = data.map(t => ({ ...t, completada: t.completada || false }));
  } catch (e) {
    console.error('Fallo al obtener tareas:', e);
    error.value = 'No pude conectar con el backend (asegúrate de que está corriendo en el puerto 3000).';
  }
}

// --- Agregar tarea ---
async function agregarTarea() {
  const texto = nuevaTareaTexto.value.trim();
  if (!texto) return;

  try {
    const response = await fetch(API_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ texto, completada: false })
    });

    if (!response.ok) throw new Error('Error al añadir la tarea.');
    const nuevaTarea = await response.json();
    tareas.value.push({ ...nuevaTarea, completada: nuevaTarea.completada || false });
    nuevaTareaTexto.value = '';
  } catch (e) {
    console.error('Fallo al agregar tarea:', e);
    error.value = 'Fallo al enviar la tarea al servidor.';
  }
}

// --- Alternar completada ---
async function toggleCompletada(tarea) {
  const nuevoEstado = !tarea.completada;

  try {
    const response = await fetch(`${API_URL}/${tarea.id}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ completada: nuevoEstado })
    });

    if (response.ok) {
      const updated = await response.json();
      tarea.completada = updated.completada;
    } else {
      // Si el backend aún no soporta PUT, solo cambio localmente
      tarea.completada = nuevoEstado;
    }
  } catch (e) {
    console.error('Fallo al actualizar tarea:', e);
    tarea.completada = nuevoEstado; // fallback local
  }
}

// --- Eliminar tarea ---
async function eliminarTarea(id) {
  try {
    const response = await fetch(`${API_URL}/${id}`, { method: 'DELETE' });
    if (response.ok) {
      tareas.value = tareas.value.filter(t => t.id !== id);
    } else {
      alert('Error al eliminar la tarea.');
    }
  } catch (e) {
    console.error('Fallo al eliminar tarea:', e);
  }
}

// --- Filtros ---
const tareasFiltradas = computed(() => {
  if (filtroActual.value === 'completadas') {
    return tareas.value.filter(t => t.completada);
  } else if (filtroActual.value === 'incompletas') {
    return tareas.value.filter(t => !t.completada);
  }
  return tareas.value;
});

function mostrarTodas() {
  filtroActual.value = 'todas';
}

function mostrarCompletadas() {
  filtroActual.value = 'completadas';
}

function mostrarIncompletas() {
  filtroActual.value = 'incompletas';
}

onMounted(obtenerTareas);
</script>

<style scoped>
:root {
  --color-primary: #42b883;
  --color-secondary: #35495e;
  --color-background: #f4f6f8;
  --color-text: #333;
  --color-border: #ddd;
  --color-shadow: rgba(0, 0, 0, 0.08);
}

#app {
  max-width: 700px;
  margin: 40px auto;
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  padding: 20px;
  background-color: var(--color-background);
  border-radius: 12px;
  box-shadow: 0 10px 30px var(--color-shadow);
}

.app-header {
  text-align: center;
  margin-bottom: 30px;
}

.app-title {
  color: var(--color-secondary);
  font-size: 2.2em;
  margin-bottom: 5px;
}

.app-subtitle {
  color: var(--color-text);
  font-size: 1.1em;
  font-style: italic;
  margin: 0;
}

.add-form {
  display: flex;
  gap: 10px;
  margin-bottom: 30px;
}

.card {
  background: white;
  padding: 15px;
  border-radius: 8px;
  box-shadow: 0 4px 12px var(--color-shadow);
}

.input-task {
  flex-grow: 1;
  padding: 12px 15px;
  border: 2px solid var(--color-border);
  border-radius: 6px;
  font-size: 1em;
  transition: border-color 0.3s;
}

.input-task:focus {
  border-color: var(--color-primary);
  outline: none;
}

.add-button {
  padding: 12px 20px;
  background-color: var(--color-primary);
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
  transition: background-color 0.3s, transform 0.1s;
}

.add-button:hover:not(:disabled) {
  background-color: #3aa873;
  transform: translateY(-1px);
}

.disabled-btn {
  background-color: #999 !important;
  cursor: not-allowed !important;
}

.task-list {
  list-style-type: none;
  padding: 0;
}

.task-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px;
  border-bottom: 1px solid var(--color-border);
  background-color: white;
  transition: background-color 0.3s;
}

.task-item:hover {
  background-color: #f9f9f9;
}

.task-text {
  flex-grow: 1;
  font-size: 1.1em;
  color: var(--color-text);
  cursor: pointer;
}

.completada {
  text-decoration: line-through;
  color: #a0a0a0;
  background-color: #f0f0f0;
}

.delete-btn {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 1.2em;
  opacity: 0.7;
  transition: opacity 0.2s, transform 0.2s;
}

.delete-btn:hover {
  opacity: 1;
  transform: scale(1.1);
}

.empty-state {
  text-align: center;
  padding: 30px;
  color: var(--color-secondary);
  font-style: italic;
}

.error-message {
  margin-top: 20px;
  padding: 10px;
  background-color: #ffebeb;
  color: #cc0000;
  border: 1px solid #cc0000;
  border-radius: 4px;
  font-weight: bold;
  text-align: center;
}

.filters {
  display: flex;
  justify-content: space-around;
  margin-bottom: 20px;
  padding: 10px;
}

.filter-btn {
  background-color: var(--color-secondary);
  color: blue;
  border: none;
  padding: 10px 16px;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
  transition: background-color 0.2s, transform 0.1s;
}

.filter-btn.active {
  background-color: var(--color-primary);
  transform: scale(1.05);
}
</style>
