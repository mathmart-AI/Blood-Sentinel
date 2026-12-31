[Accueil](../README.md) · [← Validation](06-validation.md) · 07 sur 07

# Feuille de route et critères de décision

**Décision actuelle** — rester au stade de la planification. Les lots ci-dessous décrivent un développement futur. Aucune campagne de compilation, création d’installateur ou mise en production n’est déclenchée par cette feuille de route.

## 1. Où investir le premier effort ?

Le premier investissement doit répondre à deux questions peu coûteuses à vérifier et coûteuses à ignorer. Peut-on reproduire les décisions de Sentinel ? Peut-on faire fonctionner cette logique avec des données Windows natives sur un compte ordinaire ?

| Candidat | Valeur pour l’utilisateur | Ce qu’il révèle sur Blood | Effort et dépendance | Ordre proposé |
| --- | --- | --- | --- | --- |
| Indice sur données fictives | Indirecte, protège la cohérence | Modèles, erreurs, valeurs absentes, essais générés | Faible, indépendant de Windows | 1 |
| Mémoire et volumes fixes | Immédiate, même sans bilan complet | Compilation Windows, compatibilité binaire, unités et droits | Moyen, appels natifs limités | 2 |
| Fenêtre minimale | Rend les mesures accessibles | Rendu, clavier, texte et fermeture | Moyen, incertitude graphique élevée | 3 |
| Fluidité PresentMon | Utile à un joueur ayant déjà des captures | Lecture du CSV, statistiques, mémoire, annulation, vitesse | Moyen, données synthétiques disponibles | 4 |
| Inventaire WMI | Étend fortement les diagnostics | Complexité des interfaces COM et des ressources | Élevé, plusieurs familles de fournisseurs | Après la première preuve, avant tout pari sur un bilan complet |
| Moniteur permanent | Donne du contexte dans le temps | Concurrence, horloges, coût au repos | Élevé, matériel et pilotes variés | Après validation des lectures ponctuelles |
| Profils, maintenance et mises à jour | Large couverture fonctionnelle | Fiabilité en situation d’interruption et de privilèges | Très élevé, conséquences sur le PC | Décisions ultérieures séparées |

**La première fenêtre doit rester petite.** Une maquette pourrait être convaincante tout en cachant une incompatibilité de compilation ou un coût disproportionné pour interroger Windows. À l’inverse, une longue série de calculs sur Mac laisserait ouvertes les questions de rendu et de compatibilité. Les trois premiers lots doivent donc rester rapprochés.

## 2. Première enveloppe de travail

Estimations d’ingénierie pour **une personne** connaissant Sentinel et Rust, découvrant Blood, avec accès à un environnement de construction Windows et à des PC de test. Un jour représente une journée de travail humain. Les chiffres n’estiment ni une durée autonome de Codex ni une date de livraison. Ils incluent réalisation, essais et documentation du lot. Ils excluent l’attente de matériel, d’une correction amont ou d’une décision de publication.

| Lot | Travail futur | Dépend de | Preuve à conserver | Jours indicatifs |
| --- | --- | --- | --- | ---: |
| A · Référence | Revalider le tag Rust et Blood, préparer les entrées fictives, vérifier la construction élémentaire sur Mac et Windows x64 | Décision de développer | Versions, environnement reproductible, lancement du programme minimal sur Windows | 1 à 2 |
| B · Moteur | Décrire les groupes, erreurs et scores. Rejouer H01 à H15 dans l’ordre attendu. | A | Tableau Rust/Blood des résultats communs et contrôle de couverture | 2 à 3 |
| C · Lectures Windows | Mémoire, lecteurs fixes et quota du compte. Règles M01 à M12, avec simulations pour les sources absentes. | A et B | Résultat réel partiel, cas de panne, absence de privilège et de score abusif | 2 à 4 |
| **Décision 1** | **Continuer sur Windows, limiter au calcul ou suspendre** | **A à C** | **Compte rendu des obstacles et de la valeur acquise** | **5 à 9 cumulés** |
| D · Fenêtre | Une vue native avec une carte, un état d’échec, navigation clavier et fermeture pendant une lecture | C | Essais sur Windows client avec rendu matériel et logiciel | 3 à 5 |
| E · Fluidité | Import borné de deux CSV, statistiques par flux et règles F01 à F15 | B, après décision 1 | Résultats identiques sur fichiers témoins et écarts justifiés sur cas limites | 4 à 8 |
| F · Deux parcours intégrés | Sélection, annulation, explications, rendu français, tailles et accessibilité | D et E | Démonstration reproductible de bout en bout, hors ligne et sur compte standard | 4 à 8 |
| G · Comparaison | Temps, mémoire, ressources Windows, coût d’un changement, étude de migration du compilateur | F | Mesures sur charges identiques et limites documentées | 3 à 6 |
| H · Recette et décision | PC de test Windows 10 et 11, coexistence, retours d’usage, corrections ciblées, synthèse | F et G | Rapport de décision, défauts restants, périmètre exact de la suite | 5 à 9 |
| **Décision 2** | **Étendre le diagnostic, conserver un module ou arrêter le développement** | **A à H** | **Bénéfice mesurable et coût de suivi** | **24 à 45 cumulés** |

En pratique, compter **environ une à deux semaines de travail** pour la première décision et **cinq à neuf semaines cumulées** pour le cycle entier à temps plein. Le second chiffre inclut le premier. Avec deux jours par semaine disponibles, l’ensemble représente environ 12 à 23 semaines hors attentes.

La fourchette basse suppose des appels Win32 directs, une fenêtre fonctionnelle sans adaptation du socle graphique et des captures témoins prêtes. La haute prévoit des corrections de compatibilité, d’import et d’accessibilité. Un nouveau moteur graphique, un fournisseur WMI général ou une réécriture du compilateur sortiraient du chiffrage. En cas de blocage de cette ampleur, décider à nouveau avant d’élargir les travaux.

Le calendrier de deux nouvelles versions amont n’est pas maîtrisable. Si deux migrations réelles ne sont pas encore observables, faire une répétition sur des versions disponibles puis laisser le risque de maintien ouvert. Ne pas retarder une conclusion intermédiaire en la présentant comme définitive.

## 3. Les points d’arrêt

### Après A à C

| Résultat observé | Décision proposée |
| --- | --- |
| Règles conformes, exécutable x64 autonome, RAM et espace lisibles ou échec correctement expliqué, aucune élévation | Passer à D et E. Une lecture positive réelle de chaque type reste requise sur au moins un PC compatible. |
| Calcul concluant, intégration Windows instable ou trop coûteuse | Garder le noyau isolé et tester E sur fichiers fictifs. Chiffrer un unique adaptateur avant d’envisager une architecture mixte. |
| Compilation non reproductible, divergence de calcul inexpliquée ou fermeture impossible à fiabiliser | Suspendre l’élargissement. Conserver le cas minimal et la version concernée. |
| Le compilateur ou une dépendance impose une extension de privilèges injustifiée | Renoncer à ce chemin d’intégration. Les lectures du premier cycle doivent rester accessibles au compte standard. |

Un échec de la fenêtre au lot D ne condamne pas les calculs. Continuer E comme évaluation indépendante si elle peut encore répondre à la question de performance. Réestimer F à H avec cette nouvelle portée.

### Après A à H

Pour autoriser une extension de diagnostic, rechercher les quatre conditions suivantes.

1. **Justesse** — toutes les décisions communes sont conformes et chaque divergence intentionnelle est expliquée. Une lecture absente n’est jamais présentée comme une réussite.
2. **Usage réel** — les deux parcours se terminent sur les clients ciblés et restent utilisables au clavier. Les données restent locales, sans élévation et sans effet sur le Sentinel installé.
3. **Valeur** — au moins un bénéfice reproductible sur une tâche réelle, par exemple un import sensiblement plus rapide, une mémoire moindre ou un test d’erreur nettement plus facile à maintenir. Appliquer le [protocole comparatif](06-validation.md).
4. **Entretien** — les changements du compilateur restent supportables. Comme seuil de réexamen, deux migrations ordinaires nécessitant chacune plus d’une journée sur ce petit périmètre justifieraient de geler toute nouvelle fonction.

S’il manque des résultats matériels, rendre un verdict limité aux environnements testés. S’il manque un bénéfice durable, conserver le travail de comparaison comme résultat de recherche.

## 4. Comment atteindre une version plus complète

Ces étapes forment un chemin possible après la deuxième décision. Elles ne sont pas incluses dans les 24 à 45 jours. La difficulté de WMI et de l’interface empêche aujourd’hui de convertir la liste complète en calendrier fiable.

| Étape | Premier résultat autonome | Dépendance qui conditionne la suite | Critère de sortie |
| --- | --- | --- | --- |
| I · Inventaire et bilan | Une lecture WMI locale ciblée, puis inventaire matériel et couverture des quatre volets | Stabilité des interfaces natives, compte standard, raisons d’absence | Chaque groupe requis a une source et une règle vérifiées. Total seulement quand la couverture le permet. |
| J · Moniteur | Courbes CPU et RAM, puis disques, débits, batterie et GPU disponibles | Horloge monotone, compteurs locaux, bibliothèque de rendu | Reprise après veille, historique en mémoire borné, mesures manquantes visibles, coût vérifié sur une heure |
| K · Stockage et applications | Mesure de dossiers de test, estimations de caches et inventaire logiciel | Règles de parcours, liens, quotas, profils et architectures | Totaux vérifiables, exclusions explicites, aucune modification de fichier |
| L · Comparaisons avancées | Lecture de WinSAT existant, historique de session, explication des variations | Données de contexte comparables et politique de conservation | Cas W validés sans lancement de charge, aucune confusion entre points et FPS |
| M · Prévisualisations | Effet des profils, changements envisagés, simulation de récupération après interruption | Modèle de sauvegarde et contrôle des conflits sur données fictives | Cas R vérifiés, impossibilité de déclencher une opération en quittant un aperçu |
| N · Décision sur la maintenance | Étude par famille d’action avec sa propre recette | Maturité du langage, récupération, intégrité, consentement et preuve de compatibilité | Autorisation distincte pour une seule famille. Les autres restent indisponibles. |

Pour **I**, prévoir d’abord une exploration de **2 à 4 jours de travail** limitée à une source WMI, son absence et sa libération propre. Cette exploration devient prioritaire sur E si la question principale évolue vers la faisabilité d’un bilan complet. Son résultat permettra de réestimer les autres fournisseurs par famille au lieu de multiplier un coût moyen par 34 fichiers.

Pour **N**, l’ordre prudent serait d’étudier un réglage de compte explicitement réversible, puis les cas d’interruption, avant toute opération irréversible. La suppression de fichiers, les réparations système et les installations de logiciels ou de pilotes demanderaient des études autonomes. Une bonne performance de l’import CSV ne justifie aucune de ces opérations.

## 5. Registre des risques

| Risque | Indice observable | Réponse prévue |
| --- | --- | --- |
| Ruptures fréquentes de Blood | Le projet ne se reconstruit plus avec une version corrigée | Figer les résultats de référence, isoler la migration, mesurer sa durée et suspendre la diffusion si nécessaire |
| Portage Windows trop coûteux | Les appels COM demandent une grande couche native spécifique | Limiter l’expérience à une source, comparer un adaptateur séparé au maintien dans Rust |
| Faux bilan positif | Un volet manquant reçoit 100 ou une valeur périmée | Bloquer le score et ajouter le cas dans les tests de couverture |
| Écarts liés à l’ordre des réponses | H06 et H07 varient entre deux exécutions identiques | Imposer un ordre de calcul stable et garder tous les constats visibles |
| Mesures peu crédibles | Les écarts entre sessions dépassent le gain annoncé | Refaire les séries à travail égal ou conclure que le résultat est indéterminé |
| Rendu inutilisable | Texte coupé, focus perdu, GPU indisponible, fermeture bloquée | Réduire la fenêtre à un parcours vérifiable et conserver l’outil de comparaison indépendant |
| Données privées dans les résultats | Un chemin ou nom réel apparaît dans une preuve publique | N’utiliser que des cas fictifs dans les traces partagées et revoir les rapports avant publication |
| Collision avec le produit stable | Les deux programmes se disputent une préférence, une sauvegarde ou une mise à jour | Suspendre la distribution et isoler les identités avant reprise |
| Double maintenance | Le projet se met à poursuivre chaque évolution de la branche principale | Comparer à un tag précis et ne reprendre qu’une évolution choisie, avec son coût |

## 6. Résultats utiles même en cas d’arrêt

- **Pour Sentinel Rust** — des cas de référence, une méthode de comparaison des performances et une description précise des données absentes ou non comparables.
- **Pour un futur projet Blood** — une liste de capacités Windows effectivement démontrées, une mesure du coût des mises à niveau et une appréciation des limites de l’interface.
- **Pour la décision produit** — un choix documenté entre application Blood indépendante, composant spécialisé ou maintien de l’ensemble en Rust.

La première décision à prendre le moment venu porte uniquement sur **A à C**. Le projet peut donc commencer petit, donner une réponse utile en quelques jours de travail et s’arrêter proprement avant la partie la plus coûteuse.

[Retour au dossier de décision](../README.md)
