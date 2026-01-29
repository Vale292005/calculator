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

