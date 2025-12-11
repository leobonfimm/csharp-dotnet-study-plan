# 🎯 Plano de Estudos: C# / .NET

> **Objetivo**: Transição/expansão de carreira de JavaScript/TypeScript para C# e ecossistema .NET  
> **Duração total**: ~12-14 semanas (~3 meses)  
> **Dedicação sugerida**: 1-2h por dia durante a semana + 3-4h nos finais de semana

---

## 📋 Pré-requisitos

✅ Lógica de programação (já possui)  
✅ Algoritmos e estruturas de dados (já possui)  
⚠️ Paradigmas de programação (revisar)

---

## 📅 Cronograma

### **Fase 1: Fundamentos + Sintaxe** (1-2 semanas)

**Objetivo**: Relembrar sintaxe e traduzir conhecimento JS/TS para C#

#### Conteúdo:

- [ ] Tipos básicos (int, string, bool, var, dynamic)
- [ ] Null safety (`?`, `??`, `?.`)
- [ ] Coleções (List, Dictionary, Arrays)
- [ ] LINQ básico (Select, Where, First, Any, All)
- [ ] Comparações JS/TS → C#:
  - Arrow functions → Lambdas
  - Promises/async-await → Task/async-await
  - Modules → Namespaces
  - Interfaces/Types → Interfaces/Classes

#### Prática:

- [ ] Resolver 10-15 problemas no LeetCode/HackerRank em C# (easy/medium)
- [ ] Criar um conversor de snippets JS → C# (pelo menos 5 exemplos)

#### Recursos:

- [Documentação oficial C#](https://learn.microsoft.com/pt-br/dotnet/csharp/)
- [C# Yellow Book](https://www.robmiles.com/c-yellow-book) (gratuito)
- [LINQ 101 Samples](https://learn.microsoft.com/en-us/samples/dotnet/try-samples/101-linq-samples/)

---

### **Fase 2: Paradigmas de Programação** (2-3 semanas)

**Objetivo**: Dominar os paradigmas fundamentais aplicados em C#

#### 3.1 Programação Procedural

- [ ] Métodos estáticos e fluxo sequencial
- [ ] Quando usar (utilitários, helpers)
- [ ] Organização de código procedural

#### 3.2 Programação Funcional

- [ ] LINQ avançado (Aggregate, GroupBy, Join, SelectMany)
- [ ] Funções de alta ordem (Func<>, Action<>, Predicate<>)
- [ ] Imutabilidade (records, readonly, init)
- [ ] Expressões lambda complexas

#### 3.3 Programação Orientada a Objetos

- [ ] **Abstração**: Classes abstratas vs Interfaces
- [ ] **Herança**: Quando usar e quando evitar (composition over inheritance)
- [ ] **Polimorfismo**: Override, virtual, interface implementation
- [ ] **Encapsulamento**: Properties, getters/setters, access modifiers
- [ ] **SOLID Principles**:
  - Single Responsibility Principle (SRP)
  - Open/Closed Principle (OCP)
  - Liskov Substitution Principle (LSP)
  - Interface Segregation Principle (ISP)
  - Dependency Inversion Principle (DIP)

#### Prática:

- [ ] Programa CLI simples procedural (calculadora, conversor de unidades)
- [ ] Refatorar código procedural usando LINQ e funções puras
- [ ] Modelar sistema OOP (e-commerce, biblioteca, etc):
  - Implementar classes, interfaces, herança
  - Aplicar pelo menos 3 princípios SOLID
  - Documentar decisões arquiteturais

#### Recursos:

- [SOLID Principles in C#](https://www.pluralsight.com/courses/csharp-solid-principles)
- [Refactoring Guru - Design Patterns](https://refactoring.guru/design-patterns)

---

### **Fase 3: . NET Core / ASP.NET Core** (3-4 semanas)

**Objetivo**: Construir APIs REST (skill mais demandada no mercado)

#### Conteúdo:

**Básico de .NET**

- [ ] . NET CLI (dotnet new, dotnet run, dotnet build, dotnet test)
- [ ] Estrutura de projetos (.csproj, solution)
- [ ] NuGet (gerenciador de pacotes)
- [ ] Configuração (appsettings.json, environment variables)

**ASP.NET Core Web API**

- [ ] Controllers, Actions, Routing
- [ ] Dependency Injection (DI) nativo
- [ ] Middleware pipeline
- [ ] Model Binding e Validação (Data Annotations, FluentValidation)
- [ ] Exception Handling global
- [ ] DTOs e AutoMapper
- [ ] Autenticação JWT (básica)

**Entity Framework Core (ORM)**

- [ ] Code First vs Database First
- [ ] Migrations (Add, Update, Rollback)
- [ ] DbContext, DbSet
- [ ] Relacionamentos (1:1, 1:N, N:N)
- [ ] Queries eficientes (Include, ThenInclude, AsNoTracking)
- [ ] Seeding de dados

#### Prática:

- [ ] Criar API REST completa com:
  - CRUD de 2-3 entidades relacionadas
  - Validações robustas
  - Tratamento de erros global
  - Autenticação JWT
  - Paginação e filtros
- [ ] Conectar com PostgreSQL ou SQL Server
- [ ] Documentar API com Swagger/OpenAPI

#### Recursos:

- [ASP.NET Core Tutorial](https://learn.microsoft.com/pt-br/aspnet/core/tutorials/first-web-api)
- [Entity Framework Core Docs](https://learn.microsoft.com/pt-br/ef/core/)
- [JWT Authentication Tutorial](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/)

---

### **Fase 4: Conceitos Avançados + Arquitetura** (3-4 semanas)

**Objetivo**: Preparação para vagas sênior e empresas enterprise

#### Conteúdo:

**Padrões de Projeto**

- [ ] Repository Pattern
- [ ] Unit of Work
- [ ] Factory, Builder, Singleton
- [ ] Strategy, Observer (contextualizados)

**Arquitetura**

- [ ] Layered Architecture (Controller → Service → Repository → Data)
- [ ] Clean Architecture (conceitos e estrutura)
- [ ] CQRS (Command Query Responsibility Segregation) - conceito
- [ ] Domain-Driven Design (DDD) - básico

**Testes**

- [ ] xUnit (framework de testes)
- [ ] Mocking com Moq
- [ ] Testes unitários (Services, Domain)
- [ ] Testes de integração (API endpoints)
- [ ] Cobertura de código

**Performance e Boas Práticas**

- [ ] Async/await corretamente (evitar deadlocks)
- [ ] Memory management (IDisposable, using statements)
- [ ] Caching (MemoryCache, Distributed Cache)
- [ ] Response Compression
- [ ] Rate Limiting

#### Prática:

- [ ] Refatorar API aplicando:
  - Repository Pattern + Unit of Work
  - Clean Architecture (separação em camadas)
  - Testes unitários (mínimo 70% cobertura)
  - Testes de integração dos endpoints principais
- [ ] Implementar cache em endpoints críticos
- [ ] Adicionar logging estruturado (Serilog)

#### Recursos:

- [Clean Architecture](https://github.com/jasontaylordev/CleanArchitecture) (template de referência)
- [xUnit Documentation](https://xunit.net/)
- [Moq Quickstart](https://github.com/moq/moq4/wiki/Quickstart)

---

### **Fase 5: Ecossistema e Deploy** (2 semanas)

**Objetivo**: Colocar aplicação no ar e entender CI/CD

#### Conteúdo:

- [ ] **Azure Basics**:
  - Azure Portal navegação
  - App Service
  - Azure SQL Database
  - Application Insights (monitoring)
- [ ] **Docker**:
  - Dockerfile para . NET
  - Docker Compose (API + Database)
  - Multi-stage builds
- [ ] **CI/CD**:
  - GitHub Actions (build, test, deploy)
  - Azure DevOps Pipelines (alternativa)
- [ ] **Logging e Monitoring**:
  - Serilog (structured logging)
  - Application Insights
  - Health Checks

#### Prática:

- [ ] Containerizar API com Docker
- [ ] Deploy no Azure App Service (ou alternativa: AWS, Railway)
- [ ] Configurar CI/CD (GitHub Actions):
  - Build automático
  - Testes automáticos
  - Deploy em staging/production
- [ ] Implementar monitoring e alertas básicos

#### Recursos:

- [Docker for .NET Developers](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/container-docker-introduction/)
- [GitHub Actions for . NET](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-net)
- [Azure App Service Deployment](https://learn.microsoft.com/en-us/azure/app-service/)

---

## 🗓️ Resumo do Cronograma

| Fase  | Duração     | Entrega/Resultado                        |
| ----- | ----------- | ---------------------------------------- |
| **1** | 1-2 semanas | ✅ Domínio de sintaxe C#                 |
| **2** | 2-3 semanas | ✅ Código OOP bem estruturado            |
| **3** | 3-4 semanas | ✅ API REST funcional + banco de dados   |
| **4** | 3-4 semanas | ✅ Código com arquitetura limpa + testes |
| **5** | 2 semanas   | ✅ API no ar com CI/CD                   |

**Total**: 12-14 semanas (~3 meses)

---

## 🎯 Projeto Final Sugerido

**Sistema de gerenciamento de anúncios (Ad Management System)**

Aproveite sua experiência em ad tech para criar algo relevante:

### Features:

- CRUD de campanhas publicitárias
- Gerenciamento de anunciantes
- Relatórios de performance (impressões, clicks, conversões)
- Sistema de usuários com diferentes permissões
- Integração com API externa simulada (mock de GAM)

### Stack:

- Backend: ASP.NET Core Web API
- Database: PostgreSQL + Entity Framework Core
- Arquitetura: Clean Architecture
- Testes: xUnit + Moq
- Deploy: Docker + Azure/AWS
- CI/CD: GitHub Actions

### Diferenciais:

- Autenticação JWT com refresh tokens
- Rate limiting por cliente
- Cache de relatórios pesados
- Logging estruturado
- Documentação Swagger completa
- Testes com >70% cobertura

---

## 📚 Recursos Gerais

### Documentação

- [Microsoft Learn - . NET](https://learn.microsoft.com/pt-br/dotnet/)
- [ASP.NET Core Docs](https://learn.microsoft.com/pt-br/aspnet/core/)
- [C# Language Reference](https://learn.microsoft.com/pt-br/dotnet/csharp/language-reference/)

### Livros

- **C# Yellow Book** - Rob Miles (gratuito)
- **Clean Architecture** - Robert C. Martin
- **Domain-Driven Design Distilled** - Vaughn Vernon
- **Dependency Injection in .NET** - Mark Seemann

### Comunidades

- [. NET Brasil - Discord](https://discord.gg/dotnetbrasil)
- [r/dotnet - Reddit](https://reddit.com/r/dotnet)
- [Stack Overflow - . NET Tag](https://stackoverflow.com/questions/tagged/. net)

### Canais/Blogs

- [Nick Chapsas - YouTube](https://www.youtube.com/@nickchapsas)
- [Tim Corey - YouTube](https://www.youtube.com/@IAmTimCorey)
- [. NET Blog](https://devblogs.microsoft.com/dotnet/)

### Prática

- [LeetCode](https://leetcode.com/) - Algoritmos em C#
- [Exercism - C# Track](https://exercism.org/tracks/csharp)
- [CodeWars](https://www.codewars.com/) - Katas em C#

---

## ✅ Checklist de Progresso

Marque conforme for avançando:

- [ ] **Semana 1-2**: Sintaxe dominada
- [ ] **Semana 3-5**: OOP + Paradigmas revisados
- [ ] **Semana 6-9**: Primeira API funcional no ar
- [ ] **Semana 10-13**: API com arquitetura limpa + testes
- [ ] **Semana 14**: Deploy com CI/CD configurado

---

## 💡 Dicas Importantes

1. **Não pule fases**: OOP mal estruturado vai te prejudicar depois
2. **Código diário**: Mesmo que 30min, todo dia
3. **Commits no GitHub**: Mostre evolução consistente
4. **README de qualidade**: Documente seus projetos como se fosse apresentar em entrevista
5. **Não compare com outros**: Foque no seu progresso
6. **Peça code review**: Entre em comunidades e peça feedback
7. **Refatore**: Volte em código antigo e melhore conforme aprende

---

## 🚀 Próximos Passos

Depois de completar este plano:

1. **Atualizar LinkedIn** com skills e projetos
2. **Contribuir em open source** (. NET projects no GitHub)
3. **Escrever artigos** sobre aprendizados (dev. to, medium)
4. **Fazer networking** em eventos . NET Brasil
5. **Aplicar para vagas** híbridas (JS/TS + C#)

---

## 📝 Notas

- Ajuste o cronograma conforme sua disponibilidade
- Se travar em algum tópico, não force - busque recursos alternativos
- Priorize **fazer** ao invés de **consumir conteúdo infinitamente**
- Mantenha seu emprego atual - isso é um plano paralelo

---

**Última atualização**: 2025-12-10  
**Autor**: @leobonfimm

---

## 🤝 Contribuições

Se você está seguindo este plano e tem sugestões, abra uma issue ou PR!
