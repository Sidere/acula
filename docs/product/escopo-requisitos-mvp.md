# Aculá — Escopo e Requisitos do MVP

**Versão:** 0.1 — Descoberta de produto  
**Data:** 27/12/2026  
**Status:** Escopo em consolidação; decisões de descoberta registradas  
**Nome do projeto:** Aculá (provisório)

---

## 1. Visão do produto

Aculá é uma plataforma web de monitoramento de preços que ajuda pessoas a organizar objetivos de compra, acompanhar produtos em diferentes lojas, consultar o histórico real de preços e identificar oportunidades confiáveis de compra.

O produto deve começar atendendo às compras pessoais planejadas, mas ser estruturado de forma reutilizável para diferentes produtos e objetivos. A primeira versão será privada e simples, com possibilidade de evolução futura para uma plataforma pública ou multiusuário.

## 2. Problema

Pesquisar preços manualmente em várias lojas exige tempo, dificulta acompanhar oscilações e torna fácil perder boas ofertas. Comparar apenas o preço atual também não revela se uma oferta é realmente vantajosa.

Aculá pretende automatizar a coleta de preços, preservar histórico e sinalizar oportunidades usando regras claras, sem depender de previsão de preços por IA.

## 3. Objetivos do MVP

- Monitorar preços automaticamente em fontes online viáveis.
- Organizar produtos por objetivos de compra.
- Comparar ofertas confiáveis e condições de pagamento.
- Armazenar histórico completo de preços.
- Analisar oportunidades com uma janela móvel inicial de 28 dias.
- Permitir preço-alvo opcional e detectar oportunidades sem alvo definido.
- Enviar notificações push relevantes, com limite escolhido pela pessoa usuária.
- Operar online sem depender do computador pessoal ligado.
- Priorizar confiabilidade, baixo custo e uma arquitetura sustentável.

## 4. Contexto inicial de uso

Objetivos de compra considerados durante a descoberta:

- **Celular:** avaliar iPhone 17 e iPhone 17e como candidatos; modelo, capacidade e cor finais ainda podem ser refinados.
- **Geladeira:** modelo Consul específico, com preço usual informado em torno de R$ 2.500.
- **Smart TV:** pesquisa inicial por TV de 50 polegadas; modelo ainda não escolhido.

Esses exemplos não limitam o sistema. Aculá deve aceitar novos objetivos e produtos.

## 5. Escopo funcional

### 5.1 Objetivos de compra e produtos

O sistema deve organizar produtos dentro de objetivos de compra, em vez de exibir somente uma lista plana.

Cada objetivo pode conter vários candidatos. Cada produto mantém seus próprios dados, ofertas, histórico e análise, enquanto o objetivo apresenta uma visão consolidada para facilitar a decisão.

Estados propostos para objetivos:

- **Pesquisando:** explorando opções e candidatos.
- **Monitorando:** coleta ativa de preços.
- **Pausado:** interrompe novas coletas, preservando dados e histórico.
- **Concluído:** compra realizada ou objetivo encerrado.

### 5.2 Modos de cadastro e descoberta

O sistema deve oferecer dois modos:

1. **Produto definido:** cadastrar e acompanhar um modelo específico, com atributos como marca, modelo, capacidade, cor e outras especificações relevantes.
2. **Pesquisa de produto:** pesquisar uma categoria ou conjunto de características (por exemplo, Smart TV de 50 polegadas), descobrir candidatos e selecionar produtos para monitoramento.

O MVP pode começar com pesquisa assistida baseada em filtros e mecanismos simples; IA não é requisito inicial.

### 5.3 Dashboard

A tela principal será um dashboard organizado por objetivos de compra.

Cada objetivo deve apresentar, de forma resumida:

- Nome e estado do objetivo.
- Produtos candidatos.
- Preço atual ou melhor oferta confiável disponível.
- Indicador de oportunidade, quando houver.
- Resumo da evolução recente dos preços.

### 5.4 Detalhe de produto

Cada produto monitorado deve possuir uma página de detalhes com:

- Ofertas atuais por loja.
- Preço à vista e parcelado, apresentados separadamente.
- Frete, quando disponível.
- Loja, vendedor e reputação quando aplicável.
- Histórico completo de preços.
- Gráfico de evolução.
- Menor preço histórico total e menor preço dos últimos 28 dias.
- Média e variação de preço no período recente.
- Comparação de ofertas e condições de pagamento.
- Preço-alvo opcional.
- Preferências de monitoramento e notificações.

A comparação de especificações técnicas entre modelos não faz parte do MVP. A visão consolidada compara principalmente preços e indicadores; uma futura evolução poderá ajudar a avaliar características dos produtos.

### 5.5 Coleta e atualização

Frequências inicialmente acordadas:

- **Padrão:** coleta a cada 6 horas.
- **Intensiva:** a cada 3 horas quando estiver perto da compra ou de uma oportunidade.
- **Manual:** permitir solicitar uma atualização sob demanda.

A coleta deve respeitar limites, regras de acesso e proteções das fontes. A frequência intensiva precisa ser validada tecnicamente e não pode causar bloqueios ou violar condições de uso.

### 5.6 Oportunidades

Aculá deve combinar critérios para identificar oportunidades:

- Preço atual atingiu ou ficou abaixo do preço-alvo opcional.
- Preço atual está próximo ou abaixo do menor valor observado nos últimos 28 dias.
- Queda relevante em relação à média recente.
- Oferta confiável com diferença expressiva de preço.

O sistema não deve depender de preço-alvo obrigatório. Deve ser capaz de identificar oportunidades automaticamente.

**Previsão de preços com IA fica fora do MVP.**

### 5.7 Notificações

Canal principal proposto: **push notifications via Firebase Cloud Messaging (FCM)** para a aplicação web, sujeito à validação técnica.

O backend NestJS identifica oportunidades e solicita o envio das notificações pelo Firebase.

Preferências e regras:

- O sistema perguntará se a pessoa prefere receber 1 ou 2 notificações por dia.
- Notificações devem ser relevantes e agrupadas quando necessário.
- Evitar repetição excessiva da mesma oportunidade.
- Não enviar resumo diário de “nenhuma oportunidade” por padrão.
- Telegram e e-mail ficam como canais possíveis para fases futuras.

### 5.8 Histórico e persistência

- Armazenar todo o histórico de preços coletados, sem exclusão automática de registros antigos.
- Usar janela móvel de 28 dias para análise inicial.
- Preservar histórico mesmo quando o objetivo for pausado ou concluído.
- Prever backup, manutenção e recuperação do banco na arquitetura.

## 6. Fontes de preços

Fontes prioritárias propostas para investigação e integração:

- Amazon Brasil.
- Mercado Livre.
- Magazine Luiza (Magalu).

Meta inicial: pelo menos três fontes funcionais, caso a viabilidade técnica, legal e de acesso permita.

Estratégia de coleta:

1. APIs oficiais, quando disponíveis.
2. Feeds de produtos/ofertas autorizados.
3. Coleta automatizada de páginas públicas, quando permitida e tecnicamente sustentável.

A integração de cada loja depende de validação de disponibilidade de dados, confiabilidade, regras de acesso e manutenção. Fontes problemáticas podem ser adiadas.

## 7. Regras de validade das ofertas

- Considerar somente produtos novos.
- Separar preço à vista e preço parcelado.
- Incluir frete quando houver informação disponível.
- Ofertas de marketplace de terceiros só devem ser consideradas quando o vendedor tiver reputação excelente/verificada.
- Excluir ofertas suspeitas, sem procedência clara, usadas ou recondicionadas.
- Exibir a origem da oferta e dados disponíveis para que a pessoa usuária possa avaliar sua confiabilidade.
- Não comparar ofertas como equivalentes quando diferirem em condição, vendedor ou especificação relevante.

Os critérios objetivos de reputação e suspeita ainda precisam ser definidos na etapa de regras de negócio e validação das fontes.

## 8. Requisitos funcionais (RF)

### RF-01 — Autenticação simples

O sistema deve oferecer acesso privado para uma pessoa usuária no MVP, com autenticação simples. Gestão completa de usuários, perfis, permissões e planos não faz parte da primeira versão.

### RF-02 — Gerenciar objetivos de compra

A pessoa usuária deve poder criar, editar, pausar, retomar e concluir objetivos de compra.

### RF-03 — Definir estado do objetivo

O sistema deve permitir os estados Pesquisando, Monitorando, Pausado e Concluído, com transições coerentes.

### RF-04 — Associar produtos candidatos

A pessoa usuária deve poder adicionar vários produtos a um objetivo e comparar seus indicadores de preço.

### RF-05 — Cadastrar produto específico

O sistema deve permitir cadastrar produto definido por marca, modelo e atributos relevantes.

### RF-06 — Pesquisar candidatos

O sistema deve permitir pesquisa por categoria e filtros para descobrir candidatos a monitoramento.

### RF-07 — Monitorar fontes

O sistema deve coletar preços de fontes integradas de forma programada, respeitando as regras de acesso.

### RF-08 — Atualizar manualmente

A pessoa usuária deve poder solicitar atualização de preço sob demanda, respeitando limites de coleta.

### RF-09 — Validar ofertas

O sistema deve filtrar ou classificar ofertas conforme condição do produto, origem, vendedor, reputação e demais regras de confiabilidade.

### RF-10 — Registrar histórico

O sistema deve persistir cada observação de preço com data/hora, fonte, oferta e condições relevantes.

### RF-11 — Exibir dashboard

O sistema deve exibir objetivos de compra e resumos de seus produtos, preços atuais e oportunidades.

### RF-12 — Exibir detalhe do produto

O sistema deve apresentar ofertas, histórico, indicadores, gráfico, preço-alvo e condições relevantes de cada produto.

### RF-13 — Comparar ofertas

O sistema deve permitir comparar ofertas válidas do mesmo produto, incluindo preço à vista, parcelamento e frete quando disponíveis.

### RF-14 — Analisar oportunidades

O sistema deve identificar oportunidades por preço-alvo, menor preço recente e queda relevante em relação à média.

### RF-15 — Configurar preço-alvo

A pessoa usuária deve poder definir, alterar ou remover um preço-alvo por produto.

### RF-16 — Configurar notificações

O sistema deve permitir selecionar preferência de 1 ou 2 notificações por dia e respeitar esse limite.

### RF-17 — Enviar push notifications

O sistema deve enviar notificações push quando oportunidades relevantes forem identificadas, após validação da integração FCM.

### RF-18 — Evitar alertas repetidos

O sistema deve agrupar ou suprimir notificações repetidas da mesma oportunidade e respeitar o limite diário.

### RF-19 — Monitorar em segundo plano

A coleta programada deve funcionar online sem depender do computador pessoal da pessoa usuária.

### RF-20 — Preservar dados pausados/concluídos

Pausar ou concluir um objetivo não deve apagar seu histórico.

## 9. Requisitos não funcionais (RNF)

### RNF-01 — Confiabilidade

O monitoramento e o armazenamento devem ser consistentes, com tratamento de falhas de coleta e possibilidade de retentativas controladas.

### RNF-02 — Disponibilidade independente

A aplicação e as tarefas de coleta devem operar em infraestrutura online, sem depender do computador local.

### RNF-03 — Custo

Priorizar planos gratuitos e custo mensal reduzido no MVP, reavaliando se limites afetarem confiabilidade.

### RNF-04 — Manutenibilidade

A arquitetura e o código devem permitir adicionar novas fontes de preço sem reescrever o núcleo do sistema.

### RNF-05 — Extensibilidade

A solução deve permitir futura expansão para mais produtos, objetivos, fontes e usuários, sem implementar complexidade desnecessária no MVP.

### RNF-06 — Segurança

A aplicação deve proteger autenticação, credenciais, tokens de lojas e dados armazenados; segredos não devem ser expostos no frontend ou repositório.

### RNF-07 — Integridade dos dados

Cada registro de preço deve manter data/hora, origem e contexto suficientes para evitar comparações enganosas.

### RNF-08 — Transparência

A aplicação deve indicar origem e condição da oferta, disponibilidade de frete e limitações dos dados, quando conhecidos.

### RNF-09 — Respeito às fontes

A coleta deve observar APIs, termos, limites, robots/regras aplicáveis e mecanismos de proteção das lojas.

### RNF-10 — Usabilidade

O dashboard deve priorizar leitura rápida por objetivo de compra; detalhes técnicos e histórico devem estar disponíveis em páginas específicas.

### RNF-11 — Notificações controladas

O sistema deve limitar alertas conforme preferência da pessoa usuária e evitar ruído desnecessário.

### RNF-12 — Observabilidade

A arquitetura deve prever logs e acompanhamento de falhas de coleta, processamento e envio de notificações.

### RNF-13 — Backup e recuperação

A estratégia de banco deve prever backup e recuperação, a definir durante a arquitetura.

## 10. Regras de negócio (RN)

- **RN-01:** Um objetivo de compra pode conter vários produtos candidatos.
- **RN-02:** Cada produto mantém histórico e análise próprios.
- **RN-03:** O objetivo apresenta uma visão consolidada dos candidatos, sem misturar os históricos individuais.
- **RN-04:** O preço-alvo é opcional.
- **RN-05:** A janela inicial de oportunidade é móvel, de 28 dias.
- **RN-06:** O histórico completo é preservado; 28 dias não é prazo de retenção.
- **RN-07:** Só produtos novos são elegíveis.
- **RN-08:** Ofertas suspeitas, sem procedência clara, usadas ou recondicionadas são excluídas.
- **RN-09:** Ofertas de vendedores terceiros exigem reputação excelente/verificada, segundo critério a definir.
- **RN-10:** Preço à vista e parcelado são armazenados e apresentados separadamente.
- **RN-11:** Frete deve ser considerado quando disponível; ausência de informação deve ser sinalizada, não presumida como grátis.
- **RN-12:** Notificações devem respeitar a preferência diária de 1 ou 2 alertas.
- **RN-13:** Sem oportunidade relevante, não se envia resumo diário por padrão.
- **RN-14:** Pausar interrompe coleta futura, mas preserva o histórico.
- **RN-15:** Concluir encerra o monitoramento ativo, mas preserva os dados.
- **RN-16:** A coleta manual e intensiva respeita limites das fontes e disponibilidade da infraestrutura.
- **RN-17:** Uma oferta só é comparável a outra quando produto e condições relevantes forem equivalentes.

## 11. Decisões técnicas preliminares

Tecnologias consideradas e aceitas como direção inicial, ainda sujeitas à validação de arquitetura:

- **Frontend:** Next.js.
- **Backend/API e lógica de negócio:** NestJS.
- **Banco de dados:** PostgreSQL gerenciado via Supabase.
- **ORM:** Prisma.
- **Hospedagem do frontend:** Vercel.
- **Notificações push:** Firebase Cloud Messaging.
- **Desenvolvimento local:** Docker.
- **Execução de tarefas agendadas:** solução online a definir na arquitetura.

Supabase é considerado principalmente como banco e serviços gerenciados; não está decidido que ele será responsável pela coleta de preços.

## 12. Prioridades

1. Confiabilidade da coleta e dos dados.
2. Monitoramento, comparação e histórico funcionando.
3. Identificação de oportunidades e alertas.
4. Entrega do MVP dentro do prazo útil para a compra do celular.
5. Baixo custo.
6. Arquitetura sustentável e extensível, sem overengineering.

## 13. Fora do escopo inicial

- Previsão de preços por IA.
- Comparação profunda de especificações técnicas entre produtos.
- Sistema completo de contas, papéis, permissões ou planos comerciais.
- Aplicativo mobile nativo.
- Telegram e e-mail como canais principais de notificação.
- Integração com todas as lojas do mercado.
- Garantia de que toda loja será integrável; cada fonte depende de validação.
- Recursos comerciais, monetização ou publicação ampla, até decisão futura.

## 14. Critérios de aceitação preliminares

O MVP será considerado funcional quando:

- A pessoa usuária conseguir criar objetivos e adicionar produtos candidatos.
- Conseguir monitorar ao menos três fontes confiáveis, se a validação técnica e de acesso permitir.
- A coleta programada funcionar sem computador pessoal ligado.
- O sistema registrar histórico de preços real e consultável.
- Ofertas inválidas ou suspeitas forem excluídas conforme regras definidas.
- O dashboard mostrar resumo dos objetivos e candidatos.
- O detalhe de produto mostrar ofertas, histórico e indicadores.
- O sistema identificar oportunidades sem exigir preço-alvo.
- O sistema aceitar preço-alvo opcional.
- Push notifications funcionarem após validação FCM e respeitarem o limite diário.
- Pausar/concluir objetivos preservar dados e interromper coleta ativa.
- Logs, tratamento básico de falhas e estratégia de backup estiverem definidos.

## 15. Pendências para concluir descoberta e validar arquitetura

- Confirmar se os quatro estados de objetivo estão aprovados (Pesquisando, Monitorando, Pausado, Concluído).
- Definir campos mínimos de produto e objetivo.
- Definir critério objetivo de “reputação excelente” para vendedores terceiros.
- Definir o que constitui “queda relevante” e “diferença expressiva”.
- Definir como calcular preço total quando frete ou parcelamento não estiver completo.
- Definir política de deduplicação de ofertas e produtos.
- Definir tratamento de indisponibilidade, preço inválido e coleta falha.
- Validar APIs/feeds e viabilidade real de Amazon, Mercado Livre e Magalu.
- Validar scheduler e hospedagem do NestJS dentro do orçamento.
- Validar web push FCM em navegadores alvo e permissões.
- Definir autenticação e política de secrets.
- Definir backups, observabilidade e deploy.
- Refinar prazo do MVP: deadline de janeiro originalmente ligado ao celular; os demais objetivos de compra têm cronogramas diferentes.

---

## 16. Histórico resumido das decisões de descoberta

1. Plataforma reutilizável para monitoramento de múltiplos produtos; MVP inicial focado em compras pessoais.
2. Monitoramento livre ou com data estimada de compra opcional.
3. Análise inicial móvel dos últimos 28 dias, mantendo histórico completo.
4. Organizar por objetivos de compra, com vários produtos candidatos.
5. Dois modos: produto definido e pesquisa por categoria/filtros.
6. Histórico/análise por produto e visão consolidada por objetivo; comparação técnica profunda fica fora do MVP.
7. Oportunidades por preço-alvo opcional, menor preço recente e queda relevante.
8. Push via Firebase como canal principal, sujeito à validação técnica.
9. Dashboard como página inicial; detalhe individual para histórico e indicadores.
10. Coleta padrão a cada 6h, intensiva a cada 3h e manual sob demanda, sujeita a limites.
11. Preferência de 1 ou 2 notificações por dia, escolhida pela pessoa usuária.
12. Sem alertas diários quando não houver oportunidades.
13. Cadastro manual e pesquisa assistida.
14. Amazon Brasil, Mercado Livre e Magalu como fontes prioritárias para investigação.
15. Priorizar APIs oficiais, feeds autorizados e métodos sustentáveis.
16. Manter histórico completo, sem exclusão automática; janela de 28 dias só para análise inicial.
17. Infraestrutura com baixo custo, priorizando planos gratuitos sem comprometer confiabilidade.
18. Estados propostos para objetivos: Pesquisando, Monitorando, Pausado e Concluído.
