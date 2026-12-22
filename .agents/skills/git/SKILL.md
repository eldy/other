---
name: git
description: À charger pour les opérations Git, notamment pour nettoyer un commit contenant un fichier sensible dans tout l’historique avec git-filter-repo, publier les refs réécrites et vérifier la suppression avec git log.
user-invocable: true
---

# Git

## Nettoyer un commit contenant un fichier sensible

Cette procédure supprime un chemin de tout l’historique Git en réécrivant les commits. Elle change donc leurs identifiants et nécessite un push forcé.

Remplacer `chemindufichier/fichiersensible` par le chemin relatif exact du fichier depuis la racine du dépôt.

### Précautions obligatoires

- Ne l’exécuter que sur demande explicite. Confirmer avec l’utilisateur le dépôt, le chemin exact et le distant avant toute exécution.
- Ne pas publier sans autorisation explicite de push dans la session. Sauvegarder le dépôt et prévenir les collaborateurs : `git push --force --mirror` peut écraser ou supprimer des refs sur `origin`.
- Révoquer et régénérer les secrets exposés : les retirer de l’historique ne les invalide pas.

### 1. Supprimer le fichier de tout l’historique

Depuis la racine du dépôt, lancer :

```bash
git-filter-repo --sensitive-data-removal --invert-paths --path chemindufichier/fichiersensible --force
```

### 2. Publier l’historique réécrit

Après validation du résultat local et autorisation explicite de l’utilisateur, lancer :

```bash
git push --force --mirror origin
```

### 3. Vérifier la suppression

Lancer :

```bash
git log --all -- chemindufichier/fichiersensible
```

La sortie attendue est vide. Si des commits apparaissent encore, ne pas considérer le nettoyage comme terminé. Contrôler également le distant et les autres clones : les forks, caches et anciennes copies peuvent conserver la donnée sensible.
