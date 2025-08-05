<script setup>
import IconsMark from "@/components/icons/mark.vue";
import IconsSmile from "@/components/icons/smile.vue";
import IconsCart from "@/components/icons/cart.vue";
import IconsMenu from "@/components/icons/menu.vue";
import IconsSale from "@/components/icons/sale.vue";

const links = [
  { icon: IconsMark, text: "Отложено" },
  { icon: IconsSmile, text: "Войти" },
  { icon: IconsCart, text: "Корзина", isCount: true, count: 10 },
];

const navLinks = [
  { icon: IconsMenu, text: "Каталог" },
  { text: "Авторы" },
  { text: "Новинки" },
  { icon: IconsSale, text: "Скидки", accent: true },
  { text: "Партнёрам" },
  { text: "Мы" },
];
</script>

<template>
  <div class="container">
    <header class="header">
      <div class="header__content">
        <div class="header__content-left">
          <IconsMenu class="header__content-menu" />
          <IconsLogo class="header__content-logo" />
          <UiSearch
            class="header__content-search"
            :text="'Автор, название, ISBN'"
          />
          <UiSearch
            class="header__content-search--mobile"
            :text="'Что будем искать?'"
            :isButton="false"
          />
        </div>
        <div class="header__content-right--mobile">
          <UiLink :icon="IconsCart" :isCount="true" :count="10"> </UiLink>
        </div>
        <div class="header__content-right">
          <UiLink
            v-for="(item, index) in links"
            :key="index"
            :icon="item.icon"
            :isCount="item.isCount"
            :count="item.count"
          >
            {{ item.text }}
          </UiLink>
        </div>
      </div>
      <nav class="header__menu">
        <ul class="header__menu-list">
          <li
            class="header__menu-item"
            v-for="(item, index) in navLinks"
            :key="index"
          >
            <UiLink
              :icon="item.icon"
              :isCount="item.isCount"
              :accent="item.accent"
              :count="item.count"
            >
              {{ item.text }}
            </UiLink>
          </li>
        </ul>
      </nav>
    </header>
  </div>
</template>

<style lang="scss" scoped>
.header {
  width: 100%;
  padding-block: 20px;
  background-color: #ffffff;

  @include flex(flex-start, space-between, 20px, column);

  &__content {
    width: 100%;
    @include flex(center, space-between, 30px);

    @media (max-width: $mobile) {
      @include flex(center, space-between, 10px);
    }
    &-menu {
      display: none;
      @media (max-width: $mobile) {
        display: block;
      }
    }
    &-search {
      @media (max-width: $mobile) {
        display: none;
      }
      &--mobile {
        display: none;
        @media (max-width: $mobile) {
          display: block;
        }
      }
    }
    &-left {
      flex-grow: 0.6;
      @include flex(center, space-between, 30px);
    }
    &-right {
      @media (max-width: $mobile) {
        display: none;
      }
      @include flex(center, space-between, 30px);
      &--mobile {
        display: none;
        @media (max-width: $mobile) {
          display: block;
        }
      }
    }
  }
  &__menu {
    @media (max-width: $mobile) {
      display: none;
    }
    &-list {
      @include flex(center, stretch, 25px);
    }
  }
}
</style>
