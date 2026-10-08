# 🧙 Gerador de NPCs para RPG - API REST

Uma API REST desenvolvida em **Java** utilizando **Spring Boot** para geração automática de NPCs (Non-Player Characters) para jogos de RPG.

O projeto foi desenvolvido com o objetivo de praticar conceitos de desenvolvimento Back-end utilizando arquitetura MVC, persistência de dados com PostgreSQL, autenticação com Spring Security e documentação da API com Swagger.

---

# 📖 Sobre o projeto

A API permite gerar NPCs de forma automática utilizando um sistema de composição de nomes baseado em **prefixos** e **sufixos** armazenados em banco de dados.

Cada NPC possui características próprias, como:

- Nome
- Raça
- Classe
- Personalidade
- Ocupação

Todos os NPCs gerados ficam registrados no banco de dados, podendo ser consultados posteriormente.

---

# 🚀 Tecnologias utilizadas

- Java 21
- Spring Boot
- Spring Web
- Spring Data JPA
- Spring Security
- PostgreSQL
- Swagger/OpenAPI
- Maven
- Lombok

---

# 🏗 Arquitetura

O projeto segue a arquitetura **MVC (Model-View-Controller)**.

```text
Controller
    ↓
Service
    ↓
Repository
    ↓
PostgreSQL
```

Além da arquitetura MVC, foram utilizados DTOs para comunicação entre cliente e servidor.

---

# 📂 Estrutura do projeto

```text
src
└── main
    ├── controller
    │
    ├── dto
    │
    ├── model
    │
    ├── repository
    │
    ├── security
    │
    ├── service
    │
    └── config
```

---

# 📌 Funcionalidades

- Cadastro de usuários
- Login
- Autenticação utilizando Spring Security
- Geração automática de NPCs
- Consulta de NPC por ID
- Listagem de NPCs
- Persistência dos NPCs no banco
- Geração de nomes baseada em prefixos e sufixos

---

# 🎲 Como funciona a geração dos nomes

Ao gerar um NPC, a API consulta o banco de dados buscando:

- Prefixos
- Sufixos

Compatíveis com a raça selecionada.

Exemplo:

```text
Prefixo: Aer
Sufixo: dor

Resultado:

Aerdor
```

Como os prefixos e sufixos ficam armazenados no banco de dados, é possível adicionar novos nomes sem alterar o código da aplicação.

---

# 🗄 Banco de Dados

O banco foi modelado para permitir fácil expansão da aplicação.

Principais tabelas:

## users

Armazena os usuários cadastrados.

Campos:

- id
- username
- email
- password

---

## npc

Armazena todos os NPCs gerados.

Campos:

- id
- name
- race
- rpgClass
- personality
- occupation

---

## name_part

Armazena os prefixos e sufixos.

Campos:

- id
- value
- race
- type

Onde:

```text
type

PREFIX
SUFFIX
```

---

# 🔒 Segurança

A API utiliza Spring Security.

Fluxo:

```text
Cadastro
        ↓
Login
        ↓
Autenticação
        ↓
Acesso aos endpoints protegidos
```

Os endpoints públicos são apenas os responsáveis pelo cadastro e autenticação.

Todos os endpoints relacionados aos NPCs exigem autenticação.

---

# 📦 Endpoints

## Autenticação

### Cadastro

```http
POST /auth/register
```

Body

```json
{
    "username": "Artur",
    "email": "artur@email.com",
    "password": "123456"
}
```

---

### Login

```http
POST /auth/login
```

Body

```json
{
    "email": "artur@email.com",
    "password": "123456"
}
```

---

## NPC

### Gerar NPC

```http
POST /npc/generate
```

Body

```json
{
    "race":"ELF",
    "rpgClass":"MAGE",
    "personality":"WISE",
    "occupation":"MERCHANT"
}
```

Caso algum campo não seja informado, a API pode gerar automaticamente os atributos restantes.

---

### Buscar NPC por ID

```http
GET /npc/{id}
```

---

### Listar NPCs

```http
GET /npc/allnpcs
```

---

# 📤 Exemplo de resposta

```json
{
    "id": 1,
    "name": "Aerdor",
    "race": "ELF",
    "rpgClass": "MAGE",
    "personality": "WISE",
    "occupation": "MERCHANT"
}
```

---

# 📑 DTOs

A aplicação utiliza DTOs para separar a camada de persistência da camada de comunicação.

### Request DTO

Responsável pelos dados enviados pelo cliente.

Exemplo:

```java
NpcRequestDTO
```

---

### Response DTO

Responsável pelos dados retornados pela API.

Exemplo:

```java
NpcResponseDTO
```

---

# 📚 Documentação

A documentação da API foi desenvolvida utilizando Swagger/OpenAPI.

Após iniciar a aplicação:

```text
http://localhost:8080/swagger-ui/index.html
```

---

# ⚙ Como executar o projeto

## 1 Clonar o projeto

```bash
git clone https://github.com/SEU-USUARIO/gerador-nomes-rpg.git
```

---

## 2 Entrar na pasta

```bash
cd gerador-nomes-rpg
```

---

## 3 Criar o banco PostgreSQL

Exemplo:

```sql
CREATE DATABASE gerador_nomes_rpg;
```

---

## 4 Configurar o application.properties

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/gerador_nomes_rpg
spring.datasource.username=postgres
spring.datasource.password=sua_senha

spring.jpa.hibernate.ddl-auto=update

spring.jpa.show-sql=true
```

---

## 5 Executar

```bash
mvn spring-boot:run
```

ou execute a classe principal pelo IntelliJ.

---

# 🧪 Testes

Os endpoints podem ser testados utilizando:

- Swagger UI
- Postman
- Insomnia

---

# 💡 Objetivos do projeto

Este projeto foi desenvolvido para colocar em prática conhecimentos em:

- Programação Orientada a Objetos
- Java
- Spring Boot
- Spring MVC
- Spring Security
- Spring Data JPA
- PostgreSQL
- APIs REST
- DTOs
- Arquitetura MVC
- Persistência de Dados
- Boas práticas de desenvolvimento

---

# 👨‍💻 Desenvolvedores

Projeto desenvolvido por:

- Artur Peres dos Santos
- Jonatham Araujo

---

# 📄 Licença

Este projeto foi desenvolvido para fins acadêmicos e de aprendizado.
