<template>
  <slot>
    <!-- Podemos pasar un contenido fallback (respaldo) si es que padre no envía nada-->
    <h2>Template de fallback</h2>
  </slot>

  <p v-for="(tarea, titulo) in tarea.data">{{ titulo }} - {{ tarea }}</p>
  <small :class="tarea.completada ? 'text-success' : 'text-danger'">{{ isCompleted
  }}</small>
</template>

<script>
export default {
  name: 'TareaCard',
  props: {
    tarea: Object
  },
  data: function () {
    return {}
  },
  computed: {
    isCompleted() {
      return this.tarea.completada ? 'Completada' : 'Pendiente'
    }
  },
  //methods: {},
  // watch: {},
  // components: {},
  // mixins: [],
  // filters: {},
  // -- Lifecycle Methods
  // -- End Lifecycle Methods
}
</script>

<style scoped>
.text-success {
  color: green
}

.text-danger {
  color: red
}
</style>
