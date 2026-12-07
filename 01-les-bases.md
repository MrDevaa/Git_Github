# 1️⃣ Les bases : Git et GitHub, c'est quoi ?

[⬅️ Sommaire](README.md) · [Chapitre suivant ➡️](02-premiers-pas.md)

---

## 🎮 Git = les points de sauvegarde d'un jeu vidéo

Dans un jeu, tu sauvegardes avant le boss. Si tu perds, tu reviens à la sauvegarde.

**Git fait pareil avec tes fichiers.** Chaque sauvegarde s'appelle un **commit**.

```mermaid
flowchart LR
    S1["💾 Sauvegarde 1<br/>« Début du site »"] --> S2["💾 Sauvegarde 2<br/>« Ajout du menu »"] --> S3["💾 Sauvegarde 3<br/>« Ajout des photos »"]
    S3 -. "oups, bug !<br/>on revient" .-> S2
```

Fini les fichiers `rapport_final_v2_VRAIMENT_FINAL.docx` 😅

---

## ☁️ GitHub = le cloud pour tes projets Git

| | **Git** 🛠️ | **GitHub** ☁️ |
|---|---|---|
| C'est quoi ? | Un **logiciel** | Un **site web** |
| Où ça vit ? | Sur **ton ordinateur** | Sur **Internet** |
| Ça sert à… | Sauvegarder les versions | Partager et travailler à plusieurs |
| Comparaison | L'appareil photo 📷 | L'album Instagram 🖼️ |

> Il existe d'autres sites comme GitHub : **GitLab**, **Bitbucket**. Le principe est le même.

---

## 🌍 Pourquoi on dit que Git est « distribué » ?

Parce que **chaque personne a une copie complète** du projet (avec tout l'historique). Si GitHub tombe en panne, rien n'est perdu.

```mermaid
flowchart TB
    GH["☁️ GitHub<br/>(copie en ligne)"]
    GH <--> P1["💻 PC d'Alice<br/>copie complète"]
    GH <--> P2["💻 PC de Bob<br/>copie complète"]
    GH <--> P3["💻 Ton PC<br/>copie complète"]
```

---

## 🧱 Les 4 mots à retenir

| Mot | En simple |
|-----|-----------|
| **Dépôt** (*repository* / *repo*) | Le dossier du projet, surveillé par Git |
| **Commit** | Une sauvegarde (une « photo ») du projet, avec un petit message |
| **Branche** (*branch*) | Une version parallèle pour tester une idée |
| **Remote** | La copie du projet qui est ailleurs (ex. sur GitHub) |

---

## ✅ À retenir

- **Git** garde l'historique de ton travail, sur ton PC.
- **GitHub** stocke ton projet en ligne pour le partager.
- Un **commit** = un point de sauvegarde.

[Chapitre suivant : Premiers pas ➡️](02-premiers-pas.md)
