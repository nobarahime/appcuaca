<template>
  <ion-page>

    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding background">

      <div class="container">

        <div class="title-section">
          <h1>Prakiraan Suhu Jakarta</h1>
          <p>10 Data Temperatur Per Jam</p>
        </div>

        <div class="weather-card">

          <table>

            <thead>
              <tr>
                <th>No</th>
                <th>Waktu</th>
                <th>Suhu</th>
              </tr>
            </thead>

            <tbody>

              <tr
                v-for="(item, index) in weatherData"
                :key="index"
              >

                <td>{{ index + 1 }}</td>

                <td>
                  {{ formatDate(item.time) }}
                </td>

                <td class="temperature">

                  {{ getWeatherEmoji(item.temperature) }}

                  {{ item.temperature }} °C

                </td>

              </tr>

            </tbody>

          </table>

        </div>

      </div>

    </ion-content>

  </ion-page>
</template>

<script setup lang="ts">

import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent
} from '@ionic/vue'

import { ref, onMounted } from 'vue'

import axios from 'axios'

const weatherData = ref<any[]>([])

const getWeather = async () => {

  try {

    const response = await axios.get(
      'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m'
    )

    const data = response.data

    const times = data.hourly.time
    const temperatures = data.hourly.temperature_2m

    for (let i = 0; i < 10; i++) {

      weatherData.value.push({
        time: times[i],
        temperature: temperatures[i]
      })

    }

  }

  catch (error) {

    console.log('Error mengambil data:', error)

  }

}

const formatDate = (dateString: string) => {

  const date = new Date(dateString)

  return date.toLocaleString('id-ID', {
    dateStyle: 'medium',
    timeStyle: 'short'
  })

}

const getWeatherEmoji = (temp: number) => {

  if (temp <= 20) {
    return '🥶'
  }

  else if (temp <= 26) {
    return '⛅'
  }

  else if (temp <= 30) {
    return '☀️'
  }

  else {
    return '🔥'
  }

}

onMounted(() => {

  getWeather()

})

</script>

<style scoped>

.background {

  --background: linear-gradient(
    to bottom,
    #dbeafe,
    #f8fafc
  );

}

.container {

  max-width: 900px;
  margin: auto;

}

.title-section {

  text-align: center;
  margin-bottom: 20px;

}

.title-section h1 {

  font-size: 28px;
  font-weight: bold;
  color: #1e293b;
  margin-bottom: 5px;

}

.title-section p {

  color: #64748b;
  font-size: 15px;

}

.weather-card {

  background: white;
  border-radius: 20px;
  padding: 20px;

  box-shadow:
    0 4px 20px rgba(0,0,0,0.1);

  overflow-x: auto;

}

table {

  width: 100%;
  border-collapse: collapse;

}

thead {

  background: #2563eb;
  color: white;

}

th {

  padding: 15px;
  text-align: left;
  font-size: 15px;

}

td {

  padding: 14px;
  border-bottom: 1px solid #e2e8f0;
  color: #334155;

}

tbody tr:hover {

  background: #f1f5f9;
  transition: 0.2s;

}

.temperature {

  font-weight: bold;
  color: #dc2626;

}

</style>