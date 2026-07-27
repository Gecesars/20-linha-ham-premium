### Projeto 20 — Linha "Ham Premium" Nacional

**Descrição:** Consolidação dos Projetos 7, 9 e 10 (wattímetro TFT, acoplador automático 100 W e analisador) como família de produtos com plataforma eletrônica comum, vendida via Mercado Livre e exportação.

**Funcionamento detalhado:** a linha compartilha identidade, protocolo,
componentes testados, processo fabril e partes não críticas do firmware, mas
mantém caminhos de RF e requisitos de segurança específicos por produto. Cada
unidade recebe identificação, versão de hardware/firmware, resultado de teste
final e calibração quando aplicável. O aplicativo descobre dispositivos e
apresenta somente funções compatíveis com cada modelo.

**MVP verificável:** lançar primeiro um único produto tecnicamente validado —
provavelmente o wattímetro — com manual, gabarito de teste, embalagem, suporte e
dez a vinte unidades piloto. O acoplador e o analisador entram na família apenas
após seus próprios gates, evitando que uma plataforma comum force lançamento
prematuro.

**Critérios de aceite principais:**
- cobertura de testes automatizados e gabarito de fim de linha por modelo;
- rastreabilidade de BOM, calibração, firmware e número de série;
- processo documentado de atualização, garantia, reparo e peças de reposição;
- interoperabilidade não compromete operação local ou proteção;
- custo completo inclui montagem, teste, impostos, devoluções e suporte.

**Dependências e riscos:** certificação aplicável, variação de componentes,
escala de suporte, calibração em produção, propriedade intelectual de terceiros
e posicionamento de preço frente a importados.

**Especificação técnica:**
- Plataforma comum: ESP32-S3, display TFT, fonte, acoplador tandem match, firmware base (LVGL + OTA + BLE) compartilhado
- Identidade visual única: mesma caixa de alumínio em 2 tamanhos, mesma serigrafia, mesmo app
- Interoperabilidade: os três aparelhos se enxergam via BLE/Wi-Fi e compõem o painel do shack (Projeto 8)

**Etapas de desenvolvimento:**
1. Definir a plataforma base (PCB núcleo + módulos de RF por produto) — engenharia uma vez, três produtos
2. App único com abas por dispositivo
3. Identidade de marca, manual bilíngue e vídeos de demonstração
4. Precificação vs. importados com imposto; margem para revenda
5. Lote piloto de cada produto; beta com radioamadores influentes (reviews no YouTube)
6. Registro de marca; avaliação de certificação Anatel por produto antes da venda formal

**Documentação a produzir:** manuais PT/EN, site da linha, política de garantia, kit de imprensa para reviewers, dossiê de certificação.

**Mercado:** radioamador brasileiro só tem opção importada com imposto alto; exportação para América Latina como segundo passo.

---
