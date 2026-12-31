# Evaluación Técnica FrontEnd
# Gestión de Productos (SPA)
# Por José Boy Castilla (s2785383)

Aplicación web (Single Page Application) para la gestión CRUD de productos financieros (cuentas, créditos y tarjetas), construida con React, TypeScript y Vite.

## Características

- **Listado paginado** de productos (5 registros por página).
- **Búsqueda con debounce** por nombre y filtros por **categoría** y **estado** (activo/inactivo).
- **Ver detalle** de cada producto, incluyendo fechas de registro y última modificación.
- **Crear y editar** productos mediante un modal con validaciones básicas.
- **Eliminar** productos con diálogo de confirmación.
- **Estados de carga, vacío y error** con reintentos automáticos.
- **Mensajes de confirmación/error** tras cada acción.

## Tecnologías utilizadas

- **React 18** + **TypeScript** + **Vite**
- **TanStack Query (React Query)** para el manejo del estado del servidor y caché
- **CSS Modules** para los estilos
- **JSON Server** como API REST simulada

## Requisitos previos

- [Node.js](https://nodejs.org/) (v18 o superior)

## Cómo ejecutar el proyecto en local

1. **Clonar el repositorio e instalar dependencias:**
   ```bash
   git clone [https://github.com/tu-usuario/products-spa.git](https://github.com/tu-usuario/products-spa.git)
   cd products-spa
   npm install
