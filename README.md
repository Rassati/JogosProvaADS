# API de jogos · Prova de ADS (Senac)

API REST em **Java 17 + Spring Boot** para cadastrar e consultar jogos. Os dados ficam em memória e somem quando a aplicação é encerrada.

## Rotas

| Método | Rota | O que faz |
| --- | --- | --- |
| `GET` | `/jogos/{id}` | Busca um jogo. Devolve `404` se não existir. |
| `POST` | `/jogos` | Cadastra um jogo. Devolve `201` com o endereço do novo registro. |

O cadastro valida título (até 100 caracteres), ano de lançamento (a partir de 1950) e plataforma (até 50 caracteres).

## Como rodar

Com JDK 17 ou mais recente e Maven instalados:

```sh
mvn spring-boot:run
```

A página inicial abre em <http://localhost:8080>.
