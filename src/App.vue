<script setup>
import StockList from "./components/StockList.vue";
</script>

<template>
  <div id="stockList">
    <StockList />
  </div>
</template>

<style scoped>
#stockList {
  grid-column: 1 / span 2;
  display: flex;
  flex-direction: column;
  align-items: center;
}
</style>
