<script setup>
const props = defineProps({
  text: {
    type: String,
    required: true,
  },
  isText: {
    type: Boolean,
    default: true,
  },
  isButton: {
    type: Boolean,
    default: true,
  },
});
</script>

<template>
  <div class="ui-search" v-if="isButton">
    <input type="search" class="ui-search__input" :placeholder="props.text" />

    <button class="ui-search__button">
      <IconsSearchButton class="ui-search__button-small" v-if="!props.isText" />

      <div class="ui-search__button" v-else>
        <IconsSearch class="ui-search__button-icon" />
        <span class="ui-search__button-text">Искать</span>
      </div>
    </button>
  </div>
  <div class="ui-search--mobile" v-else>
    <input
      type="search"
      class="ui-search--mobile__input"
      :placeholder="props.text"
    />
    <IconsSearshMobile class="ui-search--mobile__icon" />
  </div>
</template>

<style lang="scss" scoped>
.ui-search {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: end;

  &__input {
    width: 100%;
    max-width: 450px;
    padding: 9px 15px;
    border: 1px solid $border;
    border-right: none;
    border-radius: 5px 0 0 5px;
    outline: none;
    font-size: 14px;
    line-height: 20px;
  }

  &__button {
    max-height: 40px;
    padding: 10px 15px;
    background-color: $accent;
    border: none;
    border-radius: 0 5px 5px 0;
    display: flex;
    align-items: center;
    justify-content: center;

    &-text {
      color: $white;
    }
  }
  &--mobile {
    display: flex;
    align-items: center;
    justify-content: end;
    position: relative;
    flex-wrap: nowrap;
    display: none;
    @media (max-width: $mobile) {
      display: flex;
    }
    &__input {
      background-color: #f7f7f7;
      min-width: 195px;
      padding: 9px 15px;
      border: none;
      border-radius: 5px;
      max-width: 450px;
      font-size: 14px;
      line-height: 20px;
    }
    &__icon {
      position: absolute;
      bottom: 10px;
      right: 10px;
    }
  }
}
</style>
