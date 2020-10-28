<template>
  <div class="form-text">
    <p class="text">
      Наша команда всегда рада знакомству с <br />новыми людьми и интересными <br />проектами.
    </p>
    <h4>Вы можете написать нам в онлайн-чат/форму</h4>
    <p class="text">
      Либо выберите любой удобный для вас<br />
      канал коммуникаций, и мы свяжемся с<br />
      вами как можно скорее.
    </p>
    <footer>
      <p class="copyright">© 2018 – 2020 RAY TRIBE. All rights reserved.</p>
      <ul>
        <li v-for="link in links" :key="link.name">
          <nuxt-link :to="link.link">
            {{ link.name }}
          </nuxt-link>
        </li>
      </ul>
    </footer>
  </div>
</template>
<script>
export default {
  data() {
    return {
      links: [
        {
          link: '/',
          name: 'Политика конфиденциальности',
        },
        {
          link: '/',
          name: 'Процесс работы',
        },
      ],
    }
  },
}
</script>
<style scoped>
.form-text {
  display: flex;
  flex-direction: column;
}
h4 {
  font-size: var(--size-xlarge);
  line-height: 1.2;
  margin-top: 20px;
  margin-bottom: 50px;
}
.text,
.copyright {
  color: var(--color-dark-grey);
  line-height: 1.5;
}
footer {
  margin-top: auto;
}
ul {
  display: flex;
  list-style: none;
  padding: 0;
  margin: 50px 0 0;
}
ul a {
  color: var(--color-dark);
  display: block;
  margin-right: 30px;
  text-decoration: none;
}
</style>
