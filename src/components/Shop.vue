<template>
  <div class="shop">
    <header class="header">
      <h1>Toko Online</h1>
      <button @click="logout" class="logout-btn">Logout</button>
    </header>
    
    <div class="products">
      <div v-for="product in products" :key="product.id" class="product-card">
        <img :src="product.image" :alt="product.name">
        <h3>{{ product.name }}</h3>
        <p class="price">Rp {{ product.price.toLocaleString() }}</p>
        <button @click="addToCart(product)" class="add-btn">Tambah ke Keranjang</button>
      </div>
    </div>

    <div class="cart" v-if="cart.length > 0">
      <h3>Keranjang ({{ cart.length }})</h3>
      <div v-for="item in cart" :key="item.id" class="cart-item">
        <span>{{ item.name }} - Rp {{ item.price.toLocaleString() }}</span>
        <button @click="removeFromCart(item.id)" class="remove-btn">Hapus</button>
      </div>
      <p class="total">Total: Rp {{ total.toLocaleString() }}</p>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      products: [
        { id: 1, name: 'Laptop', price: 8000000, image: 'https://via.placeholder.com/200x150?text=Laptop' },
        { id: 2, name: 'Smartphone', price: 3000000, image: 'https://via.placeholder.com/200x150?text=Phone' },
        { id: 3, name: 'Headphone', price: 500000, image: 'https://via.placeholder.com/200x150?text=Headphone' },
        { id: 4, name: 'Mouse', price: 150000, image: 'https://via.placeholder.com/200x150?text=Mouse' },
        { id: 5, name: 'Keyboard', price: 300000, image: 'https://via.placeholder.com/200x150?text=Keyboard' },
        { id: 6, name: 'Monitor', price: 2000000, image: 'https://via.placeholder.com/200x150?text=Monitor' }
      ],
      cart: []
    }
  },
  computed: {
    total() {
      return this.cart.reduce((sum, item) => sum + item.price, 0)
    }
  },
  methods: {
    addToCart(product) {
      this.cart.push({ ...product })
    },
    removeFromCart(id) {
      const index = this.cart.findIndex(item => item.id === id)
      if (index > -1) this.cart.splice(index, 1)
    },
    logout() {
      localStorage.removeItem('isLoggedIn')
      this.$router.push('/login')
    }
  },
  mounted() {
    if (!localStorage.getItem('isLoggedIn')) {
      this.$router.push('/login')
    }
  }
}
</script>

<style scoped>
.shop {
  max-width: 1200px;
  margin: 0 auto;
  padding: 1rem;
}
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid #eee;
}
.logout-btn {
  padding: 0.5rem 1rem;
  background: #dc3545;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
.products {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 1rem;
  margin-bottom: 2rem;
}
.product-card {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 1rem;
  text-align: center;
  background: white;
}
.product-card img {
  width: 100%;
  height: 150px;
  object-fit: cover;
  border-radius: 4px;
}
.price {
  font-size: 1.2rem;
  font-weight: bold;
  color: #007bff;
}
.add-btn {
  padding: 0.5rem 1rem;
  background: #28a745;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
.cart {
  background: #f8f9fa;
  padding: 1rem;
  border-radius: 8px;
  margin-top: 2rem;
}
.cart-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem 0;
  border-bottom: 1px solid #eee;
}
.remove-btn {
  padding: 0.25rem 0.5rem;
  background: #dc3545;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.8rem;
}
.total {
  font-size: 1.2rem;
  font-weight: bold;
  text-align: right;
  margin-top: 1rem;
}
</style>