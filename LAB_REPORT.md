# AI53 Phase 2 lab report

At each milestone, copy the observed results under **Checkpoint**, then answer the matching **Question** from the Lab Guide.

## Milestone 1 · Inspect the model handoff

### Checkpoint 1 · Evidence

- GitHub repository URL: https://github.com/SoftAng/ai53-leaf-phase2.git
- Expected model version: phase1-reference-v1
- Three class labels: angular_leaf_spot, bean_rust, healthy
- First pushed commit SHA: d7c8a52623b4e817b06f411e9b0dfa2820fb7ea8

### Question 1 · Explanation

Answer:
La version identifie le modèle entraîné utilisé. Le SHA Git identifie précisément le commit, c’est-à-dire l’instantané des fichiers enregistré dans le dépôt.

## Milestone 2 · Serve predictions with FastAPI

### Checkpoint 2 · Evidence

- Final API test count after TODO 1: 7 passed
- Browser prediction JSON for `data/current/leaf-01.jpg` (`UNAVAILABLE` and the error shown if the page gives no prediction):
  ```json
  {
    "label": "angular_leaf_spot",
    "confidence": 0.5016346573829651,
    "model_version": "phase1-reference-v1"
  }
  ```

### Question 2 · Explanation

Answer:
- /health vérifie que le service répond. /ready vérifie en plus que le modèle est chargé et renvoie sa version. La version dans la prédiction permet d’identifier le modèle qui a produit le résultat.

## Milestone 3 · Run tests and build in GitHub Actions

### Checkpoint 3 · Evidence

- Local branch: main
- Local commit SHA: dde7bc257abf61bf10eb24e0ec003a3590520015
- Local API test count: 7 passed
- Actions run source (`main`, `PULL REQUEST` or `UNAVAILABLE`): main
- Actions run URL: https://github.com/SoftAng/ai53-leaf-phase2/actions/runs/50347163202
- `tests` job status: PASS
- `docker-build` job status: PASS
- Container smoke result or first failed CI step: PASS

For the two job statuses, use `PASS`, `FAIL`, `PENDING`, `SKIPPED`, `CANCELLED` or `UNAVAILABLE`. Use `SKIPPED` when Actions shows that a job was skipped. Use `UNAVAILABLE` for missing CI evidence.

### Question 3 · Explanation

Answer:
needs: tests garantit que le job docker-build ne s’exécute qu’après la réussite du job tests. Vérifier le run sur main après la fusion confirme que le commit présent sur main passe la CI et peut servir de commit de référence pour le staging.

## Milestone 4 · Verify a staging release

### Checkpoint 4 · Evidence

- Mode (`RENDER` or `LOCAL`): RENDER
- Target URL: https://ai53-leaf-thierry.onrender.com/
- Tested commit SHA: dde7bc257abf61bf10eb24e0ec003a3590520015
- Expected model version from Checkpoint 1: phase1-reference-v1
- Observed model version from `/ready` (`UNAVAILABLE` if it returned none): phase1-reference-v1
- Smoke check result (`PASS` or `FAIL`): PASS
- First error, if any: None
- Earlier Render attempt, if switching to local (URL if available and reason for switching): Not applicable — stayed on Render

### Question 4 · Explanation

Answer:
Non, je n’approuverais pas le déploiement. Une réponse 200 de /health confirme seulement que le service répond. Je vérifierais d’abord la version renvoyée par /ready et le SHA du commit déployé sur Render par rapport au Checkpoint 3, puis je vérifierais que le bon modèle est chargé.

## Milestone 5 · Compare input distributions

### Checkpoint 5 · Evidence

Fill each row from its own `summary.json`. Use the file from the CURRENT report for the first row and the file from the SHIFTED report for the second. In both files, `current_mean` is the mean brightness of the batch you checked. Use the exact `score` (p-value) and `threshold` (cutoff). Enter `DRIFT` when `drift_detected` is true and `NO DRIFT` when it is false.

| Batch | Reference mean (`reference_mean`) | Batch mean (`current_mean`) | Method | Score | Threshold | Result (`DRIFT` or `NO DRIFT`) |
| --- | --- | --- | --- | --- | --- | --- |
| `CURRENT` | 0.4724440528104574 | 0.47574189751633994 | K-S p_value | 0.8079631540901643 | 0.05 | NO DRIFT |
| `SHIFTED` | 0.4724440528104574 | 0.16466240836601304 | K-S p_value | 1.6911233892144742e-17 | 0.05 | DRIFT |

- Final full test count: 9 passed

### Question 5 · Explanation

Answer:
Pour CURRENT, la p-value (0.8079631540901643) est supérieure au seuil de 0.05 : aucun drift de luminosité n’est détecté. Pour SHIFTED, la p-value (1.6911233892144742e-17) est inférieure au seuil : le drift est détecté. Un mauvais éclairage, une exposition différente de l’appareil photo ou des ombres peuvent modifier la luminosité. Les étiquettes réelles sont nécessaires pour comparer les prédictions aux bonnes réponses et mesurer la précision ; le drift des entrées ne révèle pas à lui seul si le modèle prédit correctement.
