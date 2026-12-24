# Nimba Cicada 🦗

Sous-titres bilingues en direct, traduction, interprète et notes de réunion — dans le navigateur, sans installation.

Interface en français, russe et chinois (sélecteur FR / RU / 中文 en en-tête de la page).

Application en un seul fichier HTML (`index.html`), inspirée de l'esprit de [wquguru/cicada](https://github.com/wquguru/cicada) (projet indépendant, sans affiliation).

## Utilisation en ligne

https://issatenor2023-ui.github.io/nimba-cicada/

Ouvrez la page dans **Google Chrome** (ou Microsoft Edge) sur ordinateur, autorisez le microphone, choisissez la langue parlée et la langue de traduction, puis cliquez sur **Démarrer l'écoute**.

## Fonctions

- **Interface en trois langues** : français, русский, 中文 — tout le texte de la page et les exports suivent la langue choisie.

- **Sous-titres en direct** : chaque phrase reconnue s'affiche dans sa langue d'origine puis traduite.
- **Traduction** : vers le français, l'anglais, l'espagnol, le russe, l'arabe, le chinois, l'allemand… (service en ligne, secours MyMemory).
- **Notes en direct** : phrases à retenir, décisions, actions, sujets, termes importants — analyse prévue pour le français, l'anglais, l'espagnol, le russe et le chinois ; un clic sur une note revient à la phrase d'origine.
- **Exemple** : réunion de démonstration en français, anglais, espagnol, russe et chinois (bouton « Exemple »).
- **Notes IA (option)** : un compte rendu rédigé par un modèle compatible OpenAI (OpenAI, OpenRouter, Groq, Mistral, DeepSeek, Ollama local). La clé reste dans le navigateur.
- **Interprète** : maintenez le bouton, parlez en français, la traduction est lue à voix haute sur les haut-parleurs de l'appareil.
- **Exports** : Markdown, Word (.doc), sous-titres (.srt), texte.
- **Séance conservée** dans le navigateur (localStorage).

## Fonctionnement hors ligne

Téléchargez `index.html` et double-cliquez dessus : la page s'ouvre sans serveur. La reconnaissance vocale et la traduction nécessitent une connexion Internet.

## Limites honnêtes

- La reconnaissance vocale repose sur le service en ligne de Chrome (pas de mode hors ligne) et exige un navigateur Chromium sur ordinateur.
- Le navigateur ne peut pas écouter directement le son d'un appel ni injecter une voix traduite dans un appel.
- Les notes automatiques sont des repères par mots-clés, pas une compréhension complète.
