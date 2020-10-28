<template>
  <header class="header">
    <div class="header-logo"></div>
    <div class="header-menu">
      <ul class="header-menu__links">
        <li>
          <a href="mailto:hello@rayrtibe.com" target="_self" rel="nofollow noopener noreferrer">
            hello@rayrtibe.com</a
          >
        </li>
        <li>
          <a
            href="https://api.whatsapp.com/send?phone=79959987008"
            target="_blank"
            rel="nofollow noopener noreferrer"
            >WhatsApp</a
          >
        </li>
        <li>
          <a href="https://t.me/RayTribeBot" target="_blank" rel="nofollow noopener noreferrer"
            >Telegram</a
          >
        </li>
        <li>
          <a
            href="https://www.messenger.com/t/raytribe.company"
            target="_blank"
            rel="nofollow noopener noreferrer"
            >Facebook Messenger</a
          >
        </li>
      </ul>
      <div class="header-menu__buttons">
        <button title="Обсудить проект" class="discuss-button">Обсудить проект</button>
        <button class="nav-button"><span class="nav-button__icon"></span></button>
      </div>
    </div>
  </header>
</template>

<script>
export default {
  name: 'Header',
}
</script>

<style scoped>
.header {
  font-family: var(--font-2);
  font-weight: var(--weight-semibold);
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  min-height: 70px;
  padding-top: 30px;
  padding-bottom: 30px;
}

.header-logo {
  width: 168px;
  height: 26px;
  background-image: url('/images/raytribe-logo.svg');
  background-repeat: no-repeat;
  background-position: center;
  background-size: cover;
}

.header-menu {
  display: flex;
  flex-direction: row;
  align-items: center;
}

ul {
  padding: 0;
  margin: 0;
  list-style: none;
  display: flex;
  align-items: center;
}

li {
  padding-right: 50px;
}

a {
  display: block;
  padding: 16px 0;
  -webkit-transition: 0.2s opacity;
  transition: 0.2s opacity;
  text-decoration: none;
  color: var(--color-white);
}

.header-menu__buttons {
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: space-between;
}

.discuss-button {
  width: 200px;
  padding: 13px 0;
  font-family: var(--font-2);
  font-weight: var(--weight-semibold);
  font-size: var(--size-medium);
  line-height: 150%;
  background: var(--color-white);
  cursor: pointer;
  margin-right: 50px;
  border: none;
}

.nav-button {
  display: flex;
  align-items: center;
  justify-content: center;
  border: none;
  cursor: pointer;
  background: transparent;
  outline: none;
}

.nav-button__icon {
  width: 55px;
  height: 18.33px;
  background-image: url('/images/nav-icon.svg');
  background-position: center;
  background-repeat: no-repeat;
  background-size: cover;
}

@media (width <= 1250px) {
  li {
    padding-right: 30px;
  }
  .discuss-button {
    margin-right: 30px;
  }
}

@media (width <= 1150px) {
  li:last-child {
    display: none;
  }
}

@media (width <= 950px) {
  .header-logo {
    width: 134px;
    height: 21px;
  }

  li {
    padding-right: 17px;
  }

  .discuss-button {
    margin-right: 17px;
    width: 163px;
  }

  .nav-button__icon {
    width: 35.41px;
    height: 11.8px;
  }
}
@media (width <= 760px) {
  .header {
    padding-top: 25px;
    padding-bottom: 25px;
  }

  ul {
    display: none;
  }
}

@media (width <= 500px) {
  .discuss-button {
    display: none;
  }
}
</style>
