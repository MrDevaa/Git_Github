# 3️⃣ Les branches : tester sans rien casser

[⬅️ Chapitre précédent](02-premiers-pas.md) · [Sommaire](README.md) · [Chapitre suivant ➡️](04-github.md)

---

## 🌳 C'est quoi une branche ?

Imagine un **univers parallèle** 🌌 : tu fais une copie de ton projet pour tester une idée. Si ça marche, tu la ramènes dans la version principale. Sinon, tu la jettes. **La version principale n'est jamais en danger.**

La branche principale s'appelle **`main`** (ou `master` dans les vieux projets).

```mermaid
gitGraph
    commit id: "Début"
    commit id: "Menu"
    branch nouvelle-page
    checkout nouvelle-page
    commit id: "Page contact"
    commit id: "Formulaire"
    checkout main
    commit id: "Correction faute"
    merge nouvelle-page id: "Fusion ✅"
```

👆 On crée la branche `nouvelle-page`, on y travaille, pendant que `main` continue. À la fin, on **fusionne** (*merge*).

---

## 🛠️ Les commandes

```bash
git branch                    # 📋 Liste les branches (* = celle où tu es)
git branch nouvelle-page      # ➕ Crée une branche
git switch nouvelle-page      # 🔀 Va sur cette branche
git switch -c nouvelle-page   # ➕🔀 Crée ET va dessus (raccourci)
```

> ℹ️ Dans beaucoup de cours, tu verras `git checkout` au lieu de `git switch`. **Ça fait la même chose** : `git checkout main` = `git switch main`. `switch` est juste plus récent et plus clair.

---

## 🤝 Fusionner (merge)

Quand ta branche est prête, tu la ramènes dans `main` :

```bash
git switch main               # 1. Va sur la branche qui RECOIT
git merge nouvelle-page       # 2. Ramène les changements
git branch -d nouvelle-page   # 3. (option) Supprime la branche, elle ne sert plus
```

```mermaid
flowchart LR
    B["🌿 nouvelle-page"] -- "git merge" --> M["🌳 main"]
```

---

## 💥 Et s'il y a un conflit ?

Un **conflit** arrive quand **deux branches ont modifié la même ligne**. Git ne sait pas laquelle garder, donc il te demande.

Dans le fichier, tu verras :
```
<<<<<<< HEAD
Bonjour tout le monde
=======
Salut à tous
>>>>>>> nouvelle-page
```

**Pour régler ça :**
1. Garde la bonne version (efface l'autre + les lignes `<<<<`, `====`, `>>>>`)
2. `git add fichier`
3. `git commit -m "Résout le conflit"`

> 😌 Pas de panique, un conflit est normal. Ce n'est pas une erreur, c'est Git qui te demande ton avis.

---

## ✅ À retenir

- Une branche = un espace pour tester **sans toucher à `main`**.
- `git switch -c nom` pour en créer une.
- `git merge nom` (depuis `main`) pour la ramener.

[Chapitre suivant : Travailler avec GitHub ➡️](04-github.md)
