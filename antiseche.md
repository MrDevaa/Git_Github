# 📋 Antisèche Git

[⬅️ Sommaire](README.md) · [Glossaire 📖](glossaire.md)

---

## ⚙️ Installer & configurer (une fois)

| Commande | Ça sert à… |
|----------|-----------|
| `git --version` | Vérifier que Git est installé |
| `git config --global user.name "Nom"` | Dire ton nom à Git |
| `git config --global user.email "mail"` | Dire ton email à Git |

## 📁 Démarrer un projet

| Commande | Ça sert à… |
|----------|-----------|
| `git init` | Transformer un dossier en projet Git |
| `git clone <lien>` | Télécharger un projet depuis GitHub |

## 📸 Sauvegarder

| Commande | Ça sert à… |
|----------|-----------|
| `git status` | Voir où j'en suis |
| `git add fichier` | Mettre un fichier dans le carton |
| `git add .` | Mettre tout le dossier dans le carton |
| `git add -A` | Mettre **tout le projet** dans le carton |
| `git commit -m "message"` | Sauvegarder (prendre la photo) |

## 🔍 Regarder

| Commande | Ça sert à… |
|----------|-----------|
| `git log` | Voir l'historique |
| `git log --oneline` | Historique résumé |
| `git log -p fichier` | Historique détaillé d'un fichier |
| `git diff` | Voir les lignes modifiées |
| `git diff branche1 branche2` | Comparer deux branches |

## 🌳 Branches

| Commande | Ça sert à… |
|----------|-----------|
| `git branch` | Lister les branches |
| `git branch nom` | Créer une branche |
| `git switch nom` / `git checkout nom` | Aller sur une branche |
| `git switch -c nom` | Créer + aller sur une branche |
| `git merge nom` | Ramener une branche dans celle où je suis |
| `git branch -d nom` | Supprimer une branche |

## ☁️ GitHub (remote)

| Commande | Ça sert à… |
|----------|-----------|
| `git remote -v` | Voir à quoi mon projet est relié |
| `git remote add origin <lien>` | Relier à GitHub |
| `git remote add upstream <lien>` | Relier au projet original (après un fork) |
| `git remote rename ancien nouveau` | Renommer un remote |
| `git remote rm nom` | Supprimer un remote |
| `git push origin main` | ⬆️ Envoyer |
| `git pull origin main` | ⬇️ Récupérer + intégrer |
| `git fetch` | ⬇️ Récupérer sans intégrer |
| `git pull upstream main` | ⬇️ Récupérer depuis le projet original |

## 🚑 Annuler

| Commande | Ça sert à… |
|----------|-----------|
| `git restore fichier` | Annuler les modifs d'un fichier |
| `git restore --staged fichier` | Sortir un fichier du carton |
| `git reset HEAD~1` | Annuler le dernier commit (garde les modifs) |
| `git reset --hard HEAD` | ⚠️ Tout effacer jusqu'au dernier commit |
| `git revert HEAD` | Annuler proprement un commit déjà partagé |

---

<details>
<summary>🧪 <b>Commandes avancées</b> (vues dans le cours, rarement utilisées au quotidien) — clique pour ouvrir</summary>

| Commande | Ça sert à… |
|----------|-----------|
| `git format-patch -3` | Transformer les 3 derniers commits en fichiers « patch » |
| `git send-email *.patch` | Envoyer des patchs par email |
| `git am fichier.patch` | Appliquer un patch reçu |
| `git request-pull origin/main ma-branche` | Rédiger un résumé de changements à proposer par email |
| `git rerere` | Se souvenir de comment tu as réglé un conflit, pour le refaire tout seul |
| `git instaweb` | Voir le projet dans une page web locale |
| `git daemon` | Partager des projets sur un réseau |
| `git-shell` | Accès restreint pour un serveur Git partagé |

> Ces commandes viennent d'une époque où on collaborait par email (ex. le noyau Linux). Aujourd'hui, on utilise surtout les **pull requests** sur GitHub.

</details>
