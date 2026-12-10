# Mapa do portal do Defender — Semana 1, Dia 1

> Escrito depois de errar 2 de 6 questões no simulado do Dia 1. O padrão do
> erro é sempre o mesmo: confundir recursos com nomes parecidos. Este mapa é
> a cola para não confundir de novo.

## Linha do Tempo (Timeline)

**O que é:** a história completa de um incidente ou dispositivo, em ordem
cronológica, com os ativos afetados.

**Quando usar:** um incidente já existe (phishing + alerta de endpoint +
sign-in suspeito da mesma conta, por exemplo) e você quer entender o que
aconteceu, em que ordem, e o que foi afetado.

**Não confundir com:** Caça Avançada — a Linha do Tempo mostra UM incidente
ou UM dispositivo; não faz busca em toda a organização.

## Caça Avançada (Advanced Hunting)

**O que é:** busca proativa em toda a organização com KQL, sem depender de
alerta. Você pergunta; o Defender responde com dados brutos.

**Quando usar:** nenhum alerta disparou, mas você quer saber se algo
aconteceu — por exemplo, se algum dispositivo executou `powershell.exe` de
uma pasta temporária nos últimos 7 dias. Tabela: `DeviceProcessEvents`.

**Não confundir com:** Linha do Tempo — hunting é busca ampla, com KQL, em
toda a org; Timeline é a história de um caso específico.

## Análise de Ameaças (Threat Analytics)

**O que é:** os relatórios que a Microsoft publica sobre campanhas ativas
(ransomware, por exemplo), dizendo se a sua organização está exposta, quais
ativos foram afetados e quais mitigações aplicar.

**Quando usar:** saiu um relatório de campanha nova e você quer saber
"isso me afeta?" e "o que eu faço?".

**Não confundir com:** Action Center — o Action Center mostra ações
pendentes para aprovar e remediar; ele não publica relatório de campanha nem
avalia exposição. (Foi aqui que eu errei a questão 3 do Dia 1.)

## Análise Profunda (Deep Analysis)

**O que é:** enviar um arquivo suspeito sem veredito para a Microsoft
executar num ambiente isolado (sandbox) e analisar o comportamento.

**Quando usar:** um arquivo não tem veredito e você quer saber se ele é
malicioso antes de decidir.

**Não confundir com:** criar regra de detecção ou rodar KQL — Deep Analysis
é detonação de arquivo, não consulta nem regra.

## Action Center

**O que é:** a fila de ações pendentes — aprovar, remediar, investigar
alertas.

**Quando usar:** há ações esperando decisão humana no Defender.

**Não confundir com:** Threat Analytics — Action Center é fila de trabalho,
não relatório de ameaça.

## Lição da questão 5 — conta comprometida

Desabilitar a conta no AD e esperar **não** é a primeira contenção: a sessão
do atacante continua viva, porque o token roubado segue válido até expirar.

A primeira contenção é **resetar a senha e revogar as sessões** — corta o
acesso agora. Desabilitar a conta pode vir depois, como reforço, mas nunca
como primeiro passo.

## Consulta de referência

`kql-detections/powershell-temp-folder.kql` — PowerShell executado de pasta
temporária nos últimos 7 dias, em toda a organização.
