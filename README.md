# Wine MLOps – Training · FastAPI · Frontend · Docker

Projet de TP : entraîner un classifieur de cultivars de vin (jeu de données Wine : 13 mesures chimiques, 3 classes), le servir via une API FastAPI et le tester depuis une interface web, le tout orchestré avec Docker Compose et versionné avec Git.

## Architecture

```
training/ -> entraîne le modèle, écrit models/model.joblib + metadata.json
backend/  -> API FastAPI (charge le modèle, expose /predict)
frontend/ -> Nginx : page web + reverse proxy /api -> backend:8000
models/   -> volume partagé (artefacts, ignoré par Git)
```

## Démarrage rapide (WSL2 + Docker)

```bash
git clone <url-du-depot> wine-mlops && cd wine-mlops
export GIT_COMMIT=$(git rev-parse --short HEAD)
docker compose up -d --build
```

| Service   | URL                          |
|-----------|------------------------------|
| Frontend  | http://localhost:8080        |
| API docs  | http://localhost:8000/docs   |
| Health    | http://localhost:8000/health |

## Commandes utiles

```bash
make help    # liste des commandes
make train   # ré-entraîne le modèle
make test    # tests training + API
make logs    # logs de la stack
make down    # arrêt
```

## Exemple d'appel API

```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"alcohol":13.74,"malic_acid":2.01,"ash":2.46,"alcalinity_of_ash":17.04,"magnesium":106,"total_phenols":2.84,"flavanoids":2.98,"nonflavanoid_phenols":0.29,"proanthocyanins":1.9,"color_intensity":5.53,"hue":1.06,"od280_od315":3.16,"proline":1116}'
```

## Tester le quality gate

Sur Wine, le modèle atteint une accuracy proche de 1,00 : pour provoquer un rejet, imposez un seuil impossible.

```bash
docker run --rm -v $(pwd)/models:/models -e MIN_ACCURACY=1.01 wine-training
echo "Code retour : $?"   # 1 = modèle rejeté
```
