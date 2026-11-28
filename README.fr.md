<div align="center">

<h1 align="center">Kitten Punch — écriture et diagnostic de scénario</h1>

<p align="center" data-ecosystem-nav="1"><sub><b>Matrice de l'écosystème visuel</b> · <a href="https://github.com/YanKaFei/Costume-Director-Vault-Starter">Costume</a> · <a href="https://github.com/YanKaFei/art-aesthetic-vault-2.0">Art</a> · <a href="https://github.com/YanKaFei/ascii-cinema-engine">ASCII Cinema</a> · <a href="https://github.com/YanKaFei/ascii-h3-director">ASCII H3</a> · <a href="https://github.com/YanKaFei/2d-limited-mv-studio">2D MV</a> · <a href="https://github.com/YanKaFei/virtual-heroine-atlas">Virtual Heroine</a> · <a href="https://github.com/YanKaFei/code-animation-design-studio">Code Animation</a> · <a href="https://github.com/YanKaFei/kitten-punch-screenwriting">Kitten Punch</a></sub></p>

<p align="center">
  <a href="README.md">中文</a> ·
  <a href="README.en.md">English</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.ja.md">日本語</a> ·
  <b>Français</b>
</p>


[![DeepSeek Harness](https://img.shields.io/badge/DeepSeek%20Harness-dsh--plugin-4D6BFE?style=flat-square)](https://github.com/deepseek-ai/deepseek-harness)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-7C3AED?style=flat-square)](SKILL.md)
[![License](https://img.shields.io/github/license/YanKaFei/kitten-punch-screenwriting?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-blue?style=flat-square)](VERSION)

**Un système de création et de diagnostic de scénarios chinois, prêt pour la production**

Ultra-court conceptuel ｜ Court métrage ｜ Long métrage ｜ Série · feuilleton ｜ Format vertical · micro-drame

</div>

---

## De quoi s'agit-il

Kitten Punch Screenwriting est un Agent Skill dédié au travail d'écriture en chinois : développement depuis zéro, continuation d'un brouillon existant, réécriture de scènes, travail du dialogue, script doctoring, diagnostic de structure et maintien de la continuité sur les formats longs.

Il embarque une méthode d'écriture outillée, « la causalité d'abord, la boucle des preuves ». Ce n'est pas un recueil de prompts, mais un compilateur qui tient **l'état de l'histoire** comme un grand livre : chaque scène est une transaction d'état, une scène n'est validée qu'après avoir passé le QC, et un échec ne contamine jamais l'ensemble du récit.

## Formats couverts

| Format | Durée et rythme | Ce qu'il résout principalement |
|---|---|---|
| Ultra-court conceptuel | 15 secondes – 3 minutes, un seul concept | Une accroche unique peut-elle porter tout le film |
| Court métrage | 3 – 30 minutes | Un unique renversement de valeur tient-il |
| Long métrage | 90 – 150 minutes | La progression en trois actes et la montée du coût |
| Série · feuilleton | Plusieurs épisodes, continuité entre épisodes | Les limites du savoir des personnages et l'état des relations |
| Format vertical · micro-drame | 1 – 3 minutes par épisode, accroches fortes | Le point de bascule de chaque épisode et la promesse-tenue |

## Mécanismes centraux

- **Causalité portée par le protagoniste** : les climax et les renversements doivent découler des désirs, des choix, des capacités et des informations que le protagoniste possède déjà, jamais d'une coïncidence tombée du ciel.
- **Renversement de valeur de la scène** : chaque scène doit modifier au moins l'un de ces éléments — situation, relation, information, ressources, danger, marge de choix — et laisser une pression pour la scène suivante.
- **Machine à états du récit (Story SSoT)** : graphe des personnages, états des relations, objets et ressources, règles du monde, événements irréversibles, promesse-tenue, chronologie : tout cela est source unique de vérité et demeure opérationnel.
- **Moteur de dialogue** : le dialogue est une action, non une lecture d'informations ; chaque personnage principal tient sa propre zone d'information et ses échantillons de répliques, avec des règles intégrées de naturel du chinois et d'élimination de la « saveur IA ».
- **Système promesse-tenue** : tout ce qui fabrique de l'attente — identité cachée, capacité spéciale, accessoire, prophétie, vérité dissimulée — doit être tenu, ou explicitement marqué `BROKEN`.
- **QC fondé sur des preuves** : causalité, agentivité du protagoniste, objectif, écart, stratégie comportementale, valeur de la scène, pression vers la scène suivante, montée du coût, continuité des connaissances, continuité physique, règles du monde, tenue des promesses, voix des personnages, faisabilité du tournage, naturel de la langue — des preuves point par point, et non une note.
- **Réparation monotone** : après un échec de QC, on remonte à la couche concernée et on la répare à sa source ; réécrire l'ensemble ou introduire de nouveaux éléments de canon pour corriger un problème local est interdit.
- **Instantanés de mémoire pour les formats longs** : mis à jour par Sequence / épisode / climax clé, afin de garantir la continuité des œuvres longues.

## Arborescence

```text
kitten-punch-screenwriting v1.0.0

├── SKILL.md                      # Documentation principale et workflow complet
├── references/
│   ├── concept-film.md           # Ultra-courts conceptuels
│   ├── natural-chinese.md        # Naturel du chinois et suppression de la « saveur IA »
│   └── vertical-drama.md         # Format vertical court
├── runtime/
│   ├── story-state.md            # Machine à états du récit et grand livre
│   ├── evidence-qc.md            # QC fondé sur des preuves et dépendances de Gate
│   ├── promise-payoff.md         # Système promesse-tenue
│   └── repair-protocol.md        # Localisation des échecs et réparation monotone
├── tests/
│   └── regression-cases.md       # Cas de régression représentatifs
├── scripts/
│   └── validate_skill.py         # Script de validation de structure
├── VERSION
├── MANIFEST.txt
└── SHA256SUMS
```

## Utilisation

Il s'agit d'un package Skill standard, chargeable comme compétence par des agents tels que Claude Code / DeepSeek Harness : placez ce répertoire dans le dossier `skills/` de la plateforme correspondante, ou faites simplement lire `SKILL.md` à l'agent comme spécification d'écriture.

Vérification de l'intégrité :

```bash
cd kitten-punch-screenwriting
python3 scripts/validate_skill.py
```

## Limites

- C'est un outil d'écriture et de diagnostic, non un bouton qui écrit un scénario : le jugement reste humain ;
- le QC fournit des preuves et des localisations, non un verdict de goût « validé / rejeté » ;
- les règles de naturel du chinois servent les scénarios en chinois ; une traduction ou une création dans une autre langue demande un jugement distinct ;
- il ne contient aucun élément soumis à droits et ne remplace ni le contrat d'écriture ni les accords de crédit.

## Licence

MIT, voir [LICENSE](LICENSE).

---

## Matrice de l'écosystème visuel

Huit dépôts, une seule chaîne de production, du scénario à l'écran. Chacun s'utilise seul ou se combine aux autres. Les cinq versions du README sont indépendantes ; l'édition chinoise fait référence.

| Module | En bref |
|---|---|
| [Costume](https://github.com/YanKaFei/Costume-Director-Vault-Starter) | Base de connaissances visuelles du costume : structure, matière, pièces et silhouettes |
| [Art](https://github.com/YanKaFei/art-aesthetic-vault-2.0) | Bibliothèque de styles : le langage visuel en preuves et en prompts |
| [ASCII Cinema](https://github.com/YanKaFei/ascii-cinema-engine) | Moteur de cinéma ASCII : trames de 240×120 caractères, rendu déterministe |
| [ASCII H3](https://github.com/YanKaFei/ascii-h3-director) | Réalisation ASCII / typographie cinétique : une phrase compilée en chaîne de métamorphoses |
| [2D MV](https://github.com/YanKaFei/2d-limited-mv-studio) | Studio de clips 2D : une image de personnage, une chanson, un film |
| [Virtual Heroine](https://github.com/YanKaFei/virtual-heroine-atlas) | Atlas des héroïnes virtuelles : 132 personnages, design et diffusion disséqués |
| [Code Animation](https://github.com/YanKaFei/code-animation-design-studio) | Studio d'animation par code : MotionIR → Remotion → MP4 |
| [Kitten Punch](https://github.com/YanKaFei/kitten-punch-screenwriting) | Écriture et diagnostic de scénario : 14 contrôles qualité fondés sur des preuves |

<p align="center"><sub>Matrice de l'écosystème visuel · Visual Ecosystem Matrix</sub></p>
