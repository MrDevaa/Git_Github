# 🧭 Apprendre Git & GitHub — simplement

> Un cours court, en français, avec des schémas.
> Pas de jargon inutile : chaque mot technique est expliqué la première fois qu'il apparaît.

---

## 🗺️ L'idée en une image

```mermaid
flowchart LR
    A["📁 Ton dossier<br/>(sur ton PC)"] -- "git add" --> B["📦 Zone de préparation<br/>(le carton)"]
    B -- "git commit" --> C["📸 Historique local<br/>(l'album photo)"]
    C -- "git push" --> D["☁️ GitHub<br/>(en ligne)"]
    D -- "git pull" --> A
```

**En une phrase :** tu modifies tes fichiers → tu choisis ce que tu gardes → tu prends une « photo » → tu l'envoies en ligne.

---

## 📚 Le parcours (dans l'ordre)

| # | Chapitre | Tu vas apprendre… | Durée |
|---|----------|-------------------|-------|
| 1 | [Les bases](01-les-bases.md) | C'est quoi Git ? C'est quoi GitHub ? | 5 min |
| 2 | [Premiers pas](02-premiers-pas.md) | Créer un projet et sauvegarder ton travail | 10 min |
| 3 | [Les branches](03-branches.md) | Travailler sur une idée sans tout casser | 10 min |
| 4 | [Travailler avec GitHub](04-github.md) | Envoyer, récupérer, collaborer (fork, pull request) | 10 min |
| 5 | [Réparer ses erreurs](05-reparer-erreurs.md) | Revenir en arrière sans paniquer | 5 min |
| 📋 | [Antisèche](antiseche.md) | Toutes les commandes sur une page | — |
| 📖 | [Glossaire](glossaire.md) | Les mots compliqués… en simple | — |

---

## ⚡ Les 5 commandes à connaître par cœur

```bash
git status                 # Où j'en suis ?
git add .                  # Je prépare tout
git commit -m "message"    # Je sauvegarde (photo)
git push                   # J'envoie sur GitHub
git pull                   # Je récupère les nouveautés
```

> 💡 **Astuce :** perdu ? Tape `git status`. Git te dit presque toujours quoi faire ensuite.
