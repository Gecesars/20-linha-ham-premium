# Requisitos

## Objetivo do sistema

Transformar wattímetro, acoplador e analisador em uma família coerente, rastreável e reparável sem misturar os gates técnicos específicos de cada produto.

## Requisitos funcionais iniciais

| ID | Requisito | Verificação prevista |
|---|---|---|
| F-20-01 | plataforma e protocolo comuns | teste, inspeção ou demonstração documentada |
| F-20-02 | identidade visual | teste, inspeção ou demonstração documentada |
| F-20-03 | app compatível | teste, inspeção ou demonstração documentada |
| F-20-04 | rastreabilidade | teste, inspeção ou demonstração documentada |
| F-20-05 | processo fabril | teste, inspeção ou demonstração documentada |
| F-20-06 | suporte | teste, inspeção ou demonstração documentada |

## Requisitos de aceite do MVP

| ID | Critério | Evidência requerida |
|---|---|---|
| A-20-01 | fim de linha por modelo | evidência anexada ao relatório de validação |
| A-20-02 | rastreabilidade completa | evidência anexada ao relatório de validação |
| A-20-03 | processo de reparo | evidência anexada ao relatório de validação |
| A-20-04 | interoperabilidade sem dependência | evidência anexada ao relatório de validação |
| A-20-05 | custo completo validado | evidência anexada ao relatório de validação |

## Requisitos não funcionais comuns

- estado de falha deve ser explícito e registrável;
- configurações e formatos de dados devem possuir versão;
- atualização não pode apagar calibração ou identidade sem confirmação;
- logs precisam distinguir tempo de aquisição e de recepção quando aplicável;
- montagem, teste e recuperação devem ser reproduzíveis por outra pessoa;
- nenhuma meta de desempenho será convertida em alegação comercial sem ensaio.

## Dentro do escopo

- plataforma e protocolo comuns
- identidade visual
- app compatível
- rastreabilidade
- processo fabril
- suporte

## Fora do escopo da primeira versão

- lançar três produtos juntos
- reutilizar caminho RF sem qualificação
- certificação compartilhada presumida

## Dependências

- Projetos 7, 9 e 10
- marca/identidade
- fornecedores
- processo de suporte e certificação

Mudanças de requisito serão registradas no changelog e, quando alterarem uma
decisão estrutural, em `project-management/DECISIONS.md`.
