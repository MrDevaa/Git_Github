# 5️⃣ Réparer ses erreurs

[⬅️ Chapitre précédent](04-github.md) · [Sommaire](README.md) · [Antisèche 📋](antiseche.md)

---

## 🚑 Quelle commande pour quelle bêtise ?

```mermaid
flowchart TB
    Q{"😱 Qu'est-ce que<br/>j'ai fait ?"}
    Q -- "J'ai modifié un fichier,<br/>je veux annuler" --> A["git restore fichier"]
    Q -- "J'ai fait git add<br/>par erreur" --> B["git restore --staged fichier"]
    Q -- "J'ai fait un commit,<br/>PAS encore envoyé" --> C["git reset HEAD~1"]
    Q -- "J'ai fait un commit<br/>DÉJÀ envoyé (push)" --> D["git revert HEAD"]
```

---

## 🔍 Les détails

### `git restore` — annuler une modification
```bash
git restore index.html            # Le fichier revient comme au dernier commit
git restore --staged index.html   # Sort le fichier du carton (garde tes modifs)
```

### `git reset` — effacer un commit (seulement s'il n'est PAS sur GitHub)
```bash
git reset HEAD~1           # Annule le dernier commit, GARDE tes modifs dans les fichiers
git reset --hard HEAD~1    # ⚠️ Annule le dernier commit ET EFFACE les modifs
```
> `HEAD` = « là où je suis maintenant ». `HEAD~1` = « une sauvegarde avant ».

### `git revert` — annuler proprement (commit déjà partagé)
```bash
git revert HEAD            # Crée un NOUVEAU commit qui fait l'inverse du dernier
```

---

## ⚖️ `reset` vs `revert`

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    commit id: "C (bug)"
    commit id: "Revert C" type: HIGHLIGHT
```

| | `reset` ✂️ | `revert` ↩️ |
|---|---|---|
| Ce que ça fait | **Efface** le commit de l'histoire | **Ajoute** un commit qui annule |
| L'historique | Est réécrit | Reste intact |
| Quand l'utiliser | Commit **pas encore** envoyé | Commit **déjà** sur GitHub |

> ⚠️ **Règle d'or :** ne jamais faire `reset` sur quelque chose de déjà envoyé avec `push`. Ça casse le travail des autres. Utilise `revert`.

---

## ✅ À retenir

- `restore` → annule une modif de fichier
- `reset` → efface un commit **local**
- `revert` → annule un commit **partagé**
- `--hard` = ⚠️ **danger**, ça efface pour de bon

[📋 Voir l'antisèche complète](antiseche.md)
