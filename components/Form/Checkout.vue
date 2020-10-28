<template>
  <div>
    <slot />
    <label>
      <input v-model="value" type="checkbox" @change="$emit('change', value)" />
      <span />
    </label>
  </div>
</template>
<script>
export default {
  data() {
    return {
      value: false,
    }
  },
}
</script>
<style scoped>
div {
  display: inline-flex;
  align-items: center;
}
label {
  display: inline-block;
  background-color: var(--color-dark);
  border-radius: 10px;
  width: 80px;
  height: 40px;
  cursor: pointer;
  margin-left: 16px;
}
input {
  appearance: none;
  display: block;
}
span {
  display: block;
  background-color: var(--color-white);
  border-radius: 10px;
  border: 4px solid var(--color-dark);
  height: 100%;
  width: 40px;
  transition: 0.3s transform;
}
input:checked + span {
  transform: translateX(100%);
}
</style>
