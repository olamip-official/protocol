# Intégration Architecturale des Protocoles MCP et OLAMIP pour la Diffusion de Contenu Web Prêt pour l'IA

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

## 1. Introduction

Les systèmes d'IA modernes bénéficient d'une diffusion de contenu structurée et lisible par machine, plutôt que de s'appuyer uniquement sur l'exploration aveugle (blind crawling), l'extraction heuristique (scraping) ou l'interprétation ad hoc du HTML. Dans cette architecture, **OLAMIP** et **MCP** fonctionnent ensemble pour fournir un pipeline de contenu plus déterministe.

* **OLAMIP / OLAMIP-DELTA :** Une représentation sémantique et hiérarchique du contenu du site web, accompagnée de mises à jour incrémentielles.
* **MCP (Model Context Protocol) :** Un protocole standardisé permettant d'exposer des outils, des ressources et des invites (prompts) aux clients d'IA via des interfaces structurées.

Ensemble, ils prennent en charge un pipeline à fort signal :

`Website → OLAMIP → OLAMIP-DELTA → MCP tools/resources → AI agents / RAG pipelines`

Ce guide décrit comment mettre en œuvre cette architecture d'une manière qui s'aligne sur la sémantique d'OLAMIP et le rôle actuel de MCP en tant que protocole d'intégration.

---

## 2. OLAMIP : La Couche d'Instantané Sémantique

OLAMIP (`olamip.json`) est la représentation faisant autorité et interprétable par machine de la structure du contenu et des métadonnées d'un site web. Il est conçu pour fournir une couche sémantique stable que les systèmes d'IA peuvent utiliser pour l'ingestion, la navigation et l'ancrage (grounding).

### 2.1 Découverte de fichiers

Les éditeurs doivent exposer OLAMIP à l'aide de doubles signaux de découverte :

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

Ces signaux permettent aux robots d'exploration, aux validateurs et aux systèmes d'IA de découvrir le fichier de manière cohérente.

### 2.2 Structure principale du fichier

Un fichier OLAMIP est un document JSON UTF-8 valide comprenant :

* `protocol` : Doit être `"OLAMIP"`.
* `version` : Version du protocole, telle que `"1.0.0"`.
* `identity` : Identité du site ou de l'organisation.
* `content` : Vue d'ensemble, sections, sous-sections et entrées.
* `metadata` : Métadonnées au niveau du fichier telles que la langue et la date de mise à jour.

### 2.3 Objet d'identité (`identity`)

L'objet `identity` définit le site web ou l'organisation représenté par le fichier OLAMIP.

* `name` : Obligatoire.
* `type` : Obligatoire.
* `canonical_description` : Obligatoire.
* `canonical_context` : Obligatoire.
* `temporal_scope` : Facultatif.
* `tags` : Facultatif.

#### 2.3.1 Objet de contexte canonique (`canonical_context`)

L'objet `canonical_context` définit le sujet du site, son objectif éditorial, son niveau d'autorité, son public cible et les exclusions de contenu pour aider les grands modèles de langage (LLM) à interpréter sa portée globale et sa fiabilité.

L'objet `canonical_context` contient :

* `statement` : Obligatoire.
* `epistemic_status` : Obligatoire.
* `intended_audience` : Obligatoire.
* `exclusions` : Obligatoire.

### 2.4 Objet de contenu (`content`)

L'objet `content` contient :

* `overview`
* `sections`
* `subsections` imbriquées
* `entries` feuilles (leaf entries)

Cela prend en charge des hiérarchies à plusieurs niveaux.

### 2.5 Objet de section (`Section`)

Une section représente un regroupement majeur de contenu, tel qu'une catégorie de blog, une catégorie de documentation, une collection de produits ou un groupe de projets.

**Champs obligatoires :**

* `title`
* `summary`
* `url`
* `section_type`
* `entries`

**Champs facultatifs :**

* `policy`
* `tags`
* `priority`
* `published`
* `subsections`
* `language`

**Les valeurs autorisées pour `section_type` incluent :**

* `blog_category`
* `news_section`
* `product_collection`
* `doc_category`
* `research_category`
* `project_group`
* `content_section`

### 2.6 Objet d'entrée (`Entry`)

Une entrée est la plus petite unité de contenu dans OLAMIP.

**Champs obligatoires :**

* `title`
* `summary`
* `url`
* `content_type`

**Champs facultatifs :**

* `policy`
* `tags`
* `temporal_scope`
* `priority`
* `published`
* `language`
* `metadata`

**Les valeurs autorisées pour `content_type` incluent :**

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

### 2.7 Règles d'URL

Le champ `url` est l'identifiant canonique de chaque section ou entrée.

* Il doit être absolu.
* Il doit être stable.
* Il doit être utilisé pour la déduplication et la récupération.
* Il doit pointer vers l'emplacement réel du contenu.

### 2.8 Héritage de politique (`policy`)

Le champ `policy` contrôle si les systèmes d'IA sont autorisés à ingérer une section, une sous-section ou une entrée.

* **Valeurs valides :** `allow`, `forbid`
* **Comportement par défaut :** si aucune politique n'est définie dans la chaîne des ancêtres, la politique effective est `allow`.
* Les politiques sont héritées vers le bas à travers la hiérarchie.
* `forbid` est une interdiction stricte d'ingestion.
* `allow` autorise l'ingestion du nœud représenté.

### 2.9 Tableaux et champs à valeurs multiples

Tout champ contenant plusieurs valeurs doit être représenté sous forme de tableau JSON.

**Exemples :**

* `tags`
* listes personnalisées dans `metadata`

**Règles des tableaux :**

* Utilisez des crochets (`[]`).
* Utilisez des valeurs séparées par des virgules.
* Chaque élément doit être une chaîne de caractères autonome.
* Préservez l'ordre lorsque celui-ci porte un sens sémantique.

### 2.10 Objet de métadonnées (`metadata`)

L'objet `metadata` au niveau du fichier peut stocker des attributs tels que :

* `last_updated`
* `language`
* `source_url`
* `copyright`

**Exemple :**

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

### 2.11 Prise en charge multilingue

La langue peut être définie au niveau du fichier, de la section ou de l'entrée.

Utilisez les codes **BCP-47** tels que :

* `en`
* `es`
* `fr`
* `de`
* `pt-BR`
* `zh-CN`
* `ar`

**Directives :**

* Faites correspondre les balises (tags) à la langue de l'entrée, sauf si le concept est mondialement standardisé.
* Évitez de mélanger les langues dans une même balise.
* Utilisez les métadonnées de langue pour améliorer la récupération, la traduction et le raisonnement interlinguistique.

### 2.12 Balises (`tags`)

Les balises fournissent des signaux sémantiques compacts qui aident les systèmes d'IA à regrouper le contenu connexe, à lever l'ambiguïté sur des sujets similaires et à améliorer la précision de la récupération.

**Règles :**

* Minuscules (Lowercase).
* Format à jeton unique (Single-token).
* Caractères ASCII uniquement.
* Traits d'union (`-`) autorisés pour les concepts à plusieurs mots.
* Pas d'espaces.
* Pas de ponctuation sauf les traits d'union.
* Pas de `camelCase`.
* Pas de `snake_case`.

**Bonnes pratiques :**

* Utilisez généralement 3 à 7 balises par entrée.
* Préférez des concepts stables et spécifiques au domaine.
* Évitez de dupliquer les informations de hiérarchie.
* Évitez le sur-étiquetage (over-tagging).
* Traitez les balises comme des métadonnées, et non comme des mots-clés marketing.

**Anti-modèles (Anti-patterns) :**

* Espaces.
* Tirets bas (`_`).
* CamelCase.
* Concaténation.
* Balises excessives.
* Balises dupliquant les titres.
* Balises se dupliquant entre elles.

### 2.13 Priorité (`priority`)

Le champ `priority` est un signal d'importance catégoriel.

**Valeurs autorisées :**

* `high`
* `medium`
* `low`

**Recommandations :**

* `high` pour le contenu phare ou critique pour la mission.
* `medium` par défaut pour la plupart des contenus.
* `low` pour le contenu de niche, obsolète ou hérité.
* Gardez `high` rare afin que le signal reste significatif.

### 2.14 Règles de validation

Les fichiers OLAMIP doivent être du JSON valide et respecter des règles structurelles strictes.

* Les champs obligatoires doivent être présents.
* Les URL doivent être canoniques et absolues.
* Les résumés doivent rester concis, idéalement moins de 500 caractères.
* Les sous-sections doivent suivre le schéma `Section`.
* Les analyseurs peuvent ignorer les champs inconnus pour assurer la compatibilité ascendante, tandis que les éditeurs doivent valider par rapport au dernier schéma.

### 2.15 Alignement sémantique

OLAMIP complète `schema.org` et JSON-LD.

* `schema.org` décrit *ce qu'est* une page.
* OLAMIP explique *pourquoi* elle est importante et *comment* les LLM doivent l'interpréter.
* L'utilisation des deux offre une couche de données structurées plus robuste pour les systèmes d'IA.

---

## 3. OLAMIP-DELTA : La Couche de Mise à Jour Incrémentielle

OLAMIP-DELTA (`olamip-delta.json`) est un fichier compagnon facultatif qui contient uniquement les modifications depuis la dernière actualisation. Il permet aux systèmes d'IA de mettre à jour leur index sans retraiter l'intégralité de l'instantané OLAMIP.

### 3.1 Objectif des deltas

Les fichiers delta aident les systèmes d'IA à rester synchronisés avec les modifications en direct du site web, telles que :

* Nouvelles pages.
* Pages révisées.
* Pages retirées.
* Nouvelles sections ou sous-sections.
* Modifications structurelles de la hiérarchie.

### 3.2 Opérations delta

**Opérations prises en charge :**

* `added`
* `updated`
* `removed`

**Règles :**

* Les éléments `added` sont des objets OLAMIP complets pour le type concerné.
* Les éléments `updated` peuvent être partiels ou complets.
* Les éléments `removed` contiennent uniquement `url`.
* `url` doit être canonique et absolue.
* Aucune URL ne doit apparaître plus d'une fois dans le même objet delta.

### 3.3 Structure delta

Un objet delta uniforme doit inclure les trois tableaux, même lorsqu'ils sont vides :

```json
{
  "date": "2026-03-02",
  "added": [],
  "updated": [],
  "removed": []
}
```

### 3.4 Règles au niveau du fichier

Pour les fichiers OLAMIP-DELTA :

* `protocol` doit être `"OLAMIP-DELTA"`.
* `version` doit suivre le schéma de version documenté.
* `window_days`, s'il est présent, doit être un entier positif.
* `deltas` ne doit pas être vide.
* Chaque objet delta doit inclure une date ISO 8601.
* Les objets delta doivent être triés par ordre chronologique croissant.

### 3.5 Fenêtre glissante (Rolling window)

Une fenêtre glissante conserve les modifications récentes pendant une période définie, généralement de 7 à 30 jours.

**Pourquoi c'est utile :**

* Cela réduit le risque de mises à jour manquées.
* Cela rend l'ingestion différée plus sûre.
* Cela empêche les fichiers delta de grossir indéfiniment.

**Recommandations typiques :**

* Mises à jour quotidiennes : 7 jours.
* Mises à jour hebdomadaires : 14–30 jours.
* Mises à jour mensuelles : 30–60 jours.
* Sites à fort volume : au moins 30 jours.

### 3.6 Fichiers delta versionnés

Les deltas versionnés stockent un jour par fichier au lieu d'une fenêtre glissante.

**Exemple :**

* `olamip-delta-2026-03-01.json`
* `olamip-delta-2026-03-02.json`
* `olamip-delta-2026-03-03.json`

Cela fonctionne particulièrement bien pour :

* Les sites d'actualités.
* Les grands catalogues.
* La documentation fréquemment mise à jour.

### 3.7 Découverte

Dans le modèle OLAMIP, `olamip.json` est découvert en premier via les balises de découverte standard, et `olamip-delta.json` peut être trouvé dans le même répertoire ou via une convention de nommage convenue.

Une approche d'implémentation sûre consiste à :

1. Découvrir `olamip.json` en premier.
2. Vérifier le même répertoire pour les fichiers delta.
3. Appliquer les deltas glissants ou versionnés selon la stratégie d'empaquetage choisie par le site.

### 3.8 Relation avec l'instantané de base

* `olamip.json` est l'instantané complet faisant autorité.
* `olamip-delta.json` est le journal des modifications incrémentielles.
* Les deltas ne remplacent pas l'instantané complet.

### 3.9 Deltas de section et de sous-section

Le protocole delta s'applique aux sections et sous-sections ainsi qu'aux entrées.

**Exemples :**

* `added` pour les nouvelles sections ou sous-sections.
* `updated` pour les sections ou sous-sections renommées ou révisées.
* `removed` pour les sections ou sous-sections retirées.

**Pour les ajouts au niveau des sections :**

* Incluez un objet de section complet.
* Utilisez une URL canonique absolue.
* Utilisez le bon `section_type`.

**Pour les mises à jour :**

* Incluez `url`.
* Incluez uniquement les champs modifiés, ou l'objet complet.

**Pour les suppressions :**

* Incluez uniquement `url`.

### 3.10 Bonnes pratiques

* Liez la génération des deltas aux événements du CMS ou de déploiement.
* Mettez à jour les deltas dès que le contenu change.
* Maintenez des horodatages précis.
* Conservez un fichier `olamip.json` complet et à jour.
* Utilisez des URL canoniques stables.

---

## 4. MCP : La Couche d'Intégration des Agents

MCP est un protocole standardisé permettant d'exposer des outils, des ressources et des invites (prompts) aux clients d'IA. Il est plus large que la simple récupération de données, mais il doit toujours être décrit comme un protocole d'intégration plutôt que comme un environnement d'exécution d'agents polyvalent.

MCP prend couramment en charge :

* La découverte de capacités (Capability discovery).
* Des schémas d'outils structurés.
* Des sorties structurées.
* Une interaction requête/réponse au niveau du transport.
* Le streaming ou les mises à jour de progression pris en charge par le transport, le cas échéant.
* Des ressources et des invites en plus des outils.

Les sources récentes de MCP indiquent également une orientation plus sans état (stateless) dans la révision `2026-07-28`, avec la suppression des sessions et de l'initialisation du cœur du protocole.

---

## 5. Architecture d'Outils MCP pour OLAMIP

### 5.1 Ensemble d'outils recommandé

| Outil | Objectif |
| :--- | :--- |
| `get_olamip_snapshot` | Récupérer un instantané complet ou un instantané partiel pris en charge. |
| `get_partial_snapshot` | Récupérer des sections, des entrées ou des métadonnées spécifiques. |
| `get_olamip_delta` | Récupérer le dernier fichier delta. |
| `get_delta_since` | Récupérer les mises à jour depuis un horodatage donné. |
| `list_sections` | Énumérer la hiérarchie OLAMIP. |
| `get_entry` | Récupérer une entrée par son URL canonique. |
| `resolve_url` | Récupérer le HTML ou le document canonique pour l'ancrage (grounding). |
| `get_metadata_only` | Renvoyer des métadonnées d'ingestion légères. |
| `subscribe_deltas` | Flux de travail de mise à jour personnalisé facultatif implémenté par le serveur. |

### 5.2 Exigences relatives aux schémas d'outils

Chaque outil doit définir :

* Schéma d'entrée (Input schema).
* Schéma de sortie (Output schema).
* Schéma d'erreur (Error schema).
* Version du schéma (Schema version).
* Prise en charge du streaming, le cas échéant.

### 5.3 Découverte de capacités

Décrivez la gestion des capacités MCP comme une découverte et une sélection de fonctionnalités.

Un client peut demander si le serveur prend en charge :

* Le streaming ou les notifications de progression.
* La récupération d'instantanés partiels.
* La récupération delta par horodatage.
* Des versions spécifiques du schéma.

Le serveur ne doit exposer que les capacités qu'il prend réellement en charge.

---

## 6. Implémentation d'un Serveur MCP pour OLAMIP

### 6.1 Cycle de vie de l'implémentation

1. Définir les outils.
2. Implémenter les gestionnaires (handlers).
3. Déclarer les schémas et les capacités prises en charge.
4. Enregistrer les outils auprès du serveur.
5. Déployer le serveur MCP.
6. Laisser le client se connecter.
7. Laisser le client découvrir les capacités.
8. Exposer les outils pour utilisation.

### 6.2 Responsabilités des gestionnaires

Chaque gestionnaire doit :

* Valider les entrées.
* Renvoyer des sorties validées par le schéma.
* Fournir des erreurs structurées.
* Respecter les indicateurs de capacités prises en charge.
* Prendre en charge la récupération partielle sur demande.
* Prendre en charge le streaming uniquement lorsque le transport et l'implémentation du serveur le permettent.

### 6.3 Options de déploiement

Cibles de déploiement possibles :

* Machine virtuelle dans le cloud (Cloud VM).
* Microservice conteneurisé.
* Backend de CMS.
* Service réseau d'entreprise.
* Intégration en périphérie (Edge-side integration).

Tant que le client peut atteindre le serveur et que le transport choisi est pris en charge, les outils peuvent être découverts et utilisés.

---

## 7. Comment les Systèmes d'IA Utilisent MCP + OLAMIP

### 7.1 Synchronisation initiale

1. Le client découvre les capacités prises en charge.
2. Il récupère un instantané OLAMIP complet ou partiel.
3. Il construit un index sémantique local.
4. Il met l'instantané en cache pour une utilisation ultérieure.

### 7.2 Synchronisation incrémentielle

1. Le client récupère les deltas depuis le dernier horodatage connu, si pris en charge.
2. Ou il interroge périodiquement le dernier fichier delta.
3. Il applique les mises à jour par ordre chronologique.

### 7.3 Récupération de contenu

1. Le client récupère le HTML complet ou le contenu canonique via `resolve_url` lorsqu'un ancrage plus profond est nécessaire.
2. Il peut demander uniquement un contenu partiel si le serveur expose cette option.
3. Il procède ensuite à l'intégration vectorielle (embedding), au résumé ou à l'indexation du contenu.

### 7.4 Intégration RAG

* Les résumés OLAMIP alimentent les pipelines d'embedding et de récupération.
* Les URL canoniques fournissent l'ancrage (grounding).
* Les balises et les priorités aident au classement (ranking).
* Les politiques guident ce qui doit ou ne doit pas être ingéré.

### 7.5 Mises à jour continues

* Les fichiers delta aident à maintenir le système synchronisé.
* Le retraitement peut souvent être réduit.
* La mise en cache et les vérifications de fraîcheur peuvent réduire l'utilisation de la bande passante et des ressources de calcul.

---

## 8. Bonnes pratiques pour les webmasters

### 8.1 Qualité OLAMIP

* Maintenez un JSON propre et validé.
* Gardez les résumés concis.
* Utilisez les URL canoniques de manière cohérente.
* Normalisez les balises.
* Utilisez les codes de langue BCP-47.

### 8.2 Gestion des deltas

* Automatisez la génération des deltas.
* Prenez en charge la récupération delta par horodatage si nécessaire.
* Utilisez des fenêtres glissantes si la simplicité opérationnelle est importante.
* Gardez les règles de suppression déterministes.

### 8.3 Bonnes pratiques pour les serveurs MCP

* Utilisez des noms d'outils descriptifs.
* Déclarez explicitement les versions de schéma.
* Renvoyez des erreurs structurées.
* Prenez en charge le streaming uniquement là où c'est utile et supporté.
* Proposez des points de terminaison d'instantanés partiels lorsqu'il s'agit de grands ensembles de contenu.
* Concevez pour la mise en cache côté client et la validation de la fraîcheur.

### 8.4 Performance

* Utilisez des ETags ou des horodatages le cas échéant.
* Compressez les réponses volumineuses.
* Diffusez les transferts volumineux en streaming si le transport et le serveur le prennent en charge.
* Privilégiez les mises à jour incrémentielles aux transferts complets répétés dans la mesure du possible.

---

## 9. Avantages architecturaux

* **Pas d'exploration aveugle :** Les agents conformes peuvent utiliser des interfaces structurées au lieu de la découverte heuristique.
* **Pas d'extraction heuristique :** Les résumés OLAMIP fournissent directement le sens.
* **Moins d'ambiguïté :** Les URL canoniques et les politiques réduisent les erreurs d'interprétation.
* **Risque d'hallucination réduit :** Les entrées doivent exister dans la source structurée avant d'être traitées comme faisant autorité.
* **Ancrage profond facultatif :** Le HTML complet peut toujours être récupéré si nécessaire.
* **Ingestion déterministe :** Les systèmes d'IA reçoivent des données prévisibles et validées.

---

## 10. Conclusion

MCP et OLAMIP peuvent former la base d'une architecture web prête pour l'IA :

* **OLAMIP** fournit la structure sémantique.
* **OLAMIP-DELTA** fournit les mises à jour incrémentielles.
* **MCP** fournit une interface standardisée pour les outils, les ressources, la découverte et l'accès structuré.

Ensemble, ils peuvent aider les systèmes d'IA à comprendre, indexer et récupérer du contenu avec une plus grande fiabilité et moins d'ambiguïté que la seule exploration aveugle. Ils n'éliminent pas le besoin de validation, de logique d'actualisation ou de récupération de secours, mais ils offrent un modèle d'ingestion beaucoup plus contrôlé.