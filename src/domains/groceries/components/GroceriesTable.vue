<script setup>
import { computed } from 'vue'
import { ref } from 'vue'
const { producten } = defineProps({
  producten: Array,
})

const totaal = computed(() => {
  return producten.reduce((sum, product) => {
    return sum + product.prijs * product.hoeveelheid
  }, 0)
})
</script>

<template>
  <div class="container">
    <h1>Boodschappenlijst</h1>

    <table>
      <thead>
        <tr>
          <th>Product</th>
          <th>Prijs</th>
          <th>Hoeveelheid</th>
          <th>Subtotaal</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="product in producten" :key="product.naam">
          <td>{{ product.naam }}</td>
          <td>€{{ product.prijs.toFixed(2) }}</td>
          <td>
            <input
              v-model.number="product.hoeveelheid"
              type="number"
              min="0"
              class="quantity-input"
            />
          </td>
          <td>€{{ (product.prijs * product.hoeveelheid).toFixed(2) }}</td>
        </tr>
      </tbody>
    </table>

    <div class="totaal">
      <strong>Totaal: €{{ totaal.toFixed(2) }}</strong>
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  color: #333;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-bottom: 20px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

thead {
  background-color: #4caf50;
  color: white;
}

th {
  padding: 12px;
  text-align: left;
  font-weight: bold;
}

td {
  padding: 12px;
  border-bottom: 1px solid #ddd;
}

tbody tr:hover {
  background-color: #f5f5f5;
}

.quantity-input {
  width: 60px;
  padding: 5px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
}

.totaal {
  text-align: right;
  padding-right: 12px;
  font-size: 18px;
  color: #333;
}
</style>
