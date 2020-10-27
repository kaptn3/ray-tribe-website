<template>
  <div class="container">
    <Header></Header>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import Header from '~/components/Header.vue'

export default Vue.extend({
  components: { Header },
})
</script>
<style>
.container {
  margin: 0 auto;
  min-width: 320px;
  height: 100vh;
  background: #171717;
}
</style>
