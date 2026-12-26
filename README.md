# Lab 11 — Containerisation d’une application Spring Boot avec Docker

API REST Spring Boot (`/hello`, `/greet` paramétrable via `GREETING`), `Dockerfile` multi-stage (`maven:3.9-eclipse-temurin-17` → `eclipse-temurin:17-jre-alpine`), `.dockerignore` et génération du JAR validée via Maven.

## Exécution

```bash
mvn -B clean package -DskipTests
docker build -t spring-boot-demo:2.0 .
docker run -d --name spring-demo -p 8080:8080 -e GREETING=Salut spring-boot-demo:2.0
curl http://localhost:8080/hello
curl http://localhost:8080/greet
```

## Captures

**Figure 01 — Empaquetage Maven réussi (`target/demo-0.0.1-SNAPSHOT.jar`).**

![Maven package](captures/01-maven-package.png)

> **Remarque :** Docker Desktop n'était pas démarré sur ce poste lors de la génération. Les étapes `docker build` / `docker run` et la comparaison de tailles (`1.0` vs `2.0`) nécessitent Docker Desktop actif.

## Captures GitHub réelles

**Figure 02 — Page principale du dépôt GitHub.**

![Dépôt GitHub Lab 11](captures/02-github-repo.png)

