<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const API_URL = 'http://localhost:8080/examen_parcial3_estudiantes/api/estudiantes'

const estudiantes = ref([])
const cargando = ref(false)
const mensaje = ref('')

const idBusqueda = ref('') 

const formulario = ref({
  id: null,
  cedula: '', 
  nombre: '',
  correo: '',
  edad: ''
})

const esEdicion = ref(false)

const obtenerEstudiantes = async () => {
  cargando.value = true
  mensaje.value = ''
  try {
    const respuesta = await axios.get(API_URL)
    estudiantes.value = respuesta.data
  } catch (error) {
    console.error(error)
    mensaje.value = 'Error al cargar estudiantes.'
  } finally {
    cargando.value = false
  }
}

// --- Función Buscar por ID ---
const buscarPorId = async () => {
  if (!idBusqueda.value) {
    obtenerEstudiantes(); // Si está vacío, cargar todos
    return;
  }
  
  cargando.value = true
  try {
    // Consumimos el endpoint GET /api/estudiantes/{id} que YA existía en el backend
    const respuesta = await axios.get(`${API_URL}/${idBusqueda.value}`)
    // Como devuelve un solo objeto, lo metemos en un array para mostrarlo en la tabla
    estudiantes.value = [respuesta.data]
    mensaje.value = 'Estudiante encontrado.'
  } catch (error) {
    console.error(error)
    estudiantes.value = [] // Limpiar tabla
    mensaje.value = 'No se encontró ningún estudiante con ese ID.'
  } finally {
    cargando.value = false
  }
}

const guardarEstudiante = async () => {
  // Validación básica en front
  if (!formulario.value.cedula || !formulario.value.nombre) {
    alert("Completa los campos obligatorios")
    return
  }

  try {
    if (esEdicion.value) {
      await axios.put(`${API_URL}/${formulario.value.id}`, formulario.value)
      mensaje.value = 'Estudiante actualizado'
    } else {
      await axios.post(API_URL, formulario.value)
      mensaje.value = 'Estudiante registrado'
    }
    await obtenerEstudiantes()
    cancelarEdicion()
  } catch (error) {
    console.error(error)
    // Mostrar error si la cédula es inválida (viene del Backend)
    if(error.response && error.response.data && error.response.data.error){
        alert("Error: " + error.response.data.error);
    } else {
        mensaje.value = 'Error al guardar.'
    }
  }
}

const cargarParaEditar = (estudiante) => {
  formulario.value = { ...estudiante }
  esEdicion.value = true
}

const cambiarEstado = async (estudiante) => {
  try {
    await axios.put(`${API_URL}/${estudiante.id}/estado?activo=${!estudiante.activo}`)
    estudiante.activo = !estudiante.activo
  } catch (error) {
    alert('No se pudo cambiar el estado')
  }
}

const cancelarEdicion = () => {
  formulario.value = { id: null, cedula: '', nombre: '', correo: '', edad: '' }
  esEdicion.value = false
}

onMounted(() => {
  obtenerEstudiantes()
})
</script>

<template>
  <div class="contenedor">
    <h1>Sistema de Administración de Estudiantes</h1>
    
    <div v-if="mensaje" class="alerta">{{ mensaje }}</div>

    <div class="grid-layout">
      
      <div class="card">
        <h2>{{ esEdicion ? 'Editar' : 'Registro' }}</h2>
        <form @submit.prevent="guardarEstudiante">
          
          <div class="form-group">
            <label>Cédula:</label>
            <input v-model="formulario.cedula" type="text" maxlength="10" placeholder="1712345678" required />
          </div>

          <div class="form-group">
            <label>Nombre:</label>
            <input v-model="formulario.nombre" type="text" required />
          </div>
          
          <div class="form-group">
            <label>Correo:</label>
            <input v-model="formulario.correo" type="email" required />
          </div>

          <div class="form-group">
            <label>Edad:</label>
            <input v-model="formulario.edad" type="number" required />
          </div>

          <div class="botones-form">
            <button type="submit" :class="esEdicion ? 'btn-editar' : 'btn-guardar'">
              {{ esEdicion ? 'Actualizar' : 'Registrar' }}
            </button>
            <button v-if="esEdicion" type="button" @click="cancelarEdicion" class="btn-cancelar">
              Cancelar
            </button>
          </div>
        </form>
      </div>

      <div class="card">
        <h2>Listado de Estudiantes</h2>
        
        <div class="busqueda-container">
            <input v-model="idBusqueda" type="number" placeholder="Buscar por ID..." class="input-buscar" />
            <button @click="buscarPorId" class="btn-azul">Buscar</button>
            <button @click="() => { idBusqueda=''; obtenerEstudiantes(); }" class="btn-cancelar">Ver Todos</button>
        </div>

        <table class="tabla-estudiantes">
          <thead>
            <tr>
              <th>ID</th>
              <th>Cédula</th> <th>Nombre</th>
              <th>Correo</th>
              <th>Estado</th>
              <th>Acciones</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="est in estudiantes" :key="est.id">
              <td>{{ est.id }}</td>
              <td>{{ est.cedula }}</td> <td>{{ est.nombre }}</td>
              <td>{{ est.correo }}</td>
              <td>
                <span :class="est.activo ? 'badge-activo' : 'badge-inactivo'">
                  {{ est.activo ? 'Activo' : 'Inactivo' }}
                </span>
              </td>
              <td class="acciones">
                <button @click="cargarParaEditar(est)" class="btn-sm btn-azul">Editar</button>
                <button @click="cambiarEstado(est)" class="btn-sm btn-verde">Activ/Desac</button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Estilos anteriores + Ajustes */
.contenedor { font-family: Arial, sans-serif; max-width: 1200px; margin: 0 auto; padding: 20px; }
.grid-layout { display: grid; grid-template-columns: 300px 1fr; gap: 20px; } /* Formulario más angosto */
.card { border: 1px solid #ddd; padding: 20px; border-radius: 8px; }
.form-group { margin-bottom: 10px; }
input { width: 100%; padding: 8px; box-sizing: border-box; margin-top: 5px;}
.busqueda-container { display: flex; gap: 10px; margin-bottom: 15px; }
.input-buscar { width: 150px; }
.tabla-estudiantes { width: 100%; border-collapse: collapse; }
th, td { border-bottom: 1px solid #eee; padding: 8px; text-align: left; }
th { background-color: #f4f4f4; }
.badge-activo { background: #d4edda; color: #155724; padding: 4px; border-radius: 4px; }
.badge-inactivo { background: #f8d7da; color: #721c24; padding: 4px; border-radius: 4px; }
button { cursor: pointer; border: none; padding: 8px; color: white; border-radius: 4px; }
.btn-guardar { background: #28a745; width: 100%; }
.btn-editar { background: #007bff; width: 100%; }
.btn-azul { background: #007bff; }
.btn-verde { background: #17a2b8; }
.btn-cancelar { background: #6c757d; }
.btn-sm { margin-right: 5px; padding: 5px 10px; font-size: 12px; }
</style>