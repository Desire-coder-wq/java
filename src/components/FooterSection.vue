<template>
  <footer class="footer">
    <p>&copy; 2025 My Webshop. All rights reserved.</p>
    <p>
      <a href="#">Privacy Policy</a> | 
      <a href="#">Terms of Service</a>
    </p>
  </footer>
</template>

<script>
export default {
  name: 'FooterSection'
}
</script>

<style scoped>
.footer {
  padding: 15px;
  background-color: #030000;
  color: white;
  text-align: center;
  font-size: 14px;
}

.footer a {
  color: #4CAF50;
  text-decoration: none;
}

.footer a:hover {
  text-decoration: underline;
}
</style>
