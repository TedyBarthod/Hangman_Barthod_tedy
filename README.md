# Hangman - Pendu Girafe

Jeu du pendu (Hangman) en C# WPF, réalisé pour le TP2 de BTS CIEL 1.

**Auteur :** Tedy Barthod

## Le jeu

Le joueur doit trouver un mot caché en cliquant sur des lettres.

- Si la lettre est dans le mot, elle s'affiche à sa place et le bouton devient vert.
- Si la lettre n'est pas dans le mot, le bouton devient rouge et le joueur perd une vie (une feuille d'acacia).
- Le joueur a 7 vies et 60 secondes.
- Bonne lettre : +3 secondes. Mauvaise lettre : -5 secondes.
- Il gagne quand toutes les lettres du mot sont trouvées.
- Il perd quand il n'a plus de vies ou plus de temps.

À la place du pendu classique, une girafe en peluche se construit sous un acacia à chaque erreur.

## Outils

- Visual Studio 2022
- C# / WPF (.NET Framework 4.7.2)

## Lancer le projet

1. Ouvrir `Hangman_Barthod_tedy.slnx` avec Visual Studio 2022.
2. Faire **Générer → Régénérer la solution**.
3. Lancer avec **F5**.

## Organisation des fichiers

| Fichier / dossier | Rôle |
|---|---|
| `MainWindow.xaml` | L'interface : titre, chrono, girafe, mot, lettres, vies |
| `MainWindow.xaml.cs` | Le code du jeu et la classe `ListeMots` |
| `Assete/motsPendu.txt` | La liste des mots (un mot par ligne) |
| `Assete/Images/` | Les images du jeu |
| `Assete/Musique/` | Les musiques du jeu |

## Les images

| Image | Utilisation |
|---|---|
| `fond_savane.png` | Fond de la fenêtre |
| `pendu_1.png` | Début de la partie : l'acacia seul |
| `pendu_2.png` à `pendu_7.png` | La girafe se construit à chaque erreur |
| `pendu_8.png` | Partie perdue : la girafe est triste |
| `feuille_pleine.png` | Une vie restante |

## Les musiques

| Musique | Quand elle joue |
|---|---|
| `calme.mp3` | Pendant la partie |
| `stress.mp3` | Quand il reste 15 secondes ou moins |
| `victoire.mp3` | Partie gagnée |
| `defaite.mp3` | Partie perdue |

## Retours des testeurs

J'ai fait tester le jeu à ma famille. Voici leurs retours :

| Testeur | Avis | Remarque |
|---|---|---|
| Ma mère | 👍 A bien aimé | — |
| Mon père | 👍 A bien aimé | Propose un système de niveaux pour que le jeu soit plus équitable |
| Ma nièce | 👍 A beaucoup aimé | Trouve le jeu trop dur à certains moments |
| Mon neveu Luis | 👎 N'aime pas la musique | N'aime pas les musiques choisies |
| Ma sœur | 👍 A bien aimé | Trouve que le jeu est bien |

**Bilan :** 4 testeurs sur 5 ont aimé le jeu. Les deux remarques qui reviennent sont la difficulté et la musique.

## Améliorations possibles

- Ajouter des niveaux (Facile / Moyen / Difficile) : plus ou moins de temps, mots plus ou moins longs. Ça répond à mon père et à ma nièce.
- Ajouter un bouton pour couper la musique, pour ceux qui ne l'aiment pas comme Luis.

## Avancement

- [x] Interface (XAML) : fond, girafe, mot, lettres de A à Z, vies
- [x] Style des boutons (survol, clic, vert si trouvée, rouge si absente)
- [x] Code du jeu (C#) : lettres, erreurs, victoire, défaite
- [x] Chrono de 60 secondes
- [x] Musiques (calme, stress, victoire, défaite)
- [x] Liste de mots lue dans un fichier texte
- [x] Tests par des utilisateurs
