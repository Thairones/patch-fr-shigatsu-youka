# Patch français non officiel — 死月妖花～四月八日～ (Shigatsu Youka ~April 8th~)

Traduction française **non officielle** du visual novel gratuit de New++ (v2.0.0.4). Sans lien avec New++, ni approuvée ni soutenue par New++ : merci de ne pas les contacter au sujet de ce patch.

Elle couvre l'histoire, les menus, les images, les documents de référence, l'encyclopédie, les fiches de personnages, les discussions avec Mika, les commentaires en direct, les cartes de texte animées et les crédits. Quelques rares passages restent volontairement en anglais ou en japonais (voir plus bas).

> Ne lisez pas la fiche du jeu en ligne avant de jouer : les pages de présentation en disent beaucoup dès le premier paragraphe.

## Installation

Il suffit du jeu japonais et de ce patch. Le patch anglais n'est pas nécessaire.

1. Récupérez le jeu japonais **v2.0.0.4** auprès de l'auteur (freem, jeu 19917) et décompressez-le. Le jeu lui-même n'est pas fourni ici.
2. Téléchargez `patch-fr-shigatsu-youka-v0.1.zip` dans la page **Releases** de ce dépôt.
3. Décompressez-le **dans le dossier du jeu**, à côté de `死月妖花～四月八日～.exe`, en gardant les dossiers, et écrasez les fichiers si Windows le demande.
4. Lancez le jeu avec **`Play with Locale Emulator.cmd`** ou **`Play (fullscreen).cmd`**, jamais en double-cliquant directement sur l'exe.

Le patch ne modifie pas l'exe : le moteur charge les fichiers du dossier à la place de ceux de l'archive. Votre `save.dat` n'est pas touché (il n'est pas dans le zip). Les nouveaux joueurs commencent donc du début.

### Pourquoi passer par un lanceur

Les scripts du jeu ne peuvent contenir que du texte japonais. Les lettres accentuées y sont stockées sous forme de caractères japonais demi-chasse, que la police `ShigatsuFR.ttf` (fournie) dessine comme é, è, ê, à, ç… Les lanceurs appellent `LoadFont.ps1`, qui charge cette police pour la session Windows en cours. Rien n'est installé : elle disparaît au redémarrage ou à la déconnexion. Si des katakana apparaissent à la place des accents, le jeu a été lancé sans la police : fermez-le et relancez-le avec un lanceur.

### Paramètres régionaux

Le jeu a été conçu pour un Windows aux paramètres régionaux japonais. S'il ne démarre pas, affiche des carrés ou un texte bizarre :

- soit réglez les paramètres régionaux du système sur le japonais (Paramètres > Heure et langue > Langue et région > Paramètres de langue d'administration > Modifier les paramètres régionaux du système), et ajoutez le pack de langue japonais qui apporte la police de l'histoire (MS PMincho) ;
- soit utilisez [Locale Emulator](https://github.com/xupefei/Locale-Emulator) : placez son dossier `LocaleEmulator` à côté de l'exe, `Play with Locale Emulator.cmd` s'en sert automatiquement. Sans ce dossier, le lanceur démarre le jeu directement.

### Plein écran (facultatif)

Le bouton de changement d'écran du jeu réduit les autres fenêtres : jouez en fenêtre, ou utilisez [Magpie](https://github.com/Blinue/Magpie) (gratuit). Décompressez-le dans un dossier `Magpie` à côté de l'exe, lancez `Play (fullscreen).cmd`, puis Alt+Maj+A avec la fenêtre du jeu au premier plan.

## Mise à jour, désinstallation

- Mise à jour : décompressez la nouvelle version par-dessus l'ancienne. Fermez le jeu avant de relancer si la police `ShigatsuFR.ttf` a changé.
- Désinstallation : supprimez les fichiers copiés (`.lsb`, `データベース`, `グラフィック`, `ノベルシステム`, `MOVIE`, `ShigatsuFR.ttf`, `LoadFont.ps1`, les `.cmd` et les `LISEZ-MOI*.txt`). Vos sauvegardes ne sont pas touchées.

## À savoir

- **Premier lancement** : le jeu fait un autotest de sauvegarde ; il peut se fermer une fois et demander de le relancer. C'est le comportement du jeu d'origine.
- **Noms** : prénom en premier, suffixes honorifiques conservés. Les notes de traduction apparaissent en fin de ligne sous la forme `[NT : ...]`.
- **Restent en japonais ou en anglais, volontairement** : les logos du titre, une signature manuscrite, les étiquettes de noms, les vignettes au texte minuscule, quelques passages du récit, et cinq fichiers du patch anglais non fournis (le script `00001A65` et quatre images de la section Références), qui s'affichent en japonais.
- **Barre de la fenêtre** : les mots `終了` et `画面切替` sont dans l'exe et restent en japonais avec un exe d'origine.
- **Pas joué en entier** : seule une partie a été vue en jeu. Signalez tout texte japonais ou anglais inattendu, de préférence avec une capture d'écran (Win+Maj+S), dans les Issues.

## Crédits et licence

- Jeu : New++ (X : @4gatsu_8ka). Le jeu n'est pas redistribué ici et ne doit pas l'être.
- Ce patch est une œuvre de fan non officielle (二次創作), construite à partir du patch anglais non officiel du même jeu. Consultez le dépôt de ce dernier pour sa licence avant toute redistribution.
