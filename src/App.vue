<script setup lang="ts">
import {computed, ref} from 'vue'
// --- 1.SE DEFINEN TIPOS ---
type Operador = '+'|'-'|'*'|'/'|'^'|null;
// --- 2.ESTADO REACTIVO  ---
const valorPantalla=ref<string>('0');//valor actual
const valorAnterior=ref<number>(0);//valor cache
const operador=ref<Operador>(null);//comienza sin operador
const esperandoSiguienteNumero=ref<boolean>(false);//no espera nada

// --- 3.ESTADO CALCULADORA (se actualiza)
const hayOperacionPendiente=computed(() => operador.value !== null);

// --- 4.LÓGICA
/**
 *concatena los numeros en orden
 */
const presionarNumero=(digito:string):void=>{
  if(esperandoSiguienteNumero.value){
    valorPantalla.value=digito;
    esperandoSiguienteNumero.value=false;
  }else{
    valorPantalla.value=valorPantalla.value==='0'? digito:valorPantalla.value+digito;
  }
}
/**
 *
 */
const establecerOperacion = (nuevoOperador:Operador):void => {
  if(operador.value!==null){
    calcular();
  }
  valorAnterior.value=parseFloat(valorPantalla.value);
  operador.value=nuevoOperador;
  esperandoSiguienteNumero.value=true;
};
/**
 *
 */
const calcular=():void=>{
  const actual=parseFloat(valorPantalla.value);
  const anterior=valorAnterior.value;
  if(isNaN(actual)||operador.value===null)return;
  let resultadoFinal=0;

  switch (operador.value){
    case '+':resultadoFinal=anterior+actual;break;
    case '-':resultadoFinal=anterior-actual;break;
    case '*':resultadoFinal=anterior*actual;break;
    case '/':
      resultadoFinal=actual !==0 ? anterior/actual:0;
      if(actual===0)alert("No se puede dividir entre 0");
      break;
    case '^':
      resultadoFinal=Math.pow(anterior,actual);break;
  }
  valorPantalla.value=resultadoFinal.toString();
  operador.value=null;
  esperandoSiguienteNumero.value=false;
};
/**
 * reset
 */
const limpiar=():void=>{
  valorPantalla.value='0';
  valorAnterior.value=0;
  operador.value=null;
  esperandoSiguienteNumero.value=false;
}
</script>
<template>
  <div class="calculator-container">
    <div class="display">
      <div class="anterior-op" v-if="operador">
        {{valorAnterior}}{{operador}}
      </div>
      <div class="current-value">{{valorPantalla}}</div>
    </div>

    <div class="grid">
      <button @click="limpiar" class="btn-special">AC</button>
      <button @click="establecerOperacion('^')" class="btn-operator">^</button>
      <button @click="establecerOperacion('/')" class="btn-operator">÷</button>
      <button @click="establecerOperacion('/')" class="btn-operator">%</button>

      <button @click="presionarNumero('7')">7</button>
      <button @click="presionarNumero('8')">8</button>
      <button @click="presionarNumero('9')">9</button>
      <button @click="establecerOperacion('*')" class="btn-operator">×</button>

      <button @click="presionarNumero('4')">4</button>
      <button @click="presionarNumero('5')">5</button>
      <button @click="presionarNumero('6')">6</button>
      <button @click="establecerOperacion('-')" class="btn-operator">−</button>

      <button @click="presionarNumero('1')">1</button>
      <button @click="presionarNumero('2')">2</button>
      <button @click="presionarNumero('3')">3</button>
      <button @click="establecerOperacion('+')" class="btn-operator">+</button>

      <button @click="presionarNumero('0')" class="btn-zero">0</button>
      <button @click="presionarNumero('.')">.</button>
      <button @click="calcular" class="btn-equal">=</button>
    </div>
  </div>
</template>

<style scoped>
.calculator-container {
  width: 320px;
  margin: 50px auto;
  background: #000;
  padding: 20px;
  border-radius: 20px;
  box-shadow: 0 10px 20px rgba(0,0,0,0.3);
}

.display {
  background: #222;
  color: white;
  text-align: right;
  padding: 20px;
  font-size: 2.5rem;
  border-radius: 10px;
  margin-bottom: 20px;
  min-height: 80px;
}

.previous-op { font-size: 1rem; color: #888; }

.grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

button {
  height: 60px;
  border-radius: 30px;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  background: #333;
  color: white;
  transition: filter 0.2s;
}

button:hover { filter: brightness(1.3); }

.btn-operator { background: #ff9500; }
.btn-special { background: #a5a5a5; color: black; }
.btn-equal { background: #ff9500; }
.btn-zero { grid-column: span 2; }
</style>