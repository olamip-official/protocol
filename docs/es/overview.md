# Descripción general de OLAMIP

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

## Protocolo Abierto Legible por Máquinas y Alineado con el Lenguaje (Open Language‑Aligned Machine‑Interpretable Protocol)

OLAMIP es un estándar abierto que permite a los sitios web comunicarse de forma clara e intencional con los sistemas de IA. En lugar de obligar a los modelos de lenguaje grandes (LLM) a adivinar el significado a partir de HTML, CSS y JavaScript ruidosos, OLAMIP proporciona una representación limpia, estructurada e interpretable por máquinas del contenido más importante de tu sitio.

Este documento ofrece una introducción de alto nivel al propósito, la filosofía, el formato de archivo y el modelo de actualización de OLAMIP.

---

## 1. Por qué se creó OLAMIP

Los sitios web modernos están diseñados para navegadores, no para la IA. Como resultado, los LLM tienen dificultades con:

* HTML sobrecargado de diseño
* Contenido renderizado con JavaScript
* Menús de navegación, anuncios y texto repetitivo (boilerplate)
* Páginas duplicadas o irrelevantes

Los LLM *ya* rastrean tu sitio, pero a menudo lo malinterpretan. OLAMIP resuelve esto dando a los sistemas de IA exactamente lo que necesitan:

* Un archivo JSON ligero (`/olamip.json`)
* Resúmenes limpios y curados por humanos
* Metadatos estructurados
* URL canónicas
* Una jerarquía clara de secciones, subsecciones y entradas

Al adoptar OLAMIP, tomas el control de cómo la IA entiende y representa tu contenido.

---

## 2. Filosofía central: Amigable para humanos + Amigable para máquinas

OLAMIP está diseñado como un puente de comunicación entre humanos e IA. Cada parte del protocolo debe ser:

| Principio | Amigable para humanos | Amigable para máquinas |
| --- | --- | --- |
| Formato de archivo | Fácil de escribir y validar | JSON estricto y predecible |
| Nombres de campos | Intuitivos y autoexplicativos | En minúsculas y conformes al esquema |
| Resúmenes | Lenguaje claro y alineado con la marca | Concisos, fácticos y semánticamente ricos |
| Sistema de prioridad | Etiquetas simples (`"high"`, `"medium"`, `"low"`) | Mapeables a pesos de clasificación |
| Documentación | Guías en lenguaje sencillo | Esquemas JSON y reglas de validación |
| Herramientas | Generadores y plugins para CMS | Herramientas CLI, analizadores y suites de prueba |

* **Para humanos:** OLAMIP debe ser fácil de adoptar sin necesidad de profundos conocimientos técnicos.
* **Para máquinas:** OLAMIP debe ser estructurado, predecible e inequívoco.

---

## 3. El archivo OLAMIP (`/olamip.json`)

Un archivo OLAMIP es un documento JSON estructurado alojado en:

`https://yourdomain.com/olamip.json`

Contiene:

* `protocol` — debe ser `"OLAMIP"`
* `version` — versión del protocolo
* `identity` — quién eres
* `content` — la jerarquía estructurada de tu sitio
* `metadata` — idioma, última actualización y otros campos globales

### 3.1 Etiquetas de descubrimiento

Para asegurarte de que los sistemas de IA puedan localizar tu archivo OLAMIP de forma confiable, incluye ambas:

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

Usar ambas proporciona redundancia, compatibilidad y preparación para el futuro.

---

## 4. Estructura del archivo

### 4.1 Objeto de identidad (`identity`)

Describe el sitio web o la organización:

* `name` — obligatorio
* `type` — obligatorio
* `canonical_description` — obligatorio
* `canonical_context` — obligatorio
* `temporal_scope` — opcional
* `tags` — opcional

#### 4.1.1 Objeto de contexto canónico (`canonical_context`)

Define la temática del sitio, el propósito editorial, el nivel de autoridad, la audiencia objetivo y las exclusiones de contenido.

* `statement` — obligatorio
* `epistemic_status` — obligatorio
* `intended_audience` — obligatorio
* `exclusions` — obligatorio

### 4.2 Objeto de contenido (`content`)

Contiene:

* Un `overview` (resumen general)
* `sections` (secciones)
* `subsections` opcionales (subsecciones)
* `entries` (las unidades de contenido más granulares)

Esto admite una profundidad de anidación ilimitada.

### 4.3 Secciones

Una Sección agrupa contenido relacionado. Los campos obligatorios incluyen:

* `title`
* `summary`
* `url`
* `section_type`

Los campos opcionales incluyen:

* `policy` (`"allow"` o `"forbid"`)
* `tags`
* `priority`
* `published`
* `language`
* `subsections`
* `entries`

**Herencia de políticas:**\
Si se omite, la política se hereda de los ancestros. El valor predeterminado es `"allow"`.

### 4.4 Entradas

Las entradas representan elementos individuales de contenido, como:

* Artículos de blog
* Noticias
* Productos
* Páginas de documentación
* Artículos de investigación
* Elementos multimedia

Campos obligatorios:

* `title`
* `summary`
* `url`
* `content_type`

Campos opcionales:

* `policy`, `tags`, `priority`, `published`, `language`, `temporal_scope`, `metadata`

Las URL son obligatorias porque identifican de forma única el contenido y permiten a los sistemas de IA verificar, deduplicar y hacer referencias cruzadas de las páginas.

---

## 5. Metadatos y soporte multilingüe

El objeto de metadatos puede incluir:

```json
{
  "last_updated": "2026-01-21",
  "language": "es",
  "source_url": "https://www.yourwebsite.com/",
  "copyright": "© 2026 Ejemplo"
}
```

### Soporte multilingüe

El idioma se puede definir a:

* Nivel de archivo
* Nivel de sección
* Nivel de entrada

Usa códigos de idioma BCP‑47 (por ejemplo, `en`, `es`, `pt-BR`, `zh-CN`).

Esto ayuda a los sistemas de IA a:

* Elegir los tokenizadores correctos
* Evitar mezclar idiomas
* Mejorar la precisión de recuperación
* Reducir las alucinaciones

---

## 6. Etiquetas y prioridad

### 6.1 Etiquetas (`tags`)

Las etiquetas proporcionan señales semánticas ligeras. Deben ser:

* En minúsculas
* De una sola palabra
* ASCII
* Con guiones para conceptos de varias palabras
* Consistentes en todas las entradas

Ejemplos:

| Concepto | Etiqueta válida |
| --- | --- |
| Los Angeles | `los-angeles` |
| Machine Learning | `machine-learning` |
| Data Science | `data-science` |

Las etiquetas ayudan a los sistemas de IA a agrupar, desambiguar y recuperar contenido con mayor precisión.

### 6.2 Prioridad (`priority`)

Valores:

* `high` — contenido principal o destacado
* `medium` — valor predeterminado
* `low` — contenido de nicho u obsoleto

Usa `high` con moderación (entre el 5% y el 10% de las entradas).

---

## 7. Actualizaciones delta (`olamip-delta.json`)

Los sitios web evolucionan constantemente. OLAMIP admite actualizaciones incrementales mediante un archivo complementario opcional:

`/olamip-delta.json`

Este archivo contiene únicamente:

* Entradas añadidas
* Entradas actualizadas
* URL eliminadas

### 7.1 Por qué importan las actualizaciones delta

* Los sistemas de IA se mantienen actualizados sin reprocesar el archivo completo.
* Los catálogos grandes siguen siendo manejables.
* Las actualizaciones se propagan rápidamente.
* No se pierden cambios.

### 7.2 Ventana delta móvil (Recomendado)

Mantén todas las actualizaciones delta de los últimos 7 a 30 días en un solo archivo.\
Los sistemas de IA las aplican cronológicamente para mantenerse sincronizados.

### 7.3 Archivos delta versionados (Alternativa)

Publica archivos separados:

`/olamip-delta-2026-03-01.json`\
`/olamip-delta-2026-03-02.json`\
...

Ideal para sitios de alto volumen (noticias, comercio electrónico, documentación).

### 7.4 Descubrimiento

Solo el archivo principal de OLAMIP necesita las etiquetas `<link>` y `<meta>`.\
Los sistemas de IA buscan automáticamente los archivos delta en el mismo directorio.

---

## 8. OLAMIP frente a los sitemaps tradicionales

* Sitemap XML: «Aquí están mis páginas.»
* OLAMIP: «Aquí está lo que significa mi sitio.»

Los sitemaps enumeran URL.\
OLAMIP proporciona:

* Resúmenes
* Tipos de contenido
* Jerarquía de secciones
* Etiquetas
* Metadatos
* Prioridades
* Políticas de ingestión

Junto con schema.org, OLAMIP ofrece a los sistemas de IA una comprensión completa y curada por humanos de tu sitio.

---

## 9. Preguntas frecuentes (Resumen)

### ¿OLAMIP expone información privada?

No. Solo resume contenido disponible públicamente.

### ¿Pueden los competidores usar mi archivo OLAMIP?

No más de lo que ya usan tus páginas públicas.

### ¿Qué tamaño puede tener un archivo OLAMIP?

Entre 1 y 10 MB es lo habitual.\
Incluso más de 3,000 entradas es normal y seguro.

### ¿Con qué frecuencia debo actualizarlo?

Cada vez que cambie el contenido; trátalo como un sitemap para IA.

### ¿Necesito actualizar el archivo principal si uso deltas?

Sí. `olamip.json` es siempre la instantánea autorizada.

### ¿Realmente leerán esto los LLM?

Sí; ese es el propósito del protocolo.\
Puedes probarlo con:

```bash
curl -A "GPTBot" https://yourdomain.com/olamip.json
curl -A "ClaudeBot" https://yourdomain.com/olamip.json
curl -A "PerplexityBot" https://yourdomain.com/olamip.json
```

---

## 10. Resumen

OLAMIP transforma tu sitio web en un mapa de conocimiento interpretable por máquinas:

* `olamip.json` — tu instantánea completa y estructurada
* `olamip-delta.json` — tu registro de cambios incrementales
* Secciones, subsecciones y entradas — una jerarquía clara
* Resúmenes, etiquetas y prioridades — significado curado por humanos
* Etiquetas de descubrimiento — ingestión confiable
* Soporte multilingüe — preparación global

Al adoptar OLAMIP, te aseguras de que los sistemas de IA entiendan tu contenido tal como pretendes: de forma precisa, consistente y a escala.