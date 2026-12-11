# Archipelago Bridge

[![CI](https://github.com/ArchiLAN-dev/Archipelago-Bridge/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/ArchiLAN-dev/Archipelago-Bridge/actions/workflows/ci.yml)

Service Python (FastAPI) qui se connecte à un serveur [Archipelago](https://archipelago.gg) et expose son état en REST et en WebSocket : salle, slots, objets, indices, fil d'événements, accessibilité des emplacements. Il ne connaît rien du site : n'importe quel client HTTP peut l'utiliser.

## Place dans le système

- [`archilan-orchestrateur`](https://github.com/ArchiLAN-dev/archilan-orchestrateur) lance, pour chaque session, un conteneur Archipelago (image [`archilan-archipelago`](https://github.com/ArchiLAN-dev/archilan-archipelago)) et un conteneur bridge qui s'y connecte (`AP_WS_URL`).
- L'API Symfony d'[archilan.fr](https://github.com/ArchiLAN-dev/archilan.fr) interroge le bridge via le client PHP [`archilan-bridge-client`](https://github.com/ArchiLAN-dev/archilan-bridge-client) ; en retour, le bridge pousse vers ses routes internes le fil d'événements, les joueurs, les indices, les objectifs atteints, l'accessibilité et un battement de présence (`CENTRAL_API_URL`).
- L'image est publiée sur `ghcr.io/archilan-dev/bridge` par `.github/workflows/docker-publish.yml`, après les tests.

## Lancer en local

Python 3.10. Le code s'importe en `bridge.core...` : le dépôt doit être cloné dans un dossier nommé `bridge`.

```bash
git clone https://github.com/ArchiLAN-dev/Archipelago-Bridge.git bridge
pip install -r bridge/requirements-dev.txt
SESSION_ID=dev INTERNAL_TOKEN=dev AP_WS_URL=ws://localhost:38281 python -m bridge.bridge   # depuis le parent de bridge/
```

Le service écoute sur le port 5000 (`/health`, documentation OpenAPI sur `/docs`, WebSocket sur `/ws?token=...`).

| Variable | Rôle |
|---|---|
| `SESSION_ID`, `INTERNAL_TOKEN` | Obligatoires. Identifiant de session ; jeton `Authorization: Bearer` des routes privilégiées et du WebSocket. |
| `AP_WS_URL`, `AP_SERVER_PASSWORD`, `AP_ADMIN_PASSWORD` | Serveur Archipelago et ses mots de passe (joueur, admin). |
| `SLOT_NAMES` | Tableau JSON `[{"name": ..., "game": ...}]` des slots de la partie. |
| `SAVE_DIR`, `AP_OUTPUT_DIR`, `AP_YAMLS_DIR`, `AP_WORLDS_DIR` | Dossiers de la sauvegarde, de la seed générée, des YAML et des apworlds. |
| `AP_RUNTIME`, `REACHABLE_SOCKET` | `socket` : le calcul d'accessibilité est demandé au conteneur Archipelago via ce socket. |
| `CENTRAL_API_URL`, `CENTRAL_API_SECRET` | API du site, pour les notifications poussées par le bridge. |
| `REST_PORT` | Port d'écoute (5000 par défaut). |
| `SENTRY_DSN`, `SENTRY_ENVIRONMENT`, `SENTRY_RELEASE` | Remontée d'erreurs (Bugsink), éteinte sans DSN. |

## Tests

```bash
cd bridge && python -m ruff check . && python -m pytest
cd .. && python -m mypy bridge/ --config-file bridge/pyproject.toml
```

Contrat d'API : [`BRIDGE_API.md`](BRIDGE_API.md) pour les modèles et les événements ; la liste des routes réellement servies fait foi sur `/docs`.

## Licence

Distribué sous la Licence publique de l'Union européenne (EUPL) v1.2, voir [`LICENSE`](LICENSE). © 2026 Jean Marius.

Le nom et le logo ArchiLAN ne sont pas couverts par cette licence. Archipelago reste sous sa propre licence (MIT).
