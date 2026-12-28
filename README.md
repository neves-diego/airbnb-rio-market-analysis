# Airbnb Rio | Análise de Mercado de Aluguel por Temporada

**Projeto de portfólio em Análise de Dados**  
**Área:** mercado imobiliário · inteligência de localização · análise exploratória

## Visão geral

Onde estão as oportunidades no mercado de aluguel por temporada do Rio de Janeiro?

Neste projeto, utilizei dados públicos de anúncios do Airbnb para comparar bairros a partir de preço das diárias, disponibilidade anual e avaliações. A proposta foi construir uma leitura exploratória que ajude a organizar informações de mercado e comparar regiões sob diferentes indicadores.

O trabalho também desenvolve um score de referência para ordenar bairros, combinando métricas de retorno estimado, ocupação inferida, avaliações e preço médio.

> **Atenção:** os indicadores de receita, ocupação e ROI são estimativas construídas a partir de disponibilidade e premissas simplificadas. Não representam faturamento efetivo dos anfitriões nem retorno garantido de investimento.

## Problema de negócio

A escolha de uma região para investir em aluguel por temporada não deve considerar apenas o preço anunciado. É importante observar também a disponibilidade dos imóveis, sinais de demanda e diferenças entre bairros.

A análise buscou responder:

- Como os preços anunciados variam entre bairros?
- Quais regiões apresentam maior ocupação inferida pelo modelo?
- Como se comportam a receita anual estimada e o ROI simplificado?
- Quais bairros aparecem no topo de um ranking multicritério?

## Dados e indicadores

A análise parte de uma base pública de anúncios (*listings.csv*) e utiliza quatro campos principais:

- Bairro (*neighbourhood*);
- Preço anunciado (*price*);
- Disponibilidade nos próximos 365 dias (*availability_365*);
- Número de avaliações (*number_of_reviews*).

A partir deles, foram construídos:

| Indicador | Regra utilizada |
|---|---|
| Receita anual estimada | Diária × dias considerados ocupados |
| Ocupação inferida | (365 − dias disponíveis) ÷ 365 |
| ROI simplificado | Receita anual estimada ÷ valor estimado do imóvel |
| Score de investimento | Ranking ponderado de quatro indicadores |

## Principais achados

Na execução registrada no notebook, o ranking destacou bairros como **Leblon, Ipanema, Urca, Copacabana e Botafogo** entre as primeiras posições.

O Leblon aparece no topo do ranking calculado, com diária média de aproximadamente **R$ 539**, receita anual estimada média de **R$ 99,1 mil** e ocupação inferida de **51,55%**.

O resultado não significa que o Leblon seja necessariamente o melhor investimento. Ele indica que, segundo os pesos e as premissas adotadas, o bairro obteve a maior pontuação relativa entre os bairros analisados.

## Como desenvolvi

1. **Coleta:** carreguei a base pública de anúncios no notebook.
2. **Seleção:** mantive as variáveis necessárias à análise de localização, preço, disponibilidade e avaliações.
3. **Tratamento:** converti preços para formato numérico, removi valores inválidos, tratei registros incompletos e apliquei o método IQR para reduzir a influência de preços extremos.
4. **Criação de métricas:** estimei receita anual, ocupação e ROI com premissas explícitas.
5. **Comparação por bairro:** agrupei os anúncios e calculei médias dos indicadores.
6. **Ranking:** construí um score ponderado para ordenar os bairros.
7. **Visualização e exportação:** apresentei os resultados em gráficos e exportei as bases tratadas e o ranking para Excel.

## Critérios do score

O score combina quatro dimensões:

- **40% — ROI estimado:** retorno relativo calculado pelo modelo.
- **30% — Ocupação inferida:** proporção de dias não disponíveis.
- **20% — Avaliações:** volume médio de avaliações como sinal de atividade.
- **10% — Preço médio:** posicionamento de preço dos anúncios.

Os indicadores são transformados em posições percentuais (*rank percentile*) antes da ponderação. Portanto, o score é uma classificação comparativa, não uma taxa de retorno financeiro.

## Ferramentas

- **Python, Pandas e NumPy:** preparação e análise.
- **Matplotlib:** visualização.
- **Jupyter Notebook / Google Colab:** desenvolvimento exploratório.
- **Excel:** exportação das bases tratadas e do ranking.

## Como executar

```bash
git clone https://github.com/neves-diego/airbnb-rio-market-analysis.git
cd airbnb-rio-market-analysis
pip install pandas numpy matplotlib openpyxl
jupyter notebook analise_airbnb_rio.ipynb
```

O notebook solicita o arquivo `listings.csv`, que deve ser obtido na fonte pública utilizada no estudo.

## Limitações e cuidados de interpretação

- A disponibilidade anual é usada como aproximação de ocupação; dias indisponíveis não significam necessariamente dias efetivamente alugados.
- O valor do imóvel é estimado por um multiplicador fixo aplicado à diária, não por avaliação imobiliária.
- O ROI não considera condomínio, manutenção, impostos, limpeza, taxas da plataforma, financiamento ou vacância operacional.
- A análise não modela sazonalidade nem variações mensais.
- O score depende dos pesos definidos e deve ser interpretado como ferramenta exploratória de comparação.
- A base representa anúncios ativos na plataforma no momento da coleta, não todo o mercado imobiliário carioca.

## Conclusão

O projeto transforma dados de anúncios em indicadores comparáveis por bairro e apresenta uma metodologia inicial para apoiar pesquisas de mercado. Seu principal valor está em organizar variáveis dispersas, explicitar as premissas e oferecer uma leitura estruturada — não em substituir uma análise completa de viabilidade financeira.

## Autor

**Diego Neves** · [GitHub](https://github.com/neves-diego) · [LinkedIn](https://www.linkedin.com/in/diegoneves-analistadedados/)
