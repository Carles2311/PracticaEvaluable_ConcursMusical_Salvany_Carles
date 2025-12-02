<template>
 <div class="card-questionario" id="card-questionario">
    <h2>Pregunta  {{ contador }} </h2>
    <p>Testea tus conocimientos sobre musica Rock</p>

    <PreguntasLogica @next-question="nextQuestion" @correcto="respuestaBuena" @incorrecto="respuestaMala" @final="endGame"/>
    <p>V:{{ correctas }}</p>
    <p>X: {{ incorrectas }}</p>
</div>

</template>
<style scoped>  

</style>

<script setup lang="ts">

import PreguntasLogica from './PreguntasLogica.vue';

let correctas = 0;
let incorrectas= 0;
const props = defineProps<{
  contador: number
  correctas: number
  incorrectas: number
}>()

const emit = defineEmits(['update-contador','volver']);

function respuestaBuena(){
  correctas++
  console.log("respuesta corecta")
}
function respuestaMala(){

 incorrectas++
}
function nextQuestion() {
  emit('update-contador', props.contador + 1)
}

function endGame(){
  const tarjeta = document.getElementById("card-questionario");
  tarjeta.innerHTML= `<h2>¡Felicidades, has terminado el juego!</h2>
    <h3>Estas han sido tus puntuaciones:</h3>
    <p>V: {{ correctas }}</p>
    <p>X: {{ incorrectas }}</p>
    <p>¡Muchas gracias por participar!</p>
    <button @click="volver">Volver al menú de inicio</button>`;
}

function volver(){
  emit("volver")
}
</script>