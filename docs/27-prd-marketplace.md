# PRD — Tem Logo Ali

> Documento histórico: consulte [CLAUDE.md](../CLAUDE.md) e [o alinhamento atual](29-alinhamento-claude.md) para regras e decisões posteriores.

Versão 0.2 · 03/11/2026 · Projeto da Escadio · Rascunho para revisão da equipe.

## 1. Finalidade e controle

Este documento reúne os requisitos de produto para transformar o protótipo do Marketplace em uma operação real. O Tem Logo Ali será um braço da Escadio, construído em conjunto por Produto, Marketing, Vendas, Desenvolvimento e QA. A ideia foi idealizada pelo responsável de Produto, em conjunto com Marketing e Vendas. O responsável de Produto exercerá a função de Product Owner (PO).

Marketing e Vendas integram o projeto como sócios da Escadio. Dev FullStack e QA se somam à construção e terão participação nos lucros do projeto. A equipe trabalha com mentalidade de donos: cada integrante contribui para as decisões, assume responsabilidades em sua área e participa da construção dos resultados. Percentuais e condições de participação serão registrados em acordo próprio.

As decisões indicadas como confirmadas vêm da documentação do projeto e dos alinhamentos da equipe; as prioridades, critérios novos e processo de trabalho abaixo são propostas para revisão. Este rascunho não aprova escopo, orçamento, prazo ou lançamento. O PO consolida a versão do produto após o refinamento com Dev e QA e o alinhamento com Marketing e Vendas. Investimentos, modelo comercial e lançamento são alinhados entre os responsáveis pelo projeto e a gestão da Escadio, com decisão registrada.

O comportamento demonstrativo do protótipo não transforma automaticamente uma hipótese em regra comercial. Divergências entre documentação, código e expectativa devem virar decisões explícitas do PO. Os documentos históricos permanecem preservados.

## 2. Problema, objetivo e público

Problema de produto a validar no piloto: compradores precisam encontrar ofertas locais que atendam sua localização e comprar de diferentes lojas em uma experiência unificada; lojistas precisam de um canal de venda e operação com regras claras.

Objetivo: reunir empresas de Cianorte e região e Maringá e região em um marketplace com descoberta por localização, compra multiloja, entrega pelo lojista e retirada no estabelecimento responsável. Segmentos iniciais: varejo e comércio geral. Municípios adicionais precisam ser definidos.

Públicos: comprador; responsável pelo seller e sua equipe; administrador do marketplace. Empresa, estabelecimento físico e usuário são conceitos distintos. A decisão posterior de permitir lojas/filiais substituiu a restrição histórica de uma única loja por seller.

Nome usado no projeto: Tem Logo Ali. Domínio informado como adquirido: temlogoali.com.br. Não há confirmação de publicação de produção nesta revisão.

## 3. Situação atual

Há um protótipo local com áreas de comprador, vendedor e administração, 33 produtos, seis lojas fictícias e 12 categorias, conforme inventário de 30/10/2026. Ele demonstra navegação, produtos/variações/kits, sacola, checkout, contas, pedidos, chat, moderação e configurações.

Ainda precisam de implementação de produção: backend, banco de dados, autenticação e autorização no servidor, pagamentos/split, rotas reais, mensageria, armazenamento de mídia/documentos, downloads privados e solução fiscal conforme escopo definido. Dados locais e testes do protótipo não comprovam esses recursos em produção.

## 4. Resultado esperado e indicadores

Proposta de resultado para o piloto: um comprador conclui uma compra multiloja com pagamento real, cada estabelecimento recebe e atende sua parte, e os valores e estados podem ser conciliados até o pós-venda.

Indicadores propostos: leads de lojistas e compradores por canal; custo de aquisição; conversão de lead em lojista ativo e de visitante em comprador; conversão do checkout; primeira venda e recompra; taxa de confirmação de pagamento; pedidos atendidos no prazo prometido; cancelamentos por falta de estoque; divergências financeiras; tempo de aprovação de sellers/produtos; falhas de entrega e de acesso digital.

PO, Marketing e Vendas propõem metas, janela de medição e tamanho do piloto com a equipe. Marketing responde pela aquisição, campanhas e otimização da conversão; Vendas responde pela qualificação, relacionamento comercial e conversão de oportunidades em adesões e vendas. Produto, Dev e QA sustentam uma jornada que permita converter e atender essas demandas. Dev implementa a coleta; QA verifica eventos e cálculos; Marketing e Vendas acompanham o funil. Não há metas numéricas aprovadas nem estimativa de volume registrada.

## 5. Escopo e sequência proposta

O escopo de produto já documentado inclui compra multiloja, simples/variações, kits abertos e fechados, produtos virtuais para download (sem cursos/aulas em vídeo), filiais, moderação, comparação de preços, chat pós-compra e vitrines/selos. A presença aqui não determina que todos entrarão na primeira entrega.

| Etapa proposta | Resultado verificável |
|---|---|
| Fundação | Ambientes, identidade, empresas/estabelecimentos, permissões e persistência reais |
| Catálogo | Publicação moderada, preço/estoque, cobertura e busca com dados reais |
| Compra | Carrinho multiloja, cotação, reserva de estoque e pedidos persistidos |
| Transação | Pix/cartão, split, conciliação e reembolso homologados |
| Operação | Entrega/retirada, prazos, atendimento e notificações integrados |
| Piloto | Jornada completa validada com lojas e compradores selecionados por PO, Marketing e Vendas |

Antes de comprometer o piloto, o PO deve classificar cada módulo como obrigatório, posterior ou dependente de decisão. Kits, digitais, filiais, selos, vitrines e comparação de preços não são removidos do escopo por esta proposta; eventual adiamento exige decisão registrada. Integrações externas podem exigir investigação técnica antecipada.

Aplicativo nativo, B2B, serviços com agenda, multimoeda e canais externos não integram automaticamente o piloto; dependem de especificação e priorização próprias.

## 6. Requisitos e critérios de aceite de referência

IDs PRD são novos e não renumeram os RF históricos. Os critérios abaixo são base para o refinamento das histórias, não uma especificação completa de cada módulo.

| ID | Requisito | Critério de aceite de referência |
|---|---|---|
| PRD-01 | Identidade e acesso por escopo | Comprador A não consulta pedidos de B; equipe de uma empresa não consulta recursos de outra por URL ou API; tentativa é rejeitada no servidor. Matriz detalhada deve ser refinada. |
| PRD-02 | Adesão e estabelecimentos | Seller informa CNPJ e passa pela aprovação inicial; cada nova unidade tem cadastro e aprovação próprios; unidade não aprovada não recebe venda. |
| PRD-03 | Localização e cobertura | Cidade/CEP orientam ofertas; fora de entrega e retirada, a oferta é bloqueada também por acesso direto; troca de CEP sinaliza itens incompatíveis e checkout revalida. |
| PRD-04 | Catálogo e moderação | Produto novo e alterações editoriais exigem aprovação; preço/estoque atualizam independentemente; aprovação de conteúdo não restaura preço/estoque antigos. |
| PRD-05 | Tipos e estoque | Variações obrigatórias são validadas; kits têm ao menos dois produtos distintos e compartilham estoque dos componentes; demanda de kits e itens avulsos é agregada. Compra concorrente não gera saldo negativo. |
| PRD-06 | Carrinho e checkout multiloja | Visitante mantém carrinho ao entrar/criar conta; fechamento exige login; servidor revalida valores, disponibilidade e cobertura; compra gera pedido principal e subpedidos vinculados aos estabelecimentos. |
| PRD-07 | Pagamentos e split | Pix e crédito integram a seleção do provedor; confirmação confiável atualiza a compra; evento repetido não duplica cobrança, baixa de estoque ou efeito financeiro. Homologação depende do provedor. |
| PRD-08 | Comissão e financeiro | Comissão uniforme incide apenas sobre produtos; frete pertence ao seller; taxa do pagamento é descontada do seller sem duplicação. Totais capturados, alocações e reembolsos são conciliáveis. Percentual e base após descontos estão pendentes. |
| PRD-09 | Entrega e retirada | Entrega usa distância do trajeto pelas ruas e tarifa por km da loja; retirada exige cidade do comprador igual à da unidade, sem limite de km; ampliar entrega não amplia retirada. |
| PRD-10 | Prazo e disponibilidade | Compra disponível 24h; pagamento confirmado inicia prazo; corte padrão 15h ajustável afeta novas compras e não adia compromissos anteriores; comprador vê previsão, sem corte interno. Calendário e fórmula final precisam ser fechados. |
| PRD-11 | Estados dos pedidos | Financeiro e operação são dimensões separadas; só pagamento confirmado libera avanço operacional; cada seller avança sua parte; análise administrativa bloqueia avanço e exige motivo/auditoria. |
| PRD-12 | Pós-venda | Cancelamento, devolução, reembolso parcial/total e chargeback têm estados e efeitos explícitos sobre estoque, comissão, frete e repasse. Critérios completos dependem da política a decidir antes da implementação. |
| PRD-13 | Chat pós-compra | Somente participantes autorizados da compra acessam a conversa da loja; imagens têm limite inicial documentado de 5 MB. Gatilho exato de abertura e retenção precisam de decisão. |
| PRD-14 | Notificações | Eventos geram envio rastreável por canais definidos; falha de mensagem não regride pedido; repetição do evento não duplica notificação. E-mail/WhatsApp atuais são filas locais. |
| PRD-15 | Digital | Quando incluído na entrega, pagamento confirmado concede acesso privado ao arquivo comprado; item digital não gera frete; liberação digital não conclui entrega física da compra mista. Regras de acesso/estorno precisam ser detalhadas. |
| PRD-16 | Conta e histórico | Endereços e pedidos pertencem ao comprador; editar cadastro não altera os dados históricos da compra; recompra consulta catálogo, preços e disponibilidade atuais. |
| PRD-17 | Administração e conteúdo | Ações sensíveis respeitam permissões e geram auditoria; editor opera por campos/módulos, sem HTML/CSS/JS livres. Selos e vitrines seguem elegibilidade documentada. |
| PRD-18 | Comparação de preços | Alterar preço gera aviso sobre ofertas equivalentes de outras lojas de todo o marketplace, sem impedir atualização imediata. Regra de equivalência precisa ser refinada. |

## 7. Regras de referência que evitam ambiguidades

- Entrega: realizado → pagamento confirmado → em separação → pronto para envio → saiu para entrega → entregue.
- Retirada: realizado → pagamento confirmado → em separação → pronto para retirada → retirado.
- Digital: realizado → pagamento confirmado → entregue, com disponibilização efetiva do arquivo.
- Cada subpedido preserva identificação e endereço da unidade responsável na compra. O vínculo fiscal deve seguir o estabelecimento vendedor, conforme regra do projeto.
- Saldo numérico de estoque permanece interno; comprador vê disponibilidade.
- Indicada: 100 ou mais pedidos realizados em um dia; manutenção por média diária de pelo menos 100 nos últimos seis meses, revista semestralmente. Não exige pagamento para a contagem.
- Oficial: aprovação de Registro de Marca, cartão CNPJ e contrato social; sem volume mínimo.
- Mídias: moda 4:5; demais grades 1:1; vídeo de página de produto em 9:16. Galeria tem ordem configurável.
- Faixas de CEP, trajeto de teste e parâmetro de minutos/km atuais são demonstrativos. Comissão após desconto e benefício custeado pelo seller no código são hipóteses comerciais que exigem validação.

## 8. Requisitos de qualidade para refinamento

Requisitos propostos: autorização por recurso no servidor; operações financeiras idempotentes; valores monetários exatos; estoque consistente sob concorrência; arquivos privados protegidos; auditoria de ações sensíveis; recuperação de backups verificada; monitoramento de falhas e procedimento de reversão de implantação.

Dev propõe arquitetura, serviços e limites técnicos; QA define cenários e evidências; PO aceita o impacto em custo, prazo e experiência. Definir antes do piloto: navegadores/dispositivos suportados, critérios de acessibilidade, volume esperado, tempos de resposta, disponibilidade e metas de recuperação. Nenhum número fica aprovado implicitamente.

## 9. Decisões pendentes e alinhamento da equipe

O PO organiza e acompanha as pendências abaixo. Regras de produto são consolidadas pelo PO após ouvir as áreas envolvidas; decisões de investimento, modelo comercial e lançamento exigem alinhamento com os responsáveis do projeto e a gestão da Escadio. Os IDs PO identificam o registro, sem atribuir todas as decisões a uma única pessoa.

| ID | Decisão | Apoio | Momento necessário |
|---|---|---|---|
| PO-01 | Objetivo do piloto, lojas/cidades participantes e módulos obrigatórios | Marketing e Vendas definem público/funil com PO; Dev e QA avaliam execução | Antes de fechar backlog do piloto |
| PO-02 | Orçamento, data-alvo e critérios de sucesso | Gestão da Escadio e equipe alinham investimento e capacidade | Antes de assumir compromisso de entrega |
| PO-03 | Provedor de pagamento e condições comerciais; percentual da comissão; descontos, taxas e repasses | Vendas e gestão da Escadio avaliam condições; Dev investiga viabilidade | Antes de concluir contratação e integração financeira |
| PO-04 | Políticas de cancelamento, devolução, reembolso, disputas e atendimento | QA mapeia exceções; Dev avalia efeitos; apoio especializado quando necessário | Antes de fechar pós-venda e vender |
| PO-05 | Municípios/CEPs, calendário, fórmula de prazo e regras de logística | Dev avalia base geográfica; QA testa limites | Antes da homologação logística |
| PO-06 | Fiscal, documentos operacionais e responsabilidades de cada estabelecimento | Dev avalia integrações; apoio contábil/jurídico conforme necessário | Antes de definir integração fiscal e operar |
| PO-07 | Critérios de equivalência de produto, chat, digitais e permissões detalhadas | Dev e QA refinam alternativas | Antes de implementar cada módulo |
| PO-08 | Custeio e limites de cupons/frete grátis; prioridade de selos/vitrines | Marketing e Vendas propõem com PO; Dev e QA avaliam consistência | Antes de ativar benefícios em produção |
| PO-09 | Política de sessões, canais de comunicação e uso/retenção de dados | Dev e QA; apoio especializado conforme necessário | Antes da homologação e uso de dados reais |

Cada decisão deve registrar escolha, data, responsável, justificativa e requisitos/histórias afetados. Até a decisão, a equipe pode preparar estrutura técnica reversível, mantendo a dependência visível.

## 10. Responsabilidades e aceite

O PO responde por consolidar visão, valor, escopo, prioridades, regras de negócio, esclarecimentos e aceite funcional, com contribuição ativa de toda a equipe. A responsabilidade por Produto organiza o trabalho e mantém as decisões claras dentro da construção coletiva do projeto.

Marketing responde por posicionamento, campanhas, geração de leads, aquisição e otimização da conversão. Vendas responde por prospecção, qualificação, negociação, adesão de lojistas e conversão comercial. As duas áreas participam desde o planejamento, levando evidências do mercado ao backlog e preparando aquisição, ativação e vendas para o piloto.

O Dev responde por desenho e implementação técnica, estimativas, integrações, testes de desenvolvimento, implantação e documentação técnica. O QA participa do refinamento, identifica lacunas, planeja e executa validação, registra defeitos e comunica risco com evidências. O QA não concentra sozinho a responsabilidade pela qualidade.

Uma história está pronta para começar quando tem objetivo, prioridade, regras, critérios verificáveis, referência visual quando aplicável e dependências resolvidas ou trabalho independente delimitado. Está concluída quando implementada, revisada tecnicamente, validada nos critérios, com evidências e documentação atualizadas e aceita pelo PO. Exceções devem ser explícitas; um defeito que impede o critério de aceite mantém a história pendente.

Proposta para liberação: Dev confirma prontidão técnica e recuperação; QA apresenta resultado da validação e riscos; PO aceita o resultado de produto; Marketing e Vendas confirmam prontidão das campanhas, comunicação e operação comercial. A decisão de lançamento é alinhada entre os responsáveis do projeto e a gestão da Escadio e fica registrada. Pagamentos, isolamento de acesso, integridade de estoque e conciliação precisam estar validados antes de vendas reais. O protótipo não substitui essa evidência.

## 11. Fontes e documentos relacionados

- [Inventário e limites atuais](26-inventario-e-revisao-2026-10-30.md).
- [Regras e administração](13-regras-pedidos-administracao.md).
- [Retirada e estabelecimentos — substitui loja única por seller](16-retirada-por-estabelecimento.md).
- [Conta e navegação](14-conta-comprador-e-navegacao.md).
- [Localização, frete e cobertura](15-localizacao-frete-e-cobertura.md).
- [Tipos de produto](11-tipos-de-produto.md).
- [Especificação histórica e RF](01-especificacao.md), [acessos](02-acessos.md), [arquitetura proposta](04-arquitetura.md), [pagamentos](07-pagamentos-split.md) e [decisões históricas](06-decisoes-e-roadmap.md).
- Detalhes de UI e mídia nos documentos 17 a 25. São referências a revisar; não definem isoladamente prontidão de produção.
- [Guia de documentação e responsabilidades](28-guia-equipe-po-dev-qa.md).

## 12. Revisão desta versão

| Papel | Revisão esperada | Situação |
|---|---|---|
| PO | Validar escopo, regras, pendências, indicadores e prioridades | Pendente |
| Dev FullStack | Avaliar viabilidade, dependências, arquitetura e estimativas | Pendente |
| QA | Avaliar testabilidade, fluxos alternativos e critérios de aceite | Pendente |
| Marketing | Validar posicionamento, aquisição, jornada de conversão e indicadores do funil | Pendente |
| Vendas | Validar proposta comercial, adesão de lojistas, oportunidades e metas de vendas | Pendente |

Histórico: 03/11/2026 — versão 0.1: criação do rascunho e definição do papel de PO. Versão 0.2: projeto vinculado à Escadio, origem da ideia registrada, inclusão de Marketing e Vendas e responsabilidades com mentalidade de donos. Nenhum prazo, contratação, percentual de participação ou lançamento aprovado por esta versão.
