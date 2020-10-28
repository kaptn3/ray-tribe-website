<template>
  <div class="container" :class="{ container_white: white }">
    <div
      class="container__inner"
      :class="{ container_inner_white: white, container_inner_border: border }"
    >
      <slot />
    </div>
  </div>
</template>
<script>
export default {
  props: {
    white: {
      type: Boolean,
      default: false,
    },
    border: {
      type: Boolean,
      default: false,
    },
  },
}
</script>
<style scoped>
.container {
  width: 100%;
  padding: 0 30px;
}
.container_white {
  background: var(--color-white);
}
.container__inner {
  margin: 0 auto;
  width: 100%;
  max-width: var(--container-width);
  color: var(--color-white);
}
.container_inner_white {
  color: var(--color-dark);
}
.container_inner_border {
  border-bottom: 1px solid var(--color-border);
}
@media (max-width: 375px) {
  .container {
    padding: 0 15px;
  }
}
</style>
