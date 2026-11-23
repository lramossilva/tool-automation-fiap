# SoluÃ§Ã£o de Problemas - Quantum Commerce API

Guia para resolver os erros mais comuns ao usar a API em laboratÃ³rios.

## Erros de RequisiÃ§Ã£o (HTTP 4xx)

### 404 Not Found em /customers/search
Se vocÃª receber 404 ao tentar buscar um cliente, verifique se a URL estÃ¡ correta. Na Quantum API, a rota `/api/v1/customers/search` estÃ¡ definida antes da rota `/api/v1/customers/{id}`, portanto o sistema identifica corretamente a busca. Se o erro persistir, verifique se o cliente realmente existe no banco de dados usando o ID direto.

### 400 Bad Request em Reembolsos
O erro "Refunds above R$500.00 require an approved approval" ocorre quando vocÃª tenta criar um reembolso de alto valor sem um `approval_id` vÃ¡lido e aprovado. 
**SoluÃ§Ã£o**: Crie primeiro uma solicitaÃ§Ã£o de aprovaÃ§Ã£o, registre a decisÃ£o como `approved` e entÃ£o use o ID gerado no corpo do reembolso.

### 409 Conflict (Idempotency)
Ocorre em dois casos:
1. VocÃª enviou a mesma `Idempotency-Key` para dois recursos diferentes (ex: usou a mesma chave para criar um retorno e depois um caso de suporte).
2. VocÃª tentou registrar uma decisÃ£o em uma aprovaÃ§Ã£o que jÃ¡ foi finalizada.
**SoluÃ§Ã£o**: Use sempre UUIDs Ãºnicos para cada nova operaÃ§Ã£o.

### 422 Unprocessable Entity
Indica que o corpo do JSON enviado nÃ£o segue o esquema esperado (ex: falta um campo obrigatÃ³rio ou o tipo de dado estÃ¡ errado).
**SoluÃ§Ã£o**: Verifique o Swagger (`/docs`) para validar o formato exato do payload.

### 429 Too Many Requests
O endpoint `/api/v1/lab/rate-limit` permite apenas 3 requisiÃ§Ãµes por minuto por grupo.
**SoluÃ§Ã£o**: Aguarde 60 segundos ou altere o header `X-Lab-Group` para continuar os testes.

## Erros de Ambiente e Banco de Dados

### Database is locked (SQLite)
O SQLite pode travar se houver muitas conexÃµes simultÃ¢neas escrevendo no arquivo.
**SoluÃ§Ã£o**: Reinicie o servidor Uvicorn. Se estiver no Railway, o serviÃ§o reiniciarÃ¡ automaticamente.

### Erro de Seed Duplicado
Se ao rodar o script de seed vocÃª receber erros de integridade (Unique Constraint), significa que os dados jÃ¡ existem.
**SoluÃ§Ã£o**: O script de seed da Quantum API Ã© idempotente e ignora a execuÃ§Ã£o se jÃ¡ houver dados. Para limpar tudo, use o script `reset_lab.py`.

### Problemas com venv no iCloud/OneDrive
Pastas sincronizadas em nuvem podem corromper o ambiente virtual Python.
**SoluÃ§Ã£o**: Crie sua `venv` em uma pasta local fora da sincronizaÃ§Ã£o (ex: `C:\temp` ou `~/Documents/lab`).

## IntegraÃ§Ãµes e Deploy

### CORS com n8n ou Navegador
Se o n8n (versÃ£o desktop) ou um frontend nÃ£o conseguir acessar a API, verifique as configuraÃ§Ãµes de CORS no arquivo `api/app/main.py`. A API estÃ¡ configurada para aceitar origens comuns de laboratÃ³rio.

### VariÃ¡veis de Ambiente no Railway
Certifique-se de configurar a variÃ¡vel `DATABASE_URL` como `sqlite:///./quantum.db` se nÃ£o estiver usando um banco externo. A variÃ¡vel `ENVIRONMENT` deve ser `production` para desativar logs excessivos.

## Scripts de Utilidade

### Como resetar o laboratÃ³rio
Para apagar todos os dados e voltar ao estado inicial do seed:
```bash
python scripts/reset_lab.py
```
Este comando apaga o arquivo `quantum.db` e executa o seed novamente. Use com cautela, pois todos os registros criados pelos alunos (X-Lab-Group) serÃ£o perdidos.
