[Accueil](../README.md) · 01 sur 07 · [Cartographie →](02-sentinel.md)

# Le produit à viser

## Pourquoi refaire une partie de Sentinel ?

Une réécriture complète obligerait à entretenir deux applications pendant que le produit Rust continue d’évoluer. Le projet mérite cet effort seulement s’il produit quelque chose de vérifiable beaucoup plus tôt. Trois résultats seraient déjà utiles séparément.

1. **Un banc de comparaison.** Les mêmes données donnent les mêmes conclusions dans les deux langages. Les cas où les versions divergent deviennent des tests de non-régression pour Sentinel.
2. **Un petit diagnostic Windows autonome.** Quelqu’un peut comprendre un manque de place ou de mémoire sans donner les droits administrateur, créer un compte ou envoyer un rapport.
3. **Une décision d’architecture.** On sait combien coûte la maintenance d’une lecture Windows, d’une règle de calcul et d’un écran en Blood. On peut décider quels modules futurs ont intérêt à utiliser ce langage.

Le troisième résultat compte même si l’application expérimentale reste interne. Si une nouvelle version du compilateur oblige à retravailler l’interface à chaque mise à jour, il vaut mieux le savoir après deux écrans.

## Démonstration cible

### Première ouverture

La fenêtre porte le nom **Blood Sentinel · Expérimental**. L’accueil propose **Lire la mémoire et les disques** et **Comparer deux captures de jeu**. Une mention courte annonce que les mesures restent dans la session. La personne choisit son parcours. Une démonstration, si elle existe, porte en permanence la mention **Données fictives** et ne se mélange jamais aux lectures du PC.

Aucun téléchargement, demande d’élévation, scan de dossiers, recherche de mise à jour ou test de charge ne démarre à l’ouverture. La fermeture arrête les mesures et libère les données de la session.

### Parcours A · « Mon PC ralentit, où regarder ? »

Après un clic, la fenêtre reste utilisable. Les cartes s’actualisent séparément. Voici un **exemple fictif** de ce que l’on voudrait lire.

| Carte | Affichage proposé | Ce que la personne peut en conclure |
| --- | --- | --- |
| Mémoire | **92 % utilisés** · 1,3 Gio disponibles sur 16 Gio | La mémoire est très sollicitée à cet instant. Reprendre la mesure dans les mêmes conditions. |
| Disque système C | **8 Gio libres sur 128 Gio** · 6,25 % pour ce compte | Il reste peu de place. Vérifier les fichiers à conserver avant toute intervention. |
| Disque D | **Lecture impossible** · accès refusé | La capacité est inconnue. Une seconde tentative reste possible. |
| Couverture | **Bilan partiel** · mémoire et espace uniquement | La fiabilité, la protection et la santé physique des disques restent à vérifier. |

**Actualiser** remplace le relevé. Le détail indique l’heure, la source, l’unité et le motif d’un avertissement. Si D redevient accessible, sa carte se met à jour sans réutiliser une donnée d’une ancienne lecture. L’écran ne désigne aucune application comme cause du ralentissement.

Le gain recherché est concret. Un disque qui annonce 8 Gio libres et un disque inaccessible exigent des réactions différentes. Un résumé unique « deux problèmes » ferait perdre cette information.

### Parcours B · « Mon jeu a-t-il moins de saccades ? »

La personne possède deux exports bruts PresentMon, par exemple avant et après un réglage qu’elle a modifié elle-même. Elle sélectionne les fichiers, choisit le jeu et le flux puis vérifie la méthode et la durée. Blood Sentinel ne lance ni le jeu ni une capture.

Prenons deux séries fictives de 1 000 intervalles de présentation chacune.

| Mesure | A · cadence régulière | B · quelques images lentes |
| --- | ---: | ---: |
| Composition | 1 000 × 20 ms | 980 × 19 ms et 20 × 69 ms |
| Durée | 20 s | 20 s |
| FPS présentés moyens | 50 | 50 |
| Temps médian | 20 ms | 19 ms |
| 99ᵉ percentile | 20 ms | 69 ms |
| FPS du 1 % le plus lent | 50 | 14,49 |
| Intervalles au-delà de 33,33… ms | 0 | 20 |

**Conclusion affichable** — « La moyenne reste à 50 FPS. Les images les plus lentes prennent davantage de temps dans B. » Cela ne démontre pas que le réglage en est la cause. Le PC, la scène et la charge de fond peuvent avoir changé. Les [calculs et conditions de comparaison](05-parite.md) reprennent la méthode de Sentinel 6.5.

Si A contient des temps de présentation et B des temps d’affichage, les deux résumés restent consultables. L’écart est masqué avec une explication et un moyen de choisir un autre flux. **Effacer la comparaison** retire les résumés de la session sans toucher aux fichiers.

## Organisation de l’interface

| Vue | Contenu principal | États à concevoir dès le départ |
| --- | --- | --- |
| Vue d’ensemble | Deux actions, portée du bilan, mesures récentes | Jamais lancé, en cours, partiel, terminé, interrompu |
| Détail d’une mesure | Source, instant, unité, seuil éventuel, explication | Valeur disponible, refus d’accès, source absente, donnée périmée |
| Comparer | Sélection A et B, choix du flux, tableau, résumé | Fichier incompatible, lecture annulée, données insuffisantes, comparaison possible |
| À propos | Version de l’expérience, règles de référence, limites, confidentialité | Informations consultables hors ligne |

La première interface doit rester lisible à **880 × 580** et profiter de **1 150 × 775**, dimensions déjà exercées par [les tests de Sentinel](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/src/tests.rs). En fenêtre étroite, les cartes passent sur une colonne et le tableau garde le nom de la mesure en face de ses deux valeurs. Les nombres sont alignés, les unités restent visibles et les valeurs absentes ont un libellé.

Les commandes doivent fonctionner au clavier, avec un focus visible et un ordre prévisible. Le lecteur d’écran doit annoncer le résultat et son unité. Un changement de couleur seul ne suffit pas. Vérifier les agrandissements, le contraste renforcé et la réduction des animations. Toute courbe doit avoir un équivalent textuel.

La [direction visuelle Verre fumé](https://github.com/mathmart-AI/Sentinel/blob/v6.5.0/docs/verre-fume.md) pourra inspirer une variante opaque. La priorité reste la lecture des chiffres. L’ouverture d’une fenêtre, le rendu des accents et la navigation clavier sont à éprouver avant d’investir dans les thèmes.

## Ambition à trois horizons

| Horizon | Usage autonome | Ce qui justifie de poursuivre |
| --- | --- | --- |
| Première preuve | Comparer les règles sur des données fictives, puis obtenir deux vraies lectures Windows | Un résultat reproductible et explicable sur compte standard |
| Première édition de diagnostic | Les deux parcours précédents dans une fenêtre native, sans historique par défaut | Une personne peut réaliser les deux tâches et expliquer les limites du bilan sans assistance |
| Édition élargie éventuelle | Matériel, diagnostic, moniteur, historique volontaire, comparaison de mesures et prévisualisation des profils | Les fournisseurs Windows, l’accessibilité et le coût de suivi du langage sont maîtrisés |

Une édition de maintenance impliquerait ensuite un choix séparé pour chaque écriture. Appliquer un profil réversible, nettoyer définitivement un cache et installer un pilote n’ont ni les mêmes conséquences ni les mêmes possibilités de retour arrière.

## Ce qu’on diffère volontairement

- **Le score global sur un PC réel** attend la couverture complète du bilan. Un calcul exact sur quatre groupes inventés ne prouve rien sur la machine.
- **Le suivi des applications et les journaux** impliquent une conservation locale et des explications de confidentialité. La première session demeure volatile.
- **Le catalogue, les mises à jour et les pilotes** demandent une chaîne de confiance distincte et une gestion rigoureuse des autorisations.
- **Le nettoyage, les sauvegardes, les profils actifs et les réparations** restent dans le produit Rust. Aucune action d’écriture ne sera présentée comme disponible.
- **Une édition Store ou une mise à niveau de Sentinel** exigerait une autre décision de produit. La coexistence est le scénario normal de l’expérience.

## Comment juger l’utilité

Lors d’une recette accompagnée, demander à une personne de retrouver le disque qui manque d’espace, de dire si les protections ont été contrôlées, puis de choisir la capture la plus régulière dans l’exemple à 50 FPS. Relever la première mauvaise interprétation et l’endroit où elle apparaît. Si elle croit avoir lancé un nettoyage, conclu à une panne ou validé toutes les protections du PC, revoir le texte et le parcours avant d’ajouter une page.

[Suite · Ce qu’il faut réellement porter](02-sentinel.md)
