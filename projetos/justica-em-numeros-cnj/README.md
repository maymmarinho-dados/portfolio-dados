# Justiça em Números — fluxo processual do Poder Judiciário

**Dashboard em Power BI com dados públicos do CNJ, mostrando como o Judiciário brasileiro reduziu o acervo de processos entre 2020 e 2025, mesmo recebendo mais casos novos.**

![Visão nacional do 1º grau](power-bi/pagina-1-visao-nacional.png)

## Principais achados

Os dados vão de 2020 a 2025, período em que a base cobre os 7 ramos da Justiça. Os achados 1 a 3 são do 1º grau.

1. **A taxa de congestionamento caiu 11,1 pontos percentuais**, de 80,5% em 2020 para 69,4% em 2025. Em 2020, 8 de cada 10 processos ficavam sem solução no ano; em 2025, foram 7.
2. **O acervo diminuiu, mesmo com mais demanda.** Os casos novos cresceram 38% (de 15,8 para 21,8 milhões), e os processos pendentes caíram 11,8% (de 66,0 para 58,2 milhões). Isso aconteceu porque, desde 2022, os tribunais baixam mais processos do que recebem: o Índice de Atendimento à Demanda (IAD) ficou entre 101% e 123%.
3. **A diferença entre os tribunais estaduais é grande.** Em 2025, a taxa de congestionamento do 1º grau variou de 53,5% (TJRR) a 79,0% (TJES), uma distância de 25,5 pontos.
4. **No 2º grau, a taxa caiu, mas o acervo cresceu.** O congestionamento passou de 53,3% para 46,3%, enquanto os processos pendentes aumentaram 19% (de 4,1 para 4,9 milhões). Desde 2022, o 2º grau recebe mais processos do que baixa, com IAD em torno de 97%.
5. **Os Juizados Especiais tiveram a maior alta de demanda.** Os casos novos cresceram 73% (de 6,2 para 10,7 milhões), e o congestionamento caiu de 60,5% para 46,5%.

![Comparação entre tribunais estaduais](power-bi/pagina-2-comparacao-estadual.png)

![2º grau e Juizados Especiais](power-bi/pagina-3-2grau-juizados.png)

## Pergunta de negócio

Como o fluxo de processos do Judiciário evoluiu nos últimos anos, e como os tribunais estaduais se comparam em congestionamento e atendimento à demanda?

## O que eu fiz

- **Preparação dos dados:**
  - Selecionei 15 indicadores de fluxo processual no arquivo oficial do CNJ (junho de 2026, ano-base 2025).
  - Tratei os valores ausentes como nulos, nunca como zero.
  - Separei as linhas consolidadas por ramo das linhas de cada tribunal, para não somar nada em dobro.
- **Validação:**
  - A chave `ano + justiça + tribunal + órgão` não tem duplicidades.
  - Os totais consolidados de casos novos, pendentes e baixados coincidem com a soma dos tribunais em 211 comparações.
  - As fórmulas do IAD e da taxa de congestionamento reproduzem as taxas publicadas pelo CNJ.
- **Modelagem e DAX:**
  - As taxas são recalculadas a partir dos volumes somados. Calcular a média das taxas dos tribunais daria um resultado incorreto.
  - A variação em relação ao ano anterior é calculada com `CALCULATE`, e o `DIVIDE` protege contra divisão por zero.
- **Visualização:** o relatório tem três páginas, ligadas pelo mesmo filtro de ano:
  - **Visão nacional:** cartões com comparação ao ano anterior, evolução de 2020 a 2025 e acervo por ramo da Justiça;
  - **Comparação estadual:** ranking dos 27 tribunais de justiça e gráfico de dispersão entre atendimento à demanda e congestionamento;
  - **2º grau e Juizados Especiais:** cartões por instância e evolução do congestionamento e do atendimento à demanda, com o 1º grau como referência.

## Como interpretar

- **IAD** = processos baixados ÷ casos novos. Acima de 100%, o tribunal baixou mais processos do que recebeu no ano.
- **Taxa de congestionamento** = pendentes ÷ (pendentes + baixados). Quanto menor, melhor.
- **Limites da comparação:**
  - O ranking é descritivo. Diferenças de porte, de competência e de metodologia afetam a comparação entre tribunais.
  - As variações mostram o que aconteceu, não por que aconteceu.

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| [`power-bi/justica-em-numeros-fluxo-processual.pbix`](power-bi/) | Relatório Power BI |
| [`power-bi/dados_fluxo_cnj_powerbi.csv`](power-bi/dados_fluxo_cnj_powerbi.csv) | Base tratada (1.595 linhas, 2009–2025) |
| [`power-bi/criar-todas-as-medidas.dax`](power-bi/criar-todas-as-medidas.dax) | Medidas DAX do relatório (volumes, IAD e taxa de congestionamento) |
| [`power-bi/medidas-comparacao-ano-anterior.dax`](power-bi/medidas-comparacao-ano-anterior.dax) | Medidas DAX de comparação com o ano anterior (1º grau) |
| [`power-bi/medidas-pagina-3.dax`](power-bi/medidas-pagina-3.dax) | Medidas DAX de comparação com o ano anterior (2º grau e Juizados) |
| [`power-bi/consulta_power_query.m`](power-bi/consulta_power_query.m) | Consulta Power Query com tipos e localidade |
| [`docs/dicionario-de-dados.md`](docs/dicionario-de-dados.md) | Dicionário de dados |
| [`docs/catalogo-indicadores.md`](docs/catalogo-indicadores.md) | Catálogo dos 1.305 indicadores do CNJ |
| [`power-bi/README.md`](power-bi/README.md) | Detalhes técnicos da preparação e das validações |

**Material de apoio:**
- A pasta `sql/` traz consultas exploratórias para a mesma base no Google BigQuery, ainda em validação.
- Os scripts Python em `power-bi/` baixam o arquivo do CNJ e repetem os testes de validação.

## Ferramentas

`Power BI` · `DAX` · `Power Query` · `Excel` · `SQL` · `dados públicos`

## Fonte

- [CNJ — Justiça em Números](https://www.cnj.jus.br/pesquisas-judiciarias/justica-em-numeros/)
- [Base de dados do Justiça em Números — CNJ](https://www.cnj.jus.br/pesquisas-judiciarias/justica-em-numeros/base-de-dados/)
- [Glossário dos Indicadores de Desempenho — CNJ](https://www.cnj.jus.br/wp-content/uploads/2026/02/glossario-indicadores-desempenho-13-02-2026.pdf)

---

Mayara Duarte · [LinkedIn](https://www.linkedin.com/in/mayarammduarte/)
