# Procédure de déploiement — Bizerte Voyages

Mettre en ligne le site avec **Git**, **GitHub** et **GitHub Pages** (hébergement gratuit, sans serveur à installer).
Remplacez `<compte>` par votre nom d'utilisateur GitHub.

## 1. Prérequis

- Un compte GitHub et **Git** installé (`git --version` doit répondre).
- **VS Code** avec l'extension **Live Server**, et un navigateur (outils F12).
- Le dossier `Atelier4-bizerte-voyages/` contenant `index.html`, `style.css`, `images/` (10 photos) et `fichiers/`.
- Une connexion Internet (Bootstrap est chargé depuis un CDN).

## 2. Préparer le projet

1. Ouvrir le dossier dans VS Code, clic droit sur `index.html` → **Open with Live Server**.
2. Vérifier que les 10 images s'affichent et que l'onglet **Network** (F12) ne montre aucun statut 404.
3. Vérifier que `style.css` est relié **après** Bootstrap et que tous les chemins sont relatifs (`images/...`, `style.css`) : GitHub Pages est sensible aux majuscules.

## 3. Initialiser Git

```bash
cd Atelier4-bizerte-voyages
git init -b main
git add .
git commit -m "Site Bootstrap responsive"
```

Un commit à la fin de chaque étape (`git status` doit afficher « nothing to commit »).

## 4. Créer le dépôt GitHub

1. github.com → **New repository**.
2. Nom : `bizerte-voyages` — visibilité **Public** — **ne cocher aucune** option (ni README, ni .gitignore, ni licence).
3. **Create repository**.

## 5. Relier le dépôt local et envoyer le code

```bash
git remote add origin https://github.com/<compte>/bizerte-voyages.git
git branch -M main
git push -u origin main
```

Si Git demande une authentification, utiliser un *Personal Access Token* (ou GitHub Desktop / Git Credential Manager) à la place du mot de passe.
Vérifier : `git remote -v` affiche l'adresse du dépôt ; la page du dépôt montre `index.html`, `style.css`, `images/`, `fichiers/`.

## 6. Activer GitHub Pages

1. Dépôt → **Settings** → **Pages**.
2. *Build and deployment* → Source : **Deploy from a branch**.
3. Branch : **main** — dossier : **/ (root)** → **Save**.
4. Onglet **Actions** : attendre la fin du déploiement (pastille verte, 1 à 2 minutes).
5. L'adresse publique est `https://<compte>.github.io/bizerte-voyages/` (elle s'affiche aussi dans Settings → Pages).

## 7. Vérification finale (sur l'adresse publique, pas sur Live Server)

Dérouler `checklist-validation.md` : navigation et ancres, images, poids de la page < 2 Mo, absence de défilement horizontal à 375 px et à 1440 px, console sans erreur rouge.
En cas d'anomalie : corriger, puis `git add .` → `git commit -m "Correction : ..."` → `git push`, attendre l'onglet Actions et retester. Si l'ancienne version s'affiche encore : recharger sans cache (Ctrl + F5).

## 8. Retour arrière en cas de problème

- **Annuler un commit déjà envoyé (méthode sûre)** : `git log --oneline` pour repérer le commit fautif, puis `git revert <id>` et `git push`. L'historique est conservé.
- **Revenir à une version précédente** : `git checkout <id> -- .` puis `git commit -m "Retour à la version stable"` et `git push`.
- **Retirer le site de la publication** : Settings → Pages → Source : **None** (le site disparaît, le code reste sur GitHub).
- À éviter : `git push --force` (efface l'historique distant).
