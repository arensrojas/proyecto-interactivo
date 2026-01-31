<script>
import tareasData from '@/data/tareas.json'
import TareaCard from './components/TareaCard.vue';
import ContactoComp from './components/ContactoComp.vue';
import HomeComp from './components/HomeComp.vue';

export default {
  name: 'App',
  data() {
    return {
      // Cargamos los datos en una propiedad reactiva
      tareas: tareasData,
      pestanias: ['HomeComp', 'ContactoComp'],
      pestaniaSeleccionada: 'HomeComp'
    }
  },
  components: {
    TareaCard,
    ContactoComp,
    HomeComp
  }
}
</script>

<template>
  <div class="container mt-4">
    <!-- Menu de navegación -->
    <nav class="mb-4">
      <ul class="nav nav-pills">
        <li class="nav-item" v-for="pestania in pestanias" :key="`tab-${pestania}`"
          @click.prevent="pestaniaSeleccionada = pestania">
          <a class="nav-link" :class="{ active: pestaniaSeleccionada === pestania }" href="#">{{ pestania }}</a>
        </li>
      </ul>
    </nav>

    <KeepAlive>
      <component :is="pestaniaSeleccionada"></component>
    </KeepAlive>

    <main class="mt-5 pt-4 border-top">
      <section>
        <div class="d-flex justify-content-between align-items-center mb-4">
          <h2>Lista de Tareas</h2>
          <span class="badge bg-secondary">Total: {{ tareas.length }}</span>
        </div>
        
        <!-- Tabla de Bootstrap -->
        <div class="table-responsive shadow-sm rounded">
          <table class="table table-striped table-hover align-middle mb-0">
            <thead class="table-dark">
              <tr>
                <th scope="col" style="width: 50px;">ID</th>
                <th scope="col">Estado</th>
                <th scope="col">Categoría</th>
                <th scope="col">Título</th>
                <th scope="col">Descripción</th>
                <th scope="col" class="text-center">Acción</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="tarea in tareas" :key="tarea.id" :class="{ 'table-success-light': tarea.completada }">
                <td>{{ tarea.id }}</td>
                <td>
                  <span v-if="tarea.completada" class="badge bg-success">
                    <i class="bi bi-check-circle-fill me-1"></i> Completada
                  </span>
                  <span v-else class="badge bg-warning text-dark">
                    <i class="bi bi-clock-history me-1"></i> Pendiente
                  </span>
                </td>
                <td>
                  <span class="badge rounded-pill bg-info text-dark">{{ tarea.categoria }}</span>
                </td>
                <td>
                  <span :class="{ 'text-decoration-line-through text-muted': tarea.completada }">
                    <strong>{{ tarea.data.titulo }}</strong>
                  </span>
                </td>
                <td>
                  <small :class="{ 'text-muted': tarea.completada }">{{ tarea.data.descripcion }}</small>
                </td>
                <td class="text-center">
                  <div class="form-check d-flex justify-content-center">
                    <input 
                      class="form-check-input custom-checkbox" 
                      type="checkbox" 
                      v-model="tarea.completada" 
                      :id="'check-' + tarea.id"
                    >
                  </div>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </section>
    </main>
  </div>
</template>

<style scoped>
.nav-link {
  cursor: pointer;
}

.custom-checkbox {
  width: 1.5em;
  height: 1.5em;
  cursor: pointer;
}

.table-success-light {
  background-color: rgba(25, 135, 84, 0.05) !important;
}

/* Estilo para tachar el texto cuando está completada */
.text-decoration-line-through {
  text-decoration: line-through !important;
}
</style>
