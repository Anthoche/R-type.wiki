# Guide utilisateur — Créer votre propre dossier `Game/` pour un nouveau jeu

Ce guide explique comment cloner le jeu d’exemple, structurer votre propre dossier `Game/`, brancher vos scènes et votre logique de jeu à l’Engine existant, puis lancer le client/serveur. L’objectif est d’obtenir un « template » clair que vous pouvez adapter rapidement.

<br****>

## Prérequis
- Outils de build: `cmake`, un compilateur C++20 ou supérieur.
- Dépendances gérées via `vcpkg` (déjà configuré par le projet).
- Architecture générale du repo: `Engine/` (moteur), `Client/`, `Server/`, `Game/` et exemples `Game_SmashBros/`.

## Vue d’ensemble de l’architecture
- `Engine/` fournit: scènes de rendu, gestion d’entités, utilitaires de sérialisation, etc.
- Un « jeu » est essentiellement un ensemble de scènes + logique:
  - `Game/Scene/` contient vos scènes (menu, partie, salle d’attente, paramètres…).
  - `Game/Game_logic/` contient la logique spécifique au gameplay (entités, comportements…).
  - `Game/Assets/` contient vos ressources (sprites, sons, maps…).

## Créer un nouveau dossier de jeu (minimum viable)
Objectif: créer juste ce qu’il faut pour que le moteur compile et lance votre variante, sans dépendre d’un dossier `Game/` existant dans le repo.

Étapes essentielles:
1) Arborescence minimale à créer
   - À la racine, créez un dossier `Game_MonJeu/` avec cette structure:
```
Game_MonJeu/
  Assets/
    sprites/
  Game_logic/
    Rungame.hpp
    Rungame.cpp
  Scene/
    Include/
      SceneHandler.hpp
      MenuScene.hpp
      GameScene.hpp
    SceneHandler.cpp
    MenuScene.cpp
    GameScene.cpp
```

2) Contrats attendus par l’engine
   - Conservez les noms de classes suivants: `SceneHandler`, `MenuScene`, `GameScene`.
   - Chaque scène doit fournir au minimum: constructeur, `update()`, `render()`.
   - `SceneHandler` doit créer la première scène (menu) et permettre la transition vers `GameScene`.

3) Chemins d’assets
   - Dans `MenuScene.cpp` et `GameScene.cpp`, référencez vos fichiers via `Game_MonJeu/Assets/...` (ou des chemins relatifs équivalents valides à l’exécution).

4) Logique de jeu minimale
   - Implémentez `Rungame.hpp/.cpp` pour gérer l’état de base de la partie (ex: création du joueur, boucle de mise à jour de quelques entités).

5) Intégration CMake
   - Si votre build sélectionne une variante de jeu, ajoutez l’inclusion de `Game_MonJeu/` dans les `CMakeLists.txt` comme un nouveau bloc de sources.
   - Alternative simple: réutiliser les mêmes noms de cibles/fichiers que le jeu par défaut attendu par le build, mais pointant vers `Game_MonJeu/`.

Avec ces 5 points, le projet démarre avec votre jeu minimal (menu → jeu) et reste compatible avec le reste du code, sans copier depuis un dossier `Game/` du repo.

## Brancher vos scènes à l’Engine
- Point d’entrée: `Engine/Rendering/scene/ASceneHandler.cpp` et votre `SceneHandler` dédié dans `Game_MonJeu/Scene/SceneHandler.cpp`.
- Votre `SceneHandler` gère le cycle de vie: création, changement et rendu des scènes (menu → salle d’attente → jeu…).
- Chaque scène expose généralement:
  - un constructeur (init des ressources/état)
  - `update()` pour la logique frame
  - `render()` pour le dessin

Exemple (idées clés à adapter, voir implémentations existantes):
- `MenuScene` crée les boutons et transitions vers `RoomSelectScene`.
- `WaitingScene`/`ServerWaitScene` gèrent la synchro réseau avec le serveur.
- `GameScene` crée/drive la logique de partie (entités, collisions, projectiles…).

## Logique de jeu (`Game_logic`)
- `Rungame.hpp/.cpp` joue souvent le rôle d’orchestrateur gameplay.
- Utilisez `Engine/Core` et `Engine/Utils` pour manipuler entités, composants et sérialisation.

Bonnes pratiques:
- Centralisez la configuration (tailles, vitesses, dégâts) dans des constantes ou des fichiers de données.
- Limitez les dépendances directes avec le rendu: passez par des composants/systèmes.
- Ajoutez des tests unitaires pour la logique pure quand c’est possible.

## Intégration CMake
- Le projet racine inclut déjà `Game/` et peut inclure d’autres variantes.
- Si vous créez `Game_MonJeu/`, assurez-vous que les `CMakeLists.txt` concernés prennent en compte vos nouveaux fichiers.
- Stratégies simples:
  - Conserver les mêmes noms de cibles que `Game/` si vous remplacez le jeu par défaut.
  - OU créer des options CMake (ex: `-DGAME_VARIANT=MonJeu`) et conditionner l’inclusion de `Game_MonJeu/`.


## Ressources (`Assets`)
- Placez vos sprites dans `Game_MonJeu/Assets/sprites/...` et adaptez les chemins dans le code des scènes.
- Vous pouvez définir vos entités via des fichiers JSON (par scène ou par niveau) pour décrire types, composants et paramètres (position, vitesse, PV, sprite, etc.). Ces JSON sont ensuite chargés/parsé via les utilitaires d’entités/sérialisation (voir `Engine/Utils`).
- Gardez des noms explicites et des formats supportés par le moteur de rendu (Raylib dans `Engine/Rendering`).
- Versionnez uniquement les assets nécessaires; évitez les très gros fichiers.

## Réseau (client/serveur)
- Côté code, l’essentiel des définitions partagées vit dans le dossier `Shared/` (messages, structures communes, constantes de protocole).
- Deux types de connexion sont utilisés: TCP et UDP.
  - TCP: pour les échanges fiables (connexion, états critiques, métadonnées).
  - UDP: pour les mises à jour fréquentes et temps-réel (positions, inputs), avec latence réduite.
- Les scènes d’attente (`WaitingScene`, `ServerWaitScene`) gèrent simplement la phase de connexion et la transition une fois prêt.
- Le protocole peut être enrichi si besoin: ajoutez de nouveaux types de messages et structures dans `Shared/`, et adaptez `Client/` et `Server/` en conséquence.

## Conseils d’architecture
- Séparez strictement: scènes (navigation/présentation) vs gameplay (systèmes/entités).
- Factorisez les utilitaires dans `Engine/Utils` plutôt que de dupliquer.
- Restez cohérent avec les conventions des fichiers existants (nommage, includes dans `Scene/Include`, etc.).
- Faites évoluer progressivement: commencez par une scène et une entité jouable, puis ajoutez ennemis/obstacles/projectiles.

## Dépannage rapide
- Crash au chargement: vérifier les chemins d’assets et que les fichiers existent.
- Rien ne s’affiche: confirmer que `SceneHandler` crée bien la première scène (Menu) et appelle `render()`.
- Problèmes d’input: vérifier le mapping clavier/souris utilisé par Raylib (voir `Engine/Rendering`).
- Désync réseau: tracer l’envoi/réception et comparez les états sérialisés.

## Aller plus loin
- Ajouter un système de configuration (difficulté, résolution) via `SettingsScene`.
- Intégrer des niveaux via des fichiers (Tiled, JSON) et un parseur dédié.
- Implémenter un système d’événements pour décorréler modules et scènes.

<br>

## Compiler
### Dépendances (Linux)
- Installez les outils: compilateur C++, `cmake`, `ninja-build` (optionnel), `pkg-config`, `git`.
- Installez les libs graphiques/X11 si nécessaire: `libxinerama-dev libxcursor-dev libxrandr-dev libxi-dev mesa-common-dev libgl1-mesa-dev`.
- Initialisez les submodules: `git submodule update --init --recursive`.

### Build (Linux)
```bash
mkdir build
cd build
cmake ..
make
```

Pour compiler les tests unitaires:
```bash
make tu
```

### Build (Windows – Visual Studio 2022)
```bash
mkdir build
cd build
cmake .. -G "Visual Studio 17 2022"
cmake --build . --config Debug
cd Debug
```

### Lancement (Linux)
- Serveur: `./rtype_server [PORT]`
- Client: `./rtype_client [IP] [PORT] [NAME]`

Exemple:
```bash
./rtype_server 4242
./rtype_client 127.0.0.1 4242 Paco
```
