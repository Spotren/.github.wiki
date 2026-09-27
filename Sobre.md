# Spotren - Inteligência de Demanda

> **Spotren é uma plataforma SaaS B2B para transformar descoberta de mercado, qualificação de prospects e operação comercial em um fluxo único, governado por dados, permissões e regras de consumo.**

![Visão geral do workspace do Spotren, com navegação entre os módulos de operação e administração.](https://github.com/user-attachments/assets/bc237c9d-7f96-4aa0-a5b5-9d0eaa154065)

*Um workspace multi-tenant em que cada área disponível reflete o nível de acesso do usuário.*

O projeto reúne duas necessidades que costumam nascer separadas: a equipe precisa encontrar e avaliar potenciais clientes, enquanto a plataforma precisa administrar empresas, usuários, planos, limites e integrações externas com segurança. O resultado é uma aplicação orientada a workspaces, na qual múltiplas empresas usam a mesma infraestrutura sem compartilhar contexto ou dados entre si.

## Contexto do produto

![Lista de prospects com filtros, dados de contato, sinais de qualidade e estágio de qualificação.](https://github.com/user-attachments/assets/fdc53c46-3e63-4879-bd4c-2459db3f35ef)

*A área de prospects substitui a pesquisa dispersa por uma base de oportunidades pesquisável e acionável.*

Em processos de prospecção local ou regional, encontrar negócios relevantes é apenas o primeiro passo. As informações normalmente chegam de fontes distintas, precisam ser comparadas manualmente e acabam circulando entre planilhas, ferramentas de pesquisa e canais de comunicação. Esse modelo torna difícil saber quais oportunidades são realmente prioritárias, quem está trabalhando em cada uma delas e quais ações estão disponíveis para cada pessoa da equipe.

O Spotren foi pensado para tornar esse ciclo contínuo: uma empresa solicita uma análise de mercado, recebe prospects em um contexto estruturado, revisa sinais de qualidade, qualifica oportunidades e prepara uma lista de ação. Paralelamente, a plataforma mantém as regras que permitem que esse fluxo seja vendido e operado como produto SaaS, incluindo isolamento por tenant, controle de acesso, planos, entitlements, medição de uso e billing.

## O fluxo central

![Detalhe de um prospect com informações enriquecidas, sinais de priorização e ações de qualificação.](https://github.com/user-attachments/assets/f1e3e9f8-2849-416f-8bf2-6245ca99c9ea)

*A ficha do prospect reúne contexto suficiente para transformar descoberta em decisão comercial.*

O principal domínio funcional do produto é o Market Scans, o primeiro serviço pago concreto da plataforma. O fluxo começa com a solicitação de uma análise e segue para uma execução assíncrona, persistida e acompanhável. Após a conclusão, os resultados podem ser explorados em visões de tabela ou mapa, filtrados, avaliados e aprofundados individualmente.

Cada prospect pode carregar dados de contexto, evidências de origem, sinais de qualidade e informações enriquecidas. Em vez de tratar o resultado como uma exportação estática, a aplicação permite que a equipe avance uma oportunidade por estágios de qualificação e monte uma base mais preparada para abordagens futuras. A disponibilidade dos resultados também possui ciclo de vida próprio, com estados explícitos para acesso, expiração e exclusão lógica, preservando regras de retenção e rastreabilidade operacional.

## Arquitetura do sistema

![Diagrama que mostra a relação entre frontend, API, autenticação e dados.](https://github.com/user-attachments/assets/9496b203-80cc-4aef-b29a-b0cea255d4fe)

*A arquitetura separa experiência web, regras de domínio, identidade e persistência de dados.*

O Spotren é estruturado como um monorepo. O frontend, construído em Next.js e React, concentra a experiência de workspace e as superfícies administrativas. A API em Go concentra as regras de domínio: validação de tokens, escopo de tenant, autorização, billing, medição de uso, auditoria, provisionamento e serviços pagos. Um pacote de contratos TypeScript é compartilhado entre as camadas que precisam consumir formatos de domínio consistentes.

Essa divisão evita que a interface vire fonte de verdade para regras críticas. O frontend se ocupa de apresentar estados, guiar a navegação e mediar ações do navegador por rotas BFF. A API recebe a requisição autenticada, resolve o contexto efetivo e decide se a operação pode ou não acontecer. Assim, esconder uma ação na interface melhora a experiência, mas não substitui a autorização real no backend.

O PostgreSQL mantém o estado pertencente ao produto, incluindo tenants, memberships, capabilities, planos, entitlements, consumo, billing, eventos de auditoria, prospects e execuções de serviço. Manter esses dados fora do provedor de identidade permite que a aplicação evolua suas regras comerciais e de autorização sem acoplar sua modelagem ao sistema de login.

## Multi-tenancy e autorização

![Tela de membros e permissões do workspace.](https://github.com/user-attachments/assets/23de7016-a60a-4c43-8803-488e50388c7e)

*Papéis de negócio são traduzidos em capacidades verificadas no frontend e no backend.*

O workspace é a unidade de operação do Spotren. Cada empresa possui seus próprios membros, recursos, configurações, planos, consumo e dados de prospecção. Quando uma pessoa seleciona uma empresa ativa, as requisições protegidas passam a carregar esse contexto, e a API aplica o escopo de tenant antes de executar leituras ou alterações.

A identidade é fornecida pelo ZITADEL, usando Authorization Code com PKCE. No callback de autenticação, a aplicação valida o estado assinado, o `nonce` e as claims relevantes antes de criar uma sessão compacta em cookie criptografado e HTTP-only. O provedor de identidade responde quem é a pessoa; a API do Spotren responde o que ela pode fazer em cada workspace.

Essa autorização é baseada em capabilities, e não somente em papéis exibidos na tela. Por isso, o mesmo usuário pode ter diferentes níveis de acesso em empresas distintas, enquanto um operador global da plataforma continua sendo uma entidade separada de um membro de tenant. A API revalida capacidades para operações como gerenciar membros, ler resultados, executar scans, enriquecer dados, configurar billing e alterar recursos do workspace.

## Operação comercial como parte do produto

![Visão de plano, limites de uso, histórico de cobrança ou configuração de pagamento.](INSERIR-IMAGEM-USO-PLANOS-OU-BILLING-AQUI)

*A camada comercial conecta planos, limites e consumo às capacidades disponíveis em cada workspace.*

O Spotren não trata planos e cobrança como configurações externas desconectadas da aplicação. O produto mantém catálogos de planos, entitlements, medidores de uso, capabilities e provedores de pagamento. Com base nesses elementos, cada tenant consegue visualizar seu plano, limites, consumo, método de pagamento e histórico de eventos comerciais.

Essa camada também protege as transições de estado. Ter permissão para administrar billing não significa que qualquer mudança é válida: uma alteração de plano considera o estado comercial atual, a classificação da mudança e as regras de ciclo de vida antes de ser persistida. O mesmo raciocínio é aplicado à medição de uso, que sustenta serviços limitados por plano sem depender de contagens temporárias no frontend.

## Processos assíncronos e integrações

![Tela de sites ou de acompanhamento do status de provisionamento.](INSERIR-IMAGEM-SITES-OU-PROVISIONAMENTO-AQUI)

*Integrações externas são acompanhadas como estados de produto, não apenas como chamadas isoladas.*

Market Scans, enriquecimento de dados, ações de outreach e provisionamento de sites podem envolver operações que não devem bloquear a interação do usuário. Por isso, a aplicação separa aceitação da solicitação, persistência da execução e processamento do trabalho. O usuário recebe um estado compreensível na interface, enquanto a plataforma mantém informações suficientes para acompanhamento, recuperação e suporte.

Em desenvolvimento, a arquitetura oferece modos locais para validar os fluxos com menos infraestrutura. Em produção, ela pode usar Cloud Tasks para despachar tarefas. Essa estratégia torna o processamento mais resiliente e permite que a interface não precise supor sucesso imediato para uma operação externa ou demorada.

O mesmo princípio aparece no catálogo de sites gerenciados por tenant. A criação de um site associa um prospect e um template, registra uma execução de provisionamento e coordena integrações com GitHub e Vercel. Cada etapa relevante é registrada no domínio do produto, permitindo distinguir criação, processamento, conclusão e falha, além de oferecer caminhos de tentativa controlada quando necessário.

## Escopo de contribuição

![Tela administrativa da plataforma, com gestão de tenants, planos, capabilities ou auditoria.](INSERIR-IMAGEM-ADMINISTRACAO-OU-AUDITORIA-AQUI)

*As superfícies globais mantêm regras comerciais e operacionais separadas da experiência dos tenants.*

Minha contribuição no Spotren abrangeu a definição e a implementação da base full-stack do produto. Isso incluiu modelar o conceito de workspace e suas fronteiras de acesso, conectar o fluxo de identidade ao contexto de tenant, estruturar as regras de autorização e criar as superfícies necessárias para a operação de membros, planos, uso, billing e auditoria.

Também implementei a integração entre o frontend e a API por meio de contratos compartilhados e rotas BFF, com cuidado especial para que operações mutáveis fossem protegidas por verificações de origem, autenticação, capacidade, escopo de tenant e invariantes de domínio. Na prática, o trabalho envolveu transformar necessidades de produto em fluxos completos, desde o estado persistido e as regras de backend até a apresentação e o feedback na interface.

No domínio de prospecção, trabalhei na evolução do Market Scans como serviço pago integrado à arquitetura comercial da plataforma. Isso envolveu persistência de execuções, acesso condicionado a entitlements e uso, ciclo de vida de resultados, visualização e qualificação de prospects, além de suporte a enriquecimento e ações posteriores no fluxo comercial.

## Stack e práticas de engenharia

![Trecho visual da aplicação que destaque consistência de interface ou estados de sistema.](INSERIR-IMAGEM-INTERFACE-OU-ESTADOS-AQUI)

*A interface foi construída sobre estados explícitos e contratos consistentes entre as camadas do sistema.*

O frontend utiliza Next.js, React e TypeScript, com suporte a localização em português do Brasil, inglês e espanhol. Os dicionários pertencem à camada de apresentação; regras de domínio e contratos permanecem independentes de idioma. Isso permite adaptar a experiência sem criar versões divergentes da lógica de negócio.

No backend, Go organiza os serviços de autorização, tenancy, billing, metering e provisionamento. O PostgreSQL é usado para dados transacionais e estados operacionais. Operações que alteram entidades relacionadas, como transições comerciais e finalização de provisionamento, podem ser consolidadas em transações para preservar consistência entre plano, entitlement, consumo e recursos associados.

O projeto também prioriza auditabilidade em eventos de negócio relevantes, como mudanças de tenant, memberships, planos, entitlements e billing. Em vez de depender apenas de logs técnicos, essas alterações podem ser consultadas no fluxo de auditoria do produto, melhorando a capacidade de investigação e suporte operacional.

## Impacto e próximos passos

![Tela final de uma operação de prospecção concluída ou de uma visão consolidada de oportunidades.](INSERIR-IMAGEM-RESULTADO-AQUI)

*O produto centraliza o caminho entre descoberta de mercado e uma oportunidade pronta para ação.*

O Spotren substitui uma operação baseada em pesquisa manual, arquivos desconectados e conhecimento implícito por um fluxo rastreável dentro de um único produto. A equipe passa a ter um espaço para descobrir, comparar, qualificar e preparar oportunidades, enquanto a plataforma consegue governar quem acessa cada recurso, quanto é consumido e quais mudanças relevantes ocorreram ao longo da jornada.

Do ponto de vista de engenharia, o projeto estabelece uma fundação extensível para novos serviços pagos. A combinação de identidade externa, autorização de produto própria, isolamento por tenant, contratos compartilhados, medição de uso, execução assíncrona e auditoria permite expandir a plataforma sem sacrificar as fronteiras de segurança e consistência esperadas de um SaaS B2B.
