# Especificación funcional

## RF-01 Portada de instrumentos

La página principal debe presentar, con lenguaje claro y técnico:

- compilación navegable Ley 400/NSR-10;
- calculadora de espectros NSR-10 A.2.6 y A.10.3.4;
- instrumentos relacionados;
- atribución editorial y enlaces de acceso.

Cada instrumento debe explicar su propósito, su alcance y sus limitaciones.

## RF-02 Lector normativo

El lector debe permitir:

- navegar por Títulos A-K;
- navegar por capítulos y apartados;
- buscar por artículo, término, nomenclatura o número de tabla;
- abrir el PDF oficial en la página citada;
- distinguir texto modificado del texto base;
- identificar el acto modificatorio que prevalece;
- visualizar fórmulas en MathML o una representación accesible equivalente;
- reconocer tablas, figuras y anexos sin atribuirles precisión que no tengan.

### Criterio de aceptación

Una búsqueda válida debe conducir al identificador documental exacto y a la página
documental correspondiente. El enlace debe abrir la fuente original, no un OCR recreado.

## RF-03 Estado de vigencia

Cada disposición consolidada debe contener, como mínimo:

- identificador;
- texto presentado;
- acto base;
- acto modificatorio más reciente conocido;
- fecha de vigencia o referencia documentada;
- fuente oficial;
- estado: vigente, modificado, derogado, transitorio o por verificar.

No debe presentarse como vigente una modificación cuya vigencia no pueda respaldarse.

## RF-04 Calculadora de espectros A.2.6 y A.10.3.4

La calculadora debe permitir definir los parámetros empleados por el numeral A.2.6,
incluidos los valores aplicables de:

- Aa y Av;
- Fa y Fv;
- coeficiente de importancia I;
- clase o condición geotécnica aplicable;
- período fundamental o rango solicitado;
- coeficiente R cuando la interfaz permita reducción.

Debe mostrar:

- espectro de aceleraciones elásticas;
- espectro de desplazamientos elásticos;
- curvas y unidades claramente rotuladas;
- parámetros utilizados;
- procedencia de los datos;
- advertencias de rango o interpolación;
- referencia del artículo y del apéndice aplicable.

El modo de seguridad limitada debe:

- usar `Ae` en lugar de `Aa` y `Av`, conforme a A.10.3.4;
- mostrar `Ae` entre los parámetros y utilizarlo en el cálculo de `Fa`, `Fv`
  y del espectro;
- desactivar la reducción por `R` y no presentar curvas reducidas;
- indicar que se limita a evaluación e intervención de edificaciones existentes
  cuando A.10.9 lo permite, y que no aplica a edificaciones nuevas.

### Criterio de aceptación

La salida debe ser reproducible desde los valores visibles de entrada. La interfaz debe
declarar cualquier condición, redondeo o criterio de interpolación utilizado.
En seguridad limitada, el valor mostrado debe ser `Ae` y el control `R` debe quedar
desactivado.

## RF-05 Accesibilidad

- Idioma principal: español colombiano.
- Navegación por teclado.
- Etiquetas asociadas a campos.
- Contraste verificable.
- Estados de foco visibles.
- Títulos jerárquicos.
- Tablas accesibles con encabezados.
- Alternativas textuales para gráficos.

## RF-06 Confianza y trazabilidad

Cada dato normativo o técnico sensible debe tener procedencia visible. Las cifras deben
mantener unidades y exactitud dimensional. No debe mostrar el resultado como “aprobado”
ni “cumple”; debe limitarse a “calculado”, “identificado” o “requiere verificación”.
