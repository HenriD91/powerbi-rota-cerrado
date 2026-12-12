# Rota Cerrado Logística | Dashboard em Power BI

## Sobre o projeto

Projeto desenvolvido durante um curso de dashboards em Power BI no **Senai**. A partir de dados fictícios de uma empresa de logística, realizei o **tratamento dos dados** e uma **análise exploratória** para descobrir a causa das reclamações de clientes por atrasos nas entregas.

**Resultado em uma linha:** A queda de pontualidade (de 92% para 88% das entregas no prazo) é explicada pela **VelozNorte**, transportadora que atrasa mais, tem frete caro e passou a receber o maior volume de entregas em 2026.

## Dashboards

### 1. O problema

![Dashboard 1 - A problemática](imagens/01_Problematica.png)

Confirma a reclamação dos clientes: a pontualidade, estável em 2025, piora em 2026 com picos de atraso ao longo dos meses.

### 2. A investigação

![Dashboard 2 - O gargalo](imagens/02_Gargalo.png)

Cruza atrasos, volume e frete por transportadora e região. A VelozNorte se destaca nos três: é a menos pontual, ganhou volume justamente quando a pontualidade caiu e atua na região Norte, a de frete mais caro.

### 3. A conclusão

![Dashboard 3 - A conclusão](imagens/03_Conclusao.png)

A linha de tendência mostra que o problema é progressivo, não pontual. Recomenda-se reduzir o volume enviado à VelozNorte e acompanhar o efeito, considerando uma nova transportadora para o Norte se necessário.

## Ferramentas e técnicas

- **Power BI Desktop**
- **Power Query:** Tratamento e padronização dos dados de dois anos de entregas, com conversão de datas e valores, junção com cadastros de transportadoras e estados, e transformação da tabela de metas.
- **DAX:** Cálculos de medidas diversas como porcentagem e total de entregas no prazo, atingimento de metas, média de atraso em dias, e frete por Kg.
- **Modelagem de dados:** Relacionamento entre tabelas em Modelo Estrela.
- **Visualização:** KPIs, linha de tendência, comparativos por transportadora e região, e formatação condicional.

## Dados

Base **fictícia**, fornecida no curso, com pedidos, prazos, transportadoras, regiões e fretes.

## Autor do projeto

**Henrique Delgado do Amaral e Silva** | [LinkedIn](https://www.linkedin.com/in/henriquedelgadoamaral/) | [Email](mailto:henrique.delgado.amaral@tutanota.com)
