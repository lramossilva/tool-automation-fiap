# CenÃ¡rios de LaboratÃ³rio - Quantum Commerce API

Este documento descreve 15 cenÃ¡rios didÃ¡ticos para explorar as funcionalidades da Quantum Commerce API. Use o header `X-Lab-Group: aluno-XX` para isolar seus dados.

## S1 ConexÃ£o e observabilidade

Objetivo: Verificar se a API estÃ¡ ativa e entender os metadados do ambiente.

Endpoints:
- `GET /health`
- `GET /api/v1/health`
- `GET /api/v1/meta`

Exemplo:
```bash
curl -H "X-Lab-Group: aluno-01" http://localhost:8000/api/v1/meta
```

SaÃ­da esperada:
JSON com versÃ£o 2.0.0, data determinÃ­stica 2026-09-13 e contagem de entidades semeadas.

O que observar:
A API retorna headers como `X-Request-ID`. O campo `seed_today` confirma que o tempo no laboratÃ³rio Ã© fixo.

## S2 Consulta de cliente e contexto

Objetivo: Obter dados detalhados de um cliente e seu contexto operacional live.

Endpoints:
- `GET /api/v1/customers/CUS-1001`
- `GET /api/v1/customers/CUS-1001/context`

Exemplo:
```bash
curl -H "X-Lab-Group: aluno-01" http://localhost:8000/api/v1/customers/CUS-1001/context
```

SaÃ­da esperada:
Dados de Marina Oliveira, incluindo `open_orders`, `returns_last_12_months` e `lifetime_value`.

O que observar:
O endpoint `/context` computa valores em tempo real baseados no estado atual do banco de dados.

## S3 CatÃ¡logo e busca de produtos

Objetivo: Explorar o catÃ¡logo de produtos com filtros de busca.

Endpoints:
- `GET /api/v1/products/QTM-NBK-00123`
- `GET /api/v1/products/search?q=QuantumBook&min_price=5000`

Exemplo:
```bash
curl -H "X-Lab-Group: aluno-01" "http://localhost:8000/api/v1/products/search?q=QuantumBook&category=electronics"
```

SaÃ­da esperada:
Lista de notebooks da linha QuantumBook.

O que observar:
Os filtros sÃ£o cumulativos. O SKU `QTM-NBK-00123` refere-se ao QuantumBook Pro 14.

## S4 Estoque e disponibilidade por regiÃ£o

Objetivo: Verificar nÃ­veis de estoque e prazos de entrega baseados no CEP.

Endpoints:
- `GET /api/v1/inventory/QTM-NBK-00123`
- `GET /api/v1/inventory/QTM-NBK-00123/availability?postal_code=01310-100`

Exemplo:
```bash
curl -H "X-Lab-Group: aluno-01" "http://localhost:8000/api/v1/inventory/QTM-NBK-00123/availability?postal_code=01310-100"
```

SaÃ­da esperada:
`available: true`, `quantity: 21`, `estimated_delivery_days: 2`.

O que observar:
O primeiro dÃ­gito do CEP define o armazÃ©m. CEPs comeÃ§ando com 0 mapeiam para BR-SP-01. O produto `QTM-NBK-00150` estÃ¡ sem estoque.

## S5 Pedido e rastreamento logÃ­stico

Objetivo: Consultar detalhes de um pedido e o histÃ³rico de eventos de entrega.

Endpoints:
- `GET /api/v1/orders/ORD-2026-10001`
- `GET /api/v1/orders/ORD-2026-10001/shipment`

Exemplo:
```bash
curl -H "X-Lab-Group: aluno-01" http://localhost:8000/api/v1/orders/ORD-2026-10001/shipment
```

SaÃ­da esperada:
Dados da transportadora Quantum Logistics e lista de eventos com timestamps.

O que observar:
O pedido `ORD-2026-10001` estÃ¡ em trÃ¢nsito. Verifique o cÃ³digo de rastreio `QTM982734BR`.

## S6 PolÃ­ticas de negÃ³cio

Objetivo: Consultar regras de devoluÃ§Ã£o e cancelamento.

Endpoints:
- `GET /api/v1/policies?category=returns&country=BR`
- `GET /api/v1/policies/search?q=devoluÃ§Ã£o`

Exemplo:
```bash
curl -H "X-Lab-Group: aluno-01" http://localhost:8000/api/v1/policies/POL-RETURN-001
```

SaÃ­da esperada:
Texto da polÃ­tica de devoluÃ§Ã£o padrÃ£o para o Brasil.

O que observar:
As polÃ­ticas sÃ£o usadas para alimentar bases de conhecimento de agentes de IA.

## S7 Elegibilidade de devoluÃ§Ã£o (Dentro do prazo)

Objetivo: Validar se um item pode ser devolvido seguindo as regras de negÃ³cio.

Endpoint:
- `POST /api/v1/returns/check-eligibility`

Payload:
```json
{
  "order_id": "ORD-2026-10005",
  "sku": "QTM-AUD-01023"
}
```

SaÃ­da esperada:
`eligible: true`. O pedido foi entregue hÃ¡ 12 dias, dentro da janela de 30 dias.

O que observar:
A API calcula a diferenÃ§a entre a data atual (2026-09-13) e a data de entrega no histÃ³rico logÃ­stico.

## S8 Elegibilidade de devoluÃ§Ã£o (Fora do prazo)

Objetivo: Testar a rejeiÃ§Ã£o automÃ¡tica de devoluÃ§Ãµes fora da janela permitida.

Endpoint:
- `POST /api/v1/returns/check-eligibility`

Payload:
```json
{
  "order_id": "ORD-2026-10007",
  "sku": "QTM-BED-01089"
}
```

SaÃ­da esperada:
`eligible: false`, `reason: "outside_return_window"`.

O que observar:
Este pedido foi entregue hÃ¡ 50 dias. A janela para o Brasil Ã© de 30 dias.

## S9 CriaÃ§Ã£o de devoluÃ§Ã£o idempotente

Objetivo: Criar uma solicitaÃ§Ã£o de devoluÃ§Ã£o garantindo que duplicatas nÃ£o ocorram.

Endpoint:
- `POST /api/v1/returns`

Header:
`Idempotency-Key: unique-uuid-123`

Payload:
```json
{
  "customer_id": "CUS-1001",
  "order_id": "ORD-2026-10005",
  "sku": "QTM-AUD-01023",
  "reason": "Produto incompatÃ­vel"
}
```

SaÃ­da esperada:
201 Created na primeira chamada. 200 OK com o mesmo corpo nas chamadas subsequentes com a mesma chave.

O que observar:
O protocolo gerado segue o padrÃ£o `QRET-2026-XXXXX`.

## S10 Suporte e classificaÃ§Ã£o de prioridade

Objetivo: Verificar a prioridade de um caso e criar um ticket de suporte.

Endpoints:
- `POST /api/v1/support/priority/check`
- `POST /api/v1/support/cases`

Exemplo de prioridade:
```json
{
  "category": "delivery",
  "impact": "high",
  "urgency": "high"
}
```

SaÃ­da esperada:
`priority: P1`, `sla_hours: 2`.

O que observar:
A matriz de prioridade define o SLA. P1 exige impacto e urgÃªncia altos.

## S11 AprovaÃ§Ã£o humana e reembolso de alto valor

Objetivo: Fluxo de reembolso que exige aprovaÃ§Ã£o manual para valores acima de R$ 500.

Endpoints:
- `POST /api/v1/approvals`
- `POST /api/v1/approvals/{id}/decision`
- `POST /api/v1/refunds`

Fluxo:
1. Tente criar reembolso de R$ 7499.90 sem aprovaÃ§Ã£o (Erro 400).
2. Crie solicitaÃ§Ã£o de aprovaÃ§Ã£o.
3. Aprove a solicitaÃ§Ã£o via endpoint de decisÃ£o.
4. Crie o reembolso enviando o `approval_id`.

O que observar:
O sistema bloqueia reembolsos altos sem o token de aprovaÃ§Ã£o de um supervisor.

## S12 PromoÃ§Ãµes e elegibilidade

Objetivo: Consultar promoÃ§Ãµes ativas e verificar se um cliente/produto Ã© elegÃ­vel.

Endpoints:
- `GET /api/v1/promotions?country=BR`
- `GET /api/v1/promotions/eligible?customer_id=CUS-1001&sku=QTM-NBK-00123`

SaÃ­da esperada:
Lista de promoÃ§Ãµes com campo `eligible` e `reason` em caso de negaÃ§Ã£o.

O que observar:
A promoÃ§Ã£o `PROMO-101` (Fashion Friday) falharÃ¡ para notebooks com `reason: category_mismatch`.

## S13 Registro de interaÃ§Ãµes

Objetivo: Manter o histÃ³rico de conversas entre o cliente e agentes (IA ou humanos).

Endpoints:
- `POST /api/v1/interactions`
- `GET /api/v1/interactions?customer_id=CUS-1001`

Payload:
```json
{
  "customer_id": "CUS-1001",
  "channel": "whatsapp",
  "message": "Como faÃ§o para rastrear meu pedido?",
  "response": "VocÃª pode usar o endpoint de shipment com o ID ORD-2026-10001.",
  "source": "ai-agent"
}
```

O que observar:
As interaÃ§Ãµes ajudam a manter o contexto em fluxos multi-turno.

## S14 Auditoria e simulaÃ§Ã£o de falhas (Lab)

Objetivo: Testar resiliÃªncia e observar logs de eventos.

Endpoints:
- `GET /api/v1/events?type=customer_lookup`
- `GET /api/v1/lab/rate-limit`
- `GET /api/v1/lab/slow?seconds=10`

O que observar:
O endpoint de rate-limit bloqueia apÃ³s 3 chamadas no mesmo minuto (Erro 429). O endpoint slow testa timeouts de integraÃ§Ã£o.

## S15 Tratamento de erros comuns

Objetivo: Identificar e tratar cÃ³digos de status HTTP corretamente.

CenÃ¡rios:
- 404: `GET /api/v1/customers/CUS-9999` (NÃ£o encontrado)
- 422: `POST /api/v1/lab/validation` com body invÃ¡lido (Erro de esquema)
- 409: `POST /api/v1/returns` com Idempotency-Key jÃ¡ usada para outro recurso (Conflito)
- 400: `POST /api/v1/refunds` sem aprovaÃ§Ã£o necessÃ¡ria (Regra de negÃ³cio)

O que observar:
A API segue padrÃµes RESTful. Erros de validaÃ§Ã£o detalham quais campos falharam.
