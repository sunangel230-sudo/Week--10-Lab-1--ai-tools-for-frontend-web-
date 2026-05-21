<template>
  <table class="table">
    <!-- HEADER (this is what you saw: Product | Description | etc.) -->
    <thead>
      <tr>
        <th>Product</th>
        <th>Description</th>
        <th>Price (€)</th>
        <th>Category</th>
        <th>Stock</th>
        <th>Actions</th>
      </tr>
    </thead>

    <!-- BODY -->
    <tbody>
      <ProductRow
        v-for="(product, index) in products"
        :key="index"
        :product="product"
        @delete="$emit('delete-product', index)"
        @toggle="$emit('toggle-product', index)"
      />
    </tbody>
  </table>
</template>

<script>
import ProductRow from "./ProductRow.vue";

export default {
  components: {
    ProductRow,
  },
  props: {
    products: Array,
  },
};
</script>

<style scoped>
.table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 10px;
}

th,
td {
  border: 1px solid #ddd;
  padding: 10px;
  text-align: left;
}
</style>
