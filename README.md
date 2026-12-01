# NixCore — Controle Financeiro Pessoal

Sistema web de controle financeiro pessoal desenvolvido para auxiliar na organização e no acompanhamento das finanças.

## Objetivo

O NixCore tem como objetivo facilitar o controle financeiro pessoal, permitindo o gerenciamento de categorias e o registro de receitas e despesas.

## Tecnologias utilizadas

- C#
- .NET 10
- ASP.NET Core MVC
- Entity Framework Core
- SQLite
- HTML
- CSS
- Bootstrap
- JavaScript

## Funcionalidades

- Cadastro e gerenciamento de categorias.
- Organização de categorias por tipo.
- Registro de lançamentos financeiros.
- Associação de lançamentos às categorias.
- Validação de informações.
- Armazenamento local utilizando SQLite.

## Arquitetura

O projeto utiliza o padrão MVC (Model-View-Controller), com separação de responsabilidades.

- **Models:** representação das entidades.
- **Views:** interfaces da aplicação.
- **Controllers:** controle das requisições.
- **Services:** regras e operações da aplicação.
- **Interfaces:** contratos dos serviços.
- **Data:** contexto do banco de dados.
- **Migrations:** histórico de alterações da estrutura do banco.

## Como executar

### Pré-requisitos

- .NET 10 SDK
- Visual Studio ou Visual Studio Code

### Clonar o projeto

```bash
git clone https://github.com/Emanuelle-Julio/NixCore.git
```

### Acessar a pasta

```bash
cd NixCore
```

### Restaurar dependências

```bash
dotnet restore
```

### Criar a estrutura do banco

```bash
dotnet ef database update
```

### Executar

```bash
dotnet run
```

O banco SQLite será armazenado localmente na pasta `App_Data`.

## Autoria

Desenvolvido por **Emanuelle Julio**.

Projeto acadêmico desenvolvido para aplicação prática de conhecimentos em desenvolvimento de sistemas.

---

**NixCore — Organização, controle e clareza para suas finanças.**
