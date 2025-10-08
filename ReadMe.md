# Fiap Imobiliária – Sistema .NET + Oracle

## Integrante
- Felipe Masera Terra de Almeida – RM 99405

## Descrição
Aplicação desenvolvida em .NET 8 com três projetos:
- Fiap.Api: API REST com autenticação JWT e CRUD de Clientes, Produtos, Imóveis e Visitas.
- Fiap.Data: Camada de dados com Entity Framework Core e conexão Oracle.
- Fiap.Mvc: Aplicação MVC que consome a API.

## Requisitos
- Visual Studio 2022 ou VS Code com .NET 8 SDK
- Oracle Database (FIAP)
- SQL Developer para testes

## Conexão Oracle
- User: RM99405  
- Password: 290104  
- Host: oracle.fiap.com.br  
- Port: 1521  
- Service Name: orcl  

## Como executar
1. Restaurar pacotes:
   ```powershell
   dotnet restore
