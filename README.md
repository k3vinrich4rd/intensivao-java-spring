# Intensivão Java Spring (DSList)
> 📘 Repositório de estudo · Intensivão Java Spring · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

## O que pratiquei aqui
- API de jogos e listas (`Game`, `GameList`, `Belonging` com chave composta `BelongingPK`)
- Camadas controller → service → repository com `GameMinDto`
- Perfis: `test` (H2 com `import.sql`) por padrão, escolhido por `APP_PROFILE`; CORS configurável por `CORS_ORIGINS`

## Stack
- Java 17 · Spring Boot 3.5.4 · Spring Data JPA · H2 e PostgreSQL · Maven

## Como rodar
```bash
./mvnw spring-boot:run
```
O perfil padrão é `test` (H2 em memória, sem instalar nada); para outro perfil defina `APP_PROFILE`.

## Por onde começar a ler
- [`src/main/java/com/devsuperior/dslist/controllers/GameController.java`](src/main/java/com/devsuperior/dslist/controllers/GameController.java) — endpoints
- [`src/main/java/com/devsuperior/dslist/entities/BelongingPK.java`](src/main/java/com/devsuperior/dslist/entities/BelongingPK.java) — chave composta
- [`src/main/java/com/devsuperior/dslist/services/GameService.java`](src/main/java/com/devsuperior/dslist/services/GameService.java) — regras

## O que eu faria diferente hoje
- Testes com `@WebMvcTest` e Testcontainers (PostgreSQL), e migrations com Flyway.
- Tratar erros com `@RestControllerAdvice`.
