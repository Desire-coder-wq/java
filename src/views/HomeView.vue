<template>
  <div class="product-container">
    <h1>Product Management Dashboard</h1>
    
    <div class="product-display">
      <p class="product-list">
        These are our products: 
        {{ products[0] }}, {{ products[1] }}, {{ products[2] }}, {{ products[3] }}
      </p>

      <button class="btn btn-primary" @click="displayProducts">
        Display Products
      </button>
    </div>

    <div class="single-product" v-if="singleProduct.id">
      <h2>{{ singleProduct.id }} {{ singleProduct.title }}</h2>
      <p>{{ singleProduct.description || singleProduct.body }}</p>
      <p class="price" v-if="singleProduct.price">${{ singleProduct.price }}</p>
    </div>

    <div class="action-buttons">
      <button class="btn btn-primary" @click="getAllProducts">Get All Products</button>
      <button class="btn btn-secondary" @click="getSingleProduct(1)">Get Single Product</button>
      <button class="btn btn-success" @click="showAddForm = !showAddForm">Add New Product</button>
      <button class="btn btn-warning" @click="showUpdateForm = !showUpdateForm">Update Product</button>
      <button class="btn btn-danger" @click="deleteProduct(1)">Delete Product (id=1)</button>
    </div>

    <!-- Add Product Form -->
    <div class="form-container" v-if="showAddForm">
      <h3>Add New Product</h3>
      <form @submit.prevent="addProduct">
        <div class="form-group">
          <label for="title">Title:</label>
          <input type="text" id="title" v-model="newProduct.title" required>
        </div>
        <div class="form-group">
          <label for="price">Price:</label>
          <input type="number" id="price" step="0.01" v-model="newProduct.price" required>
        </div>
        <div class="form-group">
          <label for="description">Description:</label>
          <textarea id="description" v-model="newProduct.description" required></textarea>
        </div>
        <div class="form-group">
          <label for="image">Image URL:</label>
          <input type="text" id="image" v-model="newProduct.image">
        </div>
        <div class="form-group">
          <label for="category">Category:</label>
          <input type="text" id="category" v-model="newProduct.category" required>
        </div>
        <div class="form-actions">
          <button type="submit" class="btn btn-success">Add Product</button>
          <button type="button" class="btn btn-secondary" @click="showAddForm = false">Cancel</button>
        </div>
      </form>
    </div>

    <!-- Update Product Form -->
    <div class="form-container" v-if="showUpdateForm">
      <h3>Update Product</h3>
      <form @submit.prevent="updateProduct">
        <div class="form-group">
          <label for="updateId">Product ID:</label>
          <input type="number" id="updateId" v-model="updateProductData.id" required>
        </div>
        <div class="form-group">
          <label for="updateTitle">Title:</label>
          <input type="text" id="updateTitle" v-model="updateProductData.title" required>
        </div>
        <div class="form-group">
          <label for="updatePrice">Price:</label>
          <input type="number" id="updatePrice" step="0.01" v-model="updateProductData.price" required>
        </div>
        <div class="form-group">
          <label for="updateDescription">Description:</label>
          <textarea id="updateDescription" v-model="updateProductData.description" required></textarea>
        </div>
        <div class="form-group">
          <label for="updateImage">Image URL:</label>
          <input type="text" id="updateImage" v-model="updateProductData.image">
        </div>
        <div class="form-group">
          <label for="updateCategory">Category:</label>
          <input type="text" id="updateCategory" v-model="updateProductData.category" required>
        </div>
        <div class="form-actions">
          <button type="submit" class="btn btn-warning">Update Product</button>
          <button type="button" class="btn btn-secondary" @click="showUpdateForm = false">Cancel</button>
        </div>
      </form>
    </div>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: "Home",

  data() {
    return {
      products: ["sofa", "dining Table", "Beds", "chair"],
      allProducts: [],
      singleProduct: {},
      showAddForm: false,
      showUpdateForm: false,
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

  methods: {
    displayProducts() {
      console.log(this.products)
    },

    // Get all products
    getAllProducts() {
      axios.get('https://fakestoreapi.com/products')
        .then(response => {
          this.allProducts = response.data
          console.log("All Products:", this.allProducts)
        })
        .catch(err => console.error("Error fetching all products:", err))
    },

    // Get a single product
    getSingleProduct(id) {
      axios.get(`https://fakestoreapi.com/products/${id}`)
        .then(response => {
          this.singleProduct = response.data
          console.log("Single Product:", this.singleProduct)
        })
        .catch(err => console.error("Error fetching product:", err))
    },

    // Add a new product
    addProduct() {
      axios.post('https://fakestoreapi.com/products', this.newProduct)
        .then(response => {
          console.log("Product Added:", response.data)
          this.showAddForm = false
          this.newProduct = {
            title: '',
            price: 0,
            description: '',
            image: '',
            category: ''
          }
        })
        .catch(err => console.error("Error adding product:", err))
    },

    // Update a product
    updateProduct() {
      axios.put(`https://fakestoreapi.com/products/${this.updateProductData.id}`, this.updateProductData)
        .then(response => {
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
        })
        .catch(err => console.error("Error updating product:", err))
    },

    // Delete a product
    deleteProduct(id) {
      axios.delete(`https://fakestoreapi.com/products/${id}`)
        .then(response => {
          console.log("Product Deleted:", response.data)
        })
        .catch(err => console.error("Error deleting product:", err))
    }
  },

  mounted() {
    // Load one product on page mount
    this.getSingleProduct(1)
  }
}
</script>

<style scoped>
.product-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

h1 {
  color: #2c3e50;
  text-align: center;
  margin-bottom: 30px;
}

.product-display {
  background-color: #f8f9fa;
  padding: 15px;
  border-radius: 8px;
  margin-bottom: 20px;
}

.product-list {
  font-size: 18px;
  margin-bottom: 15px;
}

.single-product {
  background-color: #e8f4fd;
  padding: 15px;
  border-radius: 8px;
  margin-bottom: 20px;
  border-left: 4px solid #3498db;
}

.single-product h2 {
  color: #2c3e50;
  margin-top: 0;
}

.price {
  font-weight: bold;
  color: #27ae60;
  font-size: 18px;
}

.action-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 20px;
}

.btn {
  padding: 10px 15px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.3s ease;
  text-transform: uppercase;
  font-size: 14px;
}

.btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.btn-primary {
  background-color: #3498db;
  color: white;
}

.btn-primary:hover {
  background-color: #2980b9;
}

.btn-secondary {
  background-color: #95a5a6;
  color: white;
}

.btn-secondary:hover {
  background-color: #7f8c8d;
}

.btn-success {
  background-color: #27ae60;
  color: white;
}

.btn-success:hover {
  background-color: #219653;
}

.btn-warning {
  background-color: #f39c12;
  color: white;
}

.btn-warning:hover {
  background-color: #d68910;
}

.btn-danger {
  background-color: #e74c3c;
  color: white;
}

.btn-danger:hover {
  background-color: #c0392b;
}

.form-container {
  background-color: #f8f9fa;
  padding: 20px;
  border-radius: 8px;
  margin-bottom: 20px;
  border: 1px solid #dee2e6;
}

.form-container h3 {
  margin-top: 0;
  color: #2c3e50;
}

.form-group {
  margin-bottom: 15px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: 600;
  color: #2c3e50;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #ced4da;
  border-radius: 4px;
  font-size: 16px;
  box-sizing: border-box;
}

.form-group textarea {
  min-height: 100px;
  resize: vertical;
}

.form-actions {
  display: flex;
  gap: 10px;
}

@media (max-width: 768px) {
  .action-buttons {
    flex-direction: column;
  }
  
  .btn {
    width: 100%;
  }
  
  .form-actions {
    flex-direction: column;
  }
}
</style>