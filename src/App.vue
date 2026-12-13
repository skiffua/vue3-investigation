<script setup lang="ts">
import Component1 from './components/Component1.vue';
import DebounceTesting from './components/DebounceTest.vue';
import CSSPlayground from "./components/CSSPlayground.vue";
</script>

<template>
  <c-s-s-playground />
  <debounce-testing />
  <component1 :msg="'Message'" />
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
