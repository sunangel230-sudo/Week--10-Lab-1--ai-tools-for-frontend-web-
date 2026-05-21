<template>
  <div class="bizstock">
    <!-- TITLE -->
    <h1>BizStock</h1>

    <!-- FORM (always under title) -->
    <ProductForm @add-product="addProduct" />

    <!-- TABLE -->
    <ProductTable
      :products="products"
      @delete-product="deleteProduct"
      @toggle-product="toggleProduct"
    />
  </div>
</template>

<script>
import ProductForm from "./components/ProductForm.vue";
import ProductTable from "./components/ProductTable.vue";

export default {
  components: {
    ProductForm,
    ProductTable,
  },
  data() {
    return {
      products: [],
    };
  },
  methods: {
    addProduct(product) {
      this.products.push(product);
    },
    deleteProduct(index) {
      this.products.splice(index, 1);
    },
    toggleProduct(index) {
      this.products[index].inStock = !this.products[index].inStock;
    },
  },
};
</script>

<style>
.bizstock {
  max-width: 900px;
  margin: auto;
  font-family: Arial, sans-serif;

  /* IMPORTANT: spacing so layout doesn't stick together */
  display: flex;
  flex-direction: column;
  gap: 20px;
}

h1 {
  text-align: center;
}
</style>
