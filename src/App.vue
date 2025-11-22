<template>
  <div class="container mt-5">
    <div class="row justify-content-center">
      <div class="col-lg-6 col-md-8">
        <!-- Formulario de Registro -->
        <div class="card shadow-lg mb-4">
          <div class="card-header bg-primary text-white">
            <h2 class="mb-0">Formulario de Registro</h2>
          </div>
          <div class="card-body p-4">
            <form @submit.prevent="enviarFormulario">
              <div class="mb-3">
                <label for="nombre" class="form-label">Nombre</label>
                <input
                  type="text"
                  class="form-control"
                  id="nombre"
                  v-model="nombre"
                  placeholder="Ingresa tu nombre completo"
                  required>
              </div>

              <div class="mb-3">
                <label for="email" class="form-label">Correo Electrónico</label>
                <input
                  type="email"
                  class="form-control"
                  id="email"
                  v-model="email"
                  placeholder="ejemplo@correo.com"
                  required>
              </div>

              <div class="mb-3">
                <label for="edad" class="form-label">Edad</label>
                <input
                  type="number"
                  class="form-control"
                  id="edad"
                  v-model.number="edad"
                  placeholder="Ingresa tu edad"
                  min="1"
                  max="120"
                  required>
              </div>

              <div class="d-grid gap-2">
                <button
                  type="submit"
                  class="btn btn-primary btn-lg"
                  :disabled="!formularioCompleto">
                  Enviar Registro
                </button>
                <button
                  type="button"
                  class="btn btn-secondary"
                  @click="limpiarFormulario">
                  Limpiar Formulario
                </button>
              </div>
            </form>
          </div>
        </div>

        <!-- Resumen de Datos -->
        <div class="card shadow-lg" v-if="mostrarResumen && formularioCompleto">
          <div class="card-header bg-success text-white">
            <h3 class="mb-0">Resumen de Registro</h3>
          </div>
          <div class="card-body p-4">
            <div class="resumen-item">
              <strong>Nombre:</strong>
              <span>{{ nombre }}</span>
            </div>
            <div class="resumen-item">
              <strong>Correo Electrónico:</strong>
              <span>{{ email }}</span>
            </div>
            <div class="resumen-item">
              <strong>Edad:</strong>
              <span>{{ edad }} años</span>
            </div>
            <div class="mt-4 text-center">
              <button
                type="button"
                class="btn btn-outline-primary"
                @click="ocultarResumen">
                Cerrar Resumen
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// Datos reactivos del formulario
const nombre = ref('')
const email = ref('')
const edad = ref('')
const mostrarResumen = ref(false)

// Computed property para verificar si el formulario está completo
const formularioCompleto = computed(() => {
  return nombre.value.trim() !== '' &&
         email.value.trim() !== '' &&
         edad.value !== '' &&
         edad.value > 0
})

// Método para enviar el formulario
const enviarFormulario = () => {
  mostrarResumen.value = true
}

// Método para limpiar el formulario
const limpiarFormulario = () => {
  nombre.value = ''
  email.value = ''
  edad.value = ''
  mostrarResumen.value = false
}

// Método para ocultar el resumen
const ocultarResumen = () => {
  mostrarResumen.value = false
}
</script>

<style scoped>
.card {
  border-radius: 1rem;
  border: none;
  animation: slideIn 0.5s ease-in-out;
}

.card-header {
  padding: 1.5rem;
  border-radius: 1rem 1rem 0 0;
}

.card-header h2,
.card-header h3 {
  font-weight: 700;
  font-size: 1.8rem;
}

.card-body {
  padding: 2rem;
}

.form-label {
  font-weight: 600;
  color: #212529;
  margin-bottom: 0.5rem;
}

.form-control {
  padding: 0.75rem;
  border-radius: 0.5rem;
  border: 2px solid #e9ecef;
  transition: all 0.3s ease;
}

.form-control:focus {
  border-color: #0d6efd;
  box-shadow: 0 0 0 0.25rem rgba(13, 110, 253, 0.25);
}

.btn {
  font-weight: 600;
  padding: 0.75rem 1.5rem;
  border-radius: 0.5rem;
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.btn:active:not(:disabled) {
  transform: translateY(0);
}

.btn:disabled {
  cursor: not-allowed;
  opacity: 0.6;
}

.resumen-item {
  padding: 1rem;
  margin-bottom: 1rem;
  background-color: #f8f9fa;
  border-radius: 0.5rem;
  border-left: 4px solid #198754;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.resumen-item strong {
  color: #212529;
  font-size: 1rem;
}

.resumen-item span {
  color: #6c757d;
  font-size: 1.1rem;
  font-weight: 500;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 768px) {
  .card-header h2,
  .card-header h3 {
    font-size: 1.5rem;
  }

  .card-body {
    padding: 1.5rem;
  }

  .resumen-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }

  .btn {
    padding: 0.6rem 1.2rem;
    font-size: 0.9rem;
  }
}
</style>
