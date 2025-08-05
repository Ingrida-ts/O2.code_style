<script setup>
import { IconsPriceList } from "#components";
</script>
<template>
  <div class="file">
    <IconsPriceList />
    <div class="file__wrapper">
      <span class="file__title">Скачать прайс-лист</span>
      <span class="file__text">PDF, 12 Mb </span>
    </div>
  </div>
</template>
<style lang="scss">
.file {
  width: 166px;
  display: flex;
  align-items: center ;
  gap: 2px;
  &__wrapper {
    display: flex;
    flex-direction: column;
  }
  &__title {
    font-weight: 400;
    font-size: 14px;
    line-height: 20px;
    color: #282f36cc;
  }
  &__text {
    font-weight: 400;
    font-size: 12px;
    line-height: 15px;
    color: #282f3680;
  }
}
</style>
