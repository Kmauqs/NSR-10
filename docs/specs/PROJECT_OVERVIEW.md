# Alcance y arquitectura

## Propósito

NSR-10 es una colección documental y un conjunto de instrumentos web para consultar,
navegar y estudiar la reglamentación de construcción sismo resistente colombiana y su
interacción con estándares norteamericanos utilizados en práctica profesional.

El proyecto debe integrar tres capas:

1. **Compilación normativa:** Ley 400, NSR-10 y sus actos modificatorios.
2. **Instrumentos técnicos:** búsqueda, lectura consolidada y cálculo de espectros
   NSR-10 A.2.6 y A.10.3.4.
3. **Conocimiento especializado:** contexto estructural, sísmico, geotécnico y de materiales
   que permita explicar conceptos sin sustituir el reglamento ni los cálculos profesionales.

## Usuarios objetivo

- Ingenieros civiles y profesionales habilitados.
- Supervisores técnicos y revisores de diseño.
- Arquitectos, constructores y cuerpos técnicos municipales.
- Estudiantes de ingeniería y arquitectura.
- Investigadores y usuarios que necesiten rastrear una disposición hasta su fuente oficial.

## Estado actual

La aplicación está desplegada como sitio estático y contiene:

- `index.html`: portada e instrumentos.
- `consolidado-ley-400-nsr10.html`: lector, vigencia, índice y espectro integrado.
- `espectro-diseno-nsr10.html`: calculadora independiente de los espectros A.2.6
  (diseño) y A.10.3.4 (seguridad limitada).
- `lector/`: datos renderizados por capítulos y motores de búsqueda.
- `extracted/`: texto, tablas y metadatos extraídos de publicaciones.
- `tools/`: generación de HTML, MathML, tablas, anexos y nomenclatura.
- `Capitulos/` y `Modificaciones/`: documentos fuente PDF, DOCX y XLSX.

No existe una aplicación cliente con framework ni un gestor de dependencias centralizado.
Las páginas son HTML/CSS/JavaScript estáticos. Los documentos generados deben mantenerse
como artefactos reproducibles desde `tools/`.

## Arquitectura recomendada

- Mantener HTML semántico y accesible.
- Mantener JavaScript de navegador sin dependencias externas innecesarias.
- Mantener scripts Python como herramientas reproducibles de extracción y generación.
- Mantener datos JSON en `extracted/` como salida verificable.
- Mantener los documentos oficiales originales en `Capitulos/` y `Modificaciones/`.
- Evitar duplicar manualmente datos que puedan generarse desde los textos fuente.

## Límites de responsabilidad

El sistema debe mostrar:

- aviso claro de que la compilación no sustituye la publicación oficial;
- aviso claro de que los resultados de cálculo no constituyen diseño firmado;
- identificación de la fecha o acto aplicable;
- identificación de fuentes y páginas;
- mención de supuestos, unidades y rangos de validez.
