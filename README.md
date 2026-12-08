# SC-200 SOC Lab

Laboratório de SOC e estudos para a certificação Microsoft **SC-200 (Security Operations Analyst)**.

Estou entrando na área de SOC. Este repositório documenta o que estou aprendendo **na prática**: detecções em KQL, investigações, playbooks de resposta a incidentes e automação para SOC.

> Em construção, semana a semana, junto com o plano de estudos de 5 semanas (09/12/2026 a 12/01/2027).

## O que tem aqui

| Pasta | Conteúdo |
|---|---|
| `kql-detections/` | Regras de detecção em KQL para o Microsoft Sentinel |
| `hunting-queries/` | Consultas de threat hunting, com o cenário e o que procurar |
| `incident-playbooks/` | Passo a passo de triagem e resposta a incidentes |
| `python-automation/` | Scripts de automação e enriquecimento para SOC |

## Plano de estudos

- **Semana 1 — Defender XDR e Endpoint:** triagem de incidentes e alertas, Defender for Endpoint/Identity/Office/Cloud Apps, Entra ID
- **Semana 2 — Sentinel:** workspace, conectores, ingestão de logs, retenção, workbooks
- **Semana 3 — Detecções e automação:** regras de analytics, MITRE ATT&CK, playbooks, automatic attack disruption
- **Semana 4 — Resposta a incidentes:** incidentes multiestágio, contenção, erradicação, documentação, Security Copilot
- **Semana 5 — Threat hunting e revisão:** KQL avançado, Advanced Hunting, revisão dos 3 domínios e simulado oficial

## Domínios da prova SC-200

- Gerenciar o ambiente de operações de segurança: 40–45%
- Responder a incidentes de segurança: 35–40%
- Threat hunting: 20–25%

## Como usar

Cada detecção e consulta tem um cabeçalho explicando **o que detecta, em qual tabela, qual técnica MITRE e quais falsos positivos esperar**. Nada aqui usa dados reais de nenhuma empresa — são laboratórios e exemplos de estudo.

## Sobre mim

Hemerson Abreu dos Santos — desenvolvedor back-end (PHP/Laravel, Python, SQL, Docker, Linux, Git), DevSecOps e Lean Six Sigma Green Belt, em transição para SOC.

- LinkedIn: [@hemersonabreu](https://www.linkedin.com/in/hemersonabreu)
- GitHub: [@azimutalx](https://github.com/azimutalx)
