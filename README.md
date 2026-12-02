# Cœur Risk — Comment va votre cœur ?

Application web (PWA) et moteur Python d’évaluation du risque cardiovasculaire combinant deux approches :

1. **SCORE2 / SCORE2-OP (ESC 2021)** : estimation quantitative du risque cardiovasculaire à 10 ans calibrée pour la France (pays à bas risque), pour les personnes âgées de **40 à 89 ans** (`SCORE2` entre 40 et 69 ans, `SCORE2-OP` entre 70 et 89 ans) lorsque les données cliniques requises (âge, sexe, tabagisme, pression artérielle systolique, cholestérol total et HDL) sont renseignées.
2. **Modèle qualitatif multi-facteurs** : score pédagogique normalisé sur 100 (`108` points maximum répartis sur 22 entrées détaillées), fondé sur les risques relatifs ($\ln(\text{RR})$) issus de la littérature épidémiologique (INTERHEART, PSC, ERFC, AHA, etc.), accompagné de recommandations personnalisées et de points forts.

> **Avertissement médical** : cet outil est exclusivement destiné à la prévention et à la sensibilisation. Il ne remplace pas un avis médical et ne s’applique pas aux personnes ayant déjà présenté un accident cardiovasculaire.

---

## Architecture & stack technique

- **Backend** : Python `3.12` avec **FastAPI** (`0.115.0`), **Uvicorn** (`0.30.6`), **Pydantic** (`>=2.11`) et **fpdf2** (génération de rapports PDF).
- **Frontend** : HTML5 / CSS3 / JavaScript vanilla (aucune étape de build Node/npm), avec support **PWA / hors ligne** (`manifest.json` + Service Worker `sw.js`). Dans l’interface web actuelle (`webapp/static/app.js`), le calcul est exécuté directement côté navigateur via le portage JavaScript `webapp/static/score2.js`, tandis que le backend expose les endpoints REST et la génération PDF/e-mail.
- **Persistance & confidentialité** : **aucune base de données** (application *stateless*). Aucune donnée de santé nominative n’est enregistrée ; les fichiers PDF générés par l’API sont temporaires et supprimés après envoi, et les logs rotatifs (`logs/coeur_risk.log`) ne journalisent que des métriques agrégées anonymisées et des informations HTTP techniques.

### Structure du dépôt

```text
.
├── coeur_risk.py              # Moteur SCORE2 + qualitatif, générateur PDF, mode CLI
├── explication_client.py      # Script générant guide_explication_coeur.pdf
├── requirements.txt           # Dépendances Python
├── Dockerfile                 # Image Docker (Python 3.12-slim, utilisateur non-root)
├── docker-compose.yml         # Orchestration locale / serveur
├── .dockerignore
├── .env.example               # Exemple de variables d'environnement
├── webapp/
│   ├── main.py                # Application FastAPI (/api/health, /api/calc, /api/pdf, /api/email)
│   └── static/                # Interface PWA (index.html, app.js, score2.js, styles.css, sw.js, manifest.json)
├── tests/                     # Tests unitaires (unittest)
├── scripts/
│   ├── load_test_calc.py      # Test de charge concurrent sur POST /api/calc
│   └── vps_bootstrap.sh       # Script d'installation sur VPS Ubuntu
└── deploy/
    ├── VPS_DEPLOY.md          # Guide de mise en production (Ubuntu + Nginx + systemd + Certbot)
    ├── .env.production.example
    ├── nginx/coeurdurisk.conf
    └── systemd/coeurdurisk.service
```

---

## Démarrage rapide avec Docker (recommandé)

1. *(Optionnel)* Créer un fichier `.env` à partir de l’exemple :
   ```bash
   cp .env.example .env
   ```
2. Construire l’image et démarrer le conteneur :
   ```bash
   docker compose up -d --build
   ```
3. Accéder à l’application :
   - **Interface web** : `http://127.0.0.1:8000/`
   - **Documentation API (Swagger)** : `http://127.0.0.1:8000/docs`
   - **Healthcheck** : `http://127.0.0.1:8000/api/health`

Commandes Docker utiles :
```bash
docker compose logs -f coeurdurisk   # Consulter les logs
docker compose down                  # Arrêter les conteneurs
```

---

## Lancement en local sans Docker (Python)

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### Lancer le serveur web FastAPI
```bash
uvicorn webapp.main:app --reload --host 127.0.0.1 --port 8000
```

### Lancer le questionnaire interactif en ligne de commande (CLI)
```bash
python3 coeur_risk.py
```
Ce mode permet de répondre au questionnaire dans le terminal (ou de lancer l’un des 3 profils de démonstration) et génère `rapport_cardiovasculaire.pdf`.

### Générer le guide PDF explicatif
```bash
python3 explication_client.py
```
Génère `guide_explication_coeur.pdf`.

---

## Variables d’environnement

Voir [`.env.example`](.env.example) :

| Variable | Défaut | Description |
| --- | --- | --- |
| `APP_PORT` | `8000` | Port hôte exposé par Docker Compose |
| `WEB_CONCURRENCY` | `2` | Nombre de workers Uvicorn |
| `LOG_LEVEL` | `INFO` | Niveau de logs (`INFO`, `DEBUG`, `WARNING`, etc.) |
| `LOG_FILE` | `logs/coeur_risk.log` | Chemin du fichier de log rotatif (`/app/logs/coeur_risk.log` sous Docker) |
| `LOG_MAX_BYTES` | `2000000` | Taille maximale d’un fichier de log avant rotation (~2 Mo) |
| `LOG_BACKUP_COUNT` | `5` | Nombre de fichiers de sauvegarde conservés |
| `SMTP_HOST` | *(vide)* | Hôte SMTP (optionnel, requis uniquement pour `POST /api/email`) |
| `SMTP_PORT` | `587` | Port SMTP |
| `SMTP_USERNAME` | *(vide)* | Identifiant SMTP |
| `SMTP_PASSWORD` | *(vide)* | Mot de passe SMTP |
| `SMTP_FROM` | *(vide)* | Adresse d’expéditeur |
| `SMTP_USE_STARTTLS` | `1` | Active STARTTLS (`1` par défaut, `0` pour désactiver) |

---

## Endpoints de l’API

| Méthode | Route | Description |
| --- | --- | --- |
| `GET` | `/` | Sert l’interface web (`webapp/static/index.html`) |
| `GET` | `/sw.js` | Sert le Service Worker PWA avec `Service-Worker-Allowed: /` |
| `GET` | `/api/health` | Healthcheck (`{"ok": true, "service": "coeurdurisk"}`) |
| `POST` | `/api/calc` | Calcule le score qualitatif, SCORE2 (si éligible) et les alertes de cohérence |
| `POST` | `/api/pdf` | Génère et retourne un rapport PDF (`application/pdf`) |
| `POST` | `/api/email` | Génère le rapport PDF et l’envoie par e-mail via SMTP |

---

## Tests et test de charge

### Tests unitaires
```bash
python3 -m unittest discover -s tests -v
```
> **Note** : `tests/test_api.py` et `tests/test_privacy_logs.py` utilisent `fastapi.testclient.TestClient`, qui nécessite le paquet `httpx` (`pip install httpx`) en plus de `requirements.txt`.

### Test de charge API
Avec le serveur démarré sur `http://127.0.0.1:8000` :
```bash
python3 scripts/load_test_calc.py --total 1000 --concurrency 50 --variate
```

---

## Déploiement en production (VPS)

Un guide complet pour déployer sur Ubuntu `22.04`/`24.04` derrière Nginx avec `systemd` et HTTPS (Certbot) est disponible dans [`deploy/VPS_DEPLOY.md`](deploy/VPS_DEPLOY.md) (ainsi que le script automatisé [`scripts/vps_bootstrap.sh`](scripts/vps_bootstrap.sh)).

