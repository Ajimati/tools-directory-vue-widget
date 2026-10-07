<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Handy tools in your browser</h1>
    <p>A small directory of embeddable tools for safety and verification.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <p><small>Free tools can change; check each one.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
