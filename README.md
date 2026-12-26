# Vinicius Santana

**Estudante de Análise e Desenvolvimento de Sistemas na Anhanguera** · Sete Lagoas, MG  
[LinkedIn](https://www.linkedin.com/in/euviniciussantana/) · [Aplicativo Android em testes](https://github.com/eusantanahub/RepublicaBrasil-Release)

Busco estágio ou vaga júnior em tecnologia. Quero seguir carreira em **análise de dados e BI** e também tenho interesse em requisitos, qualidade de software e desenvolvimento.

Minha experiência em operações, atendimento e marketing orienta as perguntas que faço sobre um sistema. O que acontece se uma venda for cancelada? Como evitar que uma compra apareça duas vezes nos gastos do mês?

**Minha participação** é definir regras, experimentar os aplicativos, comparar o resultado com o esperado e pedir ajustes. A IA gera o código. Estou aprendendo programação e ainda preciso desse apoio para implementar as soluções.

## 01 · Balcão ou delivery? Um exercício de análise de vendas

**Estudo guiado com IA** · SQLite · Oito pedidos fictícios · Sem dados de clientes

O canal com maior ticket médio também teve o maior faturamento? Para responder, é preciso excluir os cancelamentos tanto da soma das vendas quanto da contagem de pedidos.

| Canal | Pedidos concluídos | Faturamento | Ticket médio |
| :--- | ---: | ---: | ---: |
| Balcão | 5 | R$ 100,00 | R$ 20,00 |
| Delivery | 2 | R$ 80,00 | R$ 40,00 |

O delivery teve o dobro do ticket médio. O balcão faturou R$ 20 a mais porque concluiu mais pedidos. Incluir o pedido cancelado de R$ 60 inverteria a conclusão sobre o faturamento.

Antes de recomendar uma promoção, eu compararia várias semanas e levantaria os custos e as taxas de cada canal. Esses oito pedidos não permitem concluir qual canal dá mais lucro.

<details>
<summary>Ver consulta reproduzível e conferir o efeito do cancelamento</summary>

A consulta foi gerada com IA para estudo. Para reproduzir, copie o bloco em um editor SQLite. Cada linha representa um pedido e os valores estão em centavos.

```sql
-- Cada linha representa um pedido fictício. Valores em centavos.
WITH pedidos(id, canal, situacao, centavos) AS (
  VALUES
    (1,'Balcão','concluído',1200),
    (2,'Balcão','concluído',1800),
    (3,'Delivery','concluído',3500),
    (4,'Balcão','concluído',2500),
    (5,'Delivery','concluído',4500),
    (6,'Balcão','concluído',1500),
    (7,'Balcão','concluído',3000),
    (8,'Delivery','cancelado',6000)
)
SELECT canal, COUNT(*) AS pedidos_concluidos,
       SUM(centavos)/100.0 AS receita_brl,
       ROUND(AVG(centavos)/100.0,2) AS ticket_medio_brl
FROM pedidos
WHERE situacao = 'concluído'
GROUP BY canal
ORDER BY receita_brl DESC;
```

**Teste de conferência** — altere apenas a situação do pedido 8 para 'concluído'. O delivery passa a ter três pedidos e receita de R$ 140,00. O balcão permanece igual.

</details>

## 02 · Finanças em Dia

**Aplicativo de finanças pessoais** · Requisitos e revisão funcional

Uma pessoa quer acompanhar o que gastou no cartão e o dinheiro que ainda tem na conta. Defini que a compra precisa aparecer nas despesas e na fatura. Para revisar esse fluxo, separo o momento da compra do momento do pagamento.

| Cenário proposto | Resultado esperado |
| :--- | :--- |
| Começar com R$ 500 na conta e comprar R$ 80 no crédito | A conta mantém R$ 500. A despesa e a fatura mostram R$ 80. |
| Pagar a fatura integralmente pela conta | O saldo cai para R$ 420 e a fatura fica quitada. |
| Consultar os gastos do período | O total gasto continua em R$ 80. O pagamento não duplica a compra. |

## 03 · Encomendas de sorveteria

**Formulário de orçamento** · Regras de negócio e casos de teste

Ao definir o fluxo de encomenda, considerei como o atendente recebe a quantidade total, a divisão por sabor e a data do evento. Estes são critérios de aceitação propostos para revisar o pedido antes de enviá-lo.

| Entrada | Comportamento esperado |
| :--- | :--- |
| 100 unidades, com 60 de manga e 30 de coco | Informar que faltam 10 unidades para completar o pedido. |
| 100 unidades, com 60 de manga e 40 de coco | Aceitar a distribuição e mostrar o resumo por sabor. |
| Entrega do carrinho antes do evento | Solicitar correção e permitir a entrega no dia do evento. |

Os cenários acima ilustram o que verificar. O código dos projetos comerciais e os dados de usuários permanecem privados.

## Também em desenvolvimento · República Brasil

[Conhecer o simulador para Android](https://github.com/eusantanahub/RepublicaBrasil-Release)

Participo da definição das regras do jogo e da revisão dos fluxos. Um exemplo é o uso de energia a cada ação. Ao testar, verifico se o custo exibido corresponde ao que foi descontado e se o aplicativo informa quando falta energia.
