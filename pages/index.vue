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
  
      <MejoresTiempos :laps="laps" @deleteLap="deleteLap" />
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
  const total = time.value
  const minutes = Math.floor(total / 60)
  const seconds = Math.floor(total % 60)
  const centiseconds = Math.floor((total % 1) * 100) // 1 segundo = 100 centésimas

  return `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}.${String(centiseconds).padStart(2, '0')}`
})
  
  function start() {
    if (!timer.value) {
      timerActive.value = true
      timer.value = setInterval(() => {
        time.value = time.value + 0.01;
      }, 10)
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

  function deleteLap(index) {
  laps.value.splice(index, 1)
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
  