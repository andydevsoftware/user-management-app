# Sistema CRUD de Usuarios

Aplicación web para la gestión de usuarios con operaciones CRUD (Crear, Leer, Actualizar, Eliminar) desarrollada como prueba técnica de Front End.

## Tecnologías Utilizadas

- **Vue 3**
- **JavaScript**
- **Vite**
- **CSS3**

## Funcionalidades Principales    

- **Listar usuarios**: Visualización de usuarios en una tabla responsive obtenidos desde JSONPlaceholder API
- **Crear usuario**: Formulario modal con validación de email en tiempo real
- **Editar usuario**: Modificación de datos existentes mediante modal reutilizable
- **Eliminar usuario**: Eliminación con confirmación previa
- **Validación de formularios**: Validación de campos requeridos y formato de email
- **Estado de carga**: Indicador visual durante la obtención de datos
- **Manejo de errores**: Mensajes informativos en caso de fallos

## Estructura del Proyecto

```
src/
├── components/
│   ├── UserTable.vue    # Componente de tabla de usuarios
│   └── UserModal.vue    # Componente de formulario modal
├── App.vue              # Componente principal y lógica de estado
├── main.js              # Punto de entrada de la aplicación
└── style.css            # Estilos globales
```

## Instalación y Ejecución

### Requisitos previos

- Node.js (versión 18 o superior)
- npm o yarn

### Pasos de instalación

1. Clonar el repositorio:

```bash
git clone <url-del-repositorio>
cd myper-vue-crud
```

2. Instalar dependencias:

```bash
npm install
```

3. Ejecutar en modo desarrollo:

```bash
npm run dev
```

4. Abrir en el navegador:

```
http://localhost:5173
```

### Comandos disponibles

```bash
npm run dev      # Inicia servidor de desarrollo
npm run build    # Genera build de producción
npm run preview  # Previsualiza build de producción
```

## Nota sobre Persistencia de Datos

Los datos se gestionan en **memoria local** durante la sesión. Los usuarios iniciales se cargan desde la API de JSONPlaceholder, pero las operaciones CRUD (crear, editar, eliminar) solo persisten mientras la aplicación esté en ejecución. Al recargar la página, los datos se restablecen al estado inicial.

## Video explicativo

El proyecto incluye un video grabado con Loom donde se explica el funcionamiento del sistema, la estructura del código y las decisiones técnicas tomadas.

---

**Autor**: [Andy Sebastian Avendaño Ramirez]  
**Fecha**: Febrero 2026  
**Propósito**: Prueba Técnica - Front End Developer
