<template>
  <v-app>
    <!-- Navigation Bar -->
    <v-app-bar color="primary" dark elevation="4">
      <v-app-bar-nav-icon @click="drawer = !drawer"></v-app-bar-nav-icon>
      
      <v-toolbar-title class="text-h5 font-weight-bold">
        <v-icon large class="mr-2">mdi-cart</v-icon>
        ShopMall
      </v-toolbar-title>

      <v-spacer></v-spacer>

      <!-- Search Bar -->
      <v-text-field
        v-model="search"
        placeholder="Search products..."
        prepend-inner-icon="mdi-magnify"
        variant="outlined"
        density="compact"
        hide-details
        class="mx-4"
        style="max-width: 400px;"
      ></v-text-field>

      <!-- Action Icons -->
      <v-btn icon @click="toggleCart" class="mx-1">
        <v-badge :content="cartCount" color="error" v-if="cartCount > 0">
          <v-icon>mdi-cart</v-icon>
        </v-badge>
        <v-icon v-else>mdi-cart</v-icon>
      </v-btn>

      <v-btn icon @click="toggleUserMenu" class="mx-1">
        <v-icon>mdi-account</v-icon>
      </v-btn>
    </v-app-bar>

    <!-- Navigation Drawer -->
    <v-navigation-drawer v-model="drawer" temporary>
      <v-list nav dense>
        <v-list-item prepend-icon="mdi-home" title="Home" value="home" @click="$router.push('/')"></v-list-item>
        <v-list-item prepend-icon="mdi-store" title="Products" value="products" @click="$router.push('/products')"></v-list-item>
        <v-list-item prepend-icon="mdi-cog" title="Services" value="services" @click="$router.push('/services')"></v-list-item>
        <v-list-item prepend-icon="mdi-information" title="About" value="about" @click="$router.push('/about')"></v-list-item>
        <v-list-item prepend-icon="mdi-phone" title="Contact" value="contact" @click="$router.push('/contact')"></v-list-item>
      </v-list>
    </v-navigation-drawer>

    <!-- User Menu Dialog -->
    <v-dialog v-model="userDialog" max-width="400">
      <v-card>
        <v-card-title class="text-h5">Login / Register</v-card-title>
        <v-card-text>
          <v-form v-model="loginValid">
            <v-text-field
              v-model="loginEmail"
              label="Email"
              type="email"
              :rules="emailRules"
              required
              variant="outlined"
              class="mb-4"
            ></v-text-field>
            <v-text-field
              v-model="loginPassword"
              label="Password"
              type="password"
              :rules="passwordRules"
              required
              variant="outlined"
            ></v-text-field>
          </v-form>
        </v-card-text>
        <v-card-actions>
          <v-spacer></v-spacer>
          <v-btn color="secondary" @click="userDialog = false">Cancel</v-btn>
          <v-btn color="primary" @click="handleLogin" :disabled="!loginValid">Login</v-btn>
        </v-card-actions>
        <v-divider></v-divider>
        <v-card-actions>
          <v-btn color="success" variant="text" @click="showRegister = true">
            Create New Account
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <!-- Shopping Cart Dialog -->
    <v-dialog v-model="cartDialog" max-width="800">
      <v-card>
        <v-card-title class="text-h5">
          <v-icon class="mr-2">mdi-cart</v-icon>
          Shopping Cart ({{ cartCount }} items)
        </v-card-title>
        <v-card-text>
          <v-list v-if="cartItems.length > 0">
            <v-list-item v-for="item in cartItems" :key="item.id">
              <template v-slot:prepend>
                <v-avatar size="60" rounded>
                  <v-img :src="item.image" :alt="item.title"></v-img>
                </v-avatar>
              </template>
              
              <v-list-item-title>{{ item.title }}</v-list-item-title>
              <v-list-item-subtitle>${{ item.price }} x {{ item.quantity }}</v-list-item-subtitle>
              
              <template v-slot:append>
                <v-btn icon @click="updateQuantity(item.id, item.quantity - 1)" :disabled="item.quantity <= 1">
                  <v-icon>mdi-minus</v-icon>
                </v-btn>
                <span class="mx-2">{{ item.quantity }}</span>
                <v-btn icon @click="updateQuantity(item.id, item.quantity + 1)">
                  <v-icon>mdi-plus</v-icon>
                </v-btn>
                <v-btn icon color="error" @click="removeFromCart(item.id)" class="ml-2">
                  <v-icon>mdi-delete</v-icon>
                </v-btn>
              </template>
            </v-list-item>
          </v-list>
          <v-alert v-else type="info" class="text-center">
            Your cart is empty
          </v-alert>
          
          <v-divider class="my-4"></v-divider>
          
          <div class="text-h6 text-right">Total: ${{ cartTotal }}</div>
        </v-card-text>
        <v-card-actions>
          <v-spacer></v-spacer>
          <v-btn color="secondary" @click="cartDialog = false">Continue Shopping</v-btn>
          <v-btn color="primary" :disabled="cartCount === 0">Checkout</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <!-- Main Content -->
    <v-main>
      <!-- Hero Section with Carousel -->
      <v-carousel cycle height="400" hide-delimiters>
        <v-carousel-item
          v-for="(product, i) in featuredProducts"
          :key="i"
          :src="product.image"
          cover
        >
          <v-sheet height="100%" tile>
            <div class="d-flex fill-height justify-center align-center">
              <div class="text-center carousel-content">
                <v-card class="pa-6 transparent-card" color="rgba(0,0,0,0.6)" dark>
                  <h2 class="text-h3 mb-4">{{ product.title }}</h2>
                  <p class="text-h6 mb-4">${{ product.price }}</p>
                  <v-btn color="primary" large @click="addToCart(product)">
                    <v-icon left>mdi-cart</v-icon>
                    Add to Cart
                  </v-btn>
                </v-card>
              </div>
            </div>
          </v-sheet>
        </v-carousel-item>
      </v-carousel>

      <!-- Featured Products Section -->
      <v-container class="my-8">
        <v-row>
          <v-col cols="12" class="text-center">
            <h2 class="text-h3 mb-2">Featured Products</h2>
            <p class="text-h6 text-medium-emphasis">Discover our amazing collection</p>
          </v-col>
        </v-row>

        <!-- Products Grid -->
        <v-row>
          <v-col
            v-for="product in products"
            :key="product.id"
            cols="12"
            sm="6"
            md="4"
            lg="3"
          >
            <v-card class="product-card" elevation="2" @click="viewProduct(product)">
              <v-img
                :src="product.image"
                :alt="product.title"
                height="200"
                cover
                class="product-image"
              ></v-img>
              
              <v-card-title class="text-h6 product-title">
                {{ product.title }}
              </v-card-title>
              
              <v-card-subtitle class="text-subtitle-1 product-category">
                {{ product.category }}
              </v-card-subtitle>
              
              <v-card-text>
                <p class="text-body-2 product-description">
                  {{ truncateDescription(product.description) }}
                </p>
                <div class="d-flex justify-space-between align-center mt-2">
                  <span class="text-h6 text-primary font-weight-bold">${{ product.price }}</span>
                  <v-rating
                    :value="getProductRating(product)"
                    color="amber"
                    dense
                    half-increments
                    readonly
                    size="small"
                  ></v-rating>
                </div>
              </v-card-text>
              
              <v-card-actions>
                <v-btn
                  color="primary"
                  variant="flat"
                  block
                  @click.stop="addToCart(product)"
                >
                  <v-icon left>mdi-cart</v-icon>
                  Add to Cart
                </v-btn>
              </v-card-actions>
            </v-card>
          </v-col>
        </v-row>

        <!-- Loading State -->
        <v-row v-if="loading">
          <v-col cols="12" class="text-center">
            <v-progress-circular indeterminate size="64" color="primary"></v-progress-circular>
            <p class="text-h6 mt-4">Loading products...</p>
          </v-col>
        </v-row>
      </v-container>
    </v-main>

    <!-- Footer -->
    <v-footer color="primary" dark class="mt-8">
      <v-container>
        <v-row>
          <v-col cols="12" md="4">
            <h3 class="text-h5 mb-4">ShopMall</h3>
            <p>Your one-stop destination for all your shopping needs. Quality products at affordable prices.</p>
          </v-col>
          <v-col cols="12" md="4">
            <h4 class="text-h6 mb-4">Quick Links</h4>
            <v-list color="transparent" dark>
              <v-list-item title="Home" value="home" @click="$router.push('/')"></v-list-item>
              <v-list-item title="Products" value="products" @click="$router.push('/products')"></v-list-item>
              <v-list-item title="About Us" value="about" @click="$router.push('/about')"></v-list-item>
              <v-list-item title="Contact" value="contact" @click="$router.push('/contact')"></v-list-item>
            </v-list>
          </v-col>
          <v-col cols="12" md="4">
            <h4 class="text-h6 mb-4">Contact Info</h4>
            <v-list color="transparent" dark>
              <v-list-item prepend-icon="mdi-email" title="support@shopmall.com"></v-list-item>
              <v-list-item prepend-icon="mdi-phone" title="+1 (555) 123-4567"></v-list-item>
              <v-list-item prepend-icon="mdi-map-marker" title="123 Main St, City, Country"></v-list-item>
            </v-list>
          </v-col>
        </v-row>
        <v-divider class="my-4"></v-divider>
        <v-row>
          <v-col cols="12" class="text-center">
            <p>&copy; 2024 ShopMall. All rights reserved.</p>
          </v-col>
        </v-row>
      </v-container>
    </v-footer>
  </v-app>
</template>

<script>
import axios from 'axios'

export default {
  name: "Home",

  data() {
    return {
      // UI State
      drawer: false,
      userDialog: false,
      cartDialog: false,
      showRegister: false,
      loading: false,
      
      // Search
      search: '',
      
      // User Authentication
      loginValid: false,
      loginEmail: '',
      loginPassword: '',
      emailRules: [
        v => !!v || 'Email is required',
        v => /.+@.+\..+/.test(v) || 'Email must be valid',
      ],
      passwordRules: [
        v => !!v || 'Password is required',
        v => v.length >= 6 || 'Password must be at least 6 characters',
      ],
      
      // Products
      products: [],
      featuredProducts: [],
      
      // Shopping Cart
      cartItems: [],
    }
  },

  computed: {
    cartCount() {
      return this.cartItems.reduce((total, item) => total + item.quantity, 0)
    },
    cartTotal() {
      return this.cartItems.reduce((total, item) => total + (item.price * item.quantity), 0).toFixed(2)
    }
  },

  methods: {
    // Product Methods
    async getAllProducts() {
      this.loading = true
      try {
        const response = await axios.get('https://fakestoreapi.com/products')
        this.products = response.data
        this.featuredProducts = response.data.slice(0, 5) // First 5 products for carousel
      } catch (error) {
        console.error("Error fetching products:", error)
      } finally {
        this.loading = false
      }
    },

    getProductRating(product) {
      // Safe way to access rating without optional chaining
      return product.rating && product.rating.rate ? product.rating.rate : 0
    },

    truncateDescription(description) {
      if (!description) return ''
      return description.length > 100 ? description.substring(0, 100) + '...' : description
    },

    viewProduct(product) {
      console.log("Viewing product:", product)
      // You can navigate to product detail page or show a dialog
    },

    // Cart Methods
    addToCart(product) {
      const existingItem = this.cartItems.find(item => item.id === product.id)
      if (existingItem) {
        existingItem.quantity += 1
      } else {
        this.cartItems.push({
          ...product,
          quantity: 1
        })
      }
      this.cartDialog = true
    },

    removeFromCart(productId) {
      this.cartItems = this.cartItems.filter(item => item.id !== productId)
    },

    updateQuantity(productId, newQuantity) {
      const item = this.cartItems.find(item => item.id === productId)
      if (item) {
        if (newQuantity <= 0) {
          this.removeFromCart(productId)
        } else {
          item.quantity = newQuantity
        }
      }
    },

    // UI Methods
    toggleUserMenu() {
      this.userDialog = !this.userDialog
    },

    toggleCart() {
      this.cartDialog = !this.cartDialog
    },

    handleLogin() {
      // Implement login logic here
      console.log("Login attempt with:", this.loginEmail)
      this.userDialog = false
      // Reset form
      this.loginEmail = ''
      this.loginPassword = ''
    }
  },

  mounted() {
    this.getAllProducts()
  }
}
</script>

<style scoped>
.product-card {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  cursor: pointer;
  height: 100%;
}

.product-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.15) !important;
}

.product-title {
  line-height: 1.3;
  height: 60px;
  overflow: hidden;
  display: block;
}

.product-description {
  height: 60px;
  overflow: hidden;
  display: block;
}

.carousel-content {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 80%;
}

.transparent-card {
  background: rgba(0, 0, 0, 0.6) !important;
  backdrop-filter: blur(10px);
}

.product-image {
  object-fit: cover;
}

/* Text truncation without vendor prefixes */
.product-title {
  display: block;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.product-description {
  display: block;
  overflow: hidden;
  position: relative;
  line-height: 1.4em;
  max-height: 4.2em;
  text-align: justify;
  margin-right: -1em;
  padding-right: 1em;
}

.product-description:before {
  content: '...';
  position: absolute;
  right: 0;
  bottom: 0;
}

.product-description:after {
  content: '';
  position: absolute;
  right: 0;
  width: 1em;
  height: 1em;
  margin-top: 0.2em;
  background: white;
}

@media (max-width: 768px) {
  .carousel-content .text-h3 {
    font-size: 1.5rem !important;
  }
  
  .carousel-content .text-h6 {
    font-size: 1rem !important;
  }
  
  .product-title,
  .product-description {
    height: auto;
    max-height: none;
  }
}
</style>