<template>
  <v-card class="mb-6">
    <v-card-title>Фильтры</v-card-title>
    <v-card-text>
      <v-row>
        <v-col cols="12" sm="6" md="3">
          <v-text-field
            v-model.number="filters.areaMin"
            label="Площадь от (м²)"
            type="number"
            min="0"
            :rules="[
              (v) => !v || v >= 0 || 'Площадь должна быть положительной',
              (v) => !filters.areaMax || !v || v <= filters.areaMax || 'Минимальная площадь не может быть больше максимальной'
            ]"
            clearable
          ></v-text-field>
        </v-col>
        <v-col cols="12" sm="6" md="3">
          <v-text-field
            v-model.number="filters.areaMax"
            label="Площадь до (м²)"
            type="number"
            min="0"
            :rules="[
              (v) => !v || v >= 0 || 'Площадь должна быть положительной',
              (v) => !filters.areaMin || !v || v >= filters.areaMin || 'Максимальная площадь не может быть меньше минимальной'
            ]"
            clearable
          ></v-text-field>
        </v-col>
        <v-col cols="12" sm="6" md="3">
          <v-text-field
            v-model.number="filters.roomsMin"
            label="Комнат от"
            type="number"
            min="1"
            :rules="[
              (v) => !v || v >= 1 || 'Минимум 1 комната',
              (v) => !filters.roomsMax || !v || v <= filters.roomsMax || 'Минимальное количество комнат не может быть больше максимального'
            ]"
            clearable
          ></v-text-field>
        </v-col>
        <v-col cols="12" sm="6" md="3">
          <v-text-field
            v-model.number="filters.roomsMax"
            label="Комнат до"
            type="number"
            min="1"
            :rules="[
              (v) => !v || v >= 1 || 'Минимум 1 комната',
              (v) => !filters.roomsMin || !v || v >= filters.roomsMin || 'Максимальное количество комнат не может быть меньше минимального'
            ]"
            clearable
          ></v-text-field>
        </v-col>
        <v-col cols="12">
          <v-text-field
            v-model="filters.address"
            label="Адрес"
            placeholder="Введите адрес..."
            clearable
            @input="debouncedApply"
          ></v-text-field>
        </v-col>
        <v-col cols="12">
          <v-btn color="primary" @click="$emit('apply')"
            >Применить фильтры</v-btn
          >
        </v-col>
      </v-row>
    </v-card-text>
  </v-card>
</template>

<script setup>
import { defineEmits, defineModel } from "vue";
import { debounce } from "lodash";

const emit = defineEmits(["apply"]);
const filters = defineModel("filters");

const debouncedApply = debounce(() => emit("apply"), 500);
</script>
