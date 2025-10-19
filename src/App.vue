<script setup>
import VisualEstudiante from './components/VisualEstudiante.vue';
</script>

<template>
  <div class="app-container">
    <VisualEstudiante/>
  </div>
</template>

<style>
/* globales*/
body, html {
  background-color: white;
  margin: 0;
  padding: 0;
  width: 100%;
  min-height: 100vh;
  display: block;
}

#app {
  margin: 0;
  padding: 0;
  width: 100%;
  min-height: 100vh;
  background-color: white;
  display: flex;
  justify-content: center;
  align-items: center;
}

.app-container {
  width: 100%;
  min-height: 100vh;
  padding: 20px;
  background-color: white;
}
</style>