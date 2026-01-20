<template>
  <div id="app" class="todo-container">
    <header class="app-header">
      <h1 class="app-title">Lista de Tareas</h1>
    </header>

    <div class="filters card">
      <button @click="mostrarTodas" class="filter-btn" :class="{ active: filtroActual === 'todas' }">Todas</button>
      <button @click="mostrarCompletadas" class="filter-btn" :class="{ active: filtroActual === 'completadas' }">Completadas</button>
      <button @click="mostrarIncompletas" class="filter-btn" :class="{ active: filtroActual === 'incompletas' }">Incompletas</button>
    </div>

    <div class="add-form card">
      <input 
        v-model="nuevaTareaNombre" 
        placeholder="Nombre de la tarea"
        @keyup.enter="agregarTarea"
        class="input-task"
        aria-label="Nombre de la nueva tarea"
      >

      <div class="input-group">
        <span class="state-label">¿Completada?:</span>
        
        <select 
          v-model="nuevaTareaEstado" 
          class="input-task select-task"
          aria-label="Estado de la nueva tarea"
        >
          <option value="Incompleta">No</option>
          <option value="Completada">Sí</option>
        </select>
      </div>
      <button 
        @click="agregarTarea" 
        :disabled="!nuevaTareaNombre.trim()"
        class="add-button"
        :class="{ 'disabled-btn': !nuevaTareaNombre.trim() }"
      >
        Añadir
      </button>
    </div>

    <main class="task-list-section">
      <ul v-if="tareasFiltradas.length" class="task-list">
        <li 
          v-for="tarea in tareasFiltradas" 
          :key="tarea.id" 
          :class="{ 'task-item': true, 'completada': tarea.completada }"
        >
          <div class="task-details">
            <span class="task-text" @click="toggleCompletada(tarea)">
              {{ tarea.texto }}
            </span>
            <span class="task-state">
              Estado: {{ tarea.estado }} 
            </span>
          </div>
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
import { ref, onMounted, computed } from 'vue';

const API_URL = 'http://localhost:3000/api/tareas';
const tareas = ref([]);

const nuevaTareaNombre = ref('');

const nuevaTareaEstado = ref('Incompleta'); 
const error = ref(null);
const filtroActual = ref('todas');

/* --- OBTENER TAREAS --- */
async function obtenerTareas() {
  error.value = null;
  try {
    const response = await fetch(API_URL);
    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
    const data = await response.json();

    tareas.value = data.map(t => ({
      ...t,
      completada: t.completada || false,
      // Si la tarea no tiene estado, se asume Incompleta basado en completada: false
      estado: t.estado || (t.completada ? 'Completada' : 'Incompleta')
    }));
  } catch (e) {
    console.error('Fallo al obtener tareas:', e);
    error.value = 'No pude conectar con el backend (asegúrate de que está corriendo en el puerto 3000).';
  }
}

/* --- AGREGAR TAREA --- */
async function agregarTarea() {
  const nombre = nuevaTareaNombre.value.trim();
  const estado = nuevaTareaEstado.value;

  if (!nombre) return;

  const esCompletada = estado === 'Completada';

  try {
    const response = await fetch(API_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ 
        texto: nombre,
        estado: estado,
        completada: esCompletada
      })
    });

    if (!response.ok) throw new Error('Error al añadir la tarea.');

    const nuevaTarea = await response.json();

    tareas.value.push({
      ...nuevaTarea,
      estado,
      completada: esCompletada
    });

    nuevaTareaNombre.value = '';
    // Mantener el estado del select por defecto a Incompleta después de agregar
    nuevaTareaEstado.value = 'Incompleta'; 

  } catch (e) {
    console.error('Fallo al agregar tarea:', e);
    error.value = 'Fallo al enviar la tarea al servidor.';
  }
}

/* --- TOGGLE COMPLETADA --- */
async function toggleCompletada(tarea) {
  const nuevoEstado = !tarea.completada;

  try {
    const response = await fetch(`${API_URL}/${tarea.id}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ completada: nuevoEstado })
    });

    if (response.ok) {
      tarea.completada = nuevoEstado;
      tarea.estado = nuevoEstado ? 'Completada' : 'Incompleta';
    }
  } catch (e) {
    console.error('Fallo al actualizar tarea:', e);
    // Fallback optimista en el frontend si la llamada falla
    tarea.completada = nuevoEstado;
    tarea.estado = nuevoEstado ? 'Completada' : 'Incompleta';
  }
}

/* --- ELIMINAR TAREA --- */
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

/* --- FILTROS --- */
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

/* FORMULARIO */
.add-form {
  display: flex;
  gap: 10px;
  margin-bottom: 30px;
  flex-wrap: wrap;
}

.card {
  background: white;
  padding: 15px;
  border-radius: 8px;
  box-shadow: 0 4px 12px var(--color-shadow);
}

.input-task {
  flex: 1 1 40%;
  padding: 12px 15px;
  border: 2px solid var(--color-border);
  border-radius: 6px;
  font-size: 1em;
  transition: border-color 0.3s;
  min-width: 150px;
}

.input-task:focus {
  border-color: var(--color-primary);
  outline: none;
}

/* ✨ NUEVOS ESTILOS PARA EL GRUPO DE INPUT/SELECT */
.input-group {
  flex: 1 1 40%;
  display: flex; 
  align-items: center;
  gap: 10px;
  min-width: 150px;
}

.state-label {
  font-size: 1em;
  color: var(--color-text);
  font-weight: 500;
  white-space: nowrap; 
}

.select-task {
  flex-grow: 1; 
}
/* FIN NUEVOS ESTILOS */

.add-button {
  padding: 12px 20px;
  background-color: var(--color-primary);
  color: black;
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
  background-color: #3aa873 !important;
  cursor: not-allowed !important;
}

/* LISTA */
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

.task-details {
  flex-grow: 1;
  display: flex;
  flex-direction: column;
}

.task-text {
  font-size: 1.1em;
  color: var(--color-text);
  cursor: pointer;
  font-weight: 600;
}

.task-state {
  font-size: 0.9em;
  color: #6a6a6a;
  margin-top: 3px;
  font-style: italic;
}

.completada .task-text {
  text-decoration: line-through;
  color: #a0a0a0;
}

.completada {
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
  color: white;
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