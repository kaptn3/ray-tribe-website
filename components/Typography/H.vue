<template>
  <component :is="el" :class="className">
    {{ text }}
  </component>
</template>
<script>
export default {
  props: {
    el: {
      type: String,
      default: 'h1',
    },
    className: {
      type: String,
      default: 'h1',
    },
    text: {
      type: String,
      required: true,
    },
  },
}
</script>
<style scoped>
h1,
h2,
h3,
h4,
h5,
h6 {
  margin: 0;
}

.h1 {
  font-size: var(--size-xlarge);
  font-weight: var(--weight-bold);
  line-height: 1.2;
  margin-bottom: 70px;
}

.h2 {
  font-size: var(--size-semilarge);
  font-weight: var(--weight-bold);
  line-height: 1.5;
  margin-bottom: 20px;
}
</style>
