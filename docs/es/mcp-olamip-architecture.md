# Integración Arquitectónica de los Protocolos MCP y OLAMIP para la Entrega de Contenido Web Preparado para IA

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

## 1. Introducción

Los sistemas modernos de IA se benefician de una entrega de contenido estructurada y legible por máquina, en lugar de depender únicamente del rastreo ciego, el raspado heurístico (scraping) o la interpretación ad hoc de HTML. En esta arquitectura, **OLAMIP** y **MCP** trabajan juntos para proporcionar un flujo de contenido (pipeline) más determinista.

* **OLAMIP / OLAMIP-DELTA:** Una representación semántica y jerárquica del contenido del sitio web, junto con actualizaciones incrementales.
* **MCP (Model Context Protocol):** Un protocolo estandarizado para exponer herramientas, recursos e instrucciones (prompts) a clientes de IA a través de interfaces estructuradas.

Juntos, admiten un flujo de alta señal:

`Website → OLAMIP → OLAMIP-DELTA → MCP tools/resources → AI agents / RAG pipelines`

Esta guía describe cómo implementar esa arquitectura de una manera que se alinee con la semántica de OLAMIP y el papel actual de MCP como protocolo de integración.

---

## 2. OLAMIP: La Capa de Instantánea Semántica

OLAMIP (`olamip.json`) es la representación autorizada e interpretable por máquina de la estructura de contenido y los metadatos de un sitio web. Está diseñado para proporcionar una capa semántica estable que los sistemas de IA pueden utilizar para la ingesta, navegación y fundamentación (grounding).

### 2.1 Descubrimiento de archivos

Los editores deben exponer OLAMIP utilizando señales de descubrimiento duales:

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

Estas señales facilitan que los rastreadores, validadores y sistemas de IA descubran el archivo de manera consistente.

### 2.2 Estructura principal del archivo

Un archivo OLAMIP es un documento JSON UTF-8 válido con:

* `protocol`: Debe ser `"OLAMIP"`.
* `version`: Versión del protocolo, como `"1.0.0"`.
* `identity`: Identidad del sitio u organización.
* `content`: Descripción general, secciones, subsecciones y entradas.
* `metadata`: Metadatos a nivel de archivo, como el idioma y la fecha de actualización.

### 2.3 Objeto de identidad (`identity`)

El objeto `identity` define el sitio web o la organización representada por el archivo OLAMIP.

* `name`: Obligatorio.
* `type`: Obligatorio.
* `canonical_description`: Obligatorio.
* `canonical_context`: Obligatorio.
* `temporal_scope`: Opcional.
* `tags`: Opcional.

#### 2.3.1 Objeto de contexto canónico (`canonical_context`)

El objeto `canonical_context` define la temática del sitio, el propósito editorial, el nivel de autoridad, la audiencia objetivo y las exclusiones de contenido para ayudar a los modelos de lenguaje grandes (LLM) a interpretar su alcance general y confiabilidad.

El objeto `canonical_context` contiene:

* `statement`: Obligatorio.
* `epistemic_status`: Obligatorio.
* `intended_audience`: Obligatorio.
* `exclusions`: Obligatorio.

### 2.4 Objeto de contenido (`content`)

El objeto `content` contiene:

* `overview`
* `sections`
* `subsections` anidadas
* `entries` hoja (leaf entries)

Esto admite jerarquías de múltiples niveles.

### 2.5 Objeto de sección (`Section`)

Una sección representa una agrupación principal de contenido, como una categoría de blog, categoría de documentación, colección de productos o grupo de proyectos.

**Campos obligatorios:**

* `title`
* `summary`
* `url`
* `section_type`
* `entries`

**Campos opcionales:**

* `policy`
* `tags`
* `priority`
* `published`
* `subsections`
* `language`

**Los valores permitidos para `section_type` incluyen:**

* `blog_category`
* `news_section`
* `product_collection`
* `doc_category`
* `research_category`
* `project_group`
* `content_section`

### 2.6 Objeto de entrada (`Entry`)

Una entrada es la unidad más pequeña de contenido en OLAMIP.

**Campos obligatorios:**

* `title`
* `summary`
* `url`
* `content_type`

**Campos opcionales:**

* `policy`
* `tags`
* `temporal_scope`
* `priority`
* `published`
* `language`
* `metadata`

**Los valores permitidos para `content_type` incluyen:**

* `page`
* `landing_page`
* `legal_page`
* `blog_article`
* `news_article`
* `product`
* `service`
* `doc_page`
* `research_paper`
* `dataset`
* `project`
* `media_item`
* `resource`

### 2.7 Reglas de URL

El campo `url` es el identificador canónico para cada sección o entrada.

* Debe ser absoluta.
* Debe ser estable.
* Debe utilizarse para la deduplicación y recuperación.
* Debe apuntar a la ubicación real del contenido.

### 2.8 Herencia de políticas (`policy`)

El campo `policy` controla si los sistemas de IA pueden ingerir una sección, subsección o entrada.

* **Valores válidos:** `allow`, `forbid`
* **Comportamiento predeterminado:** si no se establece ninguna política en ninguna parte de la cadena de ancestros, la política efectiva es `allow`.
* Las políticas se heredan hacia abajo a través de la jerarquía.
* `forbid` es una prohibición estricta de ingesta.
* `allow` permite la ingesta del nodo representado.

### 2.9 Arreglos y campos de valores múltiples

Cualquier campo que contenga múltiples valores debe representarse como un arreglo JSON.

**Ejemplos incluyen:**

* `tags`
* listas personalizadas dentro de `metadata`

**Reglas de arreglos:**

* Use corchetes (`[]`).
* Use valores separados por comas.
* Cada elemento debe ser una cadena de texto independiente.
* Conserve el orden cuando el orden tenga significado semántico.

### 2.10 Objeto de metadatos (`metadata`)

El objeto `metadata` a nivel de archivo puede almacenar atributos como:

* `last_updated`
* `language`
* `source_url`
* `copyright`

**Ejemplo:**

```json
{
  "metadata": {
    "last_updated": "2026-01-21",
    "language": "en",
    "source_url": "https://www.yourwebsite.com/",
    "copyright": "© year Copyright Holder"
  }
}
```

### 2.11 Soporte multilingüe

El idioma se puede definir a nivel de archivo, sección o entrada.

Use códigos **BCP-47** como:

* `en`
* `es`
* `fr`
* `de`
* `pt-BR`
* `zh-CN`
* `ar`

**Directrices:**

* Haga coincidir las etiquetas con el idioma de la entrada, a menos que el concepto esté estandarizado globalmente.
* Evite mezclar idiomas en una sola etiqueta.
* Utilice los metadatos de idioma para mejorar la recuperación, la traducción y el razonamiento interlingüe.

### 2.12 Etiquetas (`tags`)

Las etiquetas proporcionan señales semánticas compactas que ayudan a los sistemas de IA a agrupar contenido relacionado, desambiguar temas similares y mejorar la precisión de la recuperación.

**Reglas:**

* Minúsculas (Lowercase).
* Formato de un solo token.
* Solo caracteres ASCII.
* Se permiten guiones (`-`) para conceptos de varias palabras.
* Sin espacios.
* Sin signos de puntuación excepto guiones.
* Sin `camelCase`.
* Sin `snake_case`.

**Mejores prácticas:**

* Use de 3 a 7 etiquetas por entrada como rango típico.
* Prefiera conceptos estables y específicos del dominio.
* Evite duplicar información de la jerarquía.
* Evite el exceso de etiquetas.
* Trate las etiquetas como metadatos, no como palabras clave de marketing.

**Antipatrones:**

* Espacios.
* Guiones bajos (`_`).
* CamelCase.
* Concatenación.
* Exceso de etiquetas.
* Etiquetas que duplican títulos.
* Etiquetas que se duplican entre sí.

### 2.13 Prioridad (`priority`)

El campo `priority` es una señal categórica de importancia.

**Valores permitidos:**

* `high`
* `medium`
* `low`

**Guía:**

* `high` para contenido insignia o crítico para la misión.
* `medium` como valor predeterminado para la mayoría del contenido.
* `low` para contenido de nicho, desactualizado o heredado.
* Mantenga `high` poco frecuente para que la señal siga siendo significativa.

### 2.14 Reglas de validación

Los archivos OLAMIP deben ser JSON válido y seguir reglas estructurales estrictas.

* Los campos obligatorios deben estar presentes.
* Las URL deben ser canónicas y absolutas.
* Los resúmenes deben ser concisos, idealmente de menos de 500 caracteres.
* Las subsecciones deben seguir el esquema de `Section`.
* Los analizadores pueden ignorar campos desconocidos para compatibilidad futura, mientras que los editores deben validar contra el esquema más reciente.

### 2.15 Alineación semántica

OLAMIP complementa a `schema.org` y JSON-LD.

* `schema.org` describe *qué* es una página.
* OLAMIP explica *por qué* es importante y *cómo* deben interpretarla los LLM.
* Usar ambos proporciona una capa de datos estructurados más sólida para los sistemas de IA.

---

## 3. OLAMIP-DELTA: La Capa de Actualización Incremental

OLAMIP-DELTA (`olamip-delta.json`) es un archivo complementario opcional que contiene solo los cambios desde la última actualización. Permite que los sistemas de IA actualicen su índice sin reprocesar la instantánea completa de OLAMIP.

### 3.1 Propósito de los deltas

Los archivos delta ayudan a los sistemas de IA a mantenerse sincronizados con los cambios en vivo del sitio web, tales como:

* Páginas nuevas.
* Páginas revisadas.
* Páginas retiradas.
* Nuevas secciones o subsecciones.
* Cambios estructurales en la jerarquía.

### 3.2 Operaciones delta

**Operaciones admitidas:**

* `added`
* `updated`
* `removed`

**Reglas:**

* Los elementos `added` son objetos OLAMIP completos para el tipo afectado.
* Los elementos `updated` pueden ser parciales o completos.
* Los elementos `removed` contienen solo `url`.
* `url` debe ser canónica y absoluta.
* Ninguna URL debe aparecer más de una vez en el mismo objeto delta.

### 3.3 Estructura delta

Un objeto delta uniforme debe incluir los tres arreglos, incluso cuando estén vacíos:

```json
{
  "date": "2026-03-02",
  "added": [],
  "updated": [],
  "removed": []
}
```

### 3.4 Reglas a nivel de archivo

Para los archivos OLAMIP-DELTA:

* `protocol` debe ser `"OLAMIP-DELTA"`.
* `version` debe seguir el esquema de versiones documentado.
* `window_days`, si está presente, debe ser un número entero positivo.
* `deltas` no debe estar vacío.
* Cada objeto delta debe incluir una fecha ISO 8601.
* Los objetos delta deben ordenarse en orden cronológico ascendente.

### 3.5 Ventana móvil (Rolling window)

Una ventana móvil conserva los cambios recientes durante un período definido, comúnmente de 7 a 30 días.

**Por qué ayuda:**

* Reduce el riesgo de actualizaciones perdidas.
* Hace que la ingesta retrasada sea más segura.
* Evita que los archivos delta crezcan sin límite.

**Guía típica:**

* Actualizaciones diarias: 7 días.
* Actualizaciones semanales: 14–30 días.
* Actualizaciones mensuales: 30–60 días.
* Sitios de alto volumen: al menos 30 días.

### 3.6 Archivos delta versionados

Los deltas versionados almacenan un día por archivo en lugar de una ventana móvil.

**Ejemplo:**

* `olamip-delta-2026-03-01.json`
* `olamip-delta-2026-03-02.json`
* `olamip-delta-2026-03-03.json`

Esto puede funcionar bien para:

* Sitios de noticias.
* Catálogos grandes.
* Documentación actualizada con frecuencia.

### 3.7 Descubrimiento

En el modelo OLAMIP, `olamip.json` se descubre primero a través de las etiquetas de descubrimiento estándar, y `olamip-delta.json` se puede encontrar en el mismo directorio o mediante una convención de nomenclatura acordada.

Un enfoque de implementación seguro es:

1. Descubrir `olamip.json` primero.
2. Revisar el mismo directorio en busca de archivos delta.
3. Aplicar deltas móviles o versionados según la estrategia de empaquetado elegida por el sitio.

### 3.8 Relación con la instantánea base

* `olamip.json` es la instantánea completa autorizada.
* `olamip-delta.json` es el registro de cambios incrementales.
* Los deltas no reemplazan a la instantánea completa.

### 3.9 Deltas de sección y subsección

El protocolo delta se aplica tanto a secciones y subsecciones como a entradas.

**Ejemplos:**

* `added` para nuevas secciones o subsecciones.
* `updated` para secciones o subsecciones renombradas o revisadas.
* `removed` para secciones o subsecciones retiradas.

**Para adiciones a nivel de sección:**

* Incluya un objeto de sección completo.
* Use una URL absoluta canónica.
* Use el `section_type` correcto.

**Para actualizaciones:**

* Incluya `url`.
* Incluya solo los campos modificados o el objeto completo.

**Para eliminaciones:**

* Incluya solo `url`.

### 3.10 Mejores prácticas

* Vincule la generación de deltas a eventos del CMS o de despliegue.
* Actualice los deltas cada vez que cambie el contenido.
* Mantenga las marcas de tiempo precisas.
* Conserve un `olamip.json` completo y actualizado.
* Use URL canónicas estables.

---

## 4. MCP: La Capa de Integración de Agentes

MCP es un protocolo estandarizado para exponer herramientas, recursos e instrucciones (prompts) a clientes de IA. Es más amplio que la recuperación de datos, pero aún debe describirse como un protocolo de integración en lugar de un entorno de ejecución de agentes de propósito general.

MCP admite comúnmente:

* Descubrimiento de capacidades (Capability discovery).
* Esquemas de herramientas estructurados.
* Salidas estructuradas.
* Interacción de solicitud/respuesta a nivel de transporte.
* Transmisión (streaming) o actualizaciones de progreso compatibles con el transporte cuando corresponda.
* Recursos e instrucciones junto con las herramientas.

Las fuentes recientes de MCP también apuntan a una dirección más sin estado (stateless) en la revisión `2026-07-28`, con las sesiones y la inicialización eliminadas del núcleo del protocolo.

---

## 5. Arquitectura de Herramientas MCP para OLAMIP

### 5.1 Conjunto de herramientas recomendado

| Herramienta | Propósito |
| :--- | :--- |
| `get_olamip_snapshot` | Recuperar una instantánea completa o una instantánea parcial compatible. |
| `get_partial_snapshot` | Recuperar secciones, entradas o metadatos específicos. |
| `get_olamip_delta` | Recuperar el archivo delta más reciente. |
| `get_delta_since` | Recuperar actualizaciones desde una marca de tiempo determinada. |
| `list_sections` | Enumerar la jerarquía de OLAMIP. |
| `get_entry` | Recuperar una entrada por su URL canónica. |
| `resolve_url` | Obtener el HTML o el documento canónico para fundamentación (grounding). |
| `get_metadata_only` | Devolver metadatos de ingesta ligeros. |
| `subscribe_deltas` | Flujo de trabajo de actualización personalizado opcional implementado por el servidor. |

### 5.2 Requisitos del esquema de herramientas

Cada herramienta debe definir:

* Esquema de entrada (Input schema).
* Esquema de salida (Output schema).
* Esquema de error (Error schema).
* Versión del esquema (Schema version).
* Soporte de transmisión (streaming), si corresponde.

### 5.3 Descubrimiento de capacidades

Describa el manejo de capacidades de MCP como descubrimiento y selección de características.

Un cliente puede preguntar si el servidor admite:

* Transmisión (streaming) o notificaciones de progreso.
* Recuperación de instantáneas parciales.
* Recuperación delta por marca de tiempo.
* Versiones específicas del esquema.

El servidor debe exponer únicamente las capacidades que realmente admite.

---

## 6. Implementación de un Servidor MCP para OLAMIP

### 6.1 Ciclo de vida de implementación

1. Definir herramientas.
2. Implementar controladores (handlers).
3. Declarar esquemas y capacidades admitidas.
4. Registrar herramientas en el servidor.
5. Desplegar el servidor MCP.
6. Permitir que el cliente se conecte.
7. Permitir que el cliente descubra capacidades.
8. Exponer las herramientas para su uso.

### 6.2 Responsabilidades del controlador

Cada controlador debe:

* Validar la entrada.
* Devolver salidas validadas por esquema.
* Proporcionar errores estructurados.
* Respetar los indicadores de capacidades admitidas.
* Admitir la recuperación parcial cuando se solicite.
* Admitir la transmisión (streaming) solo cuando el transporte y la implementación del servidor lo permitan.

### 6.3 Opciones de despliegue

Posibles destinos de despliegue:

* Máquina virtual en la nube (Cloud VM).
* Microservicio en contenedor.
* Backend de CMS.
* Servicio de red corporativa.
* Integración en el borde (Edge-side integration).

Siempre que el cliente pueda alcanzar el servidor y el transporte elegido sea compatible, las herramientas pueden descubrirse y utilizarse.

---

## 7. Cómo Usan los Sistemas de IA MCP + OLAMIP

### 7.1 Sincronización inicial

1. El cliente descubre las capacidades admitidas.
2. Recupera una instantánea completa o parcial de OLAMIP.
3. Construye un índice semántico local.
4. Almacena en caché la instantánea para su uso posterior.

### 7.2 Sincronización incremental

1. El cliente recupera los deltas desde la última marca de tiempo conocida, si es compatible.
2. O consulta periódicamente el archivo delta más reciente.
3. Aplica las actualizaciones en orden cronológico.

### 7.3 Recuperación de contenido

1. El cliente obtiene el HTML completo o el contenido canónico a través de `resolve_url` cuando se necesita una fundamentación más profunda.
2. Puede solicitar solo contenido parcial si el servidor expone esa opción.
3. Luego incrusta (embed), resume o indexa el contenido.

### 7.4 Integración con RAG

* Los resúmenes de OLAMIP alimentan los flujos de incrustación y recuperación.
* Las URL canónicas proporcionan fundamentación (grounding).
* Las etiquetas y prioridades ayudan en la clasificación (ranking).
* Las políticas guían qué debe o no ingerirse.

### 7.5 Actualizaciones continuas

* Los archivos delta ayudan a mantener el sistema sincronizado.
* A menudo se puede reducir el reprocesamiento.
* El almacenamiento en caché y las comprobaciones de frescura pueden reducir el uso de ancho de banda y cómputo.

---

## 8. Mejores prácticas para administradores web

### 8.1 Calidad de OLAMIP

* Mantenga un JSON limpio y validado.
* Mantenga los resúmenes concisos.
* Use URL canónicas de manera consistente.
* Normalice las etiquetas.
* Use códigos de idioma BCP-47.

### 8.2 Gestión de deltas

* Automatice la generación de deltas.
* Admita la recuperación delta por marca de tiempo si es necesario.
* Use ventanas móviles si la simplicidad operativa es importante.
* Mantenga las reglas de eliminación deterministas.

### 8.3 Mejores prácticas para servidores MCP

* Use nombres de herramientas descriptivos.
* Declare las versiones de esquema explícitamente.
* Devuelva errores estructurados.
* Admita la transmisión solo donde sea útil y compatible.
* Ofrezca puntos finales de instantáneas parciales cuando se trate de grandes conjuntos de contenido.
* Diseñe para el almacenamiento en caché del cliente y la validación de frescura.

### 8.4 Rendimiento

* Use ETags o marcas de tiempo cuando corresponda.
* Comprima las respuestas grandes.
* Transmita transferencias grandes si el transporte y el servidor lo admiten.
* Prefiera las actualizaciones incrementales sobre las transferencias completas repetidas cuando sea posible.

---

## 9. Beneficios arquitectónicos

* **Sin rastreo ciego:** Los agentes conformes pueden usar interfaces estructuradas en lugar de descubrimiento heurístico.
* **Sin raspado heurístico:** Los resúmenes de OLAMIP proporcionan el significado directamente.
* **Menos ambigüedad:** Las URL canónicas y las políticas reducen los errores de interpretación.
* **Menor riesgo de alucinaciones:** Las entradas deben existir en la fuente estructurada antes de ser tratadas como autorizadas.
* **Fundamentación profunda opcional:** Todavía se puede obtener el HTML completo cuando sea necesario.
* **Ingesta determinista:** Los sistemas de IA reciben datos predecibles y validados.

---

## 10. Conclusión

MCP y OLAMIP pueden formar la base de una arquitectura web preparada para IA:

* **OLAMIP** proporciona la estructura semántica.
* **OLAMIP-DELTA** proporciona actualizaciones incrementales.
* **MCP** proporciona una interfaz estandarizada para herramientas, recursos, descubrimiento y acceso estructurado.

Juntos, pueden ayudar a los sistemas de IA a comprender, indexar y recuperar contenido con mayor confiabilidad y menos ambigüedad que el rastreo ciego por sí solo. No eliminan la necesidad de validación, lógica de actualización u obtención de respaldo, pero proporcionan un modelo de ingesta mucho más controlado.