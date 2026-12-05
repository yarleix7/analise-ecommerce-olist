
# Análise de Dados — E-commerce Brasileiro -Olist

## Sobre o projeto

Este projeto tem como objetivo realizar uma análise exploratória dos dados do marketplace Olist, buscando identificar padrões de vendas, comportamento dos clientes, desempenho dos vendedores e possíveis desafios logísticos.

Através da análise de dados, foram investigados indicadores comerciais e operacionais para compreender melhor o funcionamento do e-commerce e levantar oportunidades de melhoria para o negócio.

## Objetivos da análise

- Avaliar o desempenho das vendas e a receita do e-commerce.
- Calcular o ticket médio por pedido.
- Investigar a taxa de recompra e o comportamento dos clientes.
- Identificar padrões relacionados às categorias de produtos.
- Analisar o desempenho dos vendedores por quantidade de pedidos e receita.
- Investigar diferenças geográficas e temporais nas vendas.
- Avaliar a relação entre a localização dos vendedores e a ocorrência de atrasos nas entregas.

## Ferramentas e tecnologias

- **Python:** linguagem utilizada para desenvolver a análise.
- **Pandas:** limpeza, transformação, agrupamento e análise dos dados.
- **Matplotlib:** construção de visualizações.
- **Seaborn:** criação de gráficos estatísticos e comparativos.
- **Jupyter Notebook:** ambiente de desenvolvimento e documentação da análise.

## Etapas do projeto

1. **Importação e preparação dos dados:** leitura dos arquivos CSV, conversão de datas, seleção de colunas e integração das diferentes tabelas por meio de operações de merge.
2. **Análise de vendas:** cálculo da receita, quantidade de pedidos e ticket médio.
3. **Análise de clientes:** identificação de clientes recorrentes e de compra única, além do cálculo da taxa de recompra.
4. **Investigação de hipóteses:** comparação de categorias, experiência de entrega, valor da primeira compra e localização dos clientes.
5. **Análise temporal:** investigação das vendas por mês, dia da semana e horário.
6. **Análise geográfica:** comparação de receita, volume de pedidos e ticket médio por estado.
7. **Desempenho dos vendedores:** identificação dos vendedores com maior quantidade de pedidos e maior receita.
8. **Análise logística:** investigação da associação entre a localização dos vendedores e a ocorrência de atrasos.

## Principais resultados observados

- A taxa de recompra observada foi de **3,00%**, indicando baixa recorrência de clientes no período analisado.
- São Paulo apresentou aproximadamente **R$ 5,07 milhões em receita** e liderou o volume de pedidos por estado do cliente.
- A Paraíba apresentou o maior ticket médio por pedido entre os estados analisados, com **R$ 217,77**.
- O vendedor com maior quantidade de pedidos não foi o mesmo que apresentou a maior receita.
- Os registros associados a vendedores de outros estados apresentaram uma taxa de atraso de **7,81%**, enquanto os associados a vendedores do mesmo estado apresentaram **4,45%**.
- A diferença na taxa de atraso permaneceu mesmo após a exclusão dos vendedores de São Paulo, indicando que o resultado merece investigação adicional.

## Limitações da análise

- A base utilizada considera pedidos entregues, limitando conclusões sobre pedidos cancelados ou ainda não entregues.
- Algumas análises logísticas foram calculadas por registro de item, e não por pedido único.
- O ticket médio considera o valor dos produtos, sem incluir o frete.
- Algumas comparações são descritivas e não permitem estabelecer relações de causa e efeito.
- A taxa de recompra depende do período de observação disponível para cada cliente.

## Conclusão

O projeto permitiu explorar diferentes dimensões de um marketplace, transformando dados de vendas, clientes, vendedores e entregas em indicadores e visualizações que ajudam a compreender o desempenho do negócio.

A análise também permitiu levantar hipóteses e identificar pontos que merecem investigações mais aprofundadas, reforçando a importância de uma análise cuidadosa e da interpretação correta dos indicadores.

## Status

Projeto de análise exploratória de dados desenvolvido em Python.

**Principais competências aplicadas:** análise exploratória de dados (EDA), manipulação de dados com Pandas, agrupamentos, integração de bases, criação de indicadores, visualização de dados e interpretação de resultados.
