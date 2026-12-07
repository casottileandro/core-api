# Alterações do projeto de corridas

## Em desenvolvimento — 7 de dezembro de 2026

- Preparada atualização do canal de notificações iOS para APN 6.5, Pushok 0.19.1 e JWT 4.3.1, exigindo PHP 8.4. A alteração tenta retirar a cadeia antiga bloqueada pelos alertas de segurança do Composer sem desligar a verificação.
- CI do Core API alterado para PHP 8.4 e auditoria das dependências instaladas. Esta proposta permanece em rascunho até o Composer instalar, o CI passar e uma notificação APNs ser testada com credenciais de teste.
- A integração com FleetOps e Fleetbase, incluindo Docker, composer.lock e publicação, ainda não foi aplicada.
