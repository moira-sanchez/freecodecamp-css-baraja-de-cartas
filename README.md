Baraja de Cartas Españolas (Espadas) — freeCodeCamp

Proyecto de certificación para el curso de HTML y CSS de freeCodeCamp. El objetivo principal consistió en construir una baraja funcional aplicando **Flexbox**, diseño adaptativo y transformaciones visuales. Como toque personal, diseñé una baraja española tematizada en el palo de espadas.

Tecnologías y Conceptos Aplicados
- HTML5 Semántico: Estructuración mediante un contenedor principal (`#playing-cards`), cartas individuales (`.card`) y subcontenedores para los números e íconos.
- CSS Flexbox:
 `display: flex` y `flex-wrap: wrap` para que las cartas se adapten dinámicamente al ancho de la pantalla.
  `justify-content: space-between` para distribuir los elementos dentro de cada carta.
- Transformaciones CSS: Uso de `transform: rotate(180deg)` para rotar las espadas y números inversos.
- Ajuste Fino de Layout: Manejo de márgenes (`margin`) e interlineado para resolver problemas de alineación en los caracteres de texto.

Desafíos y Aprendizajes
- Alineación de espadas: Inicialmente, el espaciado entre caracteres presentaba desajustes al modificar el `padding` de la carta. Lo solucioné estableciendo márgenes explícitos (`margin`) en los elementos `<p>` internos.
- Rotación de elementos: Aplicar `transform: rotate(180deg)` me permitió reutilizar los mismos íconos e impresiones numéricas para la esquina inferior de las cartas sin necesidad de crear estructuras duplicadas.
