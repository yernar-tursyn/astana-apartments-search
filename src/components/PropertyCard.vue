<template>
  <v-card class="ma-2" elevation="2" hover>
    <v-img
      :src="property.image"
      height="200"
      cover
      :alt="`Квартира по адресу ${property.address}`"
    ></v-img>
    <v-card-title>{{ property.address }}</v-card-title>
    <v-card-text>
      <p>Площадь: {{ property.area }} м²</p>
      <p>Комнат: {{ property.rooms }}</p>
    </v-card-text>
  </v-card>
</template>

<script setup>
defineProps({
  property: {
    type: Object,
    required: true,
  },
});
</script>
