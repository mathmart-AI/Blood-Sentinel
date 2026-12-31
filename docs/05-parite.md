[Accueil](../README.md) · [← Architecture](04-architecture.md) · 05 sur 07 · [Validation →](06-validation.md)

# Règles de référence et scénarios de parité

Ce cahier prépare les cas que Rust et Blood devront traiter de la même façon. **Les valeurs attendues ci-dessous viennent de la lecture du code et de calculs sur données fictives.** Elles ne sont pas des mesures d’un PC ni le résultat d’une campagne Windows.

Chaque scénario devra conserver un identifiant, la version de référence, l’entrée factuelle, la décision attendue et l’explication présentée. Les résultats futurs de chaque implémentation seront consignés séparément. Les groupes H, M et F couvrent le premier cycle. Les groupes V, W et R préparent les extensions.

## H · Indice de santé de la 6.5.0

Sources principales — [calcul Rust](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/health.rs), [niveaux des constats](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/model.rs), [affichage du bilan](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/ui/home.rs) et [scénarios d’interface](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/tests.rs).

| Volet | Poids | Avertissement | Critique |
| --- | ---: | ---: | ---: |
| Sécurité | 35 % | −15 | −25 |
| Fiabilité | 25 % | −7 | −25 |
| Stockage | 20 % | −7 | −25 |
| Performance | 20 % | −7 | −25 |

Chaque volet commence à 100 lors de sa première prise en compte. Un résultat informatif ou validé ne coûte aucun point. Une erreur ou un groupe vide rend le volet indisponible pour tout le bilan, même si un autre groupe réussit ensuite. Un volet absent reste indisponible.

Un titre pénalisable n’est compté qu’une fois **par volet**. La première pénalité rencontrée l’emporte, même si une alerte plus grave arrive ensuite avec le même titre. Les titres sont comparés exactement. Un résultat informatif n’utilise pas ce droit à pénalité. Le score a un plancher de zéro.

Le total n’existe qu’avec quatre scores valides. Additionner les quatre produits du score par le poids, ajouter 50 et prendre la partie entière après division par 100. Cet arrondi à l’entier supérieur en cas de demi-point est important. Aucun poids n’est redistribué.

**Exemple.** Avec deux avertissements de même titre en sécurité et trois volets sans pénalité, les scores sont 85, 100, 100 et 100. La moyenne pondérée est 94,75. L’écran affiche **95/100**.

Le [barème PowerShell historique](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/Modules/Core.psm1#L288-L296) attribue −25, −15, −7 et −3 aux niveaux Critical, High, Medium et Low. La 6.5.0 Rust classe les avertissements selon le volet et n’applique pas une déduction générique de trois points. Le choix proposé est de conserver le comportement Rust. Une variante historique éventuelle devrait avoir un nom et des résultats séparés.

### Jeux de référence

Dans ce tableau, les volets non mentionnés ont chacun un groupe validé, sauf mention explicite. Un groupe manquant et un groupe vide doivent être représentés séparément.

| Cas | Entrée fictive | Attendu |
| --- | --- | --- |
| H01 | Quatre groupes validés | 100 partout, total 100 |
| H02 | Trois volets validés, sécurité absente | Sécurité inconnue, total absent |
| H03 | Deux avertissements de sécurité avec le même titre | Sécurité 85, total 95 |
| H04 | Deux avertissements de sécurité de titres différents | Sécurité 70, valeur pondérée 89,5, total 90 |
| H05 | Même titre en sécurité et performance, un avertissement dans chaque volet | 85 et 93, total 93 |
| H06 | En stockage, avertissement puis critique de même titre dans deux groupes | Stockage 93, total 99. Les deux constats restent consultables. |
| H07 | Même cas, critique puis avertissement | Stockage 75, total 95 |
| H08 | En fiabilité, information puis avertissement de même titre | Fiabilité 93, total 98 |
| H09 | Groupe vide de fiabilité entre deux groupes validés | Fiabilité indisponible, total absent |
| H10 | Échec en stockage puis réussite d’une autre lecture du même bilan | Stockage indisponible, total absent |
| H11 | Six critiques distinctes en performance | Performance 0, total 80 |
| H12 | Même séquence suivie d’une erreur | Performance indisponible, total absent |
| H13 | Un score reçu dépasse 100 | Aucun total valide |
| H14 | Sécurité 60, fiabilité 100, stockage 75, performance 93 | 79,6 avant arrondi, total 80 |
| H15 | Quatre observations isolées mais des fournisseurs requis manquent dans le bilan réel | Garde de couverture de Blood Sentinel. Aucune note présentée comme l’indice du PC. |

**Difficulté à anticiper.** H06 et H07 donnent des résultats différents. Si des fournisseurs s’exécutent en parallèle, agréger selon l’ordre défini dans [l’inventaire](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/windows/inventory.rs) et [l’orchestrateur](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/windows/mod.rs). L’ordre d’arrivée des réponses ne doit pas décider de la gravité retenue. Une évolution vers la pénalité maximale serait un changement de règle explicite.

## M · Mesures locales et périmètre du bilan

Références — [mémoire, démarrage, volumes et disques physiques](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/windows/inventory.rs), [lecture des capacités du compte](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/windows/storage.rs).

Il existe trois questions distinctes au sujet d’un disque. Le bilan demande s’il manque de place ou si le matériel signale une dégradation. La veille demande si la capacité disponible au compte passe sous son seuil. L’analyse de volume examine aussi son état avant une éventuelle opération. Le [seuil de 15 % pour certaines opérations](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/disks.rs) ne doit pas remplacer les deux premières règles.

| Cas | Entrée | Attendu |
| --- | --- | --- |
| M01 | Charge mémoire Windows de 89 %, puis 90 % | Information, puis avertissement dès 90 % |
| M02 | Lecture mémoire refusée | Échec de lecture, aucune valeur à 0 % par défaut |
| M03 | 10 Gio libres sur 100 Gio dans le bilan | Seuils atteints exactement, aucune pénalité d’espace |
| M04 | 10 Gio moins un octet sur 50 Gio | Avertissement sur la quantité absolue, malgré un pourcentage proche de 20 % |
| M05 | 12 Gio libres sur 150 Gio | Avertissement sur la proportion de 8 %, malgré plus de 10 Gio |
| M06 | Volume lisible, zéro octet libre et capacité positive | Mesure valide de manque de place |
| M07 | Taille nulle ou inconnue, ou lecture du compte incohérente avec plus de libre que de capacité | Donnée inutilisable. Éviter un calcul de pourcentage. |
| M08 | Deux lecteurs fixes et un lecteur réseau, l’un des fixes disparaît | Mesure du fixe restant, indisponibilité signalée pour l’autre, aucun relevé de capacité réseau |
| M09 | Windows distingue l’espace total libre et celui permis par le quota du compte | Le relevé manuel présente celui du compte et nomme cette portée |
| M10 | Santé du disque physique égale à 0, 1, 2 ou inconnue | Respectivement validé, avertissement, critique, échec de lecture |
| M11 | 14 puis 15 entrées de démarrage connues | Information puis avertissement dès 15 |
| M12 | RAM et espace disponibles, état physique et démarrage non mesurés | Afficher les valeurs brutes. Aucun score de volet présenté comme complet. |

Un Gio vaut 1 073 741 824 octets. Le **bilan Rust** avertit en dessous de 10 % libres **ou** en dessous de 10 Gio libres. La **veille** utilise uniquement un pourcentage configurable. M03 à M05 décrivent le bilan. Pour une première carte à portée « compte », indiquer clairement toute règle indicative utilisée et ne pas la présenter comme une lecture WMI du volume entier.

## F · Fluidité et captures PresentMon

Références — [guide utilisateur](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/temps-image.md), [statistiques et comparaison](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/monitor/frames.rs), [lecture du CSV](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/monitor/frames/csv.rs) et [tests](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/monitor/frames/tests.rs).

### Méthode

- **Séparer les flux** par programme, identifiant du processus et chaîne de présentation. Dans chaque flux, distinguer présentation, production CPU et affichage.
- **Choisir la bonne colonne.** Pour la cadence présentée, préférer `MsBetweenPresents`. À défaut, `FrameTime` ou `MsBetweenAppStart` mesure la production CPU. `DisplayedTime` est indépendant et décrit l’affichage.
- **Calculer la cadence** en divisant le nombre d’intervalles valides par leur durée totale en secondes. La moyenne de cadences instantanées donnerait une autre réponse.
- **Calculer les percentiles** sur les temps triés au rang arrondi vers le haut. Pour quatre intervalles, la médiane de référence est la deuxième valeur triée.
- **Calculer le 1 % low** sur les intervalles les plus longs. Arrondir leur nombre vers le haut, puis rapporter ce nombre à leur durée cumulée en secondes. Compter aussi les intervalles strictement supérieurs à un trentième de seconde.
- **Comparer B à A** seulement pour le même nom d’exécutable, sans distinction de casse ASCII, et la même méthode. Chaque côté doit avoir au moins 100 intervalles et 10 secondes, aucune donnée invalide et un écart de durée au plus égal à 10 % de la durée la plus longue. Le PID peut changer entre deux sessions.

### Résultats de référence

| Cas | Entrée | Attendu |
| --- | --- | --- |
| F01 | 10, 20 et 30 ms | 50 par seconde, médiane 20 ms, P95 et P99 de 30 ms. Résumé seul, série trop courte pour A/B. |
| F02 | [Les deux séries de 1 000 intervalles](01-produit.md) | Moyenne 50 pour chacune, P99 de 20 et 69 ms, 1 % low de 50 et environ 14,49 |
| F03 | Premier intervalle présenté à zéro ou NA, puis intervalles valides | Début sans référence signalé une fois, sans pénaliser la comparaison pour ce seul motif |
| F04 | Zéro au milieu des présentations | Un intervalle invalide, comparaison interdite |
| F05 | NA dans le temps d’affichage | Image non affichée comptée à part, absence de durée artificielle |
| F06 | Plusieurs PID ou chaînes pour le même programme | Résumés séparés, choix explicite du flux |
| F07 | Même exécutable, flux de présentation face à un flux d’affichage | Résumés consultables, aucun écart entre méthodes |
| F08 | 100 intervalles valides de 100 ms dans chaque série | Durée de 10 s, comparaison possible si les autres conditions sont remplies |
| F09 | 99 intervalles valides sur 12 s | Résumé possible, comparaison refusée |
| F10 | Durées de 18 et 20 s, puis 17,9 et 20 s | Première paire admise à la limite de 10 %, seconde refusée |
| F11 | Même session en UTF-8 avec et sans BOM, virgule ou point-virgule selon le format | Mêmes statistiques. Virgule décimale acceptée avec séparateur point-virgule. |
| F12 | En-tête ambigu, colonnes manquantes, guillemets incomplets ou nom contenant un chemin | Refuser le fichier sans afficher un calcul décalé |
| F13 | Série vide, ou aucune durée exploitable | Indiquer l’absence de valeur. Aucun résultat fictif à zéro. |
| F14 | Annulation ou échec pendant le remplacement de B | Conservation du B précédent, aucun mélange des flux |
| F15 | Dépassement d’une limite d’import | Refus explicite, aucune statistique tronquée |

**Bornes de la référence** — 128 Mio par fichier, 500 000 lignes de données, 16 Kio par ligne, 256 colonnes et 128 combinaisons de programme, PID et chaîne. Une combinaison peut fournir plusieurs métriques. Les intervalles admis vont de 0,001 à 600 000 ms inclus. Tester pour chaque limite la valeur exacte et son dépassement. Prévoir un fichier local terminé et écarter les liens, les emplacements réseau ou les données à rappeler du cloud.

## V · Veille et moniteur, après le premier cycle

Sources — [logique de veille](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/watch.rs), [tests temporels](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/watch/tests.rs) et [moniteur](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/moniteur.md).

| Cas | Séquence fictive | Attendu |
| --- | --- | --- |
| V01 | Veille désactivée puis activée | Pas de relevé périodique préalable. Premier relevé à l’activation puis toutes les 15 minutes. |
| V02 | Seuil de 10 %, lectures 10 → 9 → 8 → 11 → 9 → 12 → 9 % | Deux nouvelles notifications, aux deux passages sous 10 % qui suivent un état armé |
| V03 | Alerte masquée, lecture impossible, nouvelle lecture à 8 % | Aucun rappel prématuré, aucun disque fictivement plein pendant l’échec |
| V04 | Désactivation pendant une lecture puis réponse tardive | Aucun rétablissement de l’alerte ou du relevé désactivé |
| V05 | Capacité et libre au maximum d’un entier non signé de 64 bits | Aucune alerte ni débordement. Répéter autour de 5, 10 et 15 %. |
| V06 | Première lecture CPU, réveil après suspension, compteur qui régresse | Recréer la référence avant d’annoncer une variation. Aucune pointe inventée. |
| V07 | Deux moteurs GPU à 40 % et 65 % sur le même adaptateur | Charge de l’adaptateur à 65 % selon la méthode du moteur le plus actif |

## W · WinSAT, distinct des FPS et de l’indice de santé

Sources — [comparabilité des mesures](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/benchmark/mod.rs) et [guide du benchmark](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/benchmark.md). Ces cas utilisent des bilans fictifs et ne nécessitent aucune charge réelle.

| Cas | Changement entre A et B | Attendu |
| --- | --- | --- |
| W01 | 7,4 puis 7,7 sur un composant comparable | +0,3 point WinSAT, aucun pourcentage d’accélération ni effet sur la santé |
| W02 | Build inconnue ou différente, alimentation inconnue, charge initiale inconnue ou supérieure à 25 %, écart de charge supérieur à 15 points | Tous les écarts masqués |
| W03 | Charge de 10 puis 25 %, autres conditions identiques | Les deux limites inclusives sont respectées |
| W04 | Processeur ou mémoire différents ou inconnus | Masquer indice, CPU et mémoire, garder les autres écarts admissibles |
| W05 | Disque principal différent ou non identifié | Masquer indice et disque |
| W06 | Carte graphique ou pilote différent ou inconnu | Masquer indice et graphique de bureau |
| W07 | Deux plans d’alimentation connus mais différents | Signaler le changement. Il peut être la variable étudiée. |
| W08 | B plus ancien que A, incomplet ou déjà connu | Ne pas remplacer la référence ni inventer un nouvel essai |
| W09 | Arrivée d’un 31ᵉ essai valide avec la plus ancienne mesure épinglée | Conserver la référence et retirer la plus ancienne mesure non épinglée |

## R · Limites à préserver avant de parler de maintenance

| Cas | Situation simulée | Décision attendue |
| --- | --- | --- |
| R01 | Préférence initialement absente | L’aperçu du retour prévoit une valeur absente, distincte de zéro |
| R02 | Réglage modifié par ailleurs depuis la sauvegarde | Signaler le conflit et éviter le rétablissement forcé |
| R03 | Fichier remplacé entre estimation et action | Invalider l’aperçu, aucune action sur le remplaçant |
| R04 | Mesures de caches sur 7, 30 et 90 jours | Les catégories d’âge se recouvrent. Ne jamais additionner les trois totaux. |
| R05 | Session de jeu interrompue et nouvelle instance du même nom | Distinguer les instances et proposer l’examen de l’état antérieur sans appliquer de profil automatiquement |

Les références pour ces limites sont [la restauration](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/restauration.md), [le nettoyage](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/nettoyage.md) et [la session de jeu](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/session-jeu.md). Elles décrivent les conséquences à éviter. Aucun essai d’écriture n’est prévu dans la première phase.

[Suite · Comment établir les preuves](06-validation.md)
