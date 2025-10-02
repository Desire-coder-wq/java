<template>
  <v-app>
    <!-- Same Navigation Bar -->
    
    <v-main>
      <v-container class="my-8">
        <v-row>
          <v-col cols="12" class="text-center">
            <h1 class="text-h3 mb-2">Contact Us</h1>
            <p class="text-h6 text-medium-emphasis">We'd love to hear from you</p>
          </v-col>
        </v-row>

        <v-row>
          <v-col cols="12" md="8">
            <v-card elevation="2">
              <v-card-title class="text-h4">Send us a Message</v-card-title>
              <v-card-text>
                <v-form>
                  <v-row>
                    <v-col cols="12" md="6">
                      <v-text-field label="Full Name" variant="outlined" required></v-text-field>
                    </v-col>
                    <v-col cols="12" md="6">
                      <v-text-field label="Email" type="email" variant="outlined" required></v-text-field>
                    </v-col>
                    <v-col cols="12">
                      <v-text-field label="Subject" variant="outlined" required></v-text-field>
                    </v-col>
                    <v-col cols="12">
                      <v-textarea label="Message" variant="outlined" rows="4" required></v-textarea>
                    </v-col>
                    <v-col cols="12">
                      <v-btn color="primary" size="large" block>Send Message</v-btn>
                    </v-col>
                  </v-row>
                </v-form>
              </v-card-text>
            </v-card>
          </v-col>
          <v-col cols="12" md="4">
            <v-card elevation="2">
              <v-card-title class="text-h4">Contact Info</v-card-title>
              <v-card-text>
                <v-list>
                  <v-list-item>
                    <template v-slot:prepend>
                      <v-icon color="primary">mdi-email</v-icon>
                    </template>
                    <v-list-item-title>Email</v-list-item-title>
                    <v-list-item-subtitle>support@shopmall.com</v-list-item-subtitle>
                  </v-list-item>
                  <v-list-item>
                    <template v-slot:prepend>
                      <v-icon color="primary">mdi-phone</v-icon>
                    </template>
                    <v-list-item-title>Phone</v-list-item-title>
                    <v-list-item-subtitle>+1 (555) 123-4567</v-list-item-subtitle>
                  </v-list-item>
                  <v-list-item>
                    <template v-slot:prepend>
                      <v-icon color="primary">mdi-map-marker</v-icon>
                    </template>
                    <v-list-item-title>Address</v-list-item-title>
                    <v-list-item-subtitle>546,AmazonBuilding.city Mbarara, Country</v-list-item-subtitle>
                  </v-list-item>
                </v-list>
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
  name: "ContactView"
}
</script>