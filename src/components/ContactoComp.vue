<template>
  <h2>Contacto</h2>
  <p>Email: mail@mail.com</p>
  <p>Teléfono: +5691231212</p>

  <form>
    <label for="nombre">Nombre</label>
    <input type="text" v-model="nombre">
  </form>
</template>

<script>
export default {
  name: 'ContactoComp',
  // props: {},
  data: function () {
    return {
      nombre: ''
    }
  },
  // computed: {},
  //methods: {},
  // watch: {},
  // components: {},
  // mixins: [],
  // filters: {},
  // -- Lifecycle Methods
  // -- End Lifecycle Methods
}
</script>

<style scoped></style>
