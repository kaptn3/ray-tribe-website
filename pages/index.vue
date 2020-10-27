<template>
  <div class="app">
    <Container border> Текст </Container>
    <Container white> Текст </Container>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import Container from '~/components/Container.vue'

export default Vue.extend({
  components: { Container },
})
</script>
<style scoped>
.app {
  background: var(--color-dark);
}
</style>
