<template>
  <section class="page-section">
    <div class="container mx-auto px-3 md:px-5">
      <h3 class="section-title">Our Tea Blog</h3>
      <div class="flex flex-wrap items-center sm:justify-items-center flex-col sm:flex-row">
        <TeaBlogItem
          class="max-w-[340px] sm:max-w-[640px] mb-10 ml-0"
          :class="{ 'sm:ml-15': index % 2 }"
          v-for="(blog, index) in blogList"
          :key="index"
          :image-path="blog.imagPath"
          :title="blog.title"
          :author="blog.author"
        />
      </div>
      <div class="mt-15 text-center">
        <AppButton message="View all"></AppButton>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
interface IBlogParams {
  imagPath: string;
  title: string;
  author: string;
}
import AppButton from "./AppButton.vue";
import TeaBlogItem from "./TeaBlogItem.vue";
const blogList: IBlogParams[] = [
  {
    imagPath: "/tea-blog-1.jpg",
    title: "Tea Time Travels: Funny Moments from Around the World",
    author: "Robinson Crusoe",
  },
  {
    imagPath: "/tea-blog-2.jpg",
    title: "The Role of Tea in Mental Health",
    author: "Joker",
  },
  {
    imagPath: "/tea-blog-3.jpg",
    title: "Tea-rific Tales: Hilarious Stories from Tea Lovers",
    author: "Casper the Friendly Ghost",
  },
  {
    imagPath: "/tea-blog-4.jpg",
    title: "Tea and Caffeine: Effects on the Brain and Behavior",
    author: "Author Authorius",
  },
];
</script>

<style scoped></style>
