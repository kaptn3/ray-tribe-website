<template>
  <section class="hero">
    <H
      el="h1"
      class="hero_h"
      text="Берём на себя дизайн и разработку сайтов, сервисов и приложений"
      class-name="h"
    />
    <a href="#projects" class="hero__arrow" />
  </section>
</template>
<script>
import H from './Typography/H'
export default {
  components: { H },
}
</script>
<style scoped>
.hero {
  padding-top: 57px;
  padding-bottom: 61px;
}
.hero_h {
  font-size: var(--size-large);
  margin-bottom: 70px;
  line-height: 1.2;
  text-align: center;
}
.hero__arrow {
  background-color: var(--color-white);
  mask-image: url(/images/arrow.svg);
  mask-repeat: no-repeat;
  mask-size: contain;
  mask-position: center;
  display: block;
  height: 48px;
  width: 24px;
  margin: 0 auto;
}
@media (max-width: 768px) {
  .hero {
    padding-top: 16px;
    padding-bottom: 34px;
  }
  .hero_h {
    margin-bottom: 40px;
  }
  .hero__arrow {
    height: 36px;
    width: 18px;
  }
}
@media (max-width: 375px) {
  .hero {
    padding-bottom: 20px;
  }
  .hero_h {
    margin-bottom: 10px;
  }
  .hero__arrow {
    height: 30px;
    width: 15px;
  }
}
</style>
