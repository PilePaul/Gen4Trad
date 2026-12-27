<div align="center">

<img src="docs/logo.svg" alt="Gen4Trad" width="88">

# Gen4Trad

**Traduis, répare et teste une romhack Pokémon DS, directement dans ton navigateur.**

Un seul fichier, aucune installation, aucune ROM envoyée nulle part.

[![Licence MIT](https://img.shields.io/badge/licence-MIT-c4502a?style=flat-square)](LICENSE)
![Hors ligne](https://img.shields.io/badge/fonctionne-hors%20ligne-2b2420?style=flat-square)
![Génération](https://img.shields.io/badge/Pok%C3%A9mon-g%C3%A9n%C3%A9ration%204-c4502a?style=flat-square)
![Langue](https://img.shields.io/badge/interface-fran%C3%A7ais-2b2420?style=flat-square)

<a href="https://pilepaul.github.io/Gen4Trad/"><img src="docs/ouvrir.svg" alt="Ouvrir l'outil Gen4Trad" width="320"></a>

<sub>(pilepaul.github.io/Gen4Trad : s'ouvre dans ton navigateur, rien à installer)</sub>

[Démarrer](#démarrer-en-trois-étapes) · [Fonctions](#ce-que-fait-gen4trad) · [Limites](#limites-connues)

<br>

<img src="docs/accueil.png" alt="Page d'accueil de Gen4Trad" width="860">

</div>

<br>

## Pourquoi Gen4Trad

Traduire une romhack, c'est jongler entre un éditeur de textes, un éditeur d'images, un désassembleur de scripts et un émulateur, sans filet : un dialogue vide, une ligne qui déborde de la boîte ou un script qui appelle le mauvais message, et le jeu plante ou coupe la phrase. Gen4Trad regroupe tout ça dans une seule page, pensée pour les traducteurs, qui **repère ces problèmes avant que tu les rencontres en jeu**.

| | |
|---|---|
| **Jeux** | Diamant, Perle, Platine, HeartGold, SoulSilver, et leurs romhacks (testé sur Platine et Sacred Gold) |
| **Entrée** | Ta propre ROM `.nds`, obtenue légalement |
| **Sortie** | Un patch **BPS** (léger, sans contenu Nintendo) ou une ROM modifiée |
| **Installation** | Aucune. Ouvre `index.html` ou la page GitHub Pages |

## Ce que fait Gen4Trad

### Textes
Édition ligne à ligne de toutes les banques de texte, avec aperçu des boîtes de dialogue, jauges de largeur et alertes en direct : majuscules accentuées (non affichées par la console), espace avant `?` `!`, ligne trop large, page mal coupée, codes de variables perdus, terme du glossaire non respecté. Recherche dans toutes les banques, états de progression, aide pour passer à la prochaine ligne à traduire.

<p align="center"><img src="docs/textes.png" alt="Onglet Textes" width="820"></p>

**Comparer.** Le bouton « Comparer » affiche côte à côte la romhack, le français officiel et l'anglais, selon les ROM fournies (deux ou trois). Quand une banque officielle n'a pas le même nombre de lignes, les lignes sont associées par alignement, avec un indicateur de fiabilité.

**Remplacer par le français officiel.** Pour des lignes cochées (clic, Maj-clic pour une plage), les lignes affichées ou toute la banque : aperçu avant/après, mise en conformité optionnelle (majuscules sans accent, ponctuation, pages, largeur), lignes aux codes différents ignorées par défaut, et sauvegarde automatique dans Versions avant d'appliquer.

**Actions sur plusieurs lignes ou plusieurs banques.** Le bouton « Actions sur plusieurs lignes » agit sur les lignes cochées, les lignes affichées ou toute la banque ; « Actions sur plusieurs banques » (dans la liste de gauche) agit sur les banques affichées, toutes les banques ou une liste (ex. 12, 40-45). Actions : rechercher et remplacer un mot, remplacer par le français officiel, copier le texte de la romhack dans la traduction, corriger la mise en forme, vider les traductions. Chaque action montre un aperçu avant d'être appliquée et crée une version de sauvegarde.

**Comparer les ROM.** Le bouton « Comparer les ROM » met côte à côte la romhack, le français officiel et l'anglais (ou l'original) : pour des lignes cochées, affichées ou toute une banque (mots différents surlignés, filtre « seulement les lignes qui diffèrent », copie du tableau pour un tableur), et pour toutes les banques à la fois (nombre de lignes différentes par banque, banques désalignées, tri par différences).

### Traduction IA
Traduction par lots avec le modèle de ton choix : **Anthropic, OpenAI, Gemini, Mistral, OpenRouter, Groq**, un modèle local ou tout service compatible. Les codes du jeu sont protégés, un glossaire et des exemples officiels sont ajoutés au prompt, et chaque ligne traduite est marquée « IA à relire ». Ta clé API reste dans ton navigateur.

<p align="center"><img src="docs/traduction-ia.png" alt="Onglet Traduction IA" width="820"></p>

### Vérification
Deux boutons, deux questions.

- **Vérifier les textes** : typographie, pages mal coupées, largeur réelle des lignes (police lue dans la ROM), phrases traduites de plusieurs façons, et textes restés en anglais, dialogues comme menus. Corrections automatiques sûres, et reprise des textes officiels (mis en conformité) quand tu fournis les ROM officielles.
- **Lancer les tests d'intégrité** : neuf tests au choix (tous cochés par défaut) qui disent si la romhack tient debout, ou pourquoi elle ne tient pas : en-tête et fichiers de la ROM, banques de texte, codes, scripts du jeu (désassemblés, messages appelés vérifiés), table des zones, images, génération de la ROM puis relecture, et patch BPS rejoué sur ta romhack. Un verdict clair, test par test, avec les lignes en cause.

**Noms de dresseurs.** Le jeu ne lit correctement un nom de dresseur de plus de 7 caractères que s'il est stocké au format compressé de l'original. Gen4Trad signale les noms concernés dans le test « Banques de texte » et les recompresse automatiquement à l'export (si la ROM d'origine est chargée en case 2).

Aucun test ne lance le jeu : l'onglet Test sert à vérifier les scènes en situation.

<p align="center"><img src="docs/verification.png" alt="Onglet Vérification" width="820"></p>

### Images
Liste des images susceptibles de contenir du texte, remplacement une par une ou en bloc par la version officielle française.

<p align="center"><img src="docs/images.png" alt="Onglet Images" width="820"></p>

### Relecture et projet
Relecture assistée (ligne par ligne, avec correction automatique), versions comparables avec restauration d'une ligne ou de tout, sauvegarde complète du projet (traductions, glossaire, réglages).

<table align="center"><tr>
<td align="center"><img src="docs/relecture.png" alt="Relecture assistée" width="560"><br><sub>Relecture assistée</sub></td>
<td align="center"><img src="docs/projet.png" alt="Menu Projet" width="250"><br><sub>Menu Projet</sub></td>
</tr></table>

### Test en jeu
Émulateur intégré (EmulatorJS) pour lancer ta ROM, retrouver à l'écran la ligne en cause, ou **lancer n'importe quelle ligne** à partir d'un seul état de sauvegarde (Platine, HeartGold, SoulSilver et leurs romhacks).

<p align="center"><img src="docs/test.png" alt="Onglet Test" width="820"></p>

### Thèmes
Six palettes, chacune en clair et en sombre. Par défaut, Gen4Trad choisit celle du jeu chargé : Diamant, Perle, Platine, HeartGold ou SoulSilver ; la palette « Chaleureux » sert quand aucun jeu n'est reconnu. Le bouton palette, en haut à droite, permet de forcer la palette et le mode (automatique, clair ou sombre).

<p align="center"><img src="docs/themes.png" alt="Les six palettes de Gen4Trad, en clair et en sombre" width="820"></p>

## Démarrer en trois étapes

1. **Dépose ta ROM** `.nds` (la romhack à traduire) sur la page d'accueil. Les deux autres cases sont facultatives : l'original officiel dans la langue source, et l'original officiel dans la langue cible.
2. **Traduis, vérifie, répare** dans les onglets Textes, Traduction IA et Vérification.
3. **Exporte** un patch `.bps` (recommandé pour partager) ou une ROM modifiée.

> Les patchs sont toujours construits à partir de ta ROM d'origine : tu peux en régénérer un à tout moment sans cumuler les versions.

## Accessibilité
Navigation complète au clavier (lien « Aller au contenu », fenêtres qui retiennent le focus, Échap pour fermer), annonces vocales des notifications et des verdicts, contrastes d'au moins 4,5:1 dans les six thèmes clairs et sombres, zones tactiles agrandies sur téléphone, respect de « réduire les animations ».

## Confidentialité et légalité

- **Aucune ROM n'est incluse, téléchargée ni envoyée.** Tout se passe localement dans ton navigateur. Utilise des ROM que tu possèdes légalement.
- Le fichier ne contient que des **empreintes (hash)** de banques de texte, qui servent à reconnaître les versions officielles de Platine et HeartGold (USA et France), jamais du contenu de ROM.
- Ta clé API n'est envoyée qu'au fournisseur d'IA que tu choisis. Certains fournisseurs peuvent refuser les appels directs depuis une page web.
- L'émulateur est chargé depuis le CDN d'EmulatorJS : il faut une connexion pour cette partie seulement.

## Limites connues

Gen4Trad est un outil jeune. Honnêtement :

- Les corrections n'ont pas toutes été **validées en jeu**. Vérifie les patchs sur une copie et signale ce que tu trouves.
- Le **lancement d'une ligne dans l'émulateur** et les états de sauvegarde n'ont pas été validés sur un vrai émulateur. Le mode « un état pour toutes les lignes » (la Wii de la chambre du joueur sert de script porteur) existe pour Platine et pour HeartGold/SoulSilver ; sur HeartGold il repose sur la décompilation `pokeheartgold` et n'a été vérifié que sur les fichiers de ROM, pas en jeu.
- La reconnaissance « officielle ou romhack » ne couvre que Platine et HeartGold, versions USA et France.
- Les commandes de script ajoutées par une romhack ne sont pas toutes connues : leurs scripts sont alors contrôlés de façon plus prudente.

## Publier ta propre copie

Le projet est un seul fichier HTML : copie `index.html` à la racine d'un dépôt, puis **Settings → Pages → Deploy from a branch** (`main`, dossier racine). Remplace `PilePaul` dans les liens de ce README par ton pseudo.

## Remerciements

Les définitions de commandes de script ont été vérifiées à l'aide des décompilations de la communauté [pret](https://github.com/pret) ([pokeplatinum](https://github.com/pret/pokeplatinum) et [pokeheartgold](https://github.com/pret/pokeheartgold)), utilisées comme documentation. Merci aux auteurs des romhacks et aux traducteurs dont le travail a servi de cas d'essai.

## Licence

[MIT](LICENSE). Les polices Inter et JetBrains Mono embarquées sont sous licence [SIL OFL 1.1](https://openfontlicense.org). Pokémon et les jeux cités sont des marques de leurs propriétaires ; ce projet n'est affilié ni à Nintendo, ni à Game Freak, ni à The Pokémon Company.
