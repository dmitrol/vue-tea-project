<script setup lang="ts">
import Header from "./components/Header.vue";
import TopBlock from "./components/TopBlock.vue";
import BlockQuote from "./components/BlockQuote.vue";
import OurCollections from "./components/OurCollections.vue";
import ClientsSay from "./components/ClientsSay.vue";
import TeaBlog from "./components/TeaBlog.vue";
import KnowMore from "./components/KnowMore.vue";
import WePrioritise from "./components/WePrioritise.vue";
import Footer from "./components/Footer.vue";
</script>

<template>
  <Header />
  <main>
    <TopBlock />
    <BlockQuote />
    <OurCollections />
    <ClientsSay />
    <TeaBlog />
    <KnowMore />
    <WePrioritise />
  </main>
  <Footer />
</template>

<style scoped></style>
