# Alterações do projeto de corridas

## Em desenvolvimento — 7 de dezembro de 2026

- Preparada atualização do canal de notificações iOS para APN 6.5, Pushok 0.19.1 e JWT 4.3.1, exigindo PHP 8.4. A alteração tenta retirar a cadeia antiga bloqueada pelos alertas de segurança do Composer sem desligar a verificação.
- CI do Core API alterado para PHP 8.4 e auditoria das dependências instaladas. Esta proposta permanece em rascunho até o Composer instalar, o CI passar e uma notificação APNs ser testada com credenciais de teste.
- O canal APN interno foi adaptado ao construtor da versão 6 e seu teste unitário também foi atualizado. FleetOps, Fleetbase e Storefront apontam temporariamente para esta branch; o Fleetbase já gerou e auditou o novo `composer.lock`. A integração completa, testes e publicação seguem pendentes.

## Verificação — 7 de dezembro de 2026

- Adaptado o payload de notificações APNs à API da versão 6: dados personalizados e ação seguem no campo `custom`. O CI do Core API (execução 47938924422) concluiu com sucesso, incluindo instalação, auditoria, testes e cobertura.
- Ainda é necessário validar um envio APNs real em ambiente de teste com credenciais próprias antes de considerar a atualização pronta para publicação.

## Correção do Countries — 13 de dezembro de 2026

- O manifesto passou a resolver o fork `countries` corrigido (JSON5 3.1). Instalação, auditoria, lint e verificação de data passaram no PHP CI 49060917399; suíte e cobertura ainda em execução.
