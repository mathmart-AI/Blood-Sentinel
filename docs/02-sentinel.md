[Accueil](../README.md) · [← Produit](01-produit.md) · 02 sur 07 · [Faisabilité →](03-blood.md)

# Le périmètre réel de Sentinel

## Une référence stable pour comparer

La base retenue est l’édition complète [Sentinel 6.5.0 du 30 décembre 2026](https://github.com/mathmart-AI/Sentinel/releases/tag/v6.5.0). Le 31 décembre, le tag, la branche principale consultée et la version stable publiée désignaient le commit `242958fcb6e41737f0e749b2d3fb8c9411f27333`. Les liens vers le code ci-dessous ciblent cette version.

Le dépôt contient aussi une génération PowerShell avec tableau de bord web. La [génération Rust](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/Cargo.toml) utilise Iced pour la fenêtre et les interfaces natives de Windows pour ses opérations. Porter les scripts, le serveur local et le système de profils de la [version historique](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/SENTINEL-v4.md) produirait un autre logiciel. La différence est particulièrement visible sur les pénalités de l’indice de santé.

### Inventaire mesuré

Comptage des fichiers Rust suivis par Git sous [`src/`](https://github.com/mathmart-AI/Sentinel/tree/v6.5.0/src), lignes physiques, commentaires, lignes blanches et tests compris. Chaque fichier n’apparaît que dans une ligne du tableau.

| Ensemble | Fichiers | Lignes | Conséquence pour le portage |
| --- | ---: | ---: | --- |
| `windows/` | 34 | 11 692 | Chaque famille d’API doit être validée sur Windows. |
| `ui.rs` et `ui/` | 15 | 6 701 | Le chemin de navigation se transpose. Le code Iced est à repenser. |
| `app.rs` et `app/` | 2 | 2 395 | Coordination, états, opérations longues et droits traversent l’application. |
| `monitor/` | 13 | 4 967 | Calculs portables, horloges, activité par application et import de captures. |
| `storage/` | 9 | 3 763 | Parcours, comparaisons, inventaire de jeux et actions sur fichiers. |
| `tests.rs` et `tests/` | 3 | 2 643 | Scénarios transversaux. D’autres tests se trouvent dans les modules. |
| Autres modules | 41 | 13 541 | Modèles, règles, pilotes, mises à jour, profils, rapports, distributions et autres fonctions. |
| **Total** | **117** | **45 702** | Hors installateur, site, catalogues externes, scripts historiques et dépendances. |

Les seuls répertoires Windows, interface et coordination ci-dessus représentent **20 788 lignes**, soit **45,5 %** du total. C’est une indication de la place de ces sujets dans le dépôt. Du code dépendant de Windows et du rendu existe aussi ailleurs. Le volume ne se convertit ni en pourcentage de réutilisation ni en jours de développement.

Le comptage des attributs Rust en début de ligne donne **311 mentions de `#[test]`** et **30 de `#[ignore]`**. Ces dernières désignent des tests à lancer séparément. Les conditions de compilation, les éditions et les essais nécessitant une machine particulière influencent l’exécution. Ces nombres décrivent le texte des sources. Ils ne constituent ni un taux de couverture ni un nombre de tests réussis.

## Les deux éditions donnent déjà une frontière utile

Le [modèle de navigation](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/app.rs) contient 14 destinations possibles en comptant les variantes propres aux éditions. La [politique du diagnostic Store](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/store.rs) conserve huit destinations et limite les tâches autorisées. Cette séparation donne un précédent utile pour une application de consultation. Elle décrit le code du tag. Elle ne certifie pas la version effectivement distribuée par le Store.

**Pour Blood, commencer avec un périmètre plus réduit.** La première édition Blood peut apprendre de cette séparation tout en ayant sa propre identité, son propre périmètre et aucun accès aux actions de maintenance. Les libellés ci-dessous désignent les destinations de Sentinel, pas un menu à recopier intégralement.

## Décision par fonction

**Premier cycle** désigne les deux parcours proposés. **Extension** désigne une piste après évaluation. **Différé** implique une décision distincte avant tout travail actif sur cette fonction.

| Destination de référence | Premier usage envisageable en Blood | Difficulté déterminante et décision |
| --- | --- | --- |
| [Vue d’ensemble](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/ui/home.rs) | Relevé partiel et explication des données absentes | **Premier cycle.** Total sur données fictives complètes seulement. Couverture à prouver avant d’afficher l’indice du PC. |
| [Matériel](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/windows/inventory.rs) | Inventaire filtrable, lecture du nom et de l’état d’un composant | **Extension.** WMI, rapprochement des sources et périphériques sans données. Séparer cet inventaire de toute offre de pilote. |
| [Moniteur](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/moniteur.md) | Un relevé mémoire et les [captures de fluidité](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/temps-image.md) | **Premier cycle** pour ces deux fonctions. **Extension** pour les courbes CPU, GPU, débits, batterie et températures. |
| [Benchmark](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/benchmark.md) | Comparer deux mesures fictives, ensuite lire un bilan WinSAT déjà présent | **Extension.** Contrôler le contexte et la date. **Différé** pour le lancement de charge et le journal persistant. |
| [Mises à jour](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/catalogue.md) | Classer des offres fictives et expliquer les exclusions | **Différé** pour Windows Update, WinGet, paquets éditeur, pilotes et mise à jour de l’application. Chaque canal exige ses propres vérifications. |
| [Sécurité](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/windows/protection.rs) | Présenter des états simulés, puis tester une lecture locale disponible au compte | **Extension.** Distinguer dernier état connu, protection active et donnée impossible à lire. **Différé** pour analyses et corrections. |
| [Démarrage](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/startup.rs) | Regrouper et expliquer les entrées connues | **Extension.** Les sources et les droits diffèrent. Toute désactivation ou restauration reste séparée. |
| [Diagnostics](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/diagnostics.md) | Lire des états, agréger des événements fictifs et expliquer les limites | **Extension.** Le produit évalue notamment 53 règles de registre de sécurité et 12 de performance. La lecture avancée avec privilèges reste différée. |
| [Profils](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/profiles.rs) | Montrer les effets théoriques des profils sur une configuration fictive | **Extension** pour l’aperçu. **Différé** pour toute application, session de jeu, restauration et modification de préférences Windows. |
| [Stockage](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/stockage.md) | Capacité disponible au compte, sans parcourir les dossiers | **Premier cycle.** **Extension** pour inventaire et doublons. **Différé** pour déplacer, recycler ou restaurer des fichiers. |
| [Applications](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/applications.md) | Inventaire en lecture seule par origine, compte et architecture | **Extension.** Un rapprochement incertain reste distinct. **Différé** pour MSI, réparation et désinstallation. |
| [Caches](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/ui/caches.rs) | Estimations par catégorie et ancienneté dans l’esprit du diagnostic | **Extension.** Commencer sur arborescences fictives. Les périodes de 7, 30 et 90 jours se recouvrent. |
| [Entretien](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/nettoyage.md) | Étudier les règles d’exclusion avec les mêmes données que Caches | **Différé.** Suppression définitive, intégrité système et optimisation ont des effets très différents. |
| [Historique](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/chronologie.md) | Résultats de la session, puis agrégats datés sur demande | **Extension.** Définir rétention, effacement et contenu de l’export avant de persister une seule mesure. |

## Cinq fonctions transversales à chiffrer séparément

1. **[Veille et alertes](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/veille.md).** Une mesure manuelle, un seuil, un rappel, une icône de notification et une vérification de version sont des responsabilités différentes. La première expérience ne lit que la capacité à la demande.
2. **[Activité par application](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/activite.md).** Une donnée de processus peut identifier une activité privée. Le direct, les agrégats sur sept jours et la durée d’observation ont des règles distinctes. Le suivi reste volontaire et s’arrête à la fermeture.
3. **[Jeu temporaire](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/session-jeu.md) et [copies de parties](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/parties.md).** Le premier agit sur le compte et doit récupérer après interruption. Le second touche des fichiers personnels et restaure à part. Aucun de ces mécanismes n’est requis pour comparer des FPS.
4. **[Restauration](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/restauration.md).** Une valeur initialement absente, une valeur à zéro et une lecture impossible doivent rester distinctes. Certaines actions n’ont aucun retour global. Une sauvegarde Sentinel existante appartient à Sentinel.
5. **[Distribution](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/publication.md).** Setup NSIS, ZIP, diagnostic MSIX, catalogue et site ont des cycles différents. La construction d’un exécutable Blood ne démontre aucune de ces capacités.

## Le véritable chemin d’un bilan

Dans [la répartition des tâches Windows](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/windows/mod.rs) et [l’inventaire](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/windows/inventory.rs), le bilan agrège plusieurs groupes par volet.

| Volet | Groupes à retrouver pour revendiquer la même couverture |
| --- | --- |
| Sécurité | Audit local des protections utilisé par le bilan |
| Fiabilité | Batterie et indicateurs de fonctionnement, redémarrage demandé, événements système récents, périphériques |
| Stockage | Volumes logiques fixes et état des disques physiques |
| Performance | Entrées de démarrage et mémoire vive |

Un libellé de matériel présent dans le rapport ne veut pas dire qu’il compte dans l’indice. À l’inverse, reproduire simplement les quatre poids ne vérifie pas que tous les groupes requis ont été collectés. Le [contrat de parité](05-parite.md) sépare donc le calcul de l’indice et le droit de le présenter comme un bilan réel.

## Survivre à l’évolution du vrai Sentinel

Au 31 décembre 2026, les propositions [6.6 · séries WinSAT et CSV](https://github.com/mathmart-AI/Sentinel/pull/43) et [7.0 · accueil et Verre fumé](https://github.com/mathmart-AI/Sentinel/pull/44) étaient ouvertes en brouillon. La première éclaire la comparabilité et les changements de format. La seconde éclaire la personnalisation et l’accessibilité. Le CSV de séries WinSAT et les captures brutes PresentMon sont deux formats distincts.

À chaque nouvelle stable, relever les différences dans les règles, les sources Windows et les parcours. Classer chaque écart comme correction à reprendre, évolution à évaluer ou choix propre à Blood. Conserver les résultats de la référence précédente. Une nouvelle règle ne doit pas faire disparaître un échec historique en changeant silencieusement la valeur attendue.

[Suite · Ce que permet Blood aujourd’hui](03-blood.md)
