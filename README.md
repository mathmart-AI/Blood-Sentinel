# Blood Sentinel

**Étude de portage de Sentinel en Blood · Windows 10 et 11 x64 · 31 décembre 2026**

Que pourrait apporter Blood à une application qui mesure l’état d’un PC, explique ses résultats et peut, dans son édition complète, modifier Windows ? Ce dépôt sert à le déterminer sur des fonctions réelles de [Sentinel](https://github.com/mathmart-AI/Sentinel).

> **Phase actuelle — étude uniquement.** Le dépôt contient le plan et les critères d’évaluation. Aucun logiciel à installer, aucun diagnostic lancé, aucune version de Sentinel remplacée.

## Ce que je propose de construire

Une première application de bureau en français, utilisable hors ligne avec un compte standard. Elle répondrait d’abord à deux questions.

- **Qu’est-ce qui manque à mon PC en ce moment ?** Un relevé à la demande montrerait la mémoire disponible et l’espace restant sur les disques fixes. Les données absentes seraient expliquées. Aucun score global avec seulement ces deux lectures.
- **Mon jeu est-il plus fluide après un changement ?** Deux captures PresentMon déjà enregistrées permettraient d’examiner les images lentes, même quand les FPS moyens se ressemblent. Si les captures sont incompatibles, l’application expliquerait pourquoi.

Le premier parcours éprouve l’intégration à Windows. Le second mesure ce que Blood apporte réellement au calcul, à l’import et aux tests. Le moteur de l’indice de santé sert de référence commune pour vérifier les règles indépendamment de la machine.

## Décision proposée

**Investir d’abord dans une preuve courte et indépendante.** Conserver Rust pour la version distribuée. Autoriser une étape de plus seulement sur résultats mesurés. Une conclusion utile pourrait être de garder un seul composant Blood, ou de conserver uniquement les scénarios de validation.

| Question | Conclusion de l’étude |
| --- | --- |
| Peut-on viser un exécutable Windows natif ? | Oui, comme expérience. [Blood 0.0.28](https://github.com/anomalyco/blood/releases/tag/v0.0.28) fournit une archive x64. [Windows reste expérimental en 0.x](https://github.com/anomalyco/blood/blob/v0.0.28/docs/windows-bootstrap.md). |
| Peut-on reprendre directement l’interface Iced ? | Les parcours et les états sont réutilisables. La fenêtre, le rendu, les interactions et l’accessibilité nécessitent une nouvelle réalisation. |
| Où se concentre le risque ? | Dans la fidélité des lectures Windows, la gestion des erreurs et la stabilité de l’interface. Les opérations administrateur et les changements de fichiers restent hors du premier cycle. |
| Quel effort prévoir ? | Pour une personne, **5 à 9 jours de travail** avant la première décision et **24 à 45 jours au total** pour les deux parcours avec interface et essais sur PC. [Décomposition et options](docs/07-plan.md). |
| Blood est-il plus rapide ou plus sûr ici ? | Aucune mesure comparative ne le démontre. Le [protocole](docs/06-validation.md) sépare calcul, attente de Windows, rendu et coût de maintenance. |

## Lire le dossier

Les sept chapitres incluent **63 scénarios de validation proposés**, dont 42 pour le premier cycle. Les exemples chiffrés servent à vérifier les règles sur des données fictives.

| Document | Décision qu’il prépare |
| --- | --- |
| [01 · Produit et parcours](docs/01-produit.md) | Ce que la personne verrait à l’écran, les limites de la première version et les usages à long terme. |
| [02 · Cartographie de Sentinel](docs/02-sentinel.md) | Ce que représentent les 117 fichiers Rust et comment traiter chaque fonction des deux éditions. |
| [03 · Faisabilité de Blood](docs/03-blood.md) | Ce que les sources de la version 0.0.28 établissent sur Windows, les limites et les options de repli. |
| [04 · Architecture et données](docs/04-architecture.md) | Comment isoler les calculs, les lectures natives, l’interface et les données du vrai Sentinel. |
| [05 · Règles et cas de référence](docs/05-parite.md) | Les résultats attendus pour les scores, le stockage, les mesures et les comparaisons. |
| [06 · Validation et comparaison](docs/06-validation.md) | Quels essais réaliser, comment comparer Rust et Blood et quelles conclusions refuser. |
| [07 · Plan de réalisation](docs/07-plan.md) | Ordre, dépendances, charges, points d’arrêt, risques et travail restant avant une éventuelle édition complète. |

Pour une lecture courte, commencer par [le produit](docs/01-produit.md) et [la feuille de route](docs/07-plan.md). Pour juger le choix du langage, lire [l’étude technique](docs/03-blood.md) puis [les tests comparatifs](docs/06-validation.md).

## Références et séparation

La référence fonctionnelle est [Sentinel 6.5.0](https://github.com/mathmart-AI/Sentinel/releases/tag/v6.5.0), commit [242958f](https://github.com/mathmart-AI/Sentinel/tree/242958fcb6e41737f0e749b2d3fb8c9411f27333). Les projets [6.6](https://github.com/mathmart-AI/Sentinel/pull/43) et [7.0](https://github.com/mathmart-AI/Sentinel/pull/44) éclairent la direction future. Leur contenu reste distinct de cette référence.

Le projet dispose de son propre dépôt et de son propre dossier. Il n’utilise ni le canal de mise à jour, ni les identifiants d’installation, ni les sauvegardes de Sentinel Maintenance. Aucun changement du site ou du Microsoft Store n’est prévu. Les estimations et les choix d’architecture du dossier sont des propositions à réexaminer avant le développement.
