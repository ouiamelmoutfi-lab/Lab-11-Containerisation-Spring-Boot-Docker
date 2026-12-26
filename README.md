# Lab 11 — Containerisation d'une application Spring Boot avec Docker

Réalisation complète et réelle du Lab 11 avec **Java, Maven `3.9.9` et Docker Desktop (`29.9.2`)**, suivant pas à pas les consignes originales de l'enseignant et la présentation structurée du modèle `TP11_Spring_Boot_Docker`.

> **Note sur le port hôte :** Le port `8080` étant déjà occupé par un processus Java local sur le poste, les conteneurs ont été publiés sur le port `8091` (`-p 8091:8080`), et le test JAR local sur `--server.port=8090`.

## Projet Spring Boot

**Figure 01 — Prérequis.** Java, Maven `3.9.9` et Docker `29.9.2` sont opérationnels.

![Prérequis](captures/01-prerequis.png)

**Figure 02 — Configuration Maven (`pom.xml`).** Spring Boot `3.3.5`, Java `17`, `spring-boot-starter-web`.

![pom.xml](captures/02-pom.png)

**Figure 03 — Classe principale (`DemoApplication.java`).**

![DemoApplication](captures/03-application.png)

**Figure 04 — Contrôleur REST initial (`HelloController.java`).** Route `/hello`.

![HelloController](captures/04-controleur.png)

**Figure 05 — Configuration (`application.properties`).** Port `8080` par défaut.

![application.properties](captures/05-configuration.png)

## Exécution locale et création du JAR

**Figure 06 — Empaquetage Maven (`mvn -B clean package -DskipTests`).**

![Maven package](captures/06-package.png)

**Figure 07 — Contenu du dossier `target/`.** Le JAR exécutable `demo-0.0.1-SNAPSHOT.jar` est généré.

![Dossier target](captures/07-target.png)

**Figure 08 — Exécution locale du JAR (`--server.port=8090`).**

![Run local](captures/08-run-local.png)

## Image Docker simple

**Figure 09 — `Dockerfile` simple (`eclipse-temurin:17-jdk-alpine`).**

![Dockerfile simple](captures/09-dockerfile-simple.png)

**Figure 10 — Construction de `spring-boot-demo:1.0`.**

![Build simple](captures/10-build-simple.png)

**Figure 11 — Liste de l'image simple (`docker images spring-boot-demo`).**

![Image simple](captures/11-image-simple.png)

**Figure 12 — Lancement du conteneur (`-p 8091:8080`) et vérification.**

![Run conteneur simple](captures/12-run-simple.png)

**Figure 13 — Route `/hello` du conteneur dans le navigateur.**

![Hello conteneur](captures/13-hello-conteneur.png)

## Variable d'environnement et logs

**Figure 14 — Ajout de la route `/greet` (`@Value("${GREETING:Bonjour}")`).**

![Route /greet](captures/14-greeting-code.png)

**Figure 15 — Reconstruction du JAR (`mvn -B package -DskipTests`).**

![Repackage JAR](captures/15-repackage.png)

**Figure 16 — Reconstruction de l'image `spring-boot-demo:1.0`.**

![Rebuild image](captures/16-rebuild.png)

**Figure 17 — Lancement avec `-e GREETING=Salut`.**

![Run avec GREETING](captures/17-run-env.png)

**Figure 18 — Logs Spring Boot (`docker logs --tail 18 spring-demo`).**

![Logs Spring Boot](captures/18-logs.png)

**Figure 19 — Message personnalisé dans le navigateur (`Salut depuis Spring Boot!`).**

![Greet Salut](captures/19-salut.png)

## Image multi-stage

**Figure 20 — `Dockerfile` multi-stage (`maven:3.8.4-openjdk-17` → `eclipse-temurin:17-jre-alpine`).**

![Dockerfile multi-stage](captures/20-multi-stage.png)

**Figure 21 — Fichier `.dockerignore`.** Exclut `target/`, `.git`, la documentation et `captures/`.

![Fichier dockerignore](captures/21-dockerignore.png)

**Figure 22 — Construction de l'image optimisée `spring-boot-demo:2.0`.**

![Build optimisé](captures/22-build-optimise.png)

**Figure 23 — Comparaison réelle des tailles.** `spring-boot-demo:1.0` : **`559MB`** (`191MB` contenu) → `spring-boot-demo:2.0` : **`303MB`** (`88.7MB` contenu), soit **~46 % de réduction sur disque** (**~54 % en contenu**).

![Comparaison des tailles](captures/23-tailles.png)

**Figure 24 — Lancement de l'image optimisée `spring-boot-demo:2.0` (valeur `GREETING` par défaut).**

![Run optimisé](captures/24-run-optimise.png)

**Figure 25 — Route `/greet` par défaut dans le navigateur (`Bonjour depuis Spring Boot!`).**

![Greet Bonjour](captures/25-bonjour.png)

## Note sur PostgreSQL (Étape 12)

La connexion à un conteneur PostgreSQL sur le réseau `demo-net` (`postgres:15-alpine`) s'effectue avec :

```bash
docker network create demo-net
docker run -d --name pg-demo --network demo-net -e POSTGRES_USER=admin -e POSTGRES_PASSWORD=secret -e POSTGRES_DB=mydb postgres:15-alpine
docker run -d --name spring-demo --network demo-net -p 8091:8080 -e SPRING_DATASOURCE_URL=jdbc:postgresql://pg-demo:5432/mydb -e SPRING_DATASOURCE_USERNAME=admin -e SPRING_DATASOURCE_PASSWORD=secret spring-boot-demo:2.0
```

## Capture GitHub réelle

**Figure 26 — Page principale du dépôt GitHub.**

![Dépôt GitHub Lab 11](captures/30-github-repo.png)
