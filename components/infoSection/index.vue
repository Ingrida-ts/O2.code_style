<script setup>
const cards = [
  {
    image: "/img/info-card1.svg",
    title: "Быстрая доставка",
    text: "Доставим бесплатно от 2000 ₽ по всей России",
  },
  {
    image: "/img/info-card2.svg",
    title: "Безопасная оплата",
    text: "Плати безопасно и легко онлайн на нашем сайте.",
  },
  {
    image: "/img/info-card3.svg",
    title: "Бонусная программа",
    text: "Дополнительная скидка 15% при регистрации",
  },
  {
    image: "/img/info-card4.svg",
    title: "Большой выбор",
    text: "Ежегодно выходит в свет более 100 книг",
  },
];
</script>

<template>
  <div class="info-section">
    <InfoCard :card="item" v-for="(item, index) in cards" :key="index" />
  </div>
</template>
<style lang="scss">
.info-section {
  max-width: 1141px;
  padding: 0 10px;
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 10px;
  background-color: #f9f9fa;

  @media (min-width: 556px) {
    padding: 0;
  }
}
</style>
