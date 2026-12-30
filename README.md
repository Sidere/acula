 <div align="center">
  <img src="assets/acula-logo.png" alt="Logo Aculá" width="420" />

  <h1>Aculá</h1>
  <p><strong>Encontre oportunidades. Acompanhe preços. Compre melhor.</strong></p>
  <p>Plataforma web para monitoramento inteligente de preços, comparação de ofertas e identificação de oportunidades de compra.</p>
</div>

---

## Sobre o projeto

O Aculá é uma plataforma de monitoramento inteligente de preços que busca facilitar a tomada de decisão no momento da compra.

A proposta é permitir que a pessoa organize objetivos de compra, acompanhe diferentes produtos candidatos, compare ofertas de lojas e vendedores, mantenha um histórico real de preços e identifique oportunidades com base em critérios definidos.

O projeto está em fase de desenvolvimento do MVP, com requisitos, regras de negócio e decisões arquiteturais documentados para orientar a implementação e garantir consistência entre produto, domínio e infraestrutura.

## Objetivos do MVP

- Organizar produtos por objetivos de compra.
- Pesquisar e descobrir ofertas usando SearchApi.io como fonte inicial.
- Validar compatibilidade do produto, preço, loja e vendedor antes de aceitar uma oferta.
- Registrar histórico real de preços e preservar dados de ofertas que deixarem de estar disponíveis.
- Comparar ofertas e identificar oportunidades com critérios definidos.
- Monitorar preços automaticamente e enviar notificações push relevantes.
- Disponibilizar dashboard e histórico em uma aplicação web responsiva.
- Permitir revisão manual de resultados ambíguos ou suspeitos.

## Como funciona — visão geral

1. A pessoa cria um objetivo de compra e cadastra um ou mais produtos candidatos.
2. O Aculá consulta fontes de descoberta e reúne resultados de ofertas.
3. Os resultados passam por validação de produto, preço, loja e vendedor.
4. Ofertas aprovadas alimentam o histórico persistente de preços.
5. O sistema analisa os dados e identifica possíveis oportunidades.
6. Alertas relevantes são enviados e o painel apresenta preços, histórico e status do monitoramento.

> Resultados de mecanismos de busca são dados de descoberta, não garantias de compatibilidade ou confiabilidade. O Aculá valida os resultados antes de utilizá-los em análises.

## Escopo inicial

- Aplicação web responsiva, com prioridade inicial para desktop.
- Uso privado da aplicação e autenticação simples para uma pessoa usuária no MVP.
- Produtos cadastrados manualmente, com pesquisa assistida.
- SearchApi.io como fonte inicial de descoberta de ofertas.
- Monitoramento padrão planejado a cada 6 horas, com modo intensivo manual a cada 3 horas.
- Revisão manual de resultados ambíguos ou suspeitos.
- Push notifications no navegador usando Firebase Cloud Messaging (FCM).
- Histórico persistente, exportação CSV, logs e backup básico.

O repositório e a documentação podem ser públicos para fins de portfólio; isso não significa que a aplicação implantada ou seus dados de uso serão públicos.

## Critérios de oportunidade

Uma oferta validada poderá ser sinalizada quando:

- Atingir ou ficar abaixo da meta de preço definida.
- Alcançar o menor preço observado na janela de análise de 28 dias.
- Apresentar queda de pelo menos 10% em relação à média observada nessa janela.

Para análises baseadas em histórico, o sistema exige pelo menos 7 dias e 5 observações válidas.

Quando não houver dados suficientes, a análise será indicada como em formação. Uma meta de preço atingida poderá gerar oportunidade desde a primeira observação válida.

## Arquitetura e tecnologias

O projeto está organizado como um monorepo com pnpm workspaces, separando aplicações e recursos compartilhados.

| Camada                              | Tecnologia                     |
| ----------------------------------- | ------------------------------ |
| Web                                 | Next.js, React e TypeScript    |
| API e lógica de negócio             | NestJS e TypeScript            |
| Worker                              | NestJS e TypeScript            |
| Banco de dados                      | PostgreSQL                     |
| ORM                                 | Prisma                         |
| Autenticação                        | Supabase Auth                  |
| Descoberta de ofertas               | SearchApi.io / Google Shopping |
| Gerenciamento de estado e dados web | TanStack Query                 |
| Interface                           | Tailwind CSS e shadcn/ui       |
| Gráficos                            | Recharts                       |
| Push notifications                  | Firebase Cloud Messaging (FCM) |
| Testes                              | Jest e Playwright              |
| Qualidade de código                 | ESLint, Oxlint e Prettier      |
| Infraestrutura local                | Docker                         |
| CI/CD                               | GitHub Actions                 |

As tecnologias e integrações estão sendo implementadas progressivamente. A tabela representa a stack definida para o projeto, não necessariamente funcionalidades já concluídas.

## Estrutura do repositório

```text
acula/
├── apps/
│   ├── web/          # Aplicação web
│   ├── api/          # API REST e regras de negócio
│   └── worker/       # Monitoramento e tarefas assíncronas
├── packages/
│   └── shared/       # Código e tipos compartilhados
├── docs/
│   ├── architecture/ # Documentação arquitetural
│   └── product/      # Requisitos e decisões de produto
├── prisma/           # Schema e persistência
├── assets/           # Recursos visuais do projeto
├── .env.example
├── package.json
├── pnpm-workspace.yaml
└── README.md
```

## Documentação

- [Levantamento de decisões do MVP](docs/product/levantamento-decisoes-mvp.md) — decisões aprovadas, regras de negócio, comportamento esperado e critérios de conclusão.
- [Escopo e requisitos do MVP](docs/product/escopo-requisitos-mvp.md) — visão de requisitos e escopo do produto.
- [Arquitetura geral](docs/architecture/arquitetura.md) — visão dos componentes, responsabilidades e organização arquitetural.
- [Arquitetura do MVP](docs/architecture/arquitetura-mvp.md) — detalhamento das decisões técnicas e da arquitetura planejada para a primeira versão.

## Segurança

- Nunca publique chaves de API, tokens, senhas ou arquivos `.env` reais.
- Utilize `.env.example` apenas com nomes de variáveis e valores de exemplo ou placeholders.
- Credenciais de serviços externos devem ser utilizadas no backend e protegidas por variáveis de ambiente.
- Não inclua dados pessoais ou registros reais sensíveis em exemplos, issues ou documentação pública.
- A aplicação e seus dados de uso são privados, independentemente da visibilidade pública do repositório.

## Status

🚧 **Em desenvolvimento — monorepo inicializado e estrutura técnica validada.**

A base inicial das aplicações web, API e worker está configurada. Build, typecheck, lint e formatação foram validados.

As funcionalidades centrais de monitoramento, coleta, validação, histórico de preços, análise de oportunidades e notificações serão implementadas progressivamente.

## Objetivo do projeto

Além de construir uma ferramenta útil, o Aculá é um projeto de portfólio que demonstra trabalho com levantamento de requisitos, regras de negócio, validação de dados, arquitetura de software, monitoramento automatizado e desenvolvimento de uma aplicação web de ponta a ponta.
