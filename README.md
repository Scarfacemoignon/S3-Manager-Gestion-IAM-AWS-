# S3 Manager — TP IAM AWS

Application web Flask démontrant le principe de **moindre privilège IAM** sur AWS S3. Un compte de service dispose uniquement des droits nécessaires : lecture, écriture et listage — la suppression est volontairement interdite.

## Aperçu

- Upload de fichiers vers AWS S3 (drag & drop)
- Listage et téléchargement via URLs pré-signées
- Tentative de suppression → `AccessDenied (403)` démonstratif
- Interface dark mode avec affichage de la politique IAM appliquée

## Stack technique

| Couche | Technologie |
|---|---|
| Backend | Python 3.12 · Flask · Boto3 |
| Infra | AWS S3 · IAM (moindre privilège) |
| Conteneurisation | Docker · Docker Compose · Gunicorn |
| Frontend | HTML/CSS/JS vanilla |

## Architecture IAM

Le compte de service `tp-iam-s3-service` dispose de la politique suivante :

```json
{                                                                                                                             
    "Version": "2012-10-17",                                                                                                    
    "Statement": [                                                                                                              
      {                                                                                                                         
        "Effect": "Allow",                                                                                                      
        "Action": [                                                                                                             
          "s3:ListBucket"                                                                                                       
        ],                                                                                                                      
        "Resource": "arn:aws:s3:::YOUR_BUCKET"                                                                             
      },                                                                                                                        
      {           
        "Effect": "Allow",                                                                                                      
        "Action": [                                                                                                             
          "s3:GetObject",                                                                                                       
          "s3:PutObject"                                                                                                        
        ],                                                                                                                      
        "Resource": "arn:aws:s3:::YOUR_BUCKET/*"                                                                           
      }                                                                                                                         
    ]             
  } 
```

`s3:DeleteObject` est absent intentionnellement — toute suppression retourne `AccessDenied`.

## Lancer le projet

### Prérequis

- Docker & Docker Compose
- Un compte AWS avec un bucket S3 et un utilisateur IAM configuré

### Configuration

```bash
cp .env.example .env
# Remplir les valeurs dans .env
```

### Démarrage

```bash
docker compose up -d
```

L'application est accessible sur `http://localhost:5001`.
![alt text](image.png)

## Variables d'environnement

| Variable | Description |
|---|---|
| `AWS_ACCESS_KEY_ID` | Clé d'accès IAM |
| `AWS_SECRET_ACCESS_KEY` | Clé secrète IAM |
| `AWS_REGION` | Région AWS (ex: `eu-west-3`) |
| `S3_BUCKET_NAME` | Nom du bucket S3 |
| `SECRET_KEY` | Clé secrète Flask |
| `FLASK_DEBUG` | Mode debug (`true`/`false`) |

## Endpoints API

| Méthode | Route | Description |
|---|---|---|
| `GET` | `/api/files` | Liste les fichiers du bucket |
| `POST` | `/api/upload` | Upload un fichier |
| `GET` | `/api/download/<key>` | Génère une URL pré-signée (5 min) |
| `DELETE` | `/api/delete/<key>` | Suppression — retourne `403` (démonstration) |
| `GET` | `/health` | Healthcheck |

## Concepts démontrés

- **Principe de moindre privilège** : le compte de service n'a que les droits strictement nécessaires
- **Gestion des identités IAM** : séparation compte admin / compte de service
- **Credentials sécurisés** : variables d'environnement, jamais dans le code
- **Conteneurisation sécurisée** : utilisateur non-root dans Docker
