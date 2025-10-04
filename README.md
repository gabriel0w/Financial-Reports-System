# 📊 Financial Reports System

Um sistema de geração de relatórios financeiros em **.NET 8**, projetado para simular o ambiente de bancos e fintechs.  
O objetivo é demonstrar domínio de **arquitetura distribuída, mensageria, cache, testes, performance, CI/CD e deploy em cloud com Kubernetes**.

> **Status:** Em desenvolvimento (Roadmap definido; seção “Como rodar” será incluída junto do docker-compose/helm).

---

## 🔖 Badges (a serem adicionadas)
<!-- Substituir pelos badges reais após configurar pipelines -->
- Build: ![build](https://img.shields.io/badge/build-passing-lightgrey.svg)
- Tests: ![tests](https://img.shields.io/badge/tests-%E2%9C%93-lightgrey.svg)
- Coverage: ![coverage](https://img.shields.io/badge/coverage-TBD-lightgrey.svg)
- Deploy: ![deploy](https://img.shields.io/badge/deploy-dev-lightgrey.svg)

---

## 🧭 Sumário
- [Visão Geral do Produto](#-visão-geral-do-produto)
- [Arquitetura](#-arquitetura)
- [Principais Funcionalidades](#-principais-funcionalidades)
- [Roadmap de Sprints](#-roadmap-de-sprints)
- [Relatórios Implementáveis](#-relatórios-implementáveis)
- [Contratos de API (exemplos)](#-contratos-de-api-exemplos)
- [Modelo de Dados (Domínio)](#-modelo-de-dados-domínio)
- [Mensageria (RabbitMQ)](#-mensageria-rabbitmq)
- [Observabilidade](#-observabilidade)
- [Segurança](#-segurança)
- [Performance & Benchmarks](#-performance--benchmarks)
- [Estrutura do Repositório](#-estrutura-do-repositório)
- [Como Rodar (em breve)](#-como-rodar-em-breve)
- [Licença](#-licença)

---

## 🚀 Visão Geral do Produto

**Stack Principal**
- **.NET 8 / C# 12** (Web API + Worker Service)
- **PostgreSQL** (dados transacionais)
- **Redis** (cache de relatórios processados)
- **RabbitMQ** (processamento assíncrono via filas)
- **QuestPDF** (exportação em PDF)
- **ClosedXML** (exportação em Excel)
- **Serilog + OpenTelemetry + Prometheus** (logs, traces e métricas)
- **Docker + Kubernetes** (deploy e orquestração)
- **GitHub Actions** (CI/CD pipelines)
- **BenchmarkDotNet** (testes de performance)

---

## 🏗️ Arquitetura

```
[Client/Swagger] → [API Reports] → [Application] → [Infrastructure/EF]
         ↘                 |                         ↘
        [Auth/JWT]       [Redis]                   [PostgreSQL]
                           |                          ↘
                         [RabbitMQ] ← [Worker ReportGenerator]
                                   ↘
                              [S3/MinIO (PDF/Excel)]

Observabilidade: Serilog + OpenTelemetry → Prometheus/Grafana
```

**Componentes**
- **API Reports**: expõe endpoints de geração/consulta/exportação e publica pedidos assíncronos.
- **Worker ReportGenerator**: consome eventos, executa cálculos pesados, persiste snapshots e exportações.
- **Cache Redis**: acelera consultas de relatórios repetidos por período/empresa/parâmetros.
- **RabbitMQ**: desacopla a solicitação do processamento (event-driven).
- **Storage S3/MinIO**: armazena artefatos (PDF/Excel) com URL assinado.
- **Observabilidade**: logs estruturados, traces distribuídos e métricas operacionais.

---

## ✅ Principais Funcionalidades

- **Relatórios síncronos** (rápidos) com **cache Redis**.
- **Relatórios assíncronos** via **RabbitMQ + Worker** (para cargas pesadas).
- **Snapshots** de resultados: reprodutibilidade e auditoria.
- **Exportação** em **PDF** (QuestPDF) e **Excel** (ClosedXML).
- **Status tracking**: `Requested → Processing → Ready → Failed`.
- **Observabilidade** com **OTEL/Prometheus/Grafana**.
- **CI/CD** com build/test/coverage/docker/deploy.
- **Hardening**: JWT, rate limiting, CORS, paginação, validações.

---

## 🏁 Roadmap de Sprints

### **Sprint 0 – Fundação**
- API base com health checks e Swagger
- Docker Compose (Postgres, Redis, RabbitMQ)
- Serilog + FluentValidation
- Testes unitários básicos
- CI inicial (build/test)

---

### **Sprint 1 – Relatórios síncronos (MVP)**
- Relatórios disponíveis:
  - **DRE** (Demonstração do Resultado do Exercício)
  - **Fluxo de Caixa** (direto/indireto)
  - **Balancete**
- Cache em Redis para relatórios já processados
- Testes de integração com WebApplicationFactory

---

### **Sprint 2 – Processamento assíncrono**
- RabbitMQ para relatórios pesados
- Worker Service para consumir filas e gerar snapshots
- Padrão **Outbox** para garantir entrega de eventos
- Endpoint de status (`GET /reports/{id}/status`)
- **Idempotência** (de-duplicação por chave lógica)

---

### **Sprint 3 – Exportação (PDF/Excel)**
- Exportação em PDF (QuestPDF) e Excel (ClosedXML)
- Armazenamento em **S3/MinIO** com links assinados (expiração configurável)
- Endpoint de download (`GET /reports/{id}/download?format=pdf|xlsx`)

---

### **Sprint 4 – Observabilidade**
- OpenTelemetry (traces e spans)
- Prometheus + Grafana (métricas e dashboards)
- Serilog com correlação (traceId, companyId, reportType)

---

### **Sprint 5 – Kubernetes & HPA**
- Manifests/Helm para API e Worker
- ConfigMaps/Secrets para credenciais e feature flags
- Autoscaling (HPA/KEDA) baseado em fila ou CPU
- Rolling updates sem downtime (liveness/readiness)

---

### **Sprint 6 – Segurança**
- Autenticação JWT (roles: Admin, Analyst)
- Rate limiting e CORS
- Paginação e validações contra overfetching/overposting
- OWASP: validações de entrada, cabeçalhos de segurança

---

### **Sprint 7 – CI/CD Avançado**
- GitHub Actions:
  - build/test/lint/coverage
  - build e push de imagens Docker (GHCR/Docker Hub)
  - deploy automatizado em Kubernetes (Helm)
  - testes de performance (BenchmarkDotNet)
- Quality Gates (mínimos de cobertura e segurança)

---

### **Sprint 8 – Relatórios avançados**
- **Análise de Variação Cambial (FX)** — posições e P/L por moeda
- **Exposição a Risco (VaR simplificado)** — histórico/paramétrico
- **Forecast (cenários)** — otimista, realista, pessimista

---

### **Sprint 9 – Performance**
- Benchmarks comparando cache vs sem cache
- Indexes e otimizações em Postgres (ex.: covering indexes)
- Cache hierárquico (in-memory + Redis)

---

### **Sprint 10 – Dashboard Web (opcional)**
- Frontend em React para visualizar relatórios
- Status em tempo real (SignalR)
- Exportação via UI (PDF/Excel)

---

## 📊 Relatórios Implementáveis

- **DRE** (receitas, custos, despesas, lucro)
- **Fluxo de Caixa** (direto/indireto; operacional, investimento, financiamento)
- **Balancete** (contas contábeis com saldos débito/crédito)
- **Liquidez** (índices: corrente, seca, imediata)
- **Conciliação Bancária** (diferenças previsto × realizado)
- **KPIs** (EBITDA, ROE, ROI, Margem Líquida; MTD/YTD)
- **FX / Variação Cambial** (ganhos/perdas por moeda)
- **Exposição a Risco (VaR simplificado)**
- **Forecast** (projeções com parâmetros de cenário)
- **Consolidado Multi-Empresa** (agregações por unidade/filial)

---

## 🔌 Contratos de API (exemplos)

### 1) Solicitar relatório assíncrono
`POST /reports/request`
```json
{
  "companyId": 1,
  "type": "DRE",
  "parameters": { "from": "2025-01-01", "to": "2025-01-31" }
}
```
**202 Accepted**
```json
{
  "requestId": "GUID",
  "statusUrl": "/reports/requests/GUID/status"
}
```

### 2) Consultar status
`GET /reports/requests/{id}/status`
```json
{ "status": "Requested|Processing|Ready|Failed" }
```

### 3) Download de exportação
`GET /reports/requests/{id}/download?format=pdf|xlsx`
```json
{ "url": "https://signed-url.example/..." }
```

### 4) Relatório síncrono (com cache)
`GET /reports/dre?from=2025-01-01&to=2025-01-31&companyId=1`
```json
{
  "period": { "from": "2025-01-01", "to": "2025-01-31" },
  "companyId": 1,
  "totals": { "revenue": 100000, "costs": 65000, "expenses": 20000, "profit": 15000 },
  "generatedAt": "2025-10-03T12:00:00Z",
  "cached": true
}
```

---

## 🗃️ Modelo de Dados (Domínio)

**Entidades principais**
- `Company(id, name, cnpj, currency)`
- `Account(id, companyId, code, name, type)`
- `Transaction(id, companyId, accountId, amount, currency, fxRate, occurredAt)`
- `ReportRequest(id, type, paramsJson, companyId, status, createdAt, completedAt)`
- `ReportSnapshot(id, requestId, type, periodFrom, periodTo, payloadJson, checksum, createdAt)`

---

## 📬 Mensageria (RabbitMQ)

- **Exchange:** `reports.topic`
- **Routing keys:** `report.requested.*`
- **Queues:** `reports.requested.q` (DLQ: `reports.deadletter.q`)
- **Evento (exemplo):**
```json
{
  "requestId": "f98c0c63-1b02-4b17-9e55-0f2c7b9d7f1a",
  "companyId": 1,
  "reportType": "DRE",
  "parameters": { "from": "2025-01-01", "to": "2025-01-31" }
}
```

---

## 📡 Observabilidade

- **Logs:** Serilog (formato JSON), correlação por `traceId`
- **Traces:** OpenTelemetry em API e Worker (spans de DB, cache, fila)
- **Métricas:** Prometheus (ex.: `report_request_total`, `report_duration_seconds`, `cache_hits_total`, `queue_depth`)
- **Dashboards:** Grafana (latência por relatório, throughput, erros)

---

## 🔐 Segurança

- **Autenticação/Autorização:** JWT (roles: `Admin`, `FinanceAnalyst`)
- **Rate limiting**, **CORS** restritivo, **headers** de segurança
- **Validações** de entrada (FluentValidation) e paginação em listagens
- **Segredos:** via `Secrets` (K8s) / variáveis de ambiente

---

## ⚡ Performance & Benchmarks

- **BenchmarkDotNet** para medir:
  - Projeções EF vs materializações completas
  - Com cache (Redis) vs sem cache
  - Estruturas de dados em hot paths
- **PostgreSQL:**
  - Índices compostos e covering indexes
  - Análise de query plans (EXPLAIN ANALYZE)
- **Resultados** documentados no README (antes/depois, tabelas/gráficos)

---

## 🗂️ Estrutura do Repositório

```
/financial-reports
  /src
    /Api
    /Workers/ReportGenerator
    /Domain
    /Application
    /Infrastructure
    /Shared
  /tests
    /Unit
    /Integration
    /Performance
  /deploy
    /docker
    /k8s
  README.md
  ARCHITECTURE.md
  RUNBOOK.md
```

---

## 🧪 Qualidade & Testes

- **Unitários (Domain/Application)**: cálculos, validações e agregações
- **Integração**: EF Core (Postgres), Redis, RabbitMQ (testcontainers)
- **E2E**: API → fila → worker → snapshot → export → download
- **Performance**: Benchmarks com baseline e cenários otimizados

---

## ▶️ Como Rodar (em breve)
Será adicionada uma seção com:
- `docker-compose` (local dev: Postgres, Redis, RabbitMQ, API e Worker)
- Manifests/Helm para Kubernetes (dev/prod)
- Pipelines GitHub Actions (CI/CD)

---

## 📜 Licença
Este projeto é disponibilizado sob a licença MIT. Consulte o arquivo `LICENSE` (a ser incluído).
