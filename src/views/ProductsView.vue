<template>
  <v-app>
    <!-- Same Navigation Bar -->
    <v-app-bar color="primary" dark elevation="4">
      <v-app-bar-nav-icon @click="drawer = !drawer"></v-app-bar-nav-icon>
      
      <v-toolbar-title class="text-h5 font-weight-bold">
        <v-icon large class="mr-2">mdi-cart</v-icon>
        My WebShop
      </v-toolbar-title>

      <v-spacer></v-spacer>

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

    <!-- Same Navigation Drawer -->
    <v-navigation-drawer v-model="drawer" temporary>
      <v-list nav dense>
        <v-list-item prepend-icon="mdi-home" title="Home" value="home" @click="$router.push('/')"></v-list-item>
        <v-list-item prepend-icon="mdi-store" title="Products" value="products" @click="$router.push('/products')" class="active-link"></v-list-item>
        <v-list-item prepend-icon="mdi-cog" title="Services" value="services" @click="$router.push('/services')"></v-list-item>
        <v-list-item prepend-icon="mdi-information" title="About" value="about" @click="$router.push('/about')"></v-list-item>
        <v-list-item prepend-icon="mdi-phone" title="Contact" value="contact" @click="$router.push('/contact')"></v-list-item>
      </v-list>
    </v-navigation-drawer>

    <!-- Same User Menu Dialog -->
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
      </v-card>
    </v-dialog>

    <!-- Same Shopping Cart Dialog -->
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

    <v-main>
      <v-container class="my-8">
        <!-- Page Header -->
        <v-row>
          <v-col cols="12" class="text-center">
            <h1 class="text-h3 mb-2">All Products</h1>
            <p class="text-h6 text-medium-emphasis">Browse our complete collection</p>
          </v-col>
        </v-row>

        <!-- Product Management Section -->
        <v-card class="mb-8" elevation="2">
          <v-card-title class="text-h5">
            <v-icon class="mr-2">mdi-cog</v-icon>
            Product Management
          </v-card-title>
          <v-card-text>
            <v-row class="mb-4">
              <v-col cols="12" sm="6" md="3">
                <v-btn color="primary" block @click="getAllProducts" :loading="loading">
                  <v-icon left>mdi-refresh</v-icon>
                  Get All Products
                </v-btn>
              </v-col>
              <v-col cols="12" sm="6" md="3">
                <v-btn color="secondary" block @click="showSingleProductDialog = true">
                  <v-icon left>mdi-magnify</v-icon>
                  Get Single Product
                </v-btn>
              </v-col>
              <v-col cols="12" sm="6" md="3">
                <v-btn color="success" block @click="showAddForm = !showAddForm">
                  <v-icon left>mdi-plus</v-icon>
                  Add New Product
                </v-btn>
              </v-col>
              <v-col cols="12" sm="6" md="3">
                <v-btn color="warning" block @click="showUpdateForm = !showUpdateForm">
                  <v-icon left>mdi-pencil</v-icon>
                  Update Product
                </v-btn>
              </v-col>
            </v-row>

            <!-- Single Product Dialog -->
            <v-dialog v-model="showSingleProductDialog" max-width="600">
              <v-card>
                <v-card-title>Get Single Product</v-card-title>
                <v-card-text>
                  <v-text-field
                    v-model="singleProductId"
                    label="Product ID"
                    type="number"
                    variant="outlined"
                  ></v-text-field>
                </v-card-text>
                <v-card-actions>
                  <v-spacer></v-spacer>
                  <v-btn color="secondary" @click="showSingleProductDialog = false">Cancel</v-btn>
                  <v-btn color="primary" @click="getSingleProduct(singleProductId)">Get Product</v-btn>
                </v-card-actions>
              </v-card>
            </v-dialog>

            <!-- Add Product Form -->
            <v-expand-transition>
              <v-card v-if="showAddForm" class="mt-4" variant="outlined">
                <v-card-title class="text-h6">
                  <v-icon class="mr-2">mdi-plus</v-icon>
                  Add New Product
                </v-card-title>
                <v-card-text>
                  <v-form @submit.prevent="addProduct">
                    <v-row>
                      <v-col cols="12" md="6">
                        <v-text-field
                          v-model="newProduct.title"
                          label="Title"
                          required
                          variant="outlined"
                        ></v-text-field>
                      </v-col>
                      <v-col cols="12" md="6">
                        <v-text-field
                          v-model="newProduct.price"
                          label="Price"
                          type="number"
                          step="0.01"
                          required
                          variant="outlined"
                          prefix="$"
                        ></v-text-field>
                      </v-col>
                      <v-col cols="12">
                        <v-textarea
                          v-model="newProduct.description"
                          label="Description"
                          required
                          variant="outlined"
                          rows="3"
                        ></v-textarea>
                      </v-col>
                      <v-col cols="12" md="6">
                        <v-text-field
                          v-model="newProduct.image"
                          label="Image URL"
                          variant="outlined"
                        ></v-text-field>
                      </v-col>
                      <v-col cols="12" md="6">
                        <v-text-field
                          v-model="newProduct.category"
                          label="Category"
                          required
                          variant="outlined"
                        ></v-text-field>
                      </v-col>
                    </v-row>
                    <div class="d-flex gap-2">
                      <v-btn type="submit" color="success">
                        Add Product
                      </v-btn>
                      <v-btn color="secondary" @click="showAddForm = false">
                        Cancel
                      </v-btn>
                    </div>
                  </v-form>
                </v-card-text>
              </v-card>
            </v-expand-transition>

            <!-- Update Product Form -->
            <v-expand-transition>
              <v-card v-if="showUpdateForm" class="mt-4" variant="outlined">
                <v-card-title class="text-h6">
                  <v-icon class="mr-2">mdi-pencil</v-icon>
                  Update Product
                </v-card-title>
                <v-card-text>
                  <v-form @submit.prevent="updateProduct">
                    <v-row>
                      <v-col cols="12" md="6">
                        <v-text-field
                          v-model="updateProductData.id"
                          label="Product ID"
                          type="number"
                          required
                          variant="outlined"
                        ></v-text-field>
                      </v-col>
                      <v-col cols="12" md="6">
                        <v-text-field
                          v-model="updateProductData.title"
                          label="Title"
                          required
                          variant="outlined"
                        ></v-text-field>
                      </v-col>
                      <v-col cols="12" md="6">
                        <v-text-field
                          v-model="updateProductData.price"
                          label="Price"
                          type="number"
                          step="0.01"
                          required
                          variant="outlined"
                          prefix="$"
                        ></v-text-field>
                      </v-col>
                      <v-col cols="12" md="6">
                        <v-text-field
                          v-model="updateProductData.category"
                          label="Category"
                          required
                          variant="outlined"
                        v-text-field/>
                      </v-col>
                      <v-col cols="12">
                        <v-textarea
                          v-model="updateProductData.description"
                          label="Description"
                          required
                          variant="outlined"
                          rows="3"
                        ></v-textarea>
                      </v-col>
                      <v-col cols="12">
                        <v-text-field
                          v-model="updateProductData.image"
                          label="Image URL"
                          variant="outlined"
                        ></v-text-field>
                      </v-col>
                    </v-row>
                    <div class="d-flex gap-2">
                      <v-btn type="submit" color="warning">
                        Update Product
                      </v-btn>
                      <v-btn color="secondary" @click="showUpdateForm = false">
                        Cancel
                      </v-btn>
                    </div>
                  </v-form>
                </v-card-text>
              </v-card>
            </v-expand-transition>
          </v-card-text>
        </v-card>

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
            <v-card class="product-card" elevation="2">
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
                  @click="addToCart(product)"
                  class="flex-grow-1"
                >
                  <v-icon left>mdi-cart</v-icon>
                  Add to Cart
                </v-btn>
                <v-btn
                  icon
                  color="error"
                  @click="deleteProduct(product.id)"
                >
                  <v-icon>mdi-delete</v-icon>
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

    <!-- Same Footer -->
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
      </v-container>
    </v-footer>
  </v-app>
</template>

<script>
import axios from 'axios'

export default {
  name: "ProductsView",

  data() {
    return {
      // UI State
      drawer: false,
      userDialog: false,
      cartDialog: false,
      showSingleProductDialog: false,
      showAddForm: false,
      showUpdateForm: false,
      loading: false,
      
      // Search
      search: '',
      singleProductId: 1,
      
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
      
      // Shopping Cart
      cartItems: [],
      
      // Product Forms
      newProduct: {
        title: '',
        price: 0,
        description: '',
        image: '',
        category: ''
      },
      updateProductData: {
        id: '',
        title: '',
        price: 0,
        description: '',
        image: '',
        category: ''
      }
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
      } catch (error) {
        console.error("Error fetching products:", error)
      } finally {
        this.loading = false
      }
    },

    async getSingleProduct(id) {
      try {
        const response = await axios.get(`https://fakestoreapi.com/products/${id}`)
        alert(`Product: ${response.data.title}\nPrice: $${response.data.price}`)
        this.showSingleProductDialog = false
      } catch (error) {
        console.error("Error fetching product:", error)
        alert("Error fetching product")
      }
    },

    async addProduct() {
      try {
        const response = await axios.post('https://fakestoreapi.com/products', this.newProduct)
        console.log("Product Added:", response.data)
        this.showAddForm = false
        this.newProduct = {
          title: '',
          price: 0,
          description: '',
          image: '',
          category: ''
        }
        alert("Product added successfully!")
        this.getAllProducts() // Refresh the list
      } catch (error) {
        console.error("Error adding product:", error)
        alert("Error adding product")
      }
    },

    async updateProduct() {
      try {
        const response = await axios.put(`https://fakestoreapi.com/products/${this.updateProductData.id}`, this.updateProductData)
        console.log("Product Updated:", response.data)
        this.showUpdateForm = false
        this.updateProductData = {
          id: '',
          title: '',
          price: 0,
          description: '',
          image: '',
          category: ''
        }
        alert("Product updated successfully!")
        this.getAllProducts() // Refresh the list
      } catch (error) {
        console.error("Error updating product:", error)
        alert("Error updating product")
      }
    },

    async deleteProduct(id) {
      if (confirm("Are you sure you want to delete this product?")) {
        try {
          const response = await axios.delete(`https://fakestoreapi.com/products/${id}`)
          console.log("Product Deleted:", response.data)
          alert("Product deleted successfully!")
          this.getAllProducts() // Refresh the list
        } catch (error) {
          console.error("Error deleting product:", error)
          alert("Error deleting product")
        }
      }
    },

    getProductRating(product) {
      return product.rating && product.rating.rate ? product.rating.rate : 0
    },

    truncateDescription(description) {
      if (!description) return ''
      return description.length > 100 ? description.substring(0, 100) + '...' : description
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
      console.log("Login attempt with:", this.loginEmail)
      this.userDialog = false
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

.product-image {
  object-fit: cover;
}

/* Text truncation */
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

.active-link {
  background-color: rgba(255, 255, 255, 0.1);
}

@media (max-width: 768px) {
  .product-title,
  .product-description {
    height: auto;
    max-height: none;
  }
}

.gap-2 {
  gap: 8px;
}
</style>