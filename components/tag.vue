<script setup>
const props = defineProps({
  icon: {
    type: Object,
    required: false,
  },
  color: {
    type: String,
    required: false,
  },
});
</script>

<template>
  <div class="tag" :class="color">
    <component :is="icon" v-if="icon" />
    <slot />
  </div>
</template>

<style lang="scss" scope>
.tag {
  display: flex;
  flex-wrap: nowrap;
  gap: 4px;
  padding: 5px 10px;
  border-radius: 5px;
  font-family: "Roboto", sans-serif;
  font-weight: 500;
  font-size: 12px;

  color: #ff7a00;
  background-color: #ff7a0026;

  &--rating {
    color: #ffa34d;
    background-color: #ff7a0026;
  }
  &--percent {
    color: #7986cb;
    background-color: rgba(121, 134, 203, 0.15);
  }
  &--bestseller {
    color: rgba(172, 142, 227, 1);
    background-color: rgba(238, 233, 247, 1);
  }
  &--sale {
    color: rgba(255, 79, 82, 1);
    background-color: rgba(255, 238, 238, 1);
  }
  &--new {
    color: rgba(61, 196, 126, 1);
    background-color: rgba(226, 246, 236, 1);
  }
}
</style>
