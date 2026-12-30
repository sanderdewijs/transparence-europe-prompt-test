# Même dossier, deux prompts : test sur un projet de Transparence Europe

[English](README.md) | **Français**

> **Pourquoi ce test ?** Nous voulons examiner dans quelle mesure la formulation du prompt influence le résultat d'une IA, et comment arriver à des résultats fiables et comparables lorsque des milliers de citoyens analysent des dossiers publics avec des IA différentes. Le même dossier a donc été soumis deux fois au même modèle, avec seulement le prompt qui change.

Ce test compare le prompt de l'initiative citoyenne [Transparence Europe](https://transparence-europe.encouragingskylark16.chatgpt.site/?lang=fr) à un prompt alternatif, appliqués au même dossier financé par l'Union européenne. Une exécution complémentaire a testé le prompt mis à jour de l'initiative. C'est une contribution constructive à l'initiative, fondée sur un principe simple : une anomalie n'est pas une fraude. L'objectif est d'aider les participants à obtenir des résultats plus fiables.

## Méthode

- **Dossier :** [Micro-Bio-CHP, 101083409](https://cordis.europa.eu/project/id/101083409), tests réalisés le 29 décembre 2026 (A et B) et le 30 décembre 2026 (C).
- **A :** prompt français du site Transparence Europe, repris tel quel.
- **B :** prompt alternatif « vérification d'abord », en français. L'IA vérifie d'abord son accès aux sources, confronte plusieurs bases officielles et examine les explications ordinaires avant de conclure.
- **C :** [prompt mis à jour du site Transparence Europe](prompt/prompt-site-v2-fr.md) (v2), publié par l'initiative dans la nuit du 29 au 30 décembre 2026, après le premier test. Exécution le 30 décembre 2026 avec le même modèle.
- A et B étaient deux exécutions indépendantes : aucune n'a vu le prompt de l'autre, et aucune n'a consulté les analyses d'autres participants sur le site. C devait suivre uniquement le prompt mis à jour et ses sources.
- **Même modèle pour les trois :** Grok Bot, l'assistant IA de Sander de Wijs (version inconnue), avec accès au web et la possibilité de télécharger les fichiers CSV et de faire des calculs.
- Aucun rapport n'a été déposé sur le site Transparence Europe.

**Limites :** il s'agit d'un seul dossier et d'un seul modèle, testé une fois par prompt. Ce n'est pas une étude statistique. Un chatbot ordinaire, sans accès au web ni outil de calcul, peut donner d'autres résultats. Lors de l'exécution C, trois livrables liés dans CORDIS n'ont pas pu être lus, une adresse d'article CORDIS renvoyait une erreur 404 et une page OpenAIRE consacrée à Windhager était illisible. L'exécution C disposait aussi d'un contexte contenant des informations sur les tests précédents.

## Résultats

| | A — prompt du site | B — vérification d'abord | C — prompt mis à jour du site (v2) |
|---|---|---|---|
| Durée | Environ 2 minutes | Environ 4 à 5 minutes | Environ 15 minutes |
| Sources consultées | CORDIS (fiche, export CSV, résultats) et site du projet, dont le livrable D8.7 | CORDIS, Financial Transparency System (FTS) de l'UE et sa FAQ, site du projet et Wuppertal Institut. Le portail Funding & Tenders était illisible. | CORDIS (fiche, export CSV, résultats), FTS de 2021 à 2025 et sa FAQ, site du projet et livrable D8.7. Certaines autres sources étaient illisibles (voir limites). |
| Conclusion | **« Signaler une anomalie »** | **« C. Question ouverte »**, niveau de confiance : **moyen** | **« Analyse simple »**, niveau de confiance : **faible**, car les sources officielles divergent sur le coordinateur et la date de fin |
| Écart de 551 151,25 € | Calcul reproduit : 3 924 195 € − 3 373 043,75 € = 551 151,25 € (14,0 % du plafond). Aucune explication dans les sources consultées ; A précise que cela ne permet pas de conclure à une perte ou à une irrégularité financière. | Même calcul. Le FTS présente une autre répartition, qui totalise exactement 3 924 195 €. L'écart n'est pas entièrement expliqué. | Même calcul. Le FTS présente une autre répartition, qui totalise exactement 3 924 195 €. L'écart n'est pas signalé comme une anomalie ; sa cause reste inconnue, faute d'avenant trouvé. |
| Paiements | Non disponible | 3 531 775 € payés pour l'ensemble du projet, selon le FTS (données jusqu'au 31 décembre 2024). Paiements finaux après clôture non trouvés. | 3 531 775 € payés selon le FTS (données jusqu'au 31 décembre 2024), soit 90,00 % du plafond |
| Consortium | Six organisations dans CORDIS ; coordinateur : BIOS BIOENERGIESYSTEME GMBH | Les mêmes données dans CORDIS. Dans le FTS, WINDHAGER ZENTRALHEIZUNG TECHNIK GMBH figure comme coordinateur, avec 899 637,40 €, alors qu'elle est absente de CORDIS. Le FTS décrit cette répartition comme estimée. | Coordinateur dans CORDIS : BIOS BIOENERGIESYSTEME GMBH. Dans le FTS, WINDHAGER ZENTRALHEIZUNG TECHNIK GMBH figure comme coordinateur, avec 899 637,40 €. Le site du projet mentionne une réunion de lancement chez Windhager en novembre 2022, sans préciser son rôle. |
| Date de fin | CORDIS : 2026-03-31 | CORDIS : 2026-03-31 ; FTS : 2025-09-30, soit six mois de différence | CORDIS : 2026-03-31 ; FTS : 2025-09-30, soit six mois de différence |
| Longueur du rapport | 3 054 caractères, environ 443 mots (le prompt A limitait le rapport à 3 800 caractères) | 29 239 caractères, environ 4 105 mots | 3 543 caractères, environ 505 mots (le prompt C limitait aussi le rapport à 3 800 caractères) |

## Ce qu'il faut en retenir

- Avec la même IA et le même dossier, une autre formulation de la demande peut conduire à une conclusion différente.
- Il est utile de demander à l'IA de vérifier d'abord les sources, y compris d'autres bases officielles, et d'examiner les explications ordinaires avant de conclure. Dans les trois rapports, les données de Transparence Europe concordent avec CORDIS.
- B indique clairement son niveau de certitude. Un changement dans le consortium, une prolongation et des données CORDIS non mises à jour sont une explication administrative plausible, mais **non démontrée**.
- Une personne doit encore vérifier la convention de subvention et ses avenants auprès de l'agence européenne CINEA. Le rapport B est aussi beaucoup plus long, donc plus difficile à relire et à modérer.
- Le prompt mis à jour du site (C) a ajouté le recoupement avec d'autres sources, dont le FTS, la recherche d'explications ordinaires et un niveau de confiance. Sur ce dossier, il ne signale plus d'anomalie.
- Il s'agit toujours d'un seul dossier, d'un seul modèle et d'une seule exécution par prompt : ce résultat est une indication, pas une preuve.

## Fichiers

- [Prompt B, version générique à remplir](prompt/prompt-verification-fr.md)
- [Prompt B, version exacte testée](prompt/prompt-verification-fr-test-101083409.md)
- [Prompt A, version originale du site](prompt/prompt-site-original-fr.md)
- [Prompt C, version mise à jour du site (v2)](prompt/prompt-site-v2-fr.md)
- [Rapport A](rapports/TE-101083409-A-prompt-site.md)
- [Rapport B](rapports/TE-101083409-B-prompt-verification.md)
- [Rapport C](rapports/TE-101083409-C-prompt-site-v2.md)
- [Notes d'exécution A](notes/execution-A.md), [notes d'exécution B](notes/execution-B.md) et [notes d'exécution C](notes/execution-C.md)

## Licence et contact

Libre de réutilisation (CC BY 4.0) : voir [LICENSE](LICENSE). Cette licence ne s'étend pas aux prompts original et mis à jour de Transparence Europe ni aux contenus tiers cités.

Auteur : Sander de Wijs — X [@sander_wijs](https://x.com/sander_wijs)
