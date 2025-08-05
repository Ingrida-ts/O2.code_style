<script setup></script>

<template>
  <div class="ui-slider">
    <img src="/public/img/slider-image.png" class="ui-slider__slide-image" />

    <div class="ui-slider__nav">
      <UiNavButton class="ui-slider__nav-button"> Prev </UiNavButton>
      <UiNavButton class="ui-slider__nav-button"> Next </UiNavButton>
    </div>
  </div>
</template>

<style lang="scss">
.ui-slider {
  position: relative;
  max-width: 750px;

  @media (max-width: $mobile) {
    width: 355px;
  }

  &__slide-image {
    width: 100%;

    @media (max-width: $mobile) {
      width: 355px;
    }
  }

  &__nav {
    width: 100%;
    position: absolute;
    top: 50%;
    translate: 0 -50%;
    padding-inline: 30px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    z-index: 10;
  }
}
</style>
