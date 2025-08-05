<script setup>
import { UiSearch } from "#components";
</script>

<template>
  <div class="footer-top">
    <div class="footer-top__subscribe">
      <IconsLogo class="footer-top__subscribe--icon" />
      <UiSearch
        class="footer-top__subscribe-search"
        :is-text="false"
        :text="'Подписаться на рассылку'"
      />
    </div>

    <div class="footer-top__social-networks">
      <SocialNetworks />
    </div>
  </div>
</template>

<style lang="scss">
.footer-top {
  padding: 0 20px 0 20px;
  display: flex;
  justify-content: center;
  flex-wrap: wrap-reverse;
  background-color: #1c294d0d;
  position: relative;

  @media (min-width: 1024px) {
    padding: 0 113px;
  }

  &::before {
    content: "";
    height: 1px;
    width: 100%;
    position: absolute;
    background-color: #1c294d26;
    bottom: 80px;
    left: 0;
    @media (min-width: 1024px) {
      display: none;
    }
  }

  &__social-networks {
    padding: 20px 0 20px 0;
    display: flex;
    flex: 1 0 auto;
    justify-content: center;
    @media (min-width: 1024px) {
      justify-content: flex-end;
    }
  }

  &__subscribe {
    /* padding-top: 20px;
    padding-bottom: 20px; */
    padding: 20px 0;
    display: flex;
    justify-content: space-between;
    flex: 1 1 auto;
    flex-wrap: nowrap;

    &--icon {
      flex: 0 0 50px;
      margin-right: 15px;
    }
  }
}
</style>
