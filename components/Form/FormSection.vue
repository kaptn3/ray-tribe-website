<template>
  <section>
    <FormText />
    <Form />
  </section>
</template>
<script>
import FormText from './FormText'
import Form from './Form'
export default {
  components: { Form, FormText },
}
</script>
<style scoped>
section {
  padding-top: 70px;
  padding-bottom: 60px;
  display: grid;
  grid-template-columns: 1fr 1fr;
  grid-column-gap: 30px;
}
</style>
