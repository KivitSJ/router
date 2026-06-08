<script setup>
import { ref } from 'vue'
import GroceriesTable from '../components/GroceriesTable.vue'
const producten = ref([
  { naam: 'Brood', prijs: 1.0, hoeveelheid: 0 },
  { naam: 'Broccoli', prijs: 0.99, hoeveelheid: 0 },
  { naam: 'Krentebollen', prijs: 1.2, hoeveelheid: 0 },
  { naam: 'Noten', prijs: 2.99, hoeveelheid: 0 },
])
</script>

<template>
  <div>
    <GroceriesTable :producten="producten" />
  </div>
</template>
