# Vente de voitures avec Django

Application web francophone de gestion et de consultation d’un catalogue automobile. Les visiteurs peuvent consulter les fiches et comparer les véhicules. Avec un compte, ils peuvent ajouter des favoris ou demander un rendez-vous. Le panneau de gestion couvre les véhicules, les messages, les utilisateurs et les rendez-vous.

## Démarrage local

Clonez ce dépôt et ouvrez un environnement virtuel Python. Installez les dépendances avec `python -m pip install -r requirements.txt`. Copiez `.env.example` vers `.env`, choisissez une clé de développement unique et configurez une base de données locale. Ne publiez pas le fichier `.env`.

Exécutez `python manage.py migrate`, puis `python manage.py runserver`. Ouvrez `http://127.0.0.1:8000/`. Pour créer un compte d’administration local, utilisez `python manage.py createsuperuser`.

`core/` contient la configuration Django ; `inventory/` regroupe les modèles, les vues et les routes du catalogue. La configuration peut utiliser PostgreSQL et Cloudinary. Les étapes ci-dessus sont déduites des fichiers du dépôt, sans validation de déploiement.
