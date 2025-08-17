# Cadastro de Usuários API

Uma API RESTful simples, desenvolvida em Java com Spring Boot, para gerenciar o cadastro de usuários, permitindo operações de Criar, Ler, Atualizar e Deletar (CRUD).

## ✨ Features

-   ✅ **Criar** um novo usuário (nome, email, senha).
-   ✅ **Listar** todos os usuários cadastrados.
-   ✅ **Buscar** um usuário específico por ID.
-   ✅ **Atualizar** os dados de um usuário existente.
-   ✅ **Deletar** um usuário.

## 🚀 Tecnologias Utilizadas

-   **Java 17**
-   **Spring Boot 3**
-   **Spring Data JPA**
-   **Maven/Gradle**
-   **Lombok**
-   **H2 Database** (Banco de dados em memória para desenvolvimento)

## ⚙️ Como Executar o Projeto

1.  **Clone o repositório:**
    ```bash
    git clone <URL-DO-SEU-REPOSITORIO>
    ```

2.  **Navegue até o diretório do projeto:**
    ```bash
    cd cadastro-usuario
    ```

3.  **Execute a aplicação:**
    -   Se estiver usando o Gradle Wrapper (recomendado):
        ```bash
        ./gradlew bootRun
        ```
    -   Se estiver usando o Maven Wrapper:
        ```bash
        ./mvnw spring-boot:run
        ```

4.  A API estará disponível em `http://localhost:8080`.

## Endpoints da API

A seguir estão os endpoints disponíveis na aplicação.

| Método HTTP | Endpoint        | Descrição                  | Corpo da Requisição (Exemplo)                                    |
| :---------- | :-------------- | :------------------------- | :--------------------------------------------------------------- |
| `POST`      | `/users`        | Cria um novo usuário.      | `{"nome": "John Doe", "email": "john.doe@example.com", "senha": "123456"}` |
| `GET`       | `/users`        | Lista todos os usuários.   | N/A                                                              |
| `GET`       | `/users/{id}`   | Busca um usuário por ID.   | N/A                                                              |
| `PUT`       | `/users/{id}`   | Atualiza um usuário.       | `{"nome": "John Updated", "email": "john.doe@example.com", "senha": "654321"}` |
| `DELETE`    | `/users/{id}`   | Deleta um usuário.         | N/A                                                              |

## 🧪 Como Testar a API

Você pode usar ferramentas como [Postman](https://www.postman.com/), [Insomnia](https://insomnia.rest/) ou `curl` para testar os endpoints.

#### Criar Usuário

```bash
curl -X POST http://localhost:8080/users \
-H "Content-Type: application/json" \
-d '{"nome": "Seu Nome", "email": "seuemail@example.com", "senha": "sua_senha"}'