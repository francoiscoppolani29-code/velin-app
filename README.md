# Vélin — application Windows (Tauri)

Empaquette l'application Vélin (le fichier HTML dans `dist/index.html`) en une
vraie application Windows installable, avec l'icône Vélin.

La compilation se fait **automatiquement sur GitHub** (aucun outil à installer sur ton PC).

## 1. Mettre ce projet sur GitHub
1. Crée un dépôt GitHub (ex. `velin-app`, privé possible).
2. Téléverse **tout le contenu** de ce dossier (garde l'arborescence : `dist/`, `src-tauri/`, `.github/`).

> ⚠️ Le dossier **`.github`** (qui contient le workflow de compilation) est souvent **masqué**
> par le navigateur lors d'un glisser-déposer sur GitHub. Deux solutions fiables :
> - Utiliser **GitHub Desktop** (glisser le dossier, Commit, Push) : il envoie tout, y compris `.github`.
> - Ou, après l'upload des autres fichiers : sur GitHub, **Add file → Create new file**, nomme-le
>   exactement `.github/workflows/build.yml` et colle le contenu du fichier du même nom fourni ici.
> Sans ce fichier, la compilation ne se lancera pas.

## 2. Lancer la compilation
- Le build démarre tout seul à chaque envoi sur la branche `main`.
- Ou manuellement : onglet **Actions** → **Build Windows** → **Run workflow**.
- La première compilation prend ~5 à 10 min (Rust compile l'appli).

## 3. Récupérer l'installeur
- Ouvre le run terminé dans **Actions** → section **Artifacts** → télécharge **velin-windows-installer**.
- Décompresse : tu obtiens `Vélin_1.0.0_x64-setup.exe`. C'est l'installeur.

## À savoir
- **Non signé** : au 1er lancement, Windows SmartScreen affiche « éditeur inconnu ».
  Clique **Informations complémentaires → Exécuter quand même**. (La signature, plus tard,
  supprime cet avertissement — elle nécessite un certificat payant.)
- **WebView2** : requis. Présent par défaut sur Windows 11, installé automatiquement sinon.

## Mettre à jour l'application plus tard
- Remplace `dist/index.html` par la nouvelle version de `Velin.html`, puis renvoie sur GitHub.
- Incrémente la version dans `src-tauri/tauri.conf.json` (`"version"`).
- Un nouveau build produit un nouvel installeur.
