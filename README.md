# Ondas de calor e grafos de visibilidade em Fortaleza

Trabalho computacional de Análise de Redes Complexas de Hellen de Andrade Moura. A partir das temperaturas máximas diárias da estação Fortaleza A304 do Instituto Nacional de Meteorologia (INMET), o estudo compara os grafos de visibilidade horizontal (HVG) e natural (NVG). A análise investiga como a regra de visibilidade afeta as conexões entre dias, as centralidades dos vértices e as comunidades. A associação com os indicadores meteorológicos CTX90pct e Excess Heat Factor (EHF) é exploratória.

## Material da entrega final

| Arquivo | Conteúdo |
| --- | --- |
| [Artigo em PDF](artigo/Artigo_Fortaleza_A304_revisao_final.pdf) | Métodos, resultados e interpretação das Partes I–IV e do bônus. |
| [Notebook principal](ondas_de_calor_vg.ipynb) · [Abrir no Colab](https://colab.research.google.com/github/hellnM/Ondas-de-Calor-e-VG/blob/main/ondas_de_calor_vg.ipynb) | Dados horários incorporados, construção das redes e código da análise. |
| [Projeto para Overleaf](artigo/Fortaleza_A304_Overleaf_revisao_final.zip) | Fontes LaTeX, bibliografia, tabelas e figuras. O arquivo principal é `main.tex`. |
| [Suplemento de AUC](artigo/suplemento_auc.csv) | Estimativas por rede, escore e indicador, com número de dias, decis e pares comparáveis. |
| [Figuras do artigo](artigo/figuras/) | Quatro figuras em SVG. As duas matrizes de Spearman da Figura 3 estão em arquivos separados. |

## Recorte e construção dos grafos

O calendário de 2008 a 2021 contém 5.114 dias. A análise principal exige pelo menos 18 leituras horárias válidas por dia, com pelo menos uma entre 12h e 16h no horário de Fortaleza. Esse filtro retém **4.477 datas**, de 01/01/2008 a **08/11/2020**, com lacunas. Cada data retida fornece um vértice nos dois grafos. As coordenadas temporais preservam o intervalo real entre observações. Os indicadores são calculados no calendário completo, em que as lacunas interrompem as sequências de dias.

Os grafos principais usam as máximas observadas, com desempate gaussiano de desvio-padrão de 10⁻⁶ °C e semente 42. O notebook também avalia a sensibilidade a empates, lacunas e período climatológico. Os arquivos históricos em `data/` documentam etapas anteriores, incluindo o protocolo de 5.114 vértices. Para consultar os resultados da entrega, use os arquivos da tabela acima.

## Resultados

| Medida | HVG | NVG |
| --- | ---: | ---: |
| Vértices | 4.477 | 4.477 |
| Arestas | 8.929 | 15.123 |
| Grau máximo | 30 | 119 |
| Caminho mínimo médio (arestas) | 13,64 | 5,64 |
| Diâmetro (arestas) | 33 | 11 |
| Agrupamento local médio | 0,643 | 0,746 |

- **Centralidades e ondas de calor.** CTX90pct identificou 137 dias em 4.477 elegíveis. O EHF identificou 158 em 4.093. Para o grau do HVG e CTX90pct, a área sob a curva ROC (AUC) passou de 0,613 na amostra elegível a 0,385 nos dias dos decis retidos e a 0,311 ao comparar somente pares do mesmo decil de anomalia térmica. Essa última estimativa abrange 30% dos dias elegíveis e descreve a ordenação dos dias na amostra.
- **Comunidades.** Louvain e Clauset–Newman–Moore apresentaram a maior concordância entre algoritmos. Em 30 execuções por método e rede, o índice de Rand ajustado médio entre sementes foi 0,832 para Louvain e 0,561 para propagação assíncrona de rótulos (LPA) no HVG. No NVG, os valores foram 0,820 e 0,430. As 435 comparações de cada conjunto compartilham execuções.
- **Redes sintéticas.** Uma reconfiguração conexa de cada grafo preservou o grau de cada vértice. O caminho mínimo médio caiu para 6,05 no HVG reconfigurado e 4,13 no NVG reconfigurado. A comparação descreve uma realização por rede.

## Como reproduzir

Abra o notebook no Colab e execute as células em ordem, ou instale as dependências de [requirements.txt](requirements.txt) em um ambiente Python e abra o notebook no Jupyter. A rotina decodifica o extrato horário incorporado e verifica sua integridade antes da agregação diária. As primeiras verificações permitem conferir os 4.477 vértices e as contagens de arestas da tabela. As etapas de centralidade, reamostragem e detecção de comunidades podem levar tempo.

A execução grava as tabelas em `resultados/` e as figuras em `figuras/`. Ao final, as versões vetoriais usadas no artigo ficam em `figuras/para_overleaf/`. O notebook também identifica como conferir a série a partir dos arquivos anuais da estação. [Dados históricos do INMET](https://portal.inmet.gov.br/dadoshistoricos/)
