<template>
  <div>
    <nav class="navbar navbar-expand-lg navbar-light bg-light">
      <div class="container-fluid">
        <a class="navbar-brand" href="#">Navbar</a>
        <button 
          class="navbar-toggler" 
          type="button" 
          data-bs-toggle="collapse" 
          data-bs-target="#navbarSupportedContent" 
          aria-controls="navbarSupportedContent" 
          aria-expanded="false" 
          aria-label="Toggle navigation"
        >
          <span class="navbar-toggler-icon"></span>
        </button>
        
        <div class="collapse navbar-collapse" id="navbarSupportedContent">
          <ul class="navbar-nav me-auto mb-2 mb-lg-0">
            <li class="nav-item">
              <RouterLink to="/" class="nav-link" aria-current="page">Home</RouterLink>
            </li>
            <li class="nav-item">
              <RouterLink to="/products" class="nav-link">Products</RouterLink>
            </li>
            <li class="nav-item">
              <RouterLink to="/services" class="nav-link">Services</RouterLink>
            </li>
            <li class="nav-item">
              <RouterLink to="/about-us" class="nav-link">About Us</RouterLink>
            </li>
            <li class="nav-item">
              <RouterLink to="/contact" class="nav-link">Contacts</RouterLink>
            </li>
          </ul>

          <form class="d-flex">
            <input class="form-control me-2" type="search" placeholder="Search" aria-label="Search">
            <button class="btn btn-outline-success" type="submit">Search</button>
          </form>
        </div>
      </div>
    </nav>

    <header class="header">
      <h1>Welcome to Webshop</h1>
    </header>
  </div>
</template>

<script>
import { RouterLink } from 'vue-router';

export default {
  name: 'HeaderSection',
  components: { RouterLink }
}
</script>

<style scoped>
.header {
  padding: 20px;
  background-color: #4CAF50;
  color: white;
  text-align: center;
  font-size: x-large;
  font-weight: bold;
}

/* Navbar custom CSS */
.navbar {
  background-color: #ffffff !important;
  border-bottom: 2px solid #ddd;
  padding: 10px 20px;
}

.navbar-brand {
  font-size: 1.5rem;
  font-weight: bold;
  color: #4CAF50 !important;
}

.navbar-nav .nav-link {
  color: #333 !important;
  margin-right: 15px;
  transition: color 0.3s ease;
}

.navbar-nav .nav-link:hover {
  color: #4CAF50 !important;
}

.navbar-nav .nav-link.active {
  color: #4CAF50 !important;
  font-weight: bold;
}

.navbar-toggler {
  border: none;
}

.navbar-toggler-icon {
  background-image: url("data:image/svg+xml;charset=utf8,%3Csvg viewBox='0 0 30 30' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath stroke='rgba%280,0,0,0.7%29' stroke-width='2' stroke-linecap='round' stroke-miterlimit='10' d='M4 7h22M4 15h22M4 23h22'/%3E%3C/svg%3E") !important;
}

.form-control {
  border-radius: 20px;
}

.btn-outline-success {
  border-radius: 20px;
  border-color: #4CAF50;
  color: #4CAF50;
}

.btn-outline-success:hover {
  background-color: #4CAF50;
  color: #fff;
}
</style>
