<script setup lang="ts">
import { ref } from 'vue'
import CardQuestionario from './componentes/CardQuestionario.vue'

const contador = ref(1)

function actualizarContador(n:number) {
  contador.value = n
}
function juego(){
  const body = document.getElementById("body");
  body.innerHTML = `<h1>Concurso musical</h1>
  <CardQuestionario
    :contador="contador"
    @update-contador="actualizarContador"
    @volver="loadingLanding"
  />`
}
function loadingLanding(){
  const body = document.getElementById("body");
  body.innerHTML = `<button @click="juego">Volver al menú de inicio</button>`
}
</script>

<template>
  <div id="body">
    <h1>Concurso musical</h1>
  <CardQuestionario
    :contador="contador"
    @update-contador="actualizarContador"
    @volver="loadingLanding"
  />
  </div>
  
</template>
<style>
@import "./styles/style.css";
</style>
