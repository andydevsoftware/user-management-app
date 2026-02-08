<template>
  <!-- Contenedor semántico de la tabla -->
  <section class="table-section">
    <!-- Tabla de usuarios -->
    <table class="user-table">
      <thead>
        <tr>
          <th>NOMBRE</th>
          <th>USERNAME</th>
          <th>EMAIL</th>
          <th>TELÉFONO</th>
          <th>ACCIONES</th>
        </tr>
      </thead>
      <tbody>
        <!-- Mensaje si no hay usuarios -->
        <tr v-if="users.length === 0">
          <td colspan="5" class="empty-message">No hay usuarios registrados</td>
        </tr>

        <!-- Fila por cada usuario -->
        <tr v-for="user in users" :key="user.id">
          <td class="name-cell">{{ user.name }}</td>
          <td class="username-cell">{{ user.username }}</td>
          <td class="email-cell">{{ user.email }}</td>
          <td class="phone-cell">{{ user.phone }}</td>
          <td class="actions-cell">
            <button @click="$emit('edit', user)" class="btn-action btn-edit">
              Editar
            </button>
            <button
              @click="$emit('delete', user.id)"
              class="btn-action btn-delete"
            >
              Eliminar
            </button>
          </td>
        </tr>
      </tbody>
    </table>
  </section>
</template>

<script setup>
/**
 * UserTable.vue - Tabla de Usuarios
 *
 * Componente de presentación que muestra la lista de usuarios
 *
 * Props:
 * - users: Array de objetos usuario
 *
 * Eventos emitidos:
 * - edit: Cuando se hace clic en "Editar" (envía objeto usuario)
 * - delete: Cuando se hace clic en "Eliminar" (envía ID)
 */

defineProps({
  users: {
    type: Array,
    required: true,
    default: () => [],
  },
});

defineEmits(["edit", "delete"]);
</script>
