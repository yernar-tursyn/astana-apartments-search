<template>
  <v-row>
    <v-col
      v-for="property in properties"
      :key="property.id"
      cols="12"
      sm="6"
      md="4"
    >
      <PropertyCard :property="property" />
    </v-col>
    <v-col v-if="!properties.length" cols="12">
      <v-alert type="info">Квартиры не найдены</v-alert>
    </v-col>
  </v-row>
</template>

<script setup>
import PropertyCard from "./PropertyCard.vue";

defineProps({
  properties: {
    type: Array,
    required: true,
  },
});
</script>
