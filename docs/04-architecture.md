[Accueil](../README.md) · [← Faisabilité](03-blood.md) · 04 sur 07 · [Règles →](05-parite.md)

# Architecture proposée et traitement des données

## Principe

Un seul programme local avec un moteur de calcul écrit en Blood. Deux entrées alimentent le moteur, les relevés Windows demandés par l’utilisateur et les captures qu’il choisit. Le moteur reçoit des valeurs et des états explicites. Il ne va pas chercher les données lui-même.

L’interface graphique et une éventuelle commande de validation utilisent les mêmes règles. La commande sert aux essais et aux comparaisons reproductibles. La personne qui ouvre la fenêtre ne doit pas avoir besoin d’un terminal.

## Répartition des responsabilités

| Partie envisagée | Reçoit | Produit | Limite |
| --- | --- | --- | --- |
| Fenêtre | Actions du clavier ou de la souris, état d’affichage | Demande précise, explication du résultat | Aucun accès direct au registre, aux fichiers de mesure ou aux appels de diagnostic |
| Coordination | Demande, identifiant de lecture, horloge, annulation | Progression et résultats acceptés pour la session courante | Ignore les réponses anciennes et empêche les doublons d’opération |
| Fournisseur Windows | Une demande de mesure prédéfinie | Valeur brute documentée ou raison d’indisponibilité | Lectures locales ciblées, compte standard |
| Lecteur de captures | Un fichier sélectionné et un plafond de lecture | Intervalles classés par flux, compteurs de rejets | Aucun lancement d’application, aucun accès au contenu d’un autre dossier par déduction |
| Règles Blood | Observations normalisées, couverture, seuils et méthode | Constats, scores éventuels, statistiques et limites de comparaison | Aucun service système nécessaire aux calculs |
| Présentation | Données acceptées et motifs de refus | Texte français, unités, arrondis, ordre et légendes | Ne change jamais une décision de seuil en arrondissant |
| Validation | Entrées fictives et résultats attendus versionnés | Différences par règle et par plateforme | Jeu d’essais distinct des données de personnes réelles |

**Sens d’une lecture** — l’utilisateur lance une mesure, le coordinateur lui attribue un numéro, le fournisseur lit les compteurs, les règles les interprètent et la fenêtre reçoit un état à présenter. Une erreur suit le même chemin. Aucun texte renvoyé par un fournisseur ne peut devenir une commande.

## Le contrat d’une observation

| Information | Exemple fictif | Rôle |
| --- | --- | --- |
| Origine et version des règles | Windows local, référence 6.5.0 | Distingue le PC, une simulation et une capture importée. |
| Source et portée | Capacité disponible pour le compte sur le volume C | Évite de confondre quota, taille du volume et état physique. |
| Identifiant interne du contrôle et du relevé | Mémoire physique, relevé 12 | Rattache une réponse à la demande qui l’a créée. |
| État de la lecture | Disponible, non prise en charge, refusée, en échec, annulée ou périmée | Un échec reste distinct d’une valeur égale à zéro. |
| Valeur brute et unité | Octets et pourcentage d’utilisation fournis par Windows | Conserve la précision jusqu’à la présentation. |
| Heure et durée | Heure lisible de la mesure et durée écoulée | L’heure sert à la personne. Une horloge monotone sert aux délais et aux écarts. |
| Interprétation | Avertissement sur la mémoire, motif et règle | Distingue le succès technique d’une mesure et une valeur préoccupante. |

La provenance et la couverture restent attachées au résultat. Un exercice fictif complet ne remplit aucun trou d’un vrai relevé. Une donnée périmée peut, si nécessaire, rester visible avec son heure en tant que valeur précédente. Elle ne participe jamais à un nouveau bilan.

### Deux contrôles complémentaires avant un score

1. **La couverture du produit** indique les groupes requis pour la version choisie. Une source non encore portée ne devient pas une validation implicite. Le fournisseur peut signaler un cas matériel réellement non applicable selon les règles de référence.
2. **La règle de calcul** vérifie les groupes fournis, les échecs, les titres pénalisés et la présence des quatre volets. Le détail se trouve dans les [cas de parité](05-parite.md).

Un modèle de données avec des identifiants stables facilite la traduction. Pour la compatibilité 6.5.0, la déduplication conserve toutefois le titre de référence, dans l’ordre de référence. Un texte simplifié pour l’écran ne doit pas changer un score.

## Intégration Windows par difficulté croissante

### Mémoire

[GlobalMemoryStatusEx](https://learn.microsoft.com/en-us/windows/win32/api/sysinfoapi/nf-sysinfoapi-globalmemorystatusex) remplit une [structure documentée](https://learn.microsoft.com/en-us/windows/win32/api/sysinfoapi/ns-sysinfoapi-memorystatusex). Vérifier sa taille, la largeur des champs, l’initialisation et les valeurs renvoyées. Un appel réussi fournit notamment la charge approximative et la mémoire physique disponible.

Pour le bilan, utiliser le pourcentage déclaré par Windows comme [Sentinel](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/windows/inventory.rs). Pour une courbe en octets, utiliser la différence entre total physique et disponible. Deux lectures successives peuvent légitimement différer. Les tests de seuil doivent donc reposer sur des valeurs figées.

### Lecteurs fixes

Le premier objectif reprend la **lecture d’espace du compte** de [`watch_space`](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/windows/storage.rs). [GetLogicalDrives](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getlogicaldrives) indique les lettres présentes. [GetDriveTypeW](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getdrivetypew) permet de sélectionner les lecteurs signalés comme fixes. [GetDiskFreeSpaceExW](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getdiskfreespaceexw) distingue l’espace accessible au compte de l’espace libre total. Utiliser des grandeurs de même portée.

Exclure lecteurs réseau, optiques et signalés amovibles. Ne pas parcourir les répertoires. Une lettre disparue après énumération donne une mesure indisponible. Si la liste n’a pu être lue, éviter « aucun disque ». Dire que l’inventaire a échoué. Cette fonction ne décrit ni les volumes sans lettre ni l’état physique des supports.

Pour retrouver ensuite le **bilan de stockage** de Sentinel, étudier séparément les sources [Win32_LogicalDisk](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-logicaldisk) et [MSFT_PhysicalDisk](https://learn.microsoft.com/en-us/windows-hardware/drivers/storage/msft-physicaldisk). Éviter tout rapprochement fondé sur la seule position dans une liste. Une lettre, une partition et un disque physique ne sont pas interchangeables.

### Fournisseurs complexes

Avant de porter un inventaire entier, vérifier une lecture WMI locale bien délimitée. La [documentation Microsoft](https://learn.microsoft.com/en-us/windows/win32/wmisdk/example-creating-a-wmi-application) montre les responsabilités liées à COM, aux interfaces et à leur libération. Mesurer séparément le démarrage, la lecture et la fin de la tâche. Essayer aussi un résultat vide, un fournisseur indisponible et une fermeture pendant la lecture.

Ordre de préférence proposé pour ces fournisseurs.

1. Appels directs limités aux besoins du projet si les types et les durées de vie restent vérifiables.
2. En cas de difficulté démontrée, étude d’un adaptateur natif minimal dédié à un résultat précis. Consigner le langage utilisé, l’effort de compilation et la part du travail qui sort de Blood.
3. Si l’appel bloque durablement ou rend la fenêtre instable, étudier un processus de lecture distinct à droits ordinaires, avec échange borné et versionné. Comparer ce coût au maintien de la fonction dans Rust. Ne jamais dépendre d’un Sentinel installé.

Le premier cycle ne nécessite ni service résident, ni serveur local, ni interpréteur de commandes. Afficher une fonctionnalité comme indisponible reste une sortie valide si les preuves manquent.

## Cohérence pendant les opérations longues

| Situation | Réponse proposée | Résultat à vérifier |
| --- | --- | --- |
| Deux clics rapides sur Actualiser | Une seule demande en cours pour cette lecture | Aucun double comptage ni seconde collecte simultanée |
| Une carte échoue | Les autres se terminent normalement | La carte incomplète donne un motif et une nouvelle tentative possible |
| Un import B remplace un B existant | Préparer le nouveau résultat à part | En cas d’échec, l’ancien B garde son libellé et son heure |
| Annulation pendant l’import | Cesser la lecture aux points prévus et écarter le résultat provisoire | Les résumés validés et les fichiers d’origine restent intacts |
| Réponse tardive après une nouvelle demande | Comparer l’identifiant du relevé avec celui encore attendu | Une ancienne valeur ne remplace jamais une nouvelle |
| Un appel natif dépasse le délai d’affichage | Rendre la main à l’utilisateur et signaler l’attente réelle | Aucun travail supplémentaire accumulé pour le même fournisseur |
| Fermeture | Arrêter les demandes, libérer fichiers et ressources | Aucun processus de mesure persistant. Une tâche réellement bloquée devient un motif de suspension du lot. |

L’annulation visible et la fin effective d’un appel sont deux événements à mesurer. Les [tâches structurées de Blood](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/concurrency.md) attendent les travaux qu’elles englobent. Le fil chargé du dessin ne doit jamais porter cette attente.

## Données et confidentialité

| Données | Pourquoi les lire | Durée proposée | Publication ou partage |
| --- | --- | --- | --- |
| RAM, lettre du volume, capacité | Cartes instantanées | Dernier résultat de session | Aucun |
| Chemin de la capture | Accéder au fichier choisi | Temps de la lecture | Aucun chemin dans les journaux d’essai |
| Nom de programme, PID, chaîne de présentation | Séparer correctement les flux | Session, jusqu’au retrait de la capture | Exemples fictifs uniquement dans les essais publics |
| Intervalles bruts | Calcul exact des percentiles | Temps du calcul, puis libération | Aucun |
| Agrégats A et B | Comparaison et changement de flux | Session ou effacement explicite | Aucun export par défaut |
| Mesures de performance du projet | Choix technique | Dossier de validation distinct, après revue | Résumé expurgé, version et conditions nécessaires uniquement |

Aucun historique de fichiers récents géré par l’application au premier cycle. Distinguer cette promesse de l’activité propre à Windows, par exemple celle d’un sélecteur de fichiers ou d’un rapport de panne du système. Vérifier ces effets sur machine de test avant de formuler une promesse plus large.

Les captures sont des entrées externes. Respecter les [limites de Sentinel](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/monitor/frames/csv.rs) pendant toute la lecture. Ne jamais charger l’ensemble d’un gros CSV sous plusieurs représentations simultanées sans en mesurer le coût. Les noms de programme restent des libellés. Les données issues du fichier ne sélectionnent aucun autre élément du système.

## Coexistence avec Sentinel

| Élément | Décision proposée |
| --- | --- |
| Identité | Nom et version propres à Blood Sentinel. Mention expérimentale visible, y compris lors d’un épinglage dans la barre des tâches. |
| Données | Aucun accès aux préférences, sauvegardes, journaux WinSAT et historiques de Sentinel. Si une persistance devient utile, espace dédié et schéma indépendant. |
| Verrous et lancement | Aucun identifiant de fenêtre, verrou, canal d’échange ou raccourci réutilisé du produit principal. |
| Distribution | Aucun paquet Store, Setup ou mécanisme de remplacement du produit pendant l’étude. Une éventuelle archive d’essai possède un nom et une provenance distincts. |
| Développement | Références publiques au tag Rust, cas fictifs reformulés, aucune dépendance au chemin local d’un second dépôt. Aucune écriture dans la branche de développement du produit principal. |

## Avant d’envisager une écriture

Une phase ultérieure devrait décrire l’effet attendu, le compte concerné, le retour arrière possible, la sauvegarde vérifiée, la confirmation, les conflits et la vérification finale. Une simulation ne donne jamais le droit d’agir. Une opération interrompue ne doit pas être relancée automatiquement. Les protections Windows demeurent actives.

Le premier domaine à envisager serait une **prévisualisation** de préférences réversibles sur données fictives. Le nettoyage définitif ou l’installation d’un pilote resteraient des projets séparés, chacun avec sa propre décision de lancement. Voir les [limites du centre de restauration existant](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/restauration.md).

[Suite · Les résultats à reproduire](05-parite.md)
