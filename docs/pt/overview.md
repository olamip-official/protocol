# Visão geral do OLAMIP

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

## Open Language‑Aligned Machine‑Interpretable Protocol

O OLAMIP é um padrão aberto que permite que sites se comuniquem de forma clara e intencional com sistemas de IA. Em vez de forçar modelos de linguagem grandes (LLMs) a adivinhar o significado a partir de códigos HTML, CSS e JavaScript confusos, o OLAMIP fornece uma representação limpa, estruturada e interpretável por máquinas do conteúdo mais importante do seu site.

Este documento fornece uma introdução de alto nível ao propósito, filosofia, formato de arquivo e modelo de atualização do OLAMIP.

---

## 1. Por que o OLAMIP foi criado

Os sites modernos são construídos para navegadores, não para IA. Como resultado, os LLMs enfrentam dificuldades com:

* HTML sobrecarregado de layout
* Conteúdo renderizado via JavaScript
* Menus de navegação, anúncios e textos repetitivos (boilerplate)
* Páginas duplicadas ou irrelevantes

Os LLMs *já* rastreiam seu site, mas frequentemente o interpretam mal. O OLAMIP resolve isso fornecendo aos sistemas de IA exatamente o que eles precisam:

* Um arquivo JSON leve (`/olamip.json`)
* Resumos limpos e curados por humanos
* Metadados estruturados
* URLs canônicas
* Uma hierarquia clara de seções, subseções e entradas

Ao adotar o OLAMIP, você assume o controle sobre como a IA entende e representa seu conteúdo.

---

## 2. Filosofia central: Amigável para humanos + Amigável para máquinas

O OLAMIP é projetado como uma ponte de comunicação entre humanos e IA. Cada parte do protocolo deve ser:

| Princípio | Amigável para humanos | Amigável para máquinas |
| --- | --- | --- |
| Formato de arquivo | Fácil de escrever e validar | JSON estrito e previsível |
| Nomes de campos | Intuitivos e autoexplicativos | Em minúsculas, conformes ao esquema |
| Resumos | Linguagem clara e alinhada à marca | Concisos, factuais, semanticamente ricos |
| Sistema de prioridade | Rótulos simples (`"high"`, `"medium"`, `"low"`) | Mapeáveis para pesos de classificação |
| Documentação | Guias em linguagem simples | Esquemas JSON, regras de validação |
| Ferramentas | Geradores, plugins de CMS | Ferramentas CLI, parsers, suítes de teste |

* **Para humanos:** O OLAMIP deve ser fácil de adotar sem profundo conhecimento técnico.
* **Para máquinas:** O OLAMIP deve ser estruturado, previsível e livre de ambiguidades.

---

## 3. O arquivo OLAMIP (`/olamip.json`)

Um arquivo OLAMIP é um documento JSON estruturado hospedado em:

`https://yourdomain.com/olamip.json`

Ele contém:

* `protocol` — deve ser `"OLAMIP"`
* `version` — versão do protocolo
* `identity` — quem você é
* `content` — a hierarquia estruturada do seu site
* `metadata` — idioma, última atualização e outros campos globais

### 3.1 Tags de descoberta (Discovery Tags)

Para garantir que os sistemas de IA possam localizar seu arquivo OLAMIP de forma confiável, inclua ambas as tags:

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

Usar ambas oferece redundância, compatibilidade e preparação para o futuro.

---

## 4. Estrutura do arquivo

### 4.1 Objeto de identidade (`identity`)

Descreve o site ou organização:

* `name` — obrigatório
* `type` — obrigatório
* `canonical_description` — obrigatório
* `canonical_context` — obrigatório
* `temporal_scope` — opcional
* `tags` — opcional

#### 4.1.1 Objeto de contexto canônico (`canonical_context`)

Define o assunto do site, o propósito editorial, o nível de autoridade, o público-alvo e as exclusões de conteúdo.

* `statement` — obrigatório
* `epistemic_status` — obrigatório
* `intended_audience` — obrigatório
* `exclusions` — obrigatório

### 4.2 Objeto de conteúdo (`content`)

Contém:

* Um `overview` (visão geral)
* `sections` (seções)
* `subsections` opcionais (subseções)
* `entries` (as unidades de conteúdo mais granulares)

Isso suporta uma profundidade de aninhamento ilimitada.

### 4.3 Seções (`sections`)

Uma seção agrupa conteúdo relacionado. Os campos obrigatórios incluem:

* `title`
* `summary`
* `url`
* `section_type`

Os campos opcionais incluem:

* `policy` (`"allow"` ou `"forbid"`)
* `tags`
* `priority`
* `published`
* `language`
* `subsections`
* `entries`

**Herança de política:**\
Se omitida, a política é herdada dos nós ancestrais. O valor padrão é `"allow"`.

### 4.4 Entradas (`entries`)

As entradas representam itens de conteúdo individuais, como:

* Artigos de blog
* Notícias
* Produtos
* Páginas de documentação
* Artigos científicos
* Itens de mídia

Campos obrigatórios:

* `title`
* `summary`
* `url`
* `content_type`

Campos opcionais:

* `policy`, `tags`, `priority`, `published`, `language`, `temporal_scope`, `metadata`

As URLs são obrigatórias porque identificam o conteúdo de forma única e permitem que os sistemas de IA verifiquem, removam duplicatas e façam referências cruzadas de páginas.

---

## 5. Metadados e suporte a idiomas

O objeto de metadados (`metadata`) pode incluir:

```json
{
  "last_updated": "2026-01-21",
  "language": "pt",
  "source_url": "https://www.yourwebsite.com/",
  "copyright": "© 2026 Example"
}
```

### Suporte multilíngue

O idioma pode ser definido no:

* Nível do arquivo
* Nível da seção
* Nível da entrada

Use códigos de idioma BCP‑47 (por exemplo, `en`, `pt`, `pt-BR`, `es`, `zh-CN`).

Isso ajuda os sistemas de IA a:

* Escolher os tokenizadores corretos
* Evitar misturar idiomas
* Melhorar a precisão de recuperação (retrieval)
* Reduzir alucinações

---

## 6. Tags e prioridade

### 6.1 Tags (`tags`)

As tags fornecem pistas semânticas leves. Elas devem ser:

* Em minúsculas
* De uma única palavra
* Caracteres ASCII
* Com hífen para conceitos de várias palavras
* Consistentes entre as entradas

Exemplos:

| Conceito | Tag válida |
| --- | --- |
| Los Angeles | `los-angeles` |
| Machine Learning | `machine-learning` |
| Data Science | `data-science` |

As tags ajudam os sistemas de IA a agrupar, desambiguar e recuperar conteúdo com mais precisão.

### 6.2 Prioridade (`priority`)

Valores:

* `high` — conteúdo principal (carro-chefe)
* `medium` — padrão
* `low` — conteúdo de nicho ou desatualizado

Use `high` com moderação (5–10% das entradas).

---

## 7. Atualizações delta (`olamip-delta.json`)

Os sites evoluem constantemente. O OLAMIP suporta atualizações incrementais por meio de um arquivo complementar opcional:

`/olamip-delta.json`

Este arquivo contém apenas:

* Entradas adicionadas
* Entradas atualizadas
* URLs removidas

### 7.1 Por que as atualizações delta são importantes

* Os sistemas de IA permanecem atualizados sem reprocessar o arquivo inteiro.
* Grandes catálogos permanecem gerenciáveis.
* As atualizações se propagam rapidamente.
* Nenhuma alteração é perdida.

### 7.2 Janela delta contínua (Recomendado)

Mantenha todos os deltas dos últimos 7 a 30 dias em um único arquivo.\
Os sistemas de IA os aplicam cronologicamente para permanecerem sincronizados.

### 7.3 Arquivos delta versionados (Alternativa)

Publique arquivos separados:

`/olamip-delta-2026-03-01.json`\
`/olamip-delta-2026-03-02.json`\
...

Ideal para sites de alto volume (notícias, e-commerce, documentação).

### 7.4 Descoberta

Apenas o arquivo OLAMIP principal precisa das tags `<link>` e `<meta>`.\
Os sistemas de IA procuram automaticamente por arquivos delta no mesmo diretório.

---

## 8. OLAMIP vs. Sitemaps tradicionais

* Sitemap XML: "Aqui estão minhas páginas."
* OLAMIP: "Aqui está o que meu site significa."

Sitemaps listam URLs.\
O OLAMIP fornece:

* Resumos
* Tipos de conteúdo
* Hierarquia de seções
* Tags
* Metadados
* Prioridades
* Políticas de ingestão

Junto com o schema.org, o OLAMIP oferece aos sistemas de IA uma compreensão completa e curada por humanos do seu site.

---

## 9. Perguntas frequentes (Resumo)

### O OLAMIP expõe informações privadas?

Não. Ele resume apenas conteúdo disponível publicamente.

### Concorrentes podem usar meu arquivo OLAMIP?

Não mais do que já usam suas páginas públicas.

### Qual o tamanho máximo de um arquivo OLAMIP?

De 1 a 10 MB é o típico.\
Mesmo mais de 3.000 entradas é normal e seguro.

### Com que frequência devo atualizá-lo?

Sempre que o conteúdo mudar — trate-o como um sitemap para IA.

### Preciso atualizar o arquivo principal se usar deltas?

Sim. O `olamip.json` é sempre o snapshot oficial e definitivo.

### Os LLMs realmente vão ler isso?

Sim — esse é o propósito do protocolo.\
Você pode testar com:

```bash
curl -A "GPTBot" https://yourdomain.com/olamip.json
curl -A "ClaudeBot" https://yourdomain.com/olamip.json
curl -A "PerplexityBot" https://yourdomain.com/olamip.json
```

---

## 10. Resumo

O OLAMIP transforma seu site em um mapa de conhecimento interpretável por máquinas:

* `olamip.json` — seu snapshot completo e estruturado
* `olamip-delta.json` — seu log de alterações incrementais
* Seções, subseções, entradas — uma hierarquia clara
* Resumos, tags, prioridades — significado curado por humanos
* Tags de descoberta — ingestão confiável
* Suporte multilíngue — prontidão global

Ao adotar o OLAMIP, você garante que os sistemas de IA entendam seu conteúdo da maneira que você pretende — com precisão, consistência e em escala.