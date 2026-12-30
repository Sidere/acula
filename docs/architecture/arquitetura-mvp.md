# Arquitetura do MVP — Aculá

> Consolidação das **40 decisões técnicas aprovadas**, mantendo cada decisão numerada para rastreabilidade. Este documento é a referência arquitetural inicial; detalhes de schema, endpoints e contratos serão definidos durante a implementação.

**Status:** levantamento concluído e decisões aprovadas  
**MVP inicial:** monitorar iPhone 17e 256 GB preto  
**Visão:** plataforma reutilizável para múltiplos produtos e objetivos de compra  
**Princípio:** MVP confiável, simples e evolutivo, sem complexidade prematura.

## Registro das 40 decisões aprovadas

### Decisão 1 — Stack e arquitetura geral

Next.js na Vercel; NestJS API e worker no Render; PostgreSQL, Supabase Auth e serviços gerenciados no Supabase; Prisma; TypeScript. API e worker separados logicamente e implantáveis separadamente, sem microserviços no MVP.

### Decisão 2 — Comunicação da API

REST + JSON, prefixo /api/v1 e documentação Swagger/OpenAPI.

### Decisão 3 — Autenticação

Supabase Auth gerencia login e sessão; NestJS valida JWT e autoriza acesso aos recursos. Autenticação não implica autorização automática aos dados.

### Decisão 4 — Worker e agendamento

Worker NestJS separado, com scheduler e coleta padrão a cada 6 horas; frequência intensiva opcional a cada 3 horas.

### Decisão 5 — Estrutura do repositório

Monorepo pnpm Workspaces com apps/web, apps/api, apps/worker, packages/shared e docs. Shared contém somente contratos e tipos reutilizáveis de verdade.

### Decisão 6 — Acesso ao banco

Prisma é a camada oficial de acesso ao PostgreSQL para API e worker; sem Supabase client para consultas de negócio. Considerar pooling de conexões.

### Decisão 7 — Migrações

Prisma Migrate, migrações versionadas no Git, banco dev/prod separado, sem mudanças manuais de schema em produção, sem editar migrações já aplicadas; alterações destrutivas com cautela e backup.

### Decisão 8 — Ambientes

Local com Docker, preview/homologação com serviços e dados de teste separados e produção. Credenciais e dados isolados; nunca executar teste destrutivo em produção.

### Decisão 9 — Hospedagem do worker

Render Continuous Worker com NestJS Scheduler, em vez de Render Cron Job, para controlar ciclo padrão, intensivo e retries. Serviço sempre ativo pode ter custo.

### Decisão 10 — Recuperação de coletas

Controle de execução persistido no PostgreSQL via Prisma, locks, retries e recuperação após reinício; sem Redis/BullMQ inicialmente.

### Decisão 11 — Integração com fontes

Padrão de adaptadores/contratos. SearchApi.io é a fonte inicial; normalização interna permite adicionar provedores sem reescrever regras.

### Decisão 12 — Pipeline de normalização e validação

Preservar resultado bruto; normalizar, validar compatibilidade e oferta; classificar como aceita, revisão manual ou rejeitada. Validar dados externos em runtime.

### Decisão 13 — Resiliência das integrações

Cliente HTTP central com timeout, retries limitados, exponential backoff e jitter. Retry só em erros transitórios como 429/5xx; limites por execução, logs de quota e sem loops infinitos.

### Decisão 14 — Arquitetura de código

Arquitetura modular pragmática inspirada em Clean Architecture; responsabilidades claras, regras de negócio independentes de SearchApi/Render, Prisma na infraestrutura e serviços testáveis, sem abstrações excessivas.

### Decisão 15 — Testes

Jest unitário e integração com PostgreSQL de teste; Playwright E2E para fluxos críticos; mocks de fonte externa para economizar quota; sem testes destrutivos em produção; CI em PR e foco em cobertura útil, não 100% artificial.

### Decisão 16 — CI/CD

GitHub Actions para lint, typecheck e testes; Vercel Preview por PR; merge na branch principal dispara deploys da Vercel/Render conforme configuração; migrações controladas e rollback possível.

### Decisão 17 — Logs e diagnóstico

Logs estruturados, NestJS Logger, Terminus health checks, logs/metrics nativos Vercel e Render, histórico de execução e erros no PostgreSQL e alertas técnicos simples; sem observabilidade avançada no MVP.

### Decisão 18 — Configuração e segredos

Variáveis de ambiente, .env ignorado, .env.example com placeholders fictícios, segredos em Vercel/Render, chaves privadas só no back-end, @nestjs/config com validação de schema, ambientes separados, sem logar tokens e com possibilidade de rotação.

### Decisão 19 — Documentação da API

Swagger/OpenAPI gerado por decorators e DTOs do NestJS, em /api/docs; API /api/v1; documentar requests, responses, erros e JWT; restringir/desativar docs públicas em produção conforme necessário; DTOs separados de Prisma models.

### Decisão 20 — Estado remoto e local no front-end

TanStack Query para API, cache, loading, erros e atualização; React state para interações locais; Supabase Auth para sessão; sem Redux/Zustand no MVP; Next App Router e Server Components quando adequados.

### Decisão 21 — UI e design

Tailwind CSS + shadcn/ui, identidade própria Aculá, componentes reutilizáveis, responsividade e acessibilidade; biblioteca de gráficos definida posteriormente; evitar UI library pesada.

### Decisão 22 — Validação de entradas e contratos

DTOs com class-validator/class-transformer e ValidationPipe global com whitelist e forbidNonWhitelisted; contratos tipados; validar fonte externa separadamente; DTOs não são modelos Prisma.

### Decisão 23 — Autorização dos dados

Recursos associados a userId; JWT identifica usuário; NestJS extrai identidade e nunca confia em userId enviado pelo cliente; verificar propriedade em leitura/escrita; worker opera sobre monitoramentos registrados. Preparar multiusuário sem permissões complexas.

### Decisão 24 — Persistência de oferta e histórico

Entidades relacionais Offer, PriceObservation, CollectionRun e RawSearchResult; observações imutáveis; somente ofertas validadas geram histórico; resultados brutos preservados; deduplicação por coleta; transações; histórico permanece quando oferta fica indisponível.

### Decisão 25 — Notificações push

FCM Web Push no MVP; front registra token associado ao usuário, NestJS envia e worker detecta oportunidade; registrar envios/sucesso/falha; tokens expiram ou são revogados; respeitar agrupamento, limite de 1–2 por dia e evitar repetição; canais futuros possíveis.

### Decisão 26 — Gráficos e visualização do histórico

Recharts no front-end para histórico e comparação de ofertas; filtros 7/28/90 dias e todo histórico, preços à vista e parcelados separados, indicadores de mínimo/média/oportunidade; cálculos e regras no back-end.

### Decisão 27 — Fila e processamento assíncrono

Tarefas persistidas no PostgreSQL e worker dedicado; API registra tarefas e status, worker processa; locks, idempotência e recuperação evitam duplicação e perda; sem Redis/BullMQ no MVP.

### Decisão 28 — Estratégia de cache

TanStack Query no front-end e cache HTTP pontual na API, sem Redis. Invalidar/atualizar após alterações; não permitir cache persistente que esconda preço ou oportunidade recente; PostgreSQL é fonte oficial.

### Decisão 29 — Atualização do dashboard

Polling automático a cada 60 segundos enquanto aberto; atualizar imediatamente após ações manuais e ao voltar para a aba se os dados estiverem desatualizados; TanStack Query controla polling e invalidação; sem WebSockets no MVP.

### Decisão 30 — Paginação e listagens

Paginação no back-end com page/limit, máximo de itens, filtros e ordenação seguros aplicados no banco; metadados padronizados; evitar carregar grandes volumes no front-end.

### Decisão 31 — Erros e respostas da API

Padrão global de respostas e tratamento centralizado no NestJS com Exception Filters; códigos e mensagens consistentes, contexto seguro, separação de erros esperados e inesperados; front mostra mensagens amigáveis e back registra detalhes técnicos sem segredos.

### Decisão 32 — Compatibilidade de schema e versões

Migrações graduais e compatíveis via Prisma Migrate; mudanças aditivas primeiro; API e worker devem tolerar transições quando possível; remoções/renomeações em etapas; backup e plano para mudanças destrutivas; evitar compatibilidade excessiva além do necessário.

### Decisão 33 — Segurança em camadas

JWT e autorização por proprietário; rate limiting, CORS restrito, validação de entrada, Prisma/queries parametrizadas, HTTPS, segredos em env seguro, verificação automatizada de dependências, logs sem dados sensíveis e coleta mínima de dados.

### Decisão 34 — Sessões e controle de acesso

Supabase Auth gerencia login, logout, sessão e refresh; SDK oficial no front; NestJS valida JWT/expiração em requisições protegidas; 401 para token inválido; front renova quando possível e redireciona para login; worker não depende de sessão de usuário.

### Decisão 35 — Controle de abuso e quota SearchApi

Serviço central controla consultas por execução/dia/mês, registra consumo, alerta em 70/85/100%, pausa coletas no limite crítico, evita repetição e retries ilimitados e prioriza monitoramentos ativos.

### Decisão 36 — Prioridade das coletas

Fila prioriza intensivo ativo, ciclo padrão, coleta manual, revisão pendente e manutenção/recuperação; sem monopolização por produto; respeita quota; coletas pausadas ou objetivos concluídos não rodam; atraso reprogramado sem duplicidade.

### Decisão 37 — Escalabilidade do worker

Começar com uma instância; locks PostgreSQL, tarefas idempotentes e limites configuráveis de concorrência; processamento separado por produto/run; preparado para aumentar instâncias no Render; sem Kubernetes ou infra complexa no MVP.

### Decisão 38 — Performance do banco

Índices PostgreSQL nas consultas frequentes, Prisma, paginação, histórico carregado sob demanda e monitoramento de consultas lentas; otimizar conforme métricas reais; sem particionamento ou tuning avançado prematuro.

### Decisão 39 — Manutenção e qualidade do código

ESLint + Prettier no monorepo, TypeScript strict, convenções documentadas, PRs pequenos e revisáveis, CI bloqueando lint/type/test críticos e atualizações controladas de dependências.

### Decisão 40 — Entrega incremental do MVP

Entregar por etapas verticais completas e testáveis: fundação; gestão de objetivos/produtos; monitoramento e validação; histórico e oportunidades; dashboard/revisão; notificações; produção com testes, backup, logs, deploy e validação automática.

## Visão consolidada da arquitetura

```text
Pessoa usuária
    |
    v
Next.js / React / TypeScript (Vercel)
    |  Supabase Auth SDK + TanStack Query
    v
NestJS REST API (Render) ---- Swagger /api/docs
    | Prisma
    v
PostgreSQL (Supabase) <----> NestJS Worker (Render)
    |                          | Scheduler / tarefas / locks
    |                          v
    |                      SearchApi.io / Google Shopping
    |                          |
    |                      Normalização e validação
    |                          |
    |<---- ofertas, histórico, runs, revisão, oportunidades
                               |
                               v
                         FCM Web Push
```

## Estrutura proposta do monorepo

```text
acula/
├── apps/
│   ├── web/                 # Next.js
│   ├── api/                 # NestJS REST API
│   └── worker/              # NestJS scheduler e processamento
├── packages/
│   └── shared/              # Contratos/tipos compartilhados
├── docs/
│   ├── product/
│   └── architecture/
│       └── arquitetura-mvp.md
├── .env.example
├── .gitignore
├── package.json
└── pnpm-workspace.yaml
```

## Fluxo de monitoramento

1. Worker seleciona tarefa pendente conforme prioridade e limites de quota.
2. Cria/atualiza o registro de execução e aplica lock.
3. Consulta SearchApi através do adaptador.
4. Persiste resultados brutos para auditoria.
5. Normaliza e valida compatibilidade, vendedor, preço, pagamento e frete.
6. Classifica resultado como aceito, revisão manual ou rejeitado.
7. Ofertas válidas geram observações imutáveis de preço.
8. Back-end calcula histórico, comparação e oportunidades.
9. Oportunidades elegíveis são agrupadas e enviadas via FCM conforme limites.
10. Execução registra status, consumo, erros e tentativas; falhas transitórias recebem retry controlado.

## Regras essenciais de negócio já estabelecidas

- Produto novo; marca/modelo/especificações/cor precisam corresponder ao alvo.
- Marketplace de terceiro exige reputação forte e verificável; ambiguidade vai para revisão manual.
- Preço à vista e parcelado são tratados separadamente; total parcelado, quantidade de parcelas e juros registrados quando disponíveis.
- Frete é separado e incluído no total quando conhecido; não inferir dados ausentes.
- Uma falha ou ausência isolada não torna oferta indisponível nem vira oportunidade.
- Análise usa janela móvel de 28 dias; critérios de oportunidade incluem preço no alvo, mínimo da janela ou queda de pelo menos 10% versus média.
- Média/mínimo exigem ao menos 7 dias e 5 observações válidas; caso contrário, histórico em formação.
- Alertas limitados a 1–2 por dia, agrupados e sem repetição desnecessária.
- Objetivo concluído interrompe monitoramento e preserva histórico; exclusão permanente exige confirmação.

## Plano de entrega

1. Fundação: monorepo, configuração, ambientes, banco, autenticação e CI.
2. Gestão: objetivos de compra, produtos e candidatos.
3. Monitoramento: fonte, worker, validação e persistência.
4. Inteligência: histórico, comparação e oportunidades.
5. Interface: dashboard, gráficos e revisão manual.
6. Alertas: FCM Web Push e preferências.
7. Produção: testes, backup, logs, deploy e verificação de funcionamento contínuo.

## Fora do escopo inicial

Microserviços, Redis/BullMQ, Kubernetes, WebSockets, app nativo, cadastro público, planos comerciais, IA para cadastro automático, previsão de preços, canais extras de notificação e observabilidade avançada ficam para evolução futura, se houver necessidade real.

## Observação operacional

Planos gratuitos e limites de Vercel, Render, Supabase, SearchApi e FCM precisam ser confirmados antes de produção. Monitoramento contínuo e serviços sempre ativos podem exigir custos. A arquitetura não presume que quotas gratuitas sejam renovadas mensalmente.
