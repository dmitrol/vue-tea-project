<script setup lang="ts">
import AppButton from "./AppButton.vue";
</script>

<template>
  <section class="page-section color-section">
    <div class="container mx-auto px-3 md:px-5 ">
      <h3 class="section-title text-start">Want to know more?</h3>
      <div class="flex justify-center gap-10 xl:justify-between flex-wrap xl:flex-nowrap">
        <p class="max-w-[780px] xl:max-w-1/2 text-xl">
          Join our mailing list and stay up-to-date with the latest news,
          promotions, and exclusive offers from our tea store. Be the first to
          know about new tea arrivals, seasonal blends, and special discounts.
          Don't miss out on the tea-rrific perks - sign up today!
        </p>
        <div class="w-full max-w-[640px] xl:max-w-[580px]">
          <div class="flex">
            <input class="w-full border-b border-[#b8b58b] outline-none placeholder-[#b8b58b] text-xl px-4 mr-6" placeholder="name@email.com" type="text" />
            <AppButton message="Join"></AppButton> 
          </div>
          <div class="flex items-start py-3">
            <input type="checkbox" class="mt-1" />
            <p class="pl-2 text-sm">
              We take your privacy seriously and are committed to protecting
              your personal information. By subscribing to our mailing list, you
              are consenting to receive periodic emails from us about our
              products, promotions, and other tea-related information.
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
