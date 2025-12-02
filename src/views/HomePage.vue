<template>
  <ion-page>
    <ion-header>
      <ion-toolbar :style="{background: backgroundColor}" translucent>
        <ion-title>
          <ion-icon name="location-outline"></ion-icon>
          {{ cityName }}
        </ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :style="{background: backgroundColor}" fullscreen>
      <div class="container">

        <!-- Dropdown tanggal -->
        <div class="date-dropdown glass">
          <label for="dateSelect">Select Date:</label>
          <select id="dateSelect" v-model="selectedDate" @change="filterHourlyData">
            <option v-for="date in availableDates" :key="date" :value="date">{{ date }}</option>
          </select>
        </div>

        <!-- Current weather card -->
        <div class="current-weather-card glass">
          <div class="temp-info">
            <div class="current-time">{{ currentTime }} WIB</div>
            <div class="current-temp">{{ currentWeather?.temperature_2m }}°C</div>
            <div class="description">
              <span>{{ currentWeather?.condition }}</span>
              <span class="icon">{{ getWeatherIcon(currentWeather?.temperature_2m, currentHour) }}</span>
            </div>
          </div>
        </div>

        <!-- Scroll container with Dock effect -->
        <div class="scroll-container" ref="scrollRef">
          <div class="scroll-content">
            <div
              class="hour-item glass"
              v-for="(hour,index) in visibleHours"
              :key="index"
              :ref="el => cardRefs[index]=el"
            >
              <div class="hour-date">{{ formatDate(hour.time) }}</div>
              <div class="hour-time">{{ formatHour(hour.time) }}</div>
              <div class="hour-temp">{{ hour.temperature_2m }}°C</div>
              <div class="hour-icon">{{ getWeatherIcon(hour.temperature_2m, new Date(hour.time).getHours()) }}</div>
            </div>
          </div>
        </div>

      </div>
    </ion-content>
  </ion-page>
</template>

<script setup>
import { ref, onMounted, nextTick, watch } from "vue";

const hourlyData = ref([]);
const filteredHourlyData = ref([]);
const currentWeather = ref(null);
const cityName = ref("Jakarta");
const currentTime = ref("");
const backgroundColor = ref("#87ceeb");
const currentHour = ref(0);

const selectedDate = ref("");
const availableDates = ref([]);

const scrollRef = ref(null);
const cardRefs = ref([]);
const visibleHours = ref([]); // 6 cards visible

const latitude = -6.2;
const longitude = 106.8;

// WIB time
function updateTime() {
  const now = new Date();
  const utc = now.getTime() + now.getTimezoneOffset()*60000;
  const wib = new Date(utc + 7*3600000);
  currentHour.value = wib.getHours();
  const h = String(wib.getHours()).padStart(2,"0");
  const m = String(wib.getMinutes()).padStart(2,"0");
  const s = String(wib.getSeconds()).padStart(2,"0");
  currentTime.value=`${h}:${m}:${s}`;
}
setInterval(updateTime,1000);
updateTime();

// Format
function formatHour(timeStr){
  const date = new Date(timeStr);
  let h=date.getHours(); let ampm=h>=12?"PM":"AM";
  h=h%12||12; return `${h} ${ampm}`;
}
function formatDate(timeStr){
  const date = new Date(timeStr);
  return `${date.getDate()}/${date.getMonth()+1}/${date.getFullYear()}`;
}

// Weather icon
function getWeatherIcon(temp,hour){
  if(hour>=18||hour<6) return "🌙";
  if(temp>=30) return "☀️";
  if(temp>=25) return "☁️";
  if(temp>=20) return "🌧️";
  if(temp<20) return "⚡";
  return "☀️";
}

// Background
function updateBackground(temp,hour){
  if(hour>=18||hour<6) backgroundColor.value="#2c3e50";
  else if(temp>=30) backgroundColor.value="#f7d358";
  else if(temp>=25) backgroundColor.value="#95a5a6";
  else if(temp>=20) backgroundColor.value="#3498db";
  else backgroundColor.value="#34495e";
}

// Current weather
function updateCurrentWeather(){
  if(filteredHourlyData.value.length===0) return;
  const hourData = filteredHourlyData.value.find(h=>{
    const hDate=new Date(h.time);
    return hDate.getHours()===currentHour.value;
  });
  if(hourData){
    currentWeather.value=hourData;
    updateBackground(hourData.temperature_2m,currentHour.value);
  }
}

// Filter date
function filterHourlyData(){
  filteredHourlyData.value=hourlyData.value.filter(h=>formatDate(h.time)===selectedDate.value);
  updateCurrentWeather();
  updateVisibleHours();
  nextTick(()=>centerCurrentHour());
}

// Update visible 6 hours
function updateVisibleHours(){
  if(filteredHourlyData.value.length===0) return;
  const startIndex = filteredHourlyData.value.findIndex(h=>{
    const hDate=new Date(h.time);
    return hDate.getHours() >= currentHour.value;
  });
  visibleHours.value = filteredHourlyData.value.slice(startIndex,startIndex+6);
  if(visibleHours.value.length<6){
    visibleHours.value = visibleHours.value.concat(filteredHourlyData.value.slice(0,6-visibleHours.value.length));
  }
}

// Dock scale update
function updateDockScale(){
  const container = scrollRef.value;
  if(!container) return;
  const containerCenter = container.scrollLeft + container.offsetWidth/2;

  visibleHours.value.forEach((h,index)=>{
    const cardEl = cardRefs.value[index];
    if(!cardEl) return;
    const cardCenter = cardEl.offsetLeft + cardEl.offsetWidth/2;
    const distance = Math.abs(containerCenter - cardCenter);

    // scale tipis untuk Dock effect
    const baseScale = Math.min(1, Math.max(0.95, 1 - distance/1000));
    cardEl.style.setProperty('--base-scale', baseScale);
  });
}




// Auto-center current hour
function centerCurrentHour(){
  nextTick(()=>{
    const index = visibleHours.value.findIndex(h=>{
      const hDate=new Date(h.time);
      return hDate.getHours()===currentHour.value;
    });
    const cardEl = cardRefs.value[index];
    if(cardEl && scrollRef.value){
      const containerWidth = scrollRef.value.offsetWidth;
      const cardCenter = cardEl.offsetLeft + cardEl.offsetWidth/2;
      scrollRef.value.scrollLeft = cardCenter - containerWidth/2;
      updateDockScale();
    }
  });
}

// Fetch weather
async function fetchWeather(){
  try{
    const url=`https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&hourly=temperature_2m`;
    const res=await fetch(url);
    const data=await res.json();
    if(data.hourly){
      const times=data.hourly.time;
      const temps=data.hourly.temperature_2m;
      hourlyData.value=times.map((t,i)=>({time:t,temperature_2m:temps[i],condition:"Sunny"}));

      const datesSet=new Set(hourlyData.value.map(h=>formatDate(h.time)));
      availableDates.value=Array.from(datesSet);
      selectedDate.value=availableDates.value[0];
      filterHourlyData();
    }
  }catch(err){console.error(err);}
}

onMounted(()=>{
  fetchWeather();
  setInterval(()=>{
    updateCurrentWeather();
    updateVisibleHours();
    centerCurrentHour();
  },60000);
});

watch(visibleHours,()=>nextTick(()=>updateDockScale()));
</script>

<style scoped>
.container{ width:100%; padding:20px; display:flex; flex-direction:column; gap:20px; }
.glass{ background: rgba(255,255,255,0.15); backdrop-filter: blur(12px); border-radius:20px; padding:20px; box-shadow:0 8px 30px rgba(0,0,0,0.2); }
.current-weather-card{ display:flex; justify-content:center; }
.temp-info .current-temp{ font-size:4rem;font-weight:700;color:white;text-shadow:0 2px 8px rgba(0,0,0,0.6); }
.temp-info .description{ font-size:1.5rem;color:white;text-shadow:0 1px 5px rgba(0,0,0,0.6); display:flex; align-items:center; gap:10px; }
.current-time{ font-size:1.2rem;color:white;text-shadow:0 1px 5px rgba(0,0,0,0.6); margin-bottom:5px; }

.scroll-container{ overflow-x:auto; position:relative; padding:20px 60px; scroll-behavior: smooth; }
.scroll-content{ display:flex; gap:40px; padding:10px 0; }

.hour-item {
  flex: 0 0 160px;  /* fixed width */
  height: 220px;     /* fixed height */
  text-align: center;
  font-weight: 600;
  color: white;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  cursor: pointer;
  --base-scale: 1;   /* scale dasar selalu 1 */
  --hover-scale: 1;  /* tambahan hover */
  transform: scale(calc(var(--base-scale) * var(--hover-scale)));
}

.hour-item:hover {
  --hover-scale: 1.3; /* hover menambahkan scale relatif */
  box-shadow: 0 20px 50px rgba(0,0,0,0.6);
  z-index: 10;
}


.hour-date{ font-size:0.8rem; color:white; margin-bottom:3px; }
.hour-time{ font-size:1rem; margin-bottom:3px; }
.hour-temp{ font-size:1.2rem; margin-bottom:3px; }
.scroll-content::-webkit-scrollbar{ display:none; }

.date-dropdown{ margin-bottom:10px; display:flex; align-items:center; gap:10px; color:white; }
.date-dropdown select{ border-radius:6px; padding:4px; }
</style>
