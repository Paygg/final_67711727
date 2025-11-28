<script setup>
import NavBar from "./components/NavBar.vue";
</script>

<template>
  <NavBar />
  <router-view />
</template>

<style scoped>
.navbar {
  background-color: #6610f2 !important;
}
.nav-link {
  color: white !important;
  font-weight: 500;
}
.nav-link:hover {
  text-decoration: underline;
}
</style>
