<template>
  <tr :class="{ out: !product.inStock }">
    <td>{{ product.name }}</td>
    <td>{{ product.description }}</td>
    <td>{{ product.price }} €</td>
    <td>{{ product.category }}</td>
    <td>
      <input type="checkbox" :checked="product.inStock" @change="$emit('toggle')" />
      {{ product.inStock ? "In Stock" : "Out of Stock" }}
    </td>
    <td>
      <button @click="$emit('delete')">Delete</button>
    </td>
  </tr>
</template>

<script>
export default {
  props: {
    product: Object,
  },
};
</script>

<style scoped>
.out {
  background: #ffe6e6;
  opacity: 0.8;
}

button {
  background: red;
  color: white;
  border: none;
  padding: 5px;
}
</style>