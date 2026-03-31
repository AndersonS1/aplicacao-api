# API de Usuários - Spring Boot

## Sobre o projeto

API REST desenvolvida com Spring Boot para gerenciamento de usuários, contendo operações completas de CRUD.

## Objetivo

Projeto criado para praticar desenvolvimento backend com Java e demonstrar conhecimentos em arquitetura em camadas.

## Tecnologias

* Java 17+
* Spring Boot
* Spring Data JPA
* H2 Database
* Maven

## Como executar

```bash
mvn spring-boot:run
```

## 🔗 Endpoints

| Método | Endpoint    | Descrição            |
| ------ | ----------- | -------------------- |
| GET    | /users      | Lista todos usuários |
| GET    | /users/{id} | Busca usuário por ID |
| POST   | /users      | Cria novo usuário    |
| PUT    | /users/{id} | Atualiza usuário     |
| DELETE | /users/{id} | Remove usuário       |



## Banco de dados (H2)

 H2 (em memória)

A aplicação utiliza banco em memória H2.

Para acessar o console:

http://localhost:8080/h2-console

Configuração:
- JDBC URL: jdbc:h2:mem:testdb
- User: sa
- Password: (em branco)
