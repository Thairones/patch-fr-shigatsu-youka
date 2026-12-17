# Shigatsu Youka (死月妖花～四月八日～), patch français

Voici une traduction française non officielle (非公式・二次創作) de *Shigatsu Youka*, le visual novel gratuit de New++ (freem, jeu 19917, v2.0.0.4).

Cette version 0.4 traduit l'histoire, les menus, les images de l'interface, les documents de référence, l'encyclopédie, les fiches de personnages, les discussions avec Mika, les commentaires en direct, les cartes de texte animées et les crédits.

> Un conseil : ne cherche pas le jeu sur internet avant d'y jouer. les wikis expliquent la structure du VN dès le premier paragraphe.

## Installation

1. Télécharge le jeu japonais gratuit (v2.0.0.4) chez l'auteur : https://www.freem.ne.jp/win/game/19917 . Décompresse-le où tu veux.
2. Va sur la page [Releases](../../releases/latest) de ce dépôt, télécharge `patch-fr-shigatsu-youka-v0.4.zip`, puis décompresse-le dans le dossier du jeu, juste à côté de `死月妖花～四月八日～.exe`. Garde les sous-dossiers, et réponds oui si Windows te demande d'écraser des fichiers.
3. Lance le jeu avec `Play with Locale Emulator.cmd` (du DOSSIER, pas celui que tu as déjà sur ton pc) ou `Play (fullscreen).cmd`. Évite de double-cliquer sur l'exe : sans le lanceur, les accents s'affichent en caractères japonais (l'explication est plus bas).

4. Facultatif : le journal du jeu (molette de la souris vers le haut) place chaque lettre dans une case fixe, comme dans le jeu d'origine. Pour un espacement normal, ferme le jeu et double-clique sur `Journal - appliquer le correctif (facultatif).cmd`. Ça change un seul octet de l'exe, et `Journal - annuler le correctif.cmd` le remet comme avant. Sans cette étape, le journal reste lisible, avec les bons accents, mais espacé.
5. Facultatif aussi : la question de confirmation quand on quitte le jeu est en japonais. Ferme le jeu et double-clique sur `Quitter - traduire la boite (facultatif).cmd` (`Quitter - annuler la traduction.cmd` la remet comme avant).

Sans les étapes 4 et 5, le patch ne touche à aucun fichier du jeu : le moteur va chercher les fichiers du patch avant ceux de l'archive. À la fin, ton dossier doit ressembler à ça :

```
Dossier du jeu/
├── 死月妖花～四月八日～.exe        (le jeu japonais, inchangé)
├── Play with Locale Emulator.cmd   ┐
├── Play (fullscreen).cmd           ├ pour lancer le jeu
├── LoadFont.ps1                    │
├── ShigatsuFR.ttf                  ┘ la police qui dessine les accents
├── Magpie/, Magpie-Setup.ps1       (le plein écran, avec Play (fullscreen).cmd)
├── Journal - …correctif….cmd       (étape 4, facultative, avec corriger_journal.ps1)
├── Quitter - …traduction….cmd      (étape 5, facultative, avec corriger_quitter.ps1)
├── LISEZ-MOI*.txt                  (les notes du patch)
├── 0000xxxx.lsb …                  (les scripts de l'histoire)
├── グラフィック/                    (images et animations)
├── データベース/                    (tables : menus, références, encyclopédie, crédits)
├── ノベルシステム/                  (scripts du système)
└── MOVIE/                          (vidéos du titre)
```

## Si ça ne marche pas

**Des carrés à la place des lettres, ou le jeu refuse de démarrer ?** Il est fait pour un Windows en japonais. Mets les paramètres régionaux du système en japonais (Paramètres > Heure et langue > Langue et région > Paramètres de langue d'administration > Modifier les paramètres régionaux du système) et installe le pack de langue japonais, qui apporte la police de l'histoire. Autre option : [Locale Emulator](https://github.com/xupefei/Locale-Emulator). Mets son dossier `LocaleEmulator` à côté de l'exe et `Play with Locale Emulator.cmd` l'utilisera tout seul. S'il n'y est pas, le lanceur démarre simplement le jeu.

**Des katakana à la place des accents ?** Le jeu a démarré sans la police. Ferme-le et relance-le avec un `.cmd`. Une sauvegarde faite avec une autre version (la version anglaise, par exemple) peut aussi en montrer, tant que tu n'as pas rejoué la scène et refait une sauvegarde.

**Du japonais ou de l'anglais quelque part ?** Prends une capture d'écran (Win+Maj+S) et ouvre une [Issue](../../issues) en disant de quelle scène ou de quel écran il s'agit. (Hormis celle parlant de choses +18, mon ia ne me permets pas de le traduire, si quelqu'un connait une solution vous pouvez me contactez)

**Une fiche de la section Personnages qui devient illisible en plein milieu ?** Le jeu japonais d'origine le fait aussi, pour six fiches. Dans ce patch, leur texte français est écrit en entier dans les tables du jeu, mais elles n'ont pas été vérifiées une par une en jeu.

## Avant de jouer

**Plein écran.** Lance `Play (fullscreen).cmd` : [Magpie](https://github.com/Blinue/Magpie) (libre, GPL-3.0, Windows 10 1903 ou plus récent, x64) est fourni dans le dossier `Magpie` et agrandit la fenêtre tout seul, sans rien modifier au jeu ; la barre de menu du jeu est masquée en plein écran (Alt+F4 pour quitter). Alt+Maj+A arrête ou relance l'agrandissement ; Magpie se ferme avec le jeu. Évite le bouton de changement d'écran du jeu (le deuxième de la barre d'outils) : il rétrécit toutes tes autres fenêtres.

**Un screamer.** Il y en a un dans l'encyclopédie, minuté et facultatif. `LISEZ-MOI-A-PROPOS-DES-SCREAMERS.txt` (dans le zip) explique comment il se déclenche et ce que fait l'interrupteur du jeu. Cet interrupteur ne garantit pas que le reste du jeu soit sans images soudaines ni sons forts.

**Tes sauvegardes.** Le zip ne contient aucun `save.dat` : un nouveau joueur commence du début, et tes sauvegardes existantes ne sont pas touchées.

**Le premier lancement.** Le jeu fait un autotest de sauvegarde. Il peut se fermer une fois et te demander de le relancer. C'est comme ça dans le jeu d'origine.

**Mise à jour.** Décompresse la nouvelle version par-dessus l'ancienne. Si `ShigatsuFR.ttf` a changé, ferme le jeu avant de le relancer : Windows ne remplace pas une police déjà chargée.

**Désinstallation.** Si tu as lancé un correctif facultatif, lance d'abord son `.cmd` « annuler » (journal, boîte Quitter). Puis supprime les fichiers copiés : les `.lsb`, `データベース`, `グラフィック`, `ノベルシステム`, `MOVIE`, `Magpie`, `ShigatsuFR.ttf`, les `.ps1`, les `.cmd` et les `LISEZ-MOI*.txt`.

## Pourquoi un lanceur

Petite explication, parce que ça surprend. Les scripts du jeu n'acceptent que du texte japonais (CP932), donc aucune lettre accentuée. Le patch écrit chaque accent sous la forme d'un caractère japonais demi-chasse : le « é » devient `ｱ`, le « è » `ｲ`, le « ê » `ｳ`, le « à » `ｴ`, le « ç » `ｶ`, et ainsi de suite. La police `ShigatsuFR.ttf` dessine ces caractères comme des lettres accentuées.

Elle doit être chargée au démarrage du jeu, et c'est le travail de `LoadFont.ps1`, que les deux lanceurs appellent. Il n'installe rien dans Windows : la police n'existe que pendant ta session et disparaît au redémarrage ou à la déconnexion.

## Ce qui reste en japonais ou en anglais

Quelques morceaux ne sont pas traduits, et c'est voulu :

- des illustrations d'origine : les logos du titre, une signature manuscrite, les aperçus recadrés de la section Références, les textes sur fond rouge clignotant et les étiquettes de noms ;
- des vignettes dont le texte est minuscule ou illisible, et quelques montages dont le texte est noyé dans un décor chargé ;
- quelques passages du récit, des fiches, des discussions et des commentaires, laissés en anglais ;
- six fichiers que je n'ai pas repris : le script `00001A65`, quatre images de la section Références et une carte de fin. Ces endroits s'affichent en japonais ;
- les deux mots de la barre de la fenêtre (`終了` et `画面切替`) : ils sont dans l'exe, donc ils restent en japonais avec un exe d'origine.

Ça ne veut pas dire que toutes les autres images d'origine sont sans texte.

## Ce qui n'est pas parfait

Cette version n'a pas été jouée en entier : seule une partie a été vue en jeu. Le français peut sonner un peu étranger par endroits, parce que l'ordre des idées et le ton du japonais passent avant un français parfaitement naturel. Si une phrase te paraît fausse, ouvre une Issue avec une capture d'écran.

Les choix de traduction : prénom en premier, suffixes honorifiques gardés (-san, -kun, -chan...), tutoiement entre les filles, et notes de traduction en fin de ligne sous la forme `[NT : ...]`.

## Comment ce patch a été fait

Le français part du patch anglais non officiel (voir les crédits) et a été fait avec l'aide de Claude (Anthropic), dans une session de code. Les scripts, les tables, les images et les animations ont été reconstruits avec [pylivemaker](https://github.com/pmrowla/pylivemaker). Des contrôles automatiques ont vérifié les étiquettes, les textes qui débordent et les caractères non pris en charge, mais ça ne remplace pas une vraie partie complète.

## Crédits et licence

Le jeu appartient à New++ (X : @4gatsu_8ka). Il n'est pas distribué ici et ne doit pas l'être.

Ce patch s'appuie sur le [patch anglais](https://github.com/Nostramadeus/shigatsu-youka-english-translation), et le zip reprend environ quatre-vingts de ses fichiers tels quels (images et petits scripts).

D'après le README du patch anglais, New++ accepte les traductions de fans tant qu'elles sont clairement présentées comme non officielles, et interdit de publier des données extraites directement du jeu (programme, images, sons, textes). Toutes les notes de ce patch disent qu'il n'est pas officiel. Comme le patch anglais, il contient des scripts et des images dérivés de ceux du jeu, sinon les menus et les documents resteraient en japonais. Le jeu, son exe, ses sons et ses images non modifiées ne sont pas inclus.

C'est une œuvre de fan, faite sans la moindre participation de New++.
