# Sentinel, KQL e automação — bloco de 17/12/2026

Nota de estudo SC-200 (Semana 2 — Sentinel e KQL avançado). Bloco de 6 questões respondido em 17/12/2026: **6/6** (gabarito C B A C B A).

Foco: regra agendada, KQL (`dcount`, `leftanti`, watchlist), summary rule, automation rule x playbook e agrupamento de incidentes.

## As 6 questões

1. **Detectar um IP tentando logar em muitas contas (password spray)** — resposta **C**: `summarize dcount(UserPrincipalName) by IPAddress`. O `dcount` conta valores distintos, ou seja, contas diferentes atingidas pelo mesmo IP; `count()` contaria tentativas, não contas.
2. **Listar logins de quem não está numa watchlist de VIPs** — resposta **B**: `join kind=leftanti`. O `leftanti` devolve as linhas da esquerda que não têm par na direita: é o "quem não está na lista".
3. **Resumir tabela grande e cara de consultar (ex.: `SecurityEvent`) numa tabela menor** — resposta **A**: **summary rule**, que gera o resumo em horário agendado para as detecções consultarem. Workbook visualiza, hunting investiga, conector ingere.
4. **Desabilitar automaticamente usuário comprometido no Entra ID ao criar o incidente** — resposta **C**: **playbook (Logic App) acionado por automation rule**. A automation rule atribui dono, muda severidade e chama o playbook; quem executa a ação fora do Sentinel é o playbook.
5. **Regra gerando dezenas de alertas do mesmo host, cada um virando um incidente** — resposta **B**: **agrupamento de alertas por entidade** na própria regra, reunindo os alertas num único incidente e evitando inundar a fila.
6. **Usar uma lista de IPs confiáveis dentro da consulta KQL da regra** — resposta **A**: **watchlist**, acessada na KQL com `_GetWatchlist('nome')`.

## Regra de bolso

Automation rule organiza, playbook executa; `dcount` conta contas, `count` conta tentativas.
