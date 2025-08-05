<script setup>
import { IconsLocation } from "#components";

const linkFooter = [
  {
    text: "© 2020 Издательство «Статут»",
    info: false,
    color: true,
  },
  {
    icon: IconsLocation,
    text: "ул. Лобачевского, 92, корп. 2 119454, г. Москва",
    info: false,
  },
];
const linkFooterDoc = [
  {
    text: "Политика конфиденциальности",
    info: false,
  },
  {
    text: "Договор оферты",
    info: false,
  },
];
</script>

<template>
  <div class="footer-bottom">
    <UiLink
      v-for="(item, index) in linkFooter"
      :key="index"
      :icon="item.icon"
      :info="item.info"
      :link="item.link"
      :color="item.color"
      class="footer-bottom__link"
    >
      {{ item.text }}
    </UiLink>
    <div class="footer-bottom__wrapper">
      <UiLink
        v-for="(item, index) in linkFooterDoc"
        :key="index"
        :icon="item.icon"
        :info="item.info"
        :link="item.link"
        :color="item.color"
        class="footer-bottom__doc"
      >
        {{ item.text }}
      </UiLink>
    </div>
  </div>
</template>

<style lang="scss">
.footer-bottom {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap-reverse;

  @media (min-width: 1024px) {
    padding: 15px 93px 20px 93px;
  }

  &__link {
    padding: 20px;
    color: #1c294d80;
    @media (max-width: 1024px) {
      width: 100%;
      &::after {
        content: "";
        height: 1px;
        width: 100%;
        position: absolute;
        background-color: #1c294d26;
        top: 59px;
        left: 0;
      }
    }
  }
  &__wrapper {
    padding: 20px;
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    flex-direction: column;
    position: relative;

    @media (max-width: 1024px) {
      flex-direction: row;
      gap: 30px;
      &::after {
        content: "";
        height: 1px;
        width: 100vw;
        position: absolute;
        background-color: #1c294d26;
        bottom: 0;
        left: 0;
      }
    }

    @media (min-width: 1024px) {
      flex-direction: row;
      gap: 30px;
    }
  }
  &__doc {
    padding: 5px;
    color: #1c294d80;
  }
}
</style>
