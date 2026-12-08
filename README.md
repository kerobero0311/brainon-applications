# BrainOn — applications

Applications natives de BrainOn (https://brainon.fr ; les applications ouvrent https://brainon-app.vercel.app, qui redirige vers brainon.fr) :
Windows (.exe installable ou portable), macOS (.dmg universel), Linux (AppImage, .deb) et Android (.apk).

Les paquets sont construits automatiquement par GitHub Actions à chaque étiquette `v*`
(`.github/workflows/release.yml`) et publiés dans les *Releases* du dépôt.
Liens stables : `https://github.com/kerobero0311/brainon-applications/releases/latest/download/<fichier>`.

- `main.js` : fenêtre Electron (liens externes dans le navigateur, page hors ligne, fenêtre mémorisée, menu).
- `capacitor.config.json` : application Android (Capacitor) qui ouvre BrainOn.
- iPhone / iPad : application web installable (Safari → Partager → Sur l'écran d'accueil).

Nouvelle version : modifier `version` dans `package.json`, puis `git tag v1.0.1 && git push --tags`.

## État au 04/12/2026

- Dépôt public : https://github.com/kerobero0311/brainon-applications (branche `main`).
- Publication : `Claude\Lanceurs\BRAINON_TOUT_PUBLIER.bat`, qui appelle `PUBLIER_APPLICATIONS.bat` après la mise en production du site.
- Site BrainOn : dossier voisin `Projects\brainon-app` (Vercel + Supabase).
