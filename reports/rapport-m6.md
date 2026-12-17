# Rapport — Lab 6 : CI/CD/CT de bout en bout

Binôme : Nour Garali, Ghofrane Khadhar · Fork : `nour-garali/mlops-cours-2026` · Dataset : german-credit ·
Image en prod à la fin du lab : `TODO` · `@champion` : v TODO

## 1. Architecture

```text
git push / fusion -> GitHub Actions : ruff, pytest, build, test de fumée
                       -> pousse l'image vers GHCR
                       -> pousse le tag staging dans Git
Argo CD tire Git -> applique staging et prod
Les noeuds kind tirent l'image depuis GHCR
Evidently -> webhook CT -> KFP ct-pipeline -> MLflow (@champion)
webhook CT -> pousse le modèle dans Git -> GitHub Actions
```

## 2. Temps du cycle

| Étape | Début | Fin | Durée |
|---|---|---|---|
| Dérive détectée → run KFP lancé | TODO | TODO | TODO |
| Pipeline CT (ingest → gate) | TODO | TODO | TODO |
| Commit du modèle → image publiée (CI) | TODO | TODO | TODO |
| Image publiée → staging servi | TODO | TODO | TODO |
| Canary 10 % → promotion 100 % | TODO | TODO | TODO |
| **Cycle complet** | TODO | TODO | **TODO** |

Étape dominante et comment la raccourcir : TODO

## 3. Gates et décisions

- Gate de promotion (métrique et coût du challenger et du champion) : TODO
- Canary (part, analyse, décision) : TODO

## 4. Points d'attention

- Webhook protégé par un jeton rangé dans `.env`, hors de Git ; il écoute sur 127.0.0.1.
- L'analyse du canary est naïve : elle ne mesure ni la qualité des décisions ni l'équité.
- Retour arrière : trafic (`gitops canary 0`), `@champion` et Git (`gitops rollback`).

## 5. Différences avec la prod

- Secrets managés et bot dans le cluster avec un jeton limité.
- Pull request et validation humaine avant un changement de modèle.
- Sauvegarde, audit, métriques métier et données récentes réellement étiquetées.

## 6. Captures d'écran

TODO
