# Projet Déploiement de Modèle avec API Flask

Ce projet permet d'entraîner un modèle de régression logistique et de le déployer via une API Flask.

## Structure du projet

- `modele/` : Notebooks, requirements, données et modèle sauvegardé.
- `main.py` : API Flask pour servir le modèle.
- `test/` : Scripts de test pour l'API.

## Installation locale

1. Créez un environnement virtuel :
   ```bash
   python3 -m venv env
   source env/bin/activate
   ```
2. Installez les dépendances :
   ```bash
   pip install -r modele/requirements.txt
   pip install flask
   ```
3. Lancez l'API :
   ```bash
   python main.py
   ```

## Utilisation de l'API

- Endpoint racine `/` : Vérification de l'API.
- Endpoint `/predire` (POST) :
  - Entrée : JSON `{ "age": int, "estimatedSalary": int }`
  - Sortie : JSON `{ "prediction": [0 ou 1] }`

## Tester l'API

Utilisez les scripts dans `test/` ou Postman/curl pour envoyer des requêtes.

## Docker

Pour exécuter l'API dans un conteneur Docker :

1. Construisez l'image :
   ```bash
   docker build -t flask-ml-api .
   ```
2. Lancez le conteneur :
   ```bash
   docker run -p 8000:8000 flask-ml-api
   ```

## Auteur
- SANAGRE BREHIMA
