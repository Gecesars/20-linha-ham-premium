# Software e firmware

## Componentes previstos

| ID | Componente | Estado |
|---|---|---|
| SW-20-01 | HAL e protocolo comuns | planejado |
| SW-20-02 | UI/app por capacidades | planejado |
| SW-20-03 | boot/update | planejado |
| SW-20-04 | ferramentas de produção | planejado |
| SW-20-05 | banco de calibração | planejado |

## Organização proposta

- `firmware/`: HAL, drivers, serviços de domínio e testes embarcados;
- `software/backend/`: ingestão, regras, persistência e APIs;
- `software/frontend/`: interface de usuário;
- `software/tools/`: calibração, provisionamento, exportação e diagnóstico;
- configurações e protocolos terão schema e número de versão.

## Requisitos de qualidade

- build reproduzível e dependências fixadas;
- análise estática, formatação e testes executáveis em CI;
- testes unitários do domínio sem exigir hardware;
- simuladores/fakes para sensores e protocolos;
- watchdog, métricas de saúde e logs sem segredos;
- atualização com verificação, migração de configuração e recuperação;
- limites de fila, timeout, repetição e descarte explicitamente definidos.

## Dados fundamentais

- modelo/revisão/série
- BOM e firmware
- resultado de teste
- calibração
- garantia/reparo

## Estado atual

Não há implementação nesta baseline. O primeiro commit de código deverá incluir
instruções de build/teste e um teste mínimo automatizado.
