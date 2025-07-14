<template>
    <div class="buttons">
      <button class="btn start" @click="$emit('start')" :disabled="running">Iniciar</button>
      <button class="btn pause" @click="$emit('pause')" :disabled="!running">Pausar</button>
      <button class="btn reset" @click="$emit('reset')">Reiniciar</button>
      <button class="btn save" @click="$emit('saveLap')" :disabled="!running">Guardar</button>
    </div>
  </template>
  
  <script setup>
  defineProps({
    running: Boolean
  })
  </script>
  
  <style scoped>
  .buttons {
    display: flex;
    gap: 1rem;
    margin-bottom: 2rem;
  }
  .btn {
    margin-top: 46px;
    padding: 0.75rem 1.8rem;
    border: none;
    border-radius: 8px;
    font-weight: 600;
    font-size: 1.1rem;
    cursor: pointer;
    color: white;
    transition: transform 0.15s ease, box-shadow 0.2s ease;
    box-shadow: 0 4px 12px rgba(0,0,0,0.2);
    user-select: none;
  }
  .btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
    box-shadow: none;
  }
  .btn.start {
    background: #28a745;
  }
  .btn.start:hover:not(:disabled) {
    background: #218838;
    transform: scale(1.05);
    box-shadow: 0 6px 15px rgba(40,167,69,0.6);
  }
  .btn.pause {
    background: #ffc107;
    color: #212529;
  }
  .btn.pause:hover:not(:disabled) {
    background: #e0a800;
    transform: scale(1.05);
    box-shadow: 0 6px 15px rgba(255,193,7,0.6);
  }
  .btn.reset {
    background: #dc3545;
  }
  .btn.reset:hover {
    background: #c82333;
    transform: scale(1.05);
    box-shadow: 0 6px 15px rgba(220,53,69,0.6);
  }
  .btn.save {
    background: #17a2b8;
  }
  .btn.save:hover:not(:disabled) {
    background: #138496;
    transform: scale(1.05);
    box-shadow: 0 6px 15px rgba(23,162,184,0.6);
  }
  </style>
  