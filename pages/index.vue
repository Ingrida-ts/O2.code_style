<script setup>
const firstSection = {
  title: "Новые поступления",
  footer: "Показать все книги раздела",
  news: false,
};
const secondSection = {
  title: "Готовятся к выходу",
  footer: "Показать все книги раздела",
  news: false,
};
const thirdSection = {
  title: "Новости",
  footer: "Показать все новости",
  news: true,
};
</script>

<template>
  <div class="pages">
    <HeroSection />
    <FirstSection
      :title="firstSection.title"
      :footer="firstSection.footer"
      :news="firstSection.news"
    />
    <Subscribe />
    <FirstSection
      :title="secondSection.title"
      :footer="secondSection.footer"
      :news="secondSection.news"
    />
    <InfoSection />
    <FirstSection
      :title="thirdSection.title"
      :news="thirdSection.news"
      :footer="thirdSection.footer"
    />
  </div>
</template>

<style lang="scss">
.pages {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 10px;
  padding-bottom: 10px;
  background-color: #f7f7f7;
  /* padding: 10px; */

  @media (min-width: 1024px) {
    gap: 30px;
    padding-bottom: 30px;
  }
}
</style>
