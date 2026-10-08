# BrainOn — applications

Applications natives de BrainOn https://brainon-app.vercel.app :
Windows (.exe installable ou portable), macOS (.dmg universel), Linux (AppImage, .deb) et Android (.apk).

Les paquets sont construits automatiquement par GitHub Actions à chaque étiquette `v*`
(`.github/workflows/release.yml`) et publiés dans les *Releases* du dépôt.
Liens stables : `https://github.com/kerobero0311/brainon-apps/releases/latest/download/<fichier>`.

- `main.js` : fenêtre Electron (liens externes dans le navigateur, page hors ligne, fenêtre mémorisée, menu).
- `capacitor.config.json` : application Android (Capacitor) qui ouvre BrainOn.
- iPhone / iPad : application web installable (Safari → Partager → Sur l'écran d'accueil).

Nouvelle version : modifier `version` dans `package.json`, puis `git tag v1.0.1 && git push --tags`.
