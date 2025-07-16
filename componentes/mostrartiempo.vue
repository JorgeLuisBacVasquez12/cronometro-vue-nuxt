<template>
    <div class="time-display" :class="{ running: running }">
      {{ time }}
    </div>
  </template>
  
  <script setup>
  defineProps({
    time: String,
    running: Boolean
  })
  </script>
  
  <style scoped>
  .time-display {
    background: rgba(255, 255, 255, 0.15);
    border-radius: 12px;
    padding: 1.5rem 3rem;
    font-size: 5rem;
    font-weight: 700;
    font-family: 'Courier New', Courier, monospace;
    box-shadow: 0 8px 20px rgba(0,0,0,0.3);
    text-align: center;
    width: 25rem;
    user-select: none;
    transition: background-color 0.3s ease;
  }
  .time-display.running {
    background: rgba(255, 255, 255, 0.3);
    animation: pulse 1.5s infinite ease-in-out;
  }
  
  @keyframes pulse {
    0%, 100% { box-shadow: 0 0 20px 5px rgba(255,255,255,0.7); }
    50% { box-shadow: 0 0 30px 15px rgba(255,255,255,0.9); }
  }
  </style>
  