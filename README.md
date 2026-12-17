# Installation, compilation et configuration des projets LARP — Guide général

## 1. Présentation

LARP est un ensemble de projets dont les versions et les distributions peuvent évoluer. Ce guide explique comment récupérer les sources, compiler une version destinée à Windows, retrouver les fichiers générés, configurer le programme et préparer son lancement.

L'objectif est de permettre à une personne qui ne connaît pas Rust ou Cargo de comprendre le fonctionnement d'une compilation et de savoir où intervenir.

Les commandes et fichiers présentés ci-dessous sont des exemples issus d'une distribution VODKA-RDNA. Ils doivent être adaptés aux instructions et à la structure de chaque build.

Sites de suivi et d'information :

- https://buildwatch.online/
- https://portwatch-vi.xyz/

## 2. Comprendre les fichiers du projet

Avant de commencer, il faut identifier le dossier principal du projet, également appelé racine du dépôt.

C'est généralement à cet emplacement que se trouvent les fichiers de configuration et les sources du programme.

Dans un projet Rust, le fichier important à repérer est :

```text
Cargo.toml
```

Ce fichier décrit le projet, ses paquets, ses dépendances et les composants que Cargo peut compiler.

On peut également rencontrer des dossiers comme :

- `src` : fichiers sources d'un programme Rust.
- `crates` : composants ou bibliothèques d'un projet organisé en plusieurs paquets.
- `bin` : scripts ou fichiers destinés au lancement, selon la distribution.
- `target` : fichiers générés par Cargo pendant la compilation.

La structure exacte dépend du dépôt. Il faut donc toujours commencer par examiner les fichiers réellement présents et consulter le README fourni avec les sources.

## 3. Préparer l'environnement de compilation

Les projets écrits en Rust utilisent généralement deux outils principaux :

- **Rust** : le langage utilisé pour développer le programme.
- **Cargo** : l'outil qui gère les dépendances, les paquets et la compilation.

Pour vérifier que ces outils sont installés et accessibles depuis le terminal :

```cmd
rustc --version
cargo --version
```

Si les commandes ne sont pas reconnues, il faut installer ou réparer l'environnement Rust avant de continuer.

Il faut également vérifier les prérequis indiqués par le dépôt : certains projets nécessitent des outils de compilation Windows ou des dépendances supplémentaires.

## 4. Compiler le projet pour Windows

La compilation doit être effectuée depuis la racine du dépôt, là où se trouve le fichier `Cargo.toml` principal.

Dans l'exemple VODKA-RDNA, la commande utilisée est :

```cmd
cargo build --release -p larp
```

Explication :

- `cargo` lance le système de compilation Rust.
- `build` demande la compilation du projet.
- `--release` produit une version optimisée du programme.
- `-p larp` sélectionne le paquet nommé `larp`.

Le nom du paquet doit être vérifié dans le fichier `Cargo.toml` ou dans les instructions du projet. Il ne faut pas supposer que tous les dépôts utilisent le même nom ou la même commande.

### Comment fonctionne la compilation ?

Lorsque la commande est exécutée, Cargo :

1. Lit les fichiers de configuration.
2. Identifie les composants à compiler.
3. Vérifie les dépendances nécessaires.
4. Compile les bibliothèques et les programmes.
5. Génère les fichiers exécutables.
6. Place les résultats dans le dossier de sortie.

La compilation peut prendre du temps, notamment lors du premier build, car Cargo doit télécharger et compiler les dépendances.

À la fin, un message similaire à celui-ci indique que la compilation s'est terminée correctement :

```text
Finished `release` profile [optimized] target(s)
```

Un avertissement `warning` n'indique pas forcément un échec. En revanche, un message `error` signale généralement un problème à résoudre.

**Important :** il faut relancer la compilation lorsque les sources ont changé et que l'on souhaite générer une nouvelle version du programme.

## 5. Où se trouvent les fichiers compilés ?

Avec Cargo, les fichiers générés sont normalement placés dans le dossier :

```text
target\release
```

Dans l'exemple VODKA-RDNA, on y retrouve notamment :

```text
target\release\vodka.exe
```

C'est cet exécutable qui permet ensuite d'utiliser les commandes du programme.

Attention : tous les projets ne génèrent pas nécessairement un fichier appelé `vodka.exe`. Le nom dépend des exécutables déclarés dans le projet et du paquet compilé.

Pour utiliser les commandes depuis la racine du dépôt, on peut par exemple appeler directement :

```cmd
target\release\vodka.exe config
```

Il n'est donc pas nécessaire de déplacer l'exécutable après la compilation.

**À retenir :** on compile depuis la racine du dépôt, mais on retrouve les résultats dans `target\release`.

## 6. Configurer les chemins du programme

Après la compilation, certains programmes ont besoin de connaître l'emplacement des fichiers qu'ils doivent utiliser.

Dans l'exemple LARP, une variable d'environnement permet de définir le dossier du jeu :

```cmd
set LARP_GAME_DIR=<dossier_du_jeu>
```

Cette commande définit la variable pour la session CMD en cours.

Pour afficher les paramètres actifs :

```cmd
target\release\vodka.exe config
```

Dans le build présenté, la commande affiche notamment :

- `game_dir` : dossier du jeu.
- `cache_dir` : emplacement du cache.
- `data_dir` : emplacement des données et réglages.

Les variables et les commandes disponibles doivent être vérifiées dans chaque version. Elles ne sont pas nécessairement identiques entre deux distributions.

## 7. Préparation des shaders

Certains builds proposent une commande spécifique pour rechercher et préparer les shaders.

Dans l'exemple VODKA-RDNA :

```cmd
target\release\vodka.exe prepare-shaders 'C:\Grand Theft Auto VI\game' --pipelines --jobs 4
```

Explication des paramètres :

- `prepare-shaders` : recherche les conteneurs de shaders et lance leur préparation.
- `--pipelines` : demande également la préparation des pipelines graphiques.
- `--jobs 4` : utilise quatre tâches de travail.

Cette étape permet de préparer des éléments graphiques avant leur utilisation par le programme.

La disponibilité de cette commande et ses options dépendent du build. Pour consulter les paramètres réellement disponibles :

```cmd
target\release\vodka.exe prepare-shaders --help
```

Il ne faut pas confondre la préparation des shaders avec la compilation du projet : ce sont deux opérations différentes.

## 8. Organisation des scripts de lancement

Certains builds fournissent des scripts permettant d'automatiser le démarrage du programme.

Dans l'exemple VODKA-RDNA, l'organisation est la suivante :

```text
Projet/
│
├── series-s.cmd
├── series-x.cmd
│
├── bin/
│   ├── launch.ps1
│   └── launcher.conf
│
├── target/
│   └── release/
│       └── vodka.exe
│
├── crates/
└── Cargo.toml
```

Cette structure correspond à l'exemple présenté. Il faut conserver l'organisation réellement fournie par chaque distribution et ne pas créer artificiellement des dossiers ou des scripts qui ne sont pas prévus par le projet.

### Script Series S — `series-s.cmd`

```cmd
@echo off
powershell -NoProfile -ExecutionPolicy Bypass -File "%~dp0\bin\launch.ps1" -Console series-s
```

Ce script appelle le lanceur PowerShell en lui transmettant le profil `series-s`.

### Script Series X — `series-x.cmd`

```cmd
@echo off
powershell -NoProfile -ExecutionPolicy Bypass -File "%~dp0\bin\launch.ps1" -Console series-x
```

Ce script appelle le même lanceur avec le profil `series-x`.

Les deux scripts ne réalisent pas de compilation. Ils servent uniquement à démarrer le programme avec le profil demandé.

## 9. Configuration du lanceur — `bin\launcher.conf`

Dans l'exemple, le fichier `launcher.conf` contient le chemin vers l'exécutable qui doit être utilisé.

Contenu :

```ini
# Configuration du launcher
# Chemin vers l'exécutable à lancer

GAME_EXE=<chemin_vers_executable>
```

La valeur de `GAME_EXE` doit être adaptée à l'installation concernée.

Le nom de la variable doit correspondre à celui attendu par le script PowerShell. Il ne faut pas modifier sa structure sans adapter également le script.

Ce fichier permet de changer le chemin de l'exécutable sans avoir à modifier les scripts CMD.

## 10. Fonctionnement du lanceur PowerShell — `bin\launch.ps1`

Le script PowerShell automatise les étapes nécessaires au démarrage.

Dans l'exemple fourni, il :

1. Récupère le profil de console transmis par le fichier CMD.
2. Identifie son propre emplacement avec `$PSScriptRoot`.
3. Recherche `launcher.conf` dans son dossier.
4. Lit la configuration et récupère `GAME_EXE`.
5. Vérifie la présence de `vodka.exe` dans `target\release`.
6. Se positionne dans le dossier de compilation.
7. Exécute le programme avec les paramètres demandés.

Le chemin vers `target\release` est construit relativement au dossier du script. Cela permet de retrouver le programme sans inscrire le chemin complet de l'installation dans le fichier PowerShell.

Dans cet exemple, la commande de lancement est :

```powershell
& '.\vodka.exe' run $game --execute --console $Console
```

Explication :

- `run` demande au programme de préparer et de lancer le titre.
- `$game` contient le chemin défini dans `GAME_EXE`.
- `--execute` demande le démarrage effectif.
- `--console` indique le profil de console.
- `$Console` reçoit `series-s` ou `series-x`.

Le fonctionnement exact dépend du script fourni par la distribution. Il faut donc toujours vérifier ses paramètres avant de le réutiliser avec un autre build.

## 11. Emplacement des données et des caches

Les données de configuration et les caches ne sont pas nécessairement stockés dans le dossier où se trouve l'exécutable.

Dans l'exemple VODKA-RDNA, les emplacements dépendent du mode de lancement.

### A. Avec le launcher de la distribution

| Contenu | Emplacement |
|---|---|
| Données et réglages | `%APPDATA%\app.vglalala.vodka-rdna\data` |
| Fichier `settings.ini` | Dans le dossier `data` |
| Cache général | `%APPDATA%\app.vglalala.vodka-rdna\cache` |
| Shaders traduits | `%APPDATA%\app.vglalala.vodka-rdna\cache\shaders` |
| Pipelines compilés | Dans le cache VODKA |

### B. Avec `vodka.exe` directement

Sans variables d'environnement personnalisées :

| Contenu | Emplacement |
|---|---|
| Données et réglages | `%LOCALAPPDATA%\larp\data` |
| Fichier `settings.ini` | Dans le dossier `data` |
| Cache général | `%LOCALAPPDATA%\larp\cache` |
| Shaders traduits | `%LOCALAPPDATA%\larp\cache\shaders` |

Ces chemins sont ceux de l'exemple étudié. Une autre distribution peut utiliser un autre nom de dossier ou une autre méthode de stockage.

## 12. Variables d'environnement pour les données et les caches

Dans l'exemple LARP, deux variables permettent de personnaliser les emplacements :

- `LARP_DATA_DIR` : dossier des données et des réglages.
- `LARP_CACHE_DIR` : dossier des caches.

Exemple dans PowerShell :

```powershell
$env:LARP_DATA_DIR = "D:\VodkaData"
$env:LARP_CACHE_DIR = "D:\VodkaCache"
```

Ces variables ne sont prises en compte que si le build les utilise effectivement.

Elles s'appliquent aux programmes lancés depuis la session PowerShell concernée.

## 13. Vérification du build après compilation

Une fois le programme compilé et configuré, il est possible de vérifier les chemins utilisés.

Dans l'exemple, depuis la racine du projet :

```cmd
target\release\vodka.exe config
```

Cette commande permet de contrôler les valeurs actives :

- `game_dir` : dossier du jeu.
- `cache_dir` : dossier du cache.
- `data_dir` : dossier des données.

Si un chemin est incorrect, il faut vérifier les variables d'environnement, les fichiers de configuration et les paramètres du lanceur.

## 14. Procédure générale à retenir

Pour chaque nouveau projet ou nouveau build LARP :

1. Récupérer le dépôt et ses sources.
2. Lire le README et les prérequis de compilation.
3. Repérer le fichier `Cargo.toml`.
4. Vérifier les versions et les outils nécessaires.
5. Identifier le paquet Cargo et la commande de compilation adaptés.
6. Ouvrir un terminal à la racine du dépôt.
7. Lancer la compilation en mode Release lorsque le projet le prévoit.
8. Attendre la fin de la compilation et vérifier le résultat.
9. Retrouver les exécutables dans le dossier de sortie indiqué par Cargo.
10. Configurer les chemins et les paramètres nécessaires.
11. Préparer les shaders si le build propose cette fonctionnalité.
12. Vérifier les scripts et les fichiers de configuration fournis.
13. Lancer le programme avec les paramètres correspondant au profil souhaité.

## 15. Comprendre la différence entre le build PC et les profils Series

Un point technique est particulièrement important.

La compilation avec Cargo produit un programme destiné à l'environnement Windows lorsque la cible de compilation est Windows.

Le choix d'un profil `series-x` ou `series-s` intervient ensuite au lancement, à travers les paramètres acceptés par le programme.

Dans l'exemple :

```cmd
--console series-x
```

ou :

```cmd
--console series-s
```

Ces options indiquent le modèle de console que la couche logicielle doit prendre en compte.

Elles ne transforment pas l'exécutable Windows en application Xbox et ne garantissent pas la compatibilité d'un titre.

La compatibilité réelle dépend des fonctionnalités prises en charge par la version du projet, de ses composants, des imports, des shaders et des exigences du programme concerné.

**Conclusion :** la compilation génère le programme PC à partir des sources. La configuration définit les chemins et les paramètres. Les scripts automatisent le lancement. Les commandes et les emplacements doivent toujours être vérifiés et adaptés à la distribution et au build réellement utilisés.