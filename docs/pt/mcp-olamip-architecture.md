# Integração Arquitetural dos Protocolos MCP e OLAMIP para Entrega de Conteúdo Web Pronto para IA

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

## 1. Introdução

Os sistemas modernos de IA beneficiam-se de uma entrega de conteúdo estruturada e legível por máquina, em vez de dependerem apenas de rastreamento cego (blind crawling), raspagem heurística (heuristic scraping) ou interpretação ad hoc de HTML. Nessa arquitetura, **OLAMIP** e **MCP** trabalham juntos para fornecer um pipeline de conteúdo mais determinístico.

* **OLAMIP / OLAMIP-DELTA:** Uma representação semântica e hierárquica do conteúdo do site, além de atualizações incrementais.
* **MCP (Model Context Protocol):** Um protocolo padronizado para expor ferramentas, recursos e prompts a clientes de IA por meio de interfaces estruturadas.

Juntos, eles dão suporte a um pipeline de alto sinal:

`Website → OLAMIP → OLAMIP-DELTA → MCP tools/resources → AI agents / RAG pipelines`

Este guia descreve como implementar essa arquitetura de forma alinhada à semântica do OLAMIP e ao papel atual do MCP como protocolo de integração.

---

## 2. OLAMIP: A Camada de Snapshot Semântico

O OLAMIP (`olamip.json`) é a representação autoritativa e interpretável por máquina da estrutura de conteúdo e dos metadados de um site. Ele foi projetado para fornecer uma camada semântica estável que os sistemas de IA podem usar para ingestão, navegação e fundamentação (grounding).

### 2.1 Descoberta de arquivos

Os editores devem expor o OLAMIP usando sinais duplos de descoberta:

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

Esses sinais facilitam a descoberta consistente do arquivo por rastreadores, validadores e sistemas de IA.

### 2.2 Estrutura principal do arquivo

Um arquivo OLAMIP é um documento JSON UTF-8 válido com:

* `protocol`: Deve ser `"OLAMIP"`.
* `version`: Versão do protocolo, como `"1.0.0"`.
* `identity`: Identidade do site ou organização.
* `content`: Visão geral, seções, subseções e entradas.
* `metadata`: Metadados no nível do arquivo, como idioma e data de atualização.

### 2.3 Objeto de identidade (`identity`)

O objeto `identity` define o site ou organização representado pelo arquivo OLAMIP.

* `name`: Obrigatório.
* `type`: Obrigatório.
* `canonical_description`: Obrigatório.
* `canonical_context`: Obrigatório.
* `temporal_scope`: Opcional.
* `tags`: Opcional.

#### 2.3.1 Objeto de contexto canônico (`canonical_context`)

O objeto `canonical_context` define o assunto do site, o propósito editorial, o nível de autoridade, o público-alvo e as exclusões de conteúdo para ajudar os modelos de linguagem grandes (LLMs) a interpretar seu escopo geral e confiabilidade.

O objeto `canonical_context` contém:

* `statement`: Obrigatório.
* `epistemic_status`: Obrigatório.
* `intended_audience`: Obrigatório.
* `exclusions`: Obrigatório.

### 2.4 Objeto de conteúdo (`content`)

O objeto `content` contém:

* `overview`
* `sections`
* `subsections` aninhadas
* `entries` folha (leaf entries)

Isso oferece suporte a hierarquias multiníveis.

### 2.5 Objeto de seção (`Section`)

Uma seção representa um agrupamento principal de conteúdo, como uma categoria de blog, categoria de documentação, coleção de produtos ou grupo de projetos.

**Campos obrigatórios:**

* `title`
* `summary`
* `url`
* `section_type`
* `entries`

**Campos opcionais:**

* `policy`
* `tags`
* `priority`
* `published`
* `subsections`
* `language`

**Os valores permitidos para `section_type` incluem:**

* `blog_category`
* `news_section`
* `product_collection`
* `doc_category`
* `research_category`
* `project_group`
* `content_section`

### 2.6 Objeto de entrada (`Entry`)

Uma entrada é a menor unidade de conteúdo no OLAMIP.

**Campos obrigatórios:**

* `title`
* `summary`
* `url`
* `content_type`

**Campos opcionais:**

* `policy`
* `tags`
* `temporal_scope`
* `priority`
* `published`
* `language`
* `metadata`

**Os valores permitidos para `content_type` incluem:**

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

### 2.7 Regras de URL

O campo `url` é o identificador canônico de cada seção ou entrada.

* Deve ser absoluto.
* Deve ser estável.
* Deve ser usado para desduplicação e recuperação.
* Deve mapear para a localização real do conteúdo.

### 2.8 Herança de política (`policy`)

O campo `policy` controla se os sistemas de IA podem ingerir uma seção, subseção ou entrada.

* **Valores válidos:** `allow`, `forbid`
* **Comportamento padrão:** se nenhuma política for definida em nenhum ponto da cadeia ancestral, a política efetiva será `allow`.
* As políticas são herdadas para baixo na hierarquia.
* `forbid` é uma proibição estrita de ingestão.
* `allow` permite a ingestão do nó representado.

### 2.9 Arrays e campos de múltiplos valores

Qualquer campo que contenha múltiplos valores deve ser representado como um array JSON.

**Exemplos incluem:**

* `tags`
* listas personalizadas dentro de `metadata`

**Regras de array:**

* Use colchetes (`[]`).
* Use valores separados por vírgulas.
* Cada elemento deve ser uma string independente.
* Preserve a ordenação quando a ordem tiver significado semântico.

### 2.10 Objeto de metadados (`metadata`)

O objeto `metadata` no nível do arquivo pode armazenar atributos como:

* `last_updated`
* `language`
* `source_url`
* `copyright`

**Exemplo:**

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

### 2.11 Suporte multilíngue

O idioma pode ser definido no nível do arquivo, da seção ou da entrada.

Use códigos **BCP-47**, como:

* `en`
* `es`
* `fr`
* `de`
* `pt-BR`
* `zh-CN`
* `ar`

**Diretrizes:**

* Alinhe as tags ao idioma da entrada, a menos que o conceito seja padronizado globalmente.
* Evite misturar idiomas em uma única tag.
* Use metadados de idioma para melhorar a recuperação, a tradução e o raciocínio entre idiomas.

### 2.12 Tags (`tags`)

As tags fornecem sinais semânticos compactos que ajudam os sistemas de IA a agrupar conteúdo relacionado, desambiguar tópicos semelhantes e melhorar a precisão da recuperação.

**Regras:**

* Letras minúsculas (Lowercase).
* Formato de token único (Single-token).
* Apenas caracteres ASCII.
* Hífens (`-`) permitidos para conceitos com várias palavras.
* Sem espaços.
* Sem pontuação, exceto hífens.
* Sem `camelCase`.
* Sem `snake_case`.

**Melhores práticas:**

* Use de 3 a 7 tags por entrada como faixa típica.
* Prefira conceitos estáveis e específicos do domínio.
* Evite duplicar informações de hierarquia.
* Evite o excesso de tags.
* Trate as tags como metadados, não como palavras-chave de marketing.

**Antipadrões:**

* Espaços.
* Sublinhados (`_`).
* CamelCase.
* Concatenação.
* Tags excessivas.
* Tags que duplicam títulos.
* Tags que duplicam umas às outras.

### 2.13 Prioridade (`priority`)

O campo `priority` é um sinal categórico de importância.

**Valores permitidos:**

* `high`
* `medium`
* `low`

**Orientação:**

* `high` para conteúdo principal ou crítico para a missão.
* `medium` como padrão para a maioria dos conteúdos.
* `low` para conteúdo de nicho, desatualizado ou legado.
* Mantenha `high` raro para que o sinal permaneça significativo.

### 2.14 Regras de validação

Os arquivos OLAMIP devem ser um JSON válido e seguir regras estruturais estritas.

* Os campos obrigatórios devem estar presentes.
* As URLs devem ser canônicas e absolutas.
* Os resumos devem ser concisos, idealmente com menos de 500 caracteres.
* As subseções devem seguir o esquema `Section`.
* Campos desconhecidos podem ser ignorados pelos analisadores para compatibilidade futura, enquanto os editores devem validar em relação ao esquema mais recente.

### 2.15 Alinhamento semântico

O OLAMIP complementa o `schema.org` e o JSON-LD.

* O `schema.org` descreve *o que* é uma página.
* O OLAMIP explica *por que* ela importa e *como* os LLMs devem interpretá-la.
* Usar ambos fornece uma camada de dados estruturados mais forte para sistemas de IA.

---

## 3. OLAMIP-DELTA: A Camada de Atualização Incremental

O OLAMIP-DELTA (`olamip-delta.json`) é um arquivo complementar opcional que contém apenas as alterações desde a última atualização. Ele permite que os sistemas de IA atualizem seu índice sem reprocessar o snapshot completo do OLAMIP.

### 3.1 Finalidade do delta

Os arquivos delta ajudam os sistemas de IA a permanecerem sincronizados com as alterações ao vivo do site, como:

* Novas páginas.
* Páginas revisadas.
* Páginas descontinuadas.
* Novas seções ou subseções.
* Alterações na hierarquia estrutural.

### 3.2 Operações delta

**Operações suportadas:**

* `added`
* `updated`
* `removed`

**Regras:**

* Os itens `added` são objetos OLAMIP completos para o tipo afetado.
* Os itens `updated` podem ser parciais ou completos.
* Os itens `removed` contêm apenas `url`.
* `url` deve ser canônica e absoluta.
* Nenhuma URL deve aparecer mais de uma vez no mesmo objeto delta.

### 3.3 Estrutura do delta

Um objeto delta uniforme deve incluir todos os três arrays, mesmo quando vazios:

```json
{
  "date": "2026-03-02",
  "added": [],
  "updated": [],
  "removed": []
}
```

### 3.4 Regras no nível do arquivo

Para arquivos OLAMIP-DELTA:

* `protocol` deve ser `"OLAMIP-DELTA"`.
* `version` deve seguir o esquema de versionamento documentado.
* `window_days`, se presente, deve ser um número inteiro positivo.
* `deltas` não deve estar vazio.
* Cada objeto delta deve incluir uma data ISO 8601.
* Os objetos delta devem ser classificados em ordem cronológica crescente.

### 3.5 Janela móvel (Rolling window)

Uma janela móvel retém alterações recentes por um período definido, geralmente de 7 a 30 dias.

**Por que ajuda:**

* Reduz o risco de atualizações perdidas.
* Torna a ingestão atrasada mais segura.
* Evita que os arquivos delta cresçam indefinidamente.

**Orientação típica:**

* Atualizações diárias: 7 dias.
* Atualizações semanais: 14–30 dias.
* Atualizações mensais: 30–60 dias.
* Sites de alto volume: pelo menos 30 dias.

### 3.6 Arquivos delta versionados

Os deltas versionados armazenam um dia por arquivo em vez de uma janela móvel.

**Exemplo:**

* `olamip-delta-2026-03-01.json`
* `olamip-delta-2026-03-02.json`
* `olamip-delta-2026-03-03.json`

Isso funciona bem para:

* Sites de notícias.
* Grandes catálogos.
* Documentação atualizada com frequência.

### 3.7 Descoberta

No modelo OLAMIP, o `olamip.json` é descoberto primeiro por meio das tags de descoberta padrão, e o `olamip-delta.json` pode ser encontrado no mesmo diretório ou por meio de uma convenção de nomenclatura acordada.

Uma abordagem segura de implementação é:

1. Descobrir o `olamip.json` primeiro.
2. Verificar o mesmo diretório em busca de arquivos delta.
3. Aplicar deltas móveis ou versionados de acordo com a estratégia de empacotamento escolhida pelo site.

### 3.8 Relação com o snapshot base

* O `olamip.json` é o snapshot completo autoritativo.
* O `olamip-delta.json` é o registro incremental de alterações.
* Os deltas não substituem o snapshot completo.

### 3.9 Deltas de seção e subseção

O protocolo delta aplica-se a seções e subseções, bem como a entradas.

**Exemplos:**

* `added` para novas seções ou subseções.
* `updated` para seções ou subseções renomeadas ou revisadas.
* `removed` para seções ou subseções descontinuadas.

**Para adições no nível da seção:**

* Inclua um objeto de seção completo.
* Use uma URL absoluta canônica.
* Use o `section_type` correto.

**Para atualizações:**

* Inclua `url`.
* Inclua apenas os campos alterados ou o objeto completo.

**Para remoções:**

* Inclua apenas `url`.

### 3.10 Melhores práticas

* Vincule a geração de deltas a eventos do CMS ou de implantação (deployment).
* Atualize os deltas sempre que o conteúdo mudar.
* Mantenha os carimbos de data/hora (timestamps) precisos.
* Preserve um `olamip.json` completo e atual.
* Use URLs canônicas estáveis.

---

## 4. MCP: A Camada de Integração de Agentes

O MCP é um protocolo padronizado para expor ferramentas, recursos e prompts a clientes de IA. Ele é mais amplo do que a recuperação de dados, mas ainda deve ser descrito como um protocolo de integração em vez de um runtime de agente de uso geral.

O MCP geralmente dá suporte a:

* Descoberta de capacidades (Capability discovery).
* Esquemas de ferramentas estruturados.
* Saídas estruturadas.
* Interação de solicitação/resposta no nível de transporte.
* Streaming ou atualizações de progresso suportados pelo transporte, quando aplicável.
* Recursos e prompts junto com ferramentas.

Fontes recentes do MCP também apontam para uma direção mais stateless na revisão `2026-07-28`, com sessões e inicialização removidas do núcleo do protocolo.

---

## 5. Arquitetura de Ferramentas MCP para OLAMIP

### 5.1 Conjunto de ferramentas recomendado

| Ferramenta | Finalidade |
| :--- | :--- |
| `get_olamip_snapshot` | Recuperar um snapshot completo ou um snapshot parcial suportado. |
| `get_partial_snapshot` | Recuperar seções, entradas ou metadados específicos. |
| `get_olamip_delta` | Recuperar o arquivo delta mais recente. |
| `get_delta_since` | Recuperar atualizações desde um determinado carimbo de data/hora. |
| `list_sections` | Enumerar a hierarquia OLAMIP. |
| `get_entry` | Recuperar uma entrada por URL canônica. |
| `resolve_url` | Buscar o HTML ou documento canônico para fundamentação (grounding). |
| `get_metadata_only` | Retornar metadados leves de ingestão. |
| `subscribe_deltas` | Fluxo de trabalho de atualização personalizado opcional implementado pelo servidor. |

### 5.2 Requisitos de esquema de ferramentas

Cada ferramenta deve definir:

* Esquema de entrada (Input schema).
* Esquema de saída (Output schema).
* Esquema de erro (Error schema).
* Versão do esquema (Schema version).
* Suporte a streaming, se aplicável.

### 5.3 Descoberta de capacidades

Descreva o tratamento de capacidades do MCP como descoberta e seleção de recursos.

Um cliente pode perguntar se o servidor suporta:

* Streaming ou notificações de progresso.
* Recuperação de snapshot parcial.
* Recuperação de delta por carimbo de data/hora.
* Versões específicas do esquema.

O servidor deve expor apenas as capacidades que realmente suporta.

---

## 6. Implementando um Servidor MCP para OLAMIP

### 6.1 Ciclo de vida da implementação

1. Definir ferramentas.
2. Implementar manipuladores (handlers).
3. Declarar esquemas e capacidades suportadas.
4. Registrar ferramentas no servidor.
5. Implantar (deploy) o servidor MCP.
6. Permitir que o cliente se conecte.
7. Permitir que o cliente descubra capacidades.
8. Expor as ferramentas para uso.

### 6.2 Responsabilidades do manipulador (Handler)

Cada handler deve:

* Validar a entrada.
* Retornar saída validada pelo esquema.
* Fornecer erros estruturados.
* Respeitar os sinalizadores de capacidades suportadas.
* Suportar recuperação parcial quando solicitada.
* Suportar streaming apenas onde o transporte e a implementação do servidor permitirem.

### 6.3 Opções de implantação (Deployment)

Possíveis destinos de implantação:

* VM na nuvem.
* Microsserviço em contêiner.
* Backend de CMS.
* Serviço de rede corporativa.
* Integração edge-side.

Desde que o cliente consiga alcançar o servidor e o transporte escolhido seja suportado, as ferramentas podem ser descobertas e usadas.

---

## 7. Como os Sistemas de IA Usam MCP + OLAMIP

### 7.1 Sincronização inicial

1. O cliente descobre as capacidades suportadas.
2. Ele recupera um snapshot OLAMIP completo ou parcial.
3. Ele constrói um índice semântico local.
4. Ele armazena o snapshot em cache para uso posterior.

### 7.2 Sincronização incremental

1. O cliente recupera deltas desde o último carimbo de data/hora conhecido, se suportado.
2. Ou ele consulta periodicamente o arquivo delta mais recente.
3. Ele aplica as atualizações em ordem cronológica.

### 7.3 Recuperação de conteúdo

1. O cliente busca HTML completo ou conteúdo canônico via `resolve_url` quando uma fundamentação (grounding) mais profunda é necessária.
2. Ele pode solicitar apenas conteúdo parcial se o servidor expuser essa opção.
3. Em seguida, ele faz o embedding, resume ou indexa o conteúdo.

### 7.4 Integração RAG

* Os resumos do OLAMIP alimentam pipelines de embedding e recuperação.
* As URLs canônicas fornecem fundamentação (grounding).
* Tags e prioridades ajudam na classificação (ranking).
* As políticas orientam o que deve ou não ser ingerido.

### 7.5 Atualizações contínuas

* Os arquivos delta ajudam a manter o sistema sincronizado.
* O reprocessamento pode frequentemente ser reduzido.
* O cache e as verificações de atualização podem diminuir o uso de largura de banda e computação.

---

## 8. Melhores práticas para webmasters

### 8.1 Qualidade do OLAMIP

* Mantenha um JSON limpo e validado.
* Mantenha os resumos concisos.
* Use URLs canônicas de forma consistente.
* Normalize as tags.
* Use códigos de idioma BCP-47.

### 8.2 Gerenciamento de deltas

* Automatize a geração de deltas.
* Suporte a recuperação de deltas por carimbo de data/hora, se necessário.
* Use janelas móveis se a simplicidade operacional for importante.
* Mantenha as regras de remoção determinísticas.

### 8.3 Melhores práticas do servidor MCP

* Use nomes de ferramentas descritivos.
* Declare as versões de esquema explicitamente.
* Retorne erros estruturados.
* Suporte streaming apenas onde for útil e suportado.
* Ofereça endpoints de snapshot parcial quando grandes conjuntos de conteúdo estiverem envolvidos.
* Projete para cache do cliente e validação de atualização.

### 8.4 Desempenho

* Use ETags ou carimbos de data/hora quando apropriado.
* Comprima respostas grandes.
* Faça streaming de grandes transferências se o transporte e o servidor suportarem.
* Prefira atualizações incrementais em vez de transferências completas repetidas sempre que possível.

---

## 9. Benefícios arquiteturais

* **Sem rastreamento cego:** Agentes em conformidade podem usar interfaces estruturadas em vez de descoberta heurística.
* **Sem raspagem heurística:** Os resumos do OLAMIP fornecem significado diretamente.
* **Menos ambiguidade:** URLs canônicas e políticas reduzem erros de interpretação.
* **Menor risco de alucinação:** As entradas devem existir na fonte estruturada antes de serem tratadas como autoritativas.
* **Fundamentação profunda opcional:** O HTML completo ainda pode ser buscado quando necessário.
* **Ingestão determinística:** Os sistemas de IA recebem dados previsíveis e validados.

---

## 10. Conclusão

MCP e OLAMIP podem formar a base de uma arquitetura web pronta para IA:

* **OLAMIP** fornece a estrutura semântica.
* **OLAMIP-DELTA** fornece atualizações incrementais.
* **MCP** fornece uma interface padronizada para ferramentas, recursos, descoberta e acesso estruturado.

Juntos, eles podem ajudar os sistemas de IA a entender, indexar e recuperar conteúdo com maior confiabilidade e menos ambiguidade do que o rastreamento cego por si só. Eles não eliminam a necessidade de validação, lógica de atualização ou busca de fallback, mas fornecem um modelo de ingestão muito mais controlado.