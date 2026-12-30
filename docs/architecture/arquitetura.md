# Arquitetura do MVP — Aculá

> Documento consolidado das decisões técnicas aprovadas durante o levantamento do MVP.
>
> **Status:** arquitetura inicial aprovada  
> **Escopo inicial:** monitoramento do iPhone 17e 256 GB preto, com estrutura preparada para múltiplos produtos e objetivos de compra.  
> **Princípio:** implementar o necessário para um MVP confiável, evitando complexidade prematura.

## 1. Visão geral

O Aculá é uma plataforma de monitoramento de preços que permite organizar objetivos de compra, cadastrar produtos candidatos, acompanhar ofertas de lojas, preservar histórico de preços, identificar oportunidades e enviar alertas.

O MVP será privado e inicialmente utilizado por uma única pessoa, mas os dados e a autorização serão estruturados por usuário para permitir expansão futura.

### Objetivos do MVP

- Monitorar automaticamente pelo menos três lojas/fontes de oferta.
- Persistir histórico real de preços.
- Comparar ofertas válidas e identificar oportunidades.
- Enviar notificações automáticas.
- Operar continuamente, sem depender do computador da pessoa usuária.
- Permitir revisão manual de ofertas ambíguas.
- Manter controle de consumo da fonte de pesquisa e recuperação de coletas.

## 2. Stack tecnológica

| Camada                   | Tecnologia                            | Responsabilidade                              |
| ------------------------ | ------------------------------------- | --------------------------------------------- |
| Front-end                | Next.js, React, TypeScript            | Interface web e experiência de uso            |
| Hospedagem front-end     | Vercel                                | Aplicação web e previews                      |
| API                      | NestJS, TypeScript                    | Regras de negócio e endpoints REST            |
| Worker                   | NestJS, TypeScript                    | Coletas, tarefas assíncronas e processamento  |
| Hospedagem API/worker    | Render                                | Serviços de back-end                          |
| Banco de dados           | PostgreSQL via Supabase               | Persistência principal                        |
| Autenticação             | Supabase Auth                         | Login, sessão e tokens                        |
| ORM                      | Prisma                                | Acesso ao banco e migrações                   |
| Contratos compartilhados | pnpm Workspaces + TypeScript          | Tipos e contratos realmente reutilizáveis     |
| Cache no front-end       | TanStack Query                        | Cache, atualização e invalidação de consultas |
| UI                       | Tailwind CSS + shadcn/ui              | Componentes e identidade visual               |
| Gráficos                 | Recharts                              | Histórico e comparação de preços              |
| Push web                 | Firebase Cloud Messaging (FCM)        | Notificações do navegador                     |
| Fonte inicial de ofertas | SearchApi.io, Google Shopping         | Descoberta de produtos e ofertas              |
| Testes                   | Jest, PostgreSQL de teste, Playwright | Unitários, integração e E2E                   |
| CI/CD                    | GitHub Actions                        | Lint, tipos e testes em PRs                   |

A disponibilidade, os limites e os custos dos planos gratuitos/comerciais de cada serviço devem ser confirmados antes do lançamento. O monitoramento contínuo em produção pode exigir serviços pagos.

## 3. Estrutura do repositório

O projeto será um monorepo com pnpm Workspaces:

```text
acula/
├── apps/
│   ├── web/                 # Next.js
│   ├── api/                 # NestJS REST API
│   └── worker/              # NestJS worker e scheduler
├── packages/
│   └── shared/              # Contratos e tipos compartilhados
├── docs/
│   ├── product/
│   └── architecture/
├── .env.example
├── .gitignore
├── package.json
├── pnpm-workspace.yaml
└── README.md
```

O pacote `shared` deve conter apenas contratos e tipos que sejam realmente reutilizados entre aplicações. Não será um depósito genérico de código.

## 4. Ambientes e deploy

Serão considerados três ambientes:

1. **Local:** desenvolvimento com Docker e banco local/teste.
2. **Preview/homologação:** Vercel Preview e serviços/dados de teste separados.
3. **Produção:** front-end na Vercel, API e worker no Render, PostgreSQL e Auth no Supabase.

Credenciais e dados devem ser separados por ambiente. Testes destrutivos nunca devem ser executados em produção.

Deploys da API e do worker podem ocorrer separadamente. Migrações de banco devem ser planejadas para manter compatibilidade durante a transição entre versões.

## 5. API e contratos

- API REST com JSON.
- Prefixo de versão: `/api/v1`.
- Documentação OpenAPI/Swagger gerada pelo NestJS.
- DTOs separados dos modelos Prisma.
- DTOs com `class-validator` e `class-transformer`.
- `ValidationPipe` global com whitelist e rejeição de propriedades não permitidas.
- Respostas e erros padronizados.
- Exception Filters globais para centralizar tratamento de erros.
- Erros esperados devem ser distintos de falhas inesperadas.
- A API não deve expor stack traces, segredos ou detalhes internos ao cliente.
- Documentação em `/api/docs`, com acesso restringido ou desativado publicamente em produção quando apropriado.

### Paginação e listagens

A paginação será processada no back-end:

- Parâmetros de página e limite, como `page` e `limit`.
- Limite máximo de itens por requisição.
- Filtros e ordenação aplicados no banco.
- Ordenação permitida por campos explicitamente autorizados.
- Metadados de paginação incluídos nas respostas.
- Histórico consultado por período, produto, loja e oferta.

## 6. Autenticação, sessões e autorização

- Supabase Auth será responsável por login, logout, sessão e renovação de tokens.
- Front-end usará o SDK oficial do Supabase.
- NestJS validará JWT e expiração em cada requisição protegida.
- Token inválido ou expirado resultará em `401 Unauthorized`.
- Front-end tentará renovar a sessão e direcionará para login quando necessário.
- Não será implementado sistema próprio de senha ou sessão.
- Recursos pertencem a um `userId`.
- O back-end extrai a identidade do JWT e nunca confia em `userId` fornecido pelo cliente.
- Leituras e alterações verificam a propriedade do recurso.
- O worker opera com permissões internas e tarefas registradas, sem sessão de usuário.

## 7. Segurança

Segurança será aplicada em camadas desde o MVP:

- JWT validado no back-end.
- Autorização por proprietário dos recursos.
- Rate limiting na API.
- CORS restrito aos domínios autorizados.
- Validação de entradas.
- Prisma e consultas parametrizadas para reduzir risco de SQL injection.
- HTTPS em produção.
- Segredos armazenados em variáveis de ambiente seguras.
- Dependências verificadas por ferramentas automatizadas no CI.
- Logs sem tokens, senhas ou dados sensíveis desnecessários.
- Coleta mínima de dados pessoais.

Configuração será centralizada com `@nestjs/config` e validação de schema (Zod ou Joi). O `.env` ficará fora do Git; `.env.example` conterá somente valores fictícios e nomes de variáveis.

## 8. Banco de dados e persistência

PostgreSQL será a fonte oficial dos dados. API e worker acessarão o banco por Prisma, sem utilizar o cliente Supabase para consultas de negócio.

### Entidades centrais previstas

- **User:** pessoa usuária autenticada.
- **PurchaseGoal:** objetivo de compra.
- **ProductCandidate:** produto candidato associado a um objetivo.
- **Product:** especificação normalizada do produto.
- **Store/Seller:** loja ou vendedor.
- **Offer:** oferta encontrada e validada.
- **PriceObservation:** observação imutável de preço em uma coleta.
- **CollectionRun:** execução de monitoramento.
- **RawSearchResult:** resultado bruto da fonte, preservado para auditoria e reprocessamento.
- **ReviewItem:** oferta que aguarda revisão manual.
- **Notification:** registro de notificações e resultado do envio.
- **PushSubscription/DeviceToken:** token de notificação associado à conta.

Os nomes e relacionamentos definitivos serão confirmados durante a modelagem do banco.

### Histórico

- Observações de preço são imutáveis.
- Somente ofertas validadas alimentam histórico e análise de oportunidade.
- Resultado bruto é preservado para auditoria.
- Deduplicação considera produto, loja/vendedor, pistas da URL e contexto da coleta.
- Não criar observações duplicadas para a mesma oferta dentro da mesma execução.
- Ofertas indisponíveis deixam de ser monitoradas conforme regras, mas seu histórico é preservado.
- Não interpolar valores ausentes no gráfico.

### Migrações

- Prisma Migrate com arquivos versionados no Git.
- Banco de desenvolvimento/teste separado do banco de produção.
- Migrações aplicadas não devem ser editadas.
- Evitar alterações manuais de schema em produção.
- Preferir mudanças aditivas e compatíveis.
- Renomeações e remoções devem ocorrer em etapas quando necessário.
- Mudanças destrutivas exigem revisão e plano de recuperação.
- Backup antes de mudanças críticas.

## 9. Arquitetura da aplicação

Será adotada uma arquitetura modular pragmática, inspirada em Clean Architecture, sem excesso de camadas.

- Módulos organizados por responsabilidade de negócio.
- Regras de negócio independentes da SearchApi, Render ou UI.
- Integrações externas isoladas em adaptadores.
- Prisma fica na camada de infraestrutura/acesso a dados.
- Serviços e regras devem ser testáveis sem chamadas reais à fonte externa.
- Evitar abstrações que não tenham benefício concreto no MVP.

## 10. API, worker e tarefas assíncronas

API e worker serão aplicações separadas no monorepo e poderão ser implantadas separadamente.

### API

- Recebe solicitações do front-end.
- Valida autenticação, autorização e dados.
- Registra comandos/tarefas e estados necessários.
- Retorna status e resultados disponíveis.
- Não mantém requisições HTTP abertas para operações longas.

### Worker

- Executa coletas programadas e tarefas assíncronas.
- Usa NestJS Scheduler.
- Monitoramento padrão a cada 6 horas.
- Frequência intensiva opcional a cada 3 horas.
- Controla concorrência e limites de consumo.
- Atualiza estados persistidos e registra resultados.
- Recupera tarefas interrompidas quando possível.

### Fila e recuperação

No MVP, tarefas e estados serão persistidos no PostgreSQL. Não será introduzido Redis ou BullMQ inicialmente.

- Locks evitam execução simultânea duplicada.
- Idempotência reduz efeitos duplicados em retries.
- Estados da execução permitem recuperação após reinício.
- Retries são limitados e controlados.
- Tarefas atrasadas são reprogramadas sem duplicidade.
- Uma única instância do worker será usada inicialmente.
- A arquitetura ficará preparada para múltiplas instâncias com locks e limites de concorrência.

## 11. Priorização das coletas

Ordem inicial de prioridade:

1. Produtos ativos em monitoramento intensivo.
2. Produtos ativos no ciclo padrão.
3. Coletas manuais solicitadas pela pessoa usuária.
4. Reprocessamento de ofertas pendentes de revisão.
5. Manutenção e recuperação de tarefas.

A prioridade não poderá ignorar limites de consumo, segurança ou concorrência. Um produto não deve monopolizar o worker. Objetivos concluídos ou monitoramentos pausados não geram novas coletas.

## 12. Integração com fontes de ofertas

SearchApi.io, utilizando inicialmente o mecanismo Google Shopping, será a primeira fonte.

Será utilizado um padrão de adaptadores:

- Cada fonte implementa um contrato interno.
- Respostas externas são convertidas para um formato normalizado.
- Regras de negócio não dependem do formato específico do provedor.
- Outras fontes poderão ser adicionadas futuramente sem reescrever o pipeline principal.

### Pipeline de processamento

```text
SearchApi
   ↓
Preservação do resultado bruto
   ↓
Normalização
   ↓
Compatibilidade com produto e critérios
   ↓
Validação de loja, vendedor, preço e pagamento
   ↓
 ┌───────────────┬───────────────────┬───────────────┐
 │ Oferta válida │ Revisão manual    │ Rejeitada     │
 └───────┬───────┴─────────┬─────────┴───────────────┘
         ↓                 ↓
 Histórico e análise   Fila de revisão
```

### Validação de ofertas

- Conferir marca, modelo, especificações, cor e condição do produto.
- Produto claramente incompatível é rejeitado.
- Compatibilidade ambígua ou dados insuficientes vão para revisão manual.
- Produto novo é requisito do MVP.
- Lojas oficiais e conhecidas podem ser aceitas.
- Vendedores terceiros de marketplace exigem reputação forte e verificável.
- Vendedor desconhecido ou suspeito fica em revisão; fraude é rejeitada.
- Avaliação do produto não será confundida com reputação do vendedor.
- Preços à vista e parcelados são tratados separadamente.
- Parcelamento registra valor total, número de parcelas e juros quando disponíveis.
- Frete fica separado e entra no total quando conhecido.
- Preço ausente ou inconsistente não é inferido; oferta fica pendente.
- Resultado de erro da fonte nunca é tratado como oportunidade.
- Uma única ausência não marca oferta como indisponível.
- Ausências repetidas podem levar a mudança de status conforme regra definida.

## 13. Controle de consumo da SearchApi

Todas as consultas passarão por um serviço central no back-end.

- Limite por execução, dia e mês.
- Registro do consumo por coleta e produto.
- Alertas internos em 70%, 85% e 100% do orçamento configurado.
- Pausa segura das coletas ao atingir o limite crítico.
- Evitar consultas repetidas desnecessárias.
- Priorizar produtos ativos.
- Retries limitados para não consumir quota indefinidamente.
- Quotas e custos serão monitorados; plano gratuito não será tratado como quota mensal garantida.

## 14. Análise de preços e oportunidades

A análise será executada no back-end. O front-end recebe dados e indicadores prontos para apresentação.

### Janela e critérios

- Janela de análise: 28 dias móveis.
- Histórico completo será preservado.
- Oportunidade pode ser identificada quando:
  - preço está igual ou abaixo do alvo definido pela pessoa usuária;
  - preço atual é o menor valor observado em 28 dias;
  - preço atual apresenta queda de pelo menos 10% em relação à média de 28 dias.
- Apenas ofertas validadas participam da análise.
- Preços à vista e parcelados são analisados separadamente.
- Para média e mínimo, exigir pelo menos 7 dias e 5 observações válidas.
- Com histórico insuficiente, exibir preço e indicar que o histórico está em formação.
- Limiares poderão ser configuráveis futuramente.

## 15. Cache e atualização do dashboard

- TanStack Query gerencia cache, loading, erros e invalidação no front-end.
- Após alterações, consultas relacionadas serão invalidadas ou atualizadas.
- API poderá utilizar cache HTTP pontual para dados pouco mutáveis, quando fizer sentido.
- Não usar cache persistente que esconda atualizações recentes de preço ou oportunidade.
- PostgreSQL permanece como fonte oficial.
- Dashboard realiza polling a cada 60 segundos enquanto estiver aberto.
- Ações manuais atualizam os dados relacionados imediatamente.
- Ao retornar para a aba, dados desatualizados são atualizados.
- WebSockets não serão utilizados no MVP.

## 16. Interface e gráficos

- Next.js App Router.
- Tailwind CSS e shadcn/ui.
- Identidade visual própria do Aculá.
- Componentes reutilizáveis, acessibilidade e layout responsivo.
- Prioridade desktop, mantendo os fluxos principais utilizáveis em celular.
- TanStack Query para estado remoto; React state para interações locais.
- Sem Redux ou Zustand no MVP.
- Recharts para evolução de preços e comparação entre ofertas.
- Gráficos com filtros de 7, 28, 90 dias e todo o histórico.
- Comparação por loja/oferta.
- Valores à vista e parcelados separados.
- Indicadores de mínimo, média e oportunidade fornecidos pelo back-end.

## 17. Notificações

FCM Web Push será o canal primário do MVP.

- Front-end registra token de push.
- Token é associado à pessoa usuária no back-end.
- Worker identifica oportunidades e solicita envio.
- API/serviço de notificação envia por FCM.
- Registrar tentativa, sucesso e falha.
- Tokens expirados ou revogados são atualizados/removidos.
- Respeitar limite de 1 a 2 notificações por dia.
- Agrupar oportunidades relacionadas.
- Evitar alertas repetidos sem mudança significativa.
- Não enviar resumo diário de “nenhuma oportunidade”.
- Telegram e e-mail ficam para evolução futura.

## 18. Dashboard e funcionalidades

Dashboard inicial deve apresentar:

- Objetivos de compra ativos.
- Menor preço atual por produto candidato.
- Variação recente de preço.
- Oportunidades detectadas.
- Estado do monitoramento.
- Ofertas aguardando revisão manual.
- Estado técnico simplificado da coleta.

Funcionalidades previstas:

- Criar, editar, pausar, retomar e concluir objetivo de compra.
- Cadastrar produtos candidatos manualmente.
- Pesquisar produtos com apoio da SearchApi e selecionar candidatos.
- Acompanhar ofertas e histórico.
- Revisar ofertas ambíguas.
- Exportar dados em CSV.
- Concluir objetivo automaticamente interrompe monitoramento e preserva dados.
- Objetivo poderá ser reaberto se a compra não se concretizar.
- Exclusão permanente exige confirmação.
- Não haverá cadastro público no MVP.

## 19. Logs, saúde e observabilidade

- Logs estruturados nas aplicações.
- NestJS Logger.
- Health checks com Terminus.
- Logs nativos da Vercel e Render.
- PostgreSQL registra execuções, erros e retries.
- Monitorar falha do worker, scheduler e fonte externa.
- Alertas técnicos simples para falhas relevantes.
- Sem Grafana, Prometheus ou plataforma avançada de observabilidade no MVP.
- Nunca registrar credenciais, tokens ou segredos.

## 20. Performance

- Índices PostgreSQL para filtros, relacionamentos e ordenações frequentes.
- Consultas via Prisma.
- Paginação no back-end.
- Não carregar histórico completo sem necessidade.
- Monitorar consultas lentas e otimizar com base em dados reais.
- Sem particionamento ou tuning avançado antes de existir necessidade comprovada.

## 21. Testes e qualidade

- Jest para testes unitários e de integração.
- PostgreSQL de teste para integração real com banco.
- Playwright para fluxos E2E críticos.
- Mocks de fontes externas para evitar consumo de SearchApi.
- Não executar testes destrutivos em produção.
- Cobrir regras de validação, preço, deduplicação, oportunidades, autorização e recuperação.
- Não perseguir cobertura artificial de 100%.

### Qualidade automatizada

- ESLint e Prettier no monorepo.
- TypeScript com `strict: true`.
- Convenções de nomes e estrutura documentadas.
- PRs pequenos e revisáveis.
- CI bloqueia merge quando lint, checagem de tipos ou testes críticos falham.
- Atualização de dependências controlada.

## 22. CI/CD

- GitHub Actions executa lint, typecheck e testes em pull requests.
- Vercel cria Preview por PR.
- Merge na branch principal dispara deploy conforme configuração.
- API e worker no Render podem ser implantados separadamente.
- Migrações de banco são controladas e não devem ser executadas cegamente a cada deploy.
- Deve existir possibilidade de rollback da aplicação.
- Mudanças de schema seguem estratégia compatível e revisada.

## 23. Backup e recuperação

- Backup automático do banco.
- Proteção contra exclusão acidental.
- Procedimento de restauração documentado.
- Mudanças críticas devem considerar backup e recuperação.
- Testar restauração periodicamente antes de confiar nela como mecanismo de segurança.

## 24. Estratégia de entrega

Desenvolvimento incremental por etapas verticais, com funcionalidades completas e testáveis:

1. **Fundação:** monorepo, ambientes, banco, autenticação, configuração e CI.
2. **Gestão:** objetivos de compra, produtos e candidatos.
3. **Monitoramento:** SearchApi, worker, validação e persistência de ofertas.
4. **Inteligência:** histórico, comparação e oportunidades.
5. **Interface:** dashboard, gráficos e revisão manual.
6. **Alertas:** FCM Web Push e preferências.
7. **Produção:** testes finais, backup, logs, deploy e validação do monitoramento automático.

Cada etapa deverá ser validada antes de avançar. Prioridade é entregar um fluxo real de monitoramento confiável, não apenas uma interface com dados fictícios.

## 25. Fora do escopo inicial

- Microserviços.
- Redis/BullMQ.
- Kubernetes.
- WebSockets.
- Aplicativo nativo mobile.
- Cadastro público e planos comerciais.
- IA para cadastro automático de produtos.
- Previsão de preços.
- Múltiplos canais de notificação.
- Observabilidade avançada.
- Relatórios PDF e análises avançadas.

Esses itens poderão ser reconsiderados quando houver necessidade concreta.

## 26. Próxima etapa

Com o levantamento concluído, o próximo passo é revisar este documento, modelar o schema inicial e criar a estrutura do monorepo. A implementação deve seguir as etapas de entrega definidas acima.

---

**Nota:** este documento registra as decisões arquiteturais aprovadas no levantamento do MVP. Detalhes específicos de schema, contratos, endpoints e configuração serão definidos nos documentos técnicos e durante a implementação, sem contrariar os princípios aqui estabelecidos.
