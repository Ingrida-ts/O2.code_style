<script setup>
import { IconsPercent, IconsStar } from "#components";

const props = defineProps({
  book: {
    type: Object,
    required: true,
  },
});
const buttons = [
  {
    icon: resolveComponent("IconsShopingCart"),
    text: "В Корзину",
  },
  {
    icon: resolveComponent("IconsFavourites"),
  },
];
</script>

<template>
  <div class="bookCard">
    <img :src="book.image" class="bookCard__img" />
    <div class="bookCard__tags">
      <Tag :color="item.color" v-for="(item, index) in book.tags" :key="index">
        {{ item.text }}
      </Tag>
    </div>

    <div class="bookCard__content">
      <a href="" class="bookCard__content-category"> {{ book.category }} </a>
      <a href="" class="bookCard__content-title">
        {{ book.title }}
      </a>
      <span class="bookCard__content-author"> {{ book.author }} </span>
      <div class="bookCard__content-price">{{ book.price }}</div>
    </div>
    <div class="bookCard__content-rating">
      <Tag
        :icon="item.icon"
        :color="item.color"
        v-for="(item, index) in book.rating"
        :key="index"
      >
        {{ item.text }}
      </Tag>
    </div>

    <div class="bookCard__buttons">
      <UiButton
        :icon="button.icon"
        v-for="(button, index) in buttons"
        :key="index"
      >
        {{ button.text }}
      </UiButton>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.bookCard {
  width: 177px;
  padding: 10px;
  position: relative;
  display: flex;
  flex-wrap: wrap;
  background-color: white;

  &__img {
    height: 180px;

    @media (min-width: 556px) {
      height: 200px;
    }
  }

  &__title {
    font-size: 17px;
    font-weight: 500;
    line-height: 20px;
    color: #1c294d;
  }

  &__content {
    display: flex;
    flex-direction: column;
    align-items: start;

    &-rating {
      padding-bottom: 12px;
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }

    &-category {
      padding-top: 15px;
      font-weight: 400;
      font-size: 12px;
      color: #1c294d80;
    }

    &-title {
      padding: 8px 0;
      font-family: "roboto", sans-serif;
      font-size: 14px;
      font-weight: 500;
      color: #1c294d;
    }

    &-author {
      padding-bottom: 8px;
      font-weight: 400;
      font-size: 12px;
      color: #1c294d;
    }

    &-price {
      padding-bottom: 12px;
      font-family: "roboto", sans-serif;
      font-weight: 700;
      font-size: 18px;
      color: #1c294d;
    }
  }

  &__buttons {
    width: 100%;
    display: flex;
    justify-content: start;
    align-items: center;
    gap: 5px;

    @media (min-width: 556px) {
      gap: 10px;
    }
  }
  &__tags {
    display: flex;
    flex-direction: column;
    align-items: center;
    position: absolute;
    gap: 10px;
    left: 20px;
    top: 20px;
  }

  @media (min-width: 556px) {
    flex: 1 0 263px;
    max-width: 263px;
    padding: 20px;
  }
}
</style>
