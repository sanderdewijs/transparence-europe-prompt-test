# Même dossier, deux prompts : test sur un projet de Transparence Europe

> **Pourquoi ce test ?** Nous voulons examiner dans quelle mesure la formulation du prompt influence le résultat d'une IA, et comment arriver à des résultats fiables et comparables lorsque des milliers de citoyens analysent des dossiers publics avec des IA différentes. Le même dossier a donc été soumis deux fois au même modèle, avec seulement le prompt qui change.

Ce test compare le prompt de l'initiative citoyenne [Transparence Europe](https://transparence-europe.encouragingskylark16.chatgpt.site/?lang=fr) à un prompt alternatif, appliqués au même dossier financé par l'Union européenne. C'est une contribution constructive à l'initiative, fondée sur un principe simple : une anomalie n'est pas une fraude. L'objectif est d'aider les participants à obtenir des résultats plus fiables.

## Méthode

- **Dossier :** [Micro-Bio-CHP, 101083409](https://cordis.europa.eu/project/id/101083409), test réalisé le 29 décembre 2026.
- **A :** prompt français du site Transparence Europe, repris tel quel.
- **B :** prompt alternatif « vérification d'abord », en français. L'IA vérifie d'abord son accès aux sources, confronte plusieurs bases officielles et examine les explications ordinaires avant de conclure.
- Deux exécutions indépendantes : aucune n'a vu le prompt de l'autre, et aucune n'a consulté les analyses d'autres participants sur le site.
- **Même modèle pour les deux :** Grok Bot, l'assistant IA de Sander de Wijs (version inconnue), avec accès au web et la possibilité de télécharger les fichiers CSV et de faire des calculs.
- Aucun rapport n'a été déposé sur le site Transparence Europe.

**Limites :** il s'agit d'un seul dossier et d'un seul modèle, testé une fois par prompt. Ce n'est pas une étude statistique. Un chatbot ordinaire, sans accès au web ni outil de calcul, peut donner d'autres résultats.

## Résultats

| | A — prompt du site | B — vérification d'abord |
|---|---|---|
| Durée | Environ 2 minutes | Environ 4 à 5 minutes |
| Sources consultées | CORDIS (fiche, export CSV, résultats) et site du projet, dont le livrable D8.7 | CORDIS, Financial Transparency System (FTS) de l'UE et sa FAQ, site du projet et Wuppertal Institut. Le portail Funding & Tenders était illisible. |
| Conclusion | **« Signaler une anomalie »** | **« C. Question ouverte »**, niveau de confiance : **moyen** |
| Écart de 551 151,25 € | Calcul reproduit : 3 924 195 € − 3 373 043,75 € = 551 151,25 € (14,0 % du plafond). Aucune explication dans les sources consultées ; A précise que cela ne permet pas de conclure à une perte ou à une irrégularité financière. | Même calcul. Le FTS présente une autre répartition, qui totalise exactement 3 924 195 €. L'écart n'est pas entièrement expliqué. |
| Paiements | Non disponible | 3 531 775 € payés pour l'ensemble du projet, selon le FTS (données jusqu'au 31 décembre 2024). Paiements finaux après clôture non trouvés. |
| Consortium | Six organisations dans CORDIS ; coordinateur : BIOS BIOENERGIESYSTEME GMBH | Les mêmes données dans CORDIS. Dans le FTS, WINDHAGER ZENTRALHEIZUNG TECHNIK GMBH figure comme coordinateur, avec 899 637,40 €, alors qu'elle est absente de CORDIS. Le FTS décrit cette répartition comme estimée. |
| Date de fin | CORDIS : 2026-03-31 | CORDIS : 2026-03-31 ; FTS : 2025-09-30, soit six mois de différence |
| Longueur du rapport | 3 054 caractères, environ 443 mots (le prompt A limitait le rapport à 3 800 caractères) | 29 239 caractères, environ 4 105 mots |

## Ce qu'il faut en retenir

- Avec la même IA et le même dossier, une autre formulation de la demande peut conduire à une conclusion différente.
- Il est utile de demander à l'IA de vérifier d'abord les sources, y compris d'autres bases officielles, et d'examiner les explications ordinaires avant de conclure. Dans les deux rapports, les données de Transparence Europe concordent avec CORDIS.
- B indique clairement son niveau de certitude. Un changement dans le consortium, une prolongation et des données CORDIS non mises à jour sont une explication administrative plausible, mais **non démontrée**.
- Une personne doit encore vérifier la convention de subvention et ses avenants auprès de l'agence européenne CINEA. Le rapport B est aussi beaucoup plus long, donc plus difficile à relire et à modérer.

## Fichiers

- [Prompt B, version générique à remplir](prompt/prompt-verification-fr.md)
- [Prompt B, version exacte testée](prompt/prompt-verification-fr-test-101083409.md)
- [Prompt A, version originale du site](prompt/prompt-site-original-fr.md)
- [Rapport A](rapports/TE-101083409-A-prompt-site.md)
- [Rapport B](rapports/TE-101083409-B-prompt-verification.md)
- [Notes d'exécution A](notes/execution-A.md) et [notes d'exécution B](notes/execution-B.md)

## Licence et contact

Libre de réutilisation (CC BY 4.0) : voir [LICENSE](LICENSE). Cette licence ne s'étend pas au prompt original de Transparence Europe ni aux contenus tiers cités.

Auteur : Sander de Wijs — X [@sander_wijs](https://x.com/sander_wijs)

---

## English summary

**Why this test?** We want to examine how much the wording of a prompt influences an AI's output, and how to obtain reliable and comparable results when many citizens analyse public records with different AIs.

This repository compares the prompt provided by the citizen initiative Transparence Europe (A) with an alternative "verification first" prompt (B), using the same EU-funded project, Micro-Bio-CHP (101083409). Both independent runs used the same model, Grok Bot, with web access and the ability to download and calculate CSV data; nothing was submitted to the site. Both reproduced a difference of €551,151.25 between the maximum EU contribution and the partner amounts listed in CORDIS. A reported an anomaly that its sources did not explain, while B found a different, complete allocation in the EU Financial Transparency System, including an additional organization, and classified the case as an open question with medium confidence. An administrative explanation is plausible but not proven, and a human would need to check the grant agreement and its amendments with CINEA. This is a single test with one model and no statistical value. The alternative prompt is provided in a generic form for reuse.
