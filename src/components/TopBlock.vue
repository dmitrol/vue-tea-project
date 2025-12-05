<template>
  <section
    class="top-block bg-[url(/bg-top.jpg)] bg-no-repeat bg-cover bg-left text-white relative"
  >
    <div class="container mx-auto px-3 md:px-5">
      <div
        class="w-full h-[500px] flex flex-col justify-end font-[OpenSans-Regular]"
      >
        <h3 class="text-3xl sm:text-5xl md:text-6xl max-w-[380px] sm:max-w-[560px] md:max-w-[800px]">
          A cup of tea is a moment of calm in the chaos of life
        </h3>
        <div class="text-sm sm:text-lg md:text-2xl max-w-[420px] sm:max-w-[600px] md:max-w-[600px] mt-5 mb-12">
          Wide selection of high-quality teas from all over the world, carefully
          curated by tea experts.
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.top-block::after {
  content: "";
  background: linear-gradient(
    180deg,
    rgba(0, 0, 0, 0) 40%,
    rgba(0, 0, 0, 1) 100%
  );
  width: 100%;
  height: 100%;
  position: absolute;
  left: 0;
  top: 0;
}
</style>
