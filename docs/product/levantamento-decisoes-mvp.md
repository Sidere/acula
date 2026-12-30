# Aculá — Levantamento de Decisões do MVP

**Documento:** `levantamento-decisoes-mvp.md`  
**Projeto:** Aculá  
**Status:** Decisões aprovadas durante o levantamento inicial  
**Versão:** 1.0  
**Data:** 28/12/2026

> Este documento consolida decisões de produto e comportamento do MVP do Aculá. Ele serve como referência para implementação e deve ser atualizado quando uma decisão for revisada. Decisões técnicas detalhadas devem permanecer também no levantamento técnico/arquitetura, evitando duplicação desnecessária.

---

## 1. Visão e escopo do produto

O Aculá será uma plataforma web para acompanhar preços, comparar ofertas e identificar oportunidades de compra. A arquitetura deve permitir acompanhar diferentes produtos e objetivos de compra, mantendo o MVP simples e confiável.

O MVP começa com uso privado e um único usuário, mas a organização do sistema deve evitar bloquear uma futura evolução para múltiplos usuários.

### Decisão 01 — Plataforma e objetivo do MVP

**Status: Aprovada**

- O Aculá será uma aplicação web de monitoramento de preços.
- O foco é descobrir ofertas, validar dados, manter histórico e identificar oportunidades.
- O MVP deve priorizar confiabilidade dos dados e funcionamento automático.
- A solução deve ser extensível, sem antecipar complexidade que não seja necessária nesta primeira versão.

### Decisão 02 — Escopo inicial e evolução

**Status: Aprovada**

- O projeto terá um MVP funcional antes de receber recursos avançados.
- Funcionalidades futuras podem ser planejadas, mas não devem bloquear a entrega inicial.
- Integrações adicionais, automações avançadas e recursos de inteligência serão avaliados posteriormente.

### Decisão 03 — Organização por objetivos de compra

**Status: Aprovada**

- Produtos serão organizados em **objetivos de compra**, em vez de uma lista plana.
- Um objetivo poderá conter vários produtos candidatos.
- Cada candidato terá seu próprio histórico, ofertas e análise.
- A visão do objetivo consolidará preços e oportunidades dos candidatos.
- Exemplo: objetivo “Comprar uma TV” com diferentes modelos candidatos.

### Decisão 04 — Tipos de pesquisa de produto

**Status: Aprovada**

O Aculá poderá trabalhar com duas formas de definir o que se procura:

- **Produto exato:** marca, modelo e especificações definidas; cor ou outros atributos podem ser exigidos quando relevantes.
- **Categoria ou pesquisa por critérios:** por exemplo, uma TV de 50 polegadas, permitindo descobrir produtos candidatos.

- A pessoa usuária escolhe quais resultados passam a ser monitorados.
- Comparação técnica aprofundada entre especificações de candidatos fica fora do MVP.

### Decisão 05 — Duração do monitoramento

**Status: Aprovada**

- Um monitoramento poderá ser aberto, sem data de encerramento definida.
- Também poderá ter uma meta de preço e/ou uma data-alvo opcional.
- A ausência de meta ou data não impedirá o acompanhamento.

---

## 2. Descoberta, validação e ofertas

### Decisão 06 — SearchApi como fonte principal inicial

**Status: Aprovada**

- SearchApi.io será a fonte principal de descoberta e coleta de ofertas no MVP.
- A integração consulta resultados do Google Shopping por meio da SearchApi.
- Outras fontes e integrações serão avaliadas posteriormente, sem bloquear o desenvolvimento inicial.
- SearchApi é uma fonte de descoberta, não uma garantia de que todo resultado seja correto ou confiável.
- Os resultados devem passar pela validação interna do Aculá antes de serem considerados ofertas válidas.

### Decisão 07 — Validação de compatibilidade do produto

**Status: Aprovada**

- Resultados encontrados serão comparados com os critérios do produto monitorado.
- Devem ser conferidos modelo, marca, capacidade, cor e demais especificações obrigatórias, quando aplicáveis.
- Produtos claramente incompatíveis serão rejeitados.
- Resultados compatíveis poderão seguir para validação da oferta.
- Resultados ambíguos ou com dados insuficientes ficarão pendentes de revisão manual.
- A informação original encontrada deve ser preservada para auditoria ou reprocessamento.
- Resultados rejeitados ou pendentes não alimentarão o histórico de preços nem a análise de oportunidades.

### Decisão 08 — Tratamento de falhas e indisponibilidade

**Status: Aprovada**

- Falhas de coleta serão registradas e terão retentativas controladas.
- Uma oferta ausente em apenas uma coleta não será marcada imediatamente como indisponível.
- Ausências em coletas consecutivas poderão indicar possível indisponibilidade.
- Uma oferta confirmada como encerrada ou removida será marcada como indisponível, preservando seu histórico.
- Falhas da fonte nunca serão interpretadas como queda de preço ou oportunidade.
- O histórico não será apagado quando uma oferta deixar de estar disponível.

### Decisão 09 — Confiança em loja e vendedor

**Status: Aprovada**

- Lojas oficiais e varejistas conhecidos poderão seguir para validação da oferta.
- Vendedores terceiros de marketplace exigem reputação verificável e sinais consistentes de confiabilidade.
- Vendedor desconhecido ou com reputação insuficiente ficará pendente de revisão manual.
- Sinais claros de fraude ou anúncio suspeito levam à rejeição.
- Avaliações de produto no Google Shopping não serão tratadas como reputação do vendedor.

### Decisão 10 — Validação de preço, pagamento e frete

**Status: Aprovada**

- Preço à vista e preço parcelado serão tratados separadamente.
- Valor da parcela nunca será confundido com o valor total da compra.
- Quando disponível, serão registrados total parcelado, quantidade de parcelas e juros.
- Frete será armazenado separadamente e incluído no custo total quando conhecido.
- Informações incompletas, inconsistentes ou ambíguas sobre preço e pagamento deixarão a oferta pendente de validação.
- Não se deve inventar ou estimar dados ausentes para completar uma oferta.

### Decisão 11 — Deduplicação de ofertas e observações

**Status: Aprovada**

- Produto, vendedor, loja e URL normalizada serão usados como pistas para identificar ofertas repetidas.
- Anúncios diferentes não serão descartados automaticamente apenas por apresentarem o mesmo preço.
- A origem e os dados de descoberta serão preservados.
- Uma mesma oferta não deverá gerar observações duplicadas dentro da mesma execução de coleta.

### Decisão 12 — Revisão manual de resultados duvidosos

**Status: Aprovada**

- O MVP terá uma área simples para revisar resultados ambíguos ou suspeitos.
- A lista deverá apresentar título encontrado, preço, loja/vendedor, link e motivo da dúvida.
- A pessoa usuária poderá aprovar ou rejeitar o resultado.
- Revisão manual será uma exceção; o monitoramento normal deve seguir automaticamente.
- Somente ofertas aprovadas alimentarão histórico e análise.

---

## 3. Frequência, análise e oportunidades

### Decisão 13 — Frequência padrão de coleta

**Status: Aprovada**

- A frequência padrão será de **uma coleta a cada 6 horas**.
- Planejamento de consumo para um produto e uma consulta por execução:
  - 4 consultas por dia;
  - 28 consultas por semana;
  - aproximadamente 120 consultas em 30 dias.
- A frequência deverá ser reavaliada conforme consumo real, limites da fonte e sustentabilidade.
- A cota gratuita atual da SearchApi é tratada como recurso de teste inicial, não como garantia de renovação mensal.

### Decisão 14 — Modo intensivo e retentativas

**Status: Aprovada**

- Um modo intensivo poderá coletar a cada 3 horas.
- O modo intensivo será ativado manualmente.
- Retentativas em caso de falha serão controladas, sem chamadas infinitas.
- Limites e políticas das fontes deverão ser respeitados.
- O sistema evitará coletas duplicadas de uma mesma oferta dentro de uma execução.
- O modo intensivo e as retentativas devem ser contabilizados no consumo de consultas.

### Decisão 15 — Janela de análise de preços

**Status: Aprovada**

- A janela inicial de análise será de 28 dias.
- O histórico completo será persistido, sem exclusão automática de registros antigos.
- O sistema poderá usar a janela de 28 dias para calcular indicadores, sem limitar a retenção do histórico.

### Decisão 16 — Critérios de oportunidade

**Status: Aprovada**

Uma oferta validada poderá gerar oportunidade quando ocorrer uma das condições:

1. Atingir ou ficar abaixo da meta de preço definida pela pessoa usuária.
2. Atingir o menor preço observado nos últimos 28 dias.
3. Apresentar queda de pelo menos 10% em relação à média dos preços observados nos últimos 28 dias.

- Apenas ofertas validadas poderão gerar oportunidades.
- O percentual poderá ser configurável futuramente; não deve ser tratado como regra imutável da arquitetura.
- Preços à vista e parcelados serão analisados separadamente.

### Decisão 17 — Histórico mínimo para análise

**Status: Aprovada**

- Uma meta de preço atingida poderá gerar oportunidade desde a primeira observação válida.
- Para análise de mínima de 28 dias ou comparação com a média de 28 dias, será necessário:
  - pelo menos 7 dias de histórico;
  - pelo menos 5 observações válidas.
- Quando não houver histórico suficiente, os preços serão exibidos, mas a análise será marcada como “em formação” ou “histórico insuficiente”.
- O sistema não deverá apresentar conclusões estatísticas como confiáveis sem dados suficientes.

---

## 4. Notificações

### Decisão 18 — Limite e agrupamento de notificações

**Status: Aprovada**

- O sistema buscará limitar o envio a **1 ou 2 notificações por dia**.
- Oportunidades próximas ou relacionadas poderão ser agrupadas em um alerta.
- Alertas devem priorizar eventos realmente relevantes.
- A mesma oferta não deverá gerar notificações repetidas sem mudança significativa.

### Decisão 19 — Ausência de oportunidades

**Status: Aprovada**

- Não será enviado resumo diário quando nenhuma oportunidade for encontrada.
- O monitoramento continuará silenciosamente.
- Status de coleta e preços atuais estarão disponíveis no painel.
- Notificações serão reservadas para novidades relevantes.

### Decisão 20 — Canal de notificação

**Status: Aprovada**

- Push notifications no navegador serão o canal principal do MVP.
- Firebase Cloud Messaging (FCM) será utilizado para entrega.
- A arquitetura poderá receber Telegram ou e-mail futuramente.
- Outros canais não serão implementados no MVP.

---

## 5. Usuário, produtos e objetivos

### Decisão 21 — Autenticação e acesso

**Status: Aprovada**

- O Aculá será inicialmente privado e de uso pessoal.
- O MVP terá um único usuário com autenticação simples.
- Não haverá cadastro público.
- A arquitetura deverá permitir evolução para múltiplos usuários, sem implementar essa complexidade agora.

### Decisão 22 — Cadastro de produtos

**Status: Aprovada**

- Produtos e especificações serão cadastrados manualmente.
- A SearchApi poderá auxiliar na pesquisa e descoberta de produtos e ofertas.
- A pessoa usuária escolherá quais resultados deseja monitorar.
- Não haverá cadastro automático de produtos por IA no MVP.

### Decisão 23 — Edição, pausa e remoção

**Status: Aprovada**

- Será possível editar dados e critérios de um produto.
- Será possível pausar e retomar o monitoramento.
- Será possível encerrar o monitoramento preservando o histórico.
- Exclusão definitiva exigirá confirmação.
- O sistema deverá deixar claro que encerrar o monitoramento não é o mesmo que apagar os dados.

### Decisão 24 — Encerramento de objetivo de compra

**Status: Aprovada**

- Um objetivo poderá ser marcado como concluído após a compra.
- Produtos, ofertas e histórico associados serão preservados.
- O monitoramento será interrompido automaticamente ao concluir o objetivo.
- O objetivo poderá ser reaberto se a compra não se concretizar ou a pesquisa for retomada.
- Não haverá exclusão automática dos dados históricos.

---

## 6. Interface e experiência

### Decisão 25 — Dashboard principal

**Status: Aprovada**

O dashboard inicial priorizará:

- Objetivos de compra ativos.
- Menor preço atual por candidato.
- Últimas variações de preço.
- Oportunidades identificadas.
- Status do monitoramento.
- Ofertas pendentes de validação manual.

- A tela inicial deverá ser simples, sem excesso de gráficos ou métricas técnicas.
- Detalhes avançados ficarão nas páginas específicas de objetivo, produto e oferta.

### Decisão 26 — Histórico de preços

**Status: Aprovada**

- Será exibido gráfico de evolução de preços por oferta e produto.
- Filtros de período: 7, 28 e 90 dias, além do histórico completo.
- Preços à vista e parcelados serão separados.
- Serão exibidos loja, vendedor e data da observação.
- O histórico será preservado quando uma oferta ficar indisponível.
- Lacunas de coleta não serão preenchidas com preços estimados.

### Decisão 27 — Responsividade e experiência mobile

**Status: Aprovada**

- A aplicação será web responsiva para desktop, tablet e celular.
- O desenvolvimento inicial priorizará desktop.
- Dashboard, histórico, ofertas e revisão manual deverão funcionar adequadamente no celular.
- Não haverá aplicativo nativo Android ou iOS no MVP.
- A interface deverá ser simples, rápida e focada em monitoramento e oportunidades.

---

## 7. Dados, operação e segurança

### Decisão 28 — Exportação de dados

**Status: Aprovada**

- Será possível exportar histórico de preços em CSV.
- A exportação incluirá dados de produtos, ofertas e objetivos de compra.
- PDF e relatórios avançados ficam fora do MVP.
- A exportação será manual pelo painel, sem agendamento automático.

### Decisão 29 — Backup e recuperação

**Status: Aprovada**

- O banco de dados terá backup automático.
- O plano de backup deverá proteger contra falhas e exclusões acidentais.
- O projeto não dependerá exclusivamente dos recursos básicos de backup do provedor.
- Um procedimento de restauração será documentado.
- Não será criada infraestrutura complexa de backup no MVP.

### Decisão 30 — Logs e monitoramento técnico

**Status: Aprovada**

- Registrar execuções de coleta, erros, retentativas e validações.
- Registrar consumo de consultas da SearchApi.
- Monitorar falhas do backend e dos agendamentos.
- Disponibilizar uma área técnica simples para consultar status.
- Observabilidade avançada fica fora do MVP.

### Decisão 31 — Segurança e proteção de credenciais

**Status: Aprovada**

- Chaves da SearchApi e de outros serviços serão mantidas somente no backend.
- Segredos serão armazenados em variáveis de ambiente.
- O arquivo `.env` ficará fora do Git.
- A autenticação será obrigatória no painel privado.
- HTTPS será obrigatório no ambiente publicado.
- Tokens e credenciais não deverão aparecer nos logs.
- A arquitetura deverá permitir rotação de chaves sem complexidade excessiva.

---

## 8. Critérios de conclusão do MVP

### Decisão 32 — Definition of Done do MVP

**Status: Aprovada**

O MVP será considerado concluído quando:

- [ ] Cadastro e gerenciamento de objetivos e produtos estiverem funcionando.
- [ ] SearchApi estiver integrada e realizando buscas automaticamente.
- [ ] Ofertas forem validadas antes de entrarem no histórico.
- [ ] Histórico real de preços estiver persistido no banco.
- [ ] Comparação entre lojas e vendedores estiver funcionando.
- [ ] Análise de oportunidades estiver implementada conforme as regras definidas.
- [ ] Monitoramento automático a cada 6 horas estiver funcionando.
- [ ] Alertas push via FCM estiverem funcionando.
- [ ] Revisão manual de ofertas duvidosas estiver funcionando.
- [ ] Dashboard e histórico estiverem responsivos.
- [ ] Autenticação e proteção de credenciais estiverem implementadas.
- [ ] Logs, backup e recuperação estiverem minimamente implementados.
- [ ] Sistema estiver publicado e operando sem depender do computador pessoal ligado.

---

## 9. Fora do escopo inicial / pontos para reavaliar depois

Os seguintes itens poderão ser estudados após o MVP ou quando houver necessidade:

- Novas fontes de descoberta e coleta além da SearchApi.
- Integrações diretas com APIs oficiais de lojas ou marketplaces.
- Telegram e e-mail como canais de notificação.
- Cadastro público e suporte completo a múltiplos usuários.
- Aplicativos nativos Android e iOS.
- Comparação técnica avançada entre produtos candidatos.
- Cadastro e interpretação automática de produtos por IA.
- Relatórios PDF e análises avançadas.
- Observabilidade e infraestrutura de backup avançadas.
- Ajustes de frequência, consumo e custo da coleta com base em dados reais.

---

## 10. Histórico de revisão

| Versão | Data       | Descrição                                                                  |
| ------ | ---------- | -------------------------------------------------------------------------- |
| 1.0    | 28/12/2026 | Consolidação das decisões aprovadas durante o levantamento inicial do MVP. |
