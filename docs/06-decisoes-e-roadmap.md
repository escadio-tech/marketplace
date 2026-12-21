> **Atualização vigente — 08/10/2026:** consulte [Regras, pedidos e Administração](13-regras-pedidos-administracao.md). Retirada por CEP da cidade sem limite de km; Indicada com 100 pedidos/dia e revisão semestral; Oficial somente por documentos. Regras antigas conflitantes abaixo são histórico.

> Documento histórico: consulte [CLAUDE.md](../CLAUDE.md) e [o alinhamento atual](29-alinhamento-claude.md) para regras e decisões posteriores.

# Decisões e roteiro de construção

## 1. Primeira rodada — respostas registradas em 02/10/2026

Fonte: respostas diretas do proprietário neste chat. Estas escolhas substituem as propostas iniciais dos documentos correspondentes.

| ID | Tema | Decisão e pendências |
|---|---|---|
| D01 | Região | Cianorte e região e Maringá e região. Municípios vizinhos, nome e domínio pendentes |
| D02 | Segmentos | Varejo e comércio geral |
| D03 | Carrinho | Compra em várias lojas ao mesmo tempo; obrigatório desde o lançamento |
| D04 | Logística | Cada loja entrega; também haverá retirada em loja |
| D05 | Receita | Apenas comissão uniforme sobre produtos; frete excluído. Percentual e tratamento de descontos pendentes |
| D06 | Recebimento | Split, com Pix e cartão de crédito como requisitos da futura escolha. Taxa de pagamento descontada do seller por pedido. Provedor e condições adiados |
| D07 | Adesão | Empresas podem se cadastrar com CNPJ obrigatório; primeiros sellers passarão por aprovação |
| D08 | Equipe | Permissões escolhidas individualmente, respeitando limites de delegação |

Não considerar proposta aceita por silêncio. Decisões indispensáveis ao lançamento precisam de resposta explícita; podemos desenvolver estrutura neutra enquanto isso.

## 2. Segunda rodada — respostas e pendências

Respostas registradas em 02/10/2026, por instrução direta do proprietário:

- Comissão igual para todos os sellers, com percentual a definir depois de conhecer o custo do pagamento.
- Comissão somente sobre produtos. Frete à parte entre seller e cliente final, sem comissão.
- Taxa de pagamento descontada do seller por pedido.
- Pix e cartão de crédito importantes para a escolha futura do provedor; condições ainda abertas.
- Cada loja define cobertura por distância em metros/quilômetros e valor de entrega.
- Não há estimativas de volume. Escolha do provedor e estimativas ficam para depois, sem bloquear especificação e protótipo.

### Terceira rodada — respostas registradas em 02/10/2026

- Frete pago junto dos produtos no mesmo checkout, destinado ao seller e sem comissão.
- Distância calculada pelo trajeto nas ruas; preço por quilômetro definido pela loja.
- Cada produto exige aprovação no início.
- Uma única loja por seller no lançamento.
- Chat interno do marketplace para atendimento direto entre comprador e loja.

### Quarta rodada — respostas registradas em 02/10/2026

- Aprovar novos títulos, descrições, atributos, especificações e imagens, inclusive alterações.
- Estoque e preço atualizam imediatamente. Ao editar preço, alertar sobre valor menor/maior do mesmo produto em outros sellers.
- Cálculo proporcional de frete confirmado.
- Chat apenas após compra, com imagens e tamanho máximo. Definição técnica inicial: 5 MB por imagem; proposta de formatos JPEG/PNG/WebP.
- Despacho no mesmo dia ou no seguinte, conforme horário de venda e corte configurado na Central de Vendedores.
- Vendas 24 horas; horário de corte não fecha checkout. Não adotar horário comercial como condição para comprar.
- Marca ainda não definida. Provedor de pagamento e volume continuam adiados.

### Quinta rodada — respostas registradas em 02/10/2026

- Despacho no próximo dia útil quando ultrapassado o corte.
- Corte padrão às 15h, ajustável pelo seller na Central de Vendedores; alteração impacta a previsão das novas compras, sem permitir atraso de compromisso já assumido.
- Contagem iniciada no horário de confirmação do pagamento.
- Comparação de preços em todo o marketplace.

Detalhes técnicos propostos: às 15h00 aplicar próximo dia útil; calendário segunda a sexta sem feriados aplicáveis à origem; referência principal no menor preço comparável. Chat após pagamento aprovado permanece como definição técnica proposta de compra concluída.

### Decisão adicional — prazo de entrega

Confirmado: calcular o prazo de transporte pela distância da entrega, com regra única da plataforma aplicada a todos os sellers. Administração autorizada configura parâmetros de tempo; sellers não os alteram. Usar distância do trajeto pelas ruas e combinar com a previsão de despacho por seller. Fórmula de tempo, valores dos parâmetros e janelas operacionais permanecem pendentes; proposta detalhada em operação. Esta decisão não modifica tarifa do frete por loja ou regra de despacho.

| ID | Decisão necessária |
|---|---|
| D09 | Confirmado: uma loja por seller no início. Múltiplos depósitos e usuário em mais de uma empresa permanecem pendentes |
| D10 | Confirmado: conteúdo editorial exige aprovação; preço/estoque imediatos, com alerta de comparação em todo o marketplace. Equivalência proposta em documento próprio |
| D11 | Confirmado: contar do pagamento confirmado; corte padrão 15h ajustável pelo seller; mesmo dia útil ou próximo; não adiar compromissos existentes. Calendário técnico e tratamento de atraso propostos em operação |
| D12 | Confirmado: trajeto nas ruas, cálculo proporcional por km e frete no checkout para seller sem comissão. Modo de rota pendente |
| D13 | Confirmado: vendas 24 horas e prazo de entrega pela distância. Pendente: parâmetros de tempo, janelas de entrega e retirada; horários operacionais não fecham checkout |
| D14 | Confirmado: prever Pix e crédito; taxa de pagamento descontada do seller por pedido. Demais métodos, parcelamento e condições adiados com o provedor |
| D15 | Confirmado: percentual uniforme, apenas produtos, sem frete. Pendente: percentual e incidência antes/depois de descontos |
| D16 | Quem financia cupons globais e frete grátis? Promoções acumulam? |
| D17 | Repasse terá prazo, retenção ou condição de entrega? Como tratar contestação após repasse? |
| D18 | Quem atende o comprador e decide disputas? Quais prazos operacionais para resposta? |
| D19 | Como sellers emitem notas atualmente? Quais ERPs e integrações são imprescindíveis? |
| D20 | Quais dados o funcionário de cada área pode ver? Quem pode reembolsar, exportar ou gerir equipe? |
| D21 | Comprador precisa criar conta antes de pagar? Login por e-mail, telefone ou social? |
| D22 | Confirmados no escopo atual: simples, variações configuráveis, kits abertos/fechados e virtuais para download sem cursos/vídeo. B2B, serviços e produtos por peso continuam pendentes |
| D23 | Confirmado: chat comprador–loja após compra, com imagens limitadas. Limite inicial 5 MB/imagem; áudio, retenção e mediação a detalhar |

## 3. Produto e investimento — pendências

| ID | Decisão necessária |
|---|---|
| D24 | Nome, marca e identidade visual ainda não definidos pelo proprietário |
| D25 | Site responsivo atende o início ou aplicativo móvel é indispensável? |
| D26 | Sem estimativas no momento; levantamento de sellers, produtos, pedidos e simultaneidade adiado pelo proprietário |
| D27 | Qual orçamento mensal de infraestrutura e serviços e qual data-alvo de lançamento? |
| D28 | Stack de aplicação, Oracle Cloud Infrastructure e PostgreSQL aprovados em 16/11/2026. Serviço fiscal a detalhar. Escolha do provedor de pagamento adiada pelo proprietário. [Arquitetura](04-arquitetura.md#stack-aprovada) |
| D29 | Quais relatórios e integrações devem existir antes da primeira venda? |
| D30 | Será um piloto com lojas convidadas? Quais lojas e cenários reais participarão? |

## 4. Roteiro proposto com critérios de saída

| Etapa | Entrega | Condição para avançar |
|---|---|---|
| 0 — Definição | Respostas, escopo aprovado, mapa de telas e fluxos | Regras comerciais e logísticas suficientes para o protótipo; provedor pode ser definido na etapa 4 |
| 1 — Fundação | Identidade, seller, equipe, região e autorização | Isolamento e delegação validados; ambientes configurados |
| 2 — Catálogo | Loja única, revisão editorial, variações, estoque, busca e comparação de preços | Conteúdo aprovado, preço/estoque independentes e comparações equivalentes |
| 3 — Compra | Carrinho, cotação, checkout e pedidos | Fluxos por loja e cenários de indisponibilidade aprovados |
| 4 — Transação | Provedor homologado, financeiro, reembolso e repasse | Valores conciliados e eventos repetidos tratados |
| 5 — Operação | Frete proporcional, despacho por corte, retirada e chat pós-compra com imagens | Venda 24 horas, prazos, chat e mídia privada validados |
| 6 — Piloto | Operação com volume e sellers controlados | Correções concluídas, recuperação testada e monitoramento ativo |
| 7 — Expansão | Cupons, campanhas, importações, avaliações e integrações | Prioridades revistas com uso real |
| 8 — Extensões | B2B, múltiplas unidades, serviços e multicanal | Necessidade comercial, regras e orçamento aprovados |

**Primeira entrega da fundação.** Subir frontend, API e PostgreSQL localmente com Docker Compose e validar a comunicação entre eles. Aplicar as primeiras migrações e carregar duas lojas e contas fictícias. Em seguida, implementar o login e verificar que um vendedor só consegue consultar os dados da própria loja, inclusive ao chamar a API diretamente. Usar o protótipo como referência para as telas.

P0 precisa estar concluído antes de venda real. P1 pode ser antecipado quando indispensável ao piloto. P2 não é descartado; deve receber especificação própria antes de desenvolvimento.

Por decisão do proprietário, prosseguir com documentação e protótipo sem escolher o provedor ou estimar volume agora. Pagamentos do protótipo serão simulados; integração real e taxas serão definidos na etapa 4, antes de habilitar vendas reais.

Em 03/10, o proprietário transferiu o desenho para o Google Stitch. Em 05/10/2026, solicitou retomar a criação das telas neste projeto, começando pelo Prompt 1. Home e base visual implementadas com dados demonstrativos; próximas áreas dependem das próximas etapas. Pagamentos demonstrativos não representam transações reais.

## 5. Registro das decisões

| Tema | Estado atual | Observação |
|---|---|---|
| Marketplace local e perfis principais | Confirmado | Instrução do proprietário |
| Seller cria equipe com acesso igual/inferior | Confirmado | Proposta de regras detalhada em acessos |
| Sem editor de HTML/CSS/JS no painel | Confirmado | Inclui código de templates e scripts livres |
| Referência WDNA | Confirmado | Pesquisa textual concluída; seleção ainda discutível |
| Regiões e segmentos | Confirmado | Cianorte/região e Maringá/região; varejo/comércio geral. Municípios detalhados pendentes |
| Carrinho e logística | Confirmado | Multiloja, entrega pelo seller e retirada |
| Monetização | Confirmado parcialmente | Comissão uniforme somente sobre produtos; percentual e tratamento dos descontos pendentes |
| Pagamento | Confirmado parcialmente | Split, Pix e crédito; taxa de pagamento do seller por pedido. Escolha e condições do provedor adiadas |
| Cobertura de entrega | Confirmado | Trajeto pelas ruas e preço por km, com limite definido pela loja |
| Frete | Confirmado | Mesmo checkout, valor destinado ao seller, sem comissão |
| Publicação de produtos | Confirmado | Aprovação de títulos, descrições, atributos, especificações e imagens; preço/estoque imediatos |
| Monitoramento de preços | Confirmado parcialmente | Todo o marketplace; alerta ao editar preço; equivalência e referência principal propostas |
| Disponibilidade e despacho | Confirmado | Venda 24 horas; pagamento confirmado inicia prazo; corte padrão 15h ajustável, dias úteis e compromisso preservado |
| Prazo de entrega | Confirmado parcialmente | Regra global única por distância do trajeto; fórmula e valores dos parâmetros de tempo a definir |
| Loja por seller | Confirmado | Uma no lançamento |
| Atendimento | Confirmado | Chat pós-compra com imagens; limite técnico inicial de 5 MB por imagem |
| Cadastro e aprovação | Confirmado para o início | CNPJ obrigatório, adesão aberta, aprovação dos primeiros sellers |
| Equipe | Confirmado | Permissões individuais; ações especiais ainda a detalhar |
| Marca e fiscal | Pendente | D19, D24 |
| Stack, hospedagem e banco inicial | Aprovados | D28. Next.js, NestJS e PostgreSQL na Oracle Cloud Infrastructure. Priorizar Ampere A1 Always Free em homologação, com Ampere A2 como opção paga sob demanda. [Plano de hospedagem](04-arquitetura.md#hospedagem-e-ambientes) |
| Orçamento, cronograma e dimensionamento de produção | Pendentes | D27–28 |
| Volume | Adiado | Proprietário ainda não dispõe de estimativas; não bloquear documentação/protótipo |

Ao responder, registrar ID, escolha, justificativa e data; atualizar requisitos impactados, sem deixar uma proposta antiga parecendo decisão vigente.

## 6. Decisões de 03/10/2026 — lojas e vitrines

- Confirmado: lojas Oficiais exigem documentação da marca e da empresa e alto volume; lojas Indicadas exigem alto volume.
- Confirmado: alto volume acima de 200 pedidos diários. Não representa estimativa da carga total da plataforma.
- Confirmado: essas lojas poderão configurar banners e posicionamento das vitrines; módulos permitem escolher quantidade de produtos.
- Confirmado na resposta seguinte: basta ultrapassar 200 pedidos em um único dia; 201 atende, sem média nem recorrência obrigatória.
- Pendente: status de pedidos contados, documentos exigidos, concessão/retirada e validade dos selos, coexistência dos selos, acesso de lojas comuns e moderação de banners/layouts.
- Proposta técnica: contar subpedidos pagos por loja no dia civil em America/Sao_Paulo, excluindo reversões integrais; status e tratamento de reversões ainda não aprovados.
- Detalhamento e critérios em [Lojas e vitrines](09-lojas-e-vitrines.md). Prioridade de implantação a definir.

## Tipos de produto — nova decisão do proprietário

Confirmados: simples sem variação visível, variações de um ou mais atributos configuráveis, kit fechado obrigatório e aberto com mínimo de dois produtos distintos, e virtual para arquivos de download. Cursos e aulas em vídeo são proibidos. Propostas iniciais: kits físicos da mesma loja, sem aninhamento, preço pela soma dos componentes; limites/formato de arquivos do protótipo não são políticas comerciais definitivas. Detalhamento em [tipos de produto](11-tipos-de-produto.md).

