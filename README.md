# Gen4Trad

Outil web, hors ligne, pour traduire, réparer et vérifier des romhacks Pokémon DS de 4e génération (Platine, HeartGold / SoulSilver, et leurs romhacks).

**Utiliser l'outil :** ouvre la page GitHub Pages de ce dépôt, ou télécharge `index.html` et ouvre-le dans ton navigateur.

## Fonctions
- Édition des textes par banque, avec alertes de mise en page (largeur, retours à la ligne, majuscules accentuées, etc.)
- Recherche dans toutes les banques
- Traduction par IA (Anthropic, OpenAI, Gemini, Mistral, OpenRouter, Groq, modèle local) avec ta propre clé API
- Vérification des textes et réparation des scripts (appels de messages)
- Reprise des textes officiels (ROM officielles fournies par toi)
- Liste des images avec texte, remplacement par les images FR officielles
- Export en patch BPS ou en ROM modifiée
- Test dans l'émulateur, par dialogue ou par ligne (états de sauvegarde)
- Reconnaissance des ROM : romhack ou version officielle, et langue

## Confidentialité et légalité
- **Aucune ROM n'est fournie ni envoyée nulle part.** Tout se passe dans ton navigateur. Utilise tes propres ROM, obtenues légalement.
- Le fichier ne contient que des empreintes (hash) de banques de texte pour reconnaître les versions officielles, pas de contenu de ROM.
- Ta clé API reste dans ton navigateur et n'est envoyée qu'au fournisseur d'IA choisi. Certains fournisseurs peuvent refuser les appels directs depuis une page web.
- L'émulateur (EmulatorJS) est chargé depuis son CDN : il faut une connexion pour cette partie. Le reste fonctionne hors ligne.

## Limites connues
- Le lancement d'une ligne dans l'émulateur et les états de sauvegarde ne sont pas validés sur un vrai émulateur.
- Les corrections n'ont pas toutes été testées en jeu : vérifie les patchs sur une copie.
- Reconnaissance officielle : Platine USA/FR et HeartGold USA/FR uniquement.

## Publier avec GitHub Pages
1. Crée un dépôt public, ajoute ces fichiers à la racine (dont `index.html` et `.nojekyll`).
2. Settings → Pages → Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. L'adresse apparaît après une minute : `https://<pseudo>.github.io/<dépôt>/`.

## Licence
MIT (voir `LICENSE`). Polices Inter et JetBrains Mono sous SIL OFL 1.1.
