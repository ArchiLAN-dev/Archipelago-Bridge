# Archipelago Bridge - consignes pour les agents

Dépôt autonome (`ArchiLAN-dev/Archipelago-Bridge`, branche par défaut `master`). En local, il est cloné dans le dossier `bridge/` du poste archilan.fr, mais il n'appartient pas au monodépôt : celui-ci l'ignore. Python 3.10, comme l'image (`FROM python:3.10-slim`).

## Nom du dossier et lancement

Le code s'importe en paquet : `from bridge.core.X import Y`. Le dossier du dépôt doit donc s'appeler `bridge` et son parent être sur `sys.path`. L'image fait de même : elle copie le dépôt sous `/service/bridge` avec `PYTHONPATH=/service`.

```bash
# Depuis le parent de bridge/
python -m bridge.bridge

# Ou de n'importe où : bridge.py ajoute alors le parent de son dossier à sys.path
python bridge/bridge.py
```

`python -m bridge.bridge` lancé depuis l'intérieur de `bridge/` échoue (`ModuleNotFoundError: No module named 'bridge.adapters'`). `SESSION_ID` et `INTERNAL_TOKEN` sont obligatoires ; les autres variables sont listées dans le README et lues dans `core/config.py`.

## Quality gates

Les mêmes que le job `Tests` de `.github/workflows/ci.yml`, check requis des PR :

```bash
cd bridge
python -m ruff check .
python -m pytest

# mypy depuis le parent : il doit voir le paquet bridge
cd ..
python -m mypy bridge/ --config-file bridge/pyproject.toml
```

Dépendances : `pip install -r requirements-dev.txt` (inclut `requirements.txt`).

## Publication

`.github/workflows/docker-publish.yml` rejoue ces tests puis construit, scanne (Trivy, bloquant) et pousse l'image `ghcr.io/archilan-dev/bridge` sur chaque push vers `master` (tag `latest`) et chaque tag `vX.Y.Z`.
