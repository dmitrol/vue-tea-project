<script setup lang="ts">
import PrioritiseFourIcon from "./svg/PrioritiseFourIcon.vue";
import PrioritiseOneIcon from "./svg/PrioritiseOneIcon.vue";
import PrioritiseThreeIcon from "./svg/PrioritiseThreeIcon.vue";
import PrioritiseTwoIcon from "./svg/PrioritiseTwoIcon.vue";
</script>

<template>
  <section class="page-section">
    <div class="container mx-auto px-3 md:px-5">
      <h3 class="section-title">We Prioritise</h3>
      <div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-4">
        <div class="flex flex-col items-center">
          <div class="text-3xl">Single garden teas</div>
          <div class="text-xl font-[OpenSans-SemiBold] font-semibold mt-2.5 mb-10">Complete transparency</div>
          <PrioritiseOneIcon />
        </div>
        <div class="flex flex-col items-center">
          <div class="text-3xl">Only Loose leaf tea</div>
          <div class="text-xl font-[OpenSans-SemiBold] font-semibold mt-2.5 mb-10">Best Drinking Experience</div>
          <PrioritiseTwoIcon />
        </div>
        <div class="flex flex-col items-center">
          <div class="text-3xl">Customer support</div>
          <div class="text-xl font-[OpenSans-SemiBold] font-semibold mt-2.5 mb-10">No bots, no automated replies</div>
          <PrioritiseThreeIcon />
        </div>
        <div class="flex flex-col items-center">
          <div class="text-3xl">Fast shipping</div>
          <div class="text-xl font-[OpenSans-SemiBold] font-semibold mt-2.5 mb-10">Save, Convenient, Reliable</div>
          <PrioritiseFourIcon />
        </div>
      </div>
    </div>
  </section>
</template>
