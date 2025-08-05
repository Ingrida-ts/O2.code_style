<script setup>
import { IconsPercent, IconsStar } from "#components";
import { stringifyQuery } from "vue-router";
import Bestseller from "../bookCard/bestseller.vue";
const props = defineProps({
  title: {
    type: String,
    required: true,
  },
  news: {
    type: Boolean,
    default: false,
  },
  footer: {
    type: String,
    required: true,
  },
});

const books = [
  {
    image: "/img/booksSevera.svg",
    tags: [
      { text: "Бестселлер", color: "tag--bestseller" },
      { text: "1+1=3", color: "tag--sale" },
    ],
    rating: [
      { icon: IconsStar, text: "4.9", color: "tag--rating" },
      { icon: IconsPercent, text: "89% рекомендуют", color: "tag--percent" },
    ],
    category: "Корпоративное право",
    title: "Инвестирование: способы, риски, субъекты : монография",
    author: "Майфат А.В.",
    price: "4 450 ₽",
    oldPrice: "5 284 ₽",
  },
  {
    tags: [{ text: "Новинка", color: "tag--new" }],
    image: "/img/book2.svg",
    category: "Корпоративное право",
    title: "Инвестирование: способы, риски, субъекты : монография",
    author: "Майфат А.В.",
    price: "4 450 ₽",
    oldPrice: "5 284 ₽",
    rating: [
      { icon: IconsStar, text: "4.9", color: "tag--rating" },
      { icon: IconsPercent, text: "89% рекомендуют", color: "tag--percent" },
    ],
  },
  {
    image: "/img/book3.svg",

    rating: [
      { icon: IconsStar, text: "4.9", color: "tag--rating" },
      { icon: IconsPercent, text: "89% рекомендуют", color: "tag--percent" },
    ],
    category: "Корпоративное право",
    title: "Инвестирование: способы, риски, субъекты : монография",
    author: "Майфат А.В.",
    price: "4 450 ₽",
    oldPrice: "5 284 ₽",
  },
  {
    tags: [
      { text: "Бестселлер", color: "tag--bestseller" },
      { text: "1+1=3", color: "tag--sale" },
    ],
    image: "/img/booksSevera.svg",
    category: "Корпоративное право",
    title: "Инвестирование: способы, риски, субъекты : монография",
    author: "Майфат А.В.",
    price: "4 450 ₽",
    oldPrice: "5 284 ₽",
    rating: [
      { icon: IconsStar, text: "4.9", color: "tag--rating" },
      { icon: IconsPercent, text: "89% рекомендуют", color: "tag--percent" },
    ],
  },
];
const news = [
  {
    image: "/img/newsCard.svg",
    date: "16 июня 2020",
    title:
      "Бесплатный онлайн-семинар. Доктрина stare decisis: борьба за прецедент в рос...",
    text: "18 июня в «Клубе цивилистов» пройдет бесплатный онлайн-семинар по проблематике судебного прецедента. Мероприятие приуроч...",
  },
  {
    image: "/img/news2.svg",
    date: "16 июня 2020",
    title:
      "Бесплатный онлайн-семинар. Доктрина stare decisis: борьба за прецедент в рос...",
    text: "18 июня в «Клубе цивилистов» пройдет бесплатный онлайн-семинар по проблематике судебного прецедента. Мероприятие приуроч...",
  },
  {
    image: "/img/news3.svg",
    date: "16 июня 2020",
    title:
      "Бесплатный онлайн-семинар. Доктрина stare decisis: борьба за прецедент в рос...",
    text: "18 июня в «Клубе цивилистов» пройдет бесплатный онлайн-семинар по проблематике судебного прецедента. Мероприятие приуроч...",
  },
];
</script>

<template>
  <section class="section">
    <h2 class="section__header">
      {{ title }}
      <div class="section__header__buttons">
        <UiNavButton prev> </UiNavButton>
        <UiNavButton next> </UiNavButton>
      </div>
    </h2>
    <div class="section__main" v-if="!props.news">
      <BookCard :book="item" v-for="(item, index) in books" :key="index" />
    </div>
    <div class="section__main-news" v-else>
      <NewsCard :news="item" v-for="(item, index) in news" :key="index" />
    </div>

    <div class="section__footer">{{ footer }}</div>
  </section>
</template>

<style lang="scss" scoped>
.section {
  width: 100%;
  display: flex;
  align-items: stretch;
  justify-content: center;
  flex-direction: column;
  background-color: #ffffff;
  position: relative;
  border-radius: 5px;
  max-width: 1141px;
  margin: 0 10px;

  &__header {
    height: 60px;
    padding: 15px 25px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    font-size: 20px;
    color: #1c294d;

    &::after {
      content: "";
      width: 100%;
      height: 1px;
      background-color: #1c294d26;
      position: absolute;
      top: 59px;
      left: 0;
    }
  }

  &__main {
    height: 460px;
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 1px;
    background-color: #ffffff;
    overflow: hidden;

    @media (min-width: 556px) {
      gap: 29px;
    }

    &-news {
      height: 445px;
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 30px;
      overflow: hidden;
    }
  }
  &__footer {
    height: 40px;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 14px;
    color: #1c294d;

    &::before {
      content: "";
      width: 100%;
      height: 1px;
      position: absolute;
      background-color: #1c294d26;
      bottom: 39px;
      left: 0;
    }
  }
}
</style>
