<script setup>
import { ref } from "vue";

const count = ref(0);

function triggerError() {
  throw new Error("Ini error test dari Vue 🚨");
}
</script>

<template>
  <div style="padding: 40px">
    <h1>Vue + LogRocket Demo 🚀</h1>

    <button @click="count++">Klik Counter: {{ count }}</button>

    <br /><br />

    <button @click="triggerError" style="background: red; color: white">
      Trigger Error
    </button>
  </div>
</template>
