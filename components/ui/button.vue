<script setup>
const props = defineProps({
  isIcon: {
    type: Boolean,
    default: true,
  },
  isText: {
    type: Boolean,
    default: true,
  },
  icon: {
    type: Object,
    required: false,
  },
  accent: {
    type: Boolean,
    default: false,
  },
});
</script>

<template>
  <button
    class="ui-button"
    :class="{ 'ui-button--icon': !text, 'ui-button--accent': accent }"
  >
    <component :is="icon" />

    <slot v-if="isText" />
  </button>
</template>

<style lang="scss">
.ui-button {
  padding: 8px 13px 7px;
  height: 35px;
  display: flex;
  align-items: center;
  flex-wrap: nowrap;
  justify-content: space-between;
  gap: 10px;
  font-family: "roboto", sans-serif;
  font-size: 14px;
  font-weight: 500;
  color: #1c294d;
  background-color: #ffffff;
  border: 1px solid #eeeeee;
  border-radius: 4px;
  transition: 0.2s;
  cursor: pointer;

  @media (min-width: 556px) {
    height: 40px;
    padding: 12px 25px 13px;
  }
  &--icon {
    padding: 7px 6px 6px 7px;
    @media (min-width: 556px) {
      padding: 10px;
    }
  }
  &--accent {
    padding: 10px 25px;
    justify-content: center;
    border-color: #ffffff;
    color: #ffffff;
    background-color: #0288d1;
  }

  svg {
    width: 20px;
    height: 20px;
  }
}
</style>
