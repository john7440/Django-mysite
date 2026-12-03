# Django-mysite

Application de sondages développée à partir du tutoriel Django. La branche `main` ajoute au vote un formulaire de création, des fréquences par choix et une page de statistiques.

## Fonctionnalités

- Consulter les sondages récents ou la liste complète, voter et voir les résultats en nombre de votes ou en pourcentage.
- Consulter les statistiques globales sur les sondages, les choix et les votes.
- Créer un sondage après connexion, avec jusqu’à cinq choix facultatifs.
- Supprimer un sondage si l’on en est l’auteur ou si l’on est superutilisateur ; administrer les données via Django Admin.

## Technologies et structure

Python, Django 5.2.11, SQLite et Bootstrap 5. Le projet utilise aussi Django Debug Toolbar en développement.

| Dossier | Rôle |
| --- | --- |
| `mysite/` | Configuration Django et routes principales |
| `polls/` | Modèles `Question` et `Choice`, formulaire, vues, gabarits et tests |
| `templates/` | Gabarits communs et connexion |
| [`mysite/ComptesRendus/`](mysite/ComptesRendus/) | Comptes rendus des exercices |

## Installation et lancement

```bash
git clone https://github.com/john7440/Django-mysite.git
cd Django-mysite
python -m venv .venv
```

Activer avec `./.venv/Scripts/Activate.ps1` sous PowerShell ou `source .venv/bin/activate` sous Linux/macOS, puis :

```bash
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Les sondages sont à <http://127.0.0.1:8000/polls/> et l’administration à <http://127.0.0.1:8000/admin/>. La base locale doit contenir au moins une question avec des choix pour tester le vote.

## Tests

```bash
python manage.py test polls
```

Les scénarios couvrent notamment la création de questions, l’authentification, les votes, les redirections et les statistiques.

## Autres branches

`01-ex-API` et `02-ex-API-with-Angular` contiennent les exercices API. Le dossier `frontend/` est présent sur la seconde branche, pas sur `main`.
