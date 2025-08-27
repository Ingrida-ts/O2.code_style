<script setup>
import IconsBlockMini1 from "@/components/icons/block-mini-1.vue";
import IconsBlockMini2 from "@/components/icons/block-mini-2.vue";
import IconsDecor1 from "@/components/icons/decor-1.vue";
import IconsDecor2 from "@/components/icons/decor-2.vue";

const slides = [
  { image: "/img/slider-image.png" },
  { image: "/img/slider-image.png" },
  { image: "/img/slider-image.png" },
];

const blocksMini = [
  {
    decorText: "Бесплатно",
    decorIcon: IconsDecor1,
    text: "доставим ваш заказ при покупке от 2000 ₽",
    image: IconsBlockMini1,
    default: true,
  },
  {
    decorText: "15%",
    decorIcon: IconsDecor2,
    text: "Скидка <br> при регистрации до",
    image: IconsBlockMini2,
    default: false,
  },
];
</script>

<template>
  <div class="hero-section">
    <div class="hero-section__wrapper">
      <Slider :slides="slides" />
      <BookCardBestseller class="hero-section__book-card--mobile" />
      <div class="hero-section__mini">
        <InfoBlockMini
          :blockMini="item"
          v-for="(item, index) in blocksMini"
          :key="index"
        />
      </div>
    </div>
    <BookCardBestseller class="hero-section__book-card--desctop" />
  </div>
</template>

<style lang="scss" scoped>
.hero-section {
  padding-top: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 30px;
  background-color: #f9f9fa;

  &__wrapper {
    display: flex;
    flex-direction: column;
    gap: 30px;

    @media (max-width: $mobile) {
      align-items: center;
      justify-content: center;
      gap: 10px;
    }
  }

  &__mini {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: center;
    gap: 30px;

    @media (max-width: $mobile) {
      gap: 10px;
    }
  }

  &__book-card--mobile {
    display: none;

    @media (max-width: $mobile) {
      display: block;
    }
  }

  &__book-card--desctop {
    @media (max-width: $mobile) {
      display: none;
    }
  }
}
</style>
