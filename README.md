# API REST - Baozi Store

API para controlar clientes, produtos e pedidos de uma loja de pão chinês.

## Tecnologias
Java 25, Spring Boot 4.2.0, Spring Data JPA, MySQL 8.4 e Maven.

## Endpoints
Os recursos são `/clientes`, `/produtos` e `/pedidos`. Cada um possui:

| Método | Caminho | Função |
|---|---|---|
| POST | /recurso | Criar |
| GET | /recurso | Listar todos |
| GET | /recurso/{id} | Consultar por ID |
| DELETE | /recurso/{id} | Apagar |

## Como rodar
1. No MySQL, crie o banco: `CREATE DATABASE baozi_store;`
2. Defina a variável de ambiente `DB_PASSWORD` com a senha do MySQL. O usuário configurado é `root`.
3. No Eclipse, importe como projeto Maven.
4. Execute a classe `BaoziStoreApplication`.
5. A API fica disponível em `http://localhost:8080`.