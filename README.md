# l2d3-ejemplo-tarea-card

## Como ejecutar el proyecto

```sh
npm install
```

### Compilar y ver cambios en tiempo real

```sh
npm run dev
```
# Gestor de Tareas Interactivo (Vue.js + TypeScript + Bootstrap)

Esta es una aplicación web moderna y responsiva diseñada para la gestión eficiente de tareas diarias. El proyecto ha sido transformado de una lista estática a una herramienta interactiva con persistencia de datos.

## 🚀 Funcionalidades Principales

- **Visualización Organizada**: Las tareas se presentan en una tabla de Bootstrap elegante, con columnas para ID, Estado, Categoría, Título y Descripción.
- **Gestión de Estado**: Incluye checkboxes interactivos que permiten marcar tareas como "Completadas" o "Pendientes" en tiempo real.
- **Formulario de Creación**: Permite añadir nuevas tareas especificando título, categoría y una breve descripción.
- **Persistencia de Datos**: Utiliza `LocalStorage` para garantizar que la información no se pierda al recargar la página o cerrar el navegador.
- **Interfaz Reactiva**: Cambios visuales automáticos (tachado de texto, cambio de colores en etiquetas y fondos de fila) al interactuar con las tareas.
- **Eliminación de Tareas**: Opción para borrar tareas individuales de la lista.

## 🛠️ Tecnologías Utilizadas

- **Vue.js 3**: Framework progresivo para la lógica de la interfaz y reactividad.
- **TypeScript**: Superconjunto de JavaScript que añade tipado estático para un código más robusto y mantenible.
- **Bootstrap 5**: Framework de CSS para el diseño responsivo y componentes estilizados.
- **Bootstrap Icons**: Librería de iconos para mejorar la experiencia visual.
- **Vite**: Herramienta de construcción rápida para el desarrollo frontend.
- **LocalStorage API**: Para el almacenamiento persistente en el cliente.

## 📋 Requisitos Previos

Asegúrate de tener instalado:
- [Node.js](https://nodejs.org/) (Versión 16 o superior recomendada)
- Un gestor de paquetes como `npm` o `pnpm`.

## 🔧 Instalación y Ejecución

1. **Clonar o extraer el proyecto**:
   Si tienes el archivo comprimido, extráelo en tu carpeta de preferencia.

2. **Instalar dependencias**:
   Abre una terminal en la carpeta raíz del proyecto y ejecuta:
   ```bash
   npm install
   ```

3. **Iniciar el servidor de desarrollo**:
   Ejecuta el siguiente comando para ver la aplicación en tu navegador:
   ```bash
   npm run dev
   ```
   La aplicación estará disponible usualmente en `http://localhost:5173`.

4. **Construir para producción**:
   Si deseas generar los archivos listos para desplegar:
   ```bash
   npm run build
   ```

## 📂 Estructura del Proyecto

- `src/App.vue`: Componente principal que contiene la lógica de la tabla, el formulario y la persistencia.
- `src/data/tareas.json`: Datos iniciales de ejemplo.
- `index.html`: Punto de entrada donde se cargan los estilos de Bootstrap y fuentes.

---
*Desarrollado como una mejora interactiva para la gestión de tareas personales.*


https://github.com/arensrojas/proyecto-interactivo