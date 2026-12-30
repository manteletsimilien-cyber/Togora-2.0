# TOGORA 2.0

Starter monorepo pour TOGORA : réseau social centré sur un défi quotidien mondial.

## Structure
- `backend/` : API FastAPI (comptes de démonstration, défis, publications)
- `mobile/` : base Flutter
- `.github/workflows/` : vérifications automatiques
- `docs/` : notes de conception

## Démarrer l'API
```bash
cd backend
python -m venv .venv
# Windows PowerShell : .venv\Scripts\Activate.ps1
# macOS/Linux : source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```
Ouvre ensuite http://127.0.0.1:8000/docs

> Ce dépôt est un point de départ de développement, pas une application prête pour la production.
> Avant un vrai lancement, ajouter une base PostgreSQL, une authentification robuste,
> une modération, une gestion des médias et des protections anti-abus.
