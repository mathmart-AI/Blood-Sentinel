[Accueil](../README.md) · [← Sentinel](02-sentinel.md) · 03 sur 07 · [Architecture →](04-architecture.md)

# Blood convient-il à une application Windows comme Sentinel ?

**Verdict au 31 décembre 2026** — il existe assez de matière pour justifier un essai natif et indépendant. Il manque encore des preuves pour confier à cette chaîne de compilation des opérations qui peuvent rendre un système inutilisable ou faire perdre des données.

L’étude concerne [Blood d’Anomaly, version 0.0.28](https://github.com/anomalyco/blood/releases/tag/v0.0.28), publiée le 30 décembre. Les constats sont datés. Les liens techniques renvoient au tag étudié chaque fois que possible.

## 1. Ce que l’on sait vraiment

| Élément | Preuve disponible | Ce qu’il reste à prouver dans Blood Sentinel |
| --- | --- | --- |
| Compilateur | La [publication 0.0.28](https://github.com/anomalyco/blood/releases/tag/v0.0.28) fournit notamment des archives macOS arm64 et Windows x86-64. | Reproduire le projet lui-même sur deux environnements propres et conserver les versions exactes. |
| Windows natif | Le [travail de conditionnement amont](https://github.com/anomalyco/blood/actions/runs/52703199585/job/163128516479) a installé l’archive, construit et exécuté une application neuve sur Windows Server 2025. | Démarrage sur PC client sans les outils de développement, affichage et appel réel des fournisseurs retenus. |
| Interface | La [bibliothèque graphique](https://github.com/anomalyco/blood/blob/v0.0.28/pkg/ui/README.md) prévoit Win32, Direct3D 12 et DirectWrite. | Compatibilité des pilotes, navigation, stabilité après veille, accessibilité et charge sur une machine modeste. |
| Appels natifs | La [documentation des fonctions externes](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/ffi.md) décrit les structures compatibles C, tampons, valeurs de sortie et rappels. | Correspondance exacte avec le SDK Windows, gestion des erreurs et des ressources, y compris en cas d’annulation. |
| Maturité | Le [projet lui-même](https://github.com/anomalyco/blood/blob/v0.0.28/README.md) qualifie le langage de pré-alpha et ne garantit pas la compatibilité avant 1.0. | Coût de deux migrations successives sur notre application et qualité des diagnostics du compilateur. |

**Portée de l’observation locale.** Une expérience jetable sur macOS arm64, avant le recentrage documentaire, a permis de vérifier l’archive par son empreinte publiée, de lancer Blood 0.0.28 et de faire réussir huit tests de règles isolées. Elle a été retirée du projet. Il ne s’agit pas d’une suite livrée, d’une comparaison automatique avec Rust, d’une mesure de performance ou d’une validation Windows. Tous les jalons d’implémentation restent à faire.

## 2. Pourquoi le langage mérite un essai

### Des services remplaçables

Blood permet de déclarer les services dont dépend un calcul et de remplacer leur réalisation pendant les essais. Dans Sentinel, l’intérêt concret est de rejouer une lecture de disque, un refus d’accès et une réponse tardive avec une horloge maîtrisée. On peut vérifier le retour à l’état normal sans remplir un disque ni modifier les réglages d’un PC. Voir le [guide des effets](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/effects.md).

**Question de recherche** — combien de préparation faut-il dans chaque langage pour ajouter un nouveau fournisseur et reproduire ses échecs ? Sentinel Rust sait déjà isoler de la logique métier et simuler des horloges. Blood devra montrer un gain observable en lisibilité, en couverture ou en effort de changement.

### Des essais qui explorent les enchaînements

Les [outils de test de Blood](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/testing.md) proposent des cas générés, la réduction d’un cas en échec et sa reproduction. La bibliothèque de vérification sait aussi explorer un modèle fini.

Quatre séquences de Sentinel se prêtent bien à cette méthode.

- Des titres dupliqués, des erreurs et des groupes vides à différents endroits du bilan.
- Une alerte disque masquée, suivie d’une lecture impossible, d’une remontée puis d’une nouvelle baisse.
- Deux imports successifs dont le premier répond après le second.
- Un historique borné dont la référence épinglée doit survivre à la rotation.

Un modèle exploré entièrement ne couvre que ses états spécifiés. Un essai généré sur un échantillon ne démontre pas tous les cas. Conserver cette distinction dans les rapports.

### Un cas de portage où une traduction littérale tromperait

Le [calcul Rust de la veille](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/watch.rs) utilise des entiers de 128 bits pour comparer des capacités de 64 bits à un seuil en pourcentage. Le [guide de Blood](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/language.md) s’arrête à 64 bits pour les entiers scalaires. Le [paquet officiel uint](https://github.com/anomalyco/blood/blob/v0.0.28/pkg/uint/README.md) propose des entiers plus larges et documente aussi le produit sur deux mots de la bibliothèque standard.

Le portage devra préserver une comparaison exacte, y compris à un octet de la limite. Un pourcentage déjà arrondi pour l’écran est impropre à la décision. Comparer la simplicité d’un produit étendu avec celle du paquet spécialisé et tester les valeurs maximales. Ce cas précis révèle davantage sur la qualité du portage qu’une comparaison de syntaxe.

## 3. La construction sous Windows

Le [guide Windows](https://github.com/anomalyco/blood/blob/v0.0.28/docs/windows-bootstrap.md) vise une cible native x64 compatible MSVC. La construction demande Clang 16 ou plus récent, l’éditeur de liens LLD, les outils C++ de Visual Studio et un SDK Windows 10 ou 11. La documentation associe l’exécutable au runtime C universel de Windows. Ces prérequis concernent l’atelier de compilation. Une machine d’utilisation propre devra établir les dépendances réellement requises à l’exécution.

- **Mac Apple Silicon** — environnement rapide pour les règles, les données fictives, la documentation et une partie de l’interface. La réussite locale ne valide ni le format Windows final ni les appels Win32.
- **Windows Server 2025 x64** — premier environnement automatisable pour l’édition de liens, les tests natifs et le contrôle du paquet. Un serveur n’a pas nécessairement les mêmes fournisseurs que Windows client.
- **Windows 10 et 11 x64** — systèmes de recette, en compte standard. Inclure une configuration CPU sans AVX2 si la compatibilité avec d’anciens PC est revendiquée. Le guide prévoit un réglage de cible à cet effet.
- **Windows ARM64** — la [matrice des cibles](https://github.com/anomalyco/blood/blob/v0.0.28/docs/targets.md) le classe à part. Le fait de développer sur un Mac ARM64 ne justifie aucune promesse pour Windows ARM64.

Le compilateur sait intégrer des [métadonnées de version et une icône](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/packages.md). Ces fonctions ne réalisent ni installation, ni signature de l’application, ni procédure de mise à jour.

## 4. Quatre niveaux de difficulté pour les API Windows

| Niveau | Exemple de Sentinel | Pourquoi la difficulté change |
| --- | --- | --- |
| Appel synchrone documenté | [Mémoire physique](https://learn.microsoft.com/en-us/windows/win32/api/sysinfoapi/nf-sysinfoapi-globalmemorystatusex) | Une structure de taille connue et un résultat volatil. Première vérification de compatibilité binaire. |
| Plusieurs appels cohérents | [Lecteurs présents](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getlogicaldrives), [type](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getdrivetypew), [capacité](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getdiskfreespaceexw) | Les lecteurs peuvent changer pendant la mesure. Il faut respecter les quotas et distinguer une absence d’un échec. |
| Objets et interfaces système | [Client WMI et COM](https://learn.microsoft.com/en-us/windows/win32/wmisdk/example-creating-a-wmi-application) | Initialisation du fil, valeurs de plusieurs types, durée de vie des objets, erreurs partielles et fournisseurs lents. Une preuve sur la RAM laisse tout ce travail ouvert. |
| Opérations qui changent le PC | Application d’un profil, désinstallation MSI, pilote ou réparation | L’identité du compte, la confirmation, la récupération après interruption et le bilan réel deviennent aussi importants que l’appel natif. Hors premier cycle. |

L’inventaire des [paquets officiels au tag retenu](https://github.com/anomalyco/blood/tree/v0.0.28/pkg) n’a pas permis d’identifier d’équivalent prêt à l’emploi à la combinaison de bibliothèques Windows, WMI et registre de [Sentinel Rust](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/Cargo.toml). Ce constat porte sur le périmètre consulté. Une nouvelle recherche ciblée précédera l’écriture de chaque adaptateur complexe.

## 5. Une fenêtre Blood est-elle réaliste ?

L’interface présente un risque indépendant des calculs. Le [manifeste de la bibliothèque](https://github.com/anomalyco/blood/blob/v0.0.28/pkg/ui/package.blood) inclut du C pour la fenêtre Windows, le texte, le graphisme et l’accessibilité. Une application dont toute la logique propre est écrite en Blood aura donc encore des dépendances natives. Le [moteur de rendu](https://github.com/anomalyco/blood/blob/v0.0.28/pkg/ui/win/d3d12_win.c) prévoit une voie logicielle WARP. La tester en plus du rendu matériel, en particulier avec une session distante.

Trois conséquences pour le projet découlent du [guide de l’interface](https://github.com/anomalyco/blood/blob/v0.0.28/pkg/ui/README.md).

- L’effet de verre dépoli documenté est réservé à macOS. Une variante Windows de Verre fumé doit pouvoir fonctionner avec un fond opaque et du contraste, comme le prévoit déjà la [direction graphique de Sentinel](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/verre-fume.md).
- Les notifications Windows sont absentes de la couche de bureau documentée. Les alertes dans la fenêtre sont une première solution. Une vraie icône près de l’horloge demanderait une étude Win32 distincte.
- Les tests sans fenêtre sont utiles pour les états et le clavier. Ils ne certifient ni le rendu du texte, ni le GPU, ni l’usage réel avec Narrateur.

Le [guide Windows de la version](https://github.com/anomalyco/blood/blob/v0.0.28/docs/windows-bootstrap.md) distingue les preuves du compilateur de celles des applications graphiques. Il faut faire un essai de fenêtre très tôt, avant de reproduire les quatorze destinations du produit.

## 6. Ce que Blood ne garantit pas

La [politique de sécurité de Blood](https://github.com/anomalyco/blood/blob/v0.0.28/.github/SECURITY.md) signale des lacunes connues dans le contrôle de propriété mémoire. Les capacités déclarées facilitent la revue du programme. Elles n’isolent pas le code natif des privilèges du processus. Un contrat vérifié pendant l’exécution ne vaut pas démonstration de correction. Les composants cryptographiques et TLS sont décrits comme non audités.

Conséquence proposée pour Blood Sentinel — conserver les droits ordinaires, rester hors ligne, ne traiter aucun secret et limiter les dépendances natives. Une éventuelle mise à jour intégrée devra faire l’objet d’une étude séparée avec des mécanismes de confiance éprouvés. Aucun téléchargement ni vérification de paquet n’est nécessaire aux deux parcours initiaux.

Le [guide de concurrence](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/concurrency.md) décrit une annulation suivie de l’attente des tâches. Une échéance logicielle ne garantit donc pas qu’un appel natif bloquant rendra la main. Il faut mesurer séparément la reprise de l’interface et la libération effective du travail en arrière-plan.

## 7. Coût de suivi de la langue

Les [versions publiées](https://github.com/anomalyco/blood/releases) vont de 0.0.19 à 0.0.28 entre le 22 et le 30 décembre 2026. Cette courte période illustre une cadence élevée. Elle ne permet pas de prédire celle de l’année suivante. La [0.0.28](https://github.com/anomalyco/blood/releases/tag/v0.0.28) a notamment modifié la représentation de certains événements de défilement.

Fixer la version donne un résultat reproductible à court terme. La politique amont réserve cependant les correctifs à la dernière version et à la branche de développement. À chaque essai de migration, conserver la référence connue, mesurer le temps d’adaptation, relever les changements d’API, reconstruire sur Windows et comparer les mêmes sorties. Si une version corrigée ne peut être adoptée avec confiance, suspendre la diffusion de l’expérience.

## 8. Options comparées

| Choix | Ce qu’on apprend | Coût ou limite | Recommandation |
| --- | --- | --- | --- |
| Maintenir uniquement Rust | Évolution du produit existant avec un seul écosystème | Aucun retour direct sur Blood | Continuer dans tous les scénarios pour la version distribuée. |
| Moteur Blood isolé sur données fictives | Calculs, qualité des tests, migrations | Ne répond pas à la question Windows | Démarrer ici, puis vérifier Windows très tôt. |
| Application Blood indépendante, API Windows ciblées | Chaîne complète et ergonomie d’un vrai diagnostic | Travail natif, graphique et validation sur PC | **Cible de l’expérience.** |
| Moteur Blood, petit fournisseur externe séparé | Permet de franchir un blocage WMI tout en gardant le calcul dans Blood | Deux composants, échanges, conditionnement et maintenance supplémentaires | Repli à examiner seulement après un échec mesuré, sans appeler l’installation du vrai Sentinel. |
| Intégrer une DLL Blood dans le Sentinel distribué | Interopérabilité avec le produit existant | Couplage des versions et des pannes dans le même processus | Écarter pendant l’étude. |
| Réécrire toute l’édition complète en parallèle | Parité globale à terme | Double maintenance, régressions possibles et délai avant le premier bénéfice | Réexaminer uniquement après les étapes de diagnostic. |

**Ce qui ferait changer d’avis** — si deux mises à niveau successives se passent bien, que la fenêtre fonctionne sur les PC cibles et qu’une fonction réelle gagne en facilité de maintenance ou en performance, étendre cette fonction. Si seul le calcul apporte un bénéfice, conserver un moteur indépendant. Si l’écosystème impose plus d’adaptations qu’il n’économise, réutiliser les cas de référence en Rust.

[Suite · Architecture et frontières de confiance](04-architecture.md)
