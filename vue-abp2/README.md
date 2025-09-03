# Aplicación de Visualización de Personajes en Vue

## Descripción General
Esta es una aplicación Vue.js que muestra información de personajes en un diseño de tarjetas interactivo.

## Características Técnicas

### Implementación Vue
- Aplicación inicializada usando `new Vue()`
- Montada en el elemento con ID `app`
- Utiliza directivas Vue para renderizar contenido dinámico

### Componentes Principales
- **Visualización de Personajes**: Usa la directiva `v-for` para iterar sobre el array de personajes
- **Estructura de Datos**: Personajes almacenados en un objeto de datos siguiendo el esquema requerido
- **Diseño Responsivo**: Las tarjetas se ajustan a diferentes tamaños de pantalla

### Características Interactivas
- Efectos al pasar el cursor sobre las tarjetas
- Animación de elevación de tarjetas al pasar el mouse
- Diseño de interfaz limpio y moderno

## Estructura de Datos
```javascript
data: {
    personajes: [
        {
            // Estructura del objeto personaje
            nombre: String,
            edad: Number,
            // ... otras propiedades
        }
    ]
}
```

## Estilos
- Diseño de cuadrícula responsivo
- Tarjetas inspiradas en Material Design
- Animaciones y transiciones suaves
- Interfaz adaptada para dispositivos móviles

## Compatibilidad con Navegadores
- Funciona en navegadores modernos (Chrome, Firefox, Safari, Edge)
- Diseño responsivo para escritorio y dispositivos móviles

## Inicio Rápido
1. Clonar el repositorio
2. Instalar dependencias con `npm install`
3. Ejecutar servidor de desarrollo con `npm run dev`