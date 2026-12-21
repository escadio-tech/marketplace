# Alinhamento com a referência atual

O [CLAUDE.md](../CLAUDE.md) é a referência de negócio mais atual recebida para este projeto. Decisões registradas do PO prevalecem; em seguida vêm o CLAUDE, o PRD v0.2 e o protótipo. As seções 1–12 prevalecem sobre trechos históricos divergentes da seção 13. Não converter itens marcados como proposta ou pendente em decisões tomadas.

## Diferença entre a referência e esta cópia

Esta cópia contém o protótipo HTML/CSS/JavaScript em `prototype/`, servido por `server.mjs`, com testes Node. Não contém `apps/web`, Next.js, NestJS, Docker Compose, a infraestrutura ou os arquivos de agentes e CI descritos no CLAUDE. O documento relata uma aplicação posterior em `AranhaLab/mkt-local`; sua disponibilidade e seu estado atual ainda precisam ser verificados com acesso ao código. Quantidades do catálogo, rotas, recursos e controles descritos como implementados naquela aplicação não foram verificados nesta cópia. O protótipo é demonstrativo: não disponibiliza backend, pagamentos, banco ou autenticação reais.

O README e os documentos anteriores registram a história do protótipo. Quando afirmam regras diferentes, como nome, tecnologia ou hospedagem, consultar o CLAUDE e decisões posteriores do PO. Em particular, o CLAUDE descreve Next.js 15, NestJS planejado, PostgreSQL 17 e uma VPS com Docker e Caddy, com o provedor ainda pendente; o plano histórico de OCI e versões distintas não comprova contratação nem sobrepõe essa referência.

## Regras para orientar a próxima implementação

- Marketplace regional white label, com Cianorte como primeira cidade, áreas de marketplace, classificados e mapa; isolamento por cidade e por recurso deve ser garantido no servidor.
- Compra multiloja gera pedido e subpedidos, com revalidação de preço, estoque e cobertura; pagamento confirmado libera o fluxo operacional. Comissão incide sobre produtos, nunca frete; taxas e provedor seguem pendentes.
- Estoque exige reserva e baixa transacionais, prevenção de saldo negativo e idempotência; kits consomem componentes. Integrações e webhooks são contratos futuros, não serviços prontos nesta cópia.
- Login real, dados pessoais, uploads, pagamentos e administração exigem controles no servidor; armazenamento do navegador é apenas demonstrativo.
- Classificados, publicidade, moderação, logística, políticas de pós-venda e privacidade têm decisões ou propostas a completar nas seções 5–12 do CLAUDE.

## Próximos passos

1. Obter acesso ao repositório e à versão Next.js mencionados no CLAUDE; conferir branch, histórico, direitos de uso e diferenças antes de incorporar código.
2. Comparar as implementações reais com as regras vigentes, classificando o que funciona, é simulado, está ausente ou depende de decisão do PO.
3. Priorizar as pendências PO-01 a PO-09 e as adicionais da seção 12; registrar decisões e atualizar documentos afetados.
4. Preparar a fundação e os testes de integração e segurança de acordo com a arquitetura aprovada e os recursos efetivamente disponíveis; só então conectar serviços reais e planejar a publicação.

Verificação nesta cópia: `npm test` executou 82 testes com sucesso em 21/12/2026. Isso verifica apenas a suíte do protótipo, não as funcionalidades da aplicação Next.js nem a prontidão para produção.
