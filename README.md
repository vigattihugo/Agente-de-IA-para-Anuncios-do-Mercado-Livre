# 🤖 Agente de IA para Anúncios do Mercado Livre

> Dois agentes de IA para o Mercado Livre construídos em **n8n**: um **atendente** que responde compradores em tempo real e um **estrategista** que analisa métricas de campanhas ADS e gera planos de ação priorizados.

---

## 📋 Sumário

- [Situação](#situação)
- [Tarefa](#tarefa)
- [Ação](#ação)
- [Resultado](#resultado)
- [Arquitetura](#arquitetura)
- [Agente 1 — Atendente](#agente-1--atendente)
- [Agente 2 — Estrategista](#agente-2--estrategista)
- [Tradeoffs e limitações](#tradeoffs-e-limitações)
- [Próximos passos](#próximos-passos)

---

## Situação

Vendedores do Mercado Livre enfrentam dois problemas simultâneos:

1. **Atendimento**: dezenas de perguntas repetitivas de compradores por dia, respondidas manualmente, com lentidão que prejudica conversão e reputação
2. **Gestão de ADS**: campanhas de publicidade com dados complexos (CTR, TACOS, ROAS, CPC, conversão) que exigem análise frequente e decisões rápidas para não desperdiçar verba

## Tarefa

Criar dois agentes de IA autônomos que atuem em paralelo:

- **Atendente**: responda compradores 24/7 de forma natural, conheça cada anúncio e identifique quando escalar ao humano
- **Estrategista**: receba métricas de campanha, calcule os indicadores, diagnostique o problema raiz e entregue um plano de ação priorizado

## Ação

Dois workflows independentes em **n8n**, ambos usando **GPT-4 Turbo** e **PostgreSQL**:

### Agente 1 — Atendente

Ativado por mensagens de compradores em tempo real via API Notificame:

- **Filtro anti-loop**: descarta mensagens do próprio vendedor e mensagens vazias
- **Contexto dinâmico por produto**: mapeia o `itemId` do anúncio para uma descrição focada em vendas
- **Memória de conversa**: 10 mensagens de contexto por sessão
- **Handoff inteligente**: detecta quando o comprador quer atendimento humano e sinaliza com `[HANDOFF]`
- **Log de conversas**: registra todas as interações no PostgreSQL

### Agente 2 — Estrategista

Ativado via **Chat Trigger do n8n** (interface de chat integrada), sem necessidade de produção:

- **Análise baseada em conhecimento**: todo o framework de análise de campanhas ML embutido no system prompt
- **Cálculo automático de métricas**: CTR, TACOS, CPC e taxa de conversão calculados com a ferramenta Calculator
- **Árvore de decisão completa**: diagnóstico estruturado em Vitrine → Anúncio → Escala
- **Formato padronizado de saída**: tabela de métricas classificadas + plano de ação com prioridades 🔴🟠🟡🟢
- **Memória de sessão**: 20 mensagens (para análises de múltiplas campanhas na mesma sessão)

## Resultado

| Capacidade | Antes | Depois |
|---|---|---|
| Atendimento ao comprador 24/7 | ❌ | ✅ Atendente |
| Contexto por anúncio específico | ❌ | ✅ Atendente |
| Análise de CTR, TACOS, CPC | Manual | ✅ Estrategista |
| Diagnóstico de campanha estruturado | Manual | ✅ Estrategista |
| Plano de ação priorizado | Manual | ✅ Estrategista |
| Log de conversas para análise | ❌ | ✅ Atendente |

---

## Arquitetura

```
┌─────────────────────────────────────────────────────────┐
│              AGENTE 1 — ATENDENTE                       │
│                                                         │
│  Webhook (ML/Notificame)                                │
│    → Info Base1 (tokens)                                │
│    → Edit Fields (remoteJid, pushName, itemId,          │
│                   conversation, senderType)              │
│    → Filtro de Mensagem (IF)                            │
│        └─ TRUE → Contexto do Produto (Set)              │
│                  → AI Agent                             │
│                      ↑ Calculator                       │
│                      ↑ Postgres Memory (window=10)      │
│                      ↑ GPT-4 Turbo (temp=0.4)          │
│                  → Responder (POST Notificame)          │
│                  → Log Conversa (Postgres INSERT)       │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│              AGENTE 2 — ESTRATEGISTA                    │
│                                                         │
│  Chat Trigger (n8n UI)                                  │
│    → AI Agent (framework completo de análise)           │
│        ↑ Calculator (CTR, TACOS, CPC, conversão)       │
│        ↑ Postgres Memory (window=20)                    │
│        ↑ GPT-4 Turbo (temp=0.2)                        │
└─────────────────────────────────────────────────────────┘
```

---

## Agente 1 — Atendente

### Arquivo
`IA_para_Mercado_Livre.json`

### Pré-requisitos
- n8n (self-hosted ou cloud)
- Conta na [API Notificame](https://notificame.com.br) com canal Mercado Livre
- PostgreSQL acessível pelo n8n
- Chave de API da OpenAI

### Como importar
1. n8n → **Workflows → Import from file**
2. Selecione `IA_para_Mercado_Livre.json`
3. Verifique as credenciais (`postgrespgvector` e `MinhaAPI`)

### SQL — Criar tabela de logs

```sql
CREATE TABLE IF NOT EXISTS ml_conversation_logs (
    id               SERIAL PRIMARY KEY,
    remote_jid       TEXT        NOT NULL,
    push_name        TEXT,
    item_id          TEXT,
    mensagem_cliente TEXT,
    resposta_bot     TEXT,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_ml_logs_remote_jid ON ml_conversation_logs (remote_jid);
CREATE INDEX IF NOT EXISTS idx_ml_logs_item_id    ON ml_conversation_logs (item_id);
```

### Configurar produtos

Edite o nó **Contexto do Produto** e adicione os IDs reais dos seus anúncios:

```javascript
const produtos = {
  'MLB1234567890': 'Nome e descrição compacta do produto, focada em benefícios de venda.',
  'MLB0987654321': 'Outro produto com seus diferenciais e informações de entrega.',
  'default': 'Produto digital premium. Entrega imediata. Suporte incluso.'
};
```

### Configurar webhook no Notificame
```
https://<seu-n8n>/webhook/iamercadolivre
```

---

## Agente 2 — Estrategista

### Arquivo
`Agente_Estrategista_ML.json`

### Pré-requisitos
- n8n com acesso ao Chat (não precisa de produção)
- PostgreSQL (mesma credencial do Atendente)
- Chave de API da OpenAI (mesma credencial)

### Como importar
1. n8n → **Workflows → Import from file**
2. Selecione `Agente_Estrategista_ML.json`
3. Ative o workflow

### Como usar

Acesse o workflow no n8n e clique em **"Open Chat"** (botão no canto superior direito). Cole os dados da campanha no chat:

```
Produto: Esmerilhadeira Angular
Período: 7 dias
Impressões: 34.785
Cliques: 488
Vendas: 2
Investimento ADS: R$ 15,00
Receita Total: R$ 296,00
ROAS Objetivo atual: 10
Valor do produto: R$ 148,00
Margem líquida: 18%
```

O agente irá calcular CTR, TACOS, CPC e conversão, classificar cada métrica e entregar o diagnóstico + plano de ação.

### Formato de saída do Estrategista

```
## Análise — [Nome do Produto]
Período: 7 dias

### Métricas Calculadas
| Métrica      | Valor           | Classificação |
|---|---|---|
| CTR          | 1,4%            | 🟢 Bom        |
| TACOS        | 5,1%            | 🟠 Atenção    |
| CPC          | R$ 0,03         | ✅ Excelente  |
| Conversão    | 244 cliques/venda | 🔴 Ruim     |

### Diagnóstico
Vitrine funcionando (CTR bom). Problema no anúncio (conversão ruim).
TACOS no limite — margem de 18% permite até 6%.

### Plano de Ação
1. 🔴 Revisar descrição e fotos internas do anúncio — fazer hoje
2. 🔴 Comparar preço+frete vs concorrentes — fazer hoje
3. 🟠 Verificar avaliações (< 4.5 prejudica conversão) — até 2 dias
4. 🟡 Considerar diminuir ROAS de 10 → 8 após melhorar anúncio — após 3 dias

### Reavaliar em
01/07/2026 (3 dias)
```

### ⚠️ Regra crítica sobre ROAS (o agente sempre lembra)

Após mudança do ML para sistema ROAS, a lógica **inverteu**:

| Para... | Faça... |
|---|---|
| Ganhar mais impressões | **Diminuir** o ROAS objetivo |
| Gastar menos / menos impressões | **Aumentar** o ROAS objetivo |

| ROAS | Equivalente ACOS antigo |
|---|---|
| 20 | 5% (muito restritivo) |
| 10 | 10% |
| 5 | 20% (agressivo) |

---

## Tradeoffs e limitações

### ⚠️ Sem fila de mensagens (Atendente)

O webhook do n8n é síncrono e sem buffer. Picos simultâneos de mensagens (flash sales, promoções) podem perder execuções.

**Solução para produção**: ativar **n8n Queue Mode** com Redis, ou usar intermediário como AWS SQS.

### ⚠️ Mapa de produtos inline (Atendente)

O contexto dos produtos está embutido em JS no nó `Contexto do Produto`. Funciona bem para até ~50 anúncios.

**Para catálogos maiores**: substituir por query Postgres:
```sql
SELECT descricao FROM produtos WHERE item_id = '{{ $json.itemId }}' LIMIT 1;
```

### ⚠️ Handoff sem automação (Atendente)

O agente sinaliza `[HANDOFF]` mas não notifica o vendedor automaticamente.

**Implementação sugerida**: nó `IF` após o `Responder` que verifica `[HANDOFF]` e dispara webhook/e-mail.

### ⚠️ Estrategista sem dados em tempo real

O Estrategista depende de dados colados manualmente. Não conecta na API do ML automaticamente.

**Evolução futura**: adicionar nó HTTP Request para puxar métricas da API oficial do ML Advertising.

### ⚠️ Custo por análise (contextWindowLength)

O Estrategista usa janela de 20 mensagens — análises longas com muitas campanhas aumentam o custo por execução.

---

## Próximos passos

- [ ] Adicionar IDs reais dos anúncios no nó **Contexto do Produto** (Atendente)
- [ ] Criar notificação automática de `[HANDOFF]` para o vendedor (Atendente)
- [ ] Migrar mapa de produtos para tabela Postgres (Atendente)
- [ ] Conectar Estrategista à API do ML Advertising para puxar métricas automaticamente
- [ ] Substituir `gpt-4-turbo` por `gpt-4o` (mais rápido e barato)
- [ ] Configurar n8n em Queue Mode com Redis para produção (Atendente)
- [ ] Painel de analytics com os dados do `ml_conversation_logs`

---

## Stack

| Tecnologia | Papel |
|---|---|
| [n8n](https://n8n.io) | Orquestrador dos fluxos |
| [OpenAI GPT-4 Turbo](https://platform.openai.com) | Modelo de linguagem (ambos agentes) |
| [PostgreSQL](https://www.postgresql.org) | Memória de conversa + logs |
| [Notificame API](https://notificame.com.br) | Gateway de mensagens ML (Atendente) |
| [LangChain (n8n)](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/) | Framework dos agentes |

---

## Licença

MIT


