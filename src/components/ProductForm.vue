<template>
  <form @submit.prevent="submitProduct" class="form">
    <input v-model="product.name" placeholder="Product name" required />

    <textarea v-model="product.description" placeholder="Description" required />

    <input v-model.number="product.price" type="number" placeholder="Price (€)" required />

    <select v-model="product.category" required>
      <option disabled value="">Category</option>
      <option>Electronics</option>
      <option>Clothing</option>
      <option>Home</option>
      <option>Accessories</option>
    </select>

    <button type="submit">Add Product</button>
  </form>
</template>

<script>
export default {
  data() {
    return {
      product: {
        name: "",
        description: "",
        price: 0,
        category: "",
        inStock: true,
      },
    };
  },
  methods: {
    submitProduct() {
      this.$emit("add-product", { ...this.product });

      this.product = {
        name: "",
        description: "",
        price: 0,
        category: "",
        inStock: true,
      };
    },
  },
};
</script>

<style scoped>
.form {
  display: grid;
  gap: 10px;
  margin-bottom: 20px;
}

input,
textarea,
select,
button {
  padding: 8px;
  font-size: 14px;
}

button {
  background: #1f8f4a;
  color: white;
  border: none;
}
</style>