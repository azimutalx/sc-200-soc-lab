# Contenção de conta: local desabilita, nuvem revoga

Nota de estudo SC-200 — distinção que confundi em simulado e corrigi em 14/12/2026 (5/6 no bloco Defender XDR / Defender for Identity).

## O par que a prova adora

| Cenário | Ferramenta | Primeira contenção |
|---|---|---|
| Conta **local (AD on-premises)** comprometida | Defender for Identity | **Desabilitar a conta no Active Directory** |
| Conta **na nuvem (Entra ID)** com invasor em sessão ativa | Defender XDR / Entra ID Protection | **Redefinir a senha e revogar as sessões** |

Por quê: desabilitar a conta na nuvem e esperar deixa o token/sessão do invasor vivo. Na nuvem, o que mata o acesso é trocar a senha **e** revogar as sessões. No AD local, a contenção imediata é desabilitar a conta na origem.

## Outras distinções do mesmo bloco

- **Isolamento automático** de dispositivo ao disparar uma regra de detecção personalizada: configura nas **Ações** da regra, não na supressão nem no Centro de Ações.
- **Detecção benigna conhecida** gerando alerta: criar **supressão com escopo e duração**, nunca excluir a regra.
- **Dispositivo infectado que precisa manter Outlook/Teams**: **isolamento seletivo**, não completo.
- **Security Copilot** só enxerga dados do Defender XDR com o **plug-in do Microsoft Defender XDR habilitado** no Copilot.

## Regra de bolso

Local desabilita. Nuvem revoga. Benigno suprime. Regra age.
