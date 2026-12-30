# Lab Docker Compose : Microservices Spring Boot

## Objectifs
1. Expliquer pourquoi Docker est utile en microservices.
2. Créer un Dockerfile multi-stage pour un microservice Spring Boot.
3. Orchestrer plusieurs conteneurs (MySQL, Consul, Gateway, Client, Voiture, phpMyAdmin) via Docker Compose.
4. Comprendre la différence entre `localhost` (machine hôte) et les noms DNS Docker (`mysql`, `consul`).
5. Vérifier l’enregistrement automatique des services dans Consul.
6. Diagnostiquer les problèmes classiques (ports, réseau, base, dépendances).

## Scénario
Une petite architecture microservices est déjà prête (Client, Voiture, Gateway). En local « classique », chaque service démarre séparément, et la configuration dépend souvent de fichiers et d’adresses fixes. Dans ce lab, tout sera démarré en un seul clic grâce à Docker Compose, et la découverte de services sera assurée par Consul.

## Prérequis

### Outils
- Docker installé
- Docker Compose disponible
- Maven disponible (optionnel pour compiler localement)

### Vérifications
```bash
docker --version
docker compose version
mvn -version   # si besoin
```

Exemple de sortie attendue :
```text
$ docker --version
Docker version XX.X.X, build xxxxxxx

$ docker compose version
Docker Compose version vX.XX.X

$ mvn -version
Apache Maven 3.X.X
Maven home: ...
Java version: 17.X.X
```

### Ports à vérifier
S’assurer que ces ports ne sont pas déjà utilisés :

| Port | Service |
|------|---------|
| 8500 | Consul |
| 3306 | MySQL |
| 8081 | phpMyAdmin |
| 8888 | Gateway |
| 8088 | Client |
| 8089 | Voiture |

> Si un port est pris, Docker Compose échouera avec un message « port is already allocated ».

## Structure de travail
```
dossier-racine/
├── docker-compose.yml
├── clientService/
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/...
├── voitureService/
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/...
└── gatewayService/
    ├── Dockerfile
    ├── pom.xml
    └── src/...
```

## Étape 1 : Comprendre la logique « Docker + Microservices »

En microservices, il existe souvent :
- plusieurs services à lancer
- plusieurs dépendances (base, discovery, gateway)
- plusieurs ports à gérer
- plusieurs configurations

Docker apporte :
- **isolation** : chaque service a son environnement
- **reproductibilité** : même machine, même résultat
- **démarrage global** : un seul fichier Compose

**Checkpoint** : avant d’écrire du code, être capable d’expliquer ceci en une phrase :
« Docker permet de lancer toute l’architecture microservices de manière reproductible, sans installation manuelle service par service. »

## Étape 2 : Créer le Dockerfile du microservice Client

Objectif : créer une image Docker qui compile le projet puis lance le JAR compilé.

Dans `clientService/`, créer un fichier `Dockerfile` :

```dockerfile
FROM maven:3.8.4-openjdk-17 AS builder
WORKDIR /app
COPY ./src ./src
COPY ./pom.xml .
RUN mvn clean package

FROM openjdk:17-jdk-alpine
VOLUME /tmp
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} client-service.jar
ENTRYPOINT ["java","-jar","/client-service.jar"]
```

Explication :
- Première partie (« builder ») : on prend une image avec Maven, on copie le code, on exécute `mvn clean package` et on obtient un fichier `.jar` dans `target/`.
- Deuxième partie : on prend une image Java légère, on copie le JAR et on le démarre avec `java -jar`.

**Checkpoint** : expliquer la différence entre « builder image » (compile) et « runtime image » (exécute).

## Étape 3 : Créer les Dockerfile pour Voiture et Gateway

Répéter la même démarche :
1. Copier le Dockerfile dans `voitureService/`
2. Copier le Dockerfile dans `gatewayService/`

Changer uniquement le nom du JAR copié pour être cohérent, par exemple `voiture-service.jar` et `gateway-service.jar`.

## Étape 4 : Test rapide, construire une image

Objectif : valider qu’un Dockerfile fonctionne avant de passer à Compose.

Depuis le dossier racine :
```bash
docker build -t client-service:1.0 ./clientService
```

Exemple de sortie attendue :
```text
[+] Building XX.Xs (XX/XX) FINISHED
 => [builder 1/5] FROM docker.io/library/maven:3.8.4-openjdk-17
 => [builder 5/5] RUN mvn clean package
 => [stage-1 2/2] COPY target/*.jar client-service.jar
 => exporting to image
 => => naming to docker.io/library/client-service:1.0
```

Attendu : pas d’erreur Maven, l’image se construit correctement.

En cas d’erreur :

| Message | Cause |
|---------|-------|
| Cannot find pom.xml | mauvais context |
| mvn not found | mauvais stage |
| Compilation failed | projet qui ne compile pas |

## Étape 5 : Créer docker-compose.yml

Objectif : définir l’infrastructure complète (MySQL, Consul, Gateway, Client, Voiture, phpMyAdmin, un réseau commun).

Créer `docker-compose.yml` à la racine :

```yaml
version: '3'

services:
  # Service MySQL
  mysql:
    image: mysql:latest
    container_name: mysql-container1
    environment:
      MYSQL_ROOT_PASSWORD: root
    ports:
      - "3306:3306"
    networks:
      - microservices-network

  # Service Consul
  consul:
    image: consul:1.15.4
    container_name: consul-container
    ports:
      - "8500:8500"
    networks:
      - microservices-network

  # Service Gateway
  gateway-service:
    build:
      context: ./gatewayService
    ports:
      - "8888:8888"
    depends_on:
      - mysql
      - consul
    networks:
      - microservices-network
    environment:
      SPRING_CLOUD_CONSUL_HOST: consul
      SPRING_CLOUD_CONSUL_PORT: 8500
      SPRING_CLOUD_CONSUL_DISCOVERY_ENABLED: 'true'

  # Service Client
  client-service:
    build:
      context: ./clientService
    ports:
      - "8088:8088"
    depends_on:
      - mysql
      - consul
      - gateway-service
    networks:
      - microservices-network
    environment:
      SPRING_CLOUD_CONSUL_HOST: consul
      SPRING_CLOUD_CONSUL_PORT: 8500
      SPRING_CLOUD_CONSUL_DISCOVERY_ENABLED: 'true'
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/Micro_ClientDB?createDatabaseIfNotExist=true
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: root

  # Service Voiture
  voiture-service:
    build:
      context: ./voitureService
    ports:
      - "8089:8089"
    depends_on:
      - mysql
      - consul
      - gateway-service
    networks:
      - microservices-network
    environment:
      SPRING_CLOUD_CONSUL_HOST: consul
      SPRING_CLOUD_CONSUL_PORT: 8500
      SPRING_CLOUD_CONSUL_DISCOVERY_ENABLED: 'true'
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/Micro_VoitureDB?createDatabaseIfNotExist=true
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: root

  # Service phpMyAdmin
  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
      MYSQL_ROOT_PASSWORD: root
    ports:
      - "8081:80"
    networks:
      - microservices-network

networks:
  microservices-network:
    driver: bridge
```

### « localhost » n’est pas correct en Docker
Dans Compose, `mysql` est le nom DNS du conteneur MySQL et `consul` celui du conteneur Consul.

- Correct dans un microservice : `jdbc:mysql://mysql:3306/...`
- Faux : `jdbc:mysql://localhost:3306/...` (localhost = le conteneur lui-même)

**Checkpoint** : savoir expliquer pourquoi « mysql » et pas « localhost ».

## Étape 6 : Lancer toute l’architecture

Depuis le dossier racine :

1. Construire et démarrer :
```bash
docker compose up -d --build
```

Exemple de sortie attendue :
```text
[+] Running 7/7
 ✔ Network dossier-racine_microservices-network  Created
 ✔ Container mysql-container1                    Started
 ✔ Container consul-container                    Started
 ✔ Container dossier-racine-phpmyadmin-1         Started
 ✔ Container dossier-racine-gateway-service-1    Started
 ✔ Container dossier-racine-client-service-1     Started
 ✔ Container dossier-racine-voiture-service-1    Started
```
2. Vérifier l’état :
```bash
docker compose ps
```

Exemple de sortie attendue :
```text
NAME                               SERVICE           STATUS   PORTS
consul-container                   consul            Up       0.0.0.0:8500->8500/tcp
mysql-container1                   mysql             Up       0.0.0.0:3306->3306/tcp
dossier-racine-gateway-service-1   gateway-service   Up       0.0.0.0:8888->8888/tcp
dossier-racine-client-service-1    client-service    Up       0.0.0.0:8088->8088/tcp
dossier-racine-voiture-service-1   voiture-service   Up       0.0.0.0:8089->8089/tcp
dossier-racine-phpmyadmin-1        phpmyadmin        Up       0.0.0.0:8081->80/tcp
```
3. Vérifier les logs (si besoin) :
```bash
docker compose logs -f consul
docker compose logs -f client-service
```

Exemple de sortie attendue :
```text
$ docker compose logs -f consul
consul-container  | ==> Starting Consul agent...
consul-container  | ==> Consul agent running!

$ docker compose logs -f client-service
client-service-1  | Tomcat started on port(s): 8088 (http)
client-service-1  | Started ... in X.XXX seconds
```

## Étape 7 : Vérifications (résultats attendus)

### Vérification 1 : Consul UI
Ouvrir http://localhost:8500/ puis aller dans « Services ».

Attendu (selon les noms `spring.application.name`) :
- gateway
- service-client
- service-voiture

### Vérification 2 : phpMyAdmin
Ouvrir http://localhost:8081/

Connexion :
- host : `mysql`
- user : `root`
- password : `root`

Attendu : les bases `Micro_ClientDB` et `Micro_VoitureDB` sont visibles.

### Vérification 3 : Ports exposés
Tester au minimum :
- Gateway : http://localhost:8888/
- Client : http://localhost:8088/
- Voiture : http://localhost:8089/
