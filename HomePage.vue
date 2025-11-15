<template>
  <ion-page>
    <ion-header translucent>
      <ion-toolbar color="primary">
        <ion-title class="title-white">☁️ Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding content-bg">

      <ion-button
        expand="block"
        color="secondary"
        @click="fetchWeather"
        class="button-white"
      >
        Tampilkan Data Cuaca
      </ion-button>

      <ion-list v-if="weather.length">
        <ion-item v-for="(item, index) in weather" :key="index" class="weather-item">
          <ion-label>
            <h2 class="weather-text">{{ item.time }}</h2>
            <p class="weather-text">Suhu: {{ item.temp }}°C</p>
          </ion-label>
        </ion-item>
      </ion-list>

    </ion-content>
  </ion-page>
</template>

<script setup>
import { ref } from "vue";

const weather = ref([]);

const fetchWeather = async () => {
  const url =
    "https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m";

  const response = await fetch(url);
  const data = await response.json();

  const times = data.hourly.time.slice(0, 10);
  const temps = data.hourly.temperature_2m.slice(0, 10);

  weather.value = times.map((t, i) => ({
    time: t,
    temp: temps[i],
  }));
};
</script>

<style>
/* Background gelap */
.content-bg {
  --background: #1a1a1a;
}

/* Judul putih + bold */
.title-white {
  color: white;
  font-weight: bold;
}

/* Tombol putih + bold */
.button-white {
  --color: white;   /* warna teks */
  font-weight: bold;
}

/* Item list */
.weather-item {
  --background: #2a2a2a;
  border-radius: 12px;
  margin: 8px 0;
  padding: 8px;
}

/* Teks di list */
.weather-text {
  color: white;
  font-weight: bold;
}
</style>




  

       