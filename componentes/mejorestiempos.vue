<template>
    <div class="laps" v-if="laps.length">
      <h2>Tiempos Guardados</h2>
      <ul>
        <li v-for="(lap, index) in laps" :key="index">
          <span class="lap-number">#{{ index + 1 }}</span> {{ lap }}
          <button class="delete" @click="$emit('deleteLap', index)">✖</button>
        </li>
      </ul>
    </div>
  </template>
  
  <script setup>
  defineProps({
    laps: Array
  })
  </script>
  
  <style scoped>
  .laps {
    background: rgba(255, 255, 255, 0.2);
    border-radius: 12px;
    padding: 1.5rem 2rem;
    width: 20rem;
    max-height: 250px;
    overflow-y: auto;
    box-shadow: 0 8px 20px rgba(0,0,0,0.25);
    color: #fff;
  }
  .laps h2 {
    margin-bottom: 1rem;
    font-weight: 700;
    font-size: 1.4rem;
    text-align: center;
    text-shadow: 0 2px 4px rgba(0,0,0,0.6);
  }
  .laps ul {
    list-style: none;
    padding: 0;
    margin: 0;
  }
  .laps li {
    padding: 0.6rem 0;
    border-bottom: 1px solid rgba(255,255,255,0.3);
    font-family: 'Courier New', Courier, monospace;
    font-weight: 600;
    display: flex;
    justify-content: flex-start;
    gap: 0.6rem;
    font-size: 1.1rem;
  }
  .lap-number {
    color: #ffd700;
    font-weight: 900;
  }
  .laps li:last-child {
    border-bottom: none;
  }
  .delete {
  margin-left: auto;
  background: none;
  border: none;
  color: #ff4d4f;
  font-size: 1.2rem;
  cursor: pointer;
  transition: transform 0.2s ease;
}
.delete:hover {
  transform: scale(1.2);
}

  </style>
  