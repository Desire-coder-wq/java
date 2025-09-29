<template>
  <main class="body-section">
    <section class="intro">
      <h2>Featured Products</h2>
      <p>Browse our latest collection of amazing items.</p>
    </section>

    <section class="products">
      <div class="product-card">
        <h3>Product 1</h3>
        <p>High quality item</p>
        <button>Add to Cart</button>
      </div>
      <div class="product-card">
        <h3>Product 2</h3>
        <p>Durable and stylish</p>
        <button>Add to Cart</button>
      </div>
      <div class="product-card">
        <h3>Product 3</h3>
        <p>Best seller</p>
        <button>Add to Cart</button>
      </div>
    </section>
  </main>
</template>

<script>
export default {
  name: 'BodySection'
}
</script>

<style scoped>
.body-section {
  flex: 1;
  padding: 20px;
  background: #f9f9f9;
}

.intro {
  text-align: center;
  margin-bottom: 30px;
}

.products {
  display: flex;
  justify-content: space-around;
  flex-wrap: wrap;
  gap: 20px;
}

.product-card {
  background: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0px 2px 6px rgba(0,0,0,0.1);
  width: 250px;
  text-align: center;
}

.product-card h3 {
  margin-bottom: 10px;
}

.product-card button {
  padding: 10px 15px;
  background: #4CAF50;
  border: none;
  border-radius: 5px;
  color: white;
  cursor: pointer;
  font-weight: bold;
}

.product-card button:hover {
  background: #45a049;
}
</style>
