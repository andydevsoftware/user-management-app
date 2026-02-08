<template>
  <!-- Overlay del modal -->
  <div class="modal-overlay" @click.self="$emit('close')">
    <!-- Contenedor del modal -->
    <article class="modal-card">
      <!-- Header -->
      <header class="modal-header">
        <h2>{{ isEditing ? "Editar Usuario" : "Agregar Usuario" }}</h2>
        <button @click="$emit('close')" class="btn-close">×</button>
      </header>

      <!-- Formulario -->
      <form @submit.prevent="handleSubmit">
        <!-- Campo: Nombre -->
        <div class="form-field">
          <label for="name">Nombre completo</label>
          <input
            id="name"
            v-model="formData.name"
            type="text"
            placeholder="Ingresa el nombre completo"
            required
          />
        </div>

        <!-- Campo: Username -->
        <div class="form-field">
          <label for="username">Nombre de usuario</label>
          <input
            id="username"
            v-model="formData.username"
            type="text"
            placeholder="Ingresa el nombre de usuario"
            required
          />
        </div>

        <!-- Campo: Email -->
        <div class="form-field">
          <label for="email">Correo electrónico</label>
          <input
            id="email"
            v-model="formData.email"
            type="email"
            placeholder="ejemplo@correo.com"
            required
            :class="{ 'input-error': emailError }"
          />
          <span v-if="emailError" class="error-text">
            Ingresa un email válido
          </span>
        </div>

        <!-- Campo: Teléfono -->
        <div class="form-field">
          <label for="phone">Teléfono</label>
          <input
            id="phone"
            v-model="formData.phone"
            type="tel"
            placeholder="+51 999 888 777"
            required
          />
        </div>

        <!-- Botones de acción -->
        <footer class="modal-footer">
          <button type="button" @click="$emit('close')" class="btn-secondary">
            Cancelar
          </button>
          <button type="submit" class="btn-primary" :disabled="emailError">
            {{ isEditing ? "Guardar cambios" : "Agregar" }}
          </button>
        </footer>
      </form>
    </article>
  </div>
</template>

<script setup>
/**
 * UserModal.vue - Modal de Usuario
 *
 * Formulario reutilizable para crear y editar usuarios
 *
 * Props:
 * - user: Objeto usuario (null para crear, objeto para editar)
 * - isEditing: Boolean que indica modo edición
 *
 * Eventos emitidos:
 * - save: Envía datos del formulario al guardar
 * - close: Cierra el modal
 */

import { ref, computed, watch } from "vue";

const props = defineProps({
  user: {
    type: Object,
    default: null,
  },
  isEditing: {
    type: Boolean,
    default: false,
  },
});

const emit = defineEmits(["save", "close"]);

// ========== ESTADO DEL FORMULARIO ==========
const formData = ref({
  id: null,
  name: "",
  username: "",
  email: "",
  phone: "",
});

// ========== VALIDACIÓN DE EMAIL ==========
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

const emailError = computed(() => {
  if (formData.value.email.length === 0) return false;
  return !emailRegex.test(formData.value.email);
});

// ========== INICIALIZACIÓN ==========
watch(
  () => props.user,
  (newUser) => {
    if (newUser) {
      formData.value = { ...newUser };
    } else {
      formData.value = {
        id: null,
        name: "",
        username: "",
        email: "",
        phone: "",
      };
    }
  },
  { immediate: true },
);

// ========== SUBMIT ==========
const handleSubmit = () => {
  if (emailError.value) {
    alert("Por favor, corrige el email antes de guardar");
    return;
  }

  emit("save", { ...formData.value });
};
</script>
