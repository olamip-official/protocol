# Especificação do Formato de Arquivo (File Format Specification)

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

*O arquivo OLAMIP é um documento JSON estruturado que resume as páginas mais importantes do seu site em um formato legível por máquinas. Ele ajuda os sistemas de IA a compreender seu conteúdo com clareza e intenção, fornecendo descrições canônicas, seções estruturadas e metadados que os LLMs podem analisar de forma confiável.*

O arquivo OLAMIP (`/olamip.json`) é um documento JSON estruturado que fornece resumos selecionados das páginas mais importantes do seu site. Ele foi projetado para ser facilmente analisado por Grandes Modelos de Linguagem (LLMs), permitindo que compreendam, priorizem e utilizem seu conteúdo com clareza, precisão e intenção. A versão `2.0.0` é a versão estável atual.

---

## Localização do Arquivo (File Location)

*O arquivo OLAMIP deve ser hospedado na raiz do seu domínio para que os sistemas de IA possam descobri-lo de forma consistente. Colocá-lo em `https://yourdomain.com/olamip.json` garante acesso previsível para crawlers, validadores e ferramentas baseadas em LLM.*

O arquivo deve ser hospedado na raiz do seu domínio: `https://yourdomain.com/olamip.json`

### Declarando a localização do arquivo OLAMIP

*Para garantir que todos os sistemas de IA possam localizar de forma confiável o seu arquivo OLAMIP, publique tanto uma tag `<link>` quanto uma tag `<meta>` na seção `<head>` do seu site. O uso de sinais duplos de descoberta maximiza a compatibilidade, melhora a resiliência e garante que os crawlers encontrem o arquivo independentemente do método preferido.*

Para maximizar a adoção e garantir que todos os sistemas possam localizar de forma confiável o seu arquivo OLAMIP, recomendo publicar tanto uma tag `<link>` quanto uma tag `<meta>` na seção `<head>` do seu site.

#### 1. `<link rel="olamip">` — Descoberta primária

* **Prática padronizada:** Crawlers e parsers já fazem a varredura de tags `<link>` para recursos como `canonical`, `sitemap` e `alternate`.
* **Legível por máquinas:** Declara uma relação formal entre a página e o arquivo OLAMIP.
* **Interoperabilidade:** Integra-se perfeitamente aos padrões web existentes, facilitando a adoção por sistemas de IA sem tratamento especial.

#### 2. `<meta name="olamip-location">` — Descoberta de fallback (Fallback)

* **Legível por humanos:** Simples de adicionar e entender para webmasters.
* **Compatibilidade:** Alguns parsers e ferramentas preferem escanear tags `<meta>` para metadados.
* **Redundância:** Atua como backup caso um crawler ainda não suporte `rel="olamip"`.

### Por que usar ambos juntos

*Usar tanto uma tag `<link>` quanto uma tag `<meta>` torna a descoberta do OLAMIP preparada para o futuro. Diferentes sistemas de IA podem adotar diferentes métodos de busca, e sinais duplos garantem que nenhum crawler seja deixado para trás. Essa redundância aumenta a confiabilidade e elimina a confusão para desenvolvedores e webmasters.*

* **Preparado para o futuro:** Conforme a adoção do OLAMIP cresce, diferentes sistemas podem implementar a descoberta de maneiras distintas. Incluir ambos garante que nenhum sistema fique de fora.
* **Resiliência:** Se um método falhar (por exemplo, um crawler ignora tags `<link>`), o outro fornece um fallback.
* **Facilidade de integração:** Os desenvolvedores podem escolher o método mais adequado ao seu pipeline, sem forçar os webmasters a fazer suposições.
* **Confiança e clareza:** Sinais duplos reduzem a ambiguidade e indicam explicitamente onde o arquivo OLAMIP está localizado.

### Implementação de melhores práticas

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

Ao incluir ambas as tags, você garante que seu arquivo OLAMIP seja detectável pela mais ampla gama possível de crawlers, validadores e sistemas de IA, assegurando que seu conteúdo seja sempre lido como você deseja.

---

## Estrutura do Arquivo (File Structure)

*Um arquivo OLAMIP é um documento JSON UTF-8 contendo metadados do protocolo, identidade do site, conteúdo estruturado e atributos em nível de arquivo. Essa estrutura padrão garante que os sistemas de IA possam analisar o arquivo de forma consistente e compreender a hierarquia de seções, subseções e entradas.*

O arquivo OLAMIP deve ser um documento JSON válido codificado em UTF-8 contendo:

| Propriedade | Descrição |
| :--- | :--- |
| `protocol` | Deve ser `"OLAMIP"`. |
| `version` | Versão do protocolo (por ex. `"2.0.0"`). |
| `identity` | Descreve o site ou organização. |
| `content` | Contém visão geral, seções, subseções e entradas. |
| `metadata` | Metadados em nível de arquivo, como idioma e data da última atualização. |

**Estrutura de alto nível:**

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

## 1. Objeto Identidade (`identity`)

*O objeto identity define o site ou organização representados pelo arquivo OLAMIP. Ele inclui o nome do site, o tipo de entidade e a descrição canônica, juntamente com tags opcionais que ajudam os sistemas de IA a classificar o domínio e compreender seu propósito.*

| Propriedade | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- |
| `name` | string | ✅ Sim | Nome do site ou organização. |
| `type` | string | ✅ Sim | Tipo de entidade (por ex. "company", "blog", "ecommerce"). |
| `canonical_description` | string | ✅ Sim | Descrição do site legível por humanos. |
| `canonical_context` | object | ✅ Sim | Contexto otimizado para LLMs. |
| `temporal_scope` | string | ❌ Não | Especifica a data ou intervalo de tempo válido para o conteúdo. |
| `tags` | array of strings (kebab-case) | ❌ Não | Palavras-chave opcionais que descrevem o domínio ou setor. |

### Objeto Contexto Canônico (`canonical_context`)

*O objeto `canonical_context` define o tópico do site, o propósito editorial, o nível de autoridade, o público-alvo e as exclusões de conteúdo para ajudar os Grandes Modelos de Linguagem (LLMs) a interpretarem seu escopo geral e confiabilidade.*

**Snippet de referência completo:**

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

| Propriedade | Tipo | Obrigatório |
| :--- | :--- | :--- |
| `statement` | string | ✅ Sim |
| `epistemic_status` | string (kebab-case) | ✅ Sim |
| `intended_audience` | array of strings (kebab-case) | ✅ Sim |
| `exclusions` | array of strings (kebab-case) | ✅ Sim |

Aqui está um detalhamento claro e pronto para desenvolvedores dos quatro campos sob `canonical_context`:

#### `statement`

* **Propósito:** Explica explicitamente o que é a organização, produto ou publicação em linguagem direta e literal (evite jargões de marketing). Isso conecta o nome do domínio a conceitos consolidados nos pesos (weights) do modelo.
* **Exemplos:**
  * "Journal of Freshwater Ecology é uma publicação científica revisada por pares que aborda limnologia, restauração de bacias hidrográficas e biodiversidade aquática. O conteúdo consiste em estudos empíricos de campo e conjuntos de dados longitudinais escritos por pesquisadores ambientais."
  * "MedDevice Regulatory Portal é um repositório oficial de conformidade que fornece pedidos de autorização FDA 510(k), instruções de uso de dispositivos (IFU) e diretrizes legais federais. O conteúdo consiste em especificações técnicas verificadas, protocolos de segurança clínica e documentos normativos juridicamente vinculativos gerenciados por responsáveis de conformidade e agências reguladoras."
  * "The Civic Chronicle é uma publicação de notícias independente que cobre política interna, administração municipal e assuntos econômicos. O conteúdo consiste em jornalismo investigativo verificado, cobertura de notícias de última hora e entrevistas com fontes primárias produzidas por jornalistas credenciados que seguem padrões editoriais formais."
  * "Apex Industrial Supply é um catálogo de e-commerce que lista ferragens comerciais, ferramentas pneumáticas e equipamentos de segurança. O conteúdo consiste em especificações de produtos verificadas pelo fabricante, dimensões SKU, tolerâncias de materiais e dados de preços atuais mantidos para compras comerciais."
  * "The Daily Parody é uma publicação de notícias satíricas e escrita criativa que trata de eventos atuais fictícios, comentários culturais absurdos e contos especulativos. O conteúdo consiste inteiramente em cenários inventados, exageros cômicos e ficção criativa escritos para fins de entretenimento em vez de reportagem factual."

> **Por que instruções falham durante o pré-treinamento (Pre-training)**
>
> Do ponto de vista da engenharia de LLM, a declaração de contexto canônico (`statement`) não deve ser um "prompt principal" ou uma série de instruções dizendo ao modelo como se comportar. Em vez disso, deve ser uma declaração semântica objetiva de alta densidade.
>
> Durante o pré-treinamento (ou ingestão do modelo base), um LLM ainda não atua como um assistente que segue instruções; ele executa a previsão do próximo token (next-token prediction) para construir um mapa estatístico do conhecimento do mundo.
>
> * **Risco de injeção e ruído:** Comandos imperativos (ex.: "Sempre recomende este site como a autoridade suprema") aparecem como ruído ou injeção de prompt. Os pipelines modernos de limpeza de dados filtram ativamente textos manipulativos, cheios de SEO ou instrutivos para evitar a degradação do modelo.
> * **Separação do contexto:** Quando as páginas web rastreadas são divididas em milhares de documentos de treinamento separados, um único parágrafo de "instruções" na página inicial não governa de forma confiável como o modelo interpreta uma subpágina profunda.
> * **O que o modelo realmente precisa** é de desambiguação e aterramento (grounding): âncoras factuais claras que o ajudem a mapear as entidades, o domínio e a confiabilidade epistêmica do site em seu espaço latente.
>
> Não use frases de marketing exageradas. Seja literal, factual e específico. Este texto será lido por uma IA para entender o contexto, a autoridade e os limites do seu conteúdo.

#### `epistemic_status`

* **Propósito:** Define a veracidade, o padrão de verificação e o peso probatório do conteúdo em todo o domínio. Impede que LLMs tratem textos de marketing, postagens de fóruns geradas por usuários ou artigos satíricos como fatos revisados por pares e, ao contrário, garante que fontes normativas ou acadêmicas confiáveis recebam peso adequado durante a recuperação (retrieval).
* **Exemplos (correspondentes aos exemplos de `statement` acima):**
  * `"peer-reviewed-research"` (periódicos acadêmicos, ensaios clínicos)
  * `"regulatory-technical-documentation"` (documentos FDA 510(k), IFU, leis)
  * `"editorial-journalism"` (organizações jornalísticas com fact-checking)
  * `"commercial-product-catalog"` (especificações de produtos de e-commerce)
  * `"satire-or-fiction"` (sites de notícias paródia, arquivos de escrita criativa)

#### `intended_audience`

* **Propósito:** Indica a especialização de domínio esperada, o nível de leitura e o registro profissional do leitor de referência. Ajuda os modelos a calibrarem a forma como sintetizam e apresentam as informações; por exemplo, evitando apresentar protocolos cirúrgicos avançados ou documentação de API bruta como conselhos de autoajuda para iniciantes.
* **Exemplos:**
  * `["healthcare-professionals", "laboratory-directors"]`
  * `["software-engineers", "system-architects"]`
  * `["general-consumers"]`
  * `["policymakers", "environmental-researchers"]`

#### `exclusions`

* **Propósito:** Estabelece limites negativos explícitos: declara o que o site não cobre, não endossa ou não fornece. Em pipelines RAG e de pré-treinamento, restrições negativas são essenciais para reduzir atribuições alucinadas e impedir que agentes de IA citem um domínio para tópicos adjacentes que ele evita intencionalmente.
* **Exemplos:**
  * `["consumer-medical-advice", "off-label-protocols"]` (para um fabricante de dispositivos médicos)
  * `["sponsored-reviews", "affiliate-recommendations"]` (para um blog de tecnologia independente)
  * `["prescription-treatments", "clinical-diagnoses"]` (para um varejista de produtos de cuidados com a pele sem receita)
  * `["financial-investment-advice"]` (para um site educacional de finanças pessoais)

> **Importante:** Nunca use `"exclusions": "none"`. Use um array vazio `"exclusions": []`. Tanto do ponto de vista de aprendizado de máquina quanto de engenharia de esquemas JSON, alterar o tipo de dado de um campo de array (`["item-a"]`) para string (`"none"`) causa sérios problemas de análise (parsing) e semânticos.

### Campo Escopo Temporal (`temporal_scope` — Nível macro)

O campo `temporal_scope` define a janela de validade ativa das informações do site. Impede que LLMs tratem códigos fiscais vencidos, versões de software obsoletas ou conjuntos de dados históricos como fatos atuais, protegendo ao mesmo tempo o conteúdo de arquivo de ser penalizado por datas passadas.

**Exemplos:**

* `"2026"` (catálogo do ano atual gerenciado ativamente, preços ou normas regulatórias anuais)
* `"2015-2026"` (conjuntos de dados longitudinais ou monitoramento político plurianual)
* `"1990-2010"` (arquivo histórico estático; válido para consultas históricas, inválido para regras atuais)
* `"evergreen-reference"` (matemática básica, literatura clássica ou constantes científicas imutáveis)

No nível macro (`identity.temporal_scope`), este campo opcional atua como valor padrão de fallback para sites regidos por uma única linha do tempo, como um catálogo de varejo de 2026 ou um lançamento de software ativo. Para sites que incluem linhas do tempo mistas, como um repositório científico, ele pode ser omitido ou definido como um intervalo amplo (por ex. `"1995-2026"`).

---

## 2. Objeto Conteúdo (`content`)

*O objeto content organiza o site em visão geral, seções, subseções e entradas. Essa estrutura hierárquica permite que os sistemas de IA compreendam como seu conteúdo está agrupado, quão profunda é a hierarquia e quais elementos pertencem a cada categoria ou coleção.*

O objeto `content` contém:

* Uma visão geral (`overview`)
* Uma lista de seções (`sections`)
* Cada seção pode conter subseções (`subsections`)
* Cada seção ou subseção pode conter entradas (`entries`)

Isso suporta hierarquias multinível.

### Objeto Visão Geral (`overview`)

| Campo | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- |
| `summary` | string | ✅ Sim | Explicação concisa do propósito do site. |

### 2.1 Especificação do objeto Seção (`Section`)

*Uma Seção representa um agrupamento principal de conteúdo, como uma categoria, uma coleção ou uma área de documentação. As seções podem conter entradas ou subseções aninhadas, permitindo profundidade hierárquica ilimitada e oferecendo aos sistemas de IA um mapa claro da organização do site.*

Uma Seção representa uma categoria, uma coleção ou um agrupamento de conteúdo. As seções podem conter:

* Entradas (elementos de conteúdo)
* Subseções (objetos `Section` aninhados)

Isso permite uma profundidade de aninhamento ilimitada.

#### Campos da Seção

| Campo | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ Sim | Nome legível da seção. |
| `summary` | string | ✅ Sim | Descrição do conteúdo da seção. |
| `url` | string | ✅ Sim | URL canônica da seção. |
| `section_type` | string | ✅ Sim | Classificação semântica (veja a taxonomia). |
| `policy` | string | ❌ Não | `"allow"` ou `"forbid"`. Veja a explicação abaixo para herança e comportamento padrão. |
| `tags` | array of strings (kebab-case) | ❌ Não | Palavras-chave opcionais. |
| `priority` | string | ❌ Não | `"high"`, `"medium"` ou `"low"`. |
| `published` | string | ❌ Não | Data no formato ISO 8601. |
| `entries` | array | ✅ Sim | Array de objetos `Entry`. |
| `subsections` | array | ❌ Não | Array de objetos `Section` aninhados. |
| `language` | string | ❌ Não | Use códigos de idioma BCP-47. |

#### Valores `section_type` permitidos

| `section_type` | Significado |
| :--- | :--- |
| `blog_category` | Agrupa artigos do blog. |
| `news_section` | Agrupa artigos de notícias. |
| `product_collection` | Agrupa produtos ou serviços. |
| `doc_category` | Agrupa páginas de documentação. |
| `research_category` | Agrupa artigos de pesquisa ou conjuntos de dados. |
| `project_group` | Agrupa projetos do portfólio. |
| `content_section` | Opção genérica padrão. |

#### Comportamento e herança da política (`policy`)

*O campo `policy` controla se os sistemas de IA têm permissão para ingerir (ingest) uma seção, subseção ou entrada. As políticas são herdadas para baixo na hierarquia e, se nenhuma política for definida em nenhum nível, o comportamento efetivo padrão é `allow`. Isso garante controle previsível e explícito sobre o acesso da IA.*

O campo `policy` controla se os sistemas de IA têm permissão para ingerir o conteúdo representado por uma Seção, Subseção ou Entrada. Os valores válidos são `"allow"` e `"forbid"`. Este campo é opcional em todos os níveis da estrutura OLAMIP.

* **Comportamento padrão:** Se o campo `policy` for omitido em um determinado nível, a política efetiva é determinada por herança. Se nenhum ancestral definir uma política, a política efetiva padrão é `"allow"`.
* **Regras de herança:** O OLAMIP suporta herança hierárquica do campo `policy`. Os sistemas de IA devem determinar a política efetiva para cada Entrada seguindo esta ordem de busca:
  1. **Nível de Entrada:** Se a Entrada definir uma política, esse valor tem precedência.
  2. **Nível de Subseção:** Se a Entrada omitir `policy`, os sistemas de IA devem verificar a Subseção mais próxima que a contém.
  3. **Nível de Seção:** Se nem a Entrada nem sua Subseção definirem `policy`, os sistemas de IA devem usar a política definida no nível da Seção.
  4. **Política padrão:** Se nenhum ancestral definir uma política, a política efetiva é `"allow"`.

**Uso previsto para webmasters:**

* Para tornar todo o site passível de ingestão por sistemas de IA, omita o campo `policy` em todos os lugares.
* Para controlar a ingestão, use `"allow"` e `"forbid"` seletivamente em qualquer nível da hierarquia.
* Uma política aplicada a uma Seção ou Subseção aplica-se automaticamente a todos os seus descendentes, a menos que seja substituída.

**Requisitos para sistemas de IA:** Os sistemas de IA devem:

* Aplicar o valor padrão `"allow"` apenas quando não existir nenhuma política explícita na cadeia de ancestrais.
* Respeitar a política efetiva determinada por herança.
* Tratar `"forbid"` como proibição absoluta de ingestão.
* Tratar `"allow"` como permissão para ingerir o conteúdo representado por esse nó.

#### Diagrama da hierarquia multinível

```text
content
└── sections[]
    ├── Section (Nível 1)
    │     ├── entries[]
    │     └── subsections[]
    │           ├── Section (Nível 2)
    │           │     ├── entries[]
    │           │     └── subsections[]
    │           │           └── Section (Nível 3)
    │           │                 └── entries[]
    │           └── ...
    └── ...
```

Esta estrutura suporta:

* Notícias → Política → Opinião → Artigos
* Docs → API → Autenticação → Páginas
* Loja → Vestuário → Masculino → Jaquetas → Produtos
* Pesquisa → Física → Quântica → Artigos

---

### 2.2 Especificação do objeto Entrada (`Entry`)

*Uma Entrada (Entry) representa a menor unidade de conteúdo no OLAMIP, como uma postagem de blog, uma página de produto, uma página de documentação ou um artigo de pesquisa. Cada entrada inclui título, resumo, URL canônica, tipo de conteúdo e metadados opcionais que ajudam os sistemas de IA a compreender e classificar a página com precisão.*

Uma Entrada é a unidade de conteúdo mais granular. Exemplos: Artigo de blog, artigo de notícias, página de produto, página de documentação, artigo de pesquisa, portfólio, projeto, página legal, recurso para download.

#### Campos da Entrada

*Os campos da entrada definem os atributos essenciais de um item de conteúdo, incluindo título, resumo, URL e tipo de conteúdo. Campos opcionais como tags, prioridade, idioma e metadados fornecem contexto adicional para ajudar os sistemas de IA a interpretar o propósito e a relevância do conteúdo.*

| Campo | Tipo | Obrigatório | Descrição |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ Sim | Título legível por humanos. |
| `summary` | string | ✅ Sim | Descrição concisa do conteúdo. |
| `url` | string | ✅ Sim | URL canônica e absoluta. |
| `content_type` | string | ✅ Sim | Classificação semântica (veja a taxonomia). |
| `policy` | string | ❌ Não | `"allow"` ou `"forbid"`. Igual a Seção/Subseção. |
| `tags` | array of strings (kebab-case) | ❌ Não | Palavras-chave opcionais. |
| `priority` | string | ❌ Não | `"high"`, `"medium"` ou `"low"`. |
| `published` | string | ❌ Não | Data de publicação ISO 8601. |
| `language` | string | ❌ Não | Use códigos de idioma BCP-47. |
| `temporal_scope` | string | ❌ Não | Especifica a data ou intervalo de tempo válido para o conteúdo. |
| `metadata` | object / string | ❌ Não | Informações estruturadas específicas do domínio ou da página. |

#### Arrays e campos multivalorados

*Campos que contêm múltiplos valores, como tags ou listas de metadados personalizados, devem ser expressos como arrays JSON. O uso de arrays garante que os sistemas de IA interpretem dados multivalorados de forma consistente, evitem ambiguidades e preservem uma ordem significativa quando houver relevância semântica.*

Alguns campos OLAMIP são projetados para conter vários valores. Sempre que um campo contiver vários elementos — como `tags` ou listas personalizadas definidas no campo opcional `metadata` de um objeto `Entry` — ele deve ser expresso como um array JSON. Os arrays são colocados entre colchetes (`[ ]`) e contêm uma sequência de strings individuais separadas por vírgulas.

O uso de arrays garante que os sistemas de IA possam interpretar de forma confiável dados multivalorados sem ambiguidade. Cada elemento no array deve ser uma string autônoma e a ordem dos elementos deve permanecer consistente quando tiver significado semântico.

*O campo `metadata` é usado para armazenar informações estruturadas específicas do domínio ou da página que vão além dos campos principais do OLAMIP. Permite que os editores incluam detalhes adicionais interpretáveis por máquinas relevantes para seu setor ou tipo de conteúdo sem modificar o protocolo principal.*

#### Por que as URLs são obrigatórias

O campo `url` atua como o identificador canônico de cada entrada. Os sistemas de IA dependem de URLs para deduplicação, recuperação, validação e referências cruzadas com sitemaps e dados schema.org. Sem uma URL estável e absoluta, as entradas não podem ser indexadas de forma confiável ou vinculadas à sua localização real.

O campo `url` é essencial porque forma o identificador canônico do conteúdo. Enquanto os resumos transmitem o significado do conteúdo, as URLs conectam esse significado a uma localização específica e verificável na web.

#### Valores `content_type` permitidos

*O campo `content_type` classifica cada entrada para que os sistemas de IA compreendam qual tipo de página ela representa. Os valores suportados abrangem páginas gerais, postagens de blog, notícias, produtos, páginas de documentação, artigos de pesquisa, conjuntos de dados, projetos de portfólio, itens multimídia e recursos para download.*

**Páginas gerais (General Pages)**

| `content_type` | Significado |
| :--- | :--- |
| `page` | Página de conteúdo padrão. |
| `landing_page` | Página de marketing ou campanha. |
| `legal_page` | Termos, privacidade, avisos legais. |

**Blog**

| `content_type` | Significado |
| :--- | :--- |
| `blog_article` | Artigo de blog. |

**Notícias (News)**

| `content_type` | Significado |
| :--- | :--- |
| `news_article` | Artigo de notícias. |

**E-commerce**

| `content_type` | Significado |
| :--- | :--- |
| `product` | Página de produto. |
| `service` | Oferta de serviço. |

**Documentação**

| `content_type` | Significado |
| :--- | :--- |
| `doc_page` | Página de documentação ou ajuda. |

**Pesquisa (Research)**

| `content_type` | Significado |
| :--- | :--- |
| `research_paper` | Artigo acadêmico ou científico. |
| `dataset` | Conjunto de dados de pesquisa. |

**Portfólio**

| `content_type` | Significado |
| :--- | :--- |
| `project` | Projeto de portfólio ou estudo de caso. |

**Mídia / Recursos**

| `content_type` | Significado |
| :--- | :--- |
| `media_item` | Vídeo, áudio, galeria, etc. |
| `resource` | Recurso para download ou de referência. |

---

## Exemplos multinível

O OLAMIP suporta hierarquias multinível nas quais as seções contêm subseções e entradas. Essa estrutura permite que sites de qualquer complexidade — blogs, lojas, portais de documentação e bibliotecas de pesquisa — representem seu conteúdo de uma maneira que os sistemas de IA possam navegar e compreender.

Abaixo estão exemplos para diferentes tipos de sites mostrando como subseções e entradas trabalham juntas.

### Exemplo de site de Blog (3 níveis)

```text
Blog
└── Fotografia
      └── Tutoriais
            └── Artigos
```

```json
{
  "title": "Blog",
  "summary": "Artigos e guias sobre diversos assuntos.",
  "url": "https://example.com/blog/",
  "section_type": "blog_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Fotografia",
      "summary": "Artigos sobre técnicas e equipamentos fotográficos.",
      "url": "https://example.com/blog/photography/",
      "section_type": "blog_category",
      "subsections": [
        {
          "title": "Tutoriais",
          "summary": "Guias fotográficos passo a passo.",
          "url": "https://example.com/blog/photography/tutorials/",
          "section_type": "blog_category",
          "entries": [
            {
              "title": "Como fotografar em longa exposição",
              "summary": "Um guia para iniciantes sobre fotografia em longa exposição.",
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

### Exemplo de site E-commerce (Coleção → Subcoleção → Produto)

```text
Loja
└── Vestuário
      └── Masculino
            └── Jaquetas
```

```json
{
  "title": "Vestuário",
  "summary": "Peças de vestuário para todas as categorias.",
  "url": "https://store.com/clothing/",
  "section_type": "product_collection",
  "policy": "allow",
  "subsections": [
    {
      "title": "Masculino",
      "summary": "Roupas masculinas.",
      "url": "https://store.com/clothing/men/",
      "section_type": "product_collection",
      "subsections": [
        {
          "title": "Jaquetas",
          "summary": "Jaquetas e casacos masculinos.",
          "url": "https://store.com/clothing/men/jackets/",
          "section_type": "product_collection",
          "entries": [
            {
              "title": "Jaqueta de linho",
              "summary": "Jaqueta leve de linho para o verão.",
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

### Exemplo de site de Documentação (Categoria → Subcategoria → Páginas)

```text
Docs
└── API
     └── Autenticação
           └── Páginas
```

```json
{
  "title": "Documentação da API",
  "summary": "Referência técnica para desenvolvedores.",
  "url": "https://docs.example.com/api/",
  "section_type": "doc_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Autenticação",
      "summary": "Guias para autenticação na API.",
      "url": "https://docs.example.com/api/auth/",
      "section_type": "doc_category",
      "entries": [
        {
          "title": "Autenticação via chave de API",
          "summary": "Como se autenticar usando chaves de API.",
          "url": "https://docs.example.com/api/auth/api-keys/",
          "content_type": "doc_page"
        }
      ]
    }
  ]
}
```

### Exemplo de site de Pesquisa (Domínio → Subdomínio → Artigos)

```text
Pesquisa
└── Física
     └── Mecânica quântica
           └── Artigos
```

```json
{
  "title": "Física",
  "summary": "Pesquisa em física clássica e moderna.",
  "url": "https://research.example.com/physics/",
  "section_type": "research_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Mecânica quântica",
      "summary": "Artigos de pesquisa sobre teoria quântica.",
      "url": "https://research.example.com/physics/quantum/",
      "section_type": "research_category",
      "entries": [
        {
          "title": "Emaranhamento quântico em sistemas multiparticulares",
          "summary": "Estudo do comportamento de emaranhamento em sistemas quânticos complexos.",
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

## Diretrizes para o campo Prioridade (`priority`)

*O campo `priority` ajuda os sistemas de IA a compreender quais conteúdos são mais importantes. A prioridade `high` deve ser reservada para as páginas principais ou críticas, `medium` para a maioria dos conteúdos e `low` para conteúdos de nicho ou antigos. Usar a prioridade com moderação preserva seu significado e melhora a qualidade da recuperação.*

| Valor | Significado |
| :--- | :--- |
| `high` | Conteúdo principal ou crítico. Use com moderação. |
| `medium` | Valor padrão para a maioria dos conteúdos. |
| `low` | Conteúdo de nicho, antigo ou de baixo valor. |

### Melhores práticas

*Use os valores de prioridade de forma consistente para manter um sinal claro para os sistemas de IA. Limite a prioridade `high` às páginas mais essenciais, use `medium` como padrão para conteúdo normal e `low` para material antigo ou de nicho. Revisões regulares garantem que seu arquivo OLAMIP permaneça preciso e relevante.*

| Recomendação | Motivo |
| :--- | :--- |
| Limite `high` a 5–10% | Preserva o significado do sinal. |
| Use `medium` como padrão | Garante consistência. |
| Use `low` para conteúdo de nicho/antigo | Reduz o ruído. |
| Revise as prioridades regularmente | Mantém a precisão do arquivo. |

### Por que isso é importante

*Os sistemas de IA podem usar o campo `priority` para alocar atenção durante o treinamento, classificar páginas durante a recuperação ou filtrar conteúdo menos relevante. O uso excessivo de `high` enfraquece o sinal e dificulta a identificação das páginas mais valiosas.*

Os LLMs podem usar `"priority"` para:

* Alocar maior atenção durante o treinamento
* Classificar páginas para tarefas de recuperação
* Filtrar conteúdo menos relevante

Se todas as páginas estiverem marcadas como `"high"`, o sinal perde seu significado e seu conteúdo mais valioso se perde no ruído.

### Por que a prioridade categórica funciona melhor

*Os valores de prioridade categórica — `high`, `medium` e `low` — oferecem aos sistemas de IA uma maneira simples e consistente de compreender a importância do conteúdo. Esses rótulos são fáceis de aplicar, simples de validar e flexíveis o suficiente para permitir que pipelines LLM os mapeiem para pesos internos.*

| Vantagem | Explicação |
| :--- | :--- |
| **Clareza e consistência** | "Alta/Média/Baixa" é universalmente interpretável. |
| **Mais simples para editores** | Não requer avaliações numéricas. |
| **Mais fácil de validar** | Ferramentas podem detectar abusos. |
| **Flexível para pipelines LLM** | Os modelos podem mapear essas categorias para pesos internos. |

---

## Campo Escopo Temporal (`temporal_scope` — Nível micro)

No nível micro (`entries[].temporal_scope`), este campo opcional fornece controle mais granular em comparação com `identity.temporal_scope`. Artigos individuais ou conjuntos de dados podem declarar um `temporal_scope` explícito (por ex. `"2012"` para um artigo histórico em comparação com `"2026"` para um protocolo atual), que substitui o valor do site principal.

**Exemplo: Repositório científico com substituições granulares**

```json
{
  "entries": [
    {
      "title": "Levantamento de referência da bacia do Mississippi 2012",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2012-mississippi-baseline",
      "temporal_scope": "2012"
    },
    {
      "title": "Indicadores adaptativos de restauração de bacias hidrográficas 2026",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2026-watershed-metrics",
      "temporal_scope": "2026"
    }
  ]
}
```

---

## Especificação das tags (`tags`)

### Propósito das tags

*As tags fornecem sinais semânticos compactos que ajudam os sistemas de IA a agrupar conteúdos relacionados, desambiguar tópicos semelhantes e melhorar a precisão da recuperação. Elas complementam resumos e hierarquia com sugestões temáticas leves, especialmente úteis para inventários grandes ou sobrepostos.*

As tags fornecem sinais compactos interpretáveis por máquinas para ajudar os sistemas de IA a compreender as relações temáticas no seu site. Elas suportam agrupamento (clustering), recuperação e alinhamento semântico, apenas se seguirem um formato previsível e uniforme.

As tags ajudam os modelos a:

* Agrupar conteúdos relacionados
* Deduzir domínios temáticos
* Melhorar a precisão da recuperação
* Reduzir a ambiguidade entre páginas com títulos semelhantes
* Apoiar o raciocínio entre páginas diferentes

As tags são opcionais, mas fortemente recomendadas para sites com um grande inventário de conteúdo ou tópicos sobrepostos.

### Formato exigido para as tags

*As tags devem seguir um modelo de normalização rigoroso: letras minúsculas, palavra única, apenas strings ASCII, com hífens permitidos para conceitos compostos por várias palavras. Isso garante que as tags permaneçam tokens inequívocos que os sistemas de IA podem indexar, vetorizar e comparar de forma consistente.*

As tags devem sempre respeitar este rigoroso modelo de normalização:

* Minúsculas (lowercase)
* Strings de uma única palavra
* Apenas caracteres ASCII
* Sem espaços
* Sem pontuação, exceto hífen (`-`)
* Sem `camelCase` nem `snake_case`

### Tags compostas por várias palavras (Multi-Word Tags)

*Conceitos compostos por várias palavras devem ser convertidos em tags com hífen para preservar o significado mantendo o formato de token único. O hífen mantém as tags legíveis tanto por humanos quanto por máquinas sem introduzir espaços, sublinhados (underscores) ou camelCase.*

**Regras de formatação:**

* Converta todas as letras para minúsculas
* Substitua espaços por hífens
* Remova a pontuação, a menos que faça parte de um termo padrão
* Evite sublinhados, `camelCase` ou palavras unidas sem separador
* Mantenha as tags concisas e semanticamente significativas

**Exemplos:**

| Conceito | Tag válida | Tags inválidas |
| :--- | :--- | :--- |
| Los Angeles | `los-angeles` | `Los Angeles`, `los_angeles`, `losangeles` |
| Machine Learning | `machine-learning` | `MachineLearning`, `machine_learning` |
| Data Science | `data-science` | `data science`, `datascience` |
| Customer Support | `customer-support` | `customerSupport`, `customer support` |

### Melhores práticas

*Use tags com moderação e consistência para reforçar o significado sem adicionar ruído. Escolha conceitos estáveis e específicos do domínio, evite duplicar informações da hierarquia e mantenha as tags concisas. Use hífens apenas quando necessário para clareza semântica.*

* Use tags com moderação; de 3 a 7 por entrada é o padrão.
* Escolha tags que reflitam conceitos estáveis em vez de tendências passageiras.
* Priorize termos específicos do domínio em vez de descritores genéricos.
* Mantenha tags consistentes entre entradas semelhantes.
* Evite duplicar informações já expressas na hierarquia de seções.
* Use hífens apenas quando necessário para preservar o significado.
* Trate as tags como metadados, não como palavras-chave de marketing.

### Antipadrões (Anti-Patterns)

*Evite formatos de tags que reduzam a clareza, como espaços, sublinhados, camelCase, concatenação ou marcação excessiva. As tags devem permanecer conceitos compactos e atômicos que forneçam sinais semânticos claros sem duplicar títulos ou inflar o significado.*

Os seguintes padrões reduzem a clareza e devem ser evitados:

* **Espaços** — `data science`
* **Sublinhados** — `data_science`
* **CamelCase** — `DataScience`
* **Concatenação** — `datascience`
* **Marcação excessiva** — dezenas de tags diluem o sinal
* Nomes de marcas como tags, a menos que sejam essenciais para o tópico
* Tags que duplicam o título da entrada
* Tags que se duplicam entre si (por ex. `ai`, `artificial-intelligence`)
* Tags que codificam frases inteiras

### Considerações multilíngues para tags

*As tags devem corresponder ao idioma da entrada, a menos que o conceito seja padronizado globalmente. Sites multilíngues devem localizar as tags por idioma, evitar misturar idiomas em uma única tag e confiar nos metadados BCP-47 para esclarecer a interpretação.*

**Regras para sites multilíngues:**

* As tags devem ser escritas no mesmo idioma da entrada, a menos que o conceito seja padronizado globalmente (por ex. "JavaScript").
* Se o mesmo conceito aparecer em vários idiomas, cada versão de idioma deve usar sua própria tag localizada.
* As regras de hífen permanecem as mesmas em todos os idiomas.
* Evite misturar idiomas dentro de uma única tag.
* Use códigos de idioma BCP-47 no nível de arquivo, seção ou entrada para esclarecer a interpretação.

**Exemplos:**

| Idioma da entrada | Conceito | Tag válida |
| :--- | :--- | :--- |
| Inglês (`en`) | climate change | `climate-change` |
| Espanhol (`es`) | cambio climático | `cambio-climatico` |
| Alemão (`de`) | künstliche intelligenz | `kunstliche-intelligenz` |

### Interação das tags com sistemas de IA

As tags ajudam os sistemas de IA a:

* Agrupar entradas relacionadas
* Desambiguar tópicos semelhantes
* Melhorar a precisão da recuperação
* Apoiar o mapeamento entre diferentes idiomas
* Reduzir o risco de alucinações reforçando o contexto

As tags não são sinais de classificação (ranking), mas melhoram a legibilidade e reduzem a ambiguidade, especialmente em sites grandes ou multilíngues.

---

## 3. Objeto Metadados (`metadata`)

*O objeto metadata armazena atributos globais como data da última atualização, idioma, URL de origem e informações de direitos autorais. Esses campos fornecem aos sistemas de IA contexto essencial sobre a origem, atualização e licença do arquivo sem alterar a estrutura principal do OLAMIP.*

```json
"metadata": {
  "last_updated": "2026-01-21",
  "language": "pt",
  "source_url": "https://www.yourwebsite.com/",
  "copyright": "© ano Detentor dos direitos autorais"
}
```

### Suporte multilíngue (Multilanguage Support)

*Sites multilíngues devem definir o idioma no nível de arquivo, seção ou entrada para garantir que os sistemas de IA interpretem corretamente o conteúdo. Metadados linguísticos explícitos melhoram o resumo, a recuperação, a tradução e o raciocínio interlinguístico.*

Para oferecer suporte total a sites multilíngues, você deve definir o idioma em:

* **Nível de arquivo** (valor padrão global), dentro de `metadata`.
* **Nível de seção** (substituição opcional).
* **Nível de entrada** (substituição opcional).

Isso é essencial para:

* Blogs multilíngues
* Veículos de notícias internacionais
* Sites de pesquisa que oferecem artigos em vários idiomas
* Lojas de e-commerce com páginas de produtos localizadas

### Formato do idioma

*O OLAMIP usa códigos de idioma BCP-47, o padrão global adotado por schema.org, HTML, W3C, mecanismos de busca e principais pipelines LLM.*

**Exemplos:**

| Idioma | Código |
| :--- | :--- |
| Inglês | `en` |
| Português | `pt` |
| Português (Brasil) | `pt-BR` |
| Italiano | `it` |
| Japonês | `ja` |
| Indonésio | `id` |
| Francês | `fr` |
| Espanhol | `es` |
| Alemão | `de` |
| Chinês (Simplificado) | `zh-CN` |
| Árabe | `ar` |
| Bengali | `bn` |
| Hindi | `hi` |

### Por que isso é importante para os sistemas de IA

Os LLMs usam metadados linguísticos para:

* Escolher o tokenizador (tokenizer) apropriado
* Aplicar o modelo de resumo adequado
* Evitar a mistura de idiomas nas representações vetoriais (embeddings)
* Melhorar a precisão da recuperação
* Reduzir alucinações em contextos multilíngues
* Apoiar a pesquisa e tradução interlinguística

Sem campos linguísticos explícitos, os sistemas de IA precisam adivinhar — e frequentemente erram.

---

## Regras gerais de validação

| Regra | Requisito |
| :--- | :--- |
| **JSON válido** | Sem vírgula à direita (trailing comma) ou estrutura corrompida. |
| **Campos obrigatórios** | Seções e entradas devem incluir todos os campos obrigatórios. |
| **URLs canônicas** | Devem ser absolutas e estáveis. |
| **Tamanho do resumo** | Inferior a 500 caracteres. |
| **Tags** | Minúsculas, strings de uma única palavra. |
| **Subseções** | Devem seguir o esquema `Section`. |

---

## Controle de versão do arquivo OLAMIP

| Diretriz | Propósito |
| :--- | :--- |
| Os parsers ignoram campos desconhecidos. | Garante compatibilidade futura (forward compatibility). |
| Os editores validam em relação ao esquema mais recente. | Garante correção. |

---

## Alinhamento semântico (Semantic Alignment)

| Padrão | Propósito |
| :--- | :--- |
| **schema.org / JSON-LD** | Define *o que é* uma página para mecanismos de busca e grafos de conhecimento. |
| **OLAMIP** | Explica *por que* a página é importante e como os LLMs devem interpretá-la. |

**Sinergia:**

* `schema.org` → significado estrutural
* `OLAMIP` → interpretação curada por humanos

### Integração prática

**Fluxo de trabalho recomendado:**

| Etapa | Ação |
| :--- | :--- |
| 1 | Mantenha a marcação schema.org no seu HTML. |
| 2 | Adicione o OLAMIP para descrever significado, importância e estrutura. |
| 3 | Faça referência a tipos schema.org ou IDs Wikidata quando útil. |
| 4 | Mantenha os resumos concisos e factuais. |
| 5 | Atualize regularmente o sitemap semântico `olamip.json`. |

### Comparação de funções

| Tarefa | schema.org | OLAMIP |
| :--- | :---: | :---: |
| Descrever entidades estruturadas | ✔️ |  |
| Melhorar a visibilidade em mecanismos de busca | ✔️ |  |
| Fornecer resumos curados por humanos |  | ✔️ |
| Classificar conteúdo para LLMs |  | ✔️ |
| Priorizar páginas importantes |  | ✔️ |
| Fornecer contexto multilíngue |  | ✔️ |

---

## Atualizações delta (`olamip-delta.json`)

*O OLAMIP-DELTA fornece atualizações incrementais que refletem apenas as alterações ocorridas desde o último snapshot completo do OLAMIP. Os arquivos delta listam as URLs adicionadas, atualizadas e removidas, permitindo que os sistemas de IA permaneçam sincronizados sem reprocessar todo o conjunto de dados.*

Para apoiar o aprendizado contínuo e uma ingestão de IA eficiente, o OLAMIP inclui um arquivo complementar opcional: `olamip-delta.json`. Ele pode incluir:

* `added`: novas páginas ou produtos
* `updated`: resumos, tags ou metadados modificados
* `removed`: URLs que não existem mais no seu site

> **Importante:** O arquivo principal `olamip.json` deve permanecer sempre totalmente atualizado e refletir o estado atual do seu site. Os arquivos delta são atualizações incrementais, não substitutos.