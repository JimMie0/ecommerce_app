<template>
  <div>
    <h2>Shopping Cart</h2>
    <div v-if="cart.length === 0">Your cart is empty</div>
    <div v-else>
      <div v-for="(item, index) in cart" :key="index" class="cart-item">
        <h3>{{ item.name }}</h3>
        <p>Price: ${{ item.price }}</p>
        <button @click="removeFromCart(index)">Remove</button>
      </div>
      <p>Total: ${{ total }}</p>
      <button @click="checkout">Checkout</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Cart',
  data() {
    return {
      cart: []
    }
  },
  computed: {
    total() {
      return this.cart.reduce((sum, item) => sum + item.price, 0)
    }
  },
  created() {
    this.cart = JSON.parse(localStorage.getItem('cart') || '[]')
  },
  methods: {
    removeFromCart(index) {
      this.cart.splice(index, 1)
      localStorage.setItem('cart', JSON.stringify(this.cart))
    },
    checkout() {
      alert('Checkout not implemented yet')
    }
  }
}
</script>

<style scoped>
.cart-item {
  border: 1px solid #ddd;
  padding: 1rem;
  margin: 1rem;
}
</style>