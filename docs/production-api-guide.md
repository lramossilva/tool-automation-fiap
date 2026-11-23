# Guia de consumo da API em produÃ§Ã£o â€” 12 grupos

ReferÃªncia Ãºnica para consumir a **Quantum Commerce API** e os **12 laboratÃ³rios
de workflow** em produÃ§Ã£o. Cada grupo tem uma seÃ§Ã£o independente com contexto de
negÃ³cio, base URL, endpoints, variÃ¡veis e exemplos de GET e POST.

Todos os ids, enums e contagens deste documento foram extraÃ­dos do OpenAPI
e de um banco de dados local recÃ©m-semeado. Cada exemplo de POST e GET foi
executado e validado contra essa instÃ¢ncia local.

| | |
|---|---|
| **Base URL (produÃ§Ã£o)** | `https://tool-automation-fiap-production.up.railway.app` |
| **Swagger (produÃ§Ã£o)** | `https://tool-automation-fiap-production.up.railway.app/docs` |
| **OpenAPI (produÃ§Ã£o)** | `https://tool-automation-fiap-production.up.railway.app/openapi.json` |
| **Healthcheck** | `GET /health` |
| **Prefixo dos labs** | `/api/v1/labs` |
| **Prefixo de cada grupo** | `/api/v1/labs/cases/{case_id}` |
| **Total de operaÃ§Ãµes** | 169 (164 dos 12 grupos + 5 de plataforma) â€” cÃ³digo local e produÃ§Ã£o estÃ£o idÃªnticos |

> **Contrato local e produÃ§Ã£o estÃ£o em sincronia.** As 169 operaÃ§Ãµes de labs
> deste guia respondem em produÃ§Ã£o. O grupo 08 tem rota prÃ³pria e rota
> compartilhada para os dois recursos, e ambas devolvem JSON idÃªntico:
> `unlock-stats` â‰¡ `stats` e `unlock-history` â‰¡ `history`. Prefira os paths
> prÃ³prios em cÃ³digo novo. Veja [Grupo 08](#grupo-08--desbloqueio-em-confianÃ§a).

---

## 0. Antes de comeÃ§ar

Esta seÃ§Ã£o vale para os 12 grupos. Cada grupo repete o essentials do que for
especÃ­fico dele.

### 0.1 Base URL

```bash
export BASE=https://tool-automation-fiap-production.up.railway.app
```

Todos os exemplos daqui para frente usam `$BASE`.

### 0.2 IdentificaÃ§Ã£o do grupo

O `{case_id}` do path aceita trÃªs formatos equivalentes:

```
/api/v1/labs/cases/01/leads
/api/v1/labs/cases/1/leads
/api/v1/labs/cases/case-01/leads
```

### 0.3 AutenticaÃ§Ã£o e headers

A API Ã© pÃºblica por design, para uso em sala de aula. NÃ£o hÃ¡ token.

| Header | ObrigatÃ³rio | Para quÃª |
|---|---|---|
| `X-Lab-Group` | nÃ£o | Identifica a dupla/equipe no log de auditoria. NÃ£o controla acesso. Sem ele, o servidor registra `anonymous`. |
| `X-Instructor-Key` | sÃ³ em rotas de instrutor | Revela a resposta correta do exercÃ­cio. Hoje responde `403` porque `LABS_INSTRUCTOR_KEY` estÃ¡ vazia em produÃ§Ã£o. |
| `Idempotency-Key` | nÃ£o | SÃ³ no grupo 03 e em 4 rotas da API original. Ver [0.7](#07-idempotÃªncia). |
| `Content-Type` | em POST | `application/json` |

```bash
curl -H "X-Lab-Group: grupo-alfa" "$BASE/api/v1/labs/cases/01/leads?limit=1"
```

### 0.4 PaginaÃ§Ã£o

Toda listagem devolve o mesmo envelope:

```json
{
  "items": [],
  "meta": { "total": 1084, "limit": 20, "offset": 0, "total_pages": 55, "has_more": true }
}
```

- `limit`: 1 a 200, padrÃ£o 20
- `offset`: 0 ou maior, padrÃ£o 0
- `has_more`: use para parar, em vez de calcular a pÃ¡gina final
- `sort` e `order` (`asc`/`desc`) em todas as listagens; `sort` invÃ¡lido â†’ `400`

```python
def iterar(base, grupo, recurso, headers):
    offset, limite = 0, 200
    while True:
        r = requests.get(
            f"{base}/api/v1/labs/cases/{grupo}/{recurso}",
            params={"limit": limite, "offset": offset},
            headers=headers, timeout=30,
        )
        r.raise_for_status()
        corpo = r.json()
        yield from corpo["items"]
        if not corpo["meta"]["has_more"]:
            return
        offset += limite
```

### 0.5 InjeÃ§Ã£o de falha (`?scenario=`)

Todo endpoint de lab aceita `?scenario=` para simular erros â€” Ã© o material para
ensinar tratamento de erro.

| Valor | Comportamento |
|---|---|
| `success` | Executa normalmente (padrÃ£o) |
| `validation_error` | **422** â€” payload rejeitado |
| `not_found` | **404** â€” recurso inexistente |
| `duplicate` | **409** â€” jÃ¡ processado |
| `timeout` | dorme 5s, depois **504** |
| `server_error` | **500** â€” falha na dependÃªncia upstream |

```bash
curl -i "$BASE/api/v1/labs/cases/03/loads?scenario=timeout"
```

- `?scenario=` sÃ³ existe nos endpoints de lab; a API original nunca falha assim.
- Valor desconhecido â†’ **400** com a lista de valores suportados.
- Se `LABS_ALLOW_SCENARIOS=false`, todos devolvem **400**. Em produÃ§Ã£o estÃ¡ `true`.

### 0.6 CÃ³digos de erro

| CÃ³digo | Quando acontece | O que fazer |
|---|---|---|
| `400` | `sort` invÃ¡lido, ou `scenario` desconhecido/desabilitado | Corrija o parÃ¢metro |
| `401` | `X-Instructor-Key` ausente ou errada (sÃ³ com chave configurada) | Envie a chave correta |
| `403` | Instrutor desabilitado (sem `LABS_INSTRUCTOR_KEY`) | Configure a variÃ¡vel |
| `404` | Grupo inexistente, registro nÃ£o encontrado, ou rota chamada com o grupo errado | Confira o `{case_id}` |
| `409` | Recurso jÃ¡ processado (chave de negÃ³cio duplicada) | Trate como sucesso idempotente |
| `422` | Payload invÃ¡lido, ou `?scenario=validation_error` | Valide antes de enviar |
| `500` | Falha interna, ou `?scenario=server_error` | Log e retry com backoff |
| `503` | Seed do grupo indisponÃ­vel | Tente de novo em instantes |
| `504` | `?scenario=timeout` | Configure timeout do cliente acima de 5s |

O `404` de grupo errado Ã© a defesa contra rota trocada: todo endpoint valida o
prÃ³prio grupo antes de devolver dados.

### 0.7 IdempotÃªncia

**API original** â€” header `Idempotency-Key` (opcional) honrado em 4 rotas:
`POST /api/v1/returns`, `/refunds`, `/approvals`, `/support/cases`. A primeira
chamada guarda o resultado; repetir a mesma chave devolve a resposta original em
vez de duplicar. Mesma chave com payload diferente â†’ **409**. A chave Ã© escopada
por `X-Lab-Group`.

**LaboratÃ³rios** â€” cada grupo garante idempotÃªncia pela prÃ³pria regra do
exercÃ­cio, exceto o grupo 03 que tambÃ©m aceita `Idempotency-Key`:

| Grupo | Endpoint | Regra |
|---|---|---|
| 01 | `POST /leads` | deduplica por e-mail + telefone; repetido â†’ **409** `Duplicate lead detected` |
| 01 | `POST /leads/check-duplicates` | consulta a chave sem criar nada |
| 03 | `POST /loads` | aceita `Idempotency-Key` (opcional) e nÃ£o repete os deals do CRM |
| 05 | `POST /tickets/{ticket_id}/respond` | um ticket aceita uma resposta; template diferente â†’ **409** |
| 07 | `POST /receivables/{receivable_id}/send-collection` | idempotente no mesmo dia |
| 07 | `POST /process-retry` | reprocessa falhas sem duplicar histÃ³rico |
| 10 | `POST /patient-messages` | `wa_id` Ãºnico; repetido â†’ **409** `wa_id already exists` |
| 12 | `POST /submissions` | `modelo_id` Ãºnico; repetido â†’ **409** `modelo_id already exists` |

### 0.8 Seed sob demanda

`LABS_SEED_ON_STARTUP=false`, entÃ£o **um grupo sÃ³ Ã© populado no primeiro
acesso**. Antes disso, `GET /api/v1/labs/cases` mostra `seeded: false` e
`total_records: 0` â€” nÃ£o Ã© erro, Ã© o estado inicial. O primeiro `GET`/`POST` em
um grupo dispara o seed e pode demorar alguns segundos.

### 0.9 VariÃ¡veis de ambiente em produÃ§Ã£o

NÃ£o existem OVERRIDES de variÃ¡veis `LABS_*` configurados no Railway, portanto
os defaults do cÃ³digo listados na tabela abaixo se aplicam.

| VariÃ¡vel | Default | O que controla |
|---|---|---|
| `LABS_SEED` | `2026` | Semente fixa compartilhada por todos os geradores. Torna os dados reproduzÃ­veis. |
| `LABS_TODAY` | `2026-09-13` | Data de referÃªncia para montar datasets temporalmente coerentes. |
| `LABS_MIN_RECORDS` | `1000` | MÃ­nimo de registros na tabela principal de cada grupo. |
| `LABS_ALLOW_SCENARIOS` | `true` | Habilita a injeÃ§Ã£o de falhas via `?scenario=`. |
| `LABS_SCENARIO_TIMEOUT_SECONDS` | `5` | Quanto `?scenario=timeout` dorme antes de responder 504. |
| `LABS_SEED_ON_STARTUP` | `false` | Se `true`, semeia os 12 grupos no boot em vez de sob demanda. |
| `LABS_INSTRUCTOR_KEY` | `""` (vazio) | Chave dos endpoints de instrutor. **Vazio = desabilitados (403).** |

| VariÃ¡vel | Valor em produÃ§Ã£o | Efeito |
|---|---|---|
| `APP_NAME` | `Quantum Commerce API` | Nome exibido em `/api/v1/meta` |
| `ENVIRONMENT` | `development` âš ï¸ | Deveria ser `production` |
| `DATABASE_URL` | `sqlite:///./quantum_commerce.db` âš ï¸ | Banco SQLite no filesystem do container |
| `CORS_ORIGINS` | `*` | Libera qualquer origem |
| `LOG_LEVEL` | `INFO` | NÃ­vel dos logs |
| `VERSION` | `2.0.0` | VersÃ£o da API |
| `REFUND_APPROVAL_THRESHOLD` | `500.0` | Limite de aprovaÃ§Ã£o manual de reembolso |
| `RETURN_WINDOW_DAYS` | `30` | Janela padrÃ£o de devoluÃ§Ã£o |

O Railway tambÃ©m injeta `RAILWAY_ENVIRONMENT`, `RAILWAY_PUBLIC_DOMAIN`,
`RAILWAY_PRIVATE_DOMAIN`, `RAILWAY_PROJECT_ID`, `RAILWAY_SERVICE_ID` e afins.
Nenhuma Ã© lida pelo cÃ³digo. A porta `PORT` Ã© injetada em runtime e consumida
pelo Dockerfile.

**TrÃªs riscos de configuraÃ§Ã£o que afetam turmas inteiras:**

1. **`ENVIRONMENT=development`** â€” a API serve produÃ§Ã£o com o flag de ambiente
   em `development`. NÃ£o quebra nada hoje porque nenhuma lÃ³gica do cÃ³digo faz
   branch em `ENVIRONMENT`, mas Ã© enganoso em logs.
2. **`DATABASE_URL` em SQLite** â€” o Railway nÃ£o persiste o filesystem do
   container sem volume montado. **A persistÃªncia do banco em produÃ§Ã£o nÃ£o foi
   verificada**: confirme se existe volume antes de usar em atividade avaliada.
   Se nÃ£o houver, todo redeploy apaga o progresso de aluno.
3. **`LABS_INSTRUCTOR_KEY` vazia** â€” os endpoints de instrutor respondem **403**,
   e nÃ£o 401:
   `{"detail":"Instructor endpoints are disabled because LABS_INSTRUCTOR_KEY is not configured"}`
   Isso Ã© intencional e seguro: sem a chave, o ground truth nÃ£o Ã© servido.

### 0.10 Checklist de consumo

```bash
export BASE=https://tool-automation-fiap-production.up.railway.app

# 1. serviÃ§o no ar
curl -s "$BASE/health"

# 2. convenÃ§Ãµes e cenÃ¡rios disponÃ­veis
curl -s "$BASE/api/v1/labs/meta"

# 3. um grupo jÃ¡ semeado, primeira pÃ¡gina
curl -s -H "X-Lab-Group: grupo-alfa" \
  "$BASE/api/v1/labs/cases/10/patient-messages?limit=2"

# 4. tratamento de erro
curl -s -i "$BASE/api/v1/labs/cases/10/patient-messages?scenario=duplicate"

# 5. quais grupos jÃ¡ estÃ£o semeados
curl -s "$BASE/api/v1/labs/cases"
```

---

# Grupo 01 â€” ProspecÃ§Ã£o e qualificaÃ§Ã£o de leads

### Contexto de negÃ³cio

Uma equipe comercial captura leads de vÃ¡rios canais (site, indicaÃ§Ã£o, evento,
LinkedIn, WhatsApp, e-mail marketing, parceiro, outbound), verifica se o contato
jÃ¡ existe, distribui o lead para um representante de vendas conforme regiÃ£o e
segmento, e qualifica o lead. A qualification final Ã© feita por LLM â€” o
endpoint de instrutor revela o label real para vocÃª comparar com a sua
classificaÃ§Ã£o.

### Base URL

```bash
https://tool-automation-fiap-production.up.railway.app/api/v1/labs/cases/01
```

### VariÃ¡veis

| Onde | VariÃ¡vel | Valores reais |
|---|---|---|
| path | `lead_id` | `LEAD-000001` (6 dÃ­gitos) |
| path | `{case_id}` | `01`, `1`, `case-01` |
| query | `status` | `NOVO`, `EM_QUALIFICACAO`, `CONVERTIDO`, `DESQUALIFICADO`, `DESCARTADO` |
| query | `origem` | `site`, `indicacao`, `evento`, `linkedin`, `whatsapp`, `email_marketing`, `parceiro`, `outbound` |
| query | `segmento` | `startup`, `small_business`, `mid_market`, `enterprise`, `public_sector`, `nonprofit` |
| query | `regiao` | `SP`, `MG`, `RJ`, `RS`, `PR`, `BA`, `CE`, `DF`, `ES`, `PE`, `RN` |
| query | `produto_interesse` | `PROD-01` a `PROD-12` |
| query | `responsavel` | id do representante, `SR-01` a `SR-14` |
| query | `search` | case-insensitive em `nome`, `empresa`, `email`, `mensagem` |
| query | `include_inactive` | em `/sales-reps`, padrÃ£o `true` |
| body `POST /leads` | `origem` **obrigatÃ³rio** | os mesmos 8 valores de `origem` acima |
| body `POST /leads` | demais campos | `nome`, `empresa`, `email`, `telefone`, `segmento`, `regiao`, `produto_interesse`, `mensagem`, `created_at` â€” todos opcionais |
| body `POST /leads/{id}/status` | `status` **obrigatÃ³rio** | os valores documentados sÃ£o os do enum de `status` acima; o campo Ã© uma string livre nÃ£o validada contra o enum |
| body `POST /leads/{id}/status` | `motivo_desqualificacao`, `qualificado`, `last_contact_at` | opcionais |
| body `POST /leads/{id}/assign` | `responsavel` **obrigatÃ³rio** | `SR-01` a `SR-14` |
| header | `X-Lab-Group` | identificaÃ§Ã£o da dupla no log |

### Endpoints

| MÃ©todo | Path | DescriÃ§Ã£o | Instrutor |
|---|---|---|---|
| `GET` | `/leads` | Listar leads com filtros, ordenaÃ§Ã£o e paginaÃ§Ã£o | nÃ£o |
| `GET` | `/leads/{lead_id}` | Obter um lead por id | nÃ£o |
| `POST` | `/leads` | Capturar lead com detecÃ§Ã£o de duplicidade | nÃ£o |
| `POST` | `/leads/check-duplicates` | Verificar se o payload jÃ¡ existe | nÃ£o |
| `POST` | `/leads/{lead_id}/assign` | Atribuir lead a um representante | nÃ£o |
| `POST` | `/leads/{lead_id}/status` | Atualizar status e motivo de desqualificaÃ§Ã£o | nÃ£o |
| `GET` | `/campaigns` | Listar campanhas de aquisiÃ§Ã£o | nÃ£o |
| `GET` | `/sales-reps` | Listar representantes disponÃ­veis | nÃ£o |
| `GET` | `/products` | Listar produtos de interesse | nÃ£o |
| `GET` | `/instructor/leads/{lead_id}` | Lead com o label de ground truth | **sim** |
| `POST` | `/instructor/leads/{lead_id}/classify` | Revelar label do LLM | **sim** |

**Total: 11 operaÃ§Ãµes.**

### Como utilizar a API

**GET â€” listar e filtrar**

```bash
# primeira pÃ¡gina
curl -s -H "X-Lab-Group: grupo-alfa" "$BASE/api/v1/labs/cases/01/leads?limit=2"

# leads novos de SÃ£o Paulo para startups, ordenados por data
curl -s "$BASE/api/v1/labs/cases/01/leads?status=NOVO&regiao=SP&segmento=startup&sort=created_at&order=desc"

# busca livre
curl -s "$BASE/api/v1/labs/cases/01/leads?search=Granito"

#VER um lead
curl -s "$BASE/api/v1/labs/cases/01/leads/LEAD-000001"

# catÃ¡logo de apoio: quem pode receber o lead
curl -s "$BASE/api/v1/labs/cases/01/sales-reps"
curl -s "$BASE/api/v1/labs/cases/01/campaigns"
curl -s "$BASE/api/v1/labs/cases/01/products"
```

**POST â€” capturar, checar duplicidade, atribuir e qualificar**

```bash
# 1. verificar duplicidade antes de criar (nÃ£o grava nada)
curl -s -X POST "$BASE/api/v1/labs/cases/01/leads/check-duplicates" \
  -H "Content-Type: application/json" \
  -d '{"email":"lead.0001@example.com","origem":"site"}'
# -> {"duplicate_key":"lead.0001@example.com","is_duplicate":true,"match_reason":"email", ...}

# 2. capturar o lead
curl -s -X POST "$BASE/api/v1/labs/cases/01/leads" \
  -H "Content-Type: application/json" -H "X-Lab-Group: grupo-alfa" \
  -d '{
        "nome":"Ana Lima","empresa":"Empresa X",
        "email":"ana.lima@example.com","telefone":"(11) 98888-1234",
        "origem":"site","segmento":"startup","regiao":"SP",
        "produto_interesse":"PROD-01","mensagem":"Quero uma proposta."
      }'
# -> 201 {"lead_id":"LEAD-001085","status":"NOVO","duplicate_key":"ana.lima@example.com", ...}
# -> 409 {"detail":"Duplicate lead detected"} se o e-mail/telefone jÃ¡ existir

# 3. atribuir a um representante
curl -s -X POST "$BASE/api/v1/labs/cases/01/leads/LEAD-000001/assign" \
  -H "Content-Type: application/json" -d '{"responsavel":"SR-01"}'

# 4. qualificar
curl -s -X POST "$BASE/api/v1/labs/cases/01/leads/LEAD-000001/status" \
  -H "Content-Type: application/json" \
  -d '{"status":"CONVERTIDO","qualificado":true}'

# 5. desqualificar com motivo
curl -s -X POST "$BASE/api/v1/labs/cases/01/leads/LEAD-000001/status" \
  -H "Content-Type: application/json" \
  -d '{"status":"DESQUALIFICADO","qualificado":false,"motivo_desqualificacao":"Sem orcamento aprovado"}'
```

### IDs, enums e volumes

| Item | Valor |
|---|---|
| Tabela principal | `Lead` â€” 1.084 registros |
| Total do grupo | 1.122 registros em 4 tabelas (`Lead`, `SalesRep`, `Campaign`, `Product`) |
| `lead_id` | `LEAD-000001` |
| `campaign_id` | `CMP-001` (12 campanhas) |
| `sales_rep_id` | `SR-01` (14 representantes) |
| `product_id` | `PROD-01` (12 produtos) |
| `customer_id` de exemplo | `CUS-1001` (API original) |

---

# Grupo 02 â€” IngestÃ£o de taxas do mercado primÃ¡rio

### Contexto de negÃ³cio

O time de tesouraria recebe planilhas XLSX de taxas do mercado primÃ¡rio. Cada
linha da planilha vira um registro de taxa com indexador, CNPJ do emissor,
competÃªncia e vencimento. O exercÃ­cio Ã© cadastrar o arquivo, listar as linhas
ingeridas, filtrar por indexador ou competÃªncia e baixar o XLSX determinÃ­stico.

### Base URL

```bash
https://tool-automation-fiap-production.up.railway.app/api/v1/labs/cases/02
```

### VariÃ¡veis

| Onde | VariÃ¡vel | Valores reais |
|---|---|---|
| path | `rate_id` | `RATE-000001` (6 dÃ­gitos) |
| path | `file_id` | `FILE-0001` (4 dÃ­gitos) |
| query | `indexador` | nome do indexador, ex. `SELIC` |
| query | `mes` | competÃªncia em `YYYY-MM`, ex. `2024-01` |
| query | `status` | status da linha, ex. `VALIDO` |
| query | `search` | case-insensitive em `emissor`, `cnpj`, `indexador`, `observacao` |
| body `POST /files` | `nome_arquivo` **obrigatÃ³rio** | ex. `taxas_2026_09.xlsx` |
| body `POST /files` | `origem` **obrigatÃ³rio** | ex. `tesouraria` |
| body `POST /files` | `status` | padrÃ£o `RECEIVED` |
| body `POST /files` | `created_at` | opcional |

### Endpoints

| MÃ©todo | Path | DescriÃ§Ã£o | Instrutor |
|---|---|---|---|
| `GET` | `/rates` | Listar taxas do mercado primÃ¡rio | nÃ£o |
| `GET` | `/rates/{rate_id}` | Obter uma taxa por id | nÃ£o |
| `GET` | `/files` | Listar arquivos e status de processamento | nÃ£o |
| `GET` | `/files/{file_id}` | Obter um arquivo por id | nÃ£o |
| `POST` | `/files` | Registrar novo arquivo de ingestÃ£o | nÃ£o |
| `GET` | `/files/{file_id}/download` | Baixar o XLSX determinÃ­stico | nÃ£o |

**Total: 6 operaÃ§Ãµes.**

### Como utilizar a API

**GET â€” listar, filtrar e baixar**

```bash
# todas as taxas, primeira pÃ¡gina
curl -s "$BASE/api/v1/labs/cases/02/rates?limit=2"

# sÃ³ SELIC
curl -s "$BASE/api/v1/labs/cases/02/rates?indexador=SELIC"

# competÃªncia especÃ­fica
curl -s "$BASE/api/v1/labs/cases/02/rates?mes=2024-01"

# buscar por emissor
curl -s "$BASE/api/v1/labs/cases/02/rates?search=Kaete"

# uma taxa
curl -s "$BASE/api/v1/labs/cases/02/rates/RATE-000001"

# arquivos processados
curl -s "$BASE/api/v1/labs/cases/02/files?status=PROCESSED"

# BAIXAR O XLSX (use -OJ, nÃ£o res.json())
curl -sOJ "$BASE/api/v1/labs/cases/02/files/FILE-0001/download"
# grava como mercado_primario_0001.xlsx
```

**POST â€” registrar um arquivo de ingestÃ£o**

```bash
curl -s -X POST "$BASE/api/v1/labs/cases/02/files" \
  -H "Content-Type: application/json" -H "X-Lab-Group: grupo-alfa" \
  -d '{"nome_arquivo":"taxas_2026_09.xlsx","origem":"tesouraria"}'
# -> 201 {"file_id":"FILE-0025","nome_arquivo":"taxas_2026_09.xlsx",
#          "origem":"tesouraria","status":"RECEIVED","records_valid":0,"records_invalid":0, ...}
```

### IDs, enums e volumes

| Item | Valor |
|---|---|
| Tabela principal | `PrimaryMarketRate` â€” 1.176 registros |
| Total do grupo | 1.205 registros em 3 tabelas (`PrimaryMarketRate`, `IngestionFile`, `IndexerMapping`) |
| `rate_id` | `RATE-000001` |
| `file_id` | `FILE-0001` (24 arquivos) |
| `indexador` | `SELIC` |
| `status` da linha | `VALIDO` |
| `Content-Type` do download | `â€¦officedocument.spreadsheetml.sheet` (XLSX) |

---

# Grupo 03 â€” RevOps: carga de oportunidades no Bitrix24

### Contexto de negÃ³cio

O time de Revenue Operations recebe uma lista de oportunidades em texto livre â€”
um e-mail colado, sem estrutura. O trabalho Ã© parsear essa lista, quebrar em
oportunidades, validar cada linha (CNPJ, valor, produto mapeado para um
pipeline) e sÃ³ entÃ£o sincronizar Deals e contatos no Bitrix24. A mesma carga nÃ£o
pode criar Deals duplicados, e Ã© para isso que existe a idempotÃªncia.

### Base URL

```bash
https://tool-automation-fiap-production.up.railway.app/api/v1/labs/cases/03
```

### VariÃ¡veis

| Onde | VariÃ¡vel | Valores reais |
|---|---|---|
| path | `load_id` | `LOAD-0001` â€” **4 dÃ­gitos**, e o campo na resposta se chama `carga_id` |
| path | `opportunity_id` | `OPP-000001` |
| query `GET /loads` | `status` | status da carga |
| query `GET /loads` | `requester_email` | ex. `revops.01@example.com` |
| query `GET /opportunities` | `stage` | ex. `novo` |
| query `GET /opportunities` | `carga_id`, `produto`, `search` | `produto` ex. `CRM Enterprise` |
| query `GET /load-logs` | `carga_id`, `level` | `level` âˆˆ `INFO`, `WARN`, `ERROR` |
| query `GET /crm-deals` | `carga_id`, `pipeline_codigo` | ex. `PIPE-ENT` |
| query `GET /crm-contacts` | `search` | case-insensitive em `nome`, `empresa`, `email` |
| query `GET /authorized-requesters` | `active_only` | padrÃ£o `false` |
| query `GET /pipeline-maps` | `active_only` | padrÃ£o `false` |
| body `POST /loads` | `requester_email` **obrigatÃ³rio** | deve ser um solicitante autorizado |
| body `POST /loads` | `lista_free_text` **obrigatÃ³rio** | linhas separadas por `\n`, campos separados por `\|` |
| body `POST /opportunities/{id}/validate` | `requested_by` | padrÃ£o `manual-review` |
| header | `Idempotency-Key` | **opcional**, sÃ³ este grupo dos labs |

### Endpoints

| MÃ©todo | Path | DescriÃ§Ã£o | Instrutor |
|---|---|---|---|
| `GET` | `/loads` | Listar cargas com status e idempotÃªncia | nÃ£o |
| `GET` | `/loads/{load_id}` | Obter uma carga por id | nÃ£o |
| `POST` | `/loads` | Parsear lista em texto livre para Deals e contatos | nÃ£o |
| `GET` | `/loads/{load_id}/crm-sync` | Deals criados para uma carga | nÃ£o |
| `GET` | `/load-logs` | Logs de processamento | nÃ£o |
| `GET` | `/opportunities` | Listar oportunidades derivadas | nÃ£o |
| `GET` | `/opportunities/{opportunity_id}` | Obter uma oportunidade | nÃ£o |
| `POST` | `/opportunities/{opportunity_id}/validate` | Reexecutar validaÃ§Ã£o determinÃ­stica | nÃ£o |
| `GET` | `/crm-contacts` | Contatos criados no CRM | nÃ£o |
| `GET` | `/crm-deals` | Deals criados de oportunidades vÃ¡lidas | nÃ£o |
| `GET` | `/pipeline-maps` | Mapeamentos produtoâ†’pipeline | nÃ£o |
| `GET` | `/authorized-requesters` | Solicitantes autorizados | nÃ£o |

**Total: 12 operaÃ§Ãµes.**

### Como utilizar a API

**GET â€” carga, logs e sincronizaÃ§Ã£o**

```bash
curl -s "$BASE/api/v1/labs/cases/03/loads?limit=2"
curl -s "$BASE/api/v1/labs/cases/03/loads/LOAD-0001"
curl -s "$BASE/api/v1/labs/cases/03/loads/LOAD-0001/crm-sync"

# logs de erro de uma carga
curl -s "$BASE/api/v1/labs/cases/03/load-logs?carga_id=LOAD-0001&level=ERROR"

# oportunidades de uma carga
curl -s "$BASE/api/v1/labs/cases/03/opportunities?carga_id=LOAD-0001"
curl -s "$BASE/api/v1/labs/cases/03/opportunities/OPP-000001"

# o que foi para o CRM
curl -s "$BASE/api/v1/labs/cases/03/crm-contacts?limit=2"
curl -s "$BASE/api/v1/labs/cases/03/crm-deals?pipeline_codigo=PIPE-ENT&limit=2"

# tabelas de apoio
curl -s "$BASE/api/v1/labs/cases/03/pipeline-maps?active_only=true"
curl -s "$BASE/api/v1/labs/cases/03/authorized-requesters?active_only=true"
```

**POST â€” enviar a lista e validar as linhas**

```bash
# 1. enviar a lista em texto livre (use Idempotency-Key para nao duplicar deals)
curl -s -X POST "$BASE/api/v1/labs/cases/03/loads" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: carga-2026-09-26-001" \
  -H "X-Lab-Group: grupo-alfa" \
  -d '{
        "requester_email":"revops.01@example.com",
        "lista_free_text":"Paranaiba Construcoes | 50.203.779/0001-10 | CRM Enterprise | 89682.57 | Karina Peixoto | karina.peixoto59@example.com | novo"
      }'
# -> 201 {"carga_id":"LOAD-0049","requester_email":"revops.01@example.com",
#          "chave_idempotencia":"...", ...}

# formato de cada linha: empresa | cnpj | produto | valor | contato | email | stage

# 2. validar uma oportunidade
curl -s -X POST "$BASE/api/v1/labs/cases/03/opportunities/OPP-000001/validate" \
  -H "Content-Type: application/json" \
  -d '{"requested_by":"manual-review"}'
# -> {"validation_id":"VAL-000001","cnpj_valido":true,"valor_valido":true,
#     "produto_mapeado":true,"motivo":"Linha pronta para sincronizacao no CRM.", ...}
```

### IDs, enums e volumes

| Item | Valor |
|---|---|
| Tabela principal | `Opportunity` â€” 1.152 registros |
| Total do grupo | 4.440 registros em 9 tabelas |
| `carga_id` (path `load_id`) | `LOAD-0001` â€” 48 cargas |
| `opportunity_id` | `OPP-000001` |
| `contact_id` | `CTT-000001` â€” 1.152 contatos |
| `deal_id` | `DEAL-000001` â€” 768 deals |
| `requester_id` | `REQ-001` â€” 12 solicitantes |
| `map_id` | `MAP-001` â€” 6 mapeamentos produtoâ†’pipeline |
| `pipeline_codigo` | `PIPE-ENT` (produto `CRM Enterprise`) |
| `stage` | `novo` (e `qualificado`, `proposta`, â€¦) |
| `log_id` | `LOG-000001` â€” 144 logs |
| `bitrix_id` | `BTRX-392341DCF075` |

---

# Grupo 04 â€” Atendimento multicanal

### Contexto de negÃ³cio

O contact center recebe mensagens de vÃ¡rios canais (WhatsApp, e-mail, chat,
Instagram, telefone, formulÃ¡rio web) sobre o mesmo assunto. O exercÃ­cio Ã©
triar cada mensagem: inferir a intenÃ§Ã£o, calcular prioridade e SLA, rotear para o
departamento correto e resolver. A intenÃ§Ã£o e a confianÃ§a reais ficam
escondidas â€” sÃ³ o endpoint de instrutor revela.

### Base URL

```bash
https://tool-automation-fiap-production.up.railway.app/api/v1/labs/cases/04
```

### VariÃ¡veis

| Onde | VariÃ¡vel | Valores reais |
|---|---|---|
| path | `event_id` | `EVT-000001` (6 dÃ­gitos) |
| path/query | `departamento` | id do departamento, `DEP-01` a `DEP-08` |
| query | `canal` | `whatsapp`, `email`, `chat`, `instagram`, `phone`, `web_form` |
| query | `prioridade` | `P1`, `P2`, `P3`, `P4` |
| query | `status` | `novo`, `roteado`, `resolvido` |
| query | `has_department` | `true` = sÃ³ roteados, `false` = sÃ³ nÃ£o roteados |
| query | `search` | case-insensitive em `customer_id`, `mensagem` |
| query `GET /departments` | `active_only` | padrÃ£o `false` |
| body `POST /customer-events` | `customer_id`, `canal`, `mensagem` **obrigatÃ³rios** | â€” |
| body `POST /customer-events` | `impacto`, `urgencia` **obrigatÃ³rios** | **`alto`, `medio`, `baixo`** (sem acento, sem "a") |
| body `POST /customer-events` | `created_at` | opcional |
| body `POST .../route` | `departamento` **obrigatÃ³rio** | `DEP-01` a `DEP-08` |
| body `POST .../resolve` | `status` | padrÃ£o `resolvido`; `resolved_at` opcional |

> **AtenÃ§Ã£o:** `impacto` e `urgencia` aceitam apenas `alto`, `medio`, `baixo`.
> Valores como `"alto"`/`"alta"` erram: a API responde
> `422 {"detail":"Impacto e urgencia devem ser alto, medio ou baixo"}`.
> A prioridade do evento Ã© **calculada** pelo backend a partir desses dois
> campos â€” nÃ£o envie `prioridade`.

### Endpoints

| MÃ©todo | Path | DescriÃ§Ã£o | Instrutor |
|---|---|---|---|
| `GET` | `/customer-events` | Listar eventos sem expor labels de instrutor | nÃ£o |
| `GET` | `/customer-events/{event_id}` | Obter um evento | nÃ£o |
| `GET` | `/customer-events/stats` | Agregar por canal, intenÃ§Ã£o e prioridade | nÃ£o |
| `POST` | `/customer-events` | Registrar intake de evento multicanal | nÃ£o |
| `POST` | `/customer-events/{event_id}/route` | Atribuir evento a um departamento ativo | nÃ£o |
| `POST` | `/customer-events/{event_id}/resolve` | Resolver e carimbar tempo de resoluÃ§Ã£o | nÃ£o |
| `GET` | `/departments` | Departamentos disponÃ­veis para roteamento | nÃ£o |
| `GET` | `/instructor/customer-events/{event_id}` | Revelar intenÃ§Ã£o e confianÃ§a ocultas | **sim** |

**Total: 8 operaÃ§Ãµes.**

### Como utilizar a API

**GET â€” fila de atendimento**

```bash
curl -s "$BASE/api/v1/labs/cases/04/customer-events?limit=2"

# sÃ³ o que ainda nÃ£o foi roteado, prioridade alta
curl -s "$BASE/api/v1/labs/cases/04/customer-events?has_department=false&prioridade=P1"

# por canal
curl -s "$BASE/api/v1/labs/cases/04/customer-events?canal=whatsapp"

# um evento
curl -s "$BASE/api/v1/labs/cases/04/customer-events/EVT-000001"

# agregados
curl -s "$BASE/api/v1/labs/cases/04/customer-events/stats"

# departamentos que aceitam roteamento
curl -s "$BASE/api/v1/labs/cases/04/departments?active_only=true"
```

**POST â€” intake, roteamento e resoluÃ§Ã£o**

```bash
# 1. registrar o evento
curl -s -X POST "$BASE/api/v1/labs/cases/04/customer-events" \
  -H "Content-Type: application/json" -H "X-Lab-Group: grupo-alfa" \
  -d '{
        "customer_id":"CUS-LAB-04000",
        "canal":"whatsapp",
        "mensagem":"Quero cancelar minha assinatura.",
        "impacto":"alto",
        "urgencia":"alto"
      }'
# -> 201 {"event_id":"EVT-001145","prioridade":"P1","sla_horas":4,"status":"novo", ...}

# 2. ver os departamentos e rotear
curl -s "$BASE/api/v1/labs/cases/04/departments?active_only=true"
curl -s -X POST "$BASE/api/v1/labs/cases/04/customer-events/EVT-000001/route" \
  -H "Content-Type: application/json" -d '{"departamento":"DEP-01"}'
# -> status passa a "roteado"

# 3. resolver
curl -s -X POST "$BASE/api/v1/labs/cases/04/customer-events/EVT-000001/resolve" \
  -H "Content-Type: application/json" -d '{"status":"resolvido"}'
```

### IDs, enums e volumes

| Item | Valor |
|---|---|
| Tabela principal | `CustomerEvent` â€” 1.144 registros |
| Total do grupo | 1.152 registros em 2 tabelas |
| `event_id` | `EVT-000001` |
| `department_id` | `DEP-01` a `DEP-08` (8 departamentos) |
| Nomes dos departamentos | `Retencao`, `Pos-Venda`, `Financeiro`, `Ouvidoria`, `Relacionamento`, `Especialistas de Produto`, `Expansao`, `Fila Desativada` |
| `customer_id` de exemplo | `CUS-LAB-04000` |
| `prioridade` â†’ SLA | `P1` â†’ 4h, `P3` â†’ 16h |
| `impacto` / `urgencia` | `alto`, `medio`, `baixo` |

---

# Grupo 05 â€” Atendimento pos-venda e-commerce

### Contexto de negÃ³cio

Depois da compra, o cliente entra em contato por vÃ¡rios motivos: atraso,
rastreio, defeito, troca, dÃºvida de uso ou segunda via de fatura. O time de
pÃ³s-venda recebe a mensagem, classifica a intenÃ§Ã£o, identifica o cliente por CPF
ou telefone para vincular o pedido, abre um ticket com SLA e responde com um
template. A intenÃ§Ã£o real fica oculta para vocÃª comparar.

### Base URL

```bash
https://tool-automation-fiap-production.up.railway.app/api/v1/labs/cases/05
```

### VariÃ¡veis

| Onde | VariÃ¡vel | Valores reais |
|---|---|---|
| path | `message_id` | `MSG-PV-000001` (prefixo `MSG-PV-`) |
| path | `ticket_id` | `TCK-PV-000001` |
| path | `order_id` | `PV-000001` |
| query `GET /messages` | `intencao` | see `intencao` abaixo |
| query `GET /messages` | `com_pedido` | `true` = mensagens jÃ¡ vinculadas a pedido |
| query `GET /messages` | `search` | case-insensitive em dados do cliente, order id e texto |
| query `GET /tickets` | `prioridade` | `alta`, `media`, `baixa` |
| query `GET /tickets` | `status` | `ABERTO`, `AGUARDANDO_IDENTIFICACAO`, `RESPONDIDO` |
| query `GET /orders` | `customer_id`, `status` | ex. `CUS-PV-00001` |
| query `GET /shipments` | `status`, `order_id`, `transportadora` | ex. `em_transito` |
| query `GET /customers` | `cpf`, `telefone`, `search` | â€” |
| query `GET /response-templates` | `intencao`, `ativo` | â€” |
| query `GET /orders/search` | `cpf` **ou** `telefone` | se o CPF faltar, usa o telefone |
| body `POST /messages` | `texto` **obrigatÃ³rio** | demais campos (`customer_name`, `cpf`, `telefone`, `email`) opcionais |
| body `POST .../triage` | `intencao` **obrigatÃ³rio** | `rastreio_pedido`, `reclamacao_atraso`, `defeito_produto`, `troca_produto`, `duvida_uso`, `fatura_segunda_via` |
| body `POST .../triage` | `cpf`, `telefone`, `order_id` | opcionais; use para identificar o cliente |
| body `POST .../respond` | `template_id` **obrigatÃ³rio** | `TPL-0001` a `TPL-0006` (e `TPL-0091`, `TPL-0092`) |
| body `POST .../respond` | `resposta_manual` | opcional; sobrepÃµe o texto do template |

### Endpoints

| MÃ©todo | Path | DescriÃ§Ã£o | Instrutor |
|---|---|---|---|
| `GET` | `/messages` | Listar mensagens com filtros e paginaÃ§Ã£o | nÃ£o |
| `POST` | `/messages` | Registrar mensagem recebida | nÃ£o |
| `POST` | `/messages/{message_id}/triage` | Classificar, priorizar e vincular pedido | nÃ£o |
| `GET` | `/instructor/messages/{message_id}` | Mensagem com label de intenÃ§Ã£o oculto | **sim** |
| `GET` | `/tickets` | Listar tickets | nÃ£o |
| `GET` | `/tickets/{ticket_id}` | Obter um ticket | nÃ£o |
| `POST` | `/tickets/{ticket_id}/respond` | Responder com template, idempotente | nÃ£o |
| `GET` | `/orders` | Listar pedidos | nÃ£o |
| `GET` | `/orders/search` | Buscar por CPF ou telefone | nÃ£o |
| `GET` | `/orders/{order_id}` | Obter um pedido | nÃ£o |
| `GET` | `/customers` | Listar clientes | nÃ£o |
| `GET` | `/shipments` | Listar envios | nÃ£o |
| `GET` | `/response-templates` | Templates de resposta | nÃ£o |
| `GET` | `/stats` | Agregar por intenÃ§Ã£o, prioridade e status | nÃ£o |

**Total: 14 operaÃ§Ãµes.**

> `GET /stats` Ã© uma **rota compartilhada** com o grupo 08. Respondendo ao grupo
> 05, devolve agregados de mensagens e tickets; respondendo ao grupo 08, devolve
> agregados de desbloqueio. Para qualquer outro grupo, **404**.

### Como utilizar a API

**GET â€” mensagens, tickets e pedidos**

```bash
curl -s "$BASE/api/v1/labs/cases/05/messages?limit=2"
curl -s "$BASE/api/v1/labs/cases/05/messages/MSG-PV-000001"

# mensagens que jÃ¡ tÃªm pedido vinculado
curl -s "$BASE/api/v1/labs/cases/05/messages?com_pedido=true"

# tickets abertos de prioridade alta
curl -s "$BASE/api/v1/labs/cases/05/tickets?status=ABERTO&prioridade=alta"
curl -s "$BASE/api/v1/labs/cases/05/tickets/TCK-PV-000001"

# identificar o cliente e achar o pedido
curl -s "$BASE/api/v1/labs/cases/05/orders/search?cpf=142.570.978-84"
curl -s "$BASE/api/v1/labs/cases/05/orders?customer_id=CUS-PV-00001"
curl -s "$BASE/api/v1/labs/cases/05/orders/PV-000001"

# envios e templates
curl -s "$BASE/api/v1/labs/cases/05/shipments?order_id=PV-000001"
curl -s "$BASE/api/v1/labs/cases/05/response-templates"

# agregados (rota compartilhada com o grupo 08)
curl -s "$BASE/api/v1/labs/cases/05/stats"
```

**POST â€” registrar, triar e responder**

```bash
# 1. registrar a mensagem
curl -s -X POST "$BASE/api/v1/labs/cases/05/messages" \
  -H "Content-Type: application/json" -H "X-Lab-Group: grupo-alfa" \
  -d '{
        "customer_name":"Rafael Azevedo",
        "cpf":"111.444.777-35",
        "telefone":"(11) 91234-5678",
        "email":"rafael.azevedo@example.com",
        "texto":"Comprei para presentear e o pedido nao chegou no prazo prometido."
      }'
# -> 201 {"message_id":"MSG-PV-001141", ...}

# 2. triar: classificar a intencao e vincular o pedido
curl -s -X POST "$BASE/api/v1/labs/cases/05/messages/MSG-PV-000001/triage" \
  -H "Content-Type: application/json" \
  -d '{"intencao":"rastreio_pedido","cpf":"111.444.777-35","order_id":"PV-000001"}'
# -> 200 {"ticket_id":"TCK-PV-000001","customer_id":"CUS-PV-00001",
#          "prioridade":"media","sla_horas":12,"resposta_template_id":"TPL-0003",
#          "status":"ABERTO", ...}

# 3. ver os templates e responder o ticket
curl -s "$BASE/api/v1/labs/cases/05/response-templates"
curl -s -X POST "$BASE/api/v1/labs/cases/05/tickets/TCK-PV-000001/respond" \
  -H "Content-Type: application/json" -d '{"template_id":"TPL-0001"}'
# -> 200 status "RESPONDIDO"
```

### IDs, enums e volumes

| Item | Valor |
|---|---|
| Tabela principal | `Ticket` â€” 1.140 registros |
| Total do grupo | 4.866 registros em 6 tabelas |
| `message_id` | `MSG-PV-000001` â€” 1.140 mensagens |
| `ticket_id` | `TCK-PV-000001` â€” 1.140 tickets |
| `order_id` | `PV-000001` â€” 980 pedidos |
| `customer_id` | `CUS-PV-00001` â€” 720 clientes |
| `shipment_id` | `SHP-PV-000001` â€” 878 envios |
| `template_id` | `TPL-0001` â€” 8 templates |
| `intencao` | `rastreio_pedido`, `reclamacao_atraso`, `defeito_produto`, `troca_produto`, `duvida_uso`, `fatura_segunda_via` |
| `prioridade` do ticket | `alta` (8h), `media` (12h), `baixa` |
| `status` do ticket | `ABERTO`, `AGUARDANDO_IDENTIFICACAO`, `RESPONDIDO` |
| `codigo_rastreio` | `BRPV0000000001` |

---

# Grupo 06 â€” Purchase Order

### Contexto de negÃ³cio

Uma solicitaÃ§Ã£o de compra chega por e-mail, em texto livre. O trabalho Ã© extrair
CAPEX, fornecedor, descriÃ§Ã£o e valor do corpo do e-mail, checar se o orÃ§amento
CAPEX tem saldo, converter a solicitaÃ§Ã£o em uma purchase order e conduzir o fluxo
de aprovaÃ§Ã£o por etapas. Aprovar rejeita e libera o orÃ§amentocommitted.

### Base URL

```bash
https://tool-automation-fiap-production.up.railway.app/api/v1/labs/cases/06
```

### VariÃ¡veis

| Onde | VariÃ¡vel | Valores reais |
|---|---|---|
| path | `request_id` | `EML-000001` (id do e-mail) |
| path | `purchase_order_number` | `PO-000001` â€” **o campo na resposta se chama `purchaseOrderNumber`** |
| path | `capex_number` | `CAPEX-0001` â€” campo `capexNumber` |
| query `GET /purchase-orders` | `status` | `RASCUNHO`, `ENVIADA_APROVACAO`, `APROVADA`, `REJEITADA`, `CONVERTIDA` |
| query | `capexNumber`, `supplierId` | `SUP-0001` a `SUP-0090` |
| query `GET /purchase-requests` | `status` | ex. `EM_ANALISE`, `APROVADO` |
| query `GET /vendors` | `categoria`, `ativo` | ex. `hardware` |
| query `GET /budgets` | `centro_custo` | ex. `CC-0200` |
| query `GET /approvals` | `purchaseOrderNumber`, `decisao` | `APROVADO`, `REJEITADO` |
| query `GET /notifications` | `canal`, `lida` | `email` |
| body `POST /email-requests` | `remetente`, `assunto`, `corpo` **obrigatÃ³rios** | ver formato abaixo |
| body `POST .../approve` e `/reject` | `stage` **obrigatÃ³rio** | inteiro; comeÃ§a em `1` |
| body `POST .../approve` e `/reject` | `aprovador` **obrigatÃ³rio** | ex. `gerente.01` |
| body `POST .../approve` e `/reject` | `comentario` | opcional |

> **AtenÃ§Ã£o â€” o corpo do e-mail Ã© parseado por regex.** O texto precisa conter
> os quatro rÃ³tulos, sem palavras extras: `CAPEX-0001`, `Fornecedor: <nome>`,
> `Itens: <descricao>` e `Valor total: R$ <valor>`. Um `de` no meio
> (`Montante estimado de R$ ...`) faz a extraÃ§Ã£o falhar com
> `422 {"detail":"O corpo do e-mail nao contem dados deCompra extraiveis"}`.

> **AtenÃ§Ã£o â€” campos em camelCase.** As respostas deste grupo usam
> `purchaseOrderNumber`, `capexNumber` e `supplierId`, enquanto o *path param* Ã©
> `purchase_order_number` e o *body param* de aprovaÃ§Ã£o Ã© `stage` + `aprovador`.

### Endpoints

| MÃ©todo | Path | DescriÃ§Ã£o | Instrutor |
|---|---|---|---|
| `GET` | `/email-requests` | Listar e-mails de solicitaÃ§Ã£o | nÃ£o |
| `GET` | `/email-requests/{request_id}` | Obter um e-mail | nÃ£o |
| `POST` | `/email-requests` | Registrar e-mail com dados extraÃ­veis | nÃ£o |
| `POST` | `/email-requests/{request_id}/extract` | Extrair solicitaÃ§Ã£o por parsing determinÃ­stico | nÃ£o |
| `GET` | `/purchase-requests` | Listar solicitaÃ§Ãµes extraÃ­das | nÃ£o |
| `POST` | `/purchase-requests/{request_id}/check-budget` | Verificar saldo do orÃ§amento | nÃ£o |
| `POST` | `/purchase-requests/{request_id}/purchase-order` | Criar PO quando hÃ¡ saldo | nÃ£o |
| `GET` | `/purchase-orders` | Listar purchase orders | nÃ£o |
| `GET` | `/purchase-orders/{purchase_order_number}` | Obter uma PO por nÃºmero | nÃ£o |
| `GET` | `/purchase-orders/{purchase_order_number}/status` | Resumo do workflow da PO | nÃ£o |
| `POST` | `/purchase-orders/{purchase_order_number}/submit` | Enviar rascunho para aprovaÃ§Ã£o | nÃ£o |
| `POST` | `/purchase-orders/{purchase_order_number}/approve` | Aprovar etapa por etapa | nÃ£o |
| `POST` | `/purchase-orders/{purchase_order_number}/reject` | Rejeitar e liberar orÃ§amento | nÃ£o |
| `GET` | `/budgets` | Listar orÃ§amentos CAPEX | nÃ£o |
| `GET` | `/budgets/{capex_number}` | Obter orÃ§amento com saldo e comprometido | nÃ£o |
| `GET` | `/vendors` | Listar fornecedores | nÃ£o |
| `GET` | `/approvals` | Listar decisÃµes de aprovaÃ§Ã£o | nÃ£o |
| `GET` | `/notifications` | Listar notificaÃ§Ãµes do workflow | nÃ£o |

**Total: 18 operaÃ§Ãµes.**

### Como utilizar a API

**GET â€” solicitaÃ§Ãµes, orÃ§amentos e o fluxo da PO**

```bash
curl -s "$BASE/api/v1/labs/cases/06/email-requests?limit=2"
curl -s "$BASE/api/v1/labs/cases/06/email-requests/EML-000001"

# solicitaÃ§Ãµes extraÃ­das
curl -s "$BASE/api/v1/labs/cases/06/purchase-requests?status=EM_ANALISE"

# POs em rascunho (as que vocÃª pode submeter)
curl -s "$BASE/api/v1/labs/cases/06/purchase-orders?status=RASCUNHO&limit=2"

# uma PO e o resumo do workflow
curl -s "$BASE/api/v1/labs/cases/06/purchase-orders/PO-000001"
curl -s "$BASE/api/v1/labs/cases/06/purchase-orders/PO-000001/status"

# orÃ§amento com saldo e comprometido
curl -s "$BASE/api/v1/labs/cases/06/budgets/CAPEX-0001"
curl -s "$BASE/api/v1/labs/cases/06/vendors?categoria=hardware&ativo=true"

# decisÃµes e notificaÃ§Ãµes
curl -s "$BASE/api/v1/labs/cases/06/approvals?purchaseOrderNumber=PO-000001"
curl -s "$BASE/api/v1/labs/cases/06/notifications?canal=email&lida=false"
```

**POST â€” intake, extraÃ§Ã£o, orÃ§amento e aprovaÃ§Ã£o**

```bash
# 1. registrar o e-mail (o corpo precisa ter os 4 rotulos)
curl -s -X POST "$BASE/api/v1/labs/cases/06/email-requests" \
  -H "Content-Type: application/json" -H "X-Lab-Group: grupo-alfa" \
  -d '{
        "remetente":"compras@example.com",
        "assunto":"Solicitacao de compra CAPEX CAPEX-0101",
        "corpo":"Solicito abertura de compra. CAPEX CAPEX-0101. Fornecedor: Alfa Tecnologia. Itens: 5 notebooks. Valor total: R$ 12.500,00."
      }'
# -> 201 {"request_id":"EML-001121","processado":false,"purchase_request_id":null, ...}

# 2. extrair a solicitation (chamada explicita separada; o passo 1 apenas registra)
curl -s -X POST "$BASE/api/v1/labs/cases/06/email-requests/EML-001121/extract" \
  -H "Content-Type: application/json"
# -> 200 {"id":"PR-001121","email_request_id":"EML-001121","capexNumber":"CAPEX-0101",
#          "supplierId":"SUP-0060","descricao":"5 notebooks","valor_estimado":12500.0,
#          "status":"RECEBIDO", ...}

# 3. checar o orÃ§amento (capture o id da resposta anterior)
curl -s -X POST "$BASE/api/v1/labs/cases/06/purchase-requests/PR-001121/check-budget" \
  -H "Content-Type: application/json"
# -> 200 {"purchase_request_id":"PR-001121","capexNumber":"CAPEX-0101",
#          "valor_estimado":12500.0,"saldo":238394.84,"approved":true,"missing_amount":0.0}

# 4. converter em PO, submeter e aprovar etapa a etapa
curl -s -X POST "$BASE/api/v1/labs/cases/06/purchase-requests/PR-001121/purchase-order" \
  -H "Content-Type: application/json"
# -> 201 {"purchaseOrderNumber":"PO-001121","request_id":"PR-001121", ...}

curl -s -X POST "$BASE/api/v1/labs/cases/06/purchase-orders/PO-001121/submit" \
  -H "Content-Type: application/json"
# -> status passa a "ENVIADA_APROVACAO"

curl -s -X POST "$BASE/api/v1/labs/cases/06/purchase-orders/PO-001121/approve" \
  -H "Content-Type: application/json" \
  -d '{"stage":1,"aprovador":"gerente.01","comentario":"Primeira aprovacao concluida."}'
# -> 200
```

> Use uma PO com `status=RASCUNHO` nos passos 4. Uma PO jÃ¡ decidida responde
> `409 {"detail":"Purchase order ja decidida"}`, e uma PO que nÃ£o estÃ¡ em
> `RASCUNHO` responde `409 {"detail":"A purchase order so pode ser submetida a
> partir de RASCUNHO"}`.

### IDs, enums e volumes

| Item | Valor |
|---|---|
| Tabela principal | `PurchaseOrder` â€” 1.120 registros |
| Total do grupo | 5.822 registros em 7 tabelas |
| `request_id` | `EML-000001` â€” 1.120 e-mails |
| `id` da solicitaÃ§Ã£o | `PR-000001` â€” 1.120 solicitaÃ§Ãµes |
| `purchaseOrderNumber` | `PO-000001` â€” 1.120 POs |
| `capexNumber` | `CAPEX-0001` â€” 240 orÃ§amentos |
| `supplierId` | `SUP-0001` â€” 90 fornecedores |
| `approval_id` | `APR-000001-1` â€” 1.235 decisÃµes |
| `id` da notificaÃ§Ã£o | `NTF-000001` â€” 897 notificaÃ§Ãµes |
| `status` da PO | `RASCUNHO`, `ENVIADA_APROVACAO`, `APROVADA`, `REJEITADA`, `CONVERTIDA` |
| `centro_custo` | `CC-0200` |

---

# Grupo 07 â€” CobranÃ§a financeira

### Contexto de negÃ³cio

O time de cobranÃ§a classifica tÃ­tulos vencidos por faixa de atraso, decide a aÃ§Ã£o
adequada (e-mail, SMS, ligaÃ§Ã£o, suspensÃ£o) a partir de regras de configuraÃ§Ã£o,
envia a cobranÃ§a, dÃ¡ baixa manual em tÃ­tulos vencidos e reprocessa falhas. O
endpoint de instrutor revela a decisÃ£o esperada de cada tÃ­tulo.

### Base URL

```bash
https://tool-automation-fiap-production.up.railway.app/api/v1/labs/cases/07
```

### VariÃ¡veis

| Onde | VariÃ¡vel | Valores reais |
|---|---|---|
| path | `receivable_id` | **`TIT-000001`** â€” o path param se chama `receivable_id`, mas o valor Ã© o `id_titulo` |
| path | `id_titulo` (query) | `TIT-000004` |
| query `GET /receivables` | `status` | `ABERTO`, `VENCIDO`, `PAGO`, `CANCELADO` |
| query `GET /receivables` | `faixa` | `em_dia`, `1-15`, `16-30`, `31-60`, `61-90`, `90+` |
| query `GET /receivables` | `overdue_only` | padrÃ£o `false` |
| query `GET /receivables` | `customer`, `search` | `customer_id` `CLI-00001` |
| query `GET /configs` | `ativo`, `acao` | `acao` âˆˆ `ENVIAR_EMAIL`, `ENVIAR_SMS`, `LIGAR`, `SUSPENDER` |
| query `GET /history` | `id_titulo`, `resultado` | `resultado` ex. `SUCESSO` |
| body `POST .../bulk-send` | `faixa` **obrigatÃ³rio** | uma das 6 faixas acima |
| body `POST .../bulk-send` | `limit` | padrÃ£o `100` |
| body `POST .../write-off` | `motivo` **obrigatÃ³rio** | texto livre |
| body `POST /process-retry` | â€” | sem body |

### Endpoints

| MÃ©todo | Path | DescriÃ§Ã£o | Instrutor |
|---|---|---|---|
| `GET` | `/receivables` | Listar recebÃ­veis com status e aging | nÃ£o |
| `GET` | `/receivables/{receivable_id}` | Obter um recebÃ­vel | nÃ£o |
| `GET` | `/receivables/aging` | RelatÃ³rio de aging em buckets SQL | nÃ£o |
| `GET` | `/receivables/{receivable_id}/collection-decision` | Qual aÃ§Ã£o de cobranÃ§a se aplica | nÃ£o |
| `POST` | `/receivables/{receivable_id}/send-collection` | Enviar aÃ§Ã£o, idempotente no mesmo dia | nÃ£o |
| `POST` | `/receivables/{receivable_id}/write-off` | Baixar recebÃ­vel para CANCELADO | nÃ£o |
| `POST` | `/receivables/bulk-send` | Lote por bucket com falha parcial | nÃ£o |
| `GET` | `/history` | Listar eventos do histÃ³rico de cobranÃ§a | nÃ£o |
| `GET` | `/configs` | Listar regras de configuraÃ§Ã£o | nÃ£o |
| `POST` | `/process-retry` | Retentar falhas de forma idempotente | nÃ£o |
| `GET` | `/instructor/receivables/{receivable_id}` | RecebÃ­vel com decisÃ£o de envio oculta | **sim** |

**Total: 11 operaÃ§Ãµes.**

> `GET /history` Ã© uma **rota compartilhada** com o grupo 08. Respondendo ao
> grupo 07, devolve o histÃ³rico de cobranÃ§a (`HIS-*`); respondendo ao grupo 08,
> devolve o histÃ³rico de desbloqueio (`UHI-*`). Para qualquer outro grupo,
> **404**.

### Como utilizar a API

**GET â€” aging, decisÃ£o e histÃ³rico**

```bash
curl -s "$BASE/api/v1/labs/cases/07/receivables?limit=2"

# sÃ³ vencidos, na faixa 16-30
curl -s "$BASE/api/v1/labs/cases/07/receivables?overdue_only=true&faixa=16-30"

# relatÃ³rio de aging por bucket
curl -s "$BASE/api/v1/labs/cases/07/receivables/aging"
# -> {"faixa":"1-15","quantidade":267,"valor_total":3955817.09}

# um tÃ­tulo e a aÃ§Ã£o que se aplica a ele
curl -s "$BASE/api/v1/labs/cases/07/receivables/TIT-000001"
curl -s "$BASE/api/v1/labs/cases/07/receivables/TIT-000001/collection-decision"

# regras de configuraÃ§Ã£o e histÃ³rico
curl -s "$BASE/api/v1/labs/cases/07/configs?ativo=true"
curl -s "$BASE/api/v1/labs/cases/07/history?id_titulo=TIT-000004"
```

**POST â€” cobranÃ§a unitÃ¡ria, em lote, baixa e retry**

```bash
# 1. enviar a aÃ§Ã£o de cobranÃ§a do tÃ­tulo
curl -s -X POST "$BASE/api/v1/labs/cases/07/receivables/TIT-000001/send-collection" \
  -H "Content-Type: application/json" -H "X-Lab-Group: grupo-alfa"
# -> 200 {"id":"HIS-001157","acao":"IGNORADO","resultado":"...", ...}
#    TIT-000001 ja esta PAGO, por isso o resultado e IGNORADO.
#    Um titulo vencido (ex. TIT-000004) retorna ENVIAR_EMAIL com SUCESSO.

# 2. ou em lote, por faixa de atraso
curl -s -X POST "$BASE/api/v1/labs/cases/07/receivables/bulk-send" \
  -H "Content-Type: application/json" \
  -d '{"faixa":"1-15","limit":5}'
# -> 200 {"processed":5,"success":4,"failed":0,"ignored":1,"outcomes":[...]}
#    Titulos ja pagos ou fora da regra retornam como IGNORADO.

# 3. dar baixa manual
curl -s -X POST "$BASE/api/v1/labs/cases/07/receivables/TIT-000001/write-off" \
  -H "Content-Type: application/json" \
  -d '{"motivo":"Cliente nao localizado apos 3 tentativas."}'
# -> 200 status passa a "CANCELADO"

# 4. reprocessar as falhas
curl -s -X POST "$BASE/api/v1/labs/cases/07/process-retry" \
  -H "Content-Type: application/json"
# -> 200 {"processed":13,"items":[...]}
```

### IDs, enums e volumes

| Item | Valor |
|---|---|
| Tabela principal | `Receivable` â€” 1.150 registros |
| Total do grupo | 1.450 registros em 3 tabelas |
| `id_titulo` (path `receivable_id`) | `TIT-000001` |
| `customer_id` | `CLI-00001` |
| `customer_document` | `70.970.559/0001-21` (CNPJ) |
| `config_id` | `CFG-0001` a `CFG-0005` (5 regras) |
| `id` do histÃ³rico | `HIS-000004` â€” 295 eventos |
| `status` do tÃ­tulo | `ABERTO`, `VENCIDO`, `PAGO`, `CANCELADO` |
| `faixa` | `em_dia`, `1-15`, `16-30`, `31-60`, `61-90`, `90+` |
| `acao` da regra | `ENVIAR_EMAIL`, `ENVIAR_SMS`, `LIGAR`, `SUSPENDER` |
| ConfiguraÃ§Ã£o por faixa | `1-15`â†’e-mail, `16-30`â†’SMS, `31-60`â†’ligaÃ§Ã£o, `61-90`â†’e-mail (escalada formal), `91+`â†’suspensÃ£o |

---

# Grupo 08 â€” Desbloqueio em confianÃ§a

### Contexto de negÃ³cio

Um cliente com serviÃ§o suspenso pede desbloqueio. O time de anÃ¡lise registra a
solicitaÃ§Ã£o, roda a consulta de crÃ©dito, aceita uma promessa de pagamento e
aplica a regra de decisÃ£o â€” liberar, liberar parcialmente ou negar. Se liberar,
o provisionamento Ã© um mock. O endpoint de instrutor revela a decisÃ£o esperada.

### Base URL

```bash
https://tool-automation-fiap-production.up.railway.app/api/v1/labs/cases/08
```

### VariÃ¡veis

| Onde | VariÃ¡vel | Valores reais |
|---|---|---|
| path | `request_id` | `UR-000001` |
| path | `customer_id` | `UC-000001` |
| query `GET /unlock-requests` | `status` | `RECEBIDO`, `EM_ANALISE`, `AGUARDANDO_PROMESSA`, `APROVADO`, `REJEITADO` |
| query `GET /unlock-requests` | `customer_id`, `search` | â€” |
| query `GET /contracts` | `contract_status` | `ATIVO` |
| query `GET /invoices` | `customer_id`, `status` | `ABERTA`, `PAGA`, `VENCIDA` |
| query `GET /credit-checks` | `customer_id`, `resultado` | `APROVADO`, `REJEITADO`, `ANALISE_MANUAL` |
| query `GET /unlock-history` | `request_id`, `acao` | `acao` ex. `CRIAR` |
| body `POST /unlock-requests` | `customer_id` **obrigatÃ³rio** | `UC-000001` |
| body `POST /unlock-requests` | `motivo` **obrigatÃ³rio** | texto livre |
| body `POST .../promise` | `promessa_pagamento_data` **obrigatÃ³rio** | data `YYYY-MM-DD`, ex. `2026-09-30` |
| body `POST .../decide` e `/provision` | `executed_by` | **opcional**, padrÃ£o `analista.lab` |

### Endpoints

| MÃ©todo | Path | DescriÃ§Ã£o | Instrutor |
|---|---|---|---|
| `GET` | `/unlock-requests` | Listar solicitaÃ§Ãµes de desbloqueio | nÃ£o |
| `GET` | `/unlock-requests/{request_id}` | Obter uma solicitaÃ§Ã£o | nÃ£o |
| `POST` | `/unlock-requests` | Registrar solicitaÃ§Ã£o de desbloqueio | nÃ£o |
| `POST` | `/unlock-requests/{request_id}/credit-check` | Consulta de crÃ©dito simulada | nÃ£o |
| `POST` | `/unlock-requests/{request_id}/promise` | Registrar promessa de pagamento | nÃ£o |
| `POST` | `/unlock-requests/{request_id}/decide` | Aplicar regra determinÃ­stica de decisÃ£o | nÃ£o |
| `POST` | `/unlock-requests/{request_id}/provision` | Provisionar quando liberado | nÃ£o |
| `GET` | `/unlock-stats` | Agregados de desbloqueio | nÃ£o |
| `GET` | `/instructor/unlock-requests/{request_id}` | SolicitaÃ§Ã£o com decisÃ£o esperada | **sim** |
| `GET` | `/contracts` | Listar contratos | nÃ£o |
| `GET` | `/contracts/{customer_id}/summary` | Contrato, faturas e Ãºltima consulta de crÃ©dito | nÃ£o |
| `GET` | `/credit-checks` | Listar consultas de crÃ©dito | nÃ£o |
| `GET` | `/invoices` | Listar faturas do contrato | nÃ£o |
| `GET` | `/unlock-history` | Listar histÃ³rico do workflow | nÃ£o |

**Total: 14 operaÃ§Ãµes.**

> Este grupo tem rota prÃ³pria e rota compartilhada para os dois recursos, e
> ambas respondem em produÃ§Ã£o com JSON idÃªntico (verificado em produÃ§Ã£o:
> `unlock-stats` â‰¡ `stats` e `unlock-history` â‰¡ `history`). A rota
> compartilhada `GET /stats` e a `GET /history` respondem pelo `group_id` da
> URL e devolvem `404` para qualquer outro grupo. Prefira os paths prÃ³prios em
> cÃ³digo novo.

### Como utilizar a API

**GET â€” solicitaÃ§Ãµes, contrato e agregados**

```bash
curl -s "$BASE/api/v1/labs/cases/08/unlock-requests?limit=2"
curl -s "$BASE/api/v1/labs/cases/08/unlock-requests/UR-000001"

# por status
curl -s "$BASE/api/v1/labs/cases/08/unlock-requests?status=AGUARDANDO_PROMESSA"

# contrato, faturas e crÃ©dito do cliente
curl -s "$BASE/api/v1/labs/cases/08/contracts?contract_status=ATIVO"
curl -s "$BASE/api/v1/labs/cases/08/contracts/UC-000001/summary"
curl -s "$BASE/api/v1/labs/cases/08/invoices?customer_id=UC-000001"
curl -s "$BASE/api/v1/labs/cases/08/credit-checks?customer_id=UC-000001"

# agregados: use a rota compartilhada que jÃ¡ estÃ¡ em produÃ§Ã£o
curl -s "$BASE/api/v1/labs/cases/08/stats"
# -> {"requests_by_status":{"AGUARDANDO_PROMESSA":185,"APROVADO":59,"EM_ANALISE":148,
#            "RECEBIDO":592,"REJEITADO":126},
#      "decisions_by_type":{"LIBERADO":59,"NEGADO":102,"PARCIAL":24}}
```

**POST â€” fluxo completo de desbloqueio**

```bash
# 1. registrar a solicitaÃ§Ã£o
curl -s -X POST "$BASE/api/v1/labs/cases/08/unlock-requests" \
  -H "Content-Type: application/json" -H "X-Lab-Group: grupo-alfa" \
  -d '{"customer_id":"UC-000001",
       "motivo":"Consumidor deseja liberar o acesso para manter a operacao enquanto regulariza a fatura."}'
# -> 201 {"request_id":"UR-001111","protocol":"PRT-00001111","status":"RECEBIDO", ...}

# 2. consulta de crÃ©dito simulada
curl -s -X POST "$BASE/api/v1/labs/cases/08/unlock-requests/UR-000001/credit-check" \
  -H "Content-Type: application/json"
# -> 200 {"check_id":"CHK-000001","score":357,"limite_credito":720.0,
#          "usado":720.0,"disponivel":0.0,"resultado":"REJEITADO", ...}

# 3. registrar a promessa de pagamento
curl -s -X POST "$BASE/api/v1/labs/cases/08/unlock-requests/UR-000001/promise" \
  -H "Content-Type: application/json" \
  -d '{"promessa_pagamento_data":"2026-09-30"}'
# -> 200 status passa a "AGUARDANDO_PROMESSA"

# 4. aplicar a regra de decisÃ£o (executed_by e opcional)
curl -s -X POST "$BASE/api/v1/labs/cases/08/unlock-requests/UR-000001/decide" \
  -H "Content-Type: application/json" \
  -d '{"executed_by":"analista.lab"}'
# -> 200 {"decision_id":"DEC-000001","decision":"NEGADO",
#          "justification":"Risco de credito ou inadimplencia acima do tolerado para desbloqueio.", ...}

# 5. se a decisÃ£o foi LIBERADO, provisionar
curl -s -X POST "$BASE/api/v1/labs/cases/08/unlock-requests/UR-000001/provision" \
  -H "Content-Type: application/json" \
  -d '{"executed_by":"analista.lab"}'
```

### IDs, enums e volumes

| Item | Valor |
|---|---|
| Tabela principal | `UnlockRequest` â€” 1.110 registros |
| Total do grupo | 6.391 registros em 6 tabelas |
| `request_id` | `UR-000001` |
| `protocol` | `PRT-00000001` |
| `customer_id` | `UC-000001` â€” 760 contratos |
| `invoice_id` | `INV-000001-01` â€” 2.383 faturas |
| `check_id` | `CHK-000001` â€” 380 consultas de crÃ©dito |
| `history_id` | `UHI-000001-1` â€” 1.573 eventos |
| `decision_id` | `DEC-000001` |
| `status` da solicitaÃ§Ã£o | `RECEBIDO`, `EM_ANALISE`, `AGUARDANDO_PROMESSA`, `APROVADO`, `REJEITADO` |
| `decision` | `LIBERADO`, `PARCIAL`, `NEGADO` |
| `resultado` do crÃ©dito | `APROVADO`, `REJEITADO`, `ANALISE_MANUAL` |
| `contract_status` | `ATIVO` |

---

# Grupo 09 â€” Onboarding de RH

### Contexto de negÃ³cio

Um candidato foi aprovado e precisa ser onboardado: abrir o registro, concede
acessos a sistemas por nÃ­vel de permissÃ£o, solicitar equipamentos, registrar as
verificaÃ§Ãµes de seguranÃ§a e acompanhar as tarefas atÃ© a conclusÃ£o. O exercÃ­cio
inclui lidar com exceÃ§Ãµes de admissÃ£o. O ground truth do candidato estÃ¡ no
endpoint de instrutor.

### Base URL

```bash
https://tool-automation-fiap-production.up.railway.app/api/v1/labs/cases/09
```

### VariÃ¡veis

| Onde | VariÃ¡vel | Valores reais |
|---|---|---|
| path | `candidate_id` | **`CAND-00001`** â€” o path param se chama `candidate_id`, mas o campo na resposta Ã© `id_candidato` |
| path | `equipment_id` | `EQP-00001-1` |
| query `GET /candidates` | `status` | `APROVADO`, `EM_ANALISE`, `EM_ONBOARDING`, `CONCLUIDO`, `REJEITADO` |
| query `GET /candidates` | `departamento` | `Tecnologia`, `Financeiro`, `RH`, `JurÃ­dico`, `Marketing`, `Operacoes` |
| query `GET /candidates` | `admissao_excecao`, `search` | â€” |
| query `GET /access-matrix` | `candidate_id`, `nivel_acesso` | `LEITURA`, `ESCRITA`, `ADMIN` |
| query `GET /equipment` | `candidate_id`, `status` | `SOLICITADO`, `EMPRESTADO` |
| query `GET /security-approvals` | `candidate_id`, `status` | `PENDENTE`, `APROVADO`, `REPROVADO`, `EXCEPCAO_APROVADA` |
| query `GET /tasks` | `candidate_id`, `concluida` | â€” |
| body `POST /candidates` | `nome`, `email`, `cpf`, `cargo`, `departamento`, `data_admissao`, `decisao_admissao_esperada` **obrigatÃ³rios** | ver abaixo |
| body `POST /candidates` | `admissao_excecao` | padrÃ£o `false`; `admissao_motivo` opcional |
| body `POST .../access-matrix` | `sistema`, `perfil`, `nivel_acesso` **obrigatÃ³rios** | `sistema` âˆˆ `hris`, `erp-financeiro`, `crm`, `bi`, `service-desk`; `perfil` âˆˆ `basico`, `analista`, `gestor` |
| body `POST .../access-matrix` | `aprovado` | padrÃ£o `true`; `aprovador` opcional |
| body `POST .../equipment` | `tipo`, `modelo`, `serial`, `solicitacao_motivo` **obrigatÃ³rios** | `tipo` âˆˆ `NOTEBOOK`, `MONITOR`, `CRACHA` |
| body `POST .../security-approvals` | `tipo_verificacao`, `status` **obrigatÃ³rios** | `tipo_verificacao` âˆˆ `BACKGROUND_CHECK`, `ANTECEDENTES`, `RG_CPF`, `ACESSO_PRECIFICADO` |
| body `POST .../security-approvals` | `verificado_por`, `parecer` | opcionais |
| body `POST /equipment/{id}/issue` | â€” | sem body |

### Endpoints

| MÃ©todo | Path | DescriÃ§Ã£o | Instrutor |
|---|---|---|---|
| `GET` | `/candidates` | Listar candidatos | nÃ£o |
| `GET` | `/candidates/{candidate_id}` | Obter um candidato | nÃ£o |
| `POST` | `/candidates` | Criar registro de intake | nÃ£o |
| `GET` | `/candidates/{candidate_id}/onboarding-status` | Status consolidado do onboarding | nÃ£o |
| `GET` | `/instructor/candidates/{candidate_id}` | Ground truth do candidato | **sim** |
| `POST` | `/candidates/{candidate_id}/access-matrix` | Conceder acesso | nÃ£o |
| `POST` | `/candidates/{candidate_id}/equipment` | Solicitar equipamento | nÃ£o |
| `POST` | `/candidates/{candidate_id}/security-approvals` | Registrar verificaÃ§Ã£o de seguranÃ§a | nÃ£o |
| `GET` | `/access-matrix` | Listar linhas de matriz de acesso | nÃ£o |
| `GET` | `/equipment` | Listar equipamentos solicitados | nÃ£o |
| `POST` | `/equipment/{equipment_id}/issue` | Emitir equipamento | nÃ£o |
| `GET` | `/onboardings` | Listar registros de onboarding | nÃ£o |
| `GET` | `/tasks` | Listar tarefas | nÃ£o |
| `GET` | `/security-approvals` | Listar aprovaÃ§Ãµes de seguranÃ§a | nÃ£o |
| `GET` | `/onboarding-stats` | Agregados de onboarding | nÃ£o |

**Total: 15 operaÃ§Ãµes.**

### Como utilizar a API

**GET â€” candidatos e progresso**

```bash
curl -s "$BASE/api/v1/labs/cases/09/candidates?limit=2"
curl -s "$BASE/api/v1/labs/cases/09/candidates/CAND-00001"

# candidatos aprovados com exceÃ§Ã£o de admissÃ£o
curl -s "$BASE/api/v1/labs/cases/09/candidates?status=APROVADO&admissao_excecao=true"

# progresso consolidado
curl -s "$BASE/api/v1/labs/cases/09/candidates/CAND-00001/onboarding-status"

# acessos, equipamentos, verificaÃ§Ãµes e tarefas do candidato
curl -s "$BASE/api/v1/labs/cases/09/access-matrix?candidate_id=CAND-00001"
curl -s "$BASE/api/v1/labs/cases/09/equipment?candidate_id=CAND-00001&status=SOLICITADO"
curl -s "$BASE/api/v1/labs/cases/09/security-approvals?candidate_id=CAND-00001"
curl -s "$BASE/api/v1/labs/cases/09/tasks?candidate_id=CAND-00001&concluida=false"

# agregados
curl -s "$BASE/api/v1/labs/cases/09/onboarding-stats"
```

**POST â€” intake e onboarding**

```bash
# 1. criar o intake do candidato
curl -s -X POST "$BASE/api/v1/labs/cases/09/candidates" \
  -H "Content-Type: application/json" -H "X-Lab-Group: grupo-alfa" \
  -d '{
        "nome":"Joana Souza",
        "email":"joana.souza@example.com",
        "cpf":"390.533.447-05",
        "cargo":"Analista de Dados",
        "departamento":"Tecnologia",
        "data_admissao":"2026-10-01",
        "decisao_admissao_esperada":"APROVADO"
      }'
# -> 201 {"id_candidato":"CAND-001033","status":"EM_ANALISE", ...}

# 2. conceder acesso (capture o id_candidato da resposta anterior)
curl -s -X POST "$BASE/api/v1/labs/cases/09/candidates/CAND-00001/access-matrix" \
  -H "Content-Type: application/json" \
  -d '{"sistema":"hris","perfil":"basico","nivel_acesso":"LEITURA"}'
# -> 201 {"id":"ACC-CAND-00001-2","aprovado":true, ...}

# 3. solicitar equipamento
curl -s -X POST "$BASE/api/v1/labs/cases/09/candidates/CAND-00001/equipment" \
  -H "Content-Type: application/json" \
  -d '{"tipo":"NOTEBOOK","modelo":"QuantumBook Pro 14","serial":"G09-00001-9","solicitacao_motivo":"Kit padrao de admissao"}'
# -> 201 {"id":"EQP-CAND-00001-3","status":"SOLICITADO", ...}

# 4. registrar a verificacao de seguranca
curl -s -X POST "$BASE/api/v1/labs/cases/09/candidates/CAND-00001/security-approvals" \
  -H "Content-Type: application/json" \
  -d '{"tipo_verificacao":"BACKGROUND_CHECK","status":"APROVADO","verificado_por":"seg.1"}'
# -> 200 {"id":"SAP-CAND-00001-5", ...}

# 5. emitir o equipamento (o EquipmentIssueBookResponse nao retorna o
#    equipamento; capture o id da resposta do passo 3)
curl -s -X POST "$BASE/api/v1/labs/cases/09/equipment/EQP-00001-1/issue" \
  -H "Content-Type: application/json"
# -> 200 status passa a "EMPRESTADO"
```

> Os passos 2 a 5 usam o candidato semeado `CAND-00001` para que as respostas
> observadas sejam as do seed. Em um script real, troque por `CAND-001033`
> (o `id_candidato` do passo 1) e capture o `id` de cada resposta â€” o passo 3
> devolve `EQP-...` e o passo 4 devolve `SAP-...`. O passo 5 Ã© a Ãºnica
> transiÃ§Ã£o de estado sobre equipamento e precisa de um `SOLICITADO`
> diferente do que foi emitido.

### IDs, enums e volumes

| Item | Valor |
|---|---|
| Tabela principal | `Candidate` â€” 1.032 registros |
| Total do grupo | 14.792 registros em 6 tabelas |
| `id_candidato` (path `candidate_id`) | `CAND-00001` |
| `id` da matriz de acesso | `ACC-00001-1` â€” 1.032 linhas |
| `id` do equipamento | `EQP-00001-1` â€” 2.408 equipamentos |
| `id` da verificaÃ§Ã£o | `SAP-00001-1` â€” 4.128 verificaÃ§Ãµes |
| `id_onboarding` | `ONB-00001` |
| `id` da tarefa | `TSK-00001-1` â€” 5.160 tarefas |
| `status` do candidato | `APROVADO`, `EM_ANALISE`, `EM_ONBOARDING`, `CONCLUIDO`, `REJEITADO` |
| `nivel_acesso` | `LEITURA`, `ESCRITA`, `ADMIN` |
| `sistema` | `hris`, `erp-financeiro`, `crm`, `bi`, `service-desk` |
| `perfil` | `basico`, `analista`, `gestor` |
| `departamento` | `Tecnologia`, `Financeiro`, `RH`, `JurÃ­dico`, `Marketing`, `Operacoes` |
| `cargo` | `Analista de Dados`, `Analista Financeiro`, `Analista de Marketing`, `Coordenador de Operacoes`, `Business Partner RH`, `Especialista em Seguranca` |

---

# Grupo 10 â€” ClÃ­nica: confirmaÃ§Ã£o de consultas

### Contexto de negÃ³cio

Uma clÃ­nica atende por WhatsApp. O paciente manda mensagem para confirmar, cancelar
ou remarcar a consulta, e Ã s vezes a mensagem Ã© ambÃ­gua e exige revisÃ£o humana.
O fluxo Ã© classificar a intenÃ§Ã£o, aplicÃ¡-la Ã  consulta vinculada, os horÃ¡rios
livres da lista de espera e registrar tudo no log do workflow. A classificaÃ§Ã£o
real fica escondida para vocÃª comparar.

### Base URL

```bash
https://tool-automation-fiap-production.up.railway.app/api/v1/labs/cases/10
```

### VariÃ¡veis

| Onde | VariÃ¡vel | Valores reais |
|---|---|---|
| path | `message_id` | `MSG-000001` |
| path | `appointment_id` | `APT-000001` |
| path | `waitlist_id` | `WTL-000003` |
| path | `slot_id` | `SLT-00001` |
| path | `professional_id` | `PRO-001` â€” 16 profissionais |
| query `GET /patient-messages` | `intent` | `CONFIRMAR`, `CANCELAR`, `REMARCAR`, `DUVIDA`, `RECUSA`, `RUIDO`, `SAUDACAO` |
| query `GET /patient-messages` | `human_review` | `true`/`false` |
| query `GET /patient-messages` | `search` | â€” |
| query `GET /appointments` | `status` | `AGENDADA`, `CONFIRMADA`, `REMARCADA`, `CANCELADA_POR_PACIENTE` |
| query `GET /appointments` | `professional`, `start_at`, `end_at`, `search` | â€” |
| query `GET /slots` | `professional`, `disponivel`, `date` | `disponivel=true` retorna os livres |
| query `GET /waitlist` | `patient_id`, `status` | `AGUARDANDO`, `OFERECIDO` |
| query `GET /workflow-logs` | `appointment_id`, `message_id` | â€” |
| body `POST /patient-messages` | `wa_id`, `telefone`, `mensagem` **obrigatÃ³rios** | `wa_id` ex. `wa-5511000000001` â€” **Ãºnico**, repetir â†’ 409 |
| body `POST .../classify` | `intent`, `confianca`, `origem`, `reviewed_by` | todos opcionais; `origem` padrÃ£o `REGRA`; `confianca` Ã© `0.0`â€“`1.0` |
| body `POST /waitlist` | `patient_id`, `especialidade`, `preferencia_data` **obrigatÃ³rios** | `especialidade` âˆˆ `Cardiologia`, `Dermatologia`, `Neurologia`, `Ortopedia`, `Pediatria` |
| body `POST .../confirm`, `/cancel`, `/reschedule`, `/offer` | â€” | sem body |

### Endpoints

| MÃ©todo | Path | DescriÃ§Ã£o | Instrutor |
|---|---|---|---|
| `GET` | `/patient-messages` | Listar mensagens do paciente | nÃ£o |
| `GET` | `/patient-messages/{message_id}` | Obter uma mensagem | nÃ£o |
| `POST` | `/patient-messages` | Ingerir mensagem de WhatsApp | nÃ£o |
| `POST` | `/patient-messages/{message_id}/classify` | Classificar ou revisar mensagem | nÃ£o |
| `POST` | `/patient-messages/{message_id}/apply` | Aplicar intenÃ§Ã£o Ã  consulta vinculada | nÃ£o |
| `GET` | `/patient-messages/{message_id}/history` | HistÃ³rico do workflow da mensagem | nÃ£o |
| `GET` | `/instructor/patient-messages/{message_id}` | Campos de classificaÃ§Ã£o ocultos | **sim** |
| `GET` | `/appointments` | Listar consultas | nÃ£o |
| `GET` | `/appointments/{appointment_id}` | Obter uma consulta | nÃ£o |
| `POST` | `/appointments/{appointment_id}/confirm` | Confirmar consulta | nÃ£o |
| `POST` | `/appointments/{appointment_id}/cancel` | Cancelar consulta | nÃ£o |
| `POST` | `/appointments/{appointment_id}/reschedule` | Remendar consulta | nÃ£o |
| `GET` | `/slots` | Listar horÃ¡rios disponÃ­veis | nÃ£o |
| `GET` | `/waitlist` | Listar lista de espera | nÃ£o |
| `POST` | `/waitlist` | Entrar na lista de espera | nÃ£o |
| `POST` | `/waitlist/{waitlist_id}/offer` | Oferecer horÃ¡rio livre | nÃ£o |
| `GET` | `/professionals` | Listar profissionais de saÃºde | nÃ£o |
| `GET` | `/workflow-logs` | Listar logs do workflow | nÃ£o |
| `GET` | `/clinic-stats` | Agregados da clÃ­nica | nÃ£o |

**Total: 19 operaÃ§Ãµes.**

### Como utilizar a API

**GET â€” agenda, horÃ¡rios e lista de espera**

```bash
curl -s "$BASE/api/v1/labs/cases/10/patient-messages?limit=2"
curl -s "$BASE/api/v1/labs/cases/10/patient-messages/MSG-000001"
curl -s "$BASE/api/v1/labs/cases/10/patient-messages/MSG-000001/history"

# mensagens que precisam de revisao humana
curl -s "$BASE/api/v1/labs/cases/10/patient-messages?human_review=true"

# agenda
curl -s "$BASE/api/v1/labs/cases/10/appointments?status=AGENDADA&limit=2"
curl -s "$BASE/api/v1/labs/cases/10/appointments/APT-000001"

# horarios livres
curl -s "$BASE/api/v1/labs/cases/10/slots?disponivel=true&limit=2"

# profissionais e lista de espera
curl -s "$BASE/api/v1/labs/cases/10/professionals"
curl -s "$BASE/api/v1/labs/cases/10/waitlist?status=AGUARDANDO"
curl -s "$BASE/api/v1/labs/cases/10/workflow-logs?appointment_id=APT-000001"
curl -s "$BASE/api/v1/labs/cases/10/clinic-stats"
```

**POST â€” intake, classificaÃ§Ã£o e agenda**

```bash
# 1. ingerir a mensagem do WhatsApp (wa_id precisa ser inedito)
curl -s -X POST "$BASE/api/v1/labs/cases/10/patient-messages" \
  -H "Content-Type: application/json" -H "X-Lab-Group: grupo-alfa" \
  -d '{"wa_id":"wa-5511999999999","telefone":"7199999999","mensagem":"Confirmo minha consulta."}'
# -> 201 {"message_id":"MSG-001049","human_review":false, ...}
# -> 409 {"detail":"wa_id already exists"} se o wa_id ja existir

# 2. classificar (revisao humana quando a confianca e baixa)
curl -s -X POST "$BASE/api/v1/labs/cases/10/patient-messages/MSG-000001/classify" \
  -H "Content-Type: application/json" \
  -d '{"intent":"CONFIRMAR","confianca":0.95,"origem":"REGRA"}'
# -> 200 {"id":"LBL-001049","message_id":"MSG-000001","intent":"CONFIRMAR","confianca":0.95, ...}

# 3. aplicar a intencao a consulta vinculada
curl -s -X POST "$BASE/api/v1/labs/cases/10/patient-messages/MSG-000001/apply" \
  -H "Content-Type: application/json"

# 4. ou agir direto na consulta (cada acao consome o agendamento, use um por acao)
curl -s -X POST "$BASE/api/v1/labs/cases/10/appointments/APT-000004/confirm" \
  -H "Content-Type: application/json"
# -> 200 CONFIRMADA

curl -s -X POST "$BASE/api/v1/labs/cases/10/appointments/APT-000006/cancel" \
  -H "Content-Type: application/json"
# -> 200 CANCELADA_POR_PACIENTE

curl -s -X POST "$BASE/api/v1/labs/cases/10/appointments/APT-000007/reschedule" \
  -H "Content-Type: application/json"
# -> 200 REMARCADA

# 5. lista de espera
curl -s -X POST "$BASE/api/v1/labs/cases/10/waitlist" \
  -H "Content-Type: application/json" \
  -d '{"patient_id":"wa-5511000000003","especialidade":"Cardiologia","preferencia_data":"2026-09-20T14:00:00"}'
# -> 201 {"id":"WTL-001047","status":"AGUARDANDO", ...}
curl -s -X POST "$BASE/api/v1/labs/cases/10/waitlist/WTL-000003/offer" \
  -H "Content-Type: application/json"
# -> 200 {"status":"OFERECIDO","offered_slot_id":"SLT-00200", ...}
```

### IDs, enums e volumes

| Item | Valor |
|---|---|
| Tabela principal | `Appointment` â€” 1.048 registros |
| Total do grupo | 4.598 registros em 7 tabelas |
| `message_id` | `MSG-000001` â€” 1.048 mensagens |
| `appointment_id` | `APT-000001` â€” 1.048 consultas |
| `professional_id` | `PRO-001` â€” 16 profissionais |
| `slot_id` | `SLT-00001` â€” 240 slots |
| `waitlist_id` | `WTL-000003` â€” 150 entradas |
| `id` do log | `WFL-000001` â€” 1.048 logs |
| `wa_id` | `wa-5511000000001` â€” **Ãºnico por paciente** |
| `intent` | `CONFIRMAR`, `CANCELAR`, `REMARCAR`, `DUVIDA`, `RECUSA`, `RUIDO`, `SAUDACAO` |
| `status` da consulta | `AGENDADA`, `CONFIRMADA`, `REMARCADA`, `CANCELADA_POR_PACIENTE` |
| `especialidade` | `Cardiologia`, `Dermatologia`, `Neurologia`, `Ortopedia`, `Pediatria` |

---

# Grupo 11 â€” EvidÃªncias de restore

### Contexto de negÃ³cio

Depois de um restore de sistema, alguÃ©m precisa anexar a evidÃªncia do que foi
testado: configuraÃ§Ã£o, data/hora, resultado, versÃ£o antes e depois, duraÃ§Ã£o e
responsÃ¡vel. O exercÃ­cio Ã© revisar essa evidÃªncia, detectar divergÃªncias e
campos faltantes, registrar o parecer no registro de evidÃªncias e abrir um plano
de aÃ§Ã£o quando o restore falhar.

### Base URL

```bash
https://tool-automation-fiap-production.up.railway.app/api/v1/labs/cases/11
```

### VariÃ¡veis

| Onde | VariÃ¡vel | Valores reais |
|---|---|---|
| path | `email_id` | `EML-000001` â€” 1.024 e-mails |
| path | `evidence_id` | `EVD-000001` â€” 1.024 evidÃªncias |
| path | `action_plan_id` | `ACT-000004` â€” 409 planos |
| path/body | `IC` | `IC-000001` â€” **Ãºnico**, ver aviso abaixo |
| query `GET /emails` | `severidade` | `ALTA`, `MEDIA`, `BAIXA` |
| query `GET /emails` | `search` | â€” |
| query `GET /evidence` | `resultado` | `SUCESSO`, `PARCIAL`, `FALHA` |
| query `GET /evidence` | `sistema` | `erp`, `crm`, `billing`, `dw` |
| query `GET /registry` | `status` | `EM_ANALISE`, `APROVADO`, `REPROVADO` |
| query `GET /action-plans` | `evidence_id`, `status` | `PENDENTE`, `CONCLUIDA` |
| body `POST /emails` | `remetente`, `assunto`, `corpo`, `ticket_mudanca`, `severidade` **obrigatÃ³rios** | `ticket_mudanca` ex. `CHG-2001` |
| body `POST /emails/{id}/evidence` | `IC`, `data_hora_teste`, `resultado`, `sistema`, `versao_antes`, `duracao_seg`, `responsavel` **obrigatÃ³rios** | â€” |
| body `POST .../evidence` | `versao_depois`, `observacoes`, `has_prints` | opcionais; `has_prints` padrÃ£o `false` |
| body `POST .../review` | `status`, `analisado_por` **obrigatÃ³rios** | `parecer` opcional |
| body `POST .../action-plans` | `acao`, `prazo`, `responsavel` **obrigatÃ³rios** | `prazo` Ã© data `YYYY-MM-DD` |
| body `POST .../complete` | `conclusao` **obrigatÃ³rio** | texto livre |

> âš ï¸ **O campo `IC` tem restriÃ§Ã£o de unicidade.** Enviar um `IC` que jÃ¡ existe
> (por exemplo `IC-000002`, que jÃ¡ estÃ¡ no seed) provoca **HTTP 500** em vez de
> um `409`. Use sempre um `IC` inÃ©dito, como `IC-999999`. Veja o
> [ApÃªndice F](#apÃªndice-f--pendÃªncias-conhecidas).

> A anÃ¡lise de divergÃªncia Ã© determinÃ­stica: `versao_depois` ausente vira
> `divergent_fields: ["versao_depois"]`. Um campo obrigatÃ³rio ausente (como
> `observacoes`) vira `missing_fields: ["observacoes"]`. Quando qualquer uma
> das listas nÃ£o estÃ¡ vazia, a decisÃ£o determinÃ­stica Ã© `REPROVADO`.

### Endpoints

| MÃ©todo | Path | DescriÃ§Ã£o | Instrutor |
|---|---|---|---|
| `GET` | `/emails` | Listar e-mails recebidos | nÃ£o |
| `GET` | `/emails/{email_id}` | Obter um e-mail | nÃ£o |
| `POST` | `/emails` | Intake de um e-mail | nÃ£o |
| `POST` | `/emails/{email_id}/evidence` | Anexar evidÃªncia a um e-mail | nÃ£o |
| `GET` | `/evidence` | Listar evidÃªncias de restore | nÃ£o |
| `GET` | `/evidence/{evidence_id}` | Obter uma evidÃªncia | nÃ£o |
| `GET` | `/evidence/{evidence_id}/analysis` | AnÃ¡lise de divergÃªncia determinÃ­stica | nÃ£o |
| `GET` | `/evidence/{evidence_id}/pdf` | Baixar o PDF determinÃ­stico | nÃ£o |
| `POST` | `/evidence/{evidence_id}/review` | Registrar revisÃ£o no registro | nÃ£o |
| `GET` | `/instructor/evidence/{evidence_id}` | Ground truth da evidÃªncia | **sim** |
| `GET` | `/action-plans` | Listar planos de aÃ§Ã£o | nÃ£o |
| `POST` | `/evidence/{evidence_id}/action-plans` | Criar plano de aÃ§Ã£o | nÃ£o |
| `POST` | `/action-plans/{action_plan_id}/complete` | Concluir plano de aÃ§Ã£o | nÃ£o |
| `GET` | `/registry` | Listar linhas do registro de evidÃªncias | nÃ£o |
| `GET` | `/evidence-stats` | Agregados de evidÃªncias | nÃ£o |

**Total: 15 operaÃ§Ãµes.**

### Como utilizar a API

**GET â€” e-mails, evidÃªncias e anÃ¡lise**

```bash
curl -s "$BASE/api/v1/labs/cases/11/emails?severidade=ALTA&limit=2"
curl -s "$BASE/api/v1/labs/cases/11/emails/EML-000001"

curl -s "$BASE/api/v1/labs/cases/11/evidence?resultado=FALHA&limit=2"
curl -s "$BASE/api/v1/labs/cases/11/evidence/EVD-000001"

# analise de divergencia
curl -s "$BASE/api/v1/labs/cases/11/evidence/EVD-000001/analysis"
# -> {"evidence_id":"EVD-000001","IC":"IC-000001","has_prints":true,
#     "divergent_fields":[],"missing_fields":[]}

# baixar o PDF (use -OJ, nao res.json())
curl -sOJ "$BASE/api/v1/labs/cases/11/evidence/EVD-000001/pdf"

# registro e planos de acao
curl -s "$BASE/api/v1/labs/cases/11/registry?status=EM_ANALISE"
curl -s "$BASE/api/v1/labs/cases/11/action-plans?evidence_id=EVD-000004&status=PENDENTE"
curl -s "$BASE/api/v1/labs/cases/11/evidence-stats"
```

**POST â€” intake, evidÃªncia, parecer e plano de aÃ§Ã£o**

```bash
# 1. registrar o e-mail de solicitacao
curl -s -X POST "$BASE/api/v1/labs/cases/11/emails" \
  -H "Content-Type: application/json" -H "X-Lab-Group: grupo-alfa" \
  -d '{
        "remetente":"daniela.moura78@example.org",
        "assunto":"Solicitacao de evidencia de restore CHG-2001",
        "corpo":"Favor anexar a evidencia do restore executado apos a janela de manutencao.",
        "ticket_mudanca":"CHG-2001",
        "severidade":"ALTA"
      }'
# -> 201 {"email_id":"EML-001025", ...}

# 2. anexar a evidencia (capture o id do passo anterior e use um IC inedito)
curl -s -X POST "$BASE/api/v1/labs/cases/11/emails/EML-001025/evidence" \
  -H "Content-Type: application/json" \
  -d '{
        "IC":"IC-999999",
        "data_hora_teste":"2026-09-13T09:30:00",
        "resultado":"SUCESSO",
        "sistema":"erp",
        "versao_antes":"1.8.2",
        "versao_depois":"1.8.3",
        "duracao_seg":640,
        "responsavel":"analista.restore",
        "observacoes":"Restore executado com sucesso.",
        "has_prints":true
      }'
# -> 201 {"evidence_id":"EVD-001025","IC":"IC-999999", ...}

# 3. registrar o parecer no registro de evidencias (capture o evidence_id)
curl -s -X POST "$BASE/api/v1/labs/cases/11/evidence/EVD-001025/review" \
  -H "Content-Type: application/json" \
  -d '{"status":"APROVADO","analisado_por":"reviewer.1","parecer":"Evidencia coerente."}'
# -> 200 {"id":"REG-000001","status":"APROVADO", ...}

# 4. abrir e concluir um plano de acao
curl -s -X POST "$BASE/api/v1/labs/cases/11/evidence/EVD-001025/action-plans" \
  -H "Content-Type: application/json" \
  -d '{"acao":"Atualizar procedimento e repetir a coleta.","prazo":"2026-08-26","responsavel":"owner.sistema.4"}'
# -> 201 {"id":"ACT-001025","status":"PENDENTE", ...}

curl -s -X POST "$BASE/api/v1/labs/cases/11/action-plans/ACT-001025/complete" \
  -H "Content-Type: application/json" \
  -d '{"conclusao":"Procedimento atualizado e evidencia coletada."}'
# -> 200 status passa a "CONCLUIDA"
```

### IDs, enums e volumes

| Item | Valor |
|---|---|
| Tabela principal | `RestoreEvidence` â€” 1.024 registros |
| Total do grupo | 3.481 registros em 4 tabelas |
| `email_id` | `EML-000001` â€” 1.024 e-mails |
| `evidence_id` | `EVD-000001` â€” 1.024 evidÃªncias |
| `IC` | `IC-000001` â€” **Ãºnico** |
| `id` do registro | `REG-000001` â€” 1.024 linhas |
| `id` do plano de aÃ§Ã£o | `ACT-000004` â€” 409 planos |
| `ticket_mudanca` | `CHG-2001` a `CHG-2024` |
| `resultado` | `SUCESSO`, `PARCIAL`, `FALHA` |
| `sistema` | `erp`, `crm`, `billing`, `dw` |
| `severidade` | `ALTA`, `MEDIA`, `BAIXA` |
| `status` do registro | `EM_ANALISE`, `APROVADO`, `REPROVADO` |
| `status` do plano | `PENDENTE`, `CONCLUIDA` |
| `Content-Type` do download | `application/pdf` |

---

# Grupo 12 â€” Handover de modelos de ML

### Contexto de negÃ³cio

Um time de ML precisa entregar um modelo em produÃ§Ã£o. O handover passa por
validaÃ§Ãµes automÃ¡ticas â€” checksum do artefato, schema de features, documentaÃ§Ã£o,
mÃ©tricas e compliance â€” e sÃ³ depois de aprovado o modelo Ã© implantado, com
possibilidade de rollback. Este grupo **nÃ£o expÃµe ground truth**: a validaÃ§Ã£o Ã©
pÃºblica, porque o exercÃ­cio Ã© justamente reprovar e corrigir a submissÃ£o.

### Base URL

```bash
https://tool-automation-fiap-production.up.railway.app/api/v1/labs/cases/12
```

### VariÃ¡veis

| Onde | VariÃ¡vel | Valores reais |
|---|---|---|
| path | `submission_id` | `SUB-000001` â€” 1.016 submissÃµes |
| path | `artifact_id` | `ART-000001` |
| path | `deployment_id` | `DEP-000011` â€” 92 deploys |
| body/query | `modelo_id` | `mdl-000001` â€” **Ãºnico**, repetir â†’ 409 |
| query `GET /submissions` | `status` | `SUBMETIDO`, `APROVADO`, `DEPLOYADO` |
| query `GET /submissions` | `owner`, `framework` | `framework` âˆˆ `xgboost`, `pytorch`, `sklearn`, `lightgbm` |
| query `GET /submissions` | `target_env` | `DEV`, `STAGING`, `PROD` |
| query `GET /submissions` | `data_classificacao` | `PUBLICO`, `INTERNO`, `CONFIDENCIAL`, `RESTRITO` |
| query | `submission_id`, `model_id` | filtros das tabelas de apoio |
| query `GET /validation-results` | `status` | `PASS`, `FAIL`, `WARN` |
| body `POST /submissions` | `modelo_id`, `nome_modelo`, `version`, `owner`, `framework`, `target_env`, `data_classificacao` **obrigatÃ³rios** | â€” |
| body `POST /submissions` | `metrics` **obrigatÃ³rio** | objeto, ex. `{"auc":0.91,"psi":0.05}` |
| body `POST /submissions` | `feature_schema` **obrigatÃ³rio** | lista de objetos â€” **veja o aviso abaixo** |
| body `POST /submissions` | `model_card` **obrigatÃ³rio** | objeto; usa `summary`, `intended_use`, `limitations`, `ethical_considerations`, `license`, `completeness` |
| body `POST /submissions` | `artifact_size_bytes` | padrÃ£o `512` |
| body demais POSTs | â€” | sem body |

> âš ï¸ **Cada item de `feature_schema` precisa de `feature_name`, `dtype` e
> `nullable`.** O OpenAPI declara `feature_schema` como lista livre
> (`list[{}]`), entÃ£o o Swagger nÃ£o avisa â€” mas omitir `nullable` provoca
> **HTTP 500**. O mesmo vale para `dtype`. Veja o
> [ApÃªndice F](#apÃªndice-f--pendÃªncias-conhecidas).

### Endpoints

| MÃ©todo | Path | DescriÃ§Ã£o | Instrutor |
|---|---|---|---|
| `GET` | `/submissions` | Listar submissÃµes de handover | nÃ£o |
| `GET` | `/submissions/{submission_id}` | Obter uma submissÃ£o | nÃ£o |
| `POST` | `/submissions` | Criar submissÃ£o com artefatos determinÃ­sticos | nÃ£o |
| `POST` | `/submissions/{submission_id}/validate` | Executar todas as validaÃ§Ãµes | nÃ£o |
| `GET` | `/submissions/{submission_id}/validation-summary` | Resumo das validaÃ§Ãµes | nÃ£o |
| `POST` | `/submissions/{submission_id}/approve` | Aprovar quando as validaÃ§Ãµes passam | nÃ£o |
| `POST` | `/submissions/{submission_id}/deploy` | Implantar submissÃ£o aprovada | nÃ£o |
| `GET` | `/submissions/{submission_id}/feature-schema` | Baixar schema de features (YAML) | nÃ£o |
| `GET` | `/submissions/{submission_id}/metrics` | Baixar mÃ©tricas (JSON) | nÃ£o |
| `GET` | `/submissions/{submission_id}/model-card` | Baixar model card (Markdown) | nÃ£o |
| `GET` | `/submissions/{submission_id}/artifacts/{artifact_id}/download` | Baixar artefato binÃ¡rio | nÃ£o |
| `GET` | `/artifacts` | Listar artefatos de modelo | nÃ£o |
| `GET` | `/metrics` | Listar mÃ©tricas | nÃ£o |
| `GET` | `/model-cards` | Listar model cards | nÃ£o |
| `GET` | `/validation-results` | Listar resultados de validaÃ§Ã£o | nÃ£o |
| `GET` | `/feature-schema` | Listar schema de features | nÃ£o |
| `GET` | `/jira-tickets` | Listar tickets Jira | nÃ£o |
| `GET` | `/model-notifications` | Listar notificaÃ§Ãµes do modelo | nÃ£o |
| `GET` | `/deployments` | Listar deploys | nÃ£o |
| `POST` | `/deployments/{deployment_id}/rollback` | Reverter um deploy | nÃ£o |
| `GET` | `/model-stats` | Agregados de handover | nÃ£o |

**Total: 21 operaÃ§Ãµes.**

### Como utilizar a API

**GET â€” submissÃµes, validaÃ§Ãµes e artefatos**

```bash
curl -s "$BASE/api/v1/labs/cases/12/submissions?limit=2"
curl -s "$BASE/api/v1/labs/cases/12/submissions?status=SUBMETIDO&framework=xgboost"
curl -s "$BASE/api/v1/labs/cases/12/submissions/SUB-000001"

# resumo das validacoes
curl -s "$BASE/api/v1/labs/cases/12/submissions/SUB-000001/validation-summary"
curl -s "$BASE/api/v1/labs/cases/12/validation-results?submission_id=SUB-000001&status=FAIL"

# tabelas de apoio
curl -s "$BASE/api/v1/labs/cases/12/artifacts?submission_id=SUB-000001"
curl -s "$BASE/api/v1/labs/cases/12/metrics?submission_id=SUB-000001"
curl -s "$BASE/api/v1/labs/cases/12/feature-schema?submission_id=SUB-000001"
curl -s "$BASE/api/v1/labs/cases/12/model-cards?model_id=mdl-000001"
curl -s "$BASE/api/v1/labs/cases/12/deployments?model_id=mdl-000011"
curl -s "$BASE/api/v1/labs/cases/12/jira-tickets?submission_id=SUB-000011"
curl -s "$BASE/api/v1/labs/cases/12/model-notifications?submission_id=SUB-000011"
curl -s "$BASE/api/v1/labs/cases/12/model-stats"

# BAIXAR os artefatos (use -OJ, nao res.json())
curl -sOJ "$BASE/api/v1/labs/cases/12/submissions/SUB-000001/feature-schema"
curl -sOJ "$BASE/api/v1/labs/cases/12/submissions/SUB-000001/metrics"
curl -sOJ "$BASE/api/v1/labs/cases/12/submissions/SUB-000001/model-card"
curl -sOJ "$BASE/api/v1/labs/cases/12/submissions/SUB-000001/artifacts/ART-000001/download"
```

**POST â€” submissÃ£o, validaÃ§Ã£o, aprovaÃ§Ã£o e deploy**

```bash
# 1. criar a submissao (modelo_id inedito; capture o submission_id)
curl -s -X POST "$BASE/api/v1/labs/cases/12/submissions" \
  -H "Content-Type: application/json" -H "X-Lab-Group: grupo-alfa" \
  -d '{
        "modelo_id":"mdl-999999",
        "nome_modelo":"Modelo 999999",
        "version":"9.9.9",
        "owner":"team-99",
        "framework":"xgboost",
        "target_env":"PROD",
        "data_classificacao":"PUBLICO",
        "metrics":{"auc":0.91,"psi":0.05},
        "feature_schema":[
          {"feature_name":"idade","dtype":"int","nullable":false,"min_value":0,"max_value":100}
        ],
        "model_card":{
          "summary":"Modelo para apoio a decisao.",
          "intended_use":"Priorizacao operacional.",
          "limitations":"Nao usar como criterio unico.",
          "ethical_considerations":"Monitorar drift.",
          "license":"interna",
          "completeness":90
        }
      }'
# -> 201 {"submission_id":"SUB-001017","status":"SUBMETIDO", ...}
# -> 409 {"detail":"modelo_id already exists"} se o modelo ja foi submetido

# 2. validar (capture o submission_id da resposta anterior)
curl -s -X POST "$BASE/api/v1/labs/cases/12/submissions/SUB-001017/validate" \
  -H "Content-Type: application/json"
# -> 200 {"submission_id":"SUB-001017","overall_status":"PASS","checks":[...]}

# 3. aprovar e implantar
curl -s -X POST "$BASE/api/v1/labs/cases/12/submissions/SUB-001017/approve" \
  -H "Content-Type: application/json"
# -> 200 status passa a "APROVADO"

curl -s -X POST "$BASE/api/v1/labs/cases/12/submissions/SUB-001017/deploy" \
  -H "Content-Type: application/json"
# -> 200 {"id":"DEP-001013","model_id":"mdl-999999","environment":"PROD",
#          "status":"CONCLUIDO","replicas":2, ...}

# 4. reverter um deploy (o rollback mira um deploy existente, nao a submissao)
curl -s -X POST "$BASE/api/v1/labs/cases/12/deployments/DEP-000011/rollback" \
  -H "Content-Type: application/json"
# -> 200 status passa a "ROLLBACK"
```

### IDs, enums e volumes

| Item | Valor |
|---|---|
| Tabela principal | `ModelSubmission` â€” 1.016 registros |
| Total do grupo | 17.548 registros em 9 tabelas |
| `submission_id` | `SUB-000001` |
| `modelo_id` | `mdl-000001` â€” **Ãºnico** |
| `id` do artefato | `ART-000001` â€” 1.016 artefatos |
| `id` da mÃ©trica | `MET-000001-auc` â€” 5.080 mÃ©tricas |
| `id` do schema | `SCH-000001-1` â€” 3.048 features |
| `id` do model card | `CRD-000001` â€” 1.016 cards |
| `id` da validaÃ§Ã£o | `VAL-000001-BIAS` â€” 6.096 resultados |
| `id` do deploy | `DEP-000011` â€” 92 deploys |
| `id` do ticket Jira | `JIR-000011` â€” 92 tickets, `key` `ML-2011` |
| `id` da notificaÃ§Ã£o | `NTF-000011` â€” 92 notificaÃ§Ãµes |
| `status` da submissÃ£o | `SUBMETIDO`, `APROVADO`, `DEPLOYADO` |
| `framework` | `xgboost`, `pytorch`, `sklearn`, `lightgbm` |
| `target_env` | `DEV`, `STAGING`, `PROD` |
| `data_classificacao` | `PUBLICO`, `INTERNO`, `CONFIDENCIAL`, `RESTRITO` |
| `metric_name` | `auc` (threshold 0.70), `psi` (threshold 0.20), outras (0.65) |
| `check_name` | `CHECKSUM`, `SCHEMA`, `DOCS`, `METRICS`, `BIAS`, `COMPLIANCE` |
| `status` da validaÃ§Ã£o | `PASS`, `FAIL`, `WARN` |
| `Content-Type` dos downloads | `application/yaml`, `application/json`, `text/markdown`, `application/octet-stream` |

---

# ApÃªndice A â€” Endpoints de plataforma

Independentes do grupo. Ãšteis para descobrir o que existe.

| MÃ©todo | Path | DescriÃ§Ã£o | Instrutor |
|---|---|---|---|
| `GET` | `/api/v1/labs/meta` | Metadados, cenÃ¡rios e convenÃ§Ãµes | nÃ£o |
| `GET` | `/api/v1/labs/cases` | Grupos e contagem de registros | nÃ£o |
| `GET` | `/api/v1/labs/cases/{case_id}/models` | Tabelas registradas no grupo | nÃ£o |
| `GET` | `/api/v1/labs/cases/{case_id}/integrity` | Integridade referencial | **sim** |
| `POST` | `/api/v1/labs/reset` | Purga e re-semeia deterministicamente | **sim** |

```bash
# grupos e o que jÃ¡ estÃ¡ semeado
curl -s "$BASE/api/v1/labs/cases"
# -> {"total_groups":12,"min_records_per_group":1000,"seed":2026,
#     "reference_date":"2026-09-13","groups":[{"group_id":"01","slug":"prospeccao-leads",
#         "title":"Prospecao e qualificacao de leads","seeded":true,"total_records":1122, ...}, ...]}

# tabelas de um grupo
curl -s "$BASE/api/v1/labs/cases/08/models"

# integridade referencial (exige chave de instrutor)
curl -s -H "X-Instructor-Key: $KEY" "$BASE/api/v1/labs/cases/10/integrity"
# -> {"group_id":"10","seeded":true,"checked_relations":6,"violations":[],"healthy":true}
```

---

# ApÃªndice B â€” Downloads binÃ¡rios

Seis endpoints devolvem arquivo em vez do envelope JSON. **NÃ£o use
`res.json()`** nesses endpoints â€” use `curl -OJ`.

| Grupo | Endpoint | `Content-Type` |
|---|---|---|
| 02 | `GET /files/{file_id}/download` | `â€¦officedocument.spreadsheetml.sheet` (XLSX) |
| 11 | `GET /evidence/{evidence_id}/pdf` | `application/pdf` |
| 12 | `GET /submissions/{submission_id}/feature-schema` | `application/yaml` |
| 12 | `GET /submissions/{submission_id}/model-card` | `text/markdown` |
| 12 | `GET /submissions/{submission_id}/metrics` | `application/json` |
| 12 | `GET /submissions/{submission_id}/artifacts/{artifact_id}/download` | `application/octet-stream` |

O `Content-Disposition` suggestivo faz o `-OJ` gravar com o nome sugerido pelo
servidor. Os artefatos sÃ£o determinÃ­sticos: o mesmo id devolve sempre os mesmos
bytes, o que permite comparar checksums entre execuÃ§Ãµes.

Nomes de arquivo devolvidos para `SUB-000001`:

| Endpoint | `Content-Disposition` |
|---|---|
| `/feature-schema` | `mdl-000001-schema.yaml` |
| `/metrics` | `SUB-000001-metrics.json` |
| `/model-card` | `mdl-000001-model-card.md` |
| `/artifacts/ART-000001/download` | `mdl-000001-2.1.1.bin` |

---

# ApÃªndice C â€” Endpoints de instrutor

Onze operaÃ§Ãµes exigem a chave de instrutor. Nove revelam a resposta correta do
exercÃ­cio; as outras duas sÃ£o utilitÃ¡rios de manutenÃ§Ã£o. O grupo 12 nÃ£o expÃµe
ground truth.

| Grupo | Endpoint | O que revela |
|---|---|---|
| 01 | `GET /instructor/leads/{lead_id}` | lead com o label de ground truth |
| 01 | `POST /instructor/leads/{lead_id}/classify` | label do modelo para comparaÃ§Ã£o |
| 04 | `GET /instructor/customer-events/{event_id}` | intenÃ§Ã£o e confianÃ§a ocultas |
| 05 | `GET /instructor/messages/{message_id}` | intenÃ§Ã£o real da mensagem |
| 07 | `GET /instructor/receivables/{receivable_id}` | decisÃ£o de cobranÃ§a esperada |
| 08 | `GET /instructor/unlock-requests/{request_id}` | decisÃ£o de desbloqueio esperada |
| 09 | `GET /instructor/candidates/{candidate_id}` | ground truth do candidato |
| 10 | `GET /instructor/patient-messages/{message_id}` | campos de classificaÃ§Ã£o ocultos |
| 11 | `GET /instructor/evidence/{evidence_id}` | ground truth da evidÃªncia |
| todos | `GET /groups/{case_id}/integrity` | integridade referencial |
| todos | `POST /api/v1/labs/reset` | purga e re-semeia |

> **Sem `LABS_INSTRUCTOR_KEY` configurada, todos respondem 403.** Esse Ã© o estado
> atual de produÃ§Ã£o. Para habilitar:
> `railway variables --set "LABS_INSTRUCTOR_KEY=<uma-chave-forte>"`, reiniciar o
> serviÃ§o e enviar `X-Instructor-Key: <a-chave>`.

---

# ApÃªndice D â€” Volumes por grupo

Todo grupo tem ao menos 1.000 registros na tabela principal. Os nÃºmeros sÃ£o
determinÃ­sticos: com `LABS_SEED=2026` e `LABS_TODAY=2026-09-13`, o mesmo seed
produz exatamente as mesmas contagens.

Duas mÃ©tricas, e elas nÃ£o sÃ£o o mesmo nÃºmero:

- **Principal** â€” registros da tabela que o grupo ensina a manipular.
- **Total** â€” soma de todas as tabelas do grupo, incluindo as auxiliares. Ã‰ o
  valor que aparece em `total_records` de `GET /api/v1/labs/cases`.

| Grupo | Slug | Tabela principal | Principal | Total | Modelos | OperaÃ§Ãµes |
|---|---|---|---:|---:|---:|---:|
| 01 | `prospeccao-leads` | `Lead` | 1.084 | 1.122 | 4 | 11 |
| 02 | `ingestao-taxas` | `PrimaryMarketRate` | 1.176 | 1.205 | 3 | 6 |
| 03 | `revops-bitrix` | `Opportunity` | 1.152 | 4.440 | 9 | 12 |
| 04 | `atendimento-multicanal` | `CustomerEvent` | 1.144 | 1.152 | 2 | 8 |
| 05 | `pos-venda-ecommerce` | `Ticket` | 1.140 | 4.866 | 6 | 14 |
| 06 | `purchase-order` | `PurchaseOrder` | 1.120 | 5.822 | 7 | 18 |
| 07 | `cobranca-financeira` | `Receivable` | 1.150 | 1.450 | 3 | 11 |
| 08 | `desbloqueio-confianca` | `UnlockRequest` | 1.110 | 6.391 | 6 | 14 |
| 09 | `onboarding-rh` | `Candidate` | 1.032 | 14.792 | 6 | 15 |
| 10 | `clinica-agendamentos` | `Appointment` | 1.048 | 4.598 | 7 | 19 |
| 11 | `evidencias-restore` | `RestoreEvidence` | 1.024 | 3.481 | 4 | 15 |
| 12 | `handover-modelos-ml` | `ModelSubmission` | 1.016 | 17.548 | 9 | 21 |
| | | | | | **164** | |

> Snapshot de 26/09/2026: em produÃ§Ã£o, os grupos **01, 02, 03, 05, 07, 08 e
> 10** estavam semeados; **04, 06, 09, 11 e 12** reportavam zero atÃ© a primeira
> visita. Esse estado muda conforme o uso â€” trate `total_records` como "o que
> existe agora", nÃ£o como "o que virÃ¡".

---

# ApÃªndice E â€” Caminhos compartilhados entre grupos

Os 12 grupos dividem o prefixo `/api/v1/labs/cases/{case_id}`. Por isso,
recursos de mesmo nome lÃ³gico recebem sufixos distintos. Duas rotas sÃ£o
registradas em um Ãºnico mÃ³dulo, mas respondem por **dois** grupos, decidido pelo
`{case_id}` da URL:

| Rota | Se o `{case_id}` forâ€¦ | O que devolve |
|---|---|---|
| `GET /stats` | `05` | agregados de mensagens, tickets por prioridade e status |
| `GET /stats` | `08` | agregados de solicitaÃ§Ãµes por status e decisÃµes por tipo |
| `GET /stats` | qualquer outro | **404** |
| `GET /history` | `07` | histÃ³rico de cobranÃ§a (`HIS-*`) |
| `GET /history` | `08` | histÃ³rico de desbloqueio (`UHI-*`) |
| `GET /history` | qualquer outro | **404** |

No grupo 08, cada par tem uma rota prÃ³pria equivalente:

| Grupo 08 | Path prÃ³prio | Rota compartilhada | SituaÃ§Ã£o |
|---|---|---|---|
| agregados | `GET /unlock-stats` | `GET /stats` | prÃ³pria em produÃ§Ã£o |
| histÃ³rico | `GET /unlock-history` | `GET /history` | prÃ³pria jÃ¡ em produÃ§Ã£o |

Os demais paths com sufixo de grupo: `/patient-messages` (10),
`/clinic-stats` (10), `/onboarding-stats` (09), `/evidence-stats` (11),
`/model-stats` (12), `/model-notifications` (12), `/notifications` (06).

**Consulte sempre o Swagger do grupo antes de adivinhar o path.**

---

# ApÃªndice F â€” PendÃªncias conhecidas

| # | Onde | Sintoma | Impacto |
|---|---|---|---|
| 1 | `POST /api/v1/labs/cases/11/emails/{email_id}/evidence` | Enviar um `IC` jÃ¡ existente responde **500** em vez de **409** | `IC` tem restriÃ§Ã£o `UNIQUE` no banco e o handler nÃ£o trata `IntegrityError`. Use sempre um `IC` inÃ©dito |
| 2 | `POST /api/v1/labs/cases/12/submissions` | `feature_schema` sem `nullable` (ou sem `dtype`) em cada item responde **500** | O OpenAPI declara `feature_schema` como `list[{}]`, entÃ£o o Swagger nÃ£o avisa. Sempre envie `feature_name`, `dtype` e `nullable` |
| 3 | ConfiguraÃ§Ã£o Railway | `ENVIRONMENT=development` e `DATABASE_URL` em SQLite sem volume confirmado | Ver [0.9](#09-variÃ¡veis-de-ambiente-em-produÃ§Ã£o) |

Os itens 1 e 2 sÃ£o defeitos de tratamento de erro (exceÃ§Ãµes de integridade de
dado nÃ£o tratadas viram 500 em vez de 4xx), nÃ£o problemas de contrato. As 169
operaÃ§Ãµes de labs deste guia jÃ¡ respondem em produÃ§Ã£o.

---

# ApÃªndice G â€” Ao adicionar um endpoint

Para nÃ£o reintroduzir ambiguidade de rota:

1. **Verifique se o path jÃ¡ existe em outro grupo.** Os 12 dividem o mesmo
   prefixo; um nome repetido colide. Use um sufixo especÃ­fico
   (ApÃªndice E).
2. **DÃª um `operation_id` Ãºnico**, no formato `labs_groupNN_<acao>`.
3. **Respeite o envelope de paginaÃ§Ã£o** em listagens.
4. **Aceite `?scenario=`** para que o exercÃ­cio de tratamento de erro funcione.
5. **Trate `IntegrityError` como 409**, nunca como 500 â€” um payload invÃ¡lido Ã©
   erro do cliente (ApÃªndice F, itens 3 e 4).
6. **Mantenha o registro em `docs/openapi.yaml` e na coleÃ§Ã£o Postman** em dia â€”
   regere com os scripts do ApÃªndice H.
7. **Atualize este arquivo** com o novo endpoint.

---

# ApÃªndice H â€” Ferramentas de apoio

| Recurso | Caminho |
|---|---|
| ColeÃ§Ã£o Postman | `postman/Quantum-Commerce-API.postman_collection.json` â€” pasta `Workflow Labs` com 169 requests. Os 45 requests originais da API foram preservados. |
| OpenAPI estÃ¡tico | `docs/openapi.yaml` |
| Guia dos labs | `docs/student-workflow-labs.md` |
| Gerar artefatos | `python scripts/export_openapi.py` Â· `python scripts/export_labs_postman.py` |

A coleÃ§Ã£o Postman usa as variÃ¡veis `baseUrl` e `instructorKey`, ambas em
`postman/Quantum-Commerce-API.postman_environment.json`. Aponte `baseUrl` para a
URL de produÃ§Ã£o e preencha `instructorKey` se habilitar a chave de instrutor.
