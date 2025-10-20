<script>
import { ref } from 'vue' // Eliminamos watch porque no se usa

export default {
  setup() {
    //reactivos
    const nombre = ref('')
    const apellidos = ref('')
    const ci = ref('')
    const nuevoIngreso = ref(false)
    const estudiantes = ref([])
    const errorCI = ref('') 
    const errorDuplicado = ref('') 
   

    const validarTexto = (texto) => {
      return texto.replace(/[^a-zA-ZáéíóúÁÉÍÓÚñÑ\s]/g, '');
    };

    const validarCI = (ciV) => {
      const ciLimpio = ciV.replace(/\D/g, '');
 
      if (ciLimpio.length !== 11 && ciLimpio.length > 0) {
        errorCI.value = 'El CI debe tener exactamente 11 dígitos';
      } else {
        errorCI.value = '';
      }
      
      return ciLimpio;
    };

     const existeCI = (ci) => {
      return estudiantes.value.some(estudiante => estudiante.ci === ci);
    };

    

    const AgregarEstudiante = (event) => {
      event.preventDefault()

   
      
      if (ci.value.length !== 11) {
        return;
      }

      if (!nombre.value || !apellidos.value || !ci.value) {
        return;
     }   

      if (existeCI(ci.value)) {
        errorDuplicado.value = 'Ya existe un estudiante con este CI';
        return;
      }

      const estudiante = {
        nombre: nombre.value,
        apellidos: apellidos.value,
        ci: ci.value,
        nuevoIngreso: nuevoIngreso.value
      }

      estudiantes.value.push(estudiante)

      nombre.value = ''
      apellidos.value = ''
      ci.value = ''
      nuevoIngreso.value = false
      errorCI.value = '' 
      errorDuplicado.value = ''
    }

    return {
      nombre,
      apellidos,
      ci,
      nuevoIngreso,
      estudiantes,
      errorCI, 
      AgregarEstudiante,
      validarTexto,
      validarCI,
      errorDuplicado
    }
  }
}
</script>

<template>
  <div class="container">
    <div class="formulario">
      <h1>Agregar Estudiante</h1>
      <form @submit="AgregarEstudiante">
        <div class="campo">
          <label for="name">Nombre</label>
          <input v-model="nombre" type="text" id="name" name="name" required  @input="nombre = validarTexto($event.target.value)">
        </div>
        
        <div class="campo">
          <label for="apellidos">Apellidos</label>
          <input v-model="apellidos" type="text" id="apellidos" name="apellidos" required @input="apellidos = validarTexto($event.target.value)">
        </div>
        
        <div class="campo">
          <label for="ci">CI</label>
          <input v-model="ci" type="text" id="ci" name="ci" required @input="ci = validarCI($event.target.value)" maxlength="11"  :class="{ 'error': errorCI || errorDuplicado }"
          >
          <span class="mensaje-error" v-if="errorCI">{{ errorCI }}</span>
          <span class="mensaje-error" v-if="errorDuplicado">{{ errorDuplicado }}</span>
        </div>
        
        <div class="campo campo-checkbox">
          <label for="check">Nuevo ingreso</label>
          <input v-model="nuevoIngreso" type="checkbox" id="check" name="check">
        </div>
        
        <button type="submit">Agregar Estudiante</button>
      </form>
    </div>
    
    <div class="listado">
      <h2>Listado de Estudiantes</h2>
      <table id="tabla" v-if="estudiantes.length > 0">
        <thead>
          <tr>
            <th>Nombre</th>
            <th>Apellidos</th>
            <th>CI</th>
            <th>Nuevo ingreso?</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(estudiante, index) in estudiantes" :key="estudiante.ci">
            <td>{{ estudiante.nombre }}</td>
            <td>{{ estudiante.apellidos }}</td>
            <td>{{ estudiante.ci }}</td>
            <td>{{ estudiante.nuevoIngreso ? 'Sí' : 'No' }}</td>
          </tr>
        </tbody>
      </table>
      <h2 v-else>No hay estudiantes registrados</h2>
    </div>
  </div>
</template>

<style scoped>
.container {
  background-color: white;
  width: 100%;
  max-width: 1200px;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40px 20px;
  margin: 0 auto;
}

.formulario {
  background-color: white;
  padding: 40px;
  width: 100%;
  max-width: 800px;
  margin-bottom: 3rem;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.formulario h1 {
  text-align: center;
  margin-bottom: 30px;
  font-size: 2.5rem; 
  font-weight: bold;
  color: black;
}

form {
  display: flex;
  flex-direction: column;
  gap: 25px; 
}

.campo {
  display: flex;
  flex-direction: column;
}

.campo-checkbox {
  flex-direction: row;
  align-items: center;
  gap: 15px;
}

.campo-checkbox label {
  margin-bottom: 0;
  font-weight: bold;
  color: #333;
  font-size: 18px; 
}

.campo-checkbox input[type="checkbox"] {
  width: 22px; 
  height: 22px; 
  margin-bottom: 0;
}

label {
  font-weight: bold;
  color: #333;
  margin-bottom: 10px;
  font-size: 18px; 
}

input {
  padding: 14px; 
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 18px;
}

input.error {
  border-color: red;
  border-width: 2px;
}

.mensaje-error {
  color: red;
  font-size: 14px;
  margin-top: 5px;
}

button {
  background-color: blue;
  color: white;
  border: none;
  cursor: pointer;
  padding: 16px; 
  margin-top: 20px;
  font-size: 18px;
  border-radius: 4px;
  width: 100%;
  max-width: 200px; 
  align-self: center;
  transition: background-color 0.3s;
}

button:hover {
  background-color: darkblue;
}

.listado {
  background-color: white;
  padding: 40px; 
  width: 100%;
  max-width: 1000px; 
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.listado h2 {
  text-align: center;
  margin-bottom: 25px;
  font-size: 2.2rem; 
  color: #333;
}

table {
  width: 100%;
  border-collapse: collapse;
  border: none;
  margin-top: 25px;
  background-color: white;
  font-size: 18px;
}

th, td {
  padding: 16px; 
  text-align: left;
  color: #333;
  border-bottom: 1px solid #e0e0e0;
}

th {
  background-color: #f2f2f2;
  font-weight: bold;
  font-size: 18px; 
  border-bottom: 2px solid #007bff;
}

tr:nth-child(even) {
  background-color: #f9f9f9;
}

tr:last-child td {
  border-bottom: none;
}
</style>