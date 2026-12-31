[Accueil](../README.md) · [← Règles](05-parite.md) · 06 sur 07 · [Plan →](07-plan.md)

# Comment décider sur résultats mesurés

**État initial** — protocole proposé. Aucune comparaison chronométrée Rust/Blood, aucun binaire Windows de Blood Sentinel et aucune campagne sur PC client ne sont disponibles à cette date.

## 1. Les hypothèses à vérifier

| Hypothèse | Expérience décisive | Si elle échoue |
| --- | --- | --- |
| Les règles se portent fidèlement | Mêmes entrées synthétiques et mêmes décisions dans les deux langages | Isoler l’écart avant d’étendre le périmètre. Conserver le cas réduit. |
| Blood peut interroger Windows sans intermédiaire lourd | Mémoire et volumes sur compte standard, puis une lecture WMI séparée | Garder le noyau de calcul seul ou chiffrer un petit adaptateur. |
| L’interface native peut convenir à Sentinel | Deux parcours réels sur écran modeste, clavier, Narrateur, mise à l’échelle et reprise | Limiter le travail à l’outil de validation tant que le défaut persiste. |
| Blood apporte un avantage mesurable | Même charge, mêmes sorties, mesure du temps, de la mémoire et de l’effort de modification | Garder la version distribuée en Rust et récupérer les tests utiles. |
| L’outil peut être maintenu | Deux migrations successives du compilateur avec reprise des preuves | Suspendre l’extension si la remise à niveau consomme le budget de développement. |

## 2. Établir la fidélité fonctionnelle

Le [cahier de parité](05-parite.md) décrit **42 scénarios du premier cycle** — 15 pour l’indice, 12 pour les mesures et 15 pour les captures. Les 21 scénarios de veille, WinSAT et restauration servent à préparer la suite. Un scénario peut nécessiter plusieurs entrées de test.

1. **Figer la référence.** Conserver le tag Rust, les versions des outils, le sens de chaque unité et la version du scénario. Travailler sur une copie de référence isolée si une exécution Rust devient nécessaire.
2. **Calculer indépendamment les réponses simples.** Les exemples chiffrés doivent rester vérifiables à la main. Les divergences avec le code de référence sont examinées avant de changer l’attendu.
3. **Exécuter les mêmes cas.** Utiliser des données artificielles et des horloges contrôlées. Séparer règle reproduite, garde supplémentaire propre à Blood et lecture d’un véritable fournisseur. H15 vérifie par exemple une condition de présentation supplémentaire.
4. **Comparer les résultats avant le rendu.** Compteurs, choix du flux, niveaux, raisons des refus et présence des scores doivent être identiques pour les cas communs. Traiter à part les libellés, les arrondis et le format régional.
5. **Conserver les contre-exemples.** Toute divergence reproductible donne un petit cas supplémentaire indiquant la révision touchée. Ne jamais remplacer un attendu uniquement parce que Blood rend une autre valeur.

Pour les valeurs flottantes issues des mêmes séries, proposition de départ pour l’écart numérique admissible — le plus grand de 0,000001 unité et d’un milliardième de la valeur absolue de référence. Cette tolérance s’applique aux résultats calculés avant affichage. Le franchissement d’un seuil, l’autorisation de comparer et le choix d’un percentile restent des décisions exactes. Une différence qui modifie le texte affiché doit être expliquée.

**Condition de réussite** — chaque scénario applicable dispose d’une décision vérifiable. Zéro divergence inexpliquée sur les règles communes et zéro résultat complet présenté à tort. Un test ignoré, inapplicable ou impossible à exécuter apparaît séparément.

## 3. Où exécuter les essais

| Environnement | Preuves recherchées | Ce qu’il ne permet pas de conclure |
| --- | --- | --- |
| macOS arm64 | Calculs, cas générés, lecture de données synthétiques, logique de navigation | Fonctionnement de l’exécutable ou de l’interface Windows |
| Windows Server 2025 x64 isolé | Construction native, compatibilité binaire, tests déterministes, démarrage, lectures autorisées, fermeture | Expérience d’un utilisateur sur portable, GPU réel et ensemble des fournisseurs clients |
| Windows 11 x64, compte standard, PC fixe | Affichage réel, disques multiples, pilote graphique, français, clavier et contraste | Effet de la batterie, veille et changement de densité sur portable |
| Windows 10 x64 de test, compte standard | Démarrage sur l’autre famille cible, interface, mesures, dépendances | Couverture de toutes les versions, éditions et politiques du système |
| Portable Windows 11 x64 | Secteur et batterie, écran interne et externe, veille, reprise, réduction, éventuellement GPU hybride | Comportement de tout le parc matériel |
| Configuration complémentaire | Anglais, quota de stockage, lecteur amovible, accès restreint, session distante et rendu logiciel | Validation universelle des périphériques ou des comptes d’entreprise |

Utiliser des machines de test pour les lectures natives. Ne pas remplir un disque, changer un profil, installer un pilote, couper une protection, lancer WinSAT ou modifier une préférence du poste de développement pour provoquer un cas. Simuler les situations qui nécessiteraient une modification du système.

Le plan reprend la distinction déjà faite dans la [recette Windows de Sentinel](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/validation-windows.md). Une exécution sur serveur peut établir qu’un programme démarre. Elle ne vaut pas certification de compatibilité matérielle.

## 4. Comparer Rust et Blood sans fausser le résultat

La question utile est le coût d’une même tâche pour un même niveau de vérification. Comparer le temps d’ouverture de toute l’application Rust à un outil Blood qui ne lirait que la mémoire donnerait un résultat inutilisable.

### Expériences proposées

| Essai | Charge identique des deux côtés | Mesures | Interprétation |
| --- | --- | --- | --- |
| Calcul de l’indice | Groupes valides, mixtes, dupliqués et incomplets. Plusieurs volumes de données. | Temps par lot, allocations si disponibles, décisions | Un écart sur quelques microsecondes par bilan a peu de valeur pour l’utilisateur. |
| Import PresentMon | Même CSV synthétique, mêmes limites et erreurs. Paliers de 1 000, 100 000 puis 500 000 lignes sous la limite de taille. | Lecture seule, analyse et tri, durée totale, pic de mémoire, temps d’arrêt | Bon candidat pour détecter un gain visible sur fichiers volumineux. |
| Mémoire et capacité | Mêmes fonctions Win32 et même portée du compte | Durée de l’appel et du traitement mesurées séparément, ressources ouvertes puis libérées | Les différences de quota, de cache ou de moment de lecture ne mesurent pas le langage. |
| Démarrage | Deux programmes au périmètre comparable, même première vue sur données figées | Première image, première interaction possible, mémoire résidente et mémoire privée | Isoler le coût du rendu de celui d’une lecture WMI ou d’un service distant. |
| Session prolongée | Fenêtre ouverte, réduite, rouverte et imports répétés sur la même machine | Temps CPU, mémoire, nombre de ressources Windows ouvertes, blocages, retour au repos | Repérer une dérive ou une activité après annulation. |
| Maintenance du code | Ajouter le même cas de seuil, le même motif d’erreur puis modifier un champ d’entrée | Temps de travail actif, fichiers touchés, tests ajoutés, défauts détectés, adaptations d’outils | Mesurer ce qu’il coûtera d’entretenir le projet dans six mois. |

### Conditions de mesure

- Comparer des constructions optimisées, sans instrumentation de débogage, pour la même architecture et un niveau d’instructions compatible. Consigner compilateur, options, dépendances et mode de rendu. Une version instrumentée sert à expliquer un problème séparément.
- Sur le même poste, conserver alimentation, résolution, version Windows et charge de fond aussi stables que possible. Exécuter les deux versions à tour de rôle en alternant l’ordre. Ne pas les lancer en concurrence.
- Séparer les premiers démarrages des essais répétés. Pour les opérations courtes, prévoir cinq passages de chauffe puis trente paires mesurées par condition. Regrouper les opérations trop brèves en lots. Refaire la série dans une seconde session.
- Conserver la médiane, le 95ᵉ percentile, les minimums, maximums et échecs. Avec trente observations, le haut de la distribution reste fragile. Augmenter l’échantillon si la décision en dépend. Ne pas écarter silencieusement un démarrage lent.
- Pour une session longue, reprendre l’idée des [essais du collecteur Rust](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/windows/monitor/tests.rs) — un premier contrôle court, puis une heure sur PC dédié. Mesurer aussi l’application avec sa fenêtre. Préciser si 100 % de CPU représente un cœur ou l’ensemble de la machine.
- Séparer les lectures volatiles des cas déterministes. Comparer une capacité au même type de compteur Windows, sous le même compte. Pour la RAM, noter l’instant et les fluctuations observées entre les lectures. Un écart sur une machine vivante appelle une vérification sur données figées.

### Quand parler d’un avantage ?

Choisir la métrique principale **avant** les essais. Pour l’import, proposition initiale — temps jusqu’au résumé utilisable sur le grand fichier et pic de mémoire. Une baisse d’au moins 15 % du temps médian et de 250 ms sur le grand cas, répétée sur deux sessions sans dégradation notable de la mémoire, mériterait d’être étudiée. Un gain mémoire d’au moins 20 % avec une durée comparable serait une autre piste.

Ces seuils servent de règle de décision interne provisoire. Ils ne sont ni des performances observées ni une norme du langage. Si la dispersion entre répétitions est du même ordre que le gain, conclure **indéterminé**. Si les deux implémentations sont déjà instantanées pour l’usage réel, privilégier l’entretien, les diagnostics et les ressources.

Pour la maintenance, refaire une modification comparable après apprentissage et consigner la familiarité de la personne avec chaque langage. Chronométrer les migrations séparément. Éviter une conclusion fondée sur le nombre de lignes ou sur le seul temps de compilation.

## 5. Vérifier l’expérience et l’isolement

| Contrôle | Critère de passage proposé |
| --- | --- |
| Accueil | Les commandes restent utilisables hors ligne, sans fenêtre administrateur. L’édition expérimentale est identifiable. |
| Bilan incomplet | Après un refus de lecture, aucune jauge globale verte, aucun zéro de remplacement, une explication et une possibilité de réessai. |
| Capture | Le remplacement annulé préserve la sélection précédente. Le fichier source reste identique. |
| Accessibilité | Réaliser les deux parcours au clavier à 880 × 580 et 1 150 × 775. Vérifier à 100 %, 150 % et 200 % de mise à l’échelle, avec Narrateur, contraste élevé et animations réduites. |
| Réactivité | Cible proposée de 200 ms pour signaler la prise en compte d’une commande. Mesurer séparément l’arrêt réel de la tâche. Aucune fenêtre figée pendant une importation. |
| Ressources | Après 100 cycles courts et une heure de fonctionnement, rechercher une accumulation de tâches, fichiers ouverts ou mémoire. Toute dérive persistante inexpliquée bloque l’extension. |
| Confidentialité | Aucun envoi initié par l’application et aucune conservation volontaire de captures, chemins ou noms de programme après fermeture. Examiner séparément les effets du système. |
| Coexistence | Aucun changement des réglages, sauvegardes, historiques, raccourcis ou canaux de Sentinel Rust. Le lancement de l’un ne doit pas empêcher l’autre de s’ouvrir pour consultation. |

## 6. Fiche de décision à remplir après chaque campagne

| Champ | État à la date de l’étude |
| --- | --- |
| Référence Rust | 6.5.0 · `242958f` |
| Référence Blood étudiée | 0.0.28 · version à revalider au démarrage du développement |
| Révision de l’application et environnements de recette | À établir |
| Cas communs réussis, écarts, gardes supplémentaires et essais absents | À établir séparément |
| Mesures de temps et mémoire, répétitions, conditions et dispersion | Non mesurées |
| Durée de deux mises à niveau du langage et difficultés observées | Non mesurée |
| Retours d’usage sur les deux parcours et défauts d’accessibilité | À recueillir |
| Décision | Étude documentaire uniquement. Développement à décider. |

Un futur rapport public contiendra les versions, les cas fictifs, les métriques agrégées et les limites. Les captures personnelles, chemins, identifiants matériels et journaux bruts resteront hors du dépôt. Une conclusion négative documentée est un résultat réutilisable.

[Suite · Lots, risques et choix de poursuite](07-plan.md)
