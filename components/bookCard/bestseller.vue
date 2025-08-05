<script setup>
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
  <div class="bestseller">
    <div class="bestseller__top">
      <div class="bestseller__title">Книга дня</div>
      <Tag> 08:56:31 </Tag>
    </div>

    <img
      class="bestseller__image"
      src="../../public/img/image 213.svg"
      alt="book cover"
    />

    <div class="bestseller__content">
      <a href="" class="bestseller__content-category"> Корпоративное право </a>
      <a href="" class="bestseller__content-title">
        Инвестирование: способы, риски, субъекты : монография
      </a>
      <span class="bestseller__content-author"> Майфат А.В. </span>
      <div class="bestseller__content-price">4 450 ₽</div>
    </div>

    <div class="bestseller__buttons">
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
.bestseller {
  max-width: 360px;
  padding: 20px 20px 20px 26px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-direction: column;
  background-color: white;
  border-radius: 5px;

  @media (max-width: $mobile) {
    width: 355px;
    height: 464px;
  }

  &__image {
    @media (max-width: $mobile) {
      height: 200px;
      padding-left: 90px;
    }
  }

  &__top {
    width: 100%;
    padding-bottom: 20px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 4%;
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
  }
  &__content-category {
    padding-top: 15px;
    font-weight: 400;
    font-size: 12px;
    color: #1c294d80;
  }
  &__content-title {
    padding: 8px 0;
    font-family: "roboto", sans-serif;
    font-size: 14px;
    font-weight: 500;
    color: #1c294d;
  }
  &__content-author {
    padding-bottom: 8px;
    font-weight: 400;
    font-size: 12px;
    color: #1c294d;
  }
  &__content-price {
    padding-bottom: 12px;
    font-family: "roboto", sans-serif;
    font-weight: 700;
    font-size: 18px;
    color: #1c294d;
  }
  &__buttons {
    width: 100%;

    display: flex;
    justify-content: start;
    align-items: center;
    gap: 11px;
  }
}
</style>
