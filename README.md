# Quantum Commerce API
## Backend Oficial do Case de E-commerce

> **Aviso:** Este projeto Ã© um laboratÃ³rio educacional fictÃ­cio criado para a disciplina de Tools, Automations and Workflows da FIAP. Todo o conteÃºdo e dados sÃ£o simulados para fins didÃ¡ticos.

A Quantum Commerce API Ã© um backend robusto e determinÃ­stico projetado para servir como base em exercÃ­cios de automaÃ§Ã£o, integraÃ§Ã£o de sistemas e desenvolvimento de agentes de IA. Ela simula as operaÃ§Ãµes de uma grande plataforma de e-commerce, abrangendo desde o catÃ¡logo de produtos atÃ© processos complexos de logÃ­stica, suporte e aprovaÃ§Ãµes financeiras.

## Contexto

O objetivo deste laboratÃ³rio Ã© permitir que os alunos explorem cenÃ¡rios reais de integraÃ§Ã£o:
- Consumo de APIs REST (GET, POST, PATCH)
- ManipulaÃ§Ã£o de headers, path parameters e query strings
- ImplementaÃ§Ã£o de fluxos de trabalho (n8n, Make, Dify)
- OrquestraÃ§Ã£o de agentes de IA com Tool Calling
- Tratamento de erros, idempotÃªncia e limites de taxa (Rate Limiting)
- Processos de Human-in-the-Loop (AprovaÃ§Ãµes manuais)
- Auditoria e rastreabilidade de eventos

## Arquitetura

A API foi construÃ­da com FastAPI e SQLAlchemy 2.0, utilizando um banco de dados SQLite para garantir portabilidade e determinismo. Os dados sÃ£o populados automaticamente via seed no inÃ­cio da aplicaÃ§Ã£o.

```mermaid
graph TD
    User[UsuÃ¡rio/Agente] --> API[Quantum Commerce API]
    API --> DB[(SQLite)]
    API --> Audit[Audit Logs]
    API --> Idem[Idempotency Control]
```

## Requisitos

- Python 3.12 ou superior
- pip

## InstalaÃ§Ã£o e ExecuÃ§Ã£o

### 1. Preparar o ambiente

**Mac/Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows:**
```bash
python -m venv .venv
.venv\Scripts\activate
```

### 2. Instalar dependÃªncias

```bash
cd api
pip install -r requirements.txt
```

Para desenvolvimento e testes:
```bash
pip install -r requirements-dev.txt
```

### 3. Executar a API

```bash
cd api
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

A API estarÃ¡ disponÃ­vel em `http://localhost:8000`.
O Swagger pode ser acessado em `http://localhost:8000/docs`.

## VariÃ¡veis de Ambiente

A configuraÃ§Ã£o Ã© feita via variÃ¡veis de ambiente ou arquivo `.env` na pasta `api/`.

| VariÃ¡vel | DescriÃ§Ã£o | PadrÃ£o |
|----------|-----------|---------|
| `APP_NAME` | Nome da aplicaÃ§Ã£o | `Quantum Commerce API` |
| `ENVIRONMENT` | Ambiente de execuÃ§Ã£o | `development` |
| `DATABASE_URL` | URL de conexÃ£o do banco | `sqlite:///./quantum_commerce.db` |
| `LOG_LEVEL` | NÃ­vel de log (DEBUG, INFO, etc) | `INFO` |
| `CORS_ORIGINS` | Origens permitidas para CORS | `*` |
| `VERSION` | VersÃ£o da API | `2.0.0` |
| `REFUND_APPROVAL_THRESHOLD` | Limite para aprovaÃ§Ã£o manual de reembolso | `500.0` |
| `RETURN_WINDOW_DAYS` | Janela padrÃ£o para devoluÃ§Ãµes (dias) | `30` |

## Headers Especiais

### X-Lab-Group
Utilizado para isolar registros entre diferentes grupos ou alunos. Se nÃ£o enviado, assume o valor `anonymous`.
```bash
curl -H "X-Lab-Group: grupo-alfa" http://localhost:8000/api/v1/customers/CUS-1001
```

### Idempotency-Key
ObrigatÃ³rio em endpoints de criaÃ§Ã£o que exigem proteÃ§Ã£o contra duplicidade (Returns, Support Cases, Approvals, Refunds).
```bash
curl -X POST -H "Idempotency-Key: unique-uuid-123" -H "Content-Type: application/json" \
     -d '{"order_id": "ORD-2026-10001", "amount": 150.0, "reason": "Defeito"}' \
     http://localhost:8000/api/v1/refunds
```

## Endpoints Principais

| Categoria | MÃ©todo | Caminho | DescriÃ§Ã£o |
|-----------|--------|---------|-----------|
| **Meta** | GET | `/api/v1/meta` | InformaÃ§Ãµes do serviÃ§o e contagem de entidades |
| **Customers** | GET | `/api/v1/customers/search` | Busca de clientes por nome ou email |
| **Catalog** | GET | `/api/v1/products/search` | Busca no catÃ¡logo com filtros de preÃ§o e categoria |
| **Inventory** | GET | `/api/v1/inventory/{sku}` | Consulta de estoque por armazÃ©m |
| **Orders** | GET | `/api/v1/orders/{id}` | Detalhes do pedido e itens |
| **Logistics** | GET | `/api/v1/shipments/{id}` | Rastreamento e eventos de entrega |
| **Returns** | POST | `/api/v1/returns/check-eligibility` | Verifica se um item pode ser devolvido |
| **Support** | POST | `/api/v1/support/cases` | Abertura de tickets de suporte |
| **Approvals** | POST | `/api/v1/approvals` | SolicitaÃ§Ã£o de aprovaÃ§Ã£o (ex: reembolso alto) |
| **Refunds** | POST | `/api/v1/refunds` | Processamento de estornos financeiros |
| **Promotions** | GET | `/api/v1/promotions/eligible` | Consulta de promoÃ§Ãµes aplicÃ¡veis |
| **Lab** | GET | `/api/v1/lab/slow` | Endpoint para teste de timeout |

## DocumentaÃ§Ã£o Adicional

- [ReferÃªncia da API](docs/API_REFERENCE.md) - Detalhes tÃ©cnicos de cada endpoint
- [Modelo de Dados](docs/DATA_MODEL.md) - Estrutura das tabelas e relacionamentos
- [CenÃ¡rios de LaboratÃ³rio](docs/LAB_SCENARIOS.md) - Guia de exercÃ­cios prÃ¡ticos
- [Guia dos LaboratÃ³rios de Workflow](docs/student-workflow-labs.md) - ConvenÃ§Ãµes dos 12 labs de `/api/v1/labs`

## LaboratÃ³rios de Workflow

AlÃ©m da API original, o projeto expÃµe 12 laboratÃ³rios educacionais determinÃ­sticos
sob o prefixo `/api/v1/labs` â€” prospecÃ§Ã£o, ingestÃ£o de planilhas, RevOps, suporte,
purchase order, cobranÃ§a, desbloqueio, onboarding, clÃ­nica, restore e MLOps.

| Recurso | Endpoint |
|---------|----------|
| ConvenÃ§Ãµes e cenÃ¡rios de falha | `GET /api/v1/labs/meta` |
| Status de cada grupo | `GET /api/v1/labs/cases` |
| Modelos e relaÃ§Ãµes de um grupo | `GET /api/v1/labs/cases/{case_id}/models` |
| VerificaÃ§Ã£o de integridade | `GET /api/v1/labs/cases/{case_id}/integrity` |
| Reset determinÃ­stico | `POST /api/v1/labs/reset` |

Todo endpoint aceita `?scenario=` (`success`, `validation_error`, `not_found`,
`duplicate`, `timeout`, `server_error`) para simular falhas. As respostas de
instrutor, que expÃµem a resposta correta dos exercÃ­cios, exigem o header
`X-Instructor-Key`.


## Comandos Ãšteis

- **Resetar Banco:** `python ../scripts/reset_lab.py` (apaga e recria com seed)
- **Re-seed:** `python ../scripts/seed_quantum.py` (popula dados mantendo o banco)
- **Smoke Test:** `python ../scripts/smoke_test.py` (valida se os endpoints estÃ£o ativos)
- **Testes UnitÃ¡rios:** `pytest -v`
