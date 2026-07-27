# Interfaces e modelo de dados

## Interfaces

| ID | Interface | Contrato a documentar |
|---|---|---|
| IF-20-01 | USB | direção, níveis, conector/protocolo e falhas a definir |
| IF-20-02 | BLE/Wi-Fi opcional | direção, níveis, conector/protocolo e falhas a definir |
| IF-20-03 | protocolo versionado | direção, níveis, conector/protocolo e falhas a definir |
| IF-20-04 | gabarito de fábrica | direção, níveis, conector/protocolo e falhas a definir |
| IF-20-05 | portal de suporte | direção, níveis, conector/protocolo e falhas a definir |

Para cada interface elétrica serão registrados pinos, níveis absolutos,
referência de terra, isolação, proteção, direção, estado em reset e chicote. Para
cada protocolo serão registrados framing, versão, autenticação, timeout,
repetição, idempotência e compatibilidade.

## Entidades e grandezas

| ID | Dado | Metadados obrigatórios |
|---|---|---|
| D-20-01 | modelo/revisão/série | unidade, faixa, qualidade e retenção a definir |
| D-20-02 | BOM e firmware | unidade, faixa, qualidade e retenção a definir |
| D-20-03 | resultado de teste | unidade, faixa, qualidade e retenção a definir |
| D-20-04 | calibração | unidade, faixa, qualidade e retenção a definir |
| D-20-05 | garantia/reparo | unidade, faixa, qualidade e retenção a definir |

## Regras de dados

- valor inválido não é zero;
- unidade e escala pertencem ao contrato;
- dado atrasado ou reconstruído deve ser identificável;
- identidade de dispositivo e calibração não podem ser inferidas pelo endereço;
- alterações de schema exigem migração e teste de compatibilidade;
- retenção e acesso devem respeitar a finalidade declarada.
