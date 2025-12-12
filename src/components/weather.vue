<template>
  <div>
    <h2>Clima por ciudad</h2>

    <input v-model="city" placeholder="Ciudad" />
    <button @click="getWeather">Buscar</button>

    <pre v-if="weather">{{ weather }}</pre>
  </div>
</template>

<script>
export default {
  data() {
    return {
      city: "",
      weather: null,
    };
  },

  methods: {
    async getWeather() {
      const apiKey = "ce04a9c36a45335fc3d9700e4e02702c";  // <-- cambia esto
      const url = `https://api.openweathermap.org/data/2.5/weather?q=${this.city}&appid=${apiKey}&units=metric&lang=es`;

      try {
        const res = await fetch(url);
        const data = await res.json();
        this.weather = data; 
      } catch (error) {
        console.error(error);
      }
    }
  }
};
</script>
