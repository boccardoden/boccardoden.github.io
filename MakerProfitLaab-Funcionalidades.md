# MakerProfitLaab | Funcionalidades por edição

**Especificação de produto 1.0 · Edições para computador · Compra única**

Este documento define o que desenvolver e testar em cada edição. A V3 é a base de trabalho para a Pro. A matriz descreve o escopo desejado e não certifica que os três produtos já estejam implementados.

## 01. Oferta e público

### BASIC — US$ 9.90

**3D Print Cost Calculator**

*Know exactly what your prints cost.*

Saiba exatamente quanto custam suas impressões.

Para quem tem uma impressora e precisa calcular o custo e o preço de uma peça. O usuário informa os dados, confere o resultado e salva o projeto para repetir a conta.

### PRO — US$ 24.90

**3D Print Profit Pro**

*Price smarter. Manage orders. Grow your business.*

Precifique melhor, gerencie pedidos e expanda seu negócio.

Para quem recebe encomendas, utiliza diferentes filamentos e precisa manter orçamento, produção e estoque vinculados. Inclui a Basic e acrescenta a gestão operacional.

### PREMIUM — US$ 49.90

**3D Print Business Suite**

*Complete production, profit and financial management.*

Gestão completa de produção, lucratividade e finanças.

Para quem precisa planejar a capacidade das máquinas e acompanhar o negócio como um todo. Inclui a Pro e acrescenta planejamento, fornecedores, caixa e resultado financeiro.

> **Limite entre as edições.** O lucro estimado de uma peça pertence à calculadora. A Pro também registra a margem de cada pedido. Só a Premium consolida receitas, pagamentos, custos e despesas por período.

## 02. Matriz de funcionalidades

**Sim** indica um recurso incluído. **—** indica um recurso ausente. **Ilimitado** significa sem teto comercial imposto pelo sistema, sujeito ao espaço e ao desempenho do computador.

### Acesso, dados e limites

| Recurso | BASIC | PRO | PREMIUM |
|---|---:|---:|---:|
| Impressoras ativas | 1 | 5 | Ilimitadas |
| Projetos salvos | 10 | Ilimitados | Ilimitados |
| Aplicação HTML local para computador, utilizável offline | Sim | Sim | Sim |
| Inglês, português e espanhol | Sim | Sim | Sim |
| USD, BRL, EUR, GBP, CAD e AUD | Sim | Sim | Sim |
| Temas claro e escuro | Sim | Sim | Sim |
| Exportação e restauração de backup local | Sim | Sim | Sim |

### Cálculo e vendas

| Recurso | BASIC | PRO | PREMIUM |
|---|---|---|---|
| Filamento, consumo de energia, tempo e desgaste da máquina | Sim | Sim | Sim |
| Mão de obra, embalagem, frete pago pelo vendedor e outros custos | Sim | Sim | Sim |
| Taxa percentual e tarifa fixa de um canal, informadas manualmente | Sim | Sim | Sim |
| Margem desejada, preço sugerido e lucro estimado por peça | Sim | Sim | Sim |
| Materiais por projeto | 1 | Vários | Vários |
| Descarte por cor e reserva para falhas | — | Sim | Sim |
| Importação de peso e duração de arquivos .gcode compatíveis | — | Sim | Sim |
| Precificação de lotes e custo unitário | — | Sim | Sim |
| Comparação de canais com taxas editáveis | — | Sim | Sim |
| Simulação de descontos e preço mínimo sem prejuízo | — | Sim | Sim |
| Preço de atacado por faixa de quantidade e margem mínima | — | — | Sim |

### Operação e produção

| Recurso | BASIC | PRO | PREMIUM |
|---|---|---|---|
| Cadastro de clientes, busca e histórico de pedidos | — | Sim | Sim |
| Orçamentos com logotipo, validade e impressão em PDF | — | Sim | Sim |
| Conversão de orçamento em pedido sem redigitação | — | Sim | Sim |
| Status, prazo e impressora atribuída ao pedido | — | Sim | Sim |
| Controle de estoque por rolo, cor, material e custo | — | Sim | Sim |
| Baixa por consumo e alerta de estoque mínimo | — | Sim | Sim |
| Registro de horas de uso e alertas de manutenção | — | Sim | Sim |
| Painel com pedidos ativos, atrasos e materiais em falta | — | Sim | Sim |
| Agenda simultânea por máquina e previsão de conclusão | — | — | Sim |
| Capacidade disponível, horas ociosas e fila de produção | — | — | Sim |
| Fornecedores, compras e entrada de materiais | — | — | Sim |

A Pro permite escolher uma das cinco impressoras para cada pedido. A Premium também distribui a produção no calendário, detecta conflitos de horário e permite repartir o mesmo lote entre máquinas. O planejamento não envia comandos à impressora.

### Financeiro exclusivo da Premium

| Área | O que o usuário faz | Resultado exibido |
|---|---|---|
| Visão geral | Seleciona dia, semana, mês ou período personalizado | Faturamento, lucro bruto, resultado líquido, margem, ticket médio e comparação com o período anterior |
| Caixa | Registra saldo inicial, recebimentos, pagamentos, aportes e retiradas | Saldo disponível e previsão de entradas e saídas por vencimento |
| Contas | Cadastra contas a pagar e receber, parcelas e baixas parciais | Valores pendentes, vencidos, quitados e histórico de pagamentos |
| Despesas | Separa custos diretos, despesas fixas, variáveis e recorrentes | Totais por categoria e participação nas receitas |
| Reserva tributária | Define um percentual de planejamento e sua base | Reserva estimada separada dos tributos efetivamente registrados |
| Investimentos | Registra aquisição, custos de instalação e data de início de cada máquina | Capital investido, ROI por período e prazo de retorno |
| Metas | Informa receita ou lucro-alvo e premissas de produção | Progresso, ponto de equilíbrio e volume de vendas necessário |
| Análises | Filtra produtos, clientes, impressoras e canais | Rankings por receita, contribuição e margem, com critério de rateio visível |
| Projeções | Edita volume, preços, custos, capacidade e investimentos | Cenários mensais para os próximos 12 meses |
| Relatórios | Seleciona período, moeda e filtros | Resumo gerencial em PDF e lançamentos em CSV |

## 03. Regras de cálculo

### Precificação

1. Calcule o custo de cada material multiplicando gramas consumidas pelo preço do quilo e dividindo por 1.000. Inclua purga e suportes apenas uma vez.
2. Calcule energia por horas de impressão × potência média em kW × tarifa por kWh. Some o desgaste por hora. O tempo do operador é registrado separadamente.
3. Se houver uma taxa de falha estimada, divida a soma de material, energia e desgaste por `1 − taxa de falha`. Não aplique a reserva a embalagem ou frete. Na Basic, a taxa de falha é zero.
4. Some mão de obra, embalagem, frete, extras e tarifa fixa por pedido. O resultado é o custo-base do lote antes da comissão percentual.
5. Use as fórmulas abaixo com percentuais em formato decimal. Na Basic, a quantidade é um.

| Indicador | Fórmula |
|---|---|
| Preço sugerido por peça | custo-base ÷ [quantidade × (1 − comissão − margem desejada)] |
| Preço mínimo por peça | custo-base ÷ [quantidade × (1 − comissão)] |
| Lucro estimado do lote | preço unitário × quantidade × (1 − comissão) − custo-base |
| Margem estimada | lucro do lote ÷ receita do lote |

Arredonde o preço sugerido para cima no centavo e recalcule a margem com o preço final. Bloqueie quantidade zero, custo negativo, falha de 100% ou mais e comissão somada à margem igual ou superior a 100%. Quando não houver receita, exiba a margem como indisponível.

**Exemplo de teste.** Um lote de quatro peças com custo-base de US$ 24, comissão de 10% e margem desejada de 30% deve sugerir US$ 10 por peça. A receita é US$ 40, a comissão é US$ 4 e o lucro estimado é US$ 12.

### Resultado e caixa da Premium

| Indicador | Regra gerencial |
|---|---|
| Receita líquida | Vendas concluídas menos descontos, devoluções e deduções sobre a venda |
| Lucro bruto | Receita líquida menos custos diretos das peças vendidas |
| Resultado líquido gerencial | Lucro bruto menos despesas operacionais, taxas e demais despesas do período, contando cada valor uma vez |
| Saldo de caixa | Saldo inicial mais entradas recebidas menos saídas pagas |
| Ticket médio | Receita líquida dos pedidos válidos dividida pela quantidade desses pedidos |
| Margem de contribuição | Receita líquida menos custos e despesas variáveis, dividida pela receita líquida |
| Ponto de equilíbrio em receita | Despesas e custos fixos divididos pela margem de contribuição decimal |
| ROI por impressora | Resultado acumulado atribuído à máquina no período dividido pelo investimento inicial, em percentual |
| Payback | Primeiro período em que o fluxo de caixa líquido acumulado atribuído à máquina cobre o investimento inicial |

Exiba “sem dados suficientes” para divisores nulos. Se a contribuição for nula ou negativa, avise que aumentar o volume com as premissas atuais não cobre os fixos. Se o investimento não for recuperado no horizonte analisado, mostre “retorno ainda não atingido”.

Separe estimativas de custos efetivos. O valor reservado para falhas ou impostos não gera pagamento automático. A compra de uma impressora afeta caixa e investimento. Não desconte novamente todo o valor da compra como despesa se o desgaste já estiver alocado. Retiradas do proprietário reduzem o caixa sem virar custo de impressão.

## 04. Integração entre pedidos, estoque e financeiro

| Evento | Operação e estoque na Pro e Premium | Financeiro na Premium |
|---|---|---|
| Orçamento criado | Preservar preço, moeda e custos cotados. Não consumir material. | Nenhuma receita ou entrada de caixa |
| Pedido confirmado | Reservar os gramas previstos e avisar se o saldo disponível for insuficiente | Registrar previsão de recebimento, sem duplicar a venda |
| Impressão iniciada | Registrar máquina, horário e lote | Registrar eventual sinal recebido como adiantamento |
| Impressão finalizada | Converter reserva em consumo real uma vez, inclusive perdas. Liberar sobra. | Apropriar custo do material consumido ao pedido |
| Pedido concluído | Fechar o histórico e preservar os custos da época | Reconhecer venda, descontar adiantamentos do saldo a receber e registrar taxas |
| Pagamento parcial ou total | Manter o status de produção independente do pagamento | Atualizar apenas o saldo em aberto e o caixa pelo valor recebido |
| Cancelamento ou devolução | Liberar reservas. Preservar o consumo de peças já impressas. | Estornar valores aplicáveis e registrar reembolso quando efetivamente pago |

Cada movimento deve registrar pedido de origem, data, valor ou quantidade e identificador único. Reabrir ou salvar o mesmo pedido duas vezes não pode duplicar lançamentos. Para corrigir uma baixa, registre o movimento inverso e mantenha o histórico.

**Exemplo de venda a prazo.** Um pedido de US$ 100 concluído em março custa US$ 40 e não tem taxas. O cliente paga US$ 30 em março e US$ 70 em abril. Em março, o lucro bruto é US$ 60, a entrada de caixa é US$ 30 e o saldo a receber é US$ 70. Em abril, entram US$ 70, o saldo é zerado e nenhuma nova venda é criada.

**Exemplo de compra de material.** Um rolo de 1 kg comprado à vista por US$ 20 reduz o caixa em US$ 20 e acrescenta 1.000 g ao estoque. Uma impressão de 150 g consome US$ 3 em material e deixa 850 g disponíveis. Não lance uma segunda saída de caixa de US$ 3.

## 05. Ferramentas de decisão da Premium

- **Machine ROI.** Atribua receitas e custos diretos à impressora usada. Em lotes divididos, distribua a receita pelas unidades produzidas e os custos comuns pelas horas de uso. Exiba os valores sem atribuição separadamente.
- **Profit Leak.** Liste pedidos abaixo do preço mínimo, margem abaixo da meta, descarte excessivo e taxas acima do previsto. Cada aviso deve abrir o registro correspondente e mostrar o valor da diferença.
- **Business Simulator.** Permita simular uma máquina adicional, aumento de preço, orçamento de anúncios ou meta de lucro. Exiba unidades necessárias, horas disponíveis, demanda assumida e impacto de caixa. Alterar cenários não modifica pedidos ou saldos reais.

## 06. Dados, entrega e mudança de edição

- **Pacote.** Um ZIP por edição com o HTML para computador e instruções em inglês, português e espanhol. A primeira tela identifica a edição e a versão.
- **Armazenamento.** Os dados ficam no navegador. Explique como exportar um backup antes de mudar de computador, trocar o arquivo ou limpar os dados. Não há sincronização automática.
- **Moedas.** Cada pedido preserva sua moeda. Filtre relatórios por moeda. Não some dólares e reais diretamente nem recalcule vendas antigas ao alterar a preferência.
- **Limites.** A Basic permite editar os dez projetos existentes. Ao tentar salvar o 11º, ofereça exportar e excluir um projeto ou migrar. A Pro deve bloquear a 6ª impressora ativa sem apagar o histórico de máquinas arquivadas.
- **Migração.** O backup identifica versão, edição, moeda e registros. Aceite importação de uma edição inferior na superior. Antes de substituir dados, valide o arquivo e ofereça backup. Se a edição de destino não comportar os dados, interrompa a importação sem perda silenciosa.
- **Separação comercial.** Gere pacotes distintos e inclua em cada um somente os módulos contratados. Ocultar o menu não basta para separar as funcionalidades.
- **Fora do escopo.** Aplicativos nativos, versão para celular, integração bancária automática, envio remoto à impressora e emissão de documentos fiscais.

## 07. Testes para liberar cada produto

| Edição | Teste | Resultado esperado |
|---|---|---|
| Todas | Abrir sem internet, trocar idioma e tema, salvar e restaurar um backup | Dados e valores preservados, inclusive nomes com acentos |
| Todas | Informar margem de 90% e taxa de 10% | Mensagem de correção. Nenhum preço inválido pode ser salvo. |
| BASIC | Salvar dez projetos e tentar criar mais um | Bloquear apenas a nova inclusão. Os dez anteriores permanecem editáveis. |
| BASIC | Calcular uma peça de custo-base US$ 6, comissão 10% e margem 30% | Preço de US$ 10 e lucro de US$ 3 |
| PRO | Importar G-code sem duração reconhecível | Solicitar duração manual. Não substituir o valor conhecido por zero. |
| PRO | Finalizar duas vezes um pedido de 150 g com 1.000 g iniciais | Saldo final de 850 g e uma única baixa |
| PRO | Cadastrar a 6ª impressora ativa | Bloqueio com indicação do limite e alternativa de arquivamento |
| PREMIUM | Reproduzir a venda a prazo de março e abril | Uma venda, dois recebimentos e saldo final a receber igual a zero |
| PREMIUM | Cancelar depois de consumir 150 g e devolver o pagamento | Consumo preservado, reembolso registrado uma vez |
| PREMIUM | Comparar duas máquinas e simular a compra de uma terceira | Rateios reconciliados com o total e saldos reais intactos |

**Ordem sugerida de desenvolvimento.** Validar o cálculo e o backup comuns, gerar a Basic, estabilizar pedidos e estoque na Pro e então integrar o financeiro na Premium. Verificar cada pacote em um navegador sem dados anteriores antes de publicar o anúncio correspondente.
