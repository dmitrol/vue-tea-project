<template>
  <button class="text-xl py-3 px-10 border border-black bg-white cursor-pointer">{{ message }}</button>
</template>
<script setup lang='ts'>

interface IProps {
  message?: string;
}

const { message = 'OK' } = defineProps<IProps>();
</script>

<style scoped></style>