<template>
  <div class="app-container">
    <HeaderSection />
    <BodySection />
    <FooterSection />
   <TestVuetify />
  </div>
</template>

<script>
import HeaderSection from '@/components/HeaderSection.vue'
import BodySection from './components/BodySection.vue'
import FooterSection from './components/FooterSection.vue'

export default {
  name: 'App',
  components: { HeaderSection, BodySection, FooterSection, }
}
</script>

<style>
html, body {
  height: 100%;
  margin: 0;
}

.app-container {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  font-family: Georgia, 'Times New Roman', Times, serif;
}
</style>
