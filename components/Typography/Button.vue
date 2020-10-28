<template>
  <button :class="{ wide: wide }" @click="$emit('click', $event)">
    <slot />
  </button>
</template>
<script>
export default {
  props: {
    wide: {
      type: Boolean,
      default: false,
    },
  },
}
</script>
<style scoped>
button {
  width: 200px;
  padding: 13px 0;
  font-family: var(--font-2);
  font-weight: var(--weight-semibold);
  font-size: var(--size-medium);
  line-height: 1.5;
  background: var(--color-white);
  cursor: pointer;
  border: none;
}
.wide {
  width: 100%;
}
</style>
