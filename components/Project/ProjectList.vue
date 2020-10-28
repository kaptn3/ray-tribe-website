<template>
  <div class="projects">
    <ProjectItem
      v-for="project in projects"
      :key="project.title"
      :tags="project.tags"
      :title="project.title"
      :icons="project.icons"
    />
  </div>
</template>
<script>
import ProjectItem from './ProjectItem'
export default {
  components: { ProjectItem },
  data() {
    return {
      projects: [
        {
          title: 'Project',
          tags: ['UX/UI', 'Front-end', 'Back-end'],
          icons: ['css', 'adwords', 'houzz', 'netflix', 'paypal', 'slack'],
        },
        {
          title: 'Project2',
          tags: ['UX/UI', 'Front-end', 'Back-end'],
          icons: ['css', 'adwords', 'houzz', 'netflix', 'paypal', 'slack'],
        },
        {
          title: 'Project3',
          tags: ['UX/UI', 'Front-end', 'Back-end'],
          icons: ['css', 'adwords', 'houzz', 'netflix', 'paypal', 'slack'],
        },
        {
          title: 'Project4',
          tags: ['UX/UI', 'Front-end', 'Back-end'],
          icons: ['css', 'adwords', 'houzz', 'netflix', 'paypal', 'slack'],
        },
      ],
    }
  },
}
</script>
<style scoped>
.projects {
  display: grid;
  grid-template-columns: 1fr 1fr;
  grid-column-gap: 20px;
  grid-row-gap: 50px;
  padding-bottom: 74px;
}
@media (max-width: 768px) {
  .projects {
    grid-column-gap: 18px;
    grid-row-gap: 45px;
  }
}
@media (max-width: 375px) {
  .projects {
    grid-template-columns: 1fr;
    grid-row-gap: 35px;
  }
}
</style>
