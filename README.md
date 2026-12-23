# SGAL — Sistema de Gestão Acadêmica e Laboratórios

## Sobre o projeto

O SGAL (Sistema de Gestão Acadêmica e Laboratórios) é um projeto de desenvolvimento de software voltado à gestão de atividades acadêmicas e administrativas, com foco no gerenciamento de cursos, turmas, professores, estudantes, disciplinas e laboratórios.

O sistema está sendo desenvolvido como uma aplicação web, com arquitetura cliente-servidor.

## Objetivo

Desenvolver uma solução centralizada para apoiar os processos de gestão acadêmica e de laboratórios, buscando melhorar a organização das informações, facilitar o acesso aos dados e otimizar as atividades administrativas e acadêmicas.

## Tecnologias utilizadas

### Backend
- Java 25
- Maven

### Ferramentas de desenvolvimento
- Git
- GitHub
- Visual Studio Code

### Tecnologias previstas
- Spring Boot
- Spring Data JPA
- Spring Security
- PostgreSQL
- React

## Estrutura do projeto

O repositório está organizado para separar os componentes da aplicação.

```text
sgal/
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── br/
│   │   │   │       └── edu/
│   │   │   │           └── sgal/
│   │   │   │               └── Main.java
│   │   │   └── resources/
│   │   └── test/
│   │       └── java/
│   └── pom.xml
├── .gitignore
└── README.md
```

## Pré-requisitos

Para desenvolver e executar o backend, é necessário ter instalado:

- JDK 25;
- Apache Maven 3.9 ou superior;
- Git.

Para verificar as instalações:

```bash
java --version
mvn --version
git --version
```

## Como executar

1. Clone o repositório:

```bash
git clone https://github.com/danielregisfc/sgal.git
```

2. Acesse o diretório do backend:

```bash
cd sgal/backend
```

3. Compile o projeto:

```bash
mvn clean compile
```

4. Execute a aplicação:

```bash
java -cp target/classes br.edu.sgal.Main
```

## Status do projeto

**Em desenvolvimento.**

Atualmente, o projeto contempla a estrutura inicial do repositório, a configuração do ambiente Java com Maven e a implementação da classe principal do backend.

As próximas etapas incluem a configuração do Spring Boot, a implementação da API REST, a integração com o banco de dados e o desenvolvimento dos módulos acadêmicos e administrativos.

--