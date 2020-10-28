<template>
  <ul>
    <li v-for="tag in tags" :key="tag">
      <Tag :tag="tag" />
    </li>
  </ul>
</template>
<script>
import Tag from './Tag'
export default {
  components: { Tag },
  props: {
    tags: {
      type: Array,
      required: true,
    },
  },
}
</script>
<style scoped>
ul {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-wrap: wrap;
  font-family: var(--font-2);
  color: var(--color-grey);
  line-height: 1.5;
}
li:not(:first-child) {
  margin-left: 6px;
}
</style>
