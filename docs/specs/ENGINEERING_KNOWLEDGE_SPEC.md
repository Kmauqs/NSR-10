# Modelo de conocimiento estructural

## Objetivo

Integrar conocimientos avanzados sin convertirlos en reglas universales o sustitutos
del reglamento aplicable. El conocimiento debe organizarse por disciplina, sistema,
estado límite y referencia normativa.

## Áreas mínimas

### Ingeniería estructural

- Predimensionamiento y coordinación arquitectónico-estructural.
- Modelación lineal y no lineal.
- Rigidez, resistencia y ductilidad.
- Derivas y efectos P-\(\Delta\).
- Irregularidades estructurales.
- Elementos no estructurales y su desempeño.
- Solicitaciones sísmicas, gravitacionales y de viento.
- Concreto, mampostería, acero, madera y guadua.

### Ingeniería sísmica

- Amenaza sísmica y espectros de diseño.
- Microzonificación y efectos locales.
- Sistemas de piso flexible o rígido.
- Análisis estático equivalente y dinámico.
- Diseño por capacidad y concentración de daños.
- Amenazas de suelo y respuesta de interacción.

### Geotecnia

- Exploración y caracterización del subsuelo.
- Parámetros de resistencia y deformabilidad.
- Clasificación sísmica del perfil.
- Asentamientos diferenciales.
- Excavaciones, taludes y muros de contención.
- Licuefacción y movimientos inducidos.
- Diseño geotécnico de cimentaciones.

### Materiales y sistemas

- Concreto estructural y refuerzo según Título C.
- Mampostería estructural y confinada según Títulos D y E.
- Acero estructural según Título F y normas AISC/AISI/AWS aplicables.
- Madera y guadua según Título G.
- Cimentaciones y estudios geotécnicos según Títulos B y H.
- Protección contra incendio según Título J.

## Normas de referencia

El proyecto debe distinguir entre:

- normas expresamente obligatorias o adoptadas por la NSR-10;
- guías de diseño aplicables por criterio profesional;
- literatura académica;
- referencias americanas como ASCE, FEMA, ACI, AISC, AISI y AWS;
- criterios locales municipales o autoridades competentes.

Cada artículo o herramienta debe indicar cuál de estas categorías utiliza.

## Modelo de datos recomendado

Cada concepto debe representar, como mínimo:

- `id`: identificador estable;
- `disciplina`;
- `tema`;
- `concepto`;
- `terminologia_es`;
- `terminologia_tecnica`;
- `unidad`;
- `normas_relacionadas`;
- `supuestos`;
- `limites`;
- `fuentes`;
- `fecha_revision`;
- `estado_revision`.

## Reglas de interpretación

1. Toda afirmación normativa debe tener trazabilidad a ley, decreto, título o apartado.
2. Los valores numéricos deben indicar unidad y condición aplicable.
3. Las referencias a ASCE/FEMA/ACI/AISC/AISI/AWS deben identificar edición y adopción.
4. Debe distinguirse carga, acción, solicitación, resistencia, factor de reducción y relación
   de demanda/capacidad.
5. No debe presentar capacidad resistente o vulnerabilidad sin indicar modelo, supuestos
   y calidad de los datos.
