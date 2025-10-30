<script setup>
import Navbar from '@/components/Navbar.vue';
import { RouterView } from 'vue-router';
</script>

<template>
 <!--Navbar je tukaj ker je skos prkazan-->
 <!--RouterView pa ker se preusmerimo na stran-->
 <!--in polo odvisno kater / je -->
  <Navbar />
  <RouterView />
  
  
</template>


