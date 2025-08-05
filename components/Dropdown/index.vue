<script setup>
const props = defineProps({
  content: {
    type: Object,
    required: true,
  },
});
</script>

<template>
  <div class="dropdown">
    <div class="dropdown__wrapper">
      <button class="dropdown__button">{{ props.content.title }}</button>
      <icons-arrow class="dropdown__wrapper__icon" />
    </div>
    <div class="dropdown__content">
      <a
        class="dropdown__content__a"
        href="#"
        v-for="(item, index) in props.content.subtitle"
        :key="index"
      >
        {{ item }}</a
      >
    </div>
  </div>
</template>

<style lang="scss">
.dropdown {
  position: relative;
  background-color: #ffffff;

  &:hover {
    .dropdown__content {
      margin: 5px;
      display: flex;
      flex-wrap: wrap;
      align-items: start;
      justify-content: space-between;
      opacity: 1;
    }
  }
  @media (max-width: 1024px) {
    &::after {
      content: "";
      width: 100%;
      height: 1px;
      background-color: #1c294d26;
      position: absolute;
      top: 57px;
      left: 0;
    }
  }

  &__wrapper {
    display: flex;
    justify-content: space-between;
    align-items: center;

    @media (min-width: 1024px) {
      max-width: 175px;
    }
    &__icon {
      @media (min-width: 1024px) {
        display: none;
      }
    }
  }

  &__button {
    padding: 20px;
    font-size: 16px;
    background-color: #ffffff;
    color: #2a3d48;
    cursor: pointer;
  }

  &__content {
    width: 165px;
    position: absolute;
    background-color: #ffffff;
    z-index: 1;
    opacity: 0;
    transition: opacity 0.5s;

    @media (min-width: 1024px) {
      max-width: 175px;
      display: block;
      position: static;
      opacity: 1;
    }

    &__a {
      padding: 12px 16px;
      display: block;
      flex: 1 0 375px;
      font-size: 14px;
      text-decoration: none;
      color: #282f36cc;

      &:hover {
        background-color: #f1f1f1;
      }
    }
  }
}
</style>
