<script setup>
import { onMounted } from 'vue';
import axios from 'axios';
import { ref } from 'vue';
import AOS from "aos";
import "aos/dist/aos.css";

const inputText = ref('');
const data = ref([]);

const cari = async () => {
  const dataApi = await axios.get(`https://imdb.iamidiotareyoutoo.com/justwatch?q=${inputText.value}`)
  data.value = dataApi.data.description
  console.log(dataApi)
}

onMounted(() => {
  AOS.init({
    duration: 900, // Kecepatan animasi dalam milidetik (1000 = 1 detik)
    easing: "ease-in-out", // Jenis irama animasi
    once: false, // Animasi hanya berjalan sekali saat di-scroll
  });
});

AOS.init();
</script>


<template>
  <div class="min-h-screen w-full bg-[url(/images/bg.avif)] bg-cover bg-center ">
    <div class="flex items-center justify-center flex-col h-50 gap-10">
      <h1 class="text-6xl">CARI FILM</h1>
      <div class="w-70 flex justify-between">
        <input type="text" v-model="inputText" class="w-50 h-6 rounded-[5px] bg-white">
        <button @click="cari" class="border-1 w-15 rounded-2xl bg-red-900">Cari</button>
      </div>
    </div>
    <div class="grid grid-cols-5 gap-y-10 px-10 pb-15">
      <div v-for="(value, index) in data" :key="index" class="w-80 transition all duration-200 ease-in-out hover:scale-110 shadow-2xl shadow-black rounded-2xl overflow-hidden flex flex-col gap-4 p-3 bg-gold" data-aos="fade-up">
        <a :href="value.url">
        <img :src="value.photo_url[1]" class="h-full w-full object-cover rounded-2xl">
        </a>
        <div class="w-full flex justify-between pl-2 text-white">
          <div>
            <p>Nama Film : {{ value.title }}</p>
            <p>Tahun Film : {{ value.year }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>

</template>