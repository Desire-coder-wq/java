<template>
  <v-app>
    <!-- Same Navigation Bar -->
    <!-- Copy the exact same navigation bar from Products.vue -->
    
    <v-main>
      <v-container class="my-8">
        <v-row>
          <v-col cols="12" class="text-center">
            <h1 class="text-h3 mb-2">Our Services</h1>
            <p class="text-h6 text-medium-emphasis">Discover what we offer beyond products</p>
          </v-col>
        </v-row>

        <v-row>
          <v-col cols="12" md="4" v-for="service in services" :key="service.id">
            <v-card class="service-card" elevation="2">
              <v-card-title class="text-h5">
                <v-icon large class="mr-2">{{ service.icon }}</v-icon>
                {{ service.title }}
              </v-card-title>
              <v-card-text>
                <p class="text-body-1">{{ service.description }}</p>
                <v-list>
                  <v-list-item v-for="feature in service.features" :key="feature">
                    <v-list-item-title>
                      <v-icon small color="success" class="mr-2">mdi-check</v-icon>
                      {{ feature }}
                    </v-list-item-title>
                  </v-list-item>
                </v-list>
              </v-card-text>
              <v-card-actions>
                <v-btn color="primary" variant="flat" block>
                  Learn More
                </v-btn>
              </v-card-actions>
            </v-card>
          </v-col>
        </v-row>
      </v-container>
    </v-main>

    <!-- Same Footer -->
    <!-- Copy the exact same footer from Products.vue -->
  </v-app>
</template>

<script>
export default {
  name: "ServicesView",
  data() {
    return {
      services: [
        {
          id: 1,
          title: "Fast Delivery",
          icon: "mdi-truck-fast",
          description: "Get your products delivered quickly and safely",
          features: ["Same-day delivery", "Free shipping over $50", "Real-time tracking"]
        },
        {
          id: 2,
          title: "Customer Support",
          icon: "mdi-headset",
          description: "24/7 customer support for all your needs",
          features: ["24/7 availability", "Multiple channels", "Expert assistance"]
        },
        {
          id: 3,
          title: "Easy Returns",
          icon: "mdi-undo-variant",
          description: "Hassle-free returns within 30 days",
          features: ["30-day return policy", "Free returns", "Instant refunds"]
        }
      ]
    }
  }
}
</script>

<style scoped>
.service-card {
  transition: transform 0.3s ease;
  height: 100%;
}

.service-card:hover {
  transform: translateY(-5px);
}
</style>