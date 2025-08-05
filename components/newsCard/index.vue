<script setup>
const props = defineProps({
  news: {
    type: Object,
    required: true,
  },
});
</script>
<template>
  <div class="newsCard">
    <img class="newsCard__img" :src="news.image" />

    <div class="newsCard__content">
      <a href="" class="newsCard__content-date"> {{ news.date }} </a>
      <a href="" class="newsCard__content-title">
        {{ news.title }}
      </a>
      <span class="newsCard__content-text"> {{ news.text }} </span>
    </div>

    <UiButton class="newsCard__button"> Читать </UiButton>
  </div>
</template>
<style lang="scss">
.newsCard {
  max-width: 355px;
  padding: 20px 10px;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: stretch;
  background-color: #ffffff;

  @media (min-width: 556px) {
    padding: 20px;
    max-width: 360px;
  }

  &__img {
    width: 355px;

    @media (min-width: 556px) {
      width: 320px;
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

    &-date {
      padding-top: 15px;
      font-weight: 400;
      font-size: 12px;
      line-height: 15px;
      color: #1c294d80;
    }
    &-title {
      padding: 5px 0 8px;
      font-family: "roboto", sans-serif;
      font-weight: 500;
      font-size: 16px;
      line-height: 20px;
      color: #1c294d;
    }
    &-text {
      padding-bottom: 12px;
      font-weight: 400;
      font-size: 14px;
      line-height: 20px;
      color: #1c294d;
    }
  }

  &__button {
    width: 100%;
    height: 40px;
    padding: 10px 0;
    display: flex;
    justify-content: center;
    align-items: center;
  }
}
</style>
