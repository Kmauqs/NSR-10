# Plan de verificación

## Pruebas de contenido

- Comprobar que cada capítulo tiene identificador, nombre y página.
- Comparar artículos modificados con el decreto fuente.
- Verificar enlaces PDF por página.
- Verificar que ninguna tabla tenga columnas desplazadas.
- Verificar que las fórmulas estén expresadas en MathML y sean legibles.
- Revisar que las unidades sean consistentes.
- Verificar que las advertencias de vigencia sean visibles.

## Pruebas funcionales

- Carga de portada en escritorio y móvil.
- Navegación por Títulos A-K.
- Búsqueda sin términos, con acentos y con identificadores.
- Apertura de PDF oficial.
- Cambio de pestañas del lector consolidado.
- Cálculo del espectro con valores límite y casos representativos.
- Verificar el modo estándar A.2.6 con `Aa`/`Av` y el modo A.10.3.4 con `Ae`.
- Confirmar que seguridad limitada desactive `R`, no produzca curvas reducidas y
  muestre las restricciones de uso para edificaciones existentes.
- Exportación o comparación de resultados, si se implementa.

## Pruebas de regresión

Después de ejecutar herramientas de modernización o generación:

- confirmar que no cambien identificadores existentes sin migración;
- confirmar que los JSON generados sigan compatibles con los lectores;
- confirmar que el HTML generado siga cargando sus datos relativos;
- confirmar que los documentos fuente no hayan sido sobrescritos;
- revisar el estado de Git y el diff antes de publicar.
