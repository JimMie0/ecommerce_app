<template>
  <div>
    <h2>Products</h2>
    <div v-if="loading">Loading...</div>
    <div v-else-if="error">{{ error }}</div>
    <div v-else>
      <div v-for="product in products" :key="product.id" class="product-card">
        <h3>{{ product.name }}</h3>
        <p>{{ product.description }}</p>
        <p>Price: ${{ product.price }}</p>
        <p>Stock: {{ product.stock }}</p>
        <router-link :to="`/products/${product.id}`">View Details</router-link>
        <button @click="addToCart(product)">Add to Cart</button>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: 'ProductList',
  data() {
    return {
      products: [],
      loading: true,
      error: null
    }
  },
  async created() {
    try {
      const response = await axios.get('/api/products')
      this.products = response.data
    } catch (error) {
      this.error = 'Failed to load products'
    } finally {
      this.loading = false
    }
  },
  methods: {
    addToCart(product) {
      // For simplicity, use local storage or a global store
      let cart = JSON.parse(localStorage.getItem('cart') || '[]')
      cart.push(product)
      localStorage.setItem('cart', JSON.stringify(cart))
      alert('Added to cart')
    }
  }
}
</script>

<style scoped>
.product-card {
  border: 1px solid #ddd;
  padding: 1rem;
  margin: 1rem;
  display: inline-block;
}
</style>