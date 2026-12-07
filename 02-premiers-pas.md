# 2️⃣ Premiers pas : sauvegarder ton travail

[⬅️ Chapitre précédent](01-les-bases.md) · [Sommaire](README.md) · [Chapitre suivant ➡️](03-branches.md)

---

## 🪪 Étape 0 : te présenter à Git (une seule fois)

Git doit savoir **qui** fait les sauvegardes.

```bash
git --version                                   # Vérifie que Git est installé
git config --global user.name "Ton Nom"
git config --global user.email "ton@email.com"  # Le même que sur GitHub
```

---

## 📁 Étape 1 : avoir un projet

Deux façons de commencer :

```mermaid
flowchart TB
    Q{"Le projet existe<br/>déjà sur GitHub ?"}
    Q -- "Non, je pars de zéro" --> I["git init<br/>👉 transforme ton dossier en projet Git"]
    Q -- "Oui" --> C["git clone &lt;lien&gt;<br/>👉 télécharge le projet + tout son historique"]
```

```bash
git init                                        # Nouveau projet
git clone https://github.com/pseudo/projet.git  # Copier un projet existant
```

---

## 📸 Étape 2 : le cycle de sauvegarde

C'est **LE** schéma le plus important de Git. Imagine que tu fais un colis :

```mermaid
flowchart LR
    W["📝 Dossier de travail<br/><i>Tu modifies tes fichiers</i>"]
    S["📦 Zone de préparation<br/><i>Tu mets dans le carton</i>"]
    R["📸 Historique<br/><i>Tu fermes et étiquettes le carton</i>"]
    W -- "git add" --> S
    S -- "git commit" --> R
```

| Zone | Analogie | Nom officiel |
|------|----------|--------------|
| 📝 Là où tu travailles | Ton bureau | *Working directory* |
| 📦 Ce que tu as choisi de sauvegarder | Le carton ouvert | *Staging area* |
| 📸 Les sauvegardes faites | Les cartons fermés et étiquetés | *Repository* |

> 🤔 **Pourquoi un carton intermédiaire ?** Pour choisir. Tu as modifié 5 fichiers mais tu veux n'en sauvegarder que 2 ? Tu ne mets que ces 2 dans le carton.

### En pratique

```bash
git status                      # 👀 Qu'est-ce qui a changé ?
git add index.html              # 📦 Met UN fichier dans le carton
git add .                       # 📦 Met TOUT dans le carton
git commit -m "Ajout du menu"   # 📸 Sauvegarde avec un message
```

💬 **Un bon message de commit** dit *ce que tu as fait* : `"Corrige le bouton de connexion"` ✅ — pas `"modifs"` ❌

---

## 🔍 Étape 3 : regarder ce qui s'est passé

```bash
git status      # État actuel : quoi de modifié, quoi dans le carton
git log         # Liste des sauvegardes (la plus récente en haut)
git log --oneline   # Pareil, mais une ligne par sauvegarde
git diff        # Montre exactement les lignes modifiées
```

Exemple de `git log --oneline` :
```
a1b2c3d Ajout des photos
e4f5g6h Ajout du menu
i7j8k9l Début du site
```
Chaque code (`a1b2c3d`) est l'**identifiant unique** de la sauvegarde.

---

## ✅ À retenir

```
modifier  →  git add  →  git commit  →  (recommencer)
```

[Chapitre suivant : Les branches ➡️](03-branches.md)
