## 🧱 Metodología CSS – BEM

Se utilizó la metodología BEM (Block, Element, Modifier) con el objetivo de mantener una estructura clara, escalable y fácil de mantener.

****BEM permite:

- Reducir conflictos de estilos
- Evitar dependencias innecesarias del DOM
- Mejorar la legibilidad del código
- Facilitar la escalabilidad del proyecto

Ejemplo aplicado en el proyecto:

.hero__title--neon  
.navbar__link 

Esto garantiza una arquitectura CSS modular y predecible.


## 🎨 Pre-procesador CSS – SASS (SCSS)

Se implementó SASS utilizando la arquitectura 7-1 para organizar los estilos de forma modular.

El uso de SASS permitió:

- Definir variables globales para mantener coherencia visual
- Crear mixins reutilizables (ej: efectos neón, gradientes)
- Dividir el proyecto en capas (base, layout, components, utils)
- Escalar el proyecto sin perder mantenibilidad.

SASS fue elegido como herramienta para transformar un CSS tradicional en un sistema estructurado y reutilizable.