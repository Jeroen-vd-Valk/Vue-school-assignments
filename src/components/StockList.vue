<script setup>
import { onMounted, ref } from "vue";

const stocks = ref([
  { name: "BMW", price: 61.05, previousPrice: 0, currency: "€" },
  { name: "AMD", price: 176.5, previousPrice: 0, currency: "$" },
  { name: "Microsoft", price: 403.33, previousPrice: 0, currency: "$" },
  { name: "Alphabet", price: 330.2, previousPrice: 0, currency: "$" },
]);

function updateStocks() {
  stocks.value.forEach((stock) => {
    stock.previousPrice = stock.price;
    stock.price += (Math.random() - 0.5) * 2;
    if (stock.price < 0) stock.price = 0;
  });
}

onMounted(() => {
  updateStocks();
  autoUpdate();
});

function autoUpdate() {
  window.setInterval(function () {
    updateStocks();
  }, 1000);
}
</script>

<template>
  <h1>Stock List</h1>
  <table>
    <thead>
      <tr>
        <th>Name:</th>
        <th>Current price:</th>
        <th>Previous price:</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="stock in stocks">
        <td>{{ stock.name }}</td>
        <td :class="stock.price > stock.previousPrice ? 'up' : 'down'">
          {{ stock.currency }} {{ parseFloat(stock.price).toFixed(3) }}
        </td>
        <td>{{ stock.currency }} {{ parseFloat(stock.previousPrice).toFixed(3) }}</td>
      </tr>
    </tbody>
  </table>

  <button @click="updateStocks">Update</button>
</template>

<style scoped>
table {
  background-color: hsl(198, 50%, 95%);
}

.down {
  background-color: salmon;
}

.up {
  background-color: lightgreen;
}
</style>
