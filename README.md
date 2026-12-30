# Multiverse

Lanceur de jeux personnel pour Windows, écrit en C++20 avec Dear ImGui et DirectX 11. Il réunit les jeux Steam, Epic, Riot, Rockstar et Ankama, les applis Android de MuMu Player, les jeux d'émulateurs, les jeux posés sur les disques et ceux ajoutés à la main, avec tes applis de musique et de vidéo, règle leurs graphismes avant le lancement, suit leurs mises à jour et affiche un statut Discord. Avec un compte Multiverse (facultatif), tu ajoutes tes amis et tu vois à quoi ils jouent.

Version 1.4. Développé et essayé sur Windows 11 (Windows 10 non essayé). L'interface est en français. Le programme s'appelait « Ultimate Launcher ».

## Sommaire

- [Principes](#principes)
- [Installation](#installation)
- [Interface](#interface)
- [Jeux reconnus](#jeux-reconnus)
- [Émulateurs](#émulateurs)
- [Applis, sites et catégories](#applis-sites-et-catégories)
- [Déroulement d'une partie](#déroulement-dune-partie)
- [Presets](#presets)
- [Mises à jour](#mises-à-jour)
- [Discord](#discord)
- [Compte et amis](#compte-et-amis)
- [Île dynamique](#île-dynamique)
- [Paramètres](#paramètres)
- [Fichiers et modifications du système](#fichiers-et-modifications-du-système)
- [Confidentialité](#confidentialité)
- [Compiler](#compiler)
- [Tests](#tests)
- [Structure du code](#structure-du-code)
- [Ce qui n'est pas vérifié](#ce-qui-nest-pas-vérifié)
- [Licences](#licences)

## Principes

- Viser au moins la fréquence de l'écran (165 Hz sur la machine de développement), sans plafond quand le jeu le permet.
- Des graphismes allégés mais pas laids.
- Aucune injection de code dans les jeux. Les seuls changements côté jeu sont des fichiers de réglages (jeu fermé) et des options de lancement.
- Aucun mot de passe Steam, Epic, Riot ou autre : la connexion se fait dans les clients officiels. Seul le compte Multiverse, facultatif, a son propre mot de passe.

## Installation

1. Copie `Multiverse.exe`, à la racine du dépôt, dans un dossier où tu as le droit d'écrire.
2. Double-clique dessus depuis l'Explorateur Windows.

Le programme est un seul fichier : polices et logo sont intégrés. `assets\multiverse-logo.png` ne sert qu'au lien « voir l'image » de la partie Discord.

- Les réglages vont dans un dossier `data` à côté du programme. S'il n'est pas possible d'y écrire, ils vont dans `%LOCALAPPDATA%\Multiverse`.
- Lancé depuis une application empaquetée (qui redirige les écritures), Multiverse le détecte, prévient, et ne touche ni aux réglages des jeux ni aux clients.
- Une seule fenêtre à la fois : un second lancement ramène la première.
- Si une ancienne `UltimateLauncher.exe` est dans le même dossier, elle est fermée puis supprimée.
- À partir de la 1.4, Multiverse se met à jour lui-même (voir [Multiverse lui-même](#multiverse-lui-même)). Une version plus ancienne se remplace à la main, une dernière fois.

## Interface

La barre de gauche liste les launchers, les consoles, **musique**, **watchers** et tes propres catégories, avec sous chacun ses jeux ou ses applis. Les catégories sans jeu passent à la fin (ou sont masquées, au choix). « Nouvelle catégorie » est tout en bas de la liste. En bas : **amis**, **île**, **presets**, **paramètres**, puis l'état en cours (partie, mise à jour, recherche).

**Page d'une catégorie** : grille de jaquettes, recherche, tri (récents, nom, favoris), rafraîchissement, et « ouvrir le launcher » ou « ajouter un jeu ».

**Page d'un jeu** : image, jouer ou installer, favori, ouvrir le dossier, choix du preset, liste « avant → après » des réglages qui vont changer, images par seconde mesurées, mise à jour en attente, temps de jeu, dernière partie, taille, nom affiché, options de lancement, jaquette, masquage.

| Commande | Effet |
|---|---|
| `Échap` ou bouton « précédent » de la souris | revenir en arrière, fermer la boîte, vider la recherche |
| `F5` | rechercher les jeux partout |
| `Ctrl+F` | aller à la recherche |
| Glisser un fichier sur la fenêtre | ajouter un jeu |
| Glisser une image sur la page d'un jeu | changer sa jaquette |
| Clic sur l'icône près de l'heure | montrer ou cacher la fenêtre |
| Clic droit sur cette icône | ouvrir, jouer à un favori, île, quitter |

La fenêtre fait 1180 × 745 points au départ, 980 × 640 au minimum.

## Jeux reconnus

### Launchers et jeux PC

| Source | Ce qui est lu |
|---|---|
| Steam | toutes les bibliothèques, favoris, temps de jeu, dernière partie, options de lancement, jaquettes (y compris les images personnalisées), jeux non Steam ajoutés à Steam. Les outils et composants sont exclus. |
| Epic Games | les fiches `.item` d'installation (contenus additionnels exclus) |
| Riot | VALORANT, League of Legends et 2XKO, marqués « à installer » s'ils sont absents. Nécessite le client Riot. |
| Rockstar Games | les jeux installés par son launcher, lus dans la liste des programmes de Windows |
| Ankama | les jeux installés par Ankama Launcher (DOFUS, WAKFU, WAVEN…), lus dans `%APPDATA%\zaap` |
| MuMu Player | les applis Android de chaque lecteur, demandées à `MuMuManager.exe`. MuMu ne donne sa liste que lecteur ouvert : elle est retenue ensuite dans `data\mumu.json`. « Ouvrir mumu player » lance le lecteur, l'attend (2 minutes 30 au plus), puis met la liste à jour. Les outils d'Android (contacts, clavier, réglages…) sont cachés. Si un lecteur a été supprimé ou recréé, l'appli s'ouvre dans celui qui reste. |
| Disques | les jeux installés sans launcher, reconnus aux fichiers de leur moteur ou de leur boutique (Unity, Unreal, Godot, GOG, Ren'Py, RPG Maker, Ubisoft, EA, API Steam) |
| Roblox | trouvé par son association Windows |
| Pokopia | `pkp.exe` (Recompia), cherché dans `Documents\Pokopia`, `Documents` puis `Téléchargements` |

### Jeux de consoles

Un jeu est reconnu par son extension, et pour la plupart des formats par son en-tête. Les autres sont reconnus par leur dossier.

| Console | Formats | Condition particulière |
|---|---|---|
| Switch 2 | jeux recompilés (`.exe`) | ajout manuel, sauf Pokopia |
| Switch 1 | `.nsp` `.xci` | les mises à jour et DLC sont écartés quand l'identifiant le montre |
| Wii | `.iso` `.wbfs` `.rvz` `.wia` `.wad` `.gcz` `.ciso` | |
| GameCube | `.iso` `.gcm` `.rvz` `.wia` `.gcz` `.ciso` | |
| Wii U | `.wua` `.wux` `.wud` `.rpx` | `.rpx` dans un dossier `code` |
| DS | `.nds` `.zip` `.7z` | `.zip` contenant un `.nds` ; `.7z` dans un dossier `ds`, `nds` ou `nintendo ds` |
| 3DS | `.3ds` `.cci` `.cia` | |
| PS3 | dossier `PS3_GAME`, `.pkg`, `.iso` | |
| PS4 | dossier du jeu, `.pkg` | |
| PS5 | dossier du jeu, `.elf` | `.elf` sous un dossier `ps5` |
| Xbox 360 | `.iso`, GOD, `default.xex` | GOD : fichier sans extension avec son dossier `.data` |
| Xbox One | jeux recompilés uniquement | aucun émulateur pris en charge |

Une image du même nom posée à côté d'un jeu sert de jaquette. Les icônes DS et 3DS sont lues dans le fichier du jeu.

### Où les jeux sont cherchés

- Les **dossiers surveillés** (jusqu'à 5 niveaux). Au premier lancement : `D:\emu\jeux` ou `D:\emu` s'ils existent, et `Téléchargements`.
- Un jeu ajouté dans un dossier surveillé ou installé par Steam, Epic ou Riot apparaît seul, quelques secondes après la fin des changements.
- **Tous les disques** (fixes et clés USB) sont fouillés en même temps, chacun par son propre fil, sur 6 niveaux et hors dossiers système : au premier lancement, une fois par semaine, et avec `F5` ou « chercher ». Chaque disque a 5 minutes au plus. La fouille se met en pause pendant une partie. Hors des dossiers surveillés, seuls les fichiers de consoles de plus de 4 Mo sont retenus.
- Un même jeu copié à deux endroits n'apparaît qu'une fois.

### Ajouter un jeu à la main

`.exe`, `.lnk`, `.url`, `.bat`, `.cmd` et tous les formats ci-dessus. Tu choisis le nom, la catégorie et les options de lancement. Retirer ou masquer un jeu ne supprime jamais son fichier.

## Émulateurs

Multiverse n'en fournit aucun : il détecte ceux qui sont installés, et tu peux choisir un autre programme par console.

| Émulateur | Console | Options de lancement (`%rom%` = le jeu) |
|---|---|---|
| Eden, Citron, Sudachi, yuzu / suyu | Switch 1 | `-f -g "%rom%"` |
| Ryujinx | Switch 1 | `--fullscreen "%rom%"` |
| Azahar, Citra / Lime3DS | 3DS | `"%rom%"` |
| melonDS | DS | `-f "%rom%"` |
| DeSmuME | DS | `"%rom%"` |
| Dolphin | GameCube, Wii | `-b -e "%rom%"` |
| Cemu | Wii U | `-f -g "%rom%"` |
| RPCS3 | PS3 | `--no-gui "%rom%"` (`--installpkg` pour un `.pkg`) |
| shadPS4 | PS4 | `-g "%rom%"` |
| Xenia | Xbox 360 | `--fullscreen=true "%rom%"` |

Détection : dans les dossiers surveillés (4 niveaux), puis dans les dossiers des emplacements habituels et à la racine des disques dont le nom évoque un émulateur, et pendant la fouille des disques.

## Applis, sites et catégories

- **musique** : Spotify, SoundCloud, Deezer, YouTube Music, et Apple Music, Amazon Music ou TIDAL s'ils sont installés.
- **watchers** : YouTube, Netflix, OBS Studio, Twitch, Disney+, Prime Video, Crunchyroll, et VLC s'il est installé.

Une appli installée s'ouvre directement ; sinon son site s'ouvre dans le navigateur. Un clic suffit, même pendant une partie. « Ajouter » propose toutes les applis du menu Démarrer, un fichier ou l'adresse d'un site (`http` et `https` seulement). Les trois points au survol ouvrent la page de l'appli (nom, image, cacher).

**Nouvelle catégorie** : un nom, un symbole, et ce qu'elle contient.

- *Des jeux* : tu peux lui donner un launcher (un bouton l'ouvre) et le dossier où il installe ses jeux, qui apparaissent alors tout seuls. C'est la solution pour Ubisoft Connect, EA, Battle.net et les autres.
- *Des applis et des sites*.

Il y a 12 catégories au plus. En supprimer une ne supprime aucun fichier : ses jeux vont dans « autres jeux pc », ses applis et ses sites quittent la liste.

## Déroulement d'une partie

1. **Réglages** : le preset du jeu est appliqué (ou les réglages d'origine restaurés). Sauté si le jeu tourne déjà.
2. **Préparation du PC**, chaque point étant désactivable :
   - plan d'alimentation « Performances optimales », sinon « Performances élevées » ;
   - navigateurs, launchers et outils en priorité basse et en mode économe (Discord, Medal, Spotify et toute appli qui joue du son ne sont pas concernés) ;
   - Wallpaper Engine en pause ;
   - fermeture des applications que tu as cochées, par une demande normale de fermeture, jamais forcée.
3. **Lancement** : par Steam, Epic, le client Riot, Rockstar, Ankama, MuMu, l'émulateur ou directement. Pour Riot, Multiverse reprend la commande du raccourci officiel du jeu.
4. **Attente** du jeu : 240 secondes, 15 minutes pour Riot, Rockstar et Ankama, 30 minutes s'il se met d'abord à jour. Un client peut oublier une demande quand il vient de s'ouvrir : elle est refaite après 25 et 75 secondes, et un message dit de regarder sa fenêtre. Si le pilote de Vanguard est installé mais arrêté, un message conseille de redémarrer. Le bouton « annuler » arrête l'attente, sans fermer le jeu.
5. **Pendant la partie** : priorité « supérieure à la normale » au jeu, mesure des images par seconde, fenêtre rangée et mémoire libérée.
6. **Fin** (processus absent depuis 4 secondes) : tout ce qui concerne le PC est remis comme avant, le temps et les images par seconde sont enregistrés.

Si Multiverse s'arrête en pleine partie, `data\session.json` permet de remettre le PC en ordre au lancement suivant.

### Anti-triche

Pour les jeux Epic, Riot, Rockstar, Ankama, Roblox, une liste de jeux Steam, et les jeux Steam ou trouvés sur les disques dont le dossier contient EasyAntiCheat, BattlEye ou EAAntiCheat : **ni changement de priorité, ni mesure des images par seconde**. Leurs fichiers de réglages officiels et options de lancement peuvent en revanche être modifiés. Aucune garantie n'est donnée sur les règles de chaque jeu.

### Mesure des images par seconde

Elle lit les compteurs d'affichage que Windows tient par processus (`D3DKMTQueryStatistics`), sans injection ni droits d'administrateur. Cette structure est peu documentée et a été vérifiée par essai. La moyenne ignore les 20 premières secondes ; « au plus bas » est la moyenne des 5 % de mesures les plus lentes.

## Presets

| Preset | Effet |
|---|---|
| **perf max** | graphismes au plus léger, limites retirées |
| **fluide** (défaut) | compromis entre fluidité et aspect |
| **beau** | graphismes inchangés ; seules les limites (images par seconde, synchro verticale) sont modifiées |
| **d'origine** | tes valeurs de départ reviennent |

Un preset par défaut s'applique à tous les jeux ; chaque jeu peut avoir le sien.

### Jeux avec une recette dédiée

| Jeu | Ce qui est fait | Fichier ou option |
|---|---|---|
| Brawlhalla | débridage | `-setfps 1000` (rien si l'option existe déjà dans Steam) |
| Apex Legends | synchro verticale, lumière volumétrique, ombres, effets | `videoconfig.txt`, `+fps_max unlimited` |
| EA SPORTS FC (3 identifiants Steam) | limite, synchro, cheveux, qualité, public, pelouse, maillots, ombres de contact | `fcsetup.ini`, `overrideAutodetect.lua` |
| Fortnite | limite, synchro, flou, ombres, éclairage, reflets, effets, distance | `GameUserSettings.ini` |
| Street Fighter 6 | limite à 120 (combats à 60), synchro, flou, qualités | `config.ini` |
| Tekken 8 | synchro et réglages Unreal (combats à 60) | `GameUserSettings.ini` |
| Steep | fréquence, synchro, lissage, ombres, neige, décor | `STEEP.ini` |
| Trackmania | limite, lissage, flous, ombres, lumière, décor | `Default.json` |
| Roblox | limite à 240 (maximum accepté), niveau de qualité | `GlobalBasicSettings_13.xml` |
| Pokopia (Recompia) | synchro, limite à la fréquence de l'écran | `controls.ini` |

Sans modification, avec seulement un conseil : Madden, Dragon Ball FighterZ, Geometry Dash, les jeux Riot et les jeux de consoles (ils tournent à la vitesse de leur console).

**Recette générale Unreal Engine** : un jeu dont le dossier contient `<Projet>\Binaries\Win64` et qui a un `GameUserSettings.ini` dans `%LOCALAPPDATA%` reçoit le retrait de la limite et de la synchro, puis en « perf max » et « fluide » des niveaux de qualité réduits.

### Ce que « appliquer » respecte

- Une clé absente du fichier n'est jamais créée. Lance le jeu une fois pour qu'il écrive ses réglages.
- Les niveaux de qualité ne sont que **baissés** : si tu étais déjà plus bas, rien ne change.
- Si tu changes un niveau de qualité dans le jeu, ce choix est conservé. « Appliquer maintenant » force le preset. Les limites d'images et les options oui/non sont, elles, réimposées à chaque lancement.
- Les valeurs d'origine sont enregistrées avant toute écriture, avec une copie complète du fichier (`.origine`) dans `data\sauvegardes`.
- « Remettre d'origine » ne restaure que les valeurs changées par Multiverse.
- « Appliquer maintenant » refuse d'écrire si le jeu est ouvert.

### Page presets : état du PC

Fréquence de l'écran, plan d'alimentation, Mode Jeu, planification GPU accélérée, optimisation des jeux fenêtrés. Selon le point, un bouton corrige (fréquence maximale, jeux fenêtrés) ou ouvre la page de Windows.

## Mises à jour

Pour les jeux, Multiverse ne télécharge rien lui-même : il demande aux clients officiels de le faire.

**Quand** : aucune action automatique pendant une partie lancée par Multiverse ou déclarée par Steam. Une action automatique n'a lieu que si la fenêtre de Multiverse est au premier plan, ou si le PC n'a pas été touché depuis une minute sans plein écran.

| Client | Comportement |
|---|---|
| **Steam** | Fermé, il est démarré caché (`-silent`), au plus une fois toutes les 6 heures. Une mise à jour repoussée est lancée tout de suite ; sinon Steam a 3 minutes pour s'y mettre avant d'y être poussé, par `steam://validate` (vérification des fichiers). La fenêtre qui apparaît est rangée. Une demande par jeu toutes les 6 heures au plus. |
| **Epic** | Démarré caché au plus toutes les 6 heures. Epic met ses jeux à jour seul. Il est refermé après au moins 8 minutes sans activité, uniquement si c'est Multiverse qui l'a ouvert, et jamais pendant un téléchargement, avec sa fenêtre ouverte ou avec un jeu Epic en cours. La fermeture est un arrêt du processus. |
| **Riot** | Si un jeu Riot est installé, le client est démarré en arrière-plan (`--launch-background-mode`). Pas de suivi de progression. |

**Jeux modifiés (mods)** : avant de forcer une mise à jour Steam, les fichiers du jeu sont comparés à la liste officielle (empreintes SHA-1 des manifestes de dépôt). Les fichiers de configuration et ceux des anti-triches et installateurs sont ignorés. Si des fichiers diffèrent, ou si la comparaison est impossible, **rien n'est forcé** : la vérification les remettrait d'origine. Un bouton « mettre à jour quand même » reste disponible. Cela ne contrôle pas les mises à jour que Steam décide de lui-même.

L'état (en cours, pourcentage, repoussée, mods) s'affiche sur la jaquette, la page du jeu, en bas de la barre et dans les paramètres. « Chercher maintenant » lance une recherche à la demande.

### Multiverse lui-même

Multiverse regarde la dernière « Release » de ce dépôt 20 secondes après son ouverture, puis toutes les 6 heures. S'il y a plus récent, il télécharge la nouvelle version, la vérifie et la met en place. Elle s'ouvre au lancement suivant, ou tout de suite avec « redémarrer » dans les paramètres. Rien ne se passe pendant une partie. Les réglages, le compte et les jeux ne bougent pas.

Une version n'est installée que si :

- sa fiche `multiverse.maj` est signée (ECDSA P-256) avec la clé secrète de l'auteur, qui n'est pas dans ce dépôt. Le programme ne contient que la clé publique ;
- le programme reçu a la taille et l'empreinte SHA-256 inscrites dans la fiche ;
- son numéro est plus grand que celui en place : pas de retour en arrière ;
- elle démarre sur ce PC (`--verifie`).

Sinon, la version en place reste. Si le dossier est protégé en écriture, les paramètres le disent. « Me mettre à jour » coupe tout, y compris la connexion à GitHub.

### Publier une version

1. Change le numéro dans `src/core/version.h`, puis lance `.\build.ps1`.
2. Lance `.\publier.ps1`. Il signe `Multiverse.exe`, contrôle le résultat et range deux fichiers dans `build\publication\v<numéro>`. Il n'envoie rien.
3. Sur GitHub, crée une « Release » avec l'étiquette `v<numéro>`, dépose `Multiverse.exe` **et** `multiverse.maj` sans changer leur nom, puis « Publish release ». Ne coche pas « pre-release » : elle ne serait pas vue.

`.\publier.ps1 -CreerCle` fabrique la clé, une seule fois, dans `..\cle-signature`, hors du dépôt. Elle est chiffrée par Windows pour ta session sur ce PC : une copie du fichier ne marche pas ailleurs. Perdue (Windows réinstallé, par exemple), il faut en créer une autre, mettre sa clé publique dans `src/play/selfupdate.cpp` et redonner le programme à la main une fois.

## Discord

| Situation | Statut affiché |
|---|---|
| Multiverse ouvert, fenêtre affichée ou rangée près de l'heure | `In the hub` |
| Partie lancée depuis Multiverse | `play <jeu> via Multiverse Launcher` |

Une durée écoulée accompagne le statut. Il reste tant que Multiverse tourne, et revient seul si Discord redémarre. Discord l'efface dès que Multiverse est vraiment quitté : garde « rester ouvert quand je ferme » activé, et active « démarrer avec Windows » pour l'avoir tout le temps. Les jeux lancés hors de Multiverse ne sont pas annoncés.

### Mise en place

Il n'y a rien à faire. À chaque ouverture, Multiverse se relie tout seul au compte connecté dans l'application Discord du PC, et l'annonce par un petit message.

- Discord est fermé : Multiverse l'ouvre une fois, réduit si Discord l'accepte, puis s'y relie (40 secondes d'attente juste après l'allumage du PC, au cas où Discord démarre seul). Si tu le refermes ensuite, il reste fermé, et la liaison revient quand tu le rouvres. Se désactive avec « ouvrir discord avec moi ».
- Le numéro d'application tapé est incomplet ou refusé : celui de Multiverse est utilisé.
- Un autre programme occupe le premier canal local de Discord sans répondre : les suivants sont essayés.

L'application Discord « Multiverse » est déjà réglée. Pour utiliser la tienne :

1. Sur le [portail développeur Discord](https://discord.com/developers/applications), crée une application nommée `Multiverse`.
2. Dans « General Information », ajoute une icône (par exemple `assets\multiverse-logo.png`) : c'est l'image du statut.
3. Copie l'« Application ID » (17 à 20 chiffres).
4. Dans Multiverse : **paramètres → discord**, colle-le.

La liaison passe par le canal local du client Discord de bureau (`discord-ipc`), qui doit être ouvert. Aucun jeton ni mot de passe n'est utilisé. Discord peut en plus détecter le jeu lui-même.

## Compte et amis

Facultatif : sans compte, tout le reste marche pareil et Multiverse ne se connecte à rien.

- **Compte** : adresse mail, mot de passe (8 caractères au moins), **pseudo unique** (3 à 20 caractères : lettres sans accent, chiffres, `.` et `_`) et **nom affiché** (libre, 32 caractères au plus, pas unique). Les deux se changent dans « mon profil ». Tu restes connecté d'un lancement à l'autre.
- **Photo et bannière** : png, jpg, webp ou gif animé. Une image fixe est redressée, réduite et débarrassée de ses informations cachées (lieu, appareil). Un GIF part tel quel : 2 Mo au plus pour la photo, 5 Mo pour la bannière.
- **Amis** : ajoutés avec leur pseudo unique, ils doivent accepter. La page montre qui est en ligne, à quoi il joue et depuis combien de temps.
- **Message** : quand un ami lance un jeu, une carte apparaît 7 secondes en bas à gauche de l'écran, même fenêtre fermée. Un clic ouvre la page des amis ; pendant une partie, elle laisse passer les clics. Elle ne passe pas par-dessus un jeu en plein écran exclusif. Elle peut mettre jusqu'à une trentaine de secondes à venir.
- **Réglages** : couper le message, ou ne plus montrer son jeu.
- Seuls les jeux lancés depuis Multiverse sont annoncés.

Il n'y a pas encore de « mot de passe oublié » ni de mail de confirmation : il faudrait un service d'envoi de mails.

### Le serveur

Les comptes sont dans un projet Supabase. `serveur/multiverse.sql` crée tout ce qu'il faut ; pour ton propre serveur :

1. crée un projet sur supabase.com ;
2. *Authentication, Sign In / Providers, Email* : décoche « Confirm email » ;
3. *SQL Editor* : colle le fichier en entier, puis *Run*. La réponse doit être « multiverse est pret » ;
4. mets l'adresse du projet et sa clé **publishable** en haut de `src/social/cloud.cpp`, puis recompile. Pour un essai, la variable `MULTIVERSE_SERVEUR` (`adresse|clé`) suffit.

La clé *publishable* est faite pour être publique. La clé *secret* (ou *service_role*) et le mot de passe de la base ne doivent **jamais** être dans l'appli ni dans le dépôt. Les tables sont fermées ; l'appli ne passe que par des fonctions qui vérifient qui demande. Un projet gratuit est mis en pause après une semaine sans activité : il se rouvre depuis supabase.com.

## Île dynamique

Une petite bulle en haut de l'écran principal, sans prendre le clavier.

- L'heure ; au survol, la date ; un clic ouvre Multiverse.
- La musique en cours de toute application qui la déclare à Windows : titre et barres. Au survol : pochette, artiste, progression (clic pour avancer si l'application le permet), précédent, pause, suivant.
- Le volume général quand il change : glisser sur la barre, ou molette sur l'île.
- Le nom du jeu pendant son démarrage.

Réglages : activée ou non, musique, heure, volume, position (gauche, milieu, droite), « faire de la place » (se range sur les fenêtres agrandies) et « rester sur le jeu » (affichage seul, les clics traversent). Elle se cache en plein écran, et reste sombre avec le thème clair.

### La musique pendant un jeu

`Alt+M` ouvre la carte de la musique par-dessus le jeu, quel qu'il soit, sans lui prendre la main. Elle se referme seule après 6 secondes. Le raccourci se change dans **île** (`Alt+M`, `Alt+X`, `Ctrl+Alt+M` ou aucun).

| Touche, carte ouverte | Effet |
|---|---|
| `←` `→` | morceau précédent, suivant |
| `Espace` | pause, lecture |
| `↑` `↓` | volume |
| `Échap` | fermer |

Ces touches ne vont pas au jeu tant que la carte est ouverte. Un jeu en plein écran exclusif peut cacher la carte : les touches marchent quand même, et le mode « plein écran fenêtré » la montre.

Parmi toutes les applis que Windows connaît, celle qui joue passe d'abord, puis les applis de musique. Si Spotify ne se déclare pas à Windows, le titre est lu dans le nom de sa fenêtre.

## Paramètres

| Section | Contenu |
|---|---|
| Thème | nuit, polaroid, océan, forêt, braise, lavande, clair |
| Interface | transparence floutée, fond animé, animations réduites, masquer les consoles vides |
| Démarrage | avec Windows, caché, rester ouvert à la fermeture, page d'ouverture |
| Dossiers et émulateurs | dossiers surveillés, émulateur par console |
| Mises à jour | des jeux et de Multiverse, automatiques ou non ; liste en attente ; redémarrer sur la nouvelle version |
| Discord | statut activé ou non, ouvrir Discord au démarrage, Application ID |
| Steam | compte connecté, ouvrir Steam |
| Divers | ajouter un jeu, réafficher les jeux masqués, ouvrir le dossier des réglages |

## Fichiers et modifications du système

Dans `data` :

| Élément | Rôle |
|---|---|
| `reglages.json` | paramètres et choix par jeu (un fichier illisible est gardé en `.abime`) |
| `sauvegardes\` | valeurs d'origine des fichiers de jeux |
| `mumu.json` | dernière liste connue des applis de MuMu |
| `compte.bin` | de quoi rester connecté à ton compte, chiffré par Windows pour ta session sur ce PC (jamais le mot de passe) |
| `profils\` | photos et bannières de tes amis |
| `icones\`, `images\` | icônes extraites et jaquettes choisies |
| `session.json` | ce qu'il faut remettre si une partie est interrompue |
| `journal.txt` | journal de l'application |

Hors de ce dossier, Multiverse peut modifier :

- les fichiers de réglages des jeux listés plus haut ;
- le plan d'alimentation et les priorités de processus, le temps d'une partie ;
- la clé `Run` de Windows, si « démarrer avec Windows » est activé ;
- la fréquence de l'écran ou l'optimisation des jeux fenêtrés, seulement si tu cliques sur le bouton correspondant.

**Désinstaller** : remets les jeux d'origine, désactive « démarrer avec Windows », quitte, puis supprime le dossier.

## Confidentialité

Aucune télémétrie. Sans compte Multiverse, le programme ne contacte lui-même que GitHub, pour savoir si une version plus récente existe et la télécharger. Rien n'est envoyé, mais GitHub voit l'adresse IP, comme pour toute visite. « Me mettre à jour », dans les paramètres, coupe cette connexion.

Avec un compte, il parle aussi au serveur Supabase du projet, en HTTPS :

- **envoyé** : adresse mail et mot de passe à la connexion (Supabase n'en garde qu'une empreinte), pseudo, nom affiché, photo, bannière, demandes d'amis, et le nom du jeu en cours toutes les 15 secondes si « montrer mon jeu » est activé ;
- **vu par tes amis** : pseudo, nom, photo, bannière, en ligne ou non, jeu en cours. Jamais ton adresse mail. Quelqu'un à qui tu as envoyé une demande voit ton pseudo, ton nom et ta photo. Une photo ou une bannière s'ouvre sans compte pour qui connaît son adresse exacte ;
- **vu par le propriétaire du projet Supabase** : tout ce qui précède sauf les mots de passe. Il est responsable des données des personnes inscrites ;
- « supprimer mon compte », dans « mon profil », efface le compte, les images et les amitiés.

Il parle au client Discord sur la machine et ouvre les clients de jeux, qui utilisent le réseau avec leurs propres règles. Il lit localement le nom de profil et l'avatar Steam pour les afficher.

Le dossier `data` contient des chemins et des habitudes de jeu : **ne le publie pas**.

## Compiler

Prérequis : Windows, PowerShell et LLVM-MinGW (UCRT).

```powershell
winget install MartinStorsjo.LLVM-MinGW.UCRT
```

```powershell
.\build.ps1
```

Le résultat est `Multiverse.exe` à la racine, lié statiquement, d'environ 4,5 Mo. Celui du dépôt est déjà compilé. Dear ImGui et les polices sont dans le dépôt.

| Option | Effet |
|---|---|
| `-Tests` | compile et lance les tests |
| `-Tests -BuildOnly` | compile les tests sans les lancer |
| `-Asan` | version avec AddressSanitizer et UBSan, dans `build\asan` |
| `-Clean` | recompile tout |
| `-Cores <n>` | limite le nombre de fichiers compilés en même temps |
| `-Out <chemin>` | autre nom pour l'exécutable |

Les icônes se régénèrent avec `py tools/make_icon.py` (demande Python et Pillow) à partir de `assets/multiverse.jpg`.

### Options du programme

| Option | Effet |
|---|---|
| `--cache` | démarrer fenêtre cachée |
| `--donnees <dossier>` | utiliser un autre dossier de réglages (instance séparée) |
| `--essai` | ouvrir sans prendre le clavier, compter les images dans le journal |
| `--clients` | avec `--donnees`, autoriser le suivi des vrais clients |
| `--capture <dossier>` | dessiner les pages dans des images (`--echelle`, `--partie`, `--pages`, `--sans-carte`) |
| `--verifie` | répondre qu'il démarre (code 77), sans rien ouvrir |
| `--controle <dossier>` | dire si la mise à jour rangée dans ce dossier serait acceptée (code 0) |

La variable `MULTIVERSE_MAJ` donne une autre adresse où chercher les mises à jour, pour un essai. La signature reste exigée.

## Tests

```powershell
.\build.ps1 -Tests
```

Sur la machine de développement : **707 vérifications, 0 échec**, également sous AddressSanitizer et UBSan.

Parties disponibles, à passer en argument à `build\release\tests.exe` : `texte` `json` `vdf` `config` `presets` `roms` `reglages` `abime` `lancement` `reprise` `maj` `mods` `epic` `clients` `discord` `ancienne` `applis` `disques` `launchers` `mumu` `riot` `musique` `plaquette` `connexion` `compte` `amis` `images` `version`.

- Les tests écrivent dans un dossier temporaire et utilisent de faux jeux, de faux Epic, Riot, Rockstar, Ankama et MuMu, un faux Discord, un faux serveur de comptes et un faux GitHub sur la machine.
- `--faux-serveur <dossier> <secondes>` garde ce serveur ouvert avec de faux amis, pour essayer l'appli sans toucher au vrai.
- `--faux-github <dossier> <secondes>` sert un dossier rangé par `publier.ps1`, pour essayer une mise à jour avec `MULTIVERSE_MAJ=http://127.0.0.1:47812/latest`.
- La partie `presets` travaille sur des **copies** des fichiers de réglages des jeux présents sur le PC. Sans ces jeux, les essais concernés sont sautés et le total est plus faible.
- `--vrai-serveur` demande au vrai serveur de comptes s'il répond, sans rien créer.
- `--forcer <appid>` agit sur le **vrai** Steam ; `--vrais-mods` lit la vraie bibliothèque sans rien modifier ; `--vraie-musique <secondes>` affiche ce que Windows joue (ajoute `suivant` ou `pause` pour envoyer aussi l'ordre).

## Structure du code

Environ 14 200 lignes dans `src` et 2 400 dans `tests`.

| Dossier | Contenu |
|---|---|
| `src/main.cpp` | démarrage et boucle principale |
| `src/app` | fenêtre, barre latérale, pages, tâches de fond, surveillance des dossiers |
| `src/core` | texte, fichiers, registre, JSON, VDF, WinRT |
| `src/library` | détection des jeux, des émulateurs et des mises à jour |
| `src/play` | lancement, préparation du PC, réglages, mises à jour (jeux et Multiverse), Discord |
| `src/social` | compte, amis, photos, message en bas de l'écran |
| `src/tune` | presets, lecture et écriture des réglages, mesure des images |
| `src/island` | île, musique, volume |
| `src/ui` | rendu DirectX 11, composition, images, widgets et thèmes |
| `serveur` | script du serveur de comptes |
| `build.ps1`, `publier.ps1` | compilation, signature d'une nouvelle version |
| `res` | icône, manifeste, polices |
| `tests`, `tools` | tests, génération des icônes |
| `third_party` | Dear ImGui |

L'affichage ne redessine que lorsqu'il le faut : à la demande, et environ 30 images par seconde pour le fond animé quand la fenêtre est active.

Repères mesurés sur la machine de développement : ouverture en 0,2 à 0,3 s, environ 70 Mo de mémoire fenêtre ouverte et 8 Mo pendant une partie.

## Ce qui n'est pas vérifié

- Une mise à jour de Multiverse depuis une vraie « Release » : essayée du début à la fin avec un faux GitHub. Avec le vrai, seuls la connexion et le renvoi vers un fichier ont été vérifiés.
- Les amis avec le vrai serveur : une vraie inscription a réussi, mais les demandes d'amis, les jeux des amis et le message en bas de l'écran n'ont été essayés qu'avec un faux serveur.
- Les recettes ont été essayées sur des copies des fichiers de réglages, pas en mesurant le gain dans chaque jeu.
- Une mise à jour automatique complète avec les vrais Steam et Epic. Ont été vus en vrai : une mise à jour Steam forcée, et Epic ouvert caché puis refermé tout seul au bout de 8 minutes, sans mise à jour à faire.
- Une vraie mise à jour de Fortnite, et tout ce qui concerne un jeu Riot installé.
- Rockstar et Ankama : écrits d'après des sources publiques et essayés seulement avec de faux programmes, faute de les avoir sur la machine de développement.
- MuMu Player : une vraie appli a été lancée et suivie jusqu'à sa fermeture, avec un seul lecteur. Plusieurs lecteurs, ou un lecteur supprimé, n'ont été essayés qu'avec un faux MuMu.
- La carte de la musique par-dessus un vrai jeu en plein écran, et la lecture du titre dans la fenêtre de Spotify.
- Sur un vrai profil Discord, seul `In the hub` a été constaté ; `play …` a été essayé avec un faux Discord.
- L'ouverture automatique du vrai Discord quand il est fermé (la commande est celle que Discord inscrit pour démarrer avec Windows).
- Les commandes de lancement des émulateurs, une par une.
- « Démarrer avec Windows », la mise en retrait des applications et la pause de Wallpaper Engine.
- Windows 10 et les autres configurations matérielles.

## Licences

Licence du projet : **à choisir**. Sans licence, les autres n'ont pas le droit de réutiliser le code.

| Composant | Licence |
|---|---|
| [Dear ImGui](https://github.com/ocornut/imgui) | MIT (`third_party/imgui/LICENSE.txt`) |
| Inter | SIL OFL (`res/fonts/Inter-LICENSE.txt`) |
| Unbounded | SIL OFL (`res/fonts/Unbounded-OFL.txt`) |
| Font Awesome Free | voir `res/fonts/FontAwesome-LICENSE.txt` |

Steam, Epic Games, Riot Games, Discord, les noms de consoles et de jeux appartiennent à leurs propriétaires. Ce projet n'est affilié à aucun d'eux et ne fournit ni jeux, ni clés, ni BIOS, ni émulateurs.
