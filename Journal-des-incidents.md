## Suivi des livraisons et incidents — Gestion-notes

### Release v1.0.0
- **Logique métier (`gestion_notes/notes.py`)** :
  - Gestion des listes de notes vides (`ValueError`) et filtrage avec avertissement dans la CLI (`fix/1-cli-notes-vides`, PR #54).
  - Moyenne pondérée par coefficients (`feature/3-moyenne-ponderee`).
  - Ajout de la mention « Excellent » à partir de 18 (`feature/4-mention-excellent`).
- **Qualité & Automatisation** :
  - Hooks Git partagés dans `.githooks/` (`commit-msg` Conventional Commits, `pre-commit` fichiers sensibles et > 5 Mo) activés via `git config core.hooksPath .githooks` (PR #45).
  - Workflow CI (`ci.yml`) : `ruff check .`, `pytest`, vérification des messages de commit, et actions épinglées par empreinte SHA (PR #46, #55).
  - Déploiement automatique sur GitHub Pages (`pages.yml`, PR #48) et releases automatiques sur tags `v*` (`release.yml`, PR #52).
- **Incidents et conflits résolus** :
  - Erreurs Ruff `W292` sur `develop` corrigées via PR #51.
  - Conflits sur `gestion_notes/__main__.py` (`--json` + `if __name__ == "__main__":`) et `gestion_notes/classement.py` (conservation du tri `(-ligne[1], ligne[0])` pour préserver l'ordre alphabétique des ex aequo) résolus dans PR #41.
  - Conflit sur `.github/CODEOWNERS` arbitré entre PR #47 et PR #49.

### Hotfix v1.0.1
- **Correction urgente (`hotfix/1.0.1`, PR #58)** : rejet des coefficients négatifs dans `moyenne()` avec test unitaire dédié (`tests/test_notes.py`).