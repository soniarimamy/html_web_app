# HTML Web App Docker

## Description
Ce projet est une petite application web statique (HTML) destinée à être exécutée dans un conteneur Docker.  
Le but est pédagogique : apprendre à créer un Dockerfile, construire une image Docker et lancer un conteneur.

---

## Contenu du projet
- `index.html` : page web principale
- `Dockerfile` : instructions pour créer l'image Docker
- `.gitignore` : fichiers à ignorer par Git
- `.dockerignore` : fichiers à ignorer lors du build Docker

---

## Prérequis
- Docker Desktop installé sur Windows, Mac ou Linux
- Internet pour télécharger les images Docker (ou images Docker en offline `.tar`)

---

## Instructions

### Construction de l'image Docker

```
docker build -t html_web_app .
```

### Lancement du conteneur

```
docker run -p 8085:80 html_web_app
```
### Ouvrir le navigateur :
```
http://localhost:8085
```
