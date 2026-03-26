<template>
  <div id="app">
    <header>
      <h1>Ecommerce Store</h1>
      <nav>
        <router-link to="/">Home</router-link> |
        <router-link to="/products">Products</router-link> |
        <router-link to="/cart">Cart ({{ cart.length }})</router-link>
      </nav>
    </header>
    <main>
      <router-view />
    </main>
  </div>
</template>

<script>
import { ref } from 'vue'

export default {
  name: 'App',
  setup() {
    const cart = ref([])

    return {
      cart
    }
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
}

header {
  background-color: #f8f9fa;
  padding: 1rem;
}

nav {
  margin-top: 1rem;
}
</style>