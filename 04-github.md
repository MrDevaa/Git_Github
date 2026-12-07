# 4️⃣ Travailler avec GitHub

[⬅️ Chapitre précédent](03-branches.md) · [Sommaire](README.md) · [Chapitre suivant ➡️](05-reparer-erreurs.md)

---

## 🔗 Relier ton PC à GitHub

La copie en ligne s'appelle un **remote**. Par convention, on l'appelle **`origin`**.

```bash
git remote add origin https://github.com/pseudo/projet.git  # Relier
git remote -v                                               # Vérifier
```

> Si tu as fait `git clone`, c'est **déjà relié** automatiquement. Rien à faire !

---

## ⬆️⬇️ Envoyer et récupérer

```mermaid
flowchart LR
    PC["💻 Ton PC"] -- "⬆️ git push<br/>j'envoie mes commits" --> GH["☁️ GitHub"]
    GH -- "⬇️ git pull<br/>je récupère les nouveautés" --> PC
```

```bash
git push origin main      # ⬆️ Envoie tes sauvegardes sur GitHub
git pull origin main      # ⬇️ Récupère ET intègre les changements des autres
git fetch                 # 👀 Récupère SANS intégrer (juste pour regarder)
```

| Commande | Analogie |
|----------|----------|
| `git push` | Poster ton courrier 📮 |
| `git fetch` | Regarder ce qu'il y a dans la boîte aux lettres 📬 |
| `git pull` | Prendre le courrier ET le ranger chez toi 📥 (= `fetch` + `merge`) |

> 💡 **Réflexe :** fais toujours un `git pull` **avant** de commencer à travailler.

---

## 🍴 Contribuer au projet de quelqu'un d'autre

Tu n'as pas le droit de modifier directement le projet d'un autre. Alors on passe par un **fork** + une **pull request**.

```mermaid
flowchart TB
    O["🏠 Projet original<br/>(upstream)"] -- "1️⃣ Fork<br/>(bouton sur GitHub)" --> F["🍴 Ta copie sur GitHub<br/>(origin)"]
    F -- "2️⃣ git clone" --> L["💻 Ton PC"]
    L -- "3️⃣ modifs + commit<br/>+ git push" --> F
    F -- "4️⃣ Pull Request<br/>« Tu veux bien mes changements ? »" --> O
```

| Étape | Ce que tu fais |
|-------|----------------|
| 1️⃣ **Fork** | Bouton *Fork* sur GitHub → copie le projet **sur ton compte** |
| 2️⃣ **Clone** | `git clone` de **ta** copie sur ton PC |
| 3️⃣ **Travail** | Branche → modifs → `add` → `commit` → `push` |
| 4️⃣ **Pull Request** (PR) | Sur GitHub, tu proposes tes changements. Le propriétaire relit, commente, puis accepte (*merge*) ou refuse |

---

## 🏷️ `origin` vs `upstream`

```mermaid
flowchart LR
    U["🏠 upstream<br/>le projet ORIGINAL"] --> O["🍴 origin<br/>TA copie (fork)"] --> P["💻 ton PC"]
```

- **`origin`** = ta copie sur GitHub (tu peux y `push`)
- **`upstream`** = le projet original (tu ne peux que lire)

Pour rester à jour avec le projet original :
```bash
git remote add upstream https://github.com/auteur/projet.git  # Une seule fois
git pull upstream main                                        # Récupère les nouveautés
```

---

## 🔐 Bonus : HTTPS ou SSH ?

Deux façons de te connecter à GitHub :
- **HTTPS** : simple, GitHub te demande un jeton (*token*) comme mot de passe.
- **SSH** : une clé secrète sur ton PC, plus besoin de te connecter à chaque fois. Plus pratique à long terme.

---

## ✅ À retenir

- `push` = j'envoie ⬆️ · `pull` = je récupère ⬇️
- **Fork** = copier le projet d'un autre sur ton compte.
- **Pull Request** = proposer tes changements au propriétaire.

[Chapitre suivant : Réparer ses erreurs ➡️](05-reparer-erreurs.md)
