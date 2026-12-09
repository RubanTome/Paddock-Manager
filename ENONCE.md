# Mini-projet PRG1 — « Paddock Manager » (Formule 1)

Programme C++ en console qui charge les résultats d'un mini-championnat de F1 depuis des fichiers, calcule les classements, affiche des tableaux propres et sauvegarde des rapports.

**Chapitres visés** : 6 (erreurs), 7 (flux et fichiers), 8 (struct, enum class, classes, opérateurs, .h/.cpp).
**En appui** : 1 à 5 (Git, types, références, boucles, conditions, fonctions, surcharge, récursivité, `vector`, `string`).

Les données sont fictives. Le but est d'apprendre : prends le temps de lire tout l'énoncé, puis découpe-le toi-même en étapes avant d'écrire la moindre ligne.

---

## 0. Mise en place

- Repo GitHub public, projet CLion, standard C++17 minimum.
- Commits réguliers, avec des messages clairs (un commit par fonctionnalité).
- Dossier `data/` fourni (voir section 1). Le programme doit trouver ses fichiers à partir d'un chemin passé en paramètre ou saisi par l'utilisateur, pas écrit en dur dans plusieurs endroits.
- Le code est découpé en fichiers `.h` / `.cpp` par classe (voir section 8).
- Pas de pointeurs ni d'allocation dynamique, pas de variables globales modifiables.

## 1. Les données

### `drivers.csv`
Première ligne = en-tête, ensuite un pilote par ligne, champs séparés par `;` :
```
code;prenom;nom;equipe;numero
VER;Max;Verstappen;Red Bull;1
```

### `raceN_nom.txt` (un fichier par course)
Première ligne : `RACE;<nom du GP>;<nombre de tours>`
Ensuite une ligne par pilote : `code;position_grille;statut;tours_effectues;temps_total`
```
RACE;Monaco;78
ALO;7;FIN;78;1:45:14.168
ANT;10;DNF;30;-
```
- Statut : `FIN` (a terminé), `DNF` (abandon), `DSQ` (disqualifié).
- Temps : `h:mm:ss.mmm`, ou `-` si le pilote n'a pas de temps (DNF, DSQ).
- Dans un fichier, les pilotes FIN sont listés dans l'ordre d'arrivée, les autres à la fin.

### Barème de points (course)
Positions 1 à 10 : **25, 18, 15, 12, 10, 8, 6, 4, 2, 1**. Rien au-delà, rien pour DNF et DSQ.

### `race4_corrompu.txt`
Fichier volontairement défectueux (code inconnu, nombre invalide, temps mal formé, ligne incomplète). Il sert à tester ta gestion d'erreurs.

## 2. Modèle de données (chapitre 8)

À toi de choisir les attributs exacts, mais le modèle doit contenir au minimum :

1. **`enum class`** pour le statut d'un pilote en course, avec les conversions `string` ↔ enum (fonctions libres).
2. **Une classe `RaceTime`** (ou `Duration`) qui représente un temps de course :
   - attribut privé unique en millisecondes ;
   - constructeur par défaut, constructeur à partir de h/m/s/ms, avec validation (minutes et secondes entre 0 et 59, etc.) ;
   - sélecteurs (`hours()`, `minutes()`...), pas de modificateurs inutiles ;
   - opérateurs `+`, `-`, `==`, `<` (et ce qui en découle logiquement) ;
   - `operator<<` pour afficher `h:mm:ss.mmm` et `operator>>` pour le lire.
3. **Une classe `Driver`** : code, prénom, nom, équipe, numéro, avec constructeur, sélecteurs, `operator<<`.
4. **Un `struct RaceEntry`** (une ligne de résultat) : code du pilote, position de grille, statut, tours, temps.
5. **Une classe `Race`** : nom du GP, nombre de tours, `vector<RaceEntry>`. Elle fournit `operator[]` (version `const` et version modifiable, avec `at()`-like pour les accès invalides) et des fonctions membres `const` là où c'est logique.
6. **Une classe `Championship`** qui regroupe les pilotes et les courses chargées.
7. Au moins **une fonction qui retourne un `std::pair`** (par exemple le pilote le plus rapide sur une course, avec son temps).
8. Au moins **un `struct`** qui sert de ligne de classement (code, points, victoires, meilleure place...).

Réfléchis à : ce qui est `private` ou `public`, ce qui est `const`, ce qui passe par référence (`const&`), ce qui peut être une fonction membre ou externe.

## 3. Lecture des fichiers (chapitre 7)

- Lire `drivers.csv` et chaque fichier de course avec `ifstream`.
- Découper chaque ligne avec `getline` puis `stringstream` (séparateur `;` : `getline(ss, champ, ';')`).
- Lire le temps `h:mm:ss.mmm` caractère par caractère avec `get()` ou `>>` combiné à un `char` séparateur (c'est ce que fait ton `operator>>` de `RaceTime`).
- Vérifier l'état des flux (`fail()`, `eof()`, `is_open()`) et ne jamais supposer qu'une lecture a réussi.
- Charger tous les fichiers `race*.txt` d'une liste de noms donnée par l'utilisateur ou lue depuis un fichier `races.list` que tu définis toi-même.

## 4. Gestion des erreurs (chapitre 6)

- Les fonctions de lecture et de validation **lèvent des exceptions** (`std::invalid_argument`, `std::out_of_range`, `std::runtime_error`...) selon le type d'erreur : à toi de justifier le choix de chaque type.
- Le programme principal **capture** par référence, avec plusieurs `catch` distincts, et affiche des messages clairs : fichier introuvable, ligne illisible (avec le numéro de ligne), code pilote inconnu, temps invalide, etc.
- Une course corrompue ne doit pas faire planter le programme ni empêcher de charger les autres : on l'ignore ou on saute les lignes fautives, avec un message.
- Utilise `assert` pour les **préconditions** internes (qui sont des bugs du programmeur, pas des erreurs de l'utilisateur) et explique dans un commentaire pourquoi ce n'est pas une exception.
- Pour **trois fonctions** de ton choix, écris en commentaire quelle garantie elles offrent (no-throw, forte ou de base) et vérifie que c'est vrai. Au moins une doit offrir la garantie forte (par exemple le chargement d'une course : soit elle est entièrement ajoutée, soit pas du tout).

## 5. Calculs et classements (chapitres 1 à 5)

1. **Classement pilotes** : points cumulés sur toutes les courses chargées. Égalité de points : plus de victoires, puis plus de deuxièmes places, etc. Si toujours égalité, ordre alphabétique du nom.
2. **Classement constructeurs** : somme des points des deux pilotes de l'équipe.
3. **Statistiques d'une course** : écart entre le premier et chaque pilote, nombre d'abandons, gain/perte de positions par rapport à la grille (le plus grand gagnant, le plus grand perdant).
4. **Pilote le plus régulier** : par exemple le plus petit écart-type ou la moyenne de position d'arrivée la plus basse (tu choisis et tu documentes).
5. **Fonction récursive** (au moins une, imposée) : par exemple calculer le nombre de scénarios de podium possibles parmi N pilotes, ou la somme des points restant à gagner jusqu'à la fin de la saison. Elle doit avoir un cas de base clair.
6. Une **surcharge de fonction** (au moins une) qui a du sens, par exemple `pointsFor(int position)` et `pointsFor(const RaceEntry&)`.
7. **Un tri** que tu écris toi-même au moins une fois (tri par sélection ou à bulles sur un `vector`). Ensuite, tu peux utiliser `<algorithm>` si le cours le permet, mais pour cette partie, l'objectif est de manipuler les indices et les boucles toi-même.

## 6. Affichage (chapitre 7 : `iomanip`)

Les tableaux doivent être alignés proprement avec `setw`, `left`/`right`, `setfill`, `setprecision`/`fixed` :
```
 Pos | Pilote              | Equipe        | Pts
-----+---------------------+---------------+-----
   1 | Max Verstappen      | Red Bull      |  68
   2 | ...
```
- Classement pilotes, classement constructeurs, résultats d'une course (avec temps ou écart, `DNF`/`DSQ` à la place du temps).
- Affiche les écarts sous la forme `+12.345s` pour le temps relatif au vainqueur.

## 7. Sauvegarde (chapitre 7)

- Option « exporter » : écrit les classements dans un fichier texte (`ofstream`), avec choix entre **écraser** et **ajouter à la fin** (mode `append`).
- Écrire d'abord le rapport dans un `stringstream`, puis le sortir en une fois dans le fichier ou l'écran : le même code de formatage sert aux deux.
- Un export CSV (séparateur `;`) des classements, que tu peux relire avec ton propre programme (aller-retour).

## 8. Organisation du code (chapitre 8, compilation)

- Un couple `.h`/`.cpp` par classe ; gardes d'inclusion ou `#pragma once` ; pas de `using namespace std;` dans les `.h`.
- Déclarations dans les `.h`, définitions dans les `.cpp`. Les `#include` strictement nécessaires dans chaque fichier.
- `main.cpp` ne contient que le menu et la logique d'appel.
- `CMakeLists.txt` lisible ; le projet compile sans warnings avec `-Wall -Wextra`.

## 9. Menu interactif (chapitres 2 et 3, flux d'entrée)

```
1. Charger les pilotes
2. Charger une course
3. Classement pilotes
4. Classement constructeurs
5. Résumé d'une course
6. Exporter
0. Quitter
```
- Saisie utilisateur **robuste** : si on tape `abc` quand un nombre est attendu, le programme ne boucle pas à l'infini (`cin.fail()`, `clear()`, `ignore()`), et redemande.
- Impossible de demander un classement sans avoir chargé les pilotes ; ces cas sont signalés.

## 10. Niveaux et bonus

**Niveau 1 : socle** (sections 1 à 4 + classement pilotes + menu minimal). Fonctionne sur `race1`, `race2`, `race3`.

**Niveau 2 : examen** (tout ce qui précède, section 5 à 9 complètes).

**Niveau 3 : bonus** (pour aller plus loin)
- Une `class` d'exception à toi (héritant de `std::exception`) pour distinguer les erreurs de données.
- Un `operator=` ou un constructeur de copie écrit à la main sur une classe, avec justification de pourquoi tu en as (ou pas) besoin (règle des trois).
- Prise en compte du `DSQ` pour retirer rétroactivement des points, et du changement de grille.
- Un petit **simulateur de course** : tirer des temps aléatoires (`<random>`) et générer un fichier de course au format de la section 1, que ton programme sait relire.
- Tests : un `main` secondaire qui vérifie tes fonctions avec des `assert`.

## 11. Pour t'auto-évaluer

Avant de me demander une relecture, vérifie :
- [ ] Le programme tourne sur les 3 courses valides et donne des classements plausibles (calcule-en un à la main pour vérifier).
- [ ] `race4_corrompu.txt` ne fait pas planter le programme, chaque défaut est signalé séparément.
- [ ] Aucun `catch (...)` qui avale tout sans rien dire.
- [ ] Les arguments non modifiés sont passés par `const&`, les fonctions membres non modifiantes sont `const`.
- [ ] Un `enum class` à la place de chaque nombre magique.
- [ ] Chaque fonction fait une seule chose et son nom le dit.
- [ ] Tu sais expliquer chaque ligne que tu as écrite.

## Comment on travaille ensemble

1. Lis tout l'énoncé, puis écris-moi ton découpage en étapes (même brouillon). Je te dirai ce qui manque.
2. Tu codes, tu pousses sur ton repo public, tu me donnes le lien.
3. Je lis ton code sans le modifier et je te rends une relecture avec des questions et des indices, pas la solution.
