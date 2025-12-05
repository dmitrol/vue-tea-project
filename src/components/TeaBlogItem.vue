<template>
  <div class="flex flex-wrap sm:flex-nowrap text-sm">
    <img class="w-full sm:w-auto" :src="imagePath" alt="" />
    <div class="flex flex-col justify-between h-full ml-4 mt-2.5 sm:mt-0">
      <div>
        <div class="text-2xl">{{ title }}</div>
        <div class="py-2.5">by {{ author }}</div>
      </div>
      <a href="#" class="flex items-center">
        <span class="mr-2">Read</span>
        <ArrowIcon />
      </a>
    </div>
  </div>
</template>
<script setup lang="ts">
import ArrowIcon from './svg/ArrowIcon.vue';

interface IProps {
  imagePath: string;
  title: string;
  author: string;
}

const { imagePath, title, author } = defineProps<IProps>();

const emit = defineEmits<{
  (e: "update", item: string): void;
}>();
</script>

<style scoped></style>
