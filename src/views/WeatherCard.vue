<template>
  <ion-item class="weather-card animated">
    <div class="icon" :class="weatherType"></div>
    <ion-label>
      <h2>{{ time }}</h2>
      <p>{{ temp }}°C</p>
    </ion-label>
  </ion-item>
</template>

<script setup>
import { defineProps } from 'vue';

const props = defineProps({
  time: String,
  temp: Number,
  weatherType: String // "sunny", "cloudy", "rainy"
});
</script>

<style scoped>
.weather-card {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  border-radius: 12px;
  background: #f5f5f5;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.weather-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(0,0,0,0.2);
}

/* ICON */
.icon {
  width: 40px;
  height: 40px;
  position: relative;
}

/* ☀ Matahari animasi berputar */
.sunny {
  background: radial-gradient(circle at center, #FFD700 50%, #FFA500 70%);
  border-radius: 50%;
  animation: rotateSun 5s linear infinite;
}

/* ⛅ Awan animasi bergerak */
.cloudy::before,
.cloudy::after {
  content: '';
  position: absolute;
  background: #ccc;
  border-radius: 50%;
}
.cloudy::before {
  width: 30px; height: 20px;
  top: 10px; left: 0;
}
.cloudy::after {
  width: 25px; height: 15px;
  top: 5px; left: 10px;
}
.cloudy {
  animation: moveCloud 6s linear infinite alternate;
}

/* 🌧 Hujan animasi tetesan */
.rainy::after {
  content: '';
  position: absolute;
  width: 2px;
  height: 10px;
  background: #00f;
  top: 20px;
  left: 50%;
  border-radius: 2px;
  animation: rainDrop 0.5s linear infinite;
}

/* Animasi keyframes */
@keyframes rotateSun {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

@keyframes moveCloud {
  0% { transform: translateX(0); }
  100% { transform: translateX(5px); }
}

@keyframes rainDrop {
  0% { transform: translateY(0); opacity: 1; }
  100% { transform: translateY(10px); opacity: 0; }
}
</style>
