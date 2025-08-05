<script setup>
import { IconsEmail, IconsPhone } from "#components";
import File from "../file.vue";

const dropdown = [
  {
    title: "Покупателям",
    subtitle: {
      text1: "Наша почта",
      text2: "Оплата и доставка",
      text3: "Вопросы и ответы",
    },
  },
  {
    title: "Издательство",
    subtitle: {
      text1: "О компании",
      text2: "Авторам",
      text3: "Вакансии",
      text4: "Контакты",
    },
  },
  {
    title: "Книги",
    subtitle: {
      text1: "Все категории",
      text2: "Бестселлеры",
      text3: "Новинки",
      text4: "Скидки и акции",
    },
  },
  {
    title: "Прайс-лист",
  },
];
const linkIconsRight = [
  {
    icon: IconsPhone,
    text: "8 (968) 660-65-50",
    info: true,
    link: "89686606550",
  },
  {
    icon: IconsEmail,
    text: "market@estatut.ru",
    link: "mailto:market@estatut.ru",
  },
];
</script>

<template>
  <div class="footer-main">
    <Dropdown :content="item" v-for="(item, index) in dropdown" :key="index" />
    <div class="footer-main__file">
      <File />
    </div>
    <div class="footer-main__wrapper">
      <div class="footer-main__email">Телефон и Email</div>
      <div class="footer-main__links">
        <UiLink
          v-for="(item, index) in linkIconsRight"
          :key="index"
          :icon="item.icon"
          :link="item.link"
          class="footer-main__link"
        >
          {{ item.text }}
        </UiLink>
      </div>
    </div>
  </div>
</template>

<style lang="scss">
.footer-main {
  padding-right: 20px;
  display: flex;

  flex-direction: column;
  position: relative;

  @media (min-width: 1024px) {
    padding: 25px 0 33px 113px;
    flex-direction: row;
    gap: 30px;

    &::after {
      content: "";
      height: 1px;
      width: 100%;
      position: absolute;
      background-color: #1c294d26;
      bottom: 0px;
      left: 0;
    }
  }
  &__wrapper {
    width: 100%;
    max-width: 175px;
    padding-left: 17px;
  }

  &__links {
    display: flex;
    flex-direction: column;
  }

  &__email {
    padding: 20px 0;
    display: none;

    @media (min-width: 1024px) {
      display: block;
    }
  }
  &__dropdown {
    padding: 20px;
  }
  &__file {
    display: none;
    position: absolute;
    top: 94px;
    left: 696px;

    @media (min-width: 1024px) {
      display: flex;
    }
  }

  &__link {
    padding: 12px 0;

    @media (max-width: 1024px) {
      width: 100%;
      padding: 20px 0;

      &::after {
        content: "";
        height: 1px;
        width: 100vw;
        position: absolute;
        background-color: #1c294d26;
        top: 59px;
        left: 0;
      }
    }
  }
}
</style>
