# Shigatsu Youka (死月妖花～四月八日～), patch français

Une traduction française non officielle (非公式・二次創作) du visual novel gratuit de New++ (freem, jeu 19917, v2.0.0.4). Elle n'a aucun lien avec New++, qui ne l'a ni approuvée ni soutenue : merci de ne pas les déranger avec ça.

C'est la version 0.1. Elle traduit l'histoire, les menus, les images de l'interface, les documents de référence, l'encyclopédie, les fiches de personnages, les discussions avec Mika, les commentaires en direct, les cartes de texte animées et les crédits. Pas besoin du patch anglais : le jeu japonais et ce patch suffisent.

> Ne cherche pas le jeu en ligne avant d'y jouer. Les pages de boutique, les critiques et les wikis révèlent sa durée et sa structure dès le premier paragraphe.

## Installer le patch

Il y a trois étapes.

1. Télécharge le jeu japonais gratuit (v2.0.0.4) chez l'auteur : https://www.freem.ne.jp/win/game/19917 . Décompresse-le où tu veux.
2. Ouvre la page [Releases](../../releases/latest) de ce dépôt, télécharge `patch-fr-shigatsu-youka-v0.1.zip` et décompresse-le dans le dossier du jeu, à côté de `死月妖花～四月八日～.exe`. Garde les dossiers tels quels, et écrase les fichiers si Windows te le demande.
3. Lance le jeu avec `Play with Locale Emulator.cmd` (ou `Play (fullscreen).cmd`). Ne double-clique pas directement sur l'exe : sans les lanceurs, les lettres accentuées s'affichent en caractères japonais (j'explique pourquoi plus bas).

Le patch ne modifie aucun fichier du jeu. Le moteur charge simplement les fichiers du patch à la place de ceux de l'archive.

Une fois installé, le dossier du jeu ressemble à ça :

```
Dossier du jeu/
├── 死月妖花～四月八日～.exe        (le jeu japonais, inchangé)
├── Play with Locale Emulator.cmd   ┐
├── Play (fullscreen).cmd           ├ pour lancer le jeu
├── LoadFont.ps1                    │
├── ShigatsuFR.ttf                  ┘ la police qui dessine les accents
├── LISEZ-MOI*.txt                  (les notes du patch)
├── 0000xxxx.lsb …                  (les scripts de l'histoire)
├── グラフィック/                    (images et animations)
├── データベース/                    (tables : menus, références, encyclopédie, crédits)
├── ノベルシステム/                  (scripts du système)
└── MOVIE/                          (vidéos du titre)
```

## Si quelque chose cloche

**Des carrés à la place des lettres, ou le jeu ne démarre pas.** Le jeu est fait pour un Windows réglé en japonais. Passe les paramètres régionaux du système sur le japonais (Paramètres > Heure et langue > Langue et région > Paramètres de langue d'administration > Modifier les paramètres régionaux du système) et ajoute le pack de langue japonais, qui apporte la police de l'histoire. Tu peux aussi utiliser [Locale Emulator](https://github.com/xupefei/Locale-Emulator) : mets son dossier `LocaleEmulator` à côté de l'exe et `Play with Locale Emulator.cmd` s'en sert tout seul. Sans ce dossier, le lanceur démarre le jeu directement.

**Des katakana à la place des accents.** Le jeu a été lancé sans la police. Ferme-le et relance-le avec un `.cmd`. Une sauvegarde faite avec une autre version (la version anglaise, par exemple) peut aussi en afficher, tant que tu n'as pas rejoué la scène et réécrit la sauvegarde.

**Du japonais ou de l'anglais quelque part.** Fais une capture d'écran (Win+Maj+S) et ouvre une [Issue](../../issues) en disant de quelle scène ou de quel écran il s'agit.

**Une fiche de la section Personnages qui devient illisible en cours de lecture.** Le jeu japonais d'origine le fait aussi, pour six fiches. Ici, leur texte français est écrit en entier dans les tables du jeu, mais ça n'a pas été vérifié fiche par fiche en jeu.

## À savoir avant de jouer

- **Plein écran.** N'utilise pas le bouton de changement d'écran du jeu (le deuxième de la barre d'outils) : il rétrécit toutes les autres fenêtres. Joue en fenêtre, ou passe par [Magpie](https://github.com/Blinue/Magpie) (gratuit, Windows 10 1903 ou plus récent). Décompresse-le dans un dossier `Magpie` à côté de l'exe, lance `Play (fullscreen).cmd`, puis appuie sur Alt+Maj+A avec la fenêtre du jeu au premier plan.
- **Un screamer minuté, facultatif, existe dans l'encyclopédie.** `LISEZ-MOI-A-PROPOS-DES-SCREAMERS.txt` (dans le zip) explique comment il se déclenche et ce que fait l'interrupteur du jeu. Cet interrupteur ne garantit pas que le reste du jeu soit sans images soudaines ni sons forts.
- **Sauvegardes.** Le zip ne contient aucun `save.dat` : un nouveau joueur commence du début, et tes sauvegardes existantes ne sont pas touchées.
- **Premier lancement.** Le jeu fait un autotest de sauvegarde. Il peut se fermer une fois et te demander de le relancer, c'est son comportement d'origine.
- **Mise à jour.** Décompresse la nouvelle version par-dessus l'ancienne. Si `ShigatsuFR.ttf` a changé, ferme le jeu avant de relancer : Windows ne remplace pas une police déjà chargée.
- **Désinstallation.** Supprime les fichiers copiés (`.lsb`, `データベース`, `グラフィック`, `ノベルシステム`, `MOVIE`, `ShigatsuFR.ttf`, `LoadFont.ps1`, les `.cmd` et les `LISEZ-MOI*.txt`).

## Pourquoi un lanceur

Les scripts du jeu n'acceptent que du texte japonais (CP932), donc aucune lettre accentuée. Le patch écrit chaque accent sous la forme d'un caractère japonais demi-chasse : le « é » devient `ｱ`, le « è » `ｲ`, le « ê » `ｳ`, le « à » `ｴ`, le « ç » `ｶ`, et ainsi de suite. La police `ShigatsuFR.ttf` dessine ces caractères comme les lettres accentuées.

Il faut qu'elle soit chargée au moment où le jeu démarre, et c'est ce que fait `LoadFont.ps1`, appelé par les deux lanceurs. Il n'installe rien dans Windows : la police n'existe que pour la session en cours et disparaît au redémarrage ou à la déconnexion.

## Ce qui reste en japonais ou en anglais

C'est voulu dans tous les cas suivants.

- Des illustrations d'origine : les logos du titre, une signature manuscrite, les aperçus recadrés de la section Références, les textes sur fond rouge clignotant et les étiquettes de noms.
- Des vignettes dont le texte est minuscule ou illisible, et quelques montages dont le texte est noyé dans un décor chargé.
- Quelques passages du récit, des fiches, des discussions et des commentaires, laissés en anglais.
- Cinq fichiers du patch anglais, que je n'ai pas repris : le script `00001A65` et quatre images de la section Références. Ces passages s'affichent en japonais.
- Les deux mots de la barre de la fenêtre (`終了` et `画面切替`). Ils sont dans l'exe, donc ils restent en japonais avec un exe d'origine.

Ça ne veut pas dire que toutes les autres images d'origine sont sans texte.

## Ce qui n'est pas parfait

Cette version n'a pas été jouée en entier : seule une partie a été vue en jeu. Le français peut sonner un peu étranger par endroits, parce que l'ordre des idées et le ton du japonais passent avant un français parfaitement naturel. Si une phrase te paraît fausse, ouvre une Issue avec une capture d'écran.

Les conventions : prénom en premier, suffixes honorifiques conservés (-san, -kun, -chan...), tutoiement entre les filles, et notes de traduction en fin de ligne sous la forme `[NT : ...]`.

## Comment ce patch a été fait

Le français part du patch anglais non officiel (voir les crédits) et a été fait avec l'aide de Claude (Anthropic), dans une session de code. Les scripts, les tables, les images et les animations ont été reconstruits avec [pylivemaker](https://github.com/pmrowla/pylivemaker). Il y a eu des contrôles automatiques (étiquettes, textes qui débordent, caractères non pris en charge), mais ça ne remplace pas une vraie partie complète.

## Crédits et licence

- **Le jeu** appartient à New++ (X : @4gatsu_8ka). Il n'est pas distribué ici et ne doit pas l'être.
- **Le patch anglais** : [Nostramadeus/shigatsu-youka-english-translation](https://github.com/Nostramadeus/shigatsu-youka-english-translation). Ce patch français s'appuie dessus, et le zip reprend environ quatre-vingts de ses fichiers tels quels (images et petits scripts).
- **Les règles de l'auteur.** D'après le README du patch anglais, New++ accepte les traductions de fans tant qu'elles sont clairement présentées comme non officielles, et interdit de publier des données extraites directement du jeu (programme, images, sons, textes). Ce patch se présente comme non officiel dans toutes ses notes. Comme le patch anglais, il contient des scripts et des images dérivés de ceux du jeu : sans ça, les menus et les documents resteraient en japonais. Le jeu, son exe, ses sons et ses images non modifiées ne sont pas inclus.
- C'est une œuvre de fan, faite sans la moindre participation de New++. Les erreurs sont les nôtres, pas les leurs.
