# Join vs union e fechamento da Semana 2 — bloco de 18/12/2026

Nota de estudo SC-200 (Semana 2 — Sentinel e KQL avançado). Bloco de 6 questões respondido em 18/12/2026: **5/6** (respostas B A B B A B).

Foco: contenção de conta sincronizada, alerta virando incidente, watchlist, automation rule x playbook, RBAC do Sentinel e `join` x `union`.

## As 6 questões

1. **Conta sincronizada do AD local para o Entra ID comprometida** — resposta **B**: desabilitar a conta no Active Directory local, na origem. Revogar sessões na nuvem é complemento, não substitui: sem desabilitar na origem, o atacante loga de novo. Regra: **local desabilita, nuvem revoga**.
2. **Regra de análise gerando alertas, mas nenhum incidente para triagem** — resposta **A**: falta ativar a criação de incidentes a partir dos alertas da regra. Alerta sem essa configuração não vira incidente.
3. **Cruzar `SigninLogs` com watchlist `BadIPs`** — resposta **B**: `_GetWatchlist('BadIPs')` lê a watchlist como tabela para usar em `join`/`where`.
4. **Playbook desabilitar conta automaticamente ao criar incidente** — resposta **B**: automation rule com gatilho de incidente criado dispara o playbook. Automation rule organiza, playbook executa.
5. **Combinar duas tabelas por chave comum** — resposta dada **A**, correta **B**: `join`. Ver seção abaixo.
6. **Analista nível 1: ver dados e gerenciar incidentes, sem editar regras** — resposta **B**: Microsoft Sentinel Responder, o papel mínimo certo. Reader só vê; Contributor edita regras e playbooks, mais do que o necessário.

## Join vs union

O erro do bloco, e o ponto a fixar: **chave comum é `join`, empilhar é `union`**.

`join` cruza duas tabelas lado a lado por uma chave comum, como `UserPrincipalName`:

```kusto
SigninLogs
| where TimeGenerated > ago(1d)
| join kind=inner (
    IdentityInfo
    | project UserPrincipalName, Department
) on UserPrincipalName
```

`union` empilha linhas de tabelas com esquema compatível, uma embaixo da outra:

```kusto
union SigninLogs, AADNonInteractiveUserSignInLogs
| where ResultType != 0
| summarize Falhas = count() by UserPrincipalName
```

## Regra de bolso

Local desabilita, nuvem revoga; chave comum é `join`, empilhar é `union`; Responder gerencia incidente, Contributor edita regra.
