# ReisInventory

Backend para gestão de estoque com previsão de demanda baseada em histórico, cálculo de risco de ruptura e sugestões de compra.

## Problema resolvido

O projeto concentra produtos, saldos e movimentações para apoiar decisões de reposição. A partir das saídas recentes, o sistema calcula uma demanda média diária, projeta o consumo dos próximos dias e estima o risco de o estoque atingir níveis críticos.

As previsões são determinísticas: o código utiliza a média das movimentações de saída recentes. Não há, no estado atual, um modelo de machine learning treinado.

## Funcionalidades implementadas

- API REST para cadastro e consulta de produtos;
- registro e consulta do histórico de movimentações;
- atualização do saldo após entradas e saídas;
- identificação de produtos com estoque baixo;
- previsão de demanda baseada na média de consumo recente;
- cálculo de risco de ruptura considerando saldo, estoque de segurança e lead time;
- geração de sugestões de compra;
- Worker Service para processamento periódico das previsões;
- persistência com Entity Framework Core e PostgreSQL;
- cache distribuído configurado com Redis;
- integração HTTP com Ollama para recomendações em linguagem natural;
- tracing e métricas com OpenTelemetry e exportação OTLP para Jaeger;
- projeto de testes unitários com xUnit, FluentAssertions e Moq.

## Arquitetura

A solução separa API, domínio, infraestrutura, processamento em segundo plano e testes:

```text
ReisInventory/
└── SmartInventoryAI/
    ├── docker/
    │   ├── docker-compose.yml
    │   ├── Dockerfile.api
    │   └── Dockerfile.worker
    ├── src/
    │   ├── SmartInventoryAI.Api/
    │   ├── SmartInventoryAI.Domain/
    │   ├── SmartInventoryAI.Infrastructure/
    │   └── SmartInventoryAI.Worker/
    └── tests/
        └── SmartInventoryAI.Tests/
```

- **Api:** controllers, DTOs, Swagger e composição da aplicação.
- **Domain:** entidades, contratos e regras de previsão e sugestão de compra.
- **Infrastructure:** Entity Framework Core, repositórios, Redis, Ollama e OpenTelemetry.
- **Worker:** execução periódica das previsões e sugestões.
- **Tests:** testes unitários das regras de domínio.

## Fluxo principal

1. Um produto é cadastrado com saldo, estoque de segurança e lead time.
2. Entradas ou saídas são registradas no histórico e atualizam o saldo.
3. O Worker consulta as movimentações recentes de saída.
4. O serviço de previsão agrupa o consumo por dia e calcula sua média.
5. Para cada data projetada, o sistema calcula a demanda acumulada e o risco de ruptura.
6. Quando as regras indicam necessidade de reposição, uma sugestão de compra é gerada.
7. O cliente Ollama pode produzir uma recomendação textual a partir dos dados do produto e das previsões.

## Stack

- .NET 10 e ASP.NET Core
- Entity Framework Core
- PostgreSQL 16
- Redis 7
- Worker Service
- Docker Compose
- OpenTelemetry
- Jaeger
- Ollama
- Swagger/OpenAPI
- xUnit, FluentAssertions e Moq

## Como executar

### Pré-requisitos

- .NET 10 SDK
- Docker e Docker Compose
- ferramenta `dotnet-ef` para executar migrações manualmente

### 1. Iniciar a infraestrutura

A partir da raiz do repositório:

```bash
cd SmartInventoryAI/docker
docker compose up -d
```

O Compose inicia PostgreSQL, Redis, Jaeger e Ollama. Os serviços da API e do Worker estão definidos, mas comentados; portanto, devem ser executados separadamente.

Portas utilizadas:

| Serviço | Porta |
|---|---:|
| PostgreSQL | `5432` |
| Redis | `6379` |
| Jaeger UI | `16686` |
| OTLP gRPC | `4317` |
| Ollama | `11434` |

Sem uma GPU NVIDIA, remova ou comente a reserva de dispositivo do serviço Ollama no `docker-compose.yml`.

### 2. Preparar o Ollama

```bash
docker exec -it smartinventory-ollama ollama pull mistral:7b
```

### 3. Aplicar as migrações

Em ambiente de desenvolvimento, a API executa `Database.MigrateAsync()` durante a inicialização. Para aplicar manualmente:

```bash
cd SmartInventoryAI
dotnet ef database update \
  --project src/SmartInventoryAI.Infrastructure \
  --startup-project src/SmartInventoryAI.Api
```

### 4. Executar a API

```bash
cd SmartInventoryAI
dotnet run --project src/SmartInventoryAI.Api
```

Com o perfil HTTP, a aplicação utiliza `http://localhost:5000`. Em desenvolvimento, o Swagger UI é servido na raiz.

### 5. Executar o Worker

Em outro terminal:

```bash
cd SmartInventoryAI
dotnet run --project src/SmartInventoryAI.Worker
```

As configurações locais ficam nos arquivos `appsettings.json`. Em outros ambientes, prefira variáveis de ambiente ou secret stores e não versione credenciais reais.

## Endpoints verificados

### Produtos

| Método | Endpoint | Finalidade |
|---|---|---|
| `GET` | `/api/products` | Listar produtos |
| `GET` | `/api/products/{id}` | Consultar por ID |
| `GET` | `/api/products/sku/{sku}` | Consultar por SKU |
| `GET` | `/api/products/low-stock` | Listar estoque baixo |
| `POST` | `/api/products` | Cadastrar produto |
| `PUT` | `/api/products/{id}` | Atualizar produto |
| `DELETE` | `/api/products/{id}` | Excluir produto |

### Movimentações

| Método | Endpoint | Finalidade |
|---|---|---|
| `GET` | `/api/stock/history/{productId}` | Consultar histórico |
| `GET` | `/api/stock/history/{productId}/recent?days=30` | Consultar histórico recente |
| `POST` | `/api/stock/history` | Registrar movimentação |

### Previsões

| Método | Endpoint | Finalidade |
|---|---|---|
| `GET` | `/api/forecast/{productId}` | Consultar previsões |
| `GET` | `/api/forecast/high-risk` | Consultar previsões de alto risco |

A integração com Ollama está implementada no cliente de infraestrutura. Este README não documenta endpoints públicos de IA porque eles não foram confirmados nos controllers inspecionados.

## Testes

O projeto de testes referencia o domínio e utiliza xUnit, FluentAssertions, Moq e coverlet:

```bash
cd SmartInventoryAI
dotnet test tests/SmartInventoryAI.Tests
```

## Observabilidade

A aplicação configura OpenTelemetry para:

- requisições ASP.NET Core;
- chamadas HTTP;
- operações do Entity Framework Core;
- activities próprias do Worker;
- métricas de ASP.NET Core e HttpClient.

Traces e métricas são exportados por OTLP. Com a infraestrutura local em execução, a interface do Jaeger fica em `http://localhost:16686`.

## Decisões técnicas

- a previsão utiliza média de consumo recente para manter o cálculo compreensível e reproduzível;
- o Worker separa o processamento periódico do ciclo das requisições HTTP;
- PostgreSQL mantém o estado transacional, enquanto Redis é configurado para cenários de cache distribuído;
- OpenTelemetry centraliza a instrumentação sem acoplar o domínio à ferramenta de observabilidade;
- Ollama permite executar recomendações textuais localmente.

## Limitações atuais

- o cálculo de previsão é determinístico e não considera sazonalidade;
- autenticação e autorização ainda não estão implementadas;
- não há frontend neste repositório;
- API e Worker não são iniciados pelo Compose enquanto seus blocos permanecerem comentados;
- a disponibilidade dos recursos de IA depende do Ollama e do modelo configurado;
- o projeto ainda usa configurações locais de desenvolvimento que devem ser substituídas por secrets em outros ambientes.

## Próximos passos

- adicionar autenticação e autorização;
- ampliar a cobertura de testes;
- validar e documentar o fluxo público de recomendações via Ollama;
- retirar credenciais de exemplo das configurações versionadas;
- habilitar API e Worker no Docker Compose;
- evoluir a previsão para considerar sazonalidade e padrões de consumo.
