<template>
  <div>
    <span v-for="icon in icons" :key="icon" :style="{ maskImage: `url(/icons/${icon}.svg)` }" />
  </div>
</template>
<script>
export default {
  props: {
    icons: {
      type: Array,
      required: true,
    },
  },
}
</script>
<style scoped>
div {
  display: flex;
}
span {
  display: block;
  height: 19px;
  width: 19px;
  background-color: var(--color-grey);
  margin-right: 10px;
  mask-position: center;
  mask-repeat: no-repeat;
  mask-size: contain;
}
</style>
