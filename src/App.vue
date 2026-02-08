<template>
  <div id="app">
    <!-- Header con título y botón de agregar -->
    <header class="app-header">
      <div class="header-content">
        <div class="header-text">
          <h1>Gestión de Usuarios</h1>
          <p>Sistema CRUD prueba técnica - Mantenimiento local de datos.</p>
        </div>
        <button
          @click="openCreateModal"
          class="btn-primary"
          :disabled="isLoading"
        >
          <span class="btn-icon">+</span>
          Agregar Usuario
        </button>
      </div>
    </header>

    <!-- Contenido principal -->
    <main class="main-content">
      <!-- Loader -->
      <div v-if="isLoading" class="loader-container">
        <div class="spinner"></div>
        <p>Cargando usuarios...</p>
      </div>

      <!-- Mensaje de error -->
      <div v-else-if="error" class="error-alert">
        ⚠️ Error al cargar usuarios: {{ error }}
      </div>

      <!-- Tabla de usuarios -->
      <UserTable
        v-else
        :users="users"
        @edit="openEditModal"
        @delete="handleDelete"
      />
    </main>

    <!-- Footer -->
    <footer class="app-footer">
      <p>© Sistema CRUD 2026</p>
    </footer>

    <!-- Modal (solo se renderiza cuando está activo) -->
    <UserModal
      v-if="showModal"
      :user="selectedUser"
      :is-editing="isEditing"
      @save="handleSave"
      @close="closeModal"
    />
  </div>
</template>

<script setup>
/**
 * App.vue - Componente Principal
 *
 * Responsabilidades:
 * - Gestionar el estado global de usuarios
 * - Coordinar la comunicación entre componentes
 * - Manejar operaciones CRUD en memoria local
 */

import { ref, onMounted } from "vue";
import UserTable from "./components/UserTable.vue";
import UserModal from "./components/UserModal.vue";

// ========== ESTADO REACTIVO ==========
const users = ref([]); // Lista de usuarios
const isLoading = ref(false); // Estado de carga
const error = ref(null); // Mensajes de error
const showModal = ref(false); // Visibilidad del modal
const selectedUser = ref(null); // Usuario en edición (null = crear nuevo)
const isEditing = ref(false); // Modo del modal (true = editar, false = crear)

// ========== API ==========

/**
 * Obtiene usuarios desde JSONPlaceholder
 */
const fetchUsers = async () => {
  isLoading.value = true;
  error.value = null;

  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users");

    if (!response.ok) {
      throw new Error("No se pudo obtener los datos");
    }

    const data = await response.json();

    // Mapeamos solo los campos necesarios
    users.value = data.map((user) => ({
      id: user.id,
      name: user.name,
      username: user.username,
      email: user.email,
      phone: user.phone,
    }));
  } catch (err) {
    error.value = err.message;
  } finally {
    isLoading.value = false;
  }
};

// ========== GESTIÓN DEL MODAL ==========

/**
 * Abre modal en modo creación
 */
const openCreateModal = () => {
  selectedUser.value = null;
  isEditing.value = false;
  showModal.value = true;
};

/**
 * Abre modal en modo edición
 */
const openEditModal = (user) => {
  selectedUser.value = { ...user };
  isEditing.value = true;
  showModal.value = true;
};

/**
 * Cierra el modal
 */
const closeModal = () => {
  showModal.value = false;
  selectedUser.value = null;
};

// ========== OPERACIONES CRUD ==========

/**
 * Guarda un usuario (crear o actualizar)
 */
const handleSave = (userData) => {
  if (isEditing.value) {
    // Actualizar usuario existente
    const index = users.value.findIndex((u) => u.id === userData.id);
    if (index !== -1) {
      users.value[index] = userData;
    }
  } else {
    // Crear nuevo usuario con ID autogenerado
    const newId = Math.max(...users.value.map((u) => u.id), 0) + 1;
    users.value.push({ ...userData, id: newId });
  }

  closeModal();
};

/**
 * Elimina un usuario con confirmación
 */
const handleDelete = (userId) => {
  if (confirm("¿Estás seguro de eliminar este usuario?")) {
    users.value = users.value.filter((u) => u.id !== userId);
  }
};

// ========== INICIALIZACIÓN ==========
onMounted(() => {
  fetchUsers();
});
</script>
