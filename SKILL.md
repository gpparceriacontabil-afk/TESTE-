---
name: railway-deploy-checklist
description: Executa o checklist completo de deploy Railway/Docker — seed de banco, Dockerfile, variáveis de ambiente e diagnóstico de problemas conhecidos.
---

# Skill: Railway Deploy Checklist

Esta skill garante que um projeto FastAPI + SQLite seja deployado corretamente no Railway ou em qualquer ambiente containerizado, evitando falhas silenciosas em runtime.

## Quando usar
- Ao preparar um deploy para Railway, Docker, ou GHCR.
- Quando o banco de dados parece vazio após o deploy.
- Ao revisar se o `lifespan` do FastAPI está configurado corretamente.
- Antes de criar um Pull Request de release.

---

## 🔍 Passo 0 — Auditoria de Porta (PORT Consistency Gate)

> **Lição aprendida (6 tentativas de 502):** o proxy interno do Railway roteia para a porta que ele detecta via `EXPOSE` ou via `PORT` env var. Se o app sobe em porta diferente, o health check pode passar mas todas as requisições retornam 502.

### Verificações obrigatórias ANTES de qualquer deploy Railway:

**1. Identificar qual porta o Railway vai rotear:**
```bash
# Verificar PORT nos network logs do Railway após deploy de teste
# O campo "tcp  IP:PORTA" mostra exatamente para onde o proxy está roteando
```

**2. Checklist de consistência de porta (o agente DEVE verificar todos):**

| # | O que verificar | Como verificar | Valor esperado |
|---|---|---|---|
| A | `ENV PORT` no Dockerfile | `grep -n 'ENV PORT' Dockerfile` | Deve existir, ex: `ENV PORT=8000` |
| B | `EXPOSE` no Dockerfile | `grep -n 'EXPOSE' Dockerfile` | Deve coincidir com `ENV PORT` |
| C | Fallback no entrypoint/start cmd | `grep -n 'PORT' entrypoint.sh` | Sem fallback hardcoded diferente de `ENV PORT` |
| D | `PORT` no `railway.toml` ou dashboard | Verificar variáveis de ambiente | Deve coincidir com `ENV PORT` |
| E | Log de startup do uvicorn | `"Uvicorn running on http://0.0.0.0:XXXX"` | XXXX deve ser o mesmo valor de `ENV PORT` |
| F | Network log do Railway | TCP connections no painel Network | Porta destino deve ser igual a `ENV PORT` |

**3. Padrão correto e obrigatório no Dockerfile:**
```dockerfile
# REGRA: ENV PORT deve ser definido ANTES do CMD/ENTRYPOINT
# Valor padrão = porta que o Railway proxy está configurado para usar
ENV PORT=8000  # confirmar nos network logs do Railway qual porta é usada
EXPOSE 8000   # DEVE ser igual ao ENV PORT acima
```

**4. Padrão correto no entrypoint:**
```sh
# SEM fallback hardcoded — usar apenas $PORT (que vem do ENV PORT do Dockerfile)
exec uvicorn src.api.main:app \
    --host 0.0.0.0 \
    --port "${PORT}" \
    --workers 1 \
    --log-level info
```

**5. ⚠️ Anti-padrões que causam 502:**
```sh
# ❌ ERRADO: fallback diferente do EXPOSE
--port "${PORT:-8080}"  # se Railway roteia para 8000 e PORT não é injetado → 502

# ❌ ERRADO: EXPOSE diferente do ENV PORT
ENV PORT=8000
EXPOSE 8080  # proxy vai para 8080, app está em 8000 → 502

# ✅ CORRETO: tudo alinhado
ENV PORT=8000
EXPOSE 8000
exec uvicorn ... --port "${PORT}"  # usa o ENV PORT diretamente
```

**6. ✅ Procedimento CONFIRMADO em produção (SBK Analysis V2 — 2026-05-06):**

> **Raiz do problema descoberta:** O Railway possui DUAS configurações de porta SEPARADAS e frequentemente inconsistentes:
> - **`PORT` env var auto-injetado** pelo Railway runtime (ex: `8080`)
> - **Internal Port do proxy** configurado no serviço (ex: `8000`)
>
> Mesmo que o app suba na porta correta conforme o `PORT` injetado, o proxy roteia para uma porta diferente → 502.

**Sintoma característico:**
```
# Nos deploy logs:
HOST=0.0.0.0  PORT=8080          ← Railway injetou PORT=8080
Uvicorn running on http://0.0.0.0:8080

# Nos network logs do painel Railway:
tcp  10.x.x.x:8000  ← proxy roteando para 8000
```
Health check passa (Railway testa via `$PORT` = 8080), mas requisições chegam na 8000 → connection refused → **502**.

**Diagnóstico rápido:**
1. Nos **deploy logs**: anotar a porta do `Uvicorn running on http://0.0.0.0:XXXX`
2. No painel **Network** do Railway: anotar a porta do campo TCP `IP:PORTA`
3. Se os dois valores forem DIFERENTES → esse é o problema

**Solução definitiva — Railway Dashboard:**
```
Railway Dashboard
  └── Service → Variables
        └── Adicionar manualmente: PORT = [porta que o proxy usa]
               (ex: PORT = 8000)
```
A variável manual sobrescreve o valor auto-injetado pelo Railway, alinhando o que o app ouve com o que o proxy roteia.

**Verificar após corrição:**
- Deploy logs: `HOST=0.0.0.0  PORT=8000` (ou a porta do proxy)
- `Uvicorn running on http://0.0.0.0:8000`
- Network logs: TCP para `:8000` ← igual ao uvicorn
- HTTP: **200** em vez de **502** ✅

---

## ✅ Passo 1 — Seed de Banco (OBRIGATÓRIO)

Em ambientes Docker/Railway com SQLite, o banco é **recriado a cada novo container**.  
**TODO dado de configuração deve ser semeado via código**, nunca inserido manualmente.

Verificar se `main.py` (ou equivalente) contém o padrão abaixo:

```python
import json
from contextlib import asynccontextmanager
from sqlalchemy.orm import Session

_DEFAULT_CONFIGS = [
    {"name": "Meu Indicador", "formula": "a / b", "variables_json": {...}},
    # ... outros defaults obrigatórios
]

def _seed_configs(db: Session, Model, defaults: list):
    """Seed configs se a tabela estiver vazia. Idempotente."""
    if db.query(Model).count() == 0:
        for cfg in defaults:
            db.add(Model(**cfg))
        db.commit()

@asynccontextmanager
async def lifespan(app):
    db = SessionLocal()
    try:
        _seed_configs(db, IndicatorConfig, _DEFAULT_CONFIGS)
    finally:
        db.close()
    yield

app = FastAPI(lifespan=lifespan)
```

### Regras do Seed
- ✅ **Idempotente**: verifica `count() == 0` antes de inserir
- ✅ **Seguro**: nunca duplica dados existentes
- ✅ **Completo**: cobre TODOS os dados necessários (indicadores, parâmetros, roles)
- ✅ **Sem efeitos colaterais**: não altera dados já existentes

---

## ✅ Passo 2 — Dockerfile — Checklist

```dockerfile
# Criar pastas de sistema ANTES de copiar código
RUN mkdir -p artifacts/uploads artifacts/reports artifacts/evidencias logs

# Nunca copiar .env real
# COPY .env .  ← PROIBIDO

# Porta padrão: confirmar nos network logs do Railway qual porta o proxy usa
# EXPOSE deve ser IGUAL ao ENV PORT (ambos ou 8000 ou 8080 — nunca diferentes)
ENV PORT=8000   # ajustar conforme network logs confirmarem
EXPOSE 8000    # DEVE coincidir com ENV PORT acima
```

### `.dockerignore` — Regras Críticas
- Sempre excluir: `.env`, `*.db`, `logs/`, `artifacts/uploads/`
- **Atenção com globais**: se usar `*.txt`, adicionar `!requirements.txt`

---

## ✅ Passo 3 — Variáveis de Ambiente Obrigatórias no Railway

| Variável | Descrição |
|---|---|
| `OPENAI_API_KEY` | Chave da API OpenAI |
| `SECRET_KEY` | Chave secreta JWT |
| `PORT` | Porta de execução (Railway injeta automaticamente) |

Sempre usar dinâmico: `int(os.environ.get("PORT", 8080))`

---

## ✅ Passo 4 — Checklist Pré-Deploy

Antes de cada deploy verificar:

1. [ ] **PORT AUDIT** (Passo 0 completo): `ENV PORT`, `EXPOSE` e entrypoint todos alinhados?
2. [ ] `ENV PORT=XXXX` e `EXPOSE XXXX` com o MESMO valor no Dockerfile?
3. [ ] Entrypoint usa `${PORT}` SEM fallback hardcoded diferente?
4. [ ] Build do GitHub Actions concluído com sucesso?
5. [ ] Seed de banco implementado no `lifespan`?
6. [ ] Variáveis de ambiente configuradas no Railway (não hardcoded)?
7. [ ] Health check endpoint `/api/v2/health` ou `/health` respondendo?
8. [ ] Após deploy: log de uvicorn mostra porta == `ENV PORT`?
9. [ ] Após deploy: network logs Railway mostram TCP para mesma porta?

---

## ✅ Passo 5 — Verificação Pós-Deploy

Após o deploy:
1. [ ] Verificar logs: `"Seeded N default configs."` deve aparecer se banco estava vazio
2. [ ] Testar o fluxo principal da aplicação (upload → análise → relatório)

---

## ⚠️ Problemas Conhecidos

### Railway PORT — Comportamento Real (documentado em produção)
- **Problema**: Railway pode NÃO injetar `$PORT` como variável de ambiente em todos os cenários. Quando `$PORT` está vazio e o entrypoint tem fallback (ex: `${PORT:-8080}`), o app sobe em 8080 mas o proxy do Railway roteia para 8000 → **502 mesmo com health check passando**.
- **Sintoma característico**: Health check OK → próxima requisição retorna 502 / "connection refused"
- **Como diagnosticar**: Verificar os **network logs** do Railway → coluna TCP → campo `IP:PORTA` → se porta ≠ porta do uvicorn nos deploy logs, é esse o problema.
- **Solução**: `ENV PORT=8000` no Dockerfile garante que o app sempre sobe na porta que o proxy espera, independente de Railway injetar ou não a var.
- **Referência**: Sessão de debug SBK Analysis V2 (2026-05-06) — 6 tentativas, resolvido com `ENV PORT=8000` + remoção de fallback.

### SQLite em Container
- **Problema**: Banco é efêmero — todos os dados somem ao reiniciar o container.
- **Solução para dados de configuração**: Seed automático no `lifespan`.
- **Solução para dados de usuário/ingestões**: Usar volume persistente no Railway ou migrar para PostgreSQL.

### Fontes PDF Codificadas (cid:N)
- **Problema**: `pdfplumber` não lê PDFs com fontes codificadas (`cid:N`).
- **Solução**: Usar extração via IA (GPT-4o) como motor principal.

### Matching de Rubricas Financeiras
- **Problema**: IA normaliza nomes das contas — correspondência por substring exata falha.
- **Solução**: Usar `re.search()` com normalização Unicode (`unicodedata.normalize("NFKD", ...)`).

### Tags Semver no GHCR e Github Actions
- **Problema**: `permission_denied: write_package` ao executar as Actions para registro no GHCR.
- **Solução**:
  - Imagens no GHCR NÃO aceitam camelCase ou PascalCase (ex: `MeuProjeto`). Sempre force minúsculas no `publish-ghcr.yml`.
  - Repositórios privados exigem um "Personal Access Token (classic)" com permissões `write:packages` e `delete:packages`.
  - Essa chave deve ser cadastrada nos repositórios como Secret sob o nome **`CR_PAT`** e ser chamada no workflow (ex: `password: ${{ secrets.CR_PAT }}`). NUNCA conte com o `GITHUB_TOKEN` para write em Private Repos.

---

## Como usar esta skill

Peça ao agente:
> "Antigravity, use a skill `railway-deploy-checklist` para verificar se este projeto está pronto para deploy."

O agente irá:
1. Verificar se o `lifespan` com seed está implementado.
2. Revisar o `Dockerfile` e `.dockerignore`.
3. Validar de forma rigorosa as chaves de GHCR e o PAT em pipelines de versionamento, além das env vars no Railway (não hardcoded).
4. Gerar um relatório de conformidade com o checklist.
