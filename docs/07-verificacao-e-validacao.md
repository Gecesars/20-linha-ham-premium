# Verificação e validação

## Matriz inicial

| Teste | Critério | Estado | Evidência |
|---|---|---|---|
| VT-20-01 | fim de linha por modelo | pendente | relatório + dados brutos |
| VT-20-02 | rastreabilidade completa | pendente | relatório + dados brutos |
| VT-20-03 | processo de reparo | pendente | relatório + dados brutos |
| VT-20-04 | interoperabilidade sem dependência | pendente | relatório + dados brutos |
| VT-20-05 | custo completo validado | pendente | relatório + dados brutos |

## Níveis de teste

1. revisão de requisito e cálculo;
2. teste unitário/simulação;
3. inspeção e teste elétrico sem função perigosa;
4. integração em bancada com simuladores;
5. ensaio progressivo no envelope especificado;
6. piloto acompanhado;
7. regressão após alteração de hardware, firmware ou calibração.

## Regras de evidência

- relatório referencia revisão/commit e número de série;
- dados brutos são preservados em formato aberto;
- instrumentos e incertezas relevantes são identificados;
- falha não é apagada por repetição bem-sucedida;
- critério alterado depois do teste exige justificativa e nova revisão;
- a coluna Estado só muda quando a evidência estiver acessível.
