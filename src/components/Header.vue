<script setup lang="ts">
import NavigationMenu from "./NavigationMenu.vue";
import Logo from "./svg/Logo.vue";
import PayIcon from "./svg/PayIcon.vue";
import SearchIcon from "./svg/SearchIcon.vue";
import UserIcon from "./svg/UserIcon.vue";
</script>

<template>
  <header class="header">
    <div class="container mx-auto px-3 md:px-5">
      <div class="width-full flex justify-between items-center py-8">
        <Logo />
        <NavigationMenu class="hidden lg:block" />
        <div class="flex items-center">
          <a href="#">
            <PayIcon />
          </a>
          <a class="ml-3" href="#">
            <UserIcon />
          </a>
          <a class="ml-24" href="#">
            <SearchIcon />
          </a>
        </div>
      </div>
    </div>
  </header>
</template>
