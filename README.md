# Photo Clean

App photo web épurée, pensée téléphone d'abord. Aucun compte, aucune pub,
aucun envoi de données : les photos restent sur l'appareil.

## Fonctions

- Viseur caméra plein écran bord à bord (arrière par défaut), bascule
  avant/arrière, import de photo en secours si la caméra est refusée.
  Interface minimale superposée : bouton effets en haut à gauche,
  bouton filtres en haut à droite, réglages en bas à droite,
  déclencheur en bas au centre.
- Effets (menu haut gauche) : Photo, Longue pose (empilement de frames
  ~3 s pour les traînées de lumière), Double exposition (fantôme de la
  première photo dans le viseur, puis fusion), Document (noir et blanc
  contrasté), plus grille des tiers, niveau d'horizon (vert quand c'est
  droit, autorisation iOS au toucher), torche si supportée, retardateur
  3 s et formats Plein, 4:3, 1:1, 16:9, 9:16 (guide de recadrage
  par-dessus le viseur plein écran).
- Filtres (menu haut droit) : 8 rendus sobres appliqués en direct et
  dans la photo finale : Naturel, Golden hour, Noir et blanc, Cinéma,
  Doux, Vif, Argentique, Nuit.
- Réglages en vraies molettes rotatives tactiles (roues à crans
  qu'on tourne au doigt, inertie légère, valeur au centre, double
  toucher pour réinitialiser) : Exposition, Luminosité, Contraste,
  Température. Le glissement vertical / horizontal sur le viseur
  règle aussi exposition et contraste, synchronisé avec les molettes.
- Enregistrement automatique après chaque capture, sans bouton
  télécharger. En APK Android : écriture directe dans la galerie
  (MediaStore, dossier Pictures/PhotoClean), sans partage ni
  téléchargement. Sur le web : feuille de partage système
  (« Enregistrer l'image ») quand le navigateur accepte les fichiers,
  sinon téléchargement automatique du JPEG dans Téléchargements, que
  la galerie Android indexe. Le web ne permet pas d'écrire en silence
  directement dans la galerie du téléphone, c'est la limite du
  navigateur, pas de l'app ; l'APK lève cette limite.
- Galerie de session sur demande (miniature en bas à gauche) avec
  avant/après en glissant, ré-enregistrement et suppression.
- PWA installable (manifest + service worker cache-first), utilisable
  hors ligne une fois chargée. Respecte `prefers-reduced-motion`.

## Fichiers

- `index.html` — l'app entière, CSS et JS inline, aucun build.
- `manifest.webmanifest` — installation PWA, chemins relatifs.
- `sw.js` — service worker v3, réseau d'abord pour la page afin de
  ne jamais rester collé sur une ancienne interface.
- `icon.svg` — icône.
- `android/` — projet Android natif minimal (Java, Gradle) : WebView
  plein écran, permission caméra, pont `AndroidGallery.saveImage`
  vers MediaStore. Les assets web embarqués sont resynchronisés par
  le workflow à chaque build.
- `.github/workflows/build-apk.yml` — compile l'APK sur chaque push
  `main` et le publie en release `apk-latest`.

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
- La galerie de session s'efface à la fermeture de l'onglet, mais chaque
  photo est enregistrée automatiquement dès la capture (partage système
  ou Téléchargements), donc rien n'est perdu.
- Sur iPhone, l'enregistrement passe par la feuille de partage :
  choisir « Enregistrer l'image » pour mettre la photo dans Photos.

## APK Android

Oui, installée en APK, l'app peut écrire directement dans la galerie :
le pont natif enregistre chaque photo dans Pictures/PhotoClean via
MediaStore, sans téléchargement ni feuille de partage.

Téléchargement : release **apk-latest** du dépôt,
`https://github.com/louskyfly/app-photo-clean/releases/tag/apk-latest`,
fichier `photo-clean.apk`, reconstruit automatiquement à chaque push
sur `main` par GitHub Actions.

Installation sur le téléphone :

1. Ouvrir le lien de la release dans le navigateur du téléphone et
   télécharger `photo-clean.apk`.
2. Ouvrir le fichier téléchargé ; Android demande d'autoriser
   l'installation depuis ce navigateur (« sources inconnues ») :
   autoriser, puis installer.
3. Ouvrir Photo Clean, autoriser la caméra. Les photos prises vont
   directement dans la galerie, dossier Pictures/PhotoClean.

L'APK charge la version en ligne GitHub Pages quand le réseau répond
(toujours à jour) et retombe sur les assets embarqués hors ligne.
APK debug signé avec la clé de debug : parfait pour un usage perso,
pas une publication Play Store.
