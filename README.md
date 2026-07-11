# DSMovie — Testes de API com RestAssured

Projeto de testes de API do desafio **DSMovie** (DevSuperior), implementado com [RestAssured](https://rest-assured.io/) e JUnit 5.

O DSMovie é um projeto de filmes e avaliações de filmes:

- A visualização dos dados dos filmes é **pública** (não necessita login);
- As alterações de filmes (inserir, atualizar, deletar) são permitidas apenas para usuários **ADMIN**;
- As avaliações (scores) podem ser registradas por qualquer usuário logado (**CLIENT** ou **ADMIN**);
- Ao registrar uma nota, o sistema recalcula a média das notas do filme (`score`) e a contagem de votos (`count`).

Este repositório contém **apenas os testes de API**, que rodam contra a aplicação DSMovie em execução localmente.

## Testes implementados

### `MovieControllerRA`

| Teste | Cenário | Resultado esperado |
|---|---|---|
| `findAllShouldReturnOkWhenMovieNoArgumentsGiven` | `GET /movies` sem parâmetros | `200 OK` com listagem paginada |
| `findAllShouldReturnPagedMoviesWhenMovieTitleParamIsNotEmpty` | `GET /movies?title=...` | `200 OK` com filmes filtrados pelo título |
| `findByIdShouldReturnMovieWhenIdExists` | `GET /movies/{id}` com id existente | `200 OK` com os dados do filme |
| `findByIdShouldReturnNotFoundWhenIdDoesNotExist` | `GET /movies/{id}` com id inexistente | `404 Not Found` |
| `insertShouldReturnUnprocessableEntityWhenAdminLoggedAndBlankTitle` | `POST /movies` como ADMIN com título em branco | `422 Unprocessable Entity` |
| `insertShouldReturnForbiddenWhenClientLogged` | `POST /movies` como CLIENT | `403 Forbidden` |
| `insertShouldReturnUnauthorizedWhenInvalidToken` | `POST /movies` com token inválido | `401 Unauthorized` |

### `ScoreControllerRA`

| Teste | Cenário | Resultado esperado |
|---|---|---|
| `saveScoreShouldReturnNotFoundWhenMovieIdDoesNotExist` | `PUT /scores` com `movieId` inexistente | `404 Not Found` |
| `saveScoreShouldReturnUnprocessableEntityWhenMissingMovieId` | `PUT /scores` sem `movieId` | `422 Unprocessable Entity` |
| `saveScoreShouldReturnUnprocessableEntityWhenScoreIsLessThanZero` | `PUT /scores` com `score` negativo | `422 Unprocessable Entity` |

## Pré-requisitos

- **JDK 25** (versão definida no `pom.xml`)
- **Maven 3.9+**
- **Aplicação DSMovie rodando em `http://localhost:8080`** com os dados de seed padrão

### Usuários de teste (seed)

| Usuário | Senha | Perfil |
|---|---|---|
| `maria@gmail.com` | `123456` | CLIENT, **ADMIN** |
| `alex@gmail.com` | `123456` | CLIENT |

A autenticação usa OAuth2 (password grant) com as credenciais de client `myclientid` / `myclientsecret` — ver `TokenUtil`.

## Como rodar os testes

Com a aplicação DSMovie no ar em `localhost:8080`:

```bash
mvn test -Dtest=MovieControllerRA,ScoreControllerRA
```

> **Nota:** o parâmetro `-Dtest=...` é necessário porque o Surefire, por padrão, só executa classes com sufixo `*Test`/`*Tests`. Na IDE (IntelliJ/Eclipse), as classes podem ser executadas diretamente.

Se o seu `JAVA_HOME` apontar para um JDK anterior ao 25, defina-o antes de rodar (exemplo no PowerShell):

```powershell
$env:JAVA_HOME = "C:\Users\Samuel\.jdks\ms-25.0.3"
mvn test "-Dtest=MovieControllerRA,ScoreControllerRA"
```

## Observações técnicas

- Os corpos das requisições são montados com `Map` + `JSONObject` (json-simple) e enviados como `String` via `.body(newMovie.toJSONString())`. Isso evita a serialização automática do RestAssured, que exige Jackson 2 no classpath (o projeto usa Spring Boot 4, que traz Jackson 3, não detectado pelo RestAssured 5.5).
- Os testes são somente de leitura ou de cenários de erro — nenhum deles altera os dados da aplicação quando passam.

## Tecnologias

- Java 25
- Spring Boot 4
- RestAssured 5.5
- JUnit 5
- Hamcrest
