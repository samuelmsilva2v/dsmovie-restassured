# DSMovie — Testes de API com RestAssured
[🇺🇸 Read in English](#dsmovie--api-tests-with-restassured)

Testes de API do desafio **DSMovie** (DevSuperior) com [RestAssured](https://rest-assured.io/) e JUnit 5. Este repositório contém **só os testes** — roda contra a aplicação DSMovie em execução localmente. Consulta de filmes é pública; inserir/editar/deletar exige ADMIN; avaliar (score) exige qualquer usuário logado.

## Tecnologias
Java 25, Spring Boot 4.0.6, RestAssured 5.5.0, JUnit 5, Hamcrest

## Pré-requisitos
Aplicação DSMovie rodando em `http://localhost:8080` com os dados de seed padrão.

| Usuário | Senha | Perfil |
|---|---|---|
| maria@gmail.com | 123456 | CLIENT, ADMIN |
| alex@gmail.com | 123456 | CLIENT |

## Como executar
```bash
mvn test -Dtest=MovieControllerRA,ScoreControllerRA
```
O `-Dtest` é necessário porque o Surefire só roda classes `*Test`/`*Tests` por padrão.

## O que é testado
`MovieControllerRA`: listagem (com e sem filtro por título), busca por ID (existente/inexistente), inserção (título em branco, cliente proibido, token inválido). `ScoreControllerRA`: avaliação com filme inexistente, sem `movieId`, com `score` negativo.

## Nota técnica
As requisições são montadas com `JSONObject` (json-simple) e enviadas como `String`, porque o RestAssured 5.5 não detecta o Jackson 3 (usado pelo Spring Boot 4) para serialização automática.

---

# DSMovie — API Tests with RestAssured
[🇧🇷 Leia em Português](#dsmovie--testes-de-api-com-restassured)

API tests for the **DSMovie** challenge (DevSuperior) using [RestAssured](https://rest-assured.io/) and JUnit 5. This repository contains **only the tests** — it runs against a locally running DSMovie instance. Browsing movies is public; inserting/editing/deleting requires ADMIN; rating (score) requires any logged-in user.

## Technologies
Java 25, Spring Boot 4.0.6, RestAssured 5.5.0, JUnit 5, Hamcrest

## Prerequisites
DSMovie application running at `http://localhost:8080` with the default seed data.

| User | Password | Role |
|---|---|---|
| maria@gmail.com | 123456 | CLIENT, ADMIN |
| alex@gmail.com | 123456 | CLIENT |

## How to run
```bash
mvn test -Dtest=MovieControllerRA,ScoreControllerRA
```
The `-Dtest` flag is needed because Surefire only runs `*Test`/`*Tests` classes by default.

## What's tested
`MovieControllerRA`: listing (with and without title filter), search by ID (existing/non-existing), insertion (blank title, forbidden for client, invalid token). `ScoreControllerRA`: rating with non-existing movie, missing `movieId`, negative `score`.

## Technical note
Request bodies are built with `JSONObject` (json-simple) and sent as `String`, because RestAssured 5.5 doesn't detect Jackson 3 (used by Spring Boot 4) for automatic serialization.
