<template>
    <div class="has-text-centered mt-6">
      <p class="title is-3 has-text-centered">Weather</p>
      
    </div>

    <div class="has-text-centered mt-6">
      <input class="input has-text-centered" type="text" placeholder="Location" id="city" v-model="city" @keyup.enter="weatherGet(city)"/>
    </div>

    
      <div class="mt-6 has-text-centered">
        <button class="button is-dark is-medium " v-on:click="weatherGet(city)">Search</button>
      </div>
      
      <div :class="hid">
        <div class="column">
          <div id="isday">
            <div class="card">
              <div class="card-content">
                <p class="has-text-centered title is-3">Today</p>
                <div class="content">
                  <p class="title is-4">City : {{ endweathercityname }}</p>
                  <p class="title is-4">Weather : {{ endweathertemp1 }}</p>
                  <p class="title is-4">Description : {{ endweatherdescription1}}</p>

                </div>
              </div>
            </div>
          </div>
        </div>
        <div class="column">
          <div id="tomorw">
            <div class="card">
              <div class="card-content">
                <p class="has-text-centered title is-3">tomorrow</p>
                <div class="content">
                  <p class="title is-4">City : {{ endweathercityname }}</p>
                  <p class="title is-4">Weather : {{ endweathertemp2 }}</p>
                  <p class="title is-4">Description : {{ endweatherdescription2 }}</p>

                </div>
              </div>
            </div>
          </div>
        </div>
        
      </div>
</template>


<script setup>
import { ref } from 'vue';
const hid = ref('columns mt-6 is-4 is-hidden-fullhd is-hidden-touch')
const endweathertemp1 = ref()
const endweathertemp2 = ref()
const endweathercityname = ref()
const endweatherdescription1 = ref()
const endweatherdescription2 = ref()
const city = ref('');
const weatherData = ref(null);


const error = ref(null);

async function weatherGet(cty) {

  weatherData.value = null;
  error.value = null;

  if (!cty) {
    alert("Lütfen Bir Şehir Giriniz")
  }

  const weatherApiUrl = `https://weather.visualcrossing.com/VisualCrossingWebServices/rest/services/timeline/${cty}/?key=44J8JTWB8HCV82XHVB6J4CJDW`;

  try {
    const response = await fetch(weatherApiUrl);

    if (!response.ok) {
      throw new Error(`HTTP hatası! Durum: ${response.status}`);
    }

    const data = await response.json();


    weatherData.value = data;
    endweathercityname.value = weatherData.value.address
    endweathertemp1.value = weatherData.value.days[0].temp
    endweathertemp1.value = Math.round((endweathertemp1.value - 32) / 1.8000)
    endweatherdescription1.value = weatherData.value.days[0].conditions

    endweathertemp2.value = weatherData.value.days[1].temp
    endweathertemp2.value = Math.round((endweathertemp2.value - 32) / 1.8000)
    endweatherdescription2.value = weatherData.value.days[1].conditions
    hid.value = 'columns mt-6 is-4'

  } catch (e) {
    console.error('Hava durumu alınırken hata:', e);
    error.value = e.message; 
  }
}
</script>