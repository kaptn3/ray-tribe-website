<template>
  <div class="app">
    <Container>
      <Header></Header>
      <Hero />
    </Container>
    <Container border>
      <ProjectList />
    </Container>
    <Container white>
      <FormSection />
    </Container>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import Header from '~/components/Header.vue'
import Container from '~/components/Container.vue'
import ProjectList from '~/components/Project/ProjectList.vue'
import Hero from '~/components/Hero.vue'
import FormSection from '~/components/Form/FormSection.vue'

export default Vue.extend({
  components: { FormSection, Hero, ProjectList, Container, Header },
})
</script>
<style>
.app {
  background: var(--color-dark);
}
</style>
