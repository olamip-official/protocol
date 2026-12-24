# Aperçu d'OLAMIP

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

## Protocole ouvert aligné sur le langage et interprétable par machine (Open Language‑Aligned Machine‑Interpretable Protocol)

OLAMIP est un standard ouvert qui permet aux sites web de communiquer clairement et intentionnellement avec les systèmes d'IA. Au lieu de forcer les grands modèles de langage (LLM) à deviner le sens à partir de HTML, CSS et JavaScript encombrés, OLAMIP fournit une représentation propre, structurée et interprétable par machine du contenu le plus important de votre site.

Ce document propose une introduction de haut niveau à l'objectif, la philosophie, le format de fichier et le modèle de mise à jour d'OLAMIP.

---

## 1. Pourquoi OLAMIP a été créé

Les sites web modernes sont conçus pour les navigateurs, pas pour l'IA. Par conséquent, les LLM rencontrent des difficultés avec :

* Le HTML surchargé de mise en page
* Le contenu généré par JavaScript
* Les menus de navigation, les publicités et le texte répétitif (boilerplate)
* Les pages en double ou non pertinentes

Les LLM explorent *déjà* votre site, mais ils l'interprètent souvent mal. OLAMIP résout ce problème en fournissant aux systèmes d'IA exactement ce dont ils ont besoin :

* Un fichier JSON léger (`/olamip.json`)
* Des résumés clairs et sélectionnés par des humains
* Des métadonnées structurées
* Des URL canoniques
* Une hiérarchie claire de sections, sous-sections et entrées

En adoptant OLAMIP, vous prenez le contrôle sur la manière dont l'IA comprend et représente votre contenu.

---

## 2. Philosophie fondamentale : Convivial pour l'humain + Convivial pour la machine

OLAMIP est conçu comme un pont de communication entre les humains et l'IA. Chaque partie du protocole doit être :

| Principe | Convivial pour l'humain | Convivial pour la machine |
| --- | --- | --- |
| Format de fichier | Facile à écrire et à valider | JSON strict et prévisible |
| Noms de champs | Intuitifs et explicites | Minuscules, conformes au schéma |
| Résumés | Langage clair et aligné avec la marque | Concis, factuels, sémantiquement riches |
| Système de priorité | Étiquettes simples (`"high"`, `"medium"`, `"low"`) | Mappables vers des poids de classement |
| Documentation | Guides en langage simple | Schémas JSON, règles de validation |
| Outillage | Générateurs, plugins CMS | Outils CLI, analyseurs, suites de tests |

* **Pour les humains :** OLAMIP doit être facile à adopter sans expertise technique approfondie.
* **Pour les machines :** OLAMIP doit être structuré, prévisible et sans ambiguïté.

---

## 3. Le fichier OLAMIP (`/olamip.json`)

Un fichier OLAMIP est un document JSON structuré hébergé à l'adresse :

`https://yourdomain.com/olamip.json`

Il contient :

* `protocol` — doit être `"OLAMIP"`
* `version` — version du protocole
* `identity` — qui vous êtes
* `content` — la hiérarchie structurée de votre site
* `metadata` — langue, dernière mise à jour et autres champs globaux

### 3.1 Balises de découverte

Pour garantir que les systèmes d'IA puissent localiser de manière fiable votre fichier OLAMIP, incluez les deux balises :

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

L'utilisation des deux offre redondance, compatibilité et pérennité.

---

## 4. Structure du fichier

### 4.1 Objet Identité (`identity`)

Décrit le site web ou l'organisation :

* `name` — obligatoire
* `type` — obligatoire
* `canonical_description` — obligatoire
* `canonical_context` — obligatoire
* `temporal_scope` — facultatif
* `tags` — facultatif

#### 4.1.1 Objet Contexte canonique (`canonical_context`)

Définit le sujet du site, l'objectif éditorial, le niveau d'autorité, le public cible et les exclusions de contenu.

* `statement` — obligatoire
* `epistemic_status` — obligatoire
* `intended_audience` — obligatoire
* `exclusions` — obligatoire

### 4.2 Objet Contenu (`content`)

Contient :

* Un `overview` (aperçu)
* `sections` (sections)
* `subsections` facultatives (sous-sections)
* `entries` (les unités de contenu les plus granulaires)

Cela prend en charge une profondeur d'imbrication illimitée.

### 4.3 Sections (`sections`)

Une section regroupe du contenu connexe. Les champs obligatoires incluent :

* `title`
* `summary`
* `url`
* `section_type`

Les champs facultatifs incluent :

* `policy` (`"allow"` ou `"forbid"`)
* `tags`
* `priority`
* `published`
* `language`
* `subsections`
* `entries`

**Héritage de politique :**\
Si elle est omise, la politique est héritée des nœuds parents (ancêtres). La valeur par défaut est `"allow"`.

### 4.4 Entrées (`entries`)

Les entrées représentent des éléments de contenu individuels tels que :

* Articles de blog
* Actualités
* Produits
* Pages de documentation
* Articles de recherche
* Éléments multimédias

Champs obligatoires :

* `title`
* `summary`
* `url`
* `content_type`

Champs facultatifs :

* `policy`, `tags`, `priority`, `published`, `language`, `temporal_scope`, `metadata`

Les URL sont obligatoires car elles identifient le contenu de manière unique et permettent aux systèmes d'IA de vérifier, dédupliquer et croiser les pages.

---

## 5. Métadonnées et prise en charge multilingue

L'objet de métadonnées (`metadata`) peut inclure :

```json
{
  "last_updated": "2026-01-21",
  "language": "fr",
  "source_url": "https://www.yourwebsite.com/",
  "copyright": "© 2026 Example"
}
```

### Prise en charge multilingue

La langue peut être définie au :

* Niveau du fichier
* Niveau de la section
* Niveau de l'entrée

Utilisez les codes de langue BCP‑47 (par exemple, `en`, `fr`, `es`, `pt-BR`, `zh-CN`).

Cela aide les systèmes d'IA à :

* Choisir les bons tokenizers
* Éviter le mélange de langues
* Améliorer la précision de la récupération d'informations
* Réduire les hallucinations

---

## 6. Tags et priorité

### 6.1 Tags (`tags`)

Les tags fournissent des indices sémantiques légers. Ils doivent être :

* En minuscules
* En un seul mot
* En caractères ASCII
* Séparés par des tirets pour les concepts à plusieurs mots
* Cohérents sur toutes les entrées

Exemples :

| Concept | Tag valide |
| --- | --- |
| Los Angeles | `los-angeles` |
| Machine Learning | `machine-learning` |
| Data Science | `data-science` |

Les tags aident les systèmes d'IA à regrouper, désambiguïser et récupérer le contenu avec plus de précision.

### 6.2 Priorité (`priority`)

Valeurs :

* `high` — contenu phare ou essentiel
* `medium` — valeur par défaut
* `low` — contenu de niche ou obsolète

Utilisez `high` avec modération (5 à 10 % des entrées).

---

## 7. Mises à jour delta (`olamip-delta.json`)

Les sites web évoluent constamment. OLAMIP prend en charge les mises à jour incrémentales via un fichier compagnon facultatif :

`/olamip-delta.json`

Ce fichier contient uniquement :

* Les entrées ajoutées
* Les entrées mises à jour
* Les URL supprimées

### 7.1 Pourquoi les mises à jour delta sont importantes

* Les systèmes d'IA restent à jour sans retraiter le fichier complet.
* Les grands catalogues restent gérables.
* Les mises à jour se propagent rapidement.
* Aucun changement n'est manqué.

### 7.2 Fenêtre delta glissante (Recommandé)

Conservez tous les deltas des 7 à 30 derniers jours dans un seul fichier.\
Les systèmes d'IA les appliquent chronologiquement pour rester synchronisés.

### 7.3 Fichiers delta versionnés (Alternative)

Publiez des fichiers séparés :

`/olamip-delta-2026-03-01.json`\
`/olamip-delta-2026-03-02.json`\
...

Idéal pour les sites à fort volume (actualités, e-commerce, documentation).

### 7.4 Découverte

Seul le fichier OLAMIP principal nécessite les balises `<link>` et `<meta>`.\
Les systèmes d'IA recherchent automatiquement les fichiers delta dans le même répertoire.

---

## 8. OLAMIP vs sitemaps traditionnels

* Sitemap XML : « Voici mes pages. »
* OLAMIP : « Voici ce que signifie mon site. »

Les sitemaps listent des URL.\
OLAMIP fournit :

* Des résumés
* Des types de contenu
* Une hiérarchie de sections
* Des tags
* Des métadonnées
* Des priorités
* Des politiques d'ingestion

Combiné à schema.org, OLAMIP offre aux systèmes d'IA une compréhension complète et sélectionnée par des humains de votre site.

---

## 9. Foire aux questions (Résumé)

### OLAMIP expose-t-il des informations privées ?

Non. Il résume uniquement le contenu accessible au public.

### Les concurrents peuvent-ils utiliser mon fichier OLAMIP ?

Pas plus qu'ils n'utilisent déjà vos pages publiques.

### Quelle taille peut avoir un fichier OLAMIP ?

Une taille de 1 à 10 Mo est typique.\
Même plus de 3 000 entrées est normal et sûr.

### À quelle fréquence dois-je le mettre à jour ?

Chaque fois que le contenu change — traitez-le comme un sitemap pour l'IA.

### Dois-je mettre à jour le fichier principal si j'utilise des deltas ?

Oui. `olamip.json` est toujours l'instantané de référence.

### Les LLM vont-ils vraiment lire ceci ?

Oui — c'est le but du protocole.\
Vous pouvez tester avec :

```bash
curl -A "GPTBot" https://yourdomain.com/olamip.json
curl -A "ClaudeBot" https://yourdomain.com/olamip.json
curl -A "PerplexityBot" https://yourdomain.com/olamip.json
```

---

## 10. Résumé

OLAMIP transforme votre site web en une carte de connaissances interprétable par machine :

* `olamip.json` — votre instantané complet et structuré
* `olamip-delta.json` — votre journal de modifications incrémentales
* Sections, sous-sections, entrées — une hiérarchie claire
* Résumés, tags, priorités — un sens sélectionné par des humains
* Balises de découverte — une ingestion fiable
* Prise en charge multilingue — une préparation mondiale

En adoptant OLAMIP, vous vous assurez que les systèmes d'IA comprennent votre contenu comme vous le souhaitez — de manière précise, cohérente et à grande échelle.