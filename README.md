# Photo Clean

App photo web épurée, pensée téléphone d'abord. Aucun compte, aucune pub,
aucun envoi de données : les photos restent sur l'appareil, dans la galerie
de session, jusqu'à ce que tu les télécharges.

## Fonctions

- Caméra plein écran (arrière par défaut), bascule avant/arrière,
  import de photo en secours si la caméra est refusée ou absente.
- Niveau d'horizon via le capteur d'orientation (vert quand c'est droit),
  avec demande d'autorisation iOS au toucher.
- Grille des tiers, torche si la caméra la supporte, retardateur 3 s.
- Luminosité au glissement vertical, contraste au glissement horizontal,
  directement sur le viseur.
- 8 rendus sobres appliqués en direct et dans la photo finale :
  Naturel, Golden hour, Noir et blanc, Cinéma, Doux, Vif, Argentique, Nuit.
- Modes : Photo, Longue pose (empilement de frames ~3 s pour les traînées
  de lumière), Double exposition (fantôme de la première photo dans le
  viseur, puis fusion), Document (noir et blanc contrasté).
- Formats 4:3, 1:1, 16:9, 9:16.
- Galerie de session avec avant/après en glissant, téléchargement
  JPEG ou PNG, suppression.
- PWA installable (manifest + service worker cache-first), utilisable
  hors ligne une fois chargée. Respecte `prefers-reduced-motion`.

## Fichiers

- `index.html` — l'app entière, CSS et JS inline, aucun build.
- `manifest.webmanifest` — installation PWA, chemins relatifs.
- `sw.js` — service worker cache-first.
- `icon.svg` — icône.

## Déploiement GitHub Pages

Tous les chemins sont relatifs, l'app fonctionne telle quelle sous
`https://<compte>.github.io/app-photo-clean/`.

1. Créer un dépôt public `app-photo-clean`.
2. Pousser ces fichiers à la racine du dépôt, branche `main`.
3. Dans le dépôt : Settings → Pages → Source : `Deploy from a branch`,
   branche `main`, dossier `/ (root)`.
4. Ouvrir l'URL GitHub Pages sur le téléphone, autoriser la caméra,
   puis « Ajouter à l'écran d'accueil » pour l'installer.

La caméra exige un contexte sécurisé : GitHub Pages en HTTPS convient,
ainsi que `localhost` pour tester en local.

## Limites connues

- La torche dépend de la caméra et du navigateur (souvent Android/Chrome,
  rarement iOS Safari) ; le bouton se désactive si elle n'est pas supportée.
- Le niveau d'horizon demande l'autorisation du capteur sur iOS.
- La galerie est une galerie de session : fermer l'onglet efface les
  photos non téléchargées.
