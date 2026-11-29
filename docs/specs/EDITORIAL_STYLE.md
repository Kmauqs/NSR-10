# Convenciones editoriales

## Voz

La interfaz debe ser humana y accesible sin rebajar la precisión técnica. Preferir
frases claras que expliquen qué se consulta, qué resultado se obtiene y qué debe verificar
el profesional responsable.

## Terminología

Usar los términos empleados por la bibliografía especializada y las definiciones
vigentes. Ejemplos:

- “amenaza sísmica”, no “riesgo de terremoto” cuando se pretende describir demanda;
- “demanda/capacidad”, no “fuerza segura/incorrecta”;
- “deriva”, no “movimiento lateral” como traducción universal;
- “interacción suelo-estructura”, no “contacto suelo”;
- “elementos no estructurales”, no “acabados” cuando afectan el desempeño sísmico;
- “vulnerabilidad”, “exposición” y “riesgo” como conceptos diferentes;
- “asentamiento diferencial”, no “hundimiento” salvo contexto geotécnico específico.

## Mensajes de interfaz

- usar verbo y objeto: “Abrir capítulo”, “Buscar disposición”, “Calcular espectro”;
- evitar lenguaje imperativo excesivo;
- mostrar unidades junto a los resultados;
- explicar un valor antes de clasificarlo;
- evitar términos absolutos como “seguro”, “correcto” o “aprobado”;
- identificar resultados como calculados, estimados o pendientes de verificación.

## Comentarios en código

Los comentarios deben explicar reglas no evidentes: procedencia normativa, redondeo,
interpretación de coordenadas PDF, tratamiento de OCR, interpolación y limitaciones.
No comentar acciones obvias ni duplicar el nombre de una variable.

Ejemplo adecuado:

```python
# El PDF consolidado conserva numeración distinta en anexos;
# esta normalización evita duplicar el mismo apartado como clave de búsqueda.
```
