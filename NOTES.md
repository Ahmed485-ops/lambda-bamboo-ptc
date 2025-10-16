# Guide complet - Lambda Bamboo-PTC

## Introduction : C'est quoi ce projet ?

Ce projet est un **connecteur API** entre deux systèmes :
- **Bamboo Energy** : Un système de gestion d'énergie
- **PTC** : Une API qui fournit des données de sites industriels

Le connecteur sert d'intermédiaire : il reçoit des requêtes HTTP, les traite, et renvoie des réponses. C'est ce qu'on appelle une **API REST**.

## Pourquoi AWS Lambda ?

### C'est quoi AWS Lambda ?

Imagine que tu veux faire tourner du code Python sur Internet pour répondre à des requêtes HTTP. Normalement, tu aurais besoin de :
1. Louer un serveur
2. Installer Linux
3. Configurer Python
4. Installer un serveur web (nginx, Apache)
5. Gérer les mises à jour de sécurité
6. Surveiller que tout tourne bien 24h/24

Avec **Lambda**, tu ne fais rien de tout ça. Tu donnes juste ton code Python à AWS, et ils s'occupent de tout. Ton code dort tranquillement, et dès qu'une requête arrive, AWS le réveille, exécute le code, renvoie la réponse, et remet le code en veille.

### Les avantages

- **Pas de serveur à gérer** : AWS s'occupe de tout
- **Scaling automatique** : Si tu reçois 1 requête ou 1000, Lambda s'adapte tout seul
- **Tu paies uniquement ce que tu utilises** : Si personne n'appelle ton API, tu paies 0€
- **Déploiement simple** : Tu upload un fichier zip, c'est tout

### Les inconvénients

- **Cold start** : La première requête peut être un peu lente (2-3 secondes) car Lambda doit "réveiller" ton code
- **Limite de temps** : Une Lambda ne peut tourner que 15 minutes max (largement suffisant pour une API)
- **Pas pour tous les cas** : Si ton code doit tourner 24h/24 en continu, un serveur classique est mieux

## LocalStack : AWS en local

### Le problème

Quand tu développes, tu ne veux pas déployer sur AWS à chaque modification. Ça coûte de l'argent et c'est lent.

### La solution : LocalStack

**LocalStack** est un logiciel qui simule les services AWS sur ton ordinateur. Tu peux :
- Créer des Lambdas
- Créer des API Gateway
- Voir les logs dans CloudWatch
- Tout ça **gratuitement** et **en local**

C'est comme une version de test d'AWS qui tourne sur ton PC.

### Comment ça marche ?

LocalStack tourne dans un container Docker. Docker, c'est comme une machine virtuelle légère. Tu lances `docker-compose up`, et hop, tu as AWS qui tourne sur le port 4566 de ton PC.

```bash
docker-compose up -d
# LocalStack démarre et écoute sur http://localhost:4566
```

## Architecture du projet

### Vue d'ensemble

```
Client (curl, Postman, etc.)
    ↓
    ↓ HTTP Request: GET /locations
    ↓
AWS Lambda (notre code Python)
    ↓
    ↓ Traite la requête
    ↓
    ↓ (Plus tard : appelle l'API PTC)
    ↓
    ↓ HTTP Response: {...données...}
    ↓
Client reçoit la réponse
```

### Structure des fichiers

```
lambda-bamboo-ptc/
├── src/                      # Notre code Python
│   ├── handler.py            # Point d'entrée (le cerveau)
│   ├── models.py             # Définitions des structures de données
│   └── endpoints/            # La logique métier
│       ├── locations.py      # Gère /locations
│       ├── measures.py       # Gère /locations/{id}/measures
│       └── activations.py    # Gère /activations
├── deploy-local.sh           # Script pour déployer sur LocalStack
├── test_lambda.py            # Script pour tester les endpoints
├── docker-compose.yml        # Configure LocalStack
├── template.yaml             # Définit l'infrastructure AWS
├── requirements.txt          # Dépendances Python
└── README.md                 # Instructions de base
```

## Comprendre le flux d'une requête

### Étape 1 : La requête arrive

Quand quelqu'un fait `GET http://localhost:4566/.../locations`, AWS Lambda reçoit un **événement** (event) :

```python
event = {
    "httpMethod": "GET",
    "path": "/locations",
    "queryStringParameters": None,
    "pathParameters": None,
    "body": None,
    "headers": {...}
}
```

C'est API Gateway qui transforme la requête HTTP en cet objet Python.

### Étape 2 : Le handler route la requête

Le fichier `handler.py` contient la fonction `lambda_handler()`. C'est **la première fonction** que Lambda appelle. Son rôle : regarder le path et la méthode HTTP, puis appeler la bonne fonction.

```python
def lambda_handler(event, context):
    http_method = event.get('httpMethod')  # "GET"
    path = event.get('path')               # "/locations"

    if path == '/locations' and http_method == 'GET':
        result = get_all_locations()
        return create_response(200, result)
```

C'est comme un **standard téléphonique** : il reçoit l'appel et le redirige vers le bon service.

### Étape 3 : L'endpoint traite la requête

La fonction `get_all_locations()` (dans `endpoints/locations.py`) fait le vrai travail :

```python
def get_all_locations():
    # Pour l'instant, on renvoie des données mockées
    locations = [
        {
            "id": "icepark-001",
            "name": "IcePark Angers",
            "assets": [...]
        }
    ]
    return LocationsListModel(locations=locations)
```

**Important** : On renvoie un objet `LocationsListModel`, pas un dict Python brut. Pourquoi ? Parce que Pydantic va valider que la structure est correcte.

### Étape 4 : Le handler formate la réponse

Le handler prend le résultat et le transforme en réponse HTTP :

```python
def create_response(status_code, body):
    return {
        'statusCode': 200,
        'headers': {
            'Content-Type': 'application/json',
            'Access-Control-Allow-Origin': '*'  # Pour CORS
        },
        'body': json.dumps(body)  # Convertit Python en JSON
    }
```

### Étape 5 : Lambda renvoie la réponse

Lambda envoie cette réponse à API Gateway, qui la transforme en vraie réponse HTTP pour le client.

## Pydantic : La validation des données

### C'est quoi Pydantic ?

**Pydantic** est une bibliothèque Python qui valide automatiquement les données. C'est super utile pour les APIs.

### Exemple concret

```python
class MeasureModel(BaseModel):
    value: float
    timestamp: str
    quality: str
```

Si tu essaies de créer un `MeasureModel` avec des mauvaises données :

```python
# ✅ Ça marche
measure = MeasureModel(
    value=23.5,
    timestamp="2025-10-15T12:00:00Z",
    quality="1"
)

# ❌ Erreur : value doit être un nombre
measure = MeasureModel(
    value="not a number",
    timestamp="2025-10-15T12:00:00Z",
    quality="1"
)
# ValidationError: value - Input should be a valid number
```

### Pourquoi c'est important ?

Sans validation, tu pourrais envoyer n'importe quoi à l'API PTC et avoir des erreurs cryptiques. Avec Pydantic, tu attrapes les erreurs **avant** de faire l'appel, et tu peux renvoyer un message d'erreur clair au client.

### Les modèles hiérarchiques

Notre API a une structure en 3 niveaux :
- **Location** (exemple : IcePark Angers)
  - **Asset** (exemple : Chiller System)
    - **Circuit** (exemple : Water Circuit S1)

On a donc des modèles Pydantic pour chaque niveau :

```python
class CircuitHierarchyModel(BaseModel):
    id: str
    name: str

class AssetHierarchyModel(BaseModel):
    id: str
    name: str
    circuits: List[CircuitHierarchyModel]  # Liste de circuits

class LocationHierarchyModel(BaseModel):
    id: str
    name: str
    assets: List[AssetHierarchyModel]  # Liste d'assets
```

Pydantic valide toute la hiérarchie automatiquement.

## Le déploiement sur LocalStack

### Qu'est-ce qu'on déploie ?

On ne peut pas juste dire à Lambda "va lire mon dossier src/". Lambda a besoin d'un **fichier zip** qui contient :
1. Notre code Python
2. Toutes les bibliothèques dont on a besoin (Pydantic, etc.)

### Le script deploy-local.sh expliqué ligne par ligne

#### Partie 1 : Configuration

```bash
#!/bin/bash
set -e  # Si une commande échoue, on arrête tout

export AWS_ACCESS_KEY_ID=test
export AWS_SECRET_ACCESS_KEY=test
export AWS_DEFAULT_REGION=eu-west-1
```

Ces variables disent à AWS CLI de parler à LocalStack (qui n'a pas besoin de vraies clés AWS).

#### Partie 2 : Création du package

```bash
echo "Création du package Lambda..."

# Supprimer l'ancien package s'il existe
rm -rf package lambda-deployment.zip

# Créer un dossier temporaire
mkdir -p package

# Copier notre code dedans
cp -r src package/

# Installer les dépendances Python dans ce dossier
pip install -r requirements.txt -t package/ -q

# Créer un zip avec tout
cd package && zip -r ../lambda-deployment.zip . -q && cd ..

# Nettoyer le dossier temporaire
rm -rf package
```

**Pourquoi on fait ça ?**

Lambda ne peut pas aller chercher les bibliothèques sur Internet. On doit tout mettre dans le zip. Le flag `-t package/` dit à pip d'installer dans le dossier `package/` au lieu de l'environnement Python global.

#### Partie 3 : Déploiement de la fonction

```bash
aws --endpoint-url=http://localhost:4566 lambda create-function \
  --function-name bamboo-ptc-connector \
  --runtime python3.12 \
  --role arn:aws:iam::000000000000:role/lambda-role \
  --handler src.handler.lambda_handler \
  --zip-file fileb://lambda-deployment.zip \
  --timeout 30 \
  --memory-size 256
```

Décortiquons les paramètres :

- `--endpoint-url` : On parle à LocalStack, pas au vrai AWS
- `--function-name` : Le nom de notre Lambda
- `--runtime python3.12` : On veut Python 3.12
- `--handler src.handler.lambda_handler` : La fonction à appeler (fichier `src/handler.py`, fonction `lambda_handler`)
- `--zip-file fileb://lambda-deployment.zip` : Notre code
- `--timeout 30` : Maximum 30 secondes par exécution
- `--memory-size 256` : 256 MB de RAM (plus = plus cher mais plus rapide)

**Le role ARN** : C'est un identifiant de rôle IAM (permissions AWS). LocalStack accepte un ARN bidon car c'est juste pour le dev.

#### Partie 4 : Mise à jour si la fonction existe déjà

```bash
2>/dev/null || \
aws --endpoint-url=http://localhost:4566 lambda update-function-code \
  --function-name bamboo-ptc-connector \
  --zip-file fileb://lambda-deployment.zip > /dev/null
```

Le `||` signifie "ou". Si `create-function` échoue (parce que la fonction existe déjà), on fait `update-function-code` à la place.

`2>/dev/null` ignore les messages d'erreur pour éviter de polluer la console.

#### Partie 5 : Configuration de la Function URL

```bash
FUNCTION_URL=$(aws --endpoint-url=http://localhost:4566 lambda create-function-url-config \
  --function-name bamboo-ptc-connector \
  --auth-type NONE \
  --query 'FunctionUrl' --output text)
```

Une **Function URL** est une URL HTTP qui pointe directement vers la Lambda. Sans ça, on ne pourrait pas appeler la Lambda depuis l'extérieur.

`--auth-type NONE` : Pas d'authentification (OK pour le dev local).

## Les tests avec test_lambda.py

### Pourquoi ne pas utiliser curl ?

On pourrait faire :
```bash
curl http://function-url/locations
```

Mais c'est compliqué avec LocalStack. À la place, on utilise **boto3** (la bibliothèque AWS pour Python) pour invoquer directement la Lambda.

### Comment le script fonctionne

#### Connexion à LocalStack

```python
import boto3

client = boto3.client(
    'lambda',
    endpoint_url='http://localhost:4566',  # LocalStack
    region_name='eu-west-1',
    aws_access_key_id='test',
    aws_secret_access_key='test'
)
```

On crée un client boto3 qui parle à LocalStack au lieu du vrai AWS.

#### Construction du payload

```python
payload = {
    "httpMethod": "GET",
    "path": "/locations",
    "headers": {"Content-Type": "application/json"},
    "queryStringParameters": None,
    "pathParameters": None
}
```

On simule ce qu'API Gateway enverrait à la Lambda. C'est important de respecter ce format, sinon notre handler ne comprendra pas.

#### Invocation de la Lambda

```python
response = client.invoke(
    FunctionName='bamboo-ptc-connector',
    Payload=json.dumps(payload)
)

result = json.loads(response['Payload'].read())
print(result)
```

`invoke()` appelle la Lambda et attend la réponse. La réponse est un stream, on doit le lire et le parser en JSON.

### Les différents cas de test

#### Test 1 : GET /locations

```python
test_endpoint("/locations", "GET")
```

Devrait renvoyer la liste de toutes les locations (pour l'instant juste IcePark Angers).

#### Test 2 : GET /locations/{id}

```python
test_endpoint(
    "/locations/icepark-001",
    "GET",
    path_params={"location_id": "icepark-001"}
)
```

**Important** : On doit passer `path_params` pour que le handler puisse extraire `location_id`.

#### Test 3 : GET /locations/{id}/measures

Pareil, mais pour récupérer l'historique des mesures.

#### Test 4 : POST /activations

```python
test_endpoint("/activations", "POST", {
    "locations": [
        {
            "id": "icepark-001",
            "activations": [...],
            "assets": [...]
        }
    ]
})
```

Le format est complexe car on peut envoyer plusieurs activations pour plusieurs assets/circuits en une seule requête.

## Les endpoints en détail

### GET /locations : Liste des sites

**Rôle** : Renvoyer la structure hiérarchique de tous les sites (locations → assets → circuits).

**Code** (simplifié) :

```python
def get_all_locations():
    locations = [
        LocationHierarchyModel(
            id="icepark-001",
            name="IcePark Angers",
            assets=[
                AssetHierarchyModel(
                    id="chiller-001",
                    name="Trane Chiller System",
                    circuits=[
                        CircuitHierarchyModel(
                            id="circuit-s1",
                            name="Water Circuit S1"
                        )
                    ]
                )
            ]
        )
    ]
    return LocationsListModel(locations=locations)
```

**Utilité** : Le client appelle cet endpoint pour savoir quels sites, équipements et circuits existent.

### GET /locations/{id} : Données temps réel

**Rôle** : Renvoyer les mesures **actuelles** d'un site (température, puissance, humidité, etc.).

**Code** (simplifié) :

```python
def get_location_by_id(location_id, asset_id=None, circuit_id=None):
    if location_id != "icepark-001":
        raise ValueError("Location not found")

    return LocationModel(
        id=location_id,
        power=MeasureModel(
            value=23.5,
            timestamp=datetime.now(timezone.utc).isoformat(),
            quality="1"
        ),
        assets=[...]
    )
```

**Filtrage** : Si on passe `asset_id` ou `circuit_id` en query parameter, on peut filtrer les résultats.

### GET /locations/{id}/measures : Historique

**Rôle** : Renvoyer l'historique des mesures sur une période.

**Paramètres** :
- `from` : Nombre de secondes dans le passé (défaut : 900 = 15 minutes)
- `to` : Timestamp de fin (optionnel)
- `frequency` : Fréquence d'échantillonnage en secondes (défaut : 300 = 5 minutes)

**Code** (simplifié) :

```python
def get_measures_by_location(location_id, ..., from_seconds=900, ...):
    now = datetime.now(timezone.utc)
    start_time = now - timedelta(seconds=from_seconds)

    # Générer 3 points de mesure espacés de 5 minutes
    timestamps = [
        start_time,
        start_time + timedelta(seconds=300),
        start_time + timedelta(seconds=600)
    ]

    power_measures = [
        MeasureModel(value=23.5, timestamp=timestamps[0].isoformat(), quality="1"),
        MeasureModel(value=23.6, timestamp=timestamps[1].isoformat(), quality="1"),
        MeasureModel(value=23.7, timestamp=timestamps[2].isoformat(), quality="1")
    ]

    return LocationHistoryModel(
        id=location_id,
        power=power_measures,
        ...
    )
```

**Différence avec GET /locations/{id}** : Ici on renvoie des **listes** de mesures au lieu de mesures uniques.

### POST /activations : Envoyer des consignes

**Rôle** : Envoyer des ordres aux équipements (changement de température, activation/désactivation, etc.).

**Structure hiérarchique** :

```json
{
  "locations": [
    {
      "id": "icepark-001",
      "activations": [...],  // Activations au niveau location
      "assets": [
        {
          "id": "chiller-001",
          "activations": [...],  // Activations au niveau asset
          "circuits": [
            {
              "id": "circuit-s1",
              "activations": [  // Activations au niveau circuit
                {
                  "id": "act-001",
                  "requested_start_time": "2025-01-15T10:00:00Z",
                  "requested_end_time": "2025-01-15T12:00:00Z",
                  "delta_setpoint": 0.5
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

**Validation** : Le modèle `HierarchicalActivationModel` valide toute cette structure. Si un champ manque ou a un mauvais type, Pydantic renvoie une erreur claire.

**Code** (simplifié) :

```python
def send_activation(activation_model: HierarchicalActivationModel):
    responses = []

    for location in activation_model.locations:
        for asset in location.assets:
            for circuit in asset.circuits:
                for activation in circuit.activations:
                    # Envoyer l'activation à PTC (à implémenter)
                    responses.append(
                        ActivationResponseModel(
                            id=activation.id,
                            response=200
                        )
                    )

    return responses
```

### GET /activations : Liste des activations

**Rôle** : Récupérer l'historique des activations envoyées.

**Filtres** :
- `activation_status` : idle, waiting, active, cancelled, completed
- `location_id`, `asset_id`, `circuit_id` : Filtrer par équipement

**Code** (simplifié) :

```python
def get_all_activations(activation_status=None, location_id=None, ...):
    activations = [
        ActivationsListModel(
            id="activation-001",
            target_id="circuit-s1",
            target_type="circuit",
            requested_start_time="2025-01-13T12:00:00Z",
            requested_end_time="2025-01-13T12:15:00Z",
            actual_start_time="2025-01-13T12:00:05Z",
            delta_setpoint=0.5,
            activation_status="active"
        )
    ]

    # Filtrer selon les paramètres
    if activation_status:
        activations = [a for a in activations if a.activation_status in activation_status]

    return activations
```

## Gestion des erreurs

### Types d'erreurs

1. **400 Bad Request** : La requête est mal formée
   - Exemple : Champ obligatoire manquant
   - Exemple : Type de données incorrect

2. **404 Not Found** : La ressource n'existe pas
   - Exemple : Location ID inexistant

3. **500 Internal Server Error** : Erreur inattendue dans le code
   - Exemple : Exception Python non gérée

### Format des erreurs

```json
{
  "error": {
    "code": 404,
    "message": "Location not found: icepark-999",
    "details": [
      {
        "field": "location_id",
        "error": "This location ID does not exist"
      }
    ]
  }
}
```

### Code de gestion

```python
def create_error_response(status_code, message, details=None):
    error_model = ErrorModel(
        error=ErrorInfo(
            code=status_code,
            message=message,
            details=details or []
        )
    )
    return create_response(status_code, error_model)
```

Le handler utilise des try/except pour attraper les erreurs :

```python
try:
    result = get_location_by_id(location_id)
    return create_response(200, result)
except ValueError as e:
    return create_error_response(404, str(e))
except Exception as e:
    logger.error(f"Unexpected error: {str(e)}", exc_info=True)
    return create_error_response(500, "Internal server error")
```

## CORS : Permettre les appels depuis un navigateur

### C'est quoi CORS ?

**CORS** (Cross-Origin Resource Sharing) est un mécanisme de sécurité des navigateurs.

**Le problème** : Si ton API tourne sur `api.example.com` et ton site web sur `www.example.com`, le navigateur bloquera les requêtes par défaut (pour éviter qu'un site malveillant appelle des APIs à ton insu).

**La solution** : L'API doit renvoyer des headers spéciaux pour dire "j'autorise les appels depuis n'importe quel site".

### Les headers CORS

```python
headers = {
    'Access-Control-Allow-Origin': '*',  # Autorise tous les sites
    'Access-Control-Allow-Methods': 'GET, POST, OPTIONS',
    'Access-Control-Allow-Headers': 'Content-Type, Authorization'
}
```

`*` signifie "tous les sites". En production, tu mettrais l'URL exacte de ton site web.

## Template SAM : Infrastructure as Code

### C'est quoi SAM ?

**SAM** (Serverless Application Model) est un format pour décrire une infrastructure AWS dans un fichier YAML.

### Notre template.yaml

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Globals:
  Function:
    Timeout: 30
    MemorySize: 256
    Runtime: python3.12

Resources:
  BambooPTCFunction:
    Type: AWS::Serverless::Function
    Properties:
      FunctionName: bamboo-ptc-connector
      CodeUri: .
      Handler: src.handler.lambda_handler
      Events:
        GetLocations:
          Type: Api
          Properties:
            Path: /locations
            Method: get
```

**Avantages** :
- **Versionné** : Le template est dans Git, on peut voir l'historique des changements
- **Reproductible** : Tu peux recréer toute l'infra avec une commande
- **Documentation** : Le template documente l'architecture

### Pourquoi on ne l'utilise pas pour LocalStack ?

Pour LocalStack, on utilise AWS CLI direct car c'est plus simple pour le dev. Le template sera utilisé par l'équipe DevOps pour déployer en production.

## Docker Compose : Démarrer LocalStack

### Le fichier docker-compose.yml

```yaml
version: '3.8'

services:
  localstack:
    image: localstack/localstack:latest
    container_name: bamboo-localstack
    ports:
      - "4566:4566"  # Port pour tous les services AWS
    environment:
      - SERVICES=lambda,cloudwatch,sts,iam
      - DEBUG=1
      - LAMBDA_EXECUTOR=docker
      - DOCKER_HOST=unix:///var/run/docker.sock
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock"
      - "./:/app"
```

**Décryptage** :

- `image: localstack/localstack:latest` : Utiliser la dernière version de LocalStack
- `ports: "4566:4566"` : Exposer le port 4566 (tous les services AWS passent par là)
- `SERVICES=lambda,cloudwatch,sts,iam` : Activer seulement ces services (pour économiser les ressources)
- `DEBUG=1` : Afficher des logs détaillés (utile pour débugger)
- `LAMBDA_EXECUTOR=docker` : Chaque Lambda tourne dans son propre container Docker
- Volume `/var/run/docker.sock` : Permet à LocalStack de créer des containers Docker pour les Lambdas
- Volume `./:/app` : Monte notre dossier de projet dans le container (pas vraiment utilisé ici)

### Commandes Docker Compose

```bash
# Démarrer LocalStack en arrière-plan
docker-compose up -d

# Voir les logs
docker-compose logs -f

# Arrêter LocalStack
docker-compose down

# Redémarrer LocalStack
docker-compose restart
```

## Variables d'environnement

### Actuellement

Pour l'instant, on n'utilise pas de vraies variables d'environnement car les données sont mockées.

### En production

On ajoutera :

```yaml
Environment:
  Variables:
    PTC_API_URL: "https://api.ptc.com/v1"
    PTC_API_KEY: "secret-key-here"
    LOG_LEVEL: "INFO"
```

Dans le code, on les lira comme ça :

```python
import os

PTC_API_URL = os.environ.get('PTC_API_URL')
PTC_API_KEY = os.environ.get('PTC_API_KEY')

# Faire un appel à l'API PTC
response = requests.get(
    f"{PTC_API_URL}/locations",
    headers={"Authorization": f"Bearer {PTC_API_KEY}"}
)
```

## Logs et debugging

### Logging dans Lambda

```python
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)

def lambda_handler(event, context):
    logger.info(f"Received request: {event['path']}")
    # ...
```

### Voir les logs dans LocalStack

```bash
aws --endpoint-url=http://localhost:4566 logs tail /aws/lambda/bamboo-ptc-connector --follow
```

Ça affiche les logs en temps réel (comme `tail -f` pour un fichier).

### Debugging local

Tu peux aussi tester le handler directement en Python :

```bash
cd src
python3 handler.py
```

Le bout de code à la fin du fichier :

```python
if __name__ == '__main__':
    test_event = {
        'httpMethod': 'GET',
        'path': '/locations',
        ...
    }
    response = lambda_handler(test_event, None)
    print(json.dumps(response, indent=2))
```

Ça permet de tester sans passer par LocalStack.

## Les prochaines étapes

### Phase 2 : Intégration PTC réelle

Actuellement, on renvoie des données mockées. Il faudra :

1. **Ajouter requests** : Bibliothèque Python pour faire des appels HTTP
2. **Créer un client PTC** : Une classe qui gère les appels à l'API PTC
3. **Gérer les erreurs PTC** : Timeout, erreurs 500, rate limiting, etc.
4. **Mapper les données** : Convertir le format PTC vers notre format

Exemple :

```python
class PTCClient:
    def __init__(self, api_url, api_key):
        self.api_url = api_url
        self.api_key = api_key

    def get_locations(self):
        response = requests.get(
            f"{self.api_url}/locations",
            headers={"Authorization": f"Bearer {self.api_key}"},
            timeout=10
        )
        response.raise_for_status()
        return response.json()
```

### Tests unitaires

Ajouter des tests pour valider le comportement :

```python
# tests/test_handler.py
def test_get_locations():
    event = {
        'httpMethod': 'GET',
        'path': '/locations',
        ...
    }
    response = lambda_handler(event, None)
    assert response['statusCode'] == 200
    body = json.loads(response['body'])
    assert 'locations' in body
```

### Monitoring en production

- **CloudWatch Alarms** : Alertes si trop d'erreurs ou trop de latence
- **X-Ray** : Tracer les requêtes pour voir où ça ralentit
- **Logs structurés** : Logger en JSON pour faciliter l'analyse

### Optimisations

- **Connexion pooling** : Réutiliser les connexions HTTP à l'API PTC
- **Caching** : Mettre en cache les données qui changent peu
- **Cold start** : Réduire la taille du package pour démarrer plus vite

## Commandes à connaître

### LocalStack

```bash
# Démarrer
docker-compose up -d

# Voir si c'est en marche
docker ps | grep localstack

# Voir les logs
docker-compose logs -f localstack

# Arrêter
docker-compose down
```

### AWS CLI avec LocalStack

```bash
# Toujours ajouter --endpoint-url et les credentials
export AWS_ACCESS_KEY_ID=test
export AWS_SECRET_ACCESS_KEY=test
export AWS_DEFAULT_REGION=eu-west-1

# Lister les Lambdas
aws --endpoint-url=http://localhost:4566 lambda list-functions

# Voir les détails d'une Lambda
aws --endpoint-url=http://localhost:4566 lambda get-function --function-name bamboo-ptc-connector

# Voir les logs
aws --endpoint-url=http://localhost:4566 logs tail /aws/lambda/bamboo-ptc-connector --follow

# Supprimer une Lambda
aws --endpoint-url=http://localhost:4566 lambda delete-function --function-name bamboo-ptc-connector
```

### Déploiement

```bash
# Déployer sur LocalStack
./deploy-local.sh

# Tester
python3 test_lambda.py
```

### Python

```bash
# Installer les dépendances
pip install -r requirements.txt

# Linter (vérifier le style)
pylint src/

# Formater le code
black src/
```

## Concepts avancés

### Lambda Layers

Les **layers** permettent de partager du code entre plusieurs Lambdas. Par exemple, si tu as 10 Lambdas qui utilisent toutes Pydantic, tu peux mettre Pydantic dans un layer et toutes les Lambdas l'utilisent.

Avantages :
- Package plus petit pour chaque Lambda
- Mise à jour centralisée des dépendances

### VPC et sécurité réseau

En production, ta Lambda devrait probablement tourner dans un **VPC** (Virtual Private Cloud) pour :
- Accéder à des ressources privées (base de données, etc.)
- Isoler le réseau pour la sécurité

### IAM Policies

Le **rôle IAM** de la Lambda définit ce qu'elle a le droit de faire :
- Lire dans S3 ?
- Écrire dans DynamoDB ?
- Appeler une autre Lambda ?

Exemple de policy :

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "*"
    }
  ]
}
```

### Dead Letter Queues (DLQ)

Si ta Lambda échoue (timeout, exception), AWS peut mettre la requête dans une **DLQ** (file d'attente) pour retry plus tard ou analyse.

## Glossaire

- **API Gateway** : Service AWS qui transforme les requêtes HTTP en événements Lambda
- **ARN** : Amazon Resource Name, identifiant unique d'une ressource AWS
- **Boto3** : Bibliothèque Python officielle pour AWS
- **CloudWatch** : Service AWS de logs et monitoring
- **Cold start** : Temps de démarrage d'une Lambda au premier appel
- **CORS** : Mécanisme de sécurité des navigateurs pour les appels cross-domain
- **Docker** : Technologie de containerisation
- **Event** : L'objet JSON que Lambda reçoit en entrée
- **IAM** : Identity and Access Management, gestion des permissions AWS
- **Lambda** : Service AWS serverless pour exécuter du code
- **LocalStack** : Émulateur AWS pour le développement local
- **Pydantic** : Bibliothèque Python de validation de données
- **REST API** : Style d'architecture pour les APIs web (GET, POST, etc.)
- **SAM** : Serverless Application Model, format pour définir l'infra serverless
- **Serverless** : Architecture où on ne gère pas les serveurs
- **VPC** : Virtual Private Cloud, réseau privé dans AWS
- **Webhook** : URL qui reçoit des notifications HTTP automatiques

## Ressources pour aller plus loin

### Documentation officielle

- **AWS Lambda** : https://docs.aws.amazon.com/lambda/
- **LocalStack** : https://docs.localstack.cloud/
- **Pydantic** : https://docs.pydantic.dev/
- **Boto3** : https://boto3.amazonaws.com/v1/documentation/api/latest/index.html

### Tutoriels

- **Serverless Framework** : Alternative à SAM, plus flexible
- **AWS SAM CLI** : Pour déployer facilement sur le vrai AWS
- **API Gateway + Lambda** : Pattern classique pour les APIs REST

### Bonnes pratiques

- Toujours valider les inputs (avec Pydantic ou autre)
- Logger suffisamment pour débugger en prod
- Gérer les erreurs proprement (try/except)
- Tester en local avant de déployer
- Utiliser des variables d'environnement pour les secrets
- Ne jamais mettre de clés API dans le code
- Versionner ton code (Git)
- Documenter ton API (OpenAPI/Swagger)

## Conclusion

Ce projet est une base solide pour un connecteur API serverless. L'architecture est propre, le code est bien structuré, et tout est prêt pour ajouter l'intégration PTC réelle.

Les concepts que tu as appris ici (Lambda, API REST, validation Pydantic, déploiement automatisé) sont utilisés dans des milliers d'applications en production. C'est une excellente base pour ta carrière de développeur backend/cloud.

N'hésite pas à expérimenter, casser des trucs, et apprendre en faisant. C'est comme ça qu'on devient bon !
