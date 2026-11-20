[English](Getting-Started) · [Deutsch](Getting-Started-de) · [Español (España)](Getting-Started-es) · [Español (Latinoamérica)](Getting-Started-la) · **Français** · [Italiano](Getting-Started-it) · [Polski](Getting-Started-pl) · [Português (Brasil)](Primeiros-Passos) · [Русский](Getting-Started-ru) · [日本語](Getting-Started-ja) · [简体中文](Getting-Started-zhs) · [繁體中文](Getting-Started-zht)

# Premiers pas

## Téléchargement

Prends le dernier **WOTH2-Toybox-<version>-windows-x86_64.zip** sur la [page Releases](https://github.com/mistersprinkles1/woth2-toybox/releases/latest). Il fait environ 160 Mo et il est gratuit. Il marche sous Windows 10 et 11. Sous Linux, prends **WOTH2-Toybox-<version>-linux-x86_64.tar.gz** sur la même page.

Pas de PC, ou tu joues sur console ? Utilise le site web : [woth2toybox.com](https://woth2toybox.com). Voir [Site web et consoles](Website-and-Consoles-fr).

## Installation

1. Clic droit sur le zip › **Extraire tout**.
2. Ouvre le dossier et double-clique sur **WOTH2 Toybox**.
3. Une fenêtre demande **Installer le Toybox ?**
   - **INSTALLER** le met dans ton menu Démarrer et sur ton Bureau, comme n'importe quel autre programme. Ça prend quelques secondes, puis le Toybox se rouvre. Après ça, tu peux supprimer le dossier téléchargé.
   - **PAS MAINTENANT** le lance depuis le dossier cette fois et redemande la prochaine fois.
   - **LE GARDER ICI** le lance depuis le dossier et ne redemande plus jamais.

Tu peux le désinstaller quand tu veux dans **Paramètres Windows › Applications › Applications installées**. Tes notes et tes paramètres restent dans tous les cas.

Il marche avec le Contrôle intelligent des applications (Smart App Control) de Windows 11 activé. Les seuls programmes du zip sont les fichiers officiels de Godot et de Node.js, tous deux signés par leurs créateurs. Tout le reste, ce sont des fichiers de contenu.

**Linux :** décompresse le fichier et lance **WOTH2 Toybox**. Il n'y a pas de fenêtre d'installation. Il se lance depuis le dossier où tu l'as décompressé.

## Premier lancement

**1. Le message.** Un grand message dit que le Toybox est un outil non officiel fait par un fan. Clique sur **J'AI COMPRIS**. Il s'affiche à chaque lancement jusqu'à ce que tu coches **Ne plus afficher**. Tu peux le faire revenir avec **Paramètres › REVOIR LE MESSAGE**. **REJOINDRE LE DISCORD** sur le message ouvre le Discord du Toybox dans ton navigateur. Le message reste affiché.

![Message au lancement](images/notice.png)

**2. Trouver ta sauvegarde.** Le Toybox trouve tout seul ta sauvegarde de Way of the Hunter 2, ici :

```
%LOCALAPPDATA%\WOTH2\Saved\SaveGames\Account_<number>\SaveData.nrgs
```

Si plusieurs comptes Steam jouent sur le PC, il prend la sauvegarde du compte connecté à Steam à ce moment-là.

S'il ne trouve pas de sauvegarde, tu as **Aucun fichier de sauvegarde trouvé** avec trois boutons :
- **CHOISIR MON FICHIER DE SAUVEGARDE…** choisis une sauvegarde ailleurs (.nrgs ou .bak).
- **JE JOUE SUR CONSOLE** utilise-le sans sauvegarde : la carte complète, chaque troupeau et zone de besoin, tes notes et l'encyclopédie.
- **RÉESSAYER** cherche encore.

**3. Trouver le jeu.** Le Toybox lit les cartes et l'encyclopédie dans les fichiers du jeu, donc il cherche le jeu dans tes bibliothèques Steam. S'il ne les trouve pas, tu as **Où est le jeu ?** Clique sur **TROUVER LE DOSSIER DU JEU** et choisis le dossier qui s'appelle « Way of the Hunter 2 ». Pour savoir où il est : dans Steam, clic droit sur le jeu › Gérer › Parcourir les fichiers locaux.

**4. Première fois sur chaque carte.** La première fois que tu ouvres une carte, il affiche *Première fois sur New Laurentia : lecture des fichiers du jeu* avec une barre de chargement. Ça n'arrive qu'une fois. Après une mise à jour du jeu, ça peut revenir.

**5. Fenêtres qui ne s'affichent qu'une fois.** Tu peux voir une fenêtre sur les nouveautés, et une qui s'appelle **AIDE À AMÉLIORER LES SCORES DE TROPHÉE** qui te demande si tu veux partager tes abattages. Voir [Paramètres](Settings-fr#aide-à-améliorer-les-scores-de-trophée).

## L'écran

La barre du haut est sur chaque page :

| Bouton | Ce qu'il fait |
|---|---|
| **CARTE** | La carte de chasse. Voir [Carte](Map-fr). |
| **STATISTIQUES** | Ton journal de chasse en chiffres et en graphiques. Voir [Statistiques](Stats-fr). |
| **ENCYCLOPÉDIE** | Le codex du jeu, plus comment marchent les trophées, les troupeaux et le reste. Voir [Encyclopédie](Encyclopedia-fr). |
| **SAUVEGARDES** | Sauvegardes de secours et copies de sauvegarde. Voir [Sauvegardes](Saves-fr). |
| **DÉFIS** | Défis du jour et de la semaine, et tes récompenses. Voir [Défis](Challenges-fr). |
| **CLASSEMENT** | Compare ta chasse avec celle des autres chasseurs du Toybox. Voir [Classement](Leaderboard-fr). |
| **PARAMÈTRES** | Toutes les options. Voir [Paramètres](Settings-fr). |
| **ACTUALISER** | Relit la sauvegarde (F5). Sans risque pendant que le jeu tourne. |
| **NOUVEAUTÉS · v1.3.1** | Ce qui a changé, version par version. Le numéro est la version que tu as. |
| **MOD POUR LE JEU** | Toybox Stats, le mod qui met ton carnet de chasse dans le jeu : télécharge-le et vois comment l'installer, pour Windows et pour Steam Deck / Linux. |
| **WIKI** | Ouvre ce wiki. |
| **DISCORD** | Ouvre le Discord du Toybox dans ton navigateur. |
| **AVIS** | Envoie un bug, une correction, une demande ou ton avis. |
| **?** | Touches et souris (F1). |
| **☕** (petite tasse, tout à droite) | Soutenir le Toybox. Ça ne débloque rien et n'achète rien. |

Pendant que le jeu tourne, la barre du haut affiche **JEU LANCÉ · LECTURE SEULE** en rouge. Tout marche quand même. Seuls CHARGER, IMPORTER UNE SAUVEGARDE et REPARTIR DE ZÉRO sur la page Sauvegardes attendent que le jeu soit fermé.

## Suivre le jeu

Quand le jeu sauvegarde, le Toybox voit la nouvelle sauvegarde et la lit tout seul (*Le jeu a sauvegardé. Voici la nouvelle sauvegarde.*). Tu peux jouer avec le Toybox ouvert sur un deuxième écran. Si tu préfères cliquer toi-même, mets **Paramètres › Nouvelles sauvegardes** sur **Je clique sur ACTUALISER** : le bouton ACTUALISER devient doré quand il y a une nouvelle sauvegarde.

Le jeu n'écrit dans la sauvegarde que quand il sauvegarde, donc les nouveaux prélèvements apparaissent après ta prochaine sauvegarde dans le jeu.

## Mises à jour

Quand une nouvelle version sort, une fenêtre affiche **Nouvelle version : X** :
- **METTRE À JOUR** la télécharge (environ 160 Mo), la met en place et rouvre le Toybox. Tes notes, tes paramètres et tes sauvegardes restent.
- **PLUS TARD** redemande au prochain lancement.

Sous Linux, la fenêtre a **TÉLÉCHARGER** à la place : prends le nouveau fichier et décompresse-le par-dessus l'ancien. Tes notes, tes paramètres et tes sauvegardes restent.

Pas envie d'attendre le prochain lancement ? **Paramètres › Mises à jour › CHERCHER UNE MISE À JOUR** regarde tout de suite.

Après la mise à jour, un message affiche *Mis à jour en X.* Si quelque chose a raté, il dit pourquoi, et tu peux télécharger toi-même le nouveau zip sur [Releases](https://github.com/mistersprinkles1/woth2-toybox/releases/latest).

Clique sur **NOUVEAUTÉS** dans la barre du haut pour voir ce qui a changé.

## Où sont gardées les choses

- Tes notes, tes épingles et tes paramètres restent sur ton PC, dans le dossier du Toybox. Ils ne vont jamais dans ta sauvegarde du jeu.
- Les copies faites sur la page Sauvegardes vont dans `%LOCALAPPDATA%\woth2-toybox\backups`.
- Tu veux aussi tes notes sur un autre PC ou un téléphone ? Active la [Sauvegarde cloud](Settings-fr#sauvegarde-cloud).
