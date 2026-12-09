# Shigatsu Youka (死月妖花～四月八日～) — patch français

Traduction française **non officielle** (非公式・二次創作) du visual novel gratuit de New++ (freem, jeu 19917, v2.0.0.4). Sans lien avec New++, ni approuvée ni soutenue par New++ : merci de ne pas les contacter au sujet de ce patch.

**Version 0.1.** Elle couvre l'histoire, les menus, les images de l'interface, les documents de référence, l'encyclopédie, les fiches de personnages, les discussions avec Mika, les commentaires en direct, les cartes de texte animées et les crédits. Le patch anglais n'est **pas** nécessaire : il suffit du jeu japonais et de ce patch.

> **Ne cherchez pas le jeu en ligne avant d'y jouer.** Les pages de boutique, les critiques et les wikis annoncent sa durée et sa structure dès le premier paragraphe.

## Jouer en français : 3 étapes

1. **Récupérez le jeu japonais gratuit (v2.0.0.4)** auprès de l'auteur : https://www.freem.ne.jp/win/game/19917 . Décompressez-le où vous voulez.
2. **Téléchargez le zip du patch** dans la page [Releases](../../releases/latest) de ce dépôt (`patch-fr-shigatsu-youka-v0.1.zip`). Décompressez **tout** dans le dossier du jeu, à côté de `死月妖花～四月八日～.exe`, en gardant les dossiers. Écrasez les fichiers si Windows le demande.
3. **Lancez le jeu avec `Play with Locale Emulator.cmd`** (ou `Play (fullscreen).cmd`). **Ne double-cliquez pas directement sur l'exe** : sans les lanceurs, les lettres accentuées s'affichent en caractères japonais (voir « Pourquoi un lanceur »).

C'est tout. Aucun fichier du jeu n'est modifié : le moteur charge les fichiers du patch à la place de ceux de l'archive.

Après installation, le dossier du jeu ressemble à ceci :

```
Dossier du jeu/
├── 死月妖花～四月八日～.exe        (le jeu japonais, inchangé)
├── Play with Locale Emulator.cmd   ┐
├── Play (fullscreen).cmd           ├ à utiliser pour lancer le jeu
├── LoadFont.ps1                    │
├── ShigatsuFR.ttf                  ┘ la police qui dessine les accents
├── LISEZ-MOI*.txt                  (les notes du patch)
├── 0000xxxx.lsb …                  (les scripts de l'histoire)
├── グラフィック/                    (images et animations)
├── データベース/                    (tables : menus, références, encyclopédie, crédits)
├── ノベルシステム/                  (scripts du système)
└── MOVIE/                          (vidéos du titre)
```

## Bon à savoir

- **Des carrés à la place des lettres, ou un jeu qui ne démarre pas ?** Réglez les paramètres régionaux du système sur le japonais (Paramètres > Heure et langue > Langue et région > Paramètres de langue d'administration > Modifier les paramètres régionaux du système) et ajoutez le pack de langue japonais, qui apporte la police de l'histoire. Ou utilisez [Locale Emulator](https://github.com/xupefei/Locale-Emulator) : placez son dossier `LocaleEmulator` à côté de l'exe, `Play with Locale Emulator.cmd` s'en sert automatiquement. Sans ce dossier, le lanceur démarre le jeu directement.
- **Des katakana à la place des accents ?** Le jeu a été lancé sans la police. Fermez-le et relancez-le avec un `.cmd`. Une sauvegarde faite avec une autre version (anglaise, par exemple) peut aussi afficher des katakana tant que la scène n'a pas été relancée et la sauvegarde réécrite.
- **Un screamer minuté facultatif existe dans l'encyclopédie.** `LISEZ-MOI-A-PROPOS-DES-SCREAMERS.txt` (dans le zip) explique son déclenchement et l'interrupteur du jeu. Cet interrupteur ne garantit pas que le reste du jeu soit exempt d'images soudaines ou de sons forts.
- **N'utilisez pas le bouton de changement d'écran du jeu** (le deuxième bouton de la barre d'outils) : il rétrécit toutes les autres fenêtres. Jouez en fenêtre, ou servez-vous de [Magpie](https://github.com/Blinue/Magpie) (gratuit, Windows 10 1903 ou plus) : décompressez-le dans un dossier `Magpie` à côté de l'exe, lancez `Play (fullscreen).cmd`, puis Alt+Maj+A avec la fenêtre du jeu au premier plan.
- **Sauvegardes** : le zip ne contient aucun `save.dat`. Un nouveau joueur commence donc du début, et vos sauvegardes existantes ne sont pas touchées.
- **Premier lancement** : le jeu fait un autotest de sauvegarde. Il peut se fermer une fois et demander de le relancer. C'est le comportement du jeu d'origine.
- **Mise à jour** : décompressez la nouvelle version par-dessus l'ancienne. Fermez le jeu avant de relancer si `ShigatsuFR.ttf` a changé : Windows ne remplace pas une police déjà chargée.
- **Désinstallation** : supprimez les fichiers copiés (`.lsb`, `データベース`, `グラフィック`, `ノベルシステム`, `MOVIE`, `ShigatsuFR.ttf`, `LoadFont.ps1`, les `.cmd` et les `LISEZ-MOI*.txt`).
- **Du japonais ou de l'anglais quelque part ?** Faites une capture d'écran (Win+Maj+S) et ouvrez une [Issue](../../issues) avec le nom de la scène ou de l'écran.
- **Une fiche de la section Personnages devient illisible en cours de lecture ?** Le jeu japonais d'origine le fait aussi pour six fiches. Dans ce patch, leur texte français est écrit en entier dans les tables du jeu, mais je ne l'ai pas vérifié fiche par fiche en jeu.

## Pourquoi un lanceur

Les scripts du jeu ne peuvent contenir que du texte japonais (CP932) : aucune lettre accentuée n'y est possible. Le patch y écrit donc chaque lettre accentuée sous la forme d'un caractère japonais demi-chasse (le « é » devient `ｱ`, le « è » `ｲ`, le « ê » `ｳ`, le « à » `ｴ`, le « ç » `ｶ`, et ainsi de suite). La police `ShigatsuFR.ttf` dessine ces caractères comme les lettres accentuées.

Il faut que la police soit chargée quand le jeu démarre. C'est le rôle de `LoadFont.ps1`, appelé par les deux lanceurs. Il ne l'installe pas dans Windows : la police n'existe que pour la session en cours et disparaît au redémarrage ou à la déconnexion.

## Ce qui reste en japonais ou en anglais (volontairement)

- Des illustrations d'origine : les logos du titre, une signature manuscrite, les aperçus recadrés de la section Références, les textes sur fond rouge clignotant, et les étiquettes de noms.
- Des vignettes dont le texte est minuscule ou illisible, et quelques montages dont le texte est incrusté dans un décor chargé.
- Quelques passages du récit, des fiches, des discussions et des commentaires laissés en anglais.
- Cinq fichiers du patch anglais ne sont pas fournis (le script `00001A65` et quatre images de la section Références) : ces passages s'affichent en japonais.
- Les deux mots de la barre de la fenêtre (`終了` et `画面切替`) sont dans l'exe. Avec un exe d'origine, ils restent en japonais.

Ces exceptions ne signifient pas que toutes les images d'origine sont sans texte.

## Un manque honnête

Ce patch n'a pas été joué en entier : seule une partie a été vue en jeu. Le français peut sonner un peu étranger par endroits : l'ordre des idées et le ton du japonais passent avant un français parfaitement naturel. Si quelque chose paraît faux, ouvrez une Issue avec une capture d'écran.

Conventions : prénom en premier, suffixes honorifiques conservés (-san, -kun, -chan...), tutoiement entre les filles, notes de traduction en fin de ligne sous la forme `[NT : ...]`.

## Comment ce patch a été fait

Le français a été produit à partir du patch anglais non officiel (voir les crédits), avec l'aide de Claude (Anthropic) dans une session de code. Les scripts, les tables, les images et les animations ont été reconstruits en français avec les outils de [pylivemaker](https://github.com/pmrowla/pylivemaker). Des contrôles automatiques ont été faits (étiquettes, débordements de texte, caractères non pris en charge). Ils ne remplacent pas une partie complète.

## Crédits et licence

- **Jeu** : New++ (X : @4gatsu_8ka). Le jeu lui-même n'est pas distribué ici et ne doit pas l'être.
- **Patch anglais** : [Nostramadeus/shigatsu-youka-english-translation](https://github.com/Nostramadeus/shigatsu-youka-english-translation). Ce patch français est construit à partir de lui, et le zip reprend aussi environ quatre-vingts de ses fichiers tels quels (images et petits scripts).
- **Règles de l'auteur** : d'après le README du patch anglais, New++ autorise les traductions de fans à condition qu'elles soient clairement marquées comme non officielles, et interdit de publier des données extraites directement du jeu (programme, images, sons, textes). Ce patch est marqué non officiel dans chaque fichier de notes. Comme le patch anglais, il contient des scripts et des images dérivés de ceux du jeu, parce qu'une traduction qui laisserait les menus et les documents en japonais n'en serait pas une. Le jeu, son exe, ses sons et ses images non modifiées ne sont pas inclus.
- Ce patch est une œuvre de fan réalisée sans la moindre participation de New++ ; toute erreur est de notre fait, pas du leur.
