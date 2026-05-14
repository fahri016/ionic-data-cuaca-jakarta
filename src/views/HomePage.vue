<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-buttons slot="start">
          <div class="image-container">
            <img src="/jakarta.png" alt="Jakarta" />
          </div>
        </ion-buttons>
        <ion-title class="title-aps">Aplikasi Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <div v-if="loading" class="loading-state ion-padding ion-text-center">
        <ion-spinner name="crescent"></ion-spinner>
        <p>Loading...</p>
      </div>

      <div v-else-if="error" class="error-state ion-padding ion-text-center">
        <ion-icon
          :icon="closeCircleOutline"
          color="danger"
          class="error-icon"
        ></ion-icon>
        <p>Gagal memuat data. Periksa koneksi Anda.</p>
      </div>

      <div v-else class="content-container ion-padding">
        <!-- Section 1: Hero Header (Kondisi Saat Ini) -->
        <div v class="hero-header ion-text-center">
          <ion-icon :icon="heroWeatherIcon" class="hero-icon"></ion-icon>
          <div class="location">JAKARTA, INDONESIA</div>
          <div class="condition">{{ currentConditionDescription }}</div>
          <div class="temperature">{{ currentWeather.temp }}°C</div>
          <div class="current-time">
            {{ formatFullDate(currentWeather.time) }}
          </div>
        </div>

        <!-- Section 2: Grafik Suhu Interaktif -->
        <div class="chart-section ion-margin-top">
          <div class="section-title">SUHU PER JAM</div>
          <div class="chart-wrapper">
            <!-- Pustaka vue-chartjs menangani rendering kanvas di sini -->
            <Line :data="chartData" :options="chartOptions" />
          </div>
        </div>

        <!-- Section 3: Detail Per Jam (Tampilan Carousel Sederhana) -->
        <div class="hourly-list-section ion-margin-top">
          <div class="section-title">DETAIL PER JAM</div>
          <div class="hourly-carousel">
            <div
              v-for="hour in hourlyForecast"
              :key="hour.time"
              class="hourly-item ion-text-center"
            >
              <div class="time">{{ formatTime(hour.time) }}</div>
              <ion-icon :icon="hour.icon" :color="hour.color"></ion-icon>
              <div class="temp">{{ hour.temp }}°C</div>
            </div>
          </div>
        </div>

        <!-- Section 4: Tabel Data Detail (Data Pokok dari API) -->
        <div class="table-section ion-margin-top">
          <div class="section-title">DATA CUACA DETAIL (TABEL)</div>
          <div class="weather-table ion-no-margin">
            <div class="table-header">
              <div class="col-waktu">WAKTU (HH:mm)</div>
              <div class="col-suhu">SUHU (°C)</div>
            </div>
            <div class="table-body">
              <div
                v-for="(hour, index) in tableData"
                :key="hour.time"
                class="table-row"
                :class="{ 'alt-row': index % 2 !== 0 }"
              >
                <div class="col-waktu">{{ formatTime(hour.time) }}</div>
                <div class="col-suhu">{{ hour.temp.toFixed(1) }}°C</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup>
import { ref, onMounted, computed } from "vue";
import {
  IonContent,
  IonHeader,
  IonPage,
  IonTitle,
  IonToolbar,
  IonSpinner,
  IonIcon,
} from "@ionic/vue";
import {
  sunnyOutline,
  cloudOutline,
  rainyOutline,
  partlySunnyOutline,
  closeCircleOutline,
} from "ionicons/icons";
import axios from "axios";
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  Title,
  Tooltip,
  Legend,
} from "chart.js";
import { Line } from "vue-chartjs";

// Mendaftarkan komponen Chart.js yang diperlukan
ChartJS.register(
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  Title,
  Tooltip,
  Legend,
);

// State Management
const loading = ref(true);
const error = ref(false);
const weatherDataRaw = ref({});
const chartDataRaw = ref({});
const currentWeather = ref({ time: "", temp: 0 });
const hourlyForecast = ref([]);
const tableData = ref([]);

// API URL (Jakarta)
const apiUrl =
  "https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m";

// Helper: Menentukan Ikon dan Warna Berdasarkan Suhu (Logika Sederhana)
const getWeatherVisuals = (temp) => {
  if (temp > 30) {
    return { icon: sunnyOutline, color: "warning", description: "Cerah Panas" };
  } else if (temp > 25) {
    return {
      icon: partlySunnyOutline,
      color: "warning",
      description: "Cerah Berawan",
    };
  } else if (temp > 20) {
    return { icon: cloudOutline, color: "medium", description: "Berawan" };
  } else {
    return {
      icon: rainyOutline,
      color: "primary",
      description: "Sejuk/Hujan?",
    };
  }
};

// Mengambil Data dari API
const fetchWeatherData = async () => {
  loading.value = true;
  error.value = false;

  try {
    const response = await axios.get(apiUrl);
    weatherDataRaw.value = response.data;

    const hourly = response.data.hourly;
    const times = hourly.time;
    const temperatures = hourly.temperature_2m;

    // 1. Data Kondisi Saat Ini (Asumsi Entri Pertama Adalah 'Sekarang')
    currentWeather.value = {
      time: times[0],
      temp: temperatures[0],
    };

    // 2. Data Grafik (Seluruh 24 jam pertama)
    chartDataRaw.value = {
      labels: times.slice(0, 24).map((t) =>
        new Date(t).toLocaleTimeString([], {
          hour: "2-digit",
          minute: "2-digit",
        }),
      ),
      datasets: [
        {
          label: "Suhu (°C)",
          backgroundColor: "#3880ff", // Biru Utama Ionic
          borderColor: "#3880ff",
          pointBorderColor: "#fff",
          pointBackgroundColor: "#3880ff",
          data: temperatures.slice(0, 24),
          tension: 0.4, // Membuat garis grafik melengkung halus
          fill: false,
        },
      ],
    };

    // 3. Data Carousel & Data Tabel (Gabungkan array parallel menjadi object array)
    const combinedData = times
      .map((t, index) => {
        const temp = temperatures[index];
        const visuals = getWeatherVisuals(temp);
        return {
          time: t,
          temp: temp,
          icon: visuals.icon,
          color: visuals.color,
        };
      })
      .slice(0, 24); // Ambil 24 jam

    hourlyForecast.value = combinedData;
    tableData.value = combinedData; // Gunakan data yang sama untuk tabel
  } catch (err) {
    console.error("Error fetching weather:", err);
    error.value = true;
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  fetchWeatherData();
});

// Computed Properties untuk Visual Utama
const currentConditionDescription = computed(() => {
  if (!currentWeather.value.time) return "";
  return getWeatherVisuals(currentWeather.value.temp).description;
});

const heroWeatherIcon = computed(() => {
  if (!currentWeather.value.time) return cloudOutline;
  return getWeatherVisuals(currentWeather.value.temp).icon;
});

const chartData = computed(() => chartDataRaw.value);

// Konfigurasi Chart.js
const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  scales: {
    y: {
      beginAtZero: false,
      title: {
        display: true,
        text: "Suhu (°C)",
        color: "#666",
        font: { size: 12, weight: "bold" },
      },
      ticks: { stepSize: 1 },
    },
    x: {
      ticks: {
        maxRotation: 0,
        autoSkip: true,
        maxTicksLimit: 8,
      },
    },
  },
  plugins: {
    legend: { display: false },
    tooltip: {
      mode: "index",
      intersect: false,
      callbacks: { label: (context) => `${context.parsed.y}°C` },
    },
  },
};

// Formatting Helpers
const formatTime = (isoString) => {
  return new Date(isoString).toLocaleTimeString([], {
    hour: "2-digit",
    minute: "2-digit",
  });
};

const formatFullDate = (isoString) => {
  if (!isoString) return "";
  const date = new Date(isoString);
  return (
    date.toLocaleDateString("id-ID", {
      weekday: "long",
      day: "numeric",
      month: "long",
      year: "numeric",
    }) +
    " - " +
    formatTime(isoString)
  );
};
</script>

<style scoped>
/* Reset & Utilitas Global */
.content-container {
  color: #333;
}

.section-title {
  font-size: 0.9rem;
  font-weight: bold;
  color: #666;
  margin-bottom: 8px;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* Loading & Error States */
.loading-state,
.error-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 80vh;
}

.error-icon {
  font-size: 4rem;
  margin-bottom: 16px;
}

/* Section 1: Hero Header */
.hero-header {
  background: linear-gradient(
    135deg,
    #7db9e8 0%,
    #3880ff 100%
  ); /* Gradien Biru Cerah */
  border-radius: 16px;
  padding: 24px;
  color: white;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.title-aps {
  font-size: 1.7rem;
  font-weight: bold;
  letter-spacing: 1px;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

.image-container {
  width: 70px; /* Sesuaikan ukuran logo/gambar */
  height: 70px;
  margin-left: 10px;
  margin-top: 5px;
  margin-bottom: 5px;
  overflow: hidden;
}

.image-container img {
  width: 100%;
  height: 100%;
}

.hero-icon {
  font-size: 5rem;
  margin-bottom: 12px;
}

.location {
  font-size: 1.1rem;
  font-weight: 500;
  text-transform: uppercase;
}

.condition {
  font-size: 1.4rem;
  font-weight: bold;
  margin-top: 4px;
}

.temperature {
  font-size: 3.5rem;
  font-weight: 900;
  margin-top: 8px;
}

.current-time {
  font-size: 0.9rem;
  opacity: 0.8;
  margin-top: 12px;
}

/* Section 2: Grafik Suhu */
.chart-wrapper {
  height: 250px;
  background-color: white;
  border-radius: 12px;
  padding: 16px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

/* Section 3: Detail Per Jam (Carousel Sederhana) */
.hourly-carousel {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  -webkit-overflow-scrolling: touch;
  padding-bottom: 8px;
}

.hourly-carousel::-webkit-scrollbar {
  display: none; /* Menyembunyikan scrollbar */
}

.hourly-item {
  flex: 0 0 80px; /* Ukuran tetap per item */
  scroll-snap-align: center;
  background-color: white;
  border-radius: 12px;
  padding: 12px;
  margin-right: 12px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.04);
}

.hourly-item .time {
  font-size: 0.8rem;
  color: #666;
  margin-bottom: 6px;
}

.hourly-item ion-icon {
  font-size: 2rem;
  margin: 6px 0;
}

.hourly-item .temp {
  font-size: 1.1rem;
  font-weight: bold;
}

/* Section 4: Tabel Data Detail */
.weather-table {
  background-color: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.table-header {
  background-color: #3880ff; /* Header Biru */
  color: white;
  display: flex;
  font-weight: bold;
  font-size: 0.9rem;
  padding: 12px 16px;
}

.table-row {
  display: flex;
  padding: 10px 16px;
  border-bottom: 1px solid #f0f0f0;
}

.table-row.alt-row {
  background-color: #f9f9f9; /* Alternating Row Color */
}

.col-waktu {
  flex: 1;
  text-align: left;
}
.col-suhu {
  flex: 1;
  text-align: right;
}
</style>
