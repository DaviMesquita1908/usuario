# API de Usuários

## Sobre o Projeto

Esta API é responsável pelo gerenciamento de usuários dentro do sistema de agendamento de tarefas. Desenvolvida com Java e Spring Boot, realiza a gestão dos dados dos usuários e utiliza PostgreSQL para persistência das informações.

A aplicação utiliza Spring Data JPA para comunicação com o banco de dados e Spring Security com autenticação baseada em JWT para implementar mecanismos de segurança.

```mermaid
flowchart TD
    A[Cliente / Frontend] --> B[BFF]

    B --> C[API de Usuários]
    B --> D[API de Agendamento de Tarefas]
    B --> E[API de Notificações]

    C --> F[(PostgreSQL)]
    D --> G[(MongoDB)]
    E --> H[Envio de E-mails]
```

## Tecnologias Utilizadas

- Java
- Spring Boot
- Spring Web
- Spring Security
- Spring Data JPA
- JWT
- PostgreSQL

## Arquitetura e Repositórios Relacionados

Esta aplicação integra uma solução backend composta por três APIs independentes e uma aplicação BFF (Backend for Frontend), responsável por intermediar a comunicação entre o cliente e os serviços.

- **API de Usuários:** responsável pelo gerenciamento de usuários.
- **API de Agendamento de Tarefas:** responsável pela criação e gerenciamento de tarefas.
- **API de Notificações:** responsável pelo envio de notificações por e-mail.
- **BFF:** centraliza e intermedeia a comunicação entre o cliente e os serviços.

### Outros repositórios do sistema

- [API de Agendamento de Tarefas](https://github.com/DaviMesquita1908/agendador-tarefas)
- [API de Notificações](https://github.com/DaviMesquita1908/notificacao)
- [BFF do Agendador](https://github.com/DaviMesquita1908/bff-agendador-tarefas)

**Repositório principal:** [API de Usuários](https://github.com/DaviMesquita1908/usuario)
