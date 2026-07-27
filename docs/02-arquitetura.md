# Arquitetura do sistema

## Contexto

Transformar wattímetro, acoplador e analisador em uma família coerente, rastreável e reparável sem misturar os gates técnicos específicos de cada produto.

## Fluxo funcional

```text
fontes/sensores → proteção e aquisição → processamento local
        → armazenamento/buffer → comunicação → aplicação/operador
        ← configuração autorizada, versionada e auditável
```

O sentido de retorno representa configuração; comandos que possam produzir
efeito físico só serão habilitados quando estiverem explicitamente no escopo e
possuírem intertravamentos.

## Blocos de hardware

- núcleo digital comum quando viável
- módulos RF específicos
- duas famílias de gabinete
- gabaritos de teste
- etiqueta/número de série

## Blocos de software

- HAL e protocolo comuns
- UI/app por capacidades
- boot/update
- ferramentas de produção
- banco de calibração

## Interfaces de fronteira

- USB
- BLE/Wi-Fi opcional
- protocolo versionado
- gabarito de fábrica
- portal de suporte

## Princípios

- aquisição e função segura continuam operando sem backend;
- transporte não altera unidade, qualidade ou significado do dado;
- drivers, domínio e apresentação permanecem desacoplados;
- hardware específico fica atrás de uma HAL ou adaptador testável;
- estados de boot, reset, brownout, sensor inválido e link ausente são definidos;
- relógio, identidade, configuração e calibração têm origem conhecida.

## Distribuição prevista

- lote de 10–20 do primeiro produto
- beta documentado
- assistência e peças
- expansão somente após gate

Diagramas elétricos, de implantação, sequência e estados serão adicionados às
fontes editáveis antes do gate de protótipo.
