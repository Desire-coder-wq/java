<template>
  <v-app>
    <!-- Same Navigation Bar -->
    
    <v-main>
      <v-container class="my-8">
        <v-row>
          <v-col cols="12" class="text-center">
            <h1 class="text-h3 mb-2">About Webshop</h1>
            <p class="text-h6 text-medium-emphasis">Your trusted shopping partner</p>
          </v-col>                                                                                                        
        </v-row>

        <v-row class="mb-8">
          <v-col cols="12" md="6">
            <v-card elevation="2">
              <v-card-title class="text-h4">Our Story</v-card-title>
              <v-card-text>
                <p class="text-body-1 mb-4">
                  WebShop was founded in 2020 with a simple mission: to make online shopping 
                  accessible, affordable, and enjoyable for everyone.
                </p>
                <p class="text-body-1">
                  We believe that everyone deserves access to quality products at fair prices, 
                  delivered with exceptional customer service.
                </p>
              </v-card-text>
            </v-card>
          </v-col>
          <v-col cols="12" md="6">
            <v-card elevation="2">
              <v-card-title class="text-h4">Our Values</v-card-title>
              <v-card-text>
                <v-list>
                  <v-list-item v-for="value in values" :key="value.title">
                    <template v-slot:prepend>
                      <v-icon color="primary">{{ value.icon }}</v-icon>
                    </template>
                    <v-list-item-title>{{ value.title }}</v-list-item-title>
                    <v-list-item-subtitle>{{ value.description }}</v-list-item-subtitle>
                  </v-list-item>
                </v-list>
              </v-card-text>
            </v-card>
          </v-col>
        </v-row>

        <v-row>
          <v-col cols="12" class="text-center">
            <h2 class="text-h3 mb-4">Why Choose Us?</h2>
          </v-col>
          <v-col cols="12" md="3" v-for="stat in stats" :key="stat.title">
            <v-card class="text-center" elevation="2">
              <v-card-text>
                <div class="text-h2 text-primary font-weight-bold">{{ stat.value }}</div>
                <div class="text-h6">{{ stat.title }}</div>
              </v-card-text>
            </v-card>
          </v-col>
        </v-row>
      </v-container>
    </v-main>

    <!-- Same Footer -->
  </v-app>
</template>

<script>
export default {
  name: "About",
  data() {
    return {
      values: [
        {
          title: "Quality",
          icon: "mdi-star",
          description: "Only the best products"
        },
        {
          title: "Trust",
          icon: "mdi-shield-check",
          description: "Secure and reliable service"
        },
        {
          title: "Innovation",
          icon: "mdi-lightbulb",
          description: "Always improving"
        }
      ],
      stats: [
        { title: "Happy Customers", value: "10K+" },
        { title: "Products", value: "500+" },
        { title: "Delivery Cities", value: "50+" },
        { title: "Support Team", value: "24/7" }
      ]
    }
  }
}
</script>