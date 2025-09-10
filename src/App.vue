<template>
  <v-app>
    <v-main>
      <v-container fluid>
        <img src="https://images.unsplash.com/photo-1560518883-ce09059eeffa?w=800&h=400&fit=crop" alt="Астана" class="mb-4" style="width: 100%; height: 300px; object-fit: cover; border-radius: 8px;">
        <h1 class="text-h4 mb-4">Поиск квартир в Астане</h1>
        <SearchFilters v-model:filters="filters" @apply="applyFilters" />
        <v-progress-circular
          v-if="loading"
          indeterminate
          color="primary"
          class="my-4"
        ></v-progress-circular>
        <PropertyList v-else :properties="filteredApartments" />
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref } from "vue";
import SearchFilters from "./components/SearchFilters.vue";
import PropertyList from "./components/PropertyList.vue";
import apartmentsData from "./assets/apartments.json";

const filters = ref({
  areaMin: null,
  areaMax: null,
  roomsMin: null,
  roomsMax: null,
  address: "",
});

const filteredApartments = ref(apartmentsData);
const loading = ref(false);

const applyFilters = () => {
  loading.value = true;
  
  setTimeout(() => {
    filteredApartments.value = apartmentsData.filter((apartment) => {
      const { areaMin, areaMax, roomsMin, roomsMax, address } = filters.value;
      
      const areaMatch = 
        (!areaMin || apartment.area >= areaMin) &&
        (!areaMax || apartment.area <= areaMax);
        
      const roomsMatch = 
        (!roomsMin || apartment.rooms >= roomsMin) &&
        (!roomsMax || apartment.rooms <= roomsMax);
        
      const addressMatch = !address || 
        apartment.address.toLowerCase().includes(address.toLowerCase());
        
      return areaMatch && roomsMatch && addressMatch;
    });
    
    loading.value = false;
  }, 500);
};
</script>
