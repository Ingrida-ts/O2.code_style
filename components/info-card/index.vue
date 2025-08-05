<script setup>
const props = defineProps({
  card: {
    type: Object,
    required: false,
  },
});
</script>

<template>
  <div class="info-card">
    <img class="info-card__img" :src="card.image" />
    <div class="info-card__wrapper">
      <p class="info-card__title">{{ card.title }}</p>
      <p class="info-card__text">{{ card.text }}</p>
    </div>
  </div>
</template>

<style lang="scss">
.info-card {
  max-width: 355px;
  padding: 40px 20px 40px 0px;
  display: flex;
  background-color: #ffffff;
  border-radius: 5px;

  @media (min-width: 556px) {
    flex: 1 0 263px;
  }

  &__img {
    height: 90px;
    position: relative;
    left: 0px;
    top: 0px;

    @media (min-width: 556px) {
      max-width: 100px;
      height: 70px;
    }
  }

  &__wrapper {
    display: flex;
    flex-direction: column;
    justify-content: space-evenly;
    align-items: start;
  }

  &__title {
    color: #1c294d;
    font-weight: 600;

    @media (min-width: 556px) {
      font-size: 14px;
    }
  }

  &__text {
    font-size: 14px;
    color: #1c294d80;

    @media (min-width: 556px) {
      font-size: 12px;
    }
  }
}
</style>
