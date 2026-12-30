# Aculá

**Aculá** é uma plataforma de monitoramento de preços que ajuda a acompanhar produtos, comparar ofertas válidas, identificar oportunidades de compra e receber alertas quando os preços mudam.

O projeto está em desenvolvimento. O MVP começa monitorando o **iPhone 17 256 GB, preto**, mas a plataforma será estruturada para acompanhar diferentes produtos e objetivos de compra.

## Objetivo do MVP

Até 31 de janeiro de 2027, entregar uma aplicação online capaz de:

- Cadastrar objetivos de compra e produtos candidatos.
- Monitorar preços automaticamente em pelo menos três fontes/lojas.
- Validar compatibilidade do produto, condições da oferta e confiabilidade do vendedor.
- Persistir histórico real de preços.
- Comparar ofertas à vista e parceladas sem confundir seus valores.
- Identificar oportunidades com base no histórico e nas metas definidas.
- Enviar alertas automáticos.
- Operar online sem depender do computador local.
- Permitir revisão manual de ofertas ambíguas.

## Stack tecnológica

| Área                      | Tecnologia                          |
| ------------------------- | ----------------------------------- |
| Frontend                  | Next.js, React, TypeScript          |
| API                       | NestJS, TypeScript, REST            |
| Worker                    | NestJS, TypeScript                  |
| Banco de dados            | PostgreSQL gerenciado pelo Supabase |
| Autenticação              | Supabase Auth                       |
| ORM e migrations          | Prisma                              |
| Gerenciamento do monorepo | pnpm                                |
| UI e estilos              | Tailwind CSS, shadcn/ui             |
| Estado/cache de API       | TanStack Query                      |
| Gráficos                  | Recharts                            |
| Push notifications        | Firebase Cloud Messaging (FCM)      |
| Testes                    | Jest, Playwright                    |
| CI/CD                     | GitHub Actions, Vercel e Render     |
| Ambiente local            | Docker                              |

## Arquitetura

O projeto utiliza um monorepo com aplicações separadas por responsabilidade:

- **Web:** interface de usuário.
- **API:** autenticação, regras de negócio e endpoints REST.
- **Worker:** coleta agendada, processamento e análise de ofertas.
- **Shared:** contratos e tipos compartilhados entre aplicações, sem concentrar regras de negócio.

A API e o worker serão implantados separadamente. O PostgreSQL será a fonte principal dos dados e do controle de processamento.

## Estrutura planejada

```text
acula/
├── apps/
│   ├── web/                 # Frontend Next.js
│   ├── api/                 # API NestJS
│   └── worker/              # Processamento e monitoramento
├── packages/
│   └── shared/              # Tipos e contratos compartilhados
├── docs/
│   ├── product/             # Requisitos e decisões do produto
│   └── architecture/        # Documentação arquitetural
├── prisma/                  # Schema e migrations
├── .env.example
├── .gitignore
├── docker-compose.yml
├── package.json
├── pnpm-workspace.yaml
└── README.md
```

## Documentação

- [Levantamento de decisões do MVP](docs/product/levantamento-decisoes-mvp.md)
- [Arquitetura — visão geral](docs/architecture/arquitetura.md)
- [Arquitetura — 40 decisões técnicas](docs/architecture/arquitetura-mvp.md)

## Roadmap

### 1. Fundação do projeto

- [ ] Criar monorepo com pnpm
- [ ] Configurar TypeScript, ESLint e Prettier
- [ ] Preparar Docker e ambiente local
- [ ] Criar aplicações Web, API e Worker
- [ ] Configurar CI inicial

### 2. Dados e autenticação

- [ ] Modelar entidades e relações
- [ ] Configurar PostgreSQL e Prisma
- [ ] Criar migrations iniciais
- [ ] Integrar Supabase Auth
- [ ] Implementar autorização e isolamento por usuário

### 3. Objetivos e produtos

- [ ] CRUD de objetivos de compra
- [ ] Cadastro e edição de produtos candidatos
- [ ] Configuração de critérios e metas

### 4. Coleta e validação

- [ ] Integrar SearchApi
- [ ] Normalizar resultados externos
- [ ] Validar compatibilidade dos produtos
- [ ] Validar ofertas, preços, vendedores e condições
- [ ] Persistir resultados brutos e ofertas
- [ ] Implementar revisão manual

### 5. Histórico e oportunidades

- [ ] Persistir observações de preços
- [ ] Comparar ofertas válidas
- [ ] Calcular médias, mínimas e variações
- [ ] Identificar oportunidades conforme critérios do MVP

### 6. Interface e monitoramento

- [ ] Criar dashboard responsivo
- [ ] Exibir histórico e comparação de ofertas
- [ ] Implementar worker e agendamento automático
- [ ] Implementar monitoramento padrão de 6 horas
- [ ] Implementar notificações push

### 7. Estabilização e publicação

- [ ] Testes unitários, integração e E2E
- [ ] Configurar logs, saúde e alertas técnicos
- [ ] Configurar backup e recuperação
- [ ] Preparar deploy de produção
- [ ] Validar operação online sem depender do computador local

## Segurança

- Segredos e chaves ficam em variáveis de ambiente, nunca no repositório.
- O arquivo `.env` não deve ser versionado.
- A API valida tokens e verifica a propriedade dos recursos.
- Dados de usuários devem ser isolados por `userId`.
- Dados sensíveis não devem aparecer nos logs.
- Ambientes local, preview e produção devem usar credenciais e dados separados.

## Desenvolvimento local

As instruções de instalação e execução serão adicionadas conforme a estrutura inicial e os serviços forem configurados.

## Status

🚧 Em desenvolvimento — fase de fundação técnica e estruturação do monorepo.

## Identidade

Aculá — monitoramento inteligente de preços.
