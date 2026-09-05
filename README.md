# DSMovie — Testes de API com RestAssured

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
