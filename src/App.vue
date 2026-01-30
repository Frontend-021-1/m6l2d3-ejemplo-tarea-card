<script>
import tareas from '@/data/tareas.json'
import TareaCard from './components/TareaCard.vue';
import ContactoComp from './components/ContactoComp.vue';
import HomeComp from './components/HomeComp.vue';

export default {
  name: 'App',
  data() {
    return {
      tareas,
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
  <!-- Menu de navegación -->
  <nav>
    <ul class="nav__menu">
      <li class="nav__links" v-for="pestania in pestanias" :key="`tab-${pestania}`"
        @click="pestaniaSeleccionada = pestania">
        <a class="nav__link" href="#">{{ pestania }}</a>
      </li>
    </ul>
  </nav>

  <KeepAlive>
    <component :is="pestaniaSeleccionada"></component>
  </KeepAlive>

  <main>
    <section>
      <!-- Sección de tareas -->
      <ul>
        <li v-for="tarea in tareas" :key="tarea.id">
          <TareaCard :tarea="tarea">
            <!-- Llenar espacio del <slot> -->
            <small>Mostrando tarea</small>
          </TareaCard>
        </li>
      </ul>
    </section>
  </main>
</template>

<style scoped>
main {
  margin-top: 1.5rem;
  border-top: 1px solid black;
}

.nav__menu {
  display: flex;
  gap: 1rem;
}

.nav__links {
  list-style-type: none;
}

.nav__link {
  text-decoration: none;
}
</style>
