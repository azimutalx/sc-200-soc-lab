# Playbook: triagem de phishing

## Quando usar
Um usuário reportou um e-mail suspeito, ou o Defender gerou um alerta de phishing.

## Passo a passo

1. **Não clique em nada do e-mail.** Preserve o original para análise.
2. **Identifique o remetente real:** confira o endereço, o domínio e o cabeçalho (SPF/DKIM/DMARC).
3. **Analise links e anexos:** passe o URL por um verificador (ex.: urlscan.io, VirusTotal) e cheque o anexo no Defender.
4. **Verifique o alcance:** quantos usuários receberam o mesmo e-mail? Alguém clicou ou abriu o anexo?
5. **Se houve clique ou credencial digitada:**
   - Resete a senha do usuário
   - Revogue as sessões ativas no Entra ID
   - Verifique regras de encaminhamento criadas na caixa de correio
6. **Contenção:** bloqueie o remetente/domínio e remova o e-mail das caixas afetadas.
7. **Documente:** o que aconteceu, quem foi afetado, o que foi feito e o que poderia ter evitado.

## Sinais de alerta
- Domínio parecido com o original (typosquatting)
- Urgência ou ameaça ("sua conta será bloqueada")
- Anexo inesperado, principalmente .html, .iso ou macro em Office
- Link que não corresponde ao texto exibido
