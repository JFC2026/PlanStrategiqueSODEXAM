# Plan stratégique 2026-2030 de la SODEXAM, application installable

Version grand public du plan, consultable hors ligne et installable comme une application sur ordinateur (Windows, macOS, Linux) et sur téléphone (Android, iPhone).

Aucune compilation, aucune dépendance. Tout est dans ce dossier, polices comprises.

## Contenu

| Fichier | Rôle |
|---|---|
| `index.html` | L'application (textes, graphiques, carte, bouton d'installation) |
| `manifest.webmanifest` | Nom, icônes et couleurs de l'application installée |
| `sw.js` | Service worker : enregistre le contenu sur l'appareil pour la consultation hors ligne |
| `icons/` | Icônes d'onglet, d'écran d'accueil et de bureau |
| `fonts/` | Polices Public Sans et Source Serif 4 (licence SIL OFL, fichiers joints) |
| `favicon.svg`, `404.html`, `.nojekyll` | Icône vectorielle, page d'erreur, réglage GitHub Pages |

## Mise en ligne sur GitHub Pages

1. Créer un dépôt (par exemple `ps2030`) et déposer ces fichiers à la racine.
2. **Settings > Pages** : source **Deploy from a branch**, branche `main`, dossier `/ (root)`, **Save**.
3. Après une à deux minutes, l'application est en ligne à `https://<compte>.github.io/ps2030/`.

L'installation et le mode hors ligne exigent une adresse **https**. Ouvert directement depuis le disque (double-clic sur `index.html`), le site s'affiche mais ne s'installe pas.

## Installation par les utilisateurs

Le bouton **Installer** (en haut à droite et sur l'accueil) lance l'installation quand le navigateur le permet (Chrome, Edge, Android). Ailleurs, il affiche la marche à suivre :

- **iPhone, iPad** : Safari, bouton Partager, « Sur l'écran d'accueil ».
- **Mac, Safari 17 et plus** : menu Fichier, « Ajouter au Dock ».
- **Firefox sur ordinateur** : pas d'installation possible, passer par Chrome ou Edge.

Après la première visite en ligne, tout le contenu est enregistré sur l'appareil.

## Publier une mise à jour

1. Modifier `index.html` (textes et chiffres dans le script en bas : tableaux `AX`, `KP`, `YR`, `SRC`).
2. Dans `sw.js`, changer la valeur de `VERSION` (par exemple `ps2630-v2-2027-03-01`). **Sans ce changement, les applications déjà installées garderont l'ancienne version.**
3. Pousser sur `main`. À leur prochaine connexion, les utilisateurs voient « Une nouvelle version du plan est disponible » avec un bouton Mettre à jour.

## Source

Plan stratégique 2026-2030 de la SODEXAM, version du 9 septembre 2026. Le document officiel fait foi. Développée par STRATEGEO.
