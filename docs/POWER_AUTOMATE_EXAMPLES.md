# Power Automate - Quantum Commerce API

Use o conector "HTTP" do Power Automate para integrar processos de negÃ³cio com a Quantum Commerce API.

## 1. Consulta de Pedido

Busca os detalhes de um pedido para enviar um e-mail de confirmaÃ§Ã£o.

**ConfiguraÃ§Ã£o:**
- **MÃ©todo**: `GET`
- **URI**: `http://localhost:8000/api/v1/orders/ORD-2026-10001`
- **Headers**:
  - `X-Lab-Group`: `aluno-XX`

## 2. VerificaÃ§Ã£o de Elegibilidade de DevoluÃ§Ã£o

Valida se um processo de devoluÃ§Ã£o pode ser iniciado.

**ConfiguraÃ§Ã£o:**
- **MÃ©todo**: `POST`
- **URI**: `http://localhost:8000/api/v1/returns/check-eligibility`
- **Body**:
  ```json
  {
    "order_id": "ORD-2026-10005",
    "sku": "QTM-AUD-01023"
  }
  ```

## 3. CriaÃ§Ã£o de Caso de Suporte com IdempotÃªncia

Cria um ticket de suporte garantindo que falhas de rede nÃ£o gerem tickets duplicados.

**ConfiguraÃ§Ã£o:**
- **MÃ©todo**: `POST`
- **URI**: `http://localhost:8000/api/v1/support/cases`
- **Headers**:
  - `Idempotency-Key`: `guid()` (Use a expressÃ£o dinÃ¢mica `guid()`)
  - `X-Lab-Group`: `aluno-XX`
- **Body**:
  ```json
  {
    "customer_id": "CUS-1001",
    "category": "delivery",
    "summary": "Atraso na entrega",
    "description": "O pedido ORD-2026-10001 nÃ£o foi entregue no prazo."
  }
  ```

## 4. Fluxo de Reembolso com AprovaÃ§Ã£o

Integra a aprovaÃ§Ã£o nativa do Power Automate com a API.

**Passos:**
1. **HTTP**: Cria solicitaÃ§Ã£o de aprovaÃ§Ã£o na API via `POST /api/v1/approvals`.
2. **Approvals (Conector Nativo)**: Envia um card de aprovaÃ§Ã£o para o gerente no Teams/Outlook.
3. **Condition**: Se aprovado:
   - **HTTP**: Envia decisÃ£o para a API via `POST /api/v1/approvals/{id}/decision`.
   - **HTTP**: Cria o reembolso via `POST /api/v1/refunds` enviando o `approval_id`.

## 5. Tratamento de Rate Limit e Retry

O Power Automate possui uma polÃ­tica de repetiÃ§Ã£o padrÃ£o. Para a Quantum API, configure:

**ConfiguraÃ§Ã£o da AÃ§Ã£o HTTP:**
- **Settings** > **Retry Policy**:
  - **Type**: `Fixed Interval`
  - **Count**: 3
  - **Interval**: `PT10S` (10 segundos)

Isso garante que, se a API retornar um erro 429 (Too Many Requests), o fluxo aguardarÃ¡ o tempo necessÃ¡rio antes de tentar novamente.

## Dicas de JSON

Ao usar a saÃ­da de uma aÃ§Ã£o HTTP em passos seguintes, use a aÃ§Ã£o **Parse JSON**.
- **Content**: Body da aÃ§Ã£o HTTP.
- **Schema**: Use a opÃ§Ã£o "Generate from sample" e cole um exemplo de resposta da documentaÃ§Ã£o Swagger (`/docs`).
