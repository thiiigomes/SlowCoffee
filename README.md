# ☕ Slow Coffee — Sistema de Gestão para Cafeteria

Sistema de gerenciamento desenvolvido como projeto acadêmico do curso de Análise e Desenvolvimento de Sistemas (PIM IV), com foco na organização e otimização das operações de uma cafeteria.

A plataforma permite administrar produtos, clientes, pedidos, estoque e indicadores, centralizando informações e facilitando o acompanhamento das atividades do negócio.

## 🎯 Objetivo do projeto

Desenvolver uma solução tecnológica para auxiliar na gestão de uma cafeteria, oferecendo maior controle operacional, organização das informações e apoio à tomada de decisões.

## 🚀 Funcionalidades

- **Dashboard administrativo:** visualização de indicadores e informações operacionais.
- **Gestão de produtos:** cadastro e gerenciamento de produtos.
- **Gestão de clientes:** cadastro e manutenção de clientes.
- **Controle de pedidos:** criação, acompanhamento e cancelamento de pedidos.
- **Controle de estoque:** validação de disponibilidade e atualização de quantidades.
- **Relatórios e indicadores:** acompanhamento de informações relevantes para a gestão.
- **API REST:** disponibilização de serviços para integração entre aplicações.
- **Documentação da API:** integração com Swagger.
- **Aplicação mobile:** estrutura complementar desenvolvida com React Native e Expo.

## 🛠️ Tecnologias utilizadas

### Backend
- C#
- .NET 8
- ASP.NET Core MVC
- Entity Framework Core
- ASP.NET Core Web API

### Banco de dados
- MySQL 8.0
- Pomelo Entity Framework Core Provider

### Frontend
- HTML5
- CSS3
- Bootstrap
- JavaScript

### Aplicação mobile
- React Native
- Expo

### Testes e ferramentas
- xUnit
- Swagger
- Git
- GitHub
- Visual Studio

## 🏗️ Arquitetura

O projeto foi organizado em camadas, buscando separar responsabilidades e facilitar a manutenção e evolução do sistema.

- **Domain:** entidades e regras de negócio.
- **Application:** serviços e lógica de aplicação.
- **Infrastructure:** persistência e acesso ao banco de dados.
- **Web:** interface administrativa e funcionalidades web.
- **API:** endpoints e serviços de integração.

## 📊 Regras de negócio

- Apenas clientes ativos podem realizar pedidos.
- Apenas produtos ativos podem ser adicionados aos pedidos.
- A quantidade dos itens deve ser maior que zero.
- O sistema valida a disponibilidade de estoque.
- O cancelamento de pedidos pode restaurar o estoque conforme as regras estabelecidas.
- Pedidos cancelados não são considerados no faturamento do dashboard.

## 🧪 Testes

O projeto conta com testes automatizados utilizando xUnit.

**Resultado da validação registrada:**
- 3 testes aprovados.
- 0 testes reprovados.

## 💻 Como executar o projeto

### Pré-requisitos

- .NET SDK 8
- MySQL Server 8.0
- Visual Studio ou Visual Studio Code
- Git

### 1. Clonar o repositório

```bash
git clone https://github.com/thiiigomes/SlowCoffee.git
```

### 2. Acessar a pasta do projeto

```bash
cd SlowCoffee
```

### 3. Restaurar as dependências

```bash
dotnet restore
```

### 4. Configurar o banco de dados

Configure a conexão com o MySQL no arquivo de configuração da aplicação, utilizando os parâmetros do seu ambiente local.

### 5. Atualizar o banco de dados

Execute as migrations do Entity Framework Core conforme a configuração dos projetos da solução.

### 6. Executar a aplicação

Acesse a pasta do projeto Web, onde está localizado o arquivo `.csproj`, e execute:

```bash
dotnet run
```

## 👥 Integrantes

- Lucas Henrique Ranolphi Pires
- Jorge Conrado Kerssner Neto
- Thiago Gomes Magalhães
- Gabriel Carnovalle de Araújo
- Gabriel Souza Farias

## 📌 Considerações finais

O Slow Coffee representa a aplicação prática de conhecimentos de desenvolvimento de software, modelagem de dados, arquitetura de sistemas, integração de aplicações e testes automatizados.

O projeto foi desenvolvido com foco em organização, manutenção e evolução tecnológica, integrando diferentes recursos para atender às necessidades de gerenciamento de uma cafeteria.

---

<div align="center">

**Slow Coffee — Tecnologia e organização para uma gestão mais eficiente.**

Desenvolvido como Projeto Integrado Multidisciplinar — PIM IV.

</div>
