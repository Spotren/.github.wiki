# Spotren

![Visão geral do workspace do Spotren, com navegação entre os módulos de operação e administração.](https://github.com/user-attachments/assets/06c2d5f6-903f-4d8c-8804-dbf8bed6564f)

*Workspace multi-tenant com navegação condicionada às capacidades do usuário autenticado.*

**Uma plataforma SaaS B2B multi-tenant para transformar descoberta de mercado e qualificação de prospects em uma operação comercial governada por dados, permissões e limites de uso.**

O Spotren é uma aplicação web orientada a workspaces que combina prospecção local ou regional, qualificação de oportunidades e administração comercial. O produto foi desenhado para que múltiplas empresas operem na mesma plataforma com isolamento de dados, controle granular de acesso e regras próprias de plano, uso e cobrança.

## O desafio

![Lista de prospects com filtros, sinais de qualidade, dados de contato e estágio de qualificação.](https://github.com/user-attachments/assets/3551213c-cc95-478b-a7f7-2d5432f4dd0b)

*A camada de prospecção organiza informações antes dispersas em ferramentas, pesquisas e planilhas.*

O problema não era apenas encontrar empresas potencialmente relevantes. Era transformar um processo fragmentado, manual e pouco rastreável em um fluxo operacional: descobrir negócios, consolidar evidências, avaliar qualidade, selecionar oportunidades e prepará-las para uma abordagem comercial.

Do ponto de vista técnico, isso exigia mais do que uma interface de listagem. A aplicação precisava preservar o contexto de cada tenant em todos os fluxos, aplicar permissões diferentes para leitura, execução, enriquecimento e administração, e sustentar regras de produto como entitlements, medição de uso e cobrança. Também era necessário separar com clareza o que pertence à identidade do usuário, o que pertence à empresa ativa e o que pertence à operação global da plataforma.

Outro desafio foi evitar que a camada visual se tornasse a fonte de verdade para regras críticas. Limites de plano, elegibilidade de serviços pagos, disponibilidade de resultados e autorização de ações precisavam ser resolvidos no backend, mantendo o frontend como uma experiência consistente e segura sobre contratos explícitos.

## A solução

![Detalhe de um prospect com informações enriquecidas, sinais de priorização e ações de qualificação.](INSERIR-IMAGEM-DETALHE-PROSPECT-AQUI)

*O detalhe do prospect transforma dados de descoberta em contexto para decisão e preparação comercial.*

Desenvolvi o Spotren como um monorepo com responsabilidades bem delimitadas. O frontend em Next.js oferece a aplicação de workspace e as superfícies administrativas; a API em Go concentra autenticação, autorização, escopo de tenant, regras comerciais, provisionamento e persistência; e um pacote de contratos TypeScript compartilha os formatos de dados entre as camadas que dependem deles.

No fluxo principal, um usuário autenticado seleciona seu workspace ativo e passa a operar sempre dentro daquele contexto. As chamadas protegidas carregam o identificador do tenant, enquanto a API valida o token, resolve as memberships do usuário e aplica autorização baseada em capabilities. Essa abordagem evita que permissões sejam reduzidas a condicionais de interface e mantém a decisão de acesso centralizada na camada de negócio.

O módulo de Market Scans materializa essa arquitetura como o primeiro serviço pago do produto. Ele permite solicitar análises, acompanhar execuções, revisar resultados em formatos de tabela ou mapa, abrir detalhes de prospects, registrar qualificação e solicitar enriquecimento. A execução assíncrona e o ciclo de vida dos resultados são tratados como estados explícitos, incluindo disponibilidade, expiração e retenção auditável.

## Minha atuação

![Tela de membros e permissões do workspace.](INSERIR-IMAGEM-MEMBROS-E-PERMISSOES-AQUI)

*A gestão de membros traduz papéis de negócio em acesso controlado às superfícies da plataforma.*

Atuei na concepção e na implementação da arquitetura do produto, conectando experiência de uso, contratos de domínio e regras de backend. Estruturei os fluxos de workspace, onboarding, gestão de membros, permissões, planos, consumo e billing, além das áreas administrativas utilizadas pela operação da plataforma.

Também desenvolvi a integração entre as camadas web e API por meio de contratos compartilhados e rotas BFF. No frontend, as ações sensíveis passam por rotas server-side que fazem a mediação com a API; no backend, operações mutáveis são submetidas a validações de origem, autenticação, capacidade, escopo de tenant e invariantes de domínio antes de persistir alterações.

Nas superfícies de administração, modelei a separação entre operações globais de plataforma e operações pertencentes a cada tenant. Isso inclui catálogos de capabilities, entitlements, planos, medidores de uso, provedores de pagamento e auditoria, sem misturar esses recursos com a experiência diária de uma empresa usuária.

## Tecnologias utilizadas

![Visão de configurações de plano, limites ou consumo do workspace.](INSERIR-IMAGEM-USO-PLANOS-OU-BILLING-AQUI)

*A camada comercial torna visíveis os limites e as regras que governam o uso do produto.*

- **Next.js e React:** aplicação web com rotas protegidas, renderização server-side quando apropriado, componentes de workspace e rotas BFF para mediação entre navegador e API.
- **TypeScript:** tipagem da camada web e contratos compartilhados para reduzir divergências entre payloads, estados e expectativas de integração.
- **Go:** API responsável por autenticação de requisições, autorização, regras de tenancy, operações de billing, metering, provisionamento e serviços pagos.
- **PostgreSQL:** persistência de dados de tenant, memberships, planos, uso, billing, auditoria, prospects e execuções de serviço.
- **ZITADEL:** provedor de identidade com fluxo Authorization Code + PKCE, validação de tokens e sessão web armazenada em cookie HTTP-only criptografado.
- **GitHub e Vercel:** integração utilizada no provisionamento de sites gerenciados por tenant.
- **Cloud Tasks / execução assíncrona:** suporte a tarefas de longa duração, como Market Scans, enriquecimento, outreach e provisionamento de sites, com modos locais e produção.

## Principais funcionalidades

![Tela de gestão de sites ou visão de provisionamento de recursos por tenant.](INSERIR-IMAGEM-SITES-OU-PROVISIONAMENTO-AQUI)

*O catálogo de sites conecta a gestão do workspace ao provisionamento de recursos externos por empresa.*

- **Arquitetura multi-tenant:** dados e operações são vinculados ao workspace ativo, com escopo aplicado nas rotas e serviços de backend.
- **Autorização por capabilities:** o acesso não depende apenas do papel exibido na interface; cada ação é verificada conforme capacidades como gestão de membros, billing, execução de scans e leitura de resultados.
- **Gestão de membros:** criação e convite de usuários, atualização de papéis, revogação de acessos e navegação ajustada às permissões efetivas.
- **Market Scans:** solicitação de análises de mercado, persistência de execuções, revisão de prospects, filtros, qualificação, enriquecimento e acompanhamento de estados operacionais.
- **Gestão comercial:** catálogo de planos e entitlements, comparação de planos, alteração de plano, métodos de pagamento, histórico de cobrança e políticas de downgrade.
- **Medição de uso:** contadores, resumos e séries temporais que tornam o consumo visível e permitem aplicar limites por produto ou serviço.
- **Provisionamento de sites:** catálogo de sites por tenant, fluxo de criação e acompanhamento de provisionamento com GitHub e Vercel.
- **Auditoria:** registro de eventos de negócio relevantes, especialmente em mudanças de tenant, membership, plano, entitlement e billing.
- **Localização:** suporte de interface em português do Brasil, inglês e espanhol, preservando contratos de domínio independentes da camada de apresentação.

## Resultado

![Tela administrativa ou de auditoria da plataforma.](INSERIR-IMAGEM-ADMINISTRACAO-OU-AUDITORIA-AQUI)

*As superfícies administrativas oferecem visibilidade sobre regras globais, tenants e eventos relevantes da operação.*

O Spotren cria uma base técnica para substituir uma operação comercial baseada em pesquisa manual e arquivos desconectados por um fluxo rastreável dentro de um único produto. A centralização de descoberta, qualificação e preparação de oportunidades reduz retrabalho e oferece mais contexto antes que uma equipe invista tempo em uma abordagem comercial.

Na perspectiva de arquitetura, o projeto estabelece uma fundação reutilizável para novos serviços pagos: identidade externa combinada com autorização de produto própria, isolamento por tenant, contratos compartilhados, regras comerciais centralizadas, medição de uso e execução assíncrona. Com isso, a plataforma pode evoluir seus módulos sem diluir os limites de segurança e consistência que sustentam uma aplicação B2B multi-tenant.