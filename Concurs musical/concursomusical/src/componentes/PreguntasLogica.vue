

<template>
  <form >
        <div class="song_toggle"></div>
        <fieldset>
            <legend><strong>¿Qué canción esta sonando?</strong></legend>
            <div class="radio-label">
                <input type="radio"   id="rojo" name="color" value="0" v-model="respuesta">
                <label for="rojo">{{ contador[0] }}</label>
            </div>
            

            <div class="radio-label">
                <input type="radio"   id="rojo" name="color" value="1" v-model="respuesta">
                <label for="rojo">{{ contador[1] }}</label>
            </div>

            <div class="radio-label">
                <input type="radio"   id="rojo" name="color" value="2" v-model="respuesta">
                <label for="rojo">{{ contador[2] }}</label>
            </div>

            <div class="radio-label">
                <input type="radio"   id="rojo" name="color" value="3" v-model="respuesta">
                <label for="rojo">{{ contador[3] }}</label>
            </div>

        </fieldset>
</form>
<button type="submit" @click="nextQuestion">Enviar respuesta</button>
            
      
</template>
    
<script setup lang="ts">
import { ref } from 'vue'
import { Howl } from 'howler'

const respuesta = ref<number | null>(null)

type Pregunta = {
  respuestas: string[]
  correcta: number
  src: string
}

const preguntas: Record<string, Pregunta> = {
  p1: {
    respuestas: ["Welcome to the jungle", "Paradise City", "Breaking the law", "Perfect Crime"],
    correcta: 1,
    src: "./songs/Welcometothejungle.mp3"
  },
  p2: {
    respuestas: ["Looks that Kill", "Kickstart of my heart", "Du hast", "Caliente"],
    correcta: 2,
    src: ""
  },
  p3: {
    respuestas: ["Perfecr Crime", "November Rain", "Double Talkin' Jive", "Bad Obsesion"],
    correcta: 1,
    src: ""
  },
  p4: {
    respuestas: ["Looks that Kill", "Kickstart of my heart", "Du hast", "Caliente"],
    correcta: 2,
    src: ""
  },
  p5: {
    respuestas: ["Looks that Kill", "Kickstart of my heart", "Du hast", "Caliente"],
    correcta: 2,
    src: ""
  },
  p6: {
    respuestas: ["Looks that Kill", "Kickstart of my heart", "Du hast", "Caliente"],
    correcta: 2,
    src: ""
  },
  p7: {
    respuestas: ["Looks that Kill", "Kickstart of my heart", "Du hast", "Caliente"],
    correcta: 2,
    src: ""
  },
  p8: {
    respuestas: ["Looks that Kill", "Kickstart of my heart", "Du hast", "Caliente"],
    correcta: 2,
    src: ""
  },
  p9: {
    respuestas: ["Looks that Kill", "Kickstart of my heart", "Du hast", "Caliente"],
    correcta: 2,
    src: ""
  },
  p10: {
    respuestas: ["Looks that Kill", "Kickstart of my heart", "Du hast", "Caliente"],
    correcta: 2,
    src: ""
  }
}

const emit = defineEmits(['next-question', 'correcto','incorrecto', 'final'])

const clave = ref("p1")
let pregunta = 1

const contador = ref(preguntas[clave.value].respuestas)

const song = new Howl({
  src: [preguntas.p1.src],
  volume: 0.5,
})
song.play()

function enviar() {
  console.log("llega")

  const preguntaActual = preguntas[clave.value]

  if (Number(respuesta.value) === preguntaActual.correcta) {
    emit('correcto')
    console.log("jsao")
  }else{
    emit('incorrecto')
  }
}

function nextQuestion() {
  enviar()

  emit('next-question')
  if(clave.value === "p10"){
    emit("final");
  }
  else{
    pregunta++
    clave.value = "p" + pregunta        
    contador.value = preguntas[clave.value].respuestas
  }
  
}
</script>
