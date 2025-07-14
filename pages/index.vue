<template>
    <div class="container">
      <h1 class="title">Cronometro</h1>
  
      <MostrarTiempo :time="formattedTime" :running="timerActive" />
  
      <Botones
        :running="timerActive"
        @start="start"
        @pause="pause"
        @reset="reset"
        @saveLap="saveLap"
      />
  
      <MejoresTiempos :laps="laps" />
    </div>
  </template>
  
  <script setup>
  import { ref, computed } from 'vue'
  import MostrarTiempo from '~/componentes/mostrartiempo.vue'
  import Botones from '~/componentes/botones.vue'
  import MejoresTiempos from '~/componentes/mejorestiempos.vue'
  
  const time = ref(0)
  const timer = ref(null)
  const laps = ref([])
  const timerActive = ref(false)
  
  const formattedTime = computed(() => {
    const minutes = Math.floor(time.value / 60)
    const seconds = time.value % 60
    return `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`
  })
  
  function start() {
    if (!timer.value) {
      timerActive.value = true
      timer.value = setInterval(() => {
        time.value++
      }, 1000)
    }
  }
  
  function pause() {
    clearInterval(timer.value)
    timer.value = null
    timerActive.value = false
  }
  
  function reset() {
    pause()
    time.value = 0
    laps.value = []
  }
  
  function saveLap() {
    laps.value.push(formattedTime.value)
  }
  </script>
  
  <style scoped>
  .container {
    min-height: 100vh;
    background: black;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 2rem;
    color: #fff;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  }
  .title {
    font-size: 3rem;
    margin-bottom: 1.5rem;
    text-shadow: 0 2px 4px rgba(0,0,0,0.5);
  }
  </style>
  