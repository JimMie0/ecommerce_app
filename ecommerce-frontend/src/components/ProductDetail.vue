<template>
  <div>
    <h2>Product Details</h2>
    <div v-if="loading">Loading...</div>
    <div v-else-if="error">{{ error }}</div>
    <div v-else-if="product">
      <h3>{{ product.name }}</h3>
      <p>{{ product.description }}</p>
      <p>Price: ${{ product.price }}</p>
      <p>Stock: {{ product.stock }}</p>
      <button @click="addToCart(product)">Add to Cart</button>
    </div>
    <div v-else>Product not found</div>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: 'ProductDetail',
  data() {
    return {
      product: null,
      loading: true,
      error: null
    }
  },
  async created() {
    try {
      const response = await axios.get(`/api/products/${this.$route.params.id}`)
      this.product = response.data
    } catch (error) {
      this.error = 'Failed to load product'
    } finally {
      this.loading = false
    }
  },
  methods: {
    addToCart(product) {
      let cart = JSON.parse(localStorage.getItem('cart') || '[]')
      cart.push(product)
      localStorage.setItem('cart', JSON.stringify(cart))
      alert('Added to cart')
    }
  }
}
</script>