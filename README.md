<div align="center">
  <img src="docs/assets/acula-logo.png" alt="Logo Aculá" width="420" />

  <h1>Aculá</h1>
  <p><strong>Encontre oportunidades. Acompanhe preços. Compre melhor.</strong></p>
  <p>Plataforma web para monitoramento de preços, comparação de ofertas e identificação de oportunidades de compra.</p>
</div>

---

## Sobre o projeto

Aculá é um projeto de desenvolvimento de uma plataforma de acompanhamento de preços. A proposta é permitir que a pessoa organize objetivos de compra, acompanhe diferentes produtos candidatos, compare ofertas de lojas e vendedores e identifique quando um preço se torna uma oportunidade.

O projeto está em fase de planejamento e construção do MVP. As decisões de produto são documentadas para orientar a implementação e manter consistência entre requisitos, regras de negócio e arquitetura.

## Objetivos do MVP

- Organizar produtos por objetivos de compra.
- Pesquisar e descobrir ofertas usando SearchApi.io como fonte inicial.
- Validar compatibilidade do produto, preço, loja e vendedor antes de aceitar uma oferta.
- Registrar histórico real de preços e preservar dados de ofertas que deixarem de estar disponíveis.
- Comparar ofertas e identificar oportunidades com critérios definidos.
- Monitorar preços automaticamente e enviar notificações push relevantes.
- Disponibilizar dashboard e histórico em uma aplicação web responsiva.

## Como funciona — visão geral

1. A pessoa cria um objetivo de compra e cadastra um ou mais produtos candidatos.
2. O Aculá consulta a fonte de descoberta e reúne resultados de ofertas.
3. Os resultados passam por validação de produto, preço, loja e vendedor.
4. Ofertas aprovadas alimentam o histórico de preços.
5. O sistema analisa os dados e identifica possíveis oportunidades.
6. Alertas relevantes são enviados; o painel apresenta preços, histórico e status do monitoramento.

> Resultados de mecanismos de busca são dados de descoberta, não garantias de compatibilidade ou confiabilidade. O Aculá valida os resultados antes de usá-los em análises.

## Escopo inicial

- Aplicação web responsiva, com prioridade inicial para desktop.
- Uso privado da aplicação e autenticação simples para uma pessoa usuária no MVP.
- Produtos cadastrados manualmente, com pesquisa assistida.
- SearchApi.io como fonte principal inicial; novas fontes serão avaliadas posteriormente.
- Monitoramento padrão planejado a cada 6 horas, com modo intensivo manual a cada 3 horas.
- Revisão manual de resultados ambíguos ou suspeitos.
- Push notifications no navegador usando Firebase Cloud Messaging (FCM).
- Histórico persistente, exportação CSV, logs e backup básico.

O repositório e a documentação podem ser públicos para fins de portfólio; isso não significa que a aplicação implantada ou seus dados de uso serão públicos.

## Critérios de oportunidade

Uma oferta validada poderá ser sinalizada quando:

- atingir ou ficar abaixo da meta de preço definida;
- alcançar o menor preço observado na janela de análise de 28 dias; ou
- apresentar queda de pelo menos 10% em relação à média observada nessa janela.

Para análises baseadas em histórico, o sistema exige pelo menos 7 dias e 5 observações válidas. Quando não houver dados suficientes, a análise será indicada como em formação. Uma meta de preço atingida poderá gerar oportunidade desde a primeira observação válida.

## Tecnologias planejadas

A stack está sendo estruturada e poderá ser refinada durante a implementação:

- **Web:** Next.js
- **API e lógica de negócio:** NestJS
- **Banco de dados:** PostgreSQL
- **ORM:** Prisma
- **Descoberta inicial de ofertas:** SearchApi.io / Google Shopping
- **Push notifications:** Firebase Cloud Messaging (FCM)
- **Deploy:** serviços gerenciados a definir para frontend, API, banco e tarefas agendadas

## Documentação

- [Levantamento de decisões do MVP](docs/product/levantamento-decisoes-mvp.md) — decisões aprovadas, regras de negócio, comportamento esperado e critérios de conclusão.
- [Escopo e requisitos do MVP](docs/product/escopo-requisitos-mvp.md) — visão de requisitos e escopo do produto.

## Segurança

- Nunca publique chaves de API, tokens, senhas ou arquivos `.env` reais.
- Use `.env.example` apenas com nomes de variáveis e valores de exemplo/placeholders.
- Credenciais de serviços externos devem ser utilizadas no backend e protegidas por variáveis de ambiente.
- Não inclua dados pessoais ou registros reais sensíveis em exemplos, issues ou documentação pública.

## Status

🚧 **Em desenvolvimento — fase de levantamento, definição e preparação do MVP.**

## Objetivo do projeto

Além de construir uma ferramenta útil, o Aculá é um projeto de portfólio que demonstra trabalho com levantamento de requisitos, regras de negócio, validação de dados, arquitetura, monitoramento automatizado e desenvolvimento de uma aplicação web de ponta a ponta.
