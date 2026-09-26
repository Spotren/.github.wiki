# Spotren

> Uma plataforma para descoberta e qualificação de negócios locais

O Spotren é um SaaS desenvolvido para ajudar equipes comerciais a encontrar e organizar potenciais clientes em uma determinada região.

A ideia surgiu de um problema bastante concreto: encontrar empresas locais para prospectar pode envolver muita pesquisa manual, informações espalhadas em diferentes fontes e dificuldade para definir por onde começar.

O Spotren transforma esse processo em um fluxo estruturado. O usuário informa uma região e o tipo de negócio que procura, executa um scan e recebe uma lista de prospects com informações que ajudam na análise e priorização.

Mais do que uma ferramenta de busca, o projeto foi pensado como uma plataforma completa de prospecção, com qualificação de prospects, listas persistentes, acompanhamento, colaboração entre usuários, controle de consumo e diferentes planos de utilização.

## O desafio

A prospecção de negócios locais possui uma característica diferente de uma operação comercial tradicional.

Quando o objetivo é encontrar empresas de uma determinada região, o vendedor precisa primeiro descobrir quais negócios existem, coletar informações sobre eles, analisar quais possuem potencial e então organizar os contatos para iniciar o trabalho comercial.

Esse processo pode facilmente envolver planilhas, pesquisas manuais e informações provenientes de diferentes fontes.

O desafio do Spotren foi transformar essa etapa de pesquisa em um processo mais organizado: **encontrar os negócios, reunir informações relevantes, facilitar sua qualificação e manter esse trabalho organizado ao longo do tempo.**

## A solução

O Spotren permite que o usuário informe uma região e uma categoria de negócio para realizar um scan.

A plataforma coleta e organiza informações dos negócios encontrados, como categoria, endereço, telefone, site, avaliação e volume de avaliações.

Os resultados podem então ser analisados e organizados dentro da própria plataforma.

Cada prospect pode ser qualificado, incluído em listas de acompanhamento e revisitado posteriormente. Dessa forma, o trabalho realizado durante uma sessão não se perde quando o usuário encerra a aplicação.

A plataforma também foi projetada desde o início como um sistema **multi-tenant**. Cada empresa possui seu próprio workspace, usuários, papéis, permissões, limites de utilização e informações de cobrança.

Além da área utilizada pelos clientes, existe um **backoffice operacional** separado, responsável pela administração de planos, permissões, consumo e auditoria.

## Minha atuação

O Spotren foi um projeto que desenvolvi **sozinho, de ponta a ponta**.

Minha participação envolveu desde a definição da arquitetura e do modelo de domínio até o desenvolvimento da interface, backend, autenticação e infraestrutura.

Projetei a estrutura responsável por representar tenants, usuários, papéis, permissões e limites de consumo, pensando desde o início na necessidade de suportar diferentes clientes dentro da mesma aplicação.

No backend, desenvolvi o servidor em Go e implementei a comunicação com PostgreSQL, autenticação, autorização e processamento das operações do sistema.

No frontend, desenvolvi a aplicação em Next.js, React e TypeScript, incluindo as diferentes interfaces necessárias para operação do produto.

Também desenvolvi uma aplicação de login separada e integrada ao ZITADEL, incluindo autenticação em dois fatores.

Entre as partes mais sensíveis do projeto estão a **autorização por tenant**, o controle de utilização com reserva e liberação de cotas e os fluxos relacionados à cobrança, incluindo assinatura, upgrade, downgrade e cancelamento.

Também fui responsável pela infraestrutura no Google Cloud, incluindo a configuração do ambiente de execução, serviços auxiliares e uma infraestrutura dedicada para identidade.

Além do desenvolvimento, mantive a documentação técnica, os procedimentos de operação e os runbooks de release como parte do próprio projeto.

## Tecnologias

O Spotren utiliza uma arquitetura composta por diferentes aplicações e serviços, com cada tecnologia escolhida para atender uma necessidade específica do produto.

### Backend

O núcleo da aplicação é desenvolvido em **Go**.

Optei por não utilizar um framework HTTP, montando as rotas diretamente sobre a biblioteca padrão da linguagem. Essa escolha oferece maior controle sobre o comportamento dos endpoints e reduz a quantidade de abstrações entre a aplicação e o servidor.

Para persistência, utilizei **PostgreSQL** através do driver **pgx**, sem ORM. As consultas SQL são escritas manualmente e o schema e as migrations são versionados junto ao código.

### Frontend

A interface é desenvolvida com **Next.js, React e TypeScript**.

O Next.js também funciona como uma camada intermediária entre o navegador e o backend em Go, concentrando responsabilidades relacionadas a sessão, cookies e repasse de tokens.

A interface utiliza **Tailwind CSS** e **Radix UI**, sobre os quais desenvolvi um conjunto próprio de componentes e padrões visuais.

Para funcionalidades específicas, utilizei bibliotecas como:

* **TanStack Table** para tabelas;
* **Mapbox GL / react-map-gl** para mapas;
* **Recharts** para gráficos;
* **TipTap** para edição de conteúdo;
* **CodeMirror** para edição de JSON.

### Identidade e autenticação

A autenticação utiliza **ZITADEL**, integrado através de **gRPC e Protocol Buffers**.

O login funciona como uma aplicação independente em Next.js e React, permitindo manter a autenticação separada do restante do produto.

Também implementei autenticação em dois fatores utilizando **TOTP**.

### Processamento e armazenamento

Para tarefas executadas fora do ciclo de uma requisição HTTP, utilizo **Google Cloud Tasks**.

Os assets e imagens utilizados pelo produto são armazenados no **Google Cloud Storage**.

### Infraestrutura

O ambiente local utiliza **Docker Compose**.

Em produção, a aplicação roda no **Google Cloud Run**, com **Cloud SQL**, **Artifact Registry** e **Cloud Build**.

A infraestrutura também utiliza **Cloudflare** e **Nginx**, enquanto o sistema de identidade possui uma infraestrutura separada.

### Qualidade e observabilidade

No frontend, utilizo **Vitest** e **Testing Library**.

No backend, utilizo a ferramenta de testes nativa do Go.

O projeto também utiliza **ESLint**, **Prettier** e **OpenTelemetry**, permitindo combinar validação automatizada do código com observabilidade da aplicação em execução.

## Principais funcionalidades

### Descoberta de negócios

O usuário define uma região e uma categoria para encontrar negócios que correspondam aos critérios da pesquisa.

### Análise e priorização

Os prospects encontrados recebem informações e sinais que ajudam o usuário a analisar e definir quais contatos devem ser trabalhados primeiro.

### Qualificação

Os prospects podem ser organizados em diferentes etapas de um funil, mantendo o histórico e o contexto do trabalho dentro da plataforma.

### Shortlist e Watchlist

É possível salvar negócios para uma análise posterior ou acompanhar aqueles que o usuário deseja observar ao longo do tempo.

### Acompanhamento

Os negócios salvos podem ser revisitados posteriormente, permitindo que o usuário continue seu trabalho sem precisar repetir toda a pesquisa.

### Colaboração

Cada workspace pode possuir múltiplos usuários, com diferentes papéis e permissões.

### Planos e limites de utilização

O sistema possui controle de consumo baseado na utilização dos recursos, integrado aos diferentes planos da plataforma.

### Backoffice

Uma área administrativa independente permite gerenciar planos, permissões, utilização e auditoria.

## Resultado

O principal resultado do projeto foi transformar um processo que poderia depender de diversas pesquisas e controles externos em um fluxo centralizado dentro de uma única aplicação.

O usuário pode descobrir negócios, analisar seus dados, selecionar prospects, qualificá-los e continuar esse trabalho posteriormente sem perder o contexto.

Do ponto de vista de engenharia, o projeto também resultou na construção de uma base completa para um SaaS multi-tenant, incluindo identidade, autorização, controle de utilização, cobrança, observabilidade e infraestrutura.

Uma das características que considero mais interessantes no Spotren é justamente essa combinação: **não foi apenas o desenvolvimento de uma interface ou de uma API, mas a construção de um produto completo, desde o domínio e experiência do usuário até a infraestrutura necessária para colocá-lo em operação.**

## Galeria e demonstração

As imagens desta seção mostram as principais etapas da utilização do Spotren:

**Scan**
Tela onde o usuário define a região e o tipo de negócio que deseja pesquisar.

**Resultados**
Visualização dos negócios encontrados, com seus principais dados e indicadores.

**Mapa**
Representação geográfica dos resultados encontrados.

**Detalhes do prospect**
Visualização das informações e sinais disponíveis para cada negócio.

**Funil de qualificação**
Organização dos prospects conforme o estágio do processo comercial.

**Watchlist**
Acompanhamento dos negócios salvos para análise posterior.

**Gestão da equipe**
Administração de usuários, papéis e permissões dentro do workspace.

**Planos e utilização**
Visualização dos limites e consumo da conta.

**Backoffice**
Área administrativa utilizada para operação e gerenciamento da plataforma.

## Tecnologias em destaque

**Backend:** Go · PostgreSQL · pgx · gRPC · Protocol Buffers

**Frontend:** Next.js · React · TypeScript · Tailwind CSS

**Componentes e interface:** Radix UI · TanStack Table · Mapbox GL · Recharts · TipTap · CodeMirror

**Identidade:** ZITADEL · TOTP · next-intl

**Cloud:** Google Cloud Run · Cloud SQL · Cloud Storage · Cloud Tasks · Cloud Build · Artifact Registry

**Infraestrutura:** Docker · Cloudflare · Nginx

**Qualidade:** Vitest · Testing Library · ESLint · Prettier · OpenTelemetry
