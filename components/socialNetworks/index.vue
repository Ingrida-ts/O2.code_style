<script setup>
import { IconsInsta } from "#components";
</script>

<template>
  <div class="social-networks">
    <a href="#" class="social-networks__facebook">
      <icons-facebook />
    </a>

    <a href="#" class="social-networks__twitter">
      <icons-twitter />
    </a>

    <a href="#" class="social-networks__insta">
      <IconsInsta />
    </a>
  </div>
</template>

<style lang="scss">
.social-networks {
  width: 150px;
  height: 40px;
  display: flex;
  justify-content: space-between;
}
</style>
