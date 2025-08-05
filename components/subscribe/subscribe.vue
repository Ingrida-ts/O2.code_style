<template>
  <aside class="subscribe">
    <div class="subscribe-text">
      <span>
        Скидка 200 ₽
        <component :is="icon" />
      </span>
      <span> при подписке на рассылку Издательства </span>
    </div>

    <input
      type="text"
      id="email"
      class="subscribe__input"
      placeholder="Введите ваш Email"
    />
    <UiButton :class="'ui-button--accent'"> Подписаться </UiButton>
  </aside>
</template>
<script setup>
import { IconsDecor3 } from "#components";

const icon = IconsDecor3;
</script>
<style lang="scss">
.subscribe {
  max-width: 1141px;
  width: 100%;
  padding: 20px 10px;
  margin: 0 10px;
  display: flex;
  justify-content: space-between;
  align-items: stretch;
  flex-direction: column;
  gap: 10px;
  background-color: #0288d1;
  border-color: #ffffff;
  border-radius: 5px;
  z-index: 1;

  @media (min-width: $mobile) {
    padding: 32px 45px;
    margin: 0;
    flex-direction: row;
    align-items: center;
  }

  &-text {
    font-size: 18px;
    padding: 11px 15px;

    @media (min-width: $mobile) {
      padding: 0 5px 0 0;
    }

    span {
      position: relative;
      color: #ffffff;
      z-index: 1;
    }
  }
  &__input {
    padding: 10px 15px;
    border: 1px solid $border;
    border-radius: 5px;
    outline: none;
    flex-grow: 1;
    flex-shrink: 1;
  }

  svg {
    position: absolute;
    top: 0;
    right: 0;
    translate: 9% -15%;
    z-index: -1;
  }
}
</style>
