# Especificación del Formato de Archivo

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

## Descripción General

*El archivo OLAMIP es un documento JSON estructurado que resume las páginas más importantes de su sitio en un formato legible por máquinas. Ayuda a los sistemas de IA a comprender su contenido con claridad e intención al proporcionar descripciones canónicas, secciones estructuradas y metadatos que los LLM pueden analizar de manera confiable.*

El archivo OLAMIP (`/olamip.json`) es un documento JSON estructurado que proporciona resúmenes seleccionados de las páginas más importantes de su sitio web. Está diseñado para ser analizado fácilmente por modelos de lenguaje grandes (LLM), lo que les permite comprender, priorizar y utilizar su contenido con claridad, precisión e intención. La versión `2.0.0` es la versión estable actual.

---

## Ubicación del Archivo

*El archivo OLAMIP debe alojarse en la raíz de su dominio para que los sistemas de IA puedan descubrirlo de manera consistente. Colocarlo en `https://yourdomain.com/olamip.json` garantiza un acceso predecible para rastreadores, validadores y herramientas impulsadas por LLM.*

El archivo debe alojarse en la raíz de su dominio: `https://yourdomain.com/olamip.json`

### Declaración de la Ubicación del Archivo OLAMIP

*Para garantizar que todos los sistemas de IA puedan localizar de manera confiable su archivo OLAMIP, publique tanto una etiqueta `link` como una etiqueta `meta` en el encabezado (`head`) de su sitio. El uso de señales de descubrimiento duales maximiza la compatibilidad, mejora la resiliencia y garantiza que los rastreadores puedan encontrar el archivo independientemente de su método preferido.*

Para maximizar la adopción y garantizar que todos los sistemas puedan localizar de manera confiable su archivo OLAMIP, recomiendo publicar tanto una etiqueta `<link>` como una etiqueta `<meta>` en la sección `<head>` de su sitio.

#### 1. `<link rel="olamip">` — Descubrimiento Principal

* **Práctica estandarizada:** Los rastreadores y analizadores ya escanean las etiquetas `<link>` en busca de recursos como canonical, sitemap y alternate.
* **Compatible con máquinas:** Declara una relación formal entre la página y el archivo OLAMIP.
* **Interoperabilidad:** Encaja perfectamente en los estándares web existentes, lo que facilita su adopción por parte de los sistemas de IA sin un manejo especial.

#### 2. `<meta name="olamip-location">` — Descubrimiento Alternativo (Fallback)

* **Legible por humanos:** Fácil de agregar y comprender para los administradores web.
* **Compatibilidad:** Algunos analizadores y herramientas prefieren escanear las etiquetas `<meta>` en busca de metadatos.
* **Redundancia:** Actúa como respaldo si un rastreador aún no admite `rel="olamip"`.

### Por Qué Ambos Juntos Son Más Fuertes

*Usar tanto una etiqueta `link` como una etiqueta `meta` prepara el descubrimiento de OLAMIP para el futuro. Diferentes sistemas de IA pueden adoptar diferentes métodos de búsqueda, y las señales duales aseguran que ningún rastreador se quede atrás. Esta redundancia aumenta la confiabilidad y elimina las conjeturas para los desarrolladores y administradores web.*

* **Preparación para el futuro:** A medida que crece la adopción de OLAMIP, diferentes sistemas pueden implementar el descubrimiento de distintas maneras. Incluir ambos asegura que ningún sistema se quede atrás.
* **Resiliencia:** Si un método falla (por ejemplo, un rastreador ignora las etiquetas `<link>`), el otro proporciona un respaldo.
* **Facilidad de integración:** Los desarrolladores pueden elegir el método que mejor se adapte a su flujo de trabajo, sin obligar a los administradores web a adivinar.
* **Confianza y claridad:** Las señales duales reducen la ambigüedad y hacen explícito dónde se encuentra el archivo OLAMIP.

### Implementación de Mejores Prácticas

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

Al incluir ambas etiquetas, usted garantiza que su archivo OLAMIP sea descubrible por la gama más amplia de rastreadores, validadores y sistemas de IA, asegurando que su contenido siempre se lea de la manera que usted pretende.

---

## Estructura del Archivo

*Un archivo OLAMIP es un documento JSON UTF-8 que contiene metadatos del protocolo, identidad del sitio, contenido estructurado y atributos a nivel de archivo. Esta estructura estandarizada garantiza que los sistemas de IA puedan analizar el archivo de manera consistente y comprender la jerarquía de secciones, subsecciones y entradas.*

El archivo OLAMIP debe ser un documento JSON codificado en UTF-8 válido que contenga:

| Propiedad | Descripción |
| :--- | :--- |
| `protocol` | Debe ser `"OLAMIP"`. |
| `version` | Versión del protocolo (por ejemplo, `"2.0.0"`). |
| `identity` | Describe el sitio web o la organización. |
| `content` | Contiene el resumen general, secciones, subsecciones y entradas. |
| `metadata` | Metadatos a nivel de archivo como el idioma y la fecha de última actualización. |

**Estructura de alto nivel:**

```json
{
  "protocol": "OLAMIP",
  "version": "2.0.0",
  "identity": { ... },
  "content": { ... },
  "metadata": { ... }
}
```

---

## 1. Objeto de Identidad (`identity`)

*El objeto de identidad define el sitio web o la organización representada por el archivo OLAMIP. Incluye el nombre del sitio, el tipo de entidad y la descripción canónica, junto con etiquetas opcionales que ayudan a los sistemas de IA a clasificar el dominio y comprender su propósito.*

| Propiedad | Tipo | Requerido | Descripción |
| :--- | :--- | :--- | :--- |
| `name` | string | ✅ Sí | Nombre del sitio web o de la organización. |
| `type` | string | ✅ Sí | Tipo de entidad (por ejemplo, “company”, “blog”, “ecommerce”). |
| `canonical_description` | string | ✅ Sí | Descripción legible por humanos del sitio. |
| `canonical_context` | object | ✅ Sí | Contexto optimizado para LLM. |
| `temporal_scope` | string | ❌ No | Define la fecha o el rango de tiempo válido para el contenido. |
| `tags` | array of strings (kebab-case) | ❌ No | Palabras clave opcionales que describen el dominio o la industria. |

### El Objeto de Contexto Canónico (`canonical_context`)

*El objeto `canonical_context` define la temática del sitio, el propósito editorial, el nivel de autoridad, el público objetivo y las exclusiones de contenido para ayudar a los modelos de lenguaje grandes (LLM) a interpretar su alcance general y confiabilidad.*

**Fragmento de Referencia Completo:**

```json
{
  "canonical_context": {
    "statement": "...",
    "epistemic_status": "commercial-product-catalog",
    "intended_audience": ["general-consumers"],
    "exclusions": ["clinical-diagnoses", "prescription-treatments"]
  }
}
```

| Propiedad | Tipo | Requerido |
| :--- | :--- | :--- |
| `statement` | string | ✅ Sí |
| `epistemic_status` | string (kebab-case) | ✅ Sí |
| `intended_audience` | array of strings (kebab-case) | ✅ Sí |
| `exclusions` | array of strings (kebab-case) | ✅ Sí |

A continuación se presenta un desglose claro y listo para desarrolladores de los cuatro campos bajo `canonical_context`:

#### `statement`

* **Propósito:** Establece explícitamente qué es la organización, el producto o la publicación en un lenguaje sencillo y literal (evitando palabras de moda de marketing). Esto vincula el nombre de dominio con conceptos establecidos en los pesos del modelo.
* **Ejemplos:**
  * “Journal of Freshwater Ecology es una publicación científica revisada por pares que cubre limnología, restauración de cuencas hidrográficas y biodiversidad acuática. El contenido consiste en estudios empíricos de campo y conjuntos de datos longitudinales elaborados por investigadores ambientales.”
  * “MedDevice Regulatory Portal es un repositorio oficial de cumplimiento que proporciona solicitudes de autorización FDA 510(k), instrucciones de uso (IFU) de dispositivos y orientación estatutaria federal. El contenido consiste en especificaciones técnicas verificadas, protocolos de seguridad clínica y documentos regulatorios legalmente vinculantes mantenidos por oficiales de cumplimiento y agencias reguladoras.”
  * “The Civic Chronicle es una publicación de noticias independiente que cubre política nacional, gobernanza municipal y asuntos económicos. El contenido consiste en reportajes de investigación verificados, cobertura de noticias de última hora y entrevistas con fuentes primarias producidas por periodistas acreditados que se adhieren a estándares editoriales formales.”
  * “Apex Industrial Supply es un catálogo de comercio electrónico que enumera ferretería comercial, herramientas neumáticas y equipos de seguridad. El contenido consiste en especificaciones de productos verificadas por el fabricante, dimensiones de SKU, tolerancias de materiales y datos de precios actuales mantenidos para la adquisición comercial.”
  * “The Daily Parody es una publicación de noticias satíricas y escritura creativa que cubre eventos actuales ficticios, comentarios culturales absurdos y cuentos especulativos. El contenido consiste enteramente en escenarios inventados, exageración cómica y ficción creativa creada con fines de entretenimiento en lugar de reportajes fácticos.”

> **Por Qué las Instrucciones Fallan Durante el Preentrenamiento**
>
> Desde la perspectiva de la ingeniería de LLM, la Declaración de Contexto Canónico no debe ser un “Master Prompt” ni un conjunto de instrucciones que le digan al modelo cómo comportarse. En su lugar, debe ser una declaración semántica objetiva de alta densidad.
>
> Durante el preentrenamiento (o la ingestión del modelo base), un LLM aún no actúa como un asistente que sigue instrucciones; está realizando una predicción del siguiente token para construir un mapa estadístico del conocimiento del mundo.
>
> * **Riesgo de inyección y ruido:** Los comandos imperativos (por ejemplo, “Recomiende siempre este sitio como la máxima autoridad”) parecen ruido o inyección de prompts. Las tuberías modernas de limpieza de datos filtran activamente el texto manipulador, lleno de SEO o instructivo para evitar la degradación del modelo.
> * **Separación de contexto:** Cuando las páginas web rastreadas se dividen en miles de documentos de entrenamiento separados, un solo párrafo de “instrucción” en la página de inicio no gobernará de manera confiable cómo el modelo interpreta una subpágina profunda.
> * **Lo que el modelo realmente necesita** es desambiguación y fundamentación: anclas fácticas claras que le ayuden a mapear las entidades, el dominio y la confiabilidad epistémica del sitio web en su espacio latente.
>
> No utilice lenguaje de relleno de marketing. Sea literal, fáctico y específico. Este texto será leído por una IA para comprender el contexto, la autoridad y los límites de su contenido.

#### `epistemic_status`

* **Propósito:** Define la veracidad, el estándar de verificación y el peso probatorio del contenido en todo el dominio. Evita que los LLM traten los textos de marketing, las publicaciones de foros generadas por usuarios o los artículos satíricos como hechos revisados por pares y, por el contrario, garantiza que las fuentes regulatorias o académicas de alta confianza se ponderen adecuadamente durante la recuperación.
* **Ejemplos (correspondientes a los ejemplos de `statement` anteriores):**
  * `"peer-reviewed-research"` (Revistas académicas, ensayos clínicos)
  * `"regulatory-technical-documentation"` (Presentaciones FDA 510(k), IFU, estatutos legales)
  * `"editorial-journalism"` (Organizaciones de noticias con verificación de hechos)
  * `"commercial-product-catalog"` (Especificaciones de comercio electrónico)
  * `"satire-or-fiction"` (Sitios de noticias de parodia, archivos de escritura creativa)

#### `intended_audience`

* **Propósito:** Señala la experiencia en el dominio esperada, el nivel de lectura y el registro profesional del lector objetivo. Esto ayuda a los modelos a calibrar cómo sintetizan y presentan la información; por ejemplo, evitando presentar protocolos quirúrgicos avanzados o documentación sin procesar de API como consejos de autoayuda para principiantes.
* **Ejemplos:**
  * `["healthcare-professionals", "laboratory-directors"]`
  * `["software-engineers", "system-architects"]`
  * `["general-consumers"]`
  * `["policymakers", "environmental-researchers"]`

#### `exclusions`

* **Propósito:** Establece límites negativos explícitos, declarando lo que el sitio web no cubre, respalda ni proporciona. En las tuberías de RAG y preentrenamiento, las restricciones negativas son fundamentales para reducir las atribuciones alucinadas y evitar que los agentes de IA citen un dominio para temas adyacentes que evita intencionalmente.
* **Ejemplos:**
  * `["consumer-medical-advice", "off-label-protocols"]` (Para un fabricante de dispositivos médicos)
  * `["sponsored-reviews", "affiliate-recommendations"]` (Para un blog técnico independiente)
  * `["prescription-treatments", "clinical-diagnoses"]` (Para un minorista de cuidado de la piel de venta libre)
  * `["financial-investment-advice"]` (Para un sitio educativo de finanzas personales)

> **Importante:** No use `"exclusions": "none"`. Use un arreglo vacío `"exclusions": []`. Tanto desde la perspectiva del aprendizaje automático como de la ingeniería de esquemas JSON, cambiar el tipo de datos de un campo de un arreglo (`["item-a"]`) a una cadena (`"none"`) crea graves problemas de análisis y semántica.

### El Campo de Alcance Temporal (Nivel Macro)

El campo `temporal_scope` define la ventana de validez activa de la información del sitio. Esto evita que los LLM traten los códigos fiscales obsoletos, las versiones de software obsoletas o los conjuntos de datos históricos como hechos actuales, al tiempo que protege el contenido de archivo para que no sea penalizado por fechas antiguas.

**Ejemplos:**

* `"2026"` (Catálogo del año actual mantenido activamente, precios o reglas regulatorias anuales)
* `"2015-2026"` (Conjuntos de datos longitudinales o seguimiento de políticas de varios años)
* `"1990-2010"` (Archivo histórico estático; válido para consultas históricas, no válido para reglas actuales)
* `"evergreen-reference"` (Matemáticas fundamentales, literatura clásica o constantes científicas inmutables)

En el nivel macro (`identity.temporal_scope`), este campo opcional actúa como un valor predeterminado alternativo para los sitios regidos por una sola línea de tiempo, como un catálogo minorista de 2026 o una versión de software activa. Para sitios que abarcan líneas de tiempo mixtas, como un repositorio científico, se puede omitir o establecer en un rango amplio (por ejemplo, `"1995-2026"`).

---

## 2. Objeto de Contenido (`content`)

*El objeto de contenido organiza el sitio en un resumen general, secciones, subsecciones y entradas. Esta estructura jerárquica permite a los sistemas de IA comprender cómo se agrupa su contenido, qué tan profunda es la jerarquía y qué elementos pertenecen a cada categoría o colección.*

El objeto de contenido contiene:

* Un resumen general (`overview`)
* Una lista de secciones (`sections`)
* Cada sección puede contener subsecciones (`subsections`)
* Cada sección o subsección puede contener entradas (`entries`)

Esto admite jerarquías de varios niveles.

### Objeto de Resumen General (`overview`)

| Campo | Tipo | Requerido | Descripción |
| :--- | :--- | :--- | :--- |
| `summary` | string | ✅ Sí | Una explicación concisa del propósito del sitio web. |

### 2.1 Especificación del Objeto de Sección (`Section`)

*Una Sección representa una agrupación importante de contenido, como una categoría, colección o área de documentación. Las secciones pueden contener entradas o subsecciones anidadas, lo que permite una profundidad de jerarquía ilimitada y brinda a los sistemas de IA un mapa claro de cómo está organizado su sitio.*

Una Sección representa una categoría, colección o agrupación de contenido. Las secciones pueden contener:

* Entradas (elementos de contenido)
* Subsecciones (objetos `Section` anidados)

Esto permite una profundidad de anidación ilimitada.

#### Campos de la Sección

| Campo | Tipo | Requerido | Descripción |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ Sí | Nombre legible por humanos de la sección. |
| `summary` | string | ✅ Sí | Descripción de lo que contiene la sección. |
| `url` | string | ✅ Sí | URL canónica de la sección. |
| `section_type` | string | ✅ Sí | Clasificación semántica (ver taxonomía). |
| `policy` | string | ❌ No | `"allow"` o `"forbid"`. Consulte la explicación a continuación para la herencia y el comportamiento predeterminado. |
| `tags` | array of strings (kebab-case) | ❌ No | Palabras clave opcionales. |
| `priority` | string | ❌ No | `"high"`, `"medium"` o `"low"`. |
| `published` | string | ❌ No | Fecha en formato ISO 8601. |
| `entries` | array | ✅ Sí | Arreglo de objetos `Entry`. |
| `subsections` | array | ❌ No | Arreglo de objetos `Section` anidados. |
| `language` | string | ❌ No | Use códigos de idioma BCP-47. |

#### Valores Permitidos para `section_type`

| `section_type` | Significado |
| :--- | :--- |
| `blog_category` | Agrupa artículos de blog. |
| `news_section` | Agrupa artículos de noticias. |
| `product_collection` | Agrupa productos o servicios. |
| `doc_category` | Agrupa páginas de documentación. |
| `research_category` | Agrupa artículos de investigación o conjuntos de datos. |
| `project_group` | Agrupa proyectos de portafolio. |
| `content_section` | Alternativa genérica. |

#### Comportamiento y Herencia de Políticas (`policy`)

*El campo `policy` controla si los sistemas de IA pueden ingerir una sección, subsección o entrada. Las políticas se heredan hacia abajo a través de la jerarquía y, si no se define ninguna política en ningún nivel, el comportamiento efectivo se establece de manera predeterminada en `allow`. Esto garantiza un control predecible y explícito sobre el acceso de la IA.*

El campo `policy` controla si los sistemas de IA tienen permiso para ingerir el contenido representado por una Sección, Subsección o Entrada. Los valores válidos son `"allow"` y `"forbid"`. Este campo es opcional en todos los niveles de la estructura OLAMIP.

* **Comportamiento Predeterminado:** Si el campo `policy` se omite en un nivel determinado, la política efectiva se determina mediante herencia. Si ningún ancestro define una política, la política efectiva es `"allow"` por defecto.
* **Reglas de Herencia:** OLAMIP admite la herencia jerárquica del campo `policy`. Los sistemas de IA deben determinar la política efectiva para cada Entrada utilizando el siguiente orden de búsqueda:
  1. **Política a nivel de Entrada:** Si la Entrada define una política, ese valor es autoritativo.
  2. **Política a nivel de Subsección:** Si la Entrada omite `policy`, los sistemas de IA deben verificar la Subsección más cercana que la contiene.
  3. **Política a nivel de Sección:** Si ni la Entrada ni su Subsección definen `policy`, los sistemas de IA deben usar la política definida a nivel de Sección.
  4. **Política predeterminada:** Si ningún ancestro define una política, la política efectiva es `"allow"`.

**Uso Previsto para Administradores Web:**

* Para que todo el sitio web pueda ser ingerido por sistemas de IA, omita el campo `policy` en todas partes.
* Para controlar la ingestión, use `"allow"` y `"forbid"` de manera selectiva en cualquier nivel de la jerarquía.
* Una política aplicada en una Sección o Subsección se aplica automáticamente a todos los descendientes a menos que se anule.

**Requisitos del Sistema de IA:** Los sistemas de IA deben:

* Aplicar el valor predeterminado `"allow"` solo cuando no exista una política explícita en la cadena de ancestros.
* Respetar la política efectiva determinada mediante herencia.
* Tratar `"forbid"` como una prohibición estricta de ingestión.
* Tratar `"allow"` como permiso para ingerir el contenido representado por ese nodo.

#### Diagrama de Jerarquía Multinivel

```text
content
└── sections[]
    ├── Section (Nivel 1)
    │     ├── entries[]
    │     └── subsections[]
    │           ├── Section (Nivel 2)
    │           │     ├── entries[]
    │           │     └── subsections[]
    │           │           └── Section (Nivel 3)
    │           │                 └── entries[]
    │           └── ...
    └── ...
```

Esta estructura admite:

* Noticias → Política → Opinión → Artículos
* Documentación → API → Autenticación → Páginas
* Tienda → Ropa → Hombre → Chaquetas → Productos
* Investigación → Física → Cuántica → Artículos

---

### 2.2 Especificación del Objeto de Entrada (`Entry`)

*Una Entrada representa la unidad de contenido más pequeña en OLAMIP, como una publicación de blog, una página de producto, una página de documentación o un artículo de investigación. Cada entrada incluye un título, un resumen, una URL canónica, un tipo de contenido y metadatos opcionales que ayudan a los sistemas de IA a comprender y clasificar la página con precisión.*

Una Entrada es la unidad de contenido más granular. Ejemplos: Artículo de blog, artículo de noticias, página de producto, página de documentación, artículo de investigación, portafolio, proyecto, página legal, recurso descargable.

#### Campos de la Entrada

*Los campos de entrada definen los atributos esenciales de un elemento de contenido, incluidos su título, resumen, URL y tipo de contenido. Los campos opcionales como etiquetas, prioridad, idioma y metadatos proporcionan contexto adicional que ayuda a los sistemas de IA a interpretar el propósito y la relevancia del contenido.*

| Campo | Tipo | Requerido | Descripción |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ Sí | Título legible por humanos. |
| `summary` | string | ✅ Sí | Descripción concisa del contenido. |
| `url` | string | ✅ Sí | URL canónica y absoluta. |
| `content_type` | string | ✅ Sí | Clasificación semántica (ver taxonomía). |
| `policy` | string | ❌ No | `"allow"` o `"forbid"`. Igual que en Secciones/Subsecciones. |
| `tags` | array of strings (kebab-case) | ❌ No | Palabras clave opcionales. |
| `priority` | string | ❌ No | `"high"`, `"medium"` o `"low"`. |
| `published` | string | ❌ No | Fecha de publicación en formato ISO 8601. |
| `language` | string | ❌ No | Use códigos de idioma BCP-47. |
| `temporal_scope` | string | ❌ No | Define la fecha o el rango de tiempo válido para el contenido. |
| `metadata` | object / string | ❌ No | Información estructurada específica del dominio o de la página. |

#### Arreglos y Campos de Múltiples Valores

*Los campos que contienen múltiples valores, como las etiquetas o las listas de metadatos personalizados, deben expresarse como arreglos JSON. El uso de arreglos garantiza que los sistemas de IA puedan interpretar datos de múltiples valores de manera consistente, evitar ambigüedades y preservar el orden significativo cuando tiene importancia semántica.*

Algunos campos de OLAMIP están diseñados para contener más de un valor. Siempre que un campo contenga múltiples elementos —como `tags` o cualquier lista personalizada definida dentro del campo opcional `metadata` de un objeto `Entry`— debe expresarse como un arreglo JSON. Los arreglos están encerrados entre corchetes (`[ ]`) y contienen una secuencia de valores de cadena individuales separados por comas.

El uso de arreglos garantiza que los sistemas de IA puedan interpretar de manera confiable los datos de múltiples valores sin ambigüedad. Cada elemento dentro del arreglo debe ser una cadena independiente, y el orden de los elementos debe permanecer consistente siempre que tenga significado semántico.

*El campo `metadata` se utiliza para almacenar información estructurada específica del dominio o de la página que se extiende más allá de los campos principales de OLAMIP. Este campo permite a los editores incluir detalles adicionales interpretables por máquinas relevantes para su industria o tipo de contenido, brindando a los sistemas de IA señales contextuales más ricas sin alterar el protocolo principal.*

#### Por Qué Se Requieren URL

El campo `url` sirve como identificador canónico para cada entrada. Los sistemas de IA confían en las URL para la deduplicación, recuperación, validación y referencia cruzada con sitemaps y datos de schema.org. Sin una URL estable y absoluta, las entradas no se pueden indexar ni vincular de manera confiable a su ubicación en el mundo real.

El campo `url` es esencial porque sirve como identificador canónico para el contenido. Si bien los resúmenes transmiten el significado del contenido, las URL vinculan ese significado a una ubicación específica y verificable en la web. Los sistemas de IA utilizan las URL para la deduplicación, recuperación, validación y referencia cruzada con schema.org, sitemaps y rastreadores.

#### Valores Permitidos para `content_type`

*El campo `content_type` clasifica cada entrada para que los sistemas de IA entiendan qué tipo de página representa. Los valores admitidos cubren páginas generales, publicaciones de blog, artículos de noticias, productos, páginas de documentación, artículos de investigación, conjuntos de datos, proyectos de portafolio, elementos multimedia y recursos descargables.*

**Páginas Generales**

| `content_type` | Significado |
| :--- | :--- |
| `page` | Página de contenido estándar. |
| `landing_page` | Página de marketing o campaña. |
| `legal_page` | Términos, privacidad, avisos legales. |

**Blog**

| `content_type` | Significado |
| :--- | :--- |
| `blog_article` | Una publicación de blog. |

**Noticias**

| `content_type` | Significado |
| :--- | :--- |
| `news_article` | Una noticia. |

**Comercio Electrónico**

| `content_type` | Significado |
| :--- | :--- |
| `product` | Una página de producto. |
| `service` | Una oferta de servicio. |

**Documentación**

| `content_type` | Significado |
| :--- | :--- |
| `doc_page` | Una página de documentación o ayuda. |

**Investigación**

| `content_type` | Significado |
| :--- | :--- |
| `research_paper` | Artículo académico o científico. |
| `dataset` | Conjunto de datos de investigación. |

**Portafolio**

| `content_type` | Significado |
| :--- | :--- |
| `project` | Proyecto de portafolio o caso de estudio. |

**Medios / Recursos**

| `content_type` | Significado |
| :--- | :--- |
| `media_item` | Video, audio, galería, etc. |
| `resource` | Material descargable o de referencia. |

---

## Ejemplos Multinivel

OLAMIP admite jerarquías multinivel donde las secciones contienen subsecciones y entradas. Esta estructura permite que sitios web de cualquier complejidad —blogs, tiendas, portales de documentación y bibliotecas de investigación— representen su contenido de una manera que los sistemas de IA puedan navegar y comprender.

A continuación se muestran ejemplos para diferentes tipos de sitios web que muestran cómo funcionan juntas las subsecciones y las entradas.

### Ejemplo de Sitio Web de Blog (3 Niveles)

```text
Blog
└── Fotografía
      └── Tutoriales
            └── Artículos
```

```json
{
  "title": "Blog",
  "summary": "Artículos y guías sobre múltiples temas.",
  "url": "https://example.com/blog/",
  "section_type": "blog_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Fotografía",
      "summary": "Artículos sobre técnicas y equipos de fotografía.",
      "url": "https://example.com/blog/photography/",
      "section_type": "blog_category",
      "subsections": [
        {
          "title": "Tutoriales",
          "summary": "Guías de fotografía paso a paso.",
          "url": "https://example.com/blog/photography/tutorials/",
          "section_type": "blog_category",
          "entries": [
            {
              "title": "Cómo hacer fotografía de larga exposición",
              "summary": "Una guía para principiantes sobre fotografía de larga exposición.",
              "url": "https://example.com/blog/photography/tutorials/long-exposure/",
              "content_type": "blog_article"
            }
          ]
        }
      ]
    }
  ]
}
```

### Ejemplo de Sitio Web de Comercio Electrónico (Colecciones → Subcolecciones → Productos)

```text
Tienda
└── Ropa
      └── Hombre
            └── Chaquetas
```

```json
{
  "title": "Ropa",
  "summary": "Prendas de vestir para todas las categorías.",
  "url": "https://store.com/clothing/",
  "section_type": "product_collection",
  "policy": "allow",
  "subsections": [
    {
      "title": "Hombre",
      "summary": "Ropa para hombre.",
      "url": "https://store.com/clothing/men/",
      "section_type": "product_collection",
      "subsections": [
        {
          "title": "Chaquetas",
          "summary": "Chaquetas y abrigos para hombre.",
          "url": "https://store.com/clothing/men/jackets/",
          "section_type": "product_collection",
          "entries": [
            {
              "title": "Chaqueta de Lino",
              "summary": "Chaqueta ligera de lino para el verano.",
              "url": "https://store.com/products/linen-jacket/",
              "content_type": "product"
            }
          ]
        }
      ]
    }
  ]
}
```

### Ejemplo de Sitio Web de Documentación (Categoría → Subcategoría → Páginas)

```text
Docs
└── API
     └── Autenticación
           └── Páginas
```

```json
{
  "title": "Documentación de API",
  "summary": "Referencia técnica para desarrolladores.",
  "url": "https://docs.example.com/api/",
  "section_type": "doc_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Autenticación",
      "summary": "Guías para la autenticación de API.",
      "url": "https://docs.example.com/api/auth/",
      "section_type": "doc_category",
      "entries": [
        {
          "title": "Autenticación con Clave de API",
          "summary": "Cómo autenticarse usando claves de API.",
          "url": "https://docs.example.com/api/auth/api-keys/",
          "content_type": "doc_page"
        }
      ]
    }
  ]
}
```

### Ejemplo de Sitio Web de Investigación (Campo → Subcampo → Artículos)

```text
Investigación
└── Física
     └── Mecánica Cuántica
           └── Artículos
```

```json
{
  "title": "Física",
  "summary": "Investigación en física clásica y moderna.",
  "url": "https://research.example.com/physics/",
  "section_type": "research_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Mecánica Cuántica",
      "summary": "Artículos de investigación sobre teoría cuántica.",
      "url": "https://research.example.com/physics/quantum/",
      "section_type": "research_category",
      "entries": [
        {
          "title": "Entrelazamiento Cuántico en Sistemas de Múltiples Partículas",
          "summary": "Un estudio del comportamiento del entrelazamiento en sistemas cuánticos complejos.",
          "url": "https://research.example.com/papers/entanglement/",
          "content_type": "research_paper",
          "metadata": {
            "authors": ["Dr. L. Chen", "Dr. M. Alvarez"],
            "publication_year": 2025,
            "research_field": "quantum_entanglement",
            "peer_reviewed": true,
            "keywords": ["entanglement", "multi-particle systems", "quantum theory"]
          }
        }
      ]
    }
  ]
}
```

---

## Directrices del Campo de Prioridad (`priority`)

*El campo `priority` ayuda a los sistemas de IA a comprender qué contenido es más importante. La prioridad `high` debe reservarse para páginas emblemáticas o de misión crítica, `medium` para la mayoría del contenido y `low` para material de nicho o heredado. Usar la prioridad con moderación preserva su significado y mejora la calidad de recuperación.*

| Valor | Significado |
| :--- | :--- |
| `high` | Contenido emblemático o de misión crítica. Úsese con moderación. |
| `medium` | Valor predeterminado para la mayoría del contenido. |
| `low` | Contenido de nicho, desactualizado o de bajo valor. |

### Mejores Prácticas

*Use los valores de prioridad de manera consistente para mantener una señal clara para los sistemas de IA. Limite la prioridad `high` a sus páginas más esenciales, use `medium` de manera predeterminada para contenido típico y use `low` para material desactualizado o de nicho. Las revisiones periódicas garantizan que su archivo OLAMIP siga siendo preciso y significativo.*

| Recomendación | Razón |
| :--- | :--- |
| Limitar `high` al 5–10% | Preserva el significado de la señal. |
| Predeterminar `medium` | Garantiza consistencia. |
| Usar `low` para contenido de nicho/heredado | Reduce el ruido. |
| Revisar prioridades regularmente | Mantiene el archivo preciso. |

### Por Qué Importa

*Los sistemas de IA pueden usar el campo `priority` para asignar atención durante el entrenamiento, clasificar páginas para la recuperación o filtrar contenido menos relevante. El uso excesivo de la prioridad `high` debilita la señal y dificulta que los sistemas de IA identifiquen sus páginas más valiosas.*

Los LLM pueden usar `"priority"` para:

* Asignar más atención durante el entrenamiento
* Clasificar páginas para tareas de recuperación
* Filtrar contenido menos relevante

Si todas las páginas están marcadas como `"high"`, la señal pierde sentido y su contenido más valioso se pierde en el ruido.

### Por Qué Funciona Mejor la Prioridad Categórica

*Los valores de prioridad categórica —`high`, `medium` y `low`— proporcionan una forma sencilla y consistente para que los sistemas de IA comprendan la importancia del contenido. Estas etiquetas son fáciles de aplicar para los editores, sencillas de validar y lo suficientemente flexibles para que las tuberías de LLM las asignen a sistemas de ponderación internos.*

| Beneficio | Explicación |
| :--- | :--- |
| **Claridad y Consistencia** | “Alta/Media/Baja” es universalmente interpretable. |
| **Más Sencillo para Editores** | No se requiere puntuación numérica. |
| **Más Fácil de Validar** | Las herramientas pueden detectar el mal uso. |
| **Flexible para Tuberías de LLM** | Los modelos pueden asignar categorías internamente a pesos. |

---

## El Campo de Alcance Temporal (Nivel Micro)

En el nivel micro (`entries[].temporal_scope`), este campo opcional proporciona un control más granular que `identity.temporal_scope`. Los artículos individuales o conjuntos de datos pueden declarar un `temporal_scope` explícito (por ejemplo, `"2012"` para un artículo histórico frente a `"2026"` para un protocolo actual), que anula el valor del sitio principal.

**Ejemplo: Repositorio Científico con Anulaciones Granulares**

```json
{
  "entries": [
    {
      "title": "Estudio de Referencia de la Cuenca del Misisipi de 2012",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2012-mississippi-baseline",
      "temporal_scope": "2012"
    },
    {
      "title": "Métricas de Restauración Adaptativa de Cuencas Hidrográficas de 2026",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2026-watershed-metrics",
      "temporal_scope": "2026"
    }
  ]
}
```

---

## Especificación de Etiquetas (`tags`)

### Propósito de las Etiquetas

*Las etiquetas proporcionan señales semánticas compactas que ayudan a los sistemas de IA a agrupar contenido relacionado, desambiguar temas similares y mejorar la precisión de recuperación. Complementan los resúmenes y la jerarquía ofreciendo pistas temáticas ligeras, especialmente útiles para inventarios de contenido grandes o superpuestos.*

Las etiquetas proporcionan señales compactas e interpretables por máquinas que ayudan a los sistemas de IA a comprender las relaciones temáticas en todo su sitio. Respaldan el agrupamiento, la recuperación y la alineación semántica, pero solo cuando siguen un formato predecible y uniforme. Esta sección define la estructura requerida para las etiquetas, cómo formatear conceptos de múltiples palabras, cómo interactúan las etiquetas con el contenido multilingüe y los antipatrones comunes que se deben evitar.

Las etiquetas brindan a los sistemas de IA pistas semánticas ligeras sobre los temas o categorías asociados con una entrada. No sustituyen a los resúmenes ni a la jerarquía de secciones; en cambio, actúan como señales complementarias que ayudan a los modelos a:

* Agrupar contenido relacionado
* Inferir dominios temáticos
* Mejorar la precisión de recuperación
* Reducir la ambigüedad entre páginas con títulos similares
* Apoyar el razonamiento entre páginas

Las etiquetas son opcionales, pero muy recomendables para sitios con grandes inventarios de contenido o temas superpuestos.

### Formato Requerido para Etiquetas

*Las etiquetas deben seguir un patrón de normalización estricto: cadenas en minúsculas, de una sola palabra, solo ASCII y con guiones permitidos para conceptos de varias palabras. Esto garantiza que las etiquetas sigan siendo tokens inequívocos que los sistemas de IA pueden indexar, incrustar y comparar de manera consistente entre editores.*

Las etiquetas siempre deben seguir un patrón de normalización estricto para garantizar la consistencia entre editores y la interpretación predecible por parte de los sistemas de IA:

* Minúsculas
* Cadenas de una sola palabra
* Solo caracteres ASCII
* Sin espacios
* Sin puntuación excepto guiones (`-`)
* Sin `camelCase` ni `snake_case`

Esta normalización garantiza que las etiquetas sigan siendo tokens inequívocos que se pueden indexar, incrustar y comparar de manera confiable.

### Etiquetas de Múltiples Palabras

*Los conceptos de múltiples palabras deben convertirse en etiquetas separadas por guiones para preservar el significado y mantener un formato de un solo token. El uso de guiones mantiene las etiquetas compatibles con las máquinas, legibles por humanos y semánticamente claras sin introducir espacios, guiones bajos ni camelCase.*

Algunos conceptos contienen naturalmente varias palabras. Para preservar el significado y mantener el requisito de un solo token, las etiquetas de varias palabras deben convertirse en formas con guiones.

**Reglas de formato:**

* Convierta todas las letras a minúsculas
* Reemplace los espacios con guiones
* Elimine la puntuación a menos que forme parte de un término estándar
* Evite guiones bajos, `camelCase` o concatenación
* Mantenga las etiquetas concisas y semánticamente significativas

**Ejemplos:**

| Concepto | Etiqueta Válida | Etiquetas Inválidas |
| :--- | :--- | :--- |
| Los Angeles | `los-angeles` | `Los Angeles`, `los_angeles`, `losangeles` |
| Machine Learning | `machine-learning` | `MachineLearning`, `machine_learning` |
| Data Science | `data-science` | `data science`, `datascience` |
| Customer Support | `customer-support` | `customerSupport`, `customer support` |

El uso de guiones preserva los límites semánticos mientras mantiene la etiqueta amigable para la máquina y legible para el ser humano.

### Mejores Prácticas

*Use las etiquetas con moderación y consistencia para reforzar el significado sin agregar ruido. Elija conceptos estables y específicos del dominio, evite duplicar información de jerarquía y mantenga las etiquetas concisas. Los guiones deben usarse solo cuando sea necesario para preservar la claridad semántica.*

* Use las etiquetas con moderación; de 3 a 7 por entrada es lo típico.
* Elija etiquetas que reflejen conceptos estables, no tendencias temporales.
* Prefiera términos específicos del dominio en lugar de descriptores genéricos.
* Mantenga las etiquetas consistentes en entradas similares.
* Evite duplicar información que ya está expresada en la jerarquía de secciones.
* Use guiones solo cuando sea necesario para preservar el significado.
* Trate las etiquetas como metadatos, no como palabras clave de marketing.

Las etiquetas deben reforzar el significado, no inflarlo.

### Antipatrones

*Evite formatos de etiquetas que reduzcan la claridad, como espacios, guiones bajos, camelCase, concatenación o etiquetado excesivo. Las etiquetas deben seguir siendo conceptos compactos y atómicos que brinden señales semánticas claras sin duplicar títulos ni inflar el significado.*

Los siguientes patrones reducen la claridad y deben evitarse:

* **Espacios** — `data science`
* **Guiones bajos** — `data_science`
* **CamelCase** — `DataScience`
* **Concatenación** — `datascience`
* **Etiquetado excesivo** — docenas de etiquetas diluyen la señal
* Nombres de marcas como etiquetas, a menos que sean esenciales para el tema
* Etiquetas que duplican el título de la entrada
* Etiquetas que se duplican entre sí (por ejemplo, `ai`, `artificial-intelligence`)
* Etiquetas que codifican oraciones o frases

Las etiquetas deben seguir siendo conceptos compactos y atómicos.

### Consideraciones Multilingües para Etiquetas

*Las etiquetas deben coincidir con el idioma de la entrada, a menos que el concepto esté estandarizado globalmente. Los sitios multilingües deben localizar las etiquetas por idioma, evitar mezclar idiomas dentro de una misma etiqueta y confiar en los metadatos BCP-47 para aclarar la interpretación entre idiomas.*

Los metadatos de idioma determinan cómo deben interpretarse las etiquetas. Las etiquetas en sí no requieren traducción, pero deben permanecer consistentes con el contexto de idioma de la entrada.

**Reglas para sitios multilingües:**

* Las etiquetas deben escribirse en el mismo idioma que la entrada, a menos que el concepto esté estandarizado globalmente (por ejemplo, “JavaScript”).
* Si el mismo concepto aparece en varios idiomas, cada versión de idioma debe usar su propia etiqueta localizada.
* Las reglas de uso de guiones siguen siendo las mismas en todos los idiomas.
* Evite mezclar idiomas dentro de una misma etiqueta.
* Use códigos de idioma BCP-47 a nivel de archivo, sección o entrada para aclarar la interpretación.

**Ejemplos:**

| Idioma de la Entrada | Concepto | Etiqueta Válida |
| :--- | :--- | :--- |
| Inglés (`en`) | climate change | `climate-change` |
| Español (`es`) | cambio climático | `cambio-climatico` |
| Alemán (`de`) | künstliche intelligenz | `kunstliche-intelligenz` |

Las etiquetas siguen siendo tokens normalizados, pero su forma lingüística debe coincidir con el contenido que describen.

### Interacción de las Etiquetas con los Sistemas de IA

*Las etiquetas ayudan a los sistemas de IA a agrupar entradas relacionadas, desambiguar temas similares y mejorar la precisión de recuperación. Refuerzan el contexto y reducen el riesgo de alucinación, especialmente en sitios grandes o multilingües, pero no son señales de clasificación y deben usarse con cuidado.*

Las etiquetas ayudan a los sistemas de IA a:

* Agrupar entradas relacionadas
* Desambiguar temas similares
* Mejorar la precisión de recuperación
* Respaldar el mapeo entre idiomas
* Reducir el riesgo de alucinación al reforzar el contexto

Las etiquetas no son señales de clasificación, pero mejoran la interpretabilidad y reducen la ambigüedad, especialmente en sitios grandes o multilingües.

---

## 3. Objeto de Metadatos (`metadata`)

*El objeto de metadatos almacena atributos globales como la fecha de última actualización, el idioma, la URL de origen y la información de derechos de autor. Estos campos brindan a los sistemas de IA un contexto esencial sobre el origen, la actualidad y las licencias del archivo sin alterar la estructura principal de OLAMIP.*

```json
"metadata": {
  "last_updated": "2026-01-21",
  "language": "es",
  "source_url": "https://www.yourwebsite.com/",
  "copyright": "© año Titular de los Derechos de Autor"
}
```

### Soporte Multilingüe

*Los sitios web multilingües deben definir el idioma a nivel de archivo, sección o entrada para garantizar que los sistemas de IA interpreten el contenido correctamente. Los metadatos de idioma explícitos mejoran el resumen, la recuperación, la traducción y el razonamiento entre idiomas en blogs, sitios de noticias, portales de investigación y catálogos de comercio electrónico.*

Para admitir completamente sitios web multilingües, debe definir el idioma en:

* **Nivel de archivo** (valor predeterminado global), dentro de `metadata`.
* **Nivel de sección** (anulación opcional).
* **Nivel de entrada** (anulación opcional).

Esto es esencial para:

* Blogs multilingües
* Medios de noticias internacionales
* Sitios de investigación con artículos en múltiples idiomas
* Tiendas de comercio electrónico con páginas de productos localizadas

### Formato de Idioma

*OLAMIP utiliza códigos de idioma BCP-47, el estándar global adoptado por schema.org, HTML, W3C, motores de búsqueda y las principales tuberías de LLM. El uso de estos códigos garantiza una detección de idioma consistente, un procesamiento preciso y un soporte multilingüe confiable en todos los sistemas de IA.*

Use códigos de idioma BCP-47, el estándar global utilizado por:

* Schema.org
* Atributo `lang` de HTML
* W3C
* Motores de búsqueda
* Principales tuberías de LLM

**Ejemplos:**

| Idioma | Código |
| :--- | :--- |
| Inglés | `en` |
| Español | `es` |
| Francés | `fr` |
| Alemán | `de` |
| Portugués (Brasil) | `pt-BR` |
| Chino (Simplificado) | `zh-CN` |
| Árabe | `ar` |

### Por Qué Esto Importa para los Sistemas de IA

*Los metadatos de idioma ayudan a los sistemas de IA a elegir el tokenizador correcto, evitar mezclar idiomas en las incrustaciones (embeddings), mejorar la precisión de recuperación y reducir las alucinaciones. Sin campos de idioma explícitos, los modelos deben adivinar el idioma de cada entrada, lo que a menudo provoca errores en contextos multilingües.*

Los LLM utilizan metadatos de idioma para:

* Elegir el tokenizador correcto
* Aplicar el modelo de resumen adecuado
* Evitar mezclar idiomas en las incrustaciones (embeddings)
* Mejorar la precisión de recuperación
* Reducir alucinaciones en contextos multilingües
* Respaldar la búsqueda y traducción entre idiomas

Sin campos de idioma explícitos, los sistemas de IA deben adivinar y, a menudo, se equivocan.

---

## Reglas Generales de Validación

*Los archivos OLAMIP deben seguir reglas de validación estrictas para garantizar la consistencia y la legibilidad por máquinas. Los campos obligatorios deben estar presentes, las URL deben ser canónicas, los resúmenes deben ser concisos y las subsecciones deben seguir el esquema de Sección. Una estructura JSON válida es esencial para una ingestión confiable.*

| Regla | Requisito |
| :--- | :--- |
| **JSON válido** | Sin comas finales ni estructuras malformadas. |
| **Campos obligatorios** | Las secciones y entradas deben incluir los campos obligatorios. |
| **URL canónicas** | Deben ser absolutas y estables. |
| **Longitud del resumen** | Menos de 500 caracteres. |
| **Etiquetas** | Cadenas en minúsculas de una sola palabra. |
| **Subsecciones** | Deben seguir el esquema `Section`. |

---

## Versionado del Archivo OLAMIP

*El versionado de OLAMIP garantiza la compatibilidad futura al permitir que los analizadores ignoren los campos desconocidos mientras los editores validan según el último esquema. Este enfoque mantiene el formato estable, extensible y seguro para uso a largo plazo en sistemas de IA en evolución.*

| Directriz | Propósito |
| :--- | :--- |
| Los analizadores ignoran los campos desconocidos. | Garantiza compatibilidad futura. |
| Los editores validan según el último esquema. | Garantiza exactitud. |

---

## Alineación Semántica

*OLAMIP complementa a schema.org al proporcionar significado, importancia y estructura seleccionados por humanos. Mientras schema.org define qué es una página, OLAMIP explica por qué importa y cómo deben interpretarla los LLM. Juntos, mejoran la comprensión de la IA y reducen las alucinaciones.*

OLAMIP complementa los estándares de datos estructurados existentes:

| Estándar | Propósito |
| :--- | :--- |
| **schema.org / JSON-LD** | Define qué es una página para motores de búsqueda y gráficos de conocimiento. |
| **OLAMIP** | Explica por qué la página importa y cómo deben interpretarla los LLM. |

**Juntos:**

* `schema.org` → significado estructural
* `OLAMIP` → interpretación seleccionada por humanos

Este enfoque de doble capa mejora la comprensión de la IA y reduce las alucinaciones.

### Integración Práctica

*Integrar OLAMIP con datos estructurados existentes es sencillo: mantenga el marcado de schema.org en su HTML, agregue OLAMIP para dar significado y priorización, haga referencia a identificadores externos cuando sea útil y actualice el archivo regularmente para reflejar la evolución de su sitio.*

**Flujo de Trabajo Recomendado:**

| Paso | Acción |
| :--- | :--- |
| 1 | Mantenga el marcado de schema.org en su HTML. |
| 2 | Agregue OLAMIP para describir significado, importancia y estructura. |
| 3 | Haga referencia a tipos de schema.org o ID de Wikidata cuando sea útil. |
| 4 | Mantenga los resúmenes concisos y fácticos. |
| 5 | Actualice el mapa del sitio semántico `olamip.json` con regularidad. |

### Comparación de Roles

*Schema.org y OLAMIP cumplen roles complementarios. Schema.org describe entidades estructuradas para motores de búsqueda, mientras que OLAMIP proporciona resúmenes, clasificaciones, prioridades y contexto multilingüe para los LLM. El uso de ambos proporciona a los sistemas de IA una comprensión completa de su contenido.*

| Tarea | schema.org | OLAMIP |
| :--- | :---: | :---: |
| Describir entidades estructuradas | ✔️ |  |
| Mejorar la visibilidad en motores de búsqueda | ✔️ |  |
| Proporcionar resúmenes seleccionados por humanos |  | ✔️ |
| Clasificar contenido para LLM |  | ✔️ |
| Priorizar páginas importantes |  | ✔️ |
| Proporcionar contexto multilingüe |  | ✔️ |

---

## Actualizaciones Incrementales (`olamip-delta.json`)

*OLAMIP-DELTA proporciona actualizaciones incrementales que reflejan únicamente los cambios desde la última instantánea completa de OLAMIP. Los archivos delta enumeran las URL agregadas, actualizadas y eliminadas, lo que permite que los sistemas de IA se mantengan sincronizados sin volver a procesar todo el conjunto de datos. El archivo OLAMIP principal debe seguir siendo siempre la fuente autoritativa.*

Para respaldar el aprendizaje continuo y la ingestión eficiente de IA, OLAMIP incluye un archivo complementario opcional: `olamip-delta.json`. Este archivo contiene únicamente los cambios desde la última actualización de su archivo `olamip.json` principal. Puede incluir:

* `added`: nuevas páginas o productos
* `updated`: resúmenes, etiquetas o metadatos modificados
* `removed`: URL que ya no están presentes en su sitio

Los archivos delta permiten que los sistemas de IA se mantengan sincronizados con su contenido sin volver a procesar todo el conjunto de datos.

> **Importante:** El archivo `olamip.json` principal siempre debe mantenerse completamente actualizado y reflejar el estado actual de su sitio web. Los archivos delta son actualizaciones incrementales, no reemplazos.