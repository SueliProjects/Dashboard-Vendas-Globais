## Projeto

Dashboard desenvolvido no **Microsoft Power BI** para analisar vendas globais entre 2011 e 2014.

Esse projeto transforma uma base transacional em informações visuais e interativas, permitindo analisar vendas por categoria, país, segmento, período e prioridade de entrega.

---

## Objetivo

Responder às principais perguntas de negócio:

- Qual é o valor total vendido?
- Como as vendas estão distribuídas por categoria?
- Quais subcategorias possuem maior desconto médio?
- Quais países apresentam maior média de vendas?
- Como os resultados variam por país e prioridade de entrega?
- Como os indicadores mudam conforme ano, segmento e país?

---

## Base de dados

A base contém:

- 51.290 registros
- 25.035 pedidos distintos
- 1.590 clientes
- 10.292 produtos
- 147 países
- Período de 2011 a 2014

Principais campos: pedido, data, cliente, segmento, país, produto, categoria, subcategoria, vendas, quantidade, desconto, lucro e prioridade de entrega.

---

## Metodologia

O projeto foi desenvolvido nas seguintes etapas:

1. Entendimento das perguntas de negócio
2. Importação da base no Power BI
3. Validação dos tipos de dados
4. Definição das agregações corretas
5. Construção dos visuais
6. Criação de filtros interativos
7. Organização e validação do dashboard

---

## Indicadores e visuais

<img width="929" height="499" alt="Captura de tela 2026-07-14 132922" src="https://github.com/user-attachments/assets/0ef28612-c625-4199-a178-2c5fd50d15b6" />


O dashboard apresenta:

- **Total de vendas global**
- **Total de registros por categoria**
- **Média de desconto por subcategoria**
- **Média de vendas por país**
- **Total de registros por país e prioridade**

Visuais utilizados:

- Cartão
- Gráfico de pizza
- Barras horizontais
- Barras empilhadas
- Mapa de bolhas
- Segmentações de dados

---

## Filtros interativos

O usuário pode filtrar o dashboard por:

- Ano
- Segmento
- País

Esses filtros atualizam automaticamente todos os visuais da página.

---

## Conceitos aplicados

Durante o projeto, foram praticados:

- Importação e validação de dados
- Soma, média, contagem e contagem distinta
- Escolha adequada de gráficos
- Aplicação de filtros
- Criação de segmentações
- Interatividade entre visuais
- Organização de layout
- Validação das agregações automáticas do Power BI

---

## Observação importante

Um mesmo pedido pode aparecer em várias linhas da base.

Por isso:

- **Contagem** representa o número de registros
- **Contagem distinta** representa o número de pedidos únicos

Essa diferença precisa ser considerada para evitar interpretações erradas.

---

## Tecnologias utilizadas

- Microsoft Power BI Desktop
- Power Query
- Microsoft Excel

---

## Principais aprendizados

Este projeto reforçou que um dashboard profissional precisa:

- Responder perguntas de negócio
- Utilizar cálculos corretos
- Ter visuais fáceis de interpretar
- Permitir exploração dos dados
- Apresentar informações confiáveis

---

## Próximas melhorias

- Criar medidas em DAX
- Adicionar lucro, margem e ticket médio
- Criar uma tabela calendário
- Comparar períodos
- Criar páginas de detalhamento
- Evoluir para um modelo dimensional

---

## Como você pode visualizar

1. Baixe o arquivo `Lab1.pbix`
2. Abra no Power BI Desktop
3. Utilize os filtros para explorar o dashboard
