# Rapport — Lab 4 : packaging du modèle

Binôme : Ghofrane Khadhar et Nour Garali · Dataset : german-credit · Modèle : `scoring-model` v12 (@champion)

## 1. Comparatif des tailles

| Image | Taille | CVE HIGH + CRITICAL |
|---|---|---|
| `scoring-api:naive` | 4,42 Go (énoncé : 1,3 à 1,6 Go) | 463 (Debian 402 : 396 H + 6 C ; Python 61 : 51 H + 10 C) |
| `scoring-api:optimized` | 429 Mo (535 Mo avant allègement) | 55 (55 H + 0 C) |
| `scoring-api:bentoml` | 1,44 Go (énoncé : ~500 Mo) | 236 (233 H + 3 C) |

## 2. Comparatif des latences

1000 appels par backend, après 10 appels de chauffe · x86_64 · Python 3.12.16. Accélération ONNX vs scikit-learn (P50, 1 ligne) : x47,0.

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 4.945 | 7.004 | 8.932 |
| onnx_python | 0.105 | 0.132 | 0.166 |
| onnx_batch_100 | 0.433 | 0.531 | 0.749 |

## 3. Interprétation

- **Image optimisée plus petite** : base `python:3.12-slim` (180 Mo chez nous) au lieu de l'image complète ; build multi-stage (les dépendances sont installées dans un étage, seul `/deps` est copié) ; `.dockerignore` en liste blanche (pas de `.env`, pas de données) ; `pip install --no-cache-dir --no-compile` puis suppression des `tests/` et `__pycache__` (535 Mo -> 429 Mo). Écart avec l'énoncé (~330 Mo) : notre base slim est plus lourde (180 Mo contre ~125 Mo) et `/deps` pesait 276 Mo avant nettoyage. L'image tourne en utilisateur non-root (uid 10001).
- **ONNX plus rapide** : en prédiction unitaire, le pipeline scikit-learn est dominé par un surcoût fixe (validation du DataFrame, sélection des colonnes par nom, un appel Python par transformateur). ONNX Runtime exécute un graphe déjà compilé, sans ce surcoût : P50 de 0,105 ms contre 4,945 ms, soit x47,0 (énoncé : 50 à 60x). Les prédictions sont identiques (écart max 8,73e-08, décisions identiques à 100 % sur 200 lignes).
- **Scans** : Trivy (v0.75.0, HIGH+CRITICAL) : naive 463 CVE, bentoml 236, optimized 55, soit environ 8 fois moins pour l'optimisée que pour la naïve. La naïve pèse 4,42 Go car `COPY . /app` a embarqué tout le contexte (dont le `.venv`), l'ancien builder ignorant le `.dockerignore`. ModelScan : (1) le modèle ONNX donne `No issues found` mais le fichier est ignoré, ModelScan ne le lit pas : il est sûr par construction (graphe protobuf sans code), pas parce qu'il a été analysé ; (2) le pickle piégé `malicious.pkl` est bien détecté (CRITICAL, opérateur `system` du module `posix`), `model.pkl` est propre ; (3) sur `model.skops` du Registry, le scanner NumPy a planté (incompatibilité avec NumPy 2.5 : `_check_version`), donc `No issues` ne prouve rien ici ; skops confirme toutefois que le seul type non fiable est `numpy.dtype`, inoffensif et autorisé au Lab 1. Selon l'énoncé (non testé ici), le Bento renvoie 400 et non 422 sur requête invalide, et son modèle est un pickle joblib.

## 4. Choix recommandé

Nous retenons **`scoring-api:optimized`** (FastAPI + ONNX Runtime) : image la plus légère mesurée (429 Mo), utilisateur non-root, pas de `.env` embarqué, labels MLflow de traçabilité, latence ~47 fois plus faible que scikit-learn, validation stricte des entrées (422) et aucun pickle à charger. La variante BentoML (1,44 Go, 236 CVE) est plus lourde et repose sur un pickle, donc moins sûre. L'image naïve (root, 4,42 Go, 463 CVE, tout le contexte copié dans l'image) est à proscrire. Image poussée dans le registry local sous `localhost:5001/scoring-api:1.0.0` et tirée avec succès par le cluster.

## 5. Pistes d'amélioration

- Quantization INT8 du modèle ONNX pour réduire encore la latence.
- Image distroless pour réduire la taille et la surface d'attaque.
- Préchargement du modèle dans un Init Container.
- Ajouter les scans Trivy et ModelScan à la CI (Module 6).
- Régler l'incompatibilité ModelScan / NumPy 2.5 pour scanner les fichiers `.skops`.
