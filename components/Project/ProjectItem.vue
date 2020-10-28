<template>
  <div class="project">
    <div class="project__cover">
      <img :src="cover" />
    </div>
    <H :text="title" class-name="h2" el="h2" class="project__title" />
    <div class="project__tags">
      <Icons :icons="icons" class="project__tags-item" />
      <Tags :tags="tags" class="project__tags-item" />
    </div>
  </div>
</template>
<script>
import Icons from '../Icons'
import H from '../Typography/H'
import Tags from '~/components/Typography/Tags'
export default {
  components: { Tags, H, Icons },
  props: {
    cover: {
      type: String,
      default: '/images/cover.png',
    },
    title: {
      type: String,
      required: true,
    },
    tags: {
      type: Array,
      required: true,
    },
    icons: {
      type: Array,
      required: true,
    },
  },
}
</script>
<style scoped>
.project {
  width: 100%;
  flex-shrink: 1;
}
.project__title {
  margin-bottom: 12px;
}
.project__cover {
  width: 100%;
  height: 450px;
  margin-bottom: 27px;
}
.project__cover img {
  height: 100%;
  width: 100%;
  object-fit: cover;
}
.project__tags {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
}
.project__tags-item {
  margin-top: 20px;
}
@media (max-width: 768px) {
  .project__cover {
    height: 246px;
    margin-bottom: 25px;
  }
  .project__title {
    margin-bottom: 5px;
  }
}
@media (max-width: 375px) {
  .project__cover {
    height: 246px;
    margin-bottom: 22px;
  }
  .project__title {
    margin-bottom: 2px;
  }
}
</style>
