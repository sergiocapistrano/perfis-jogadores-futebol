# Perfis de jogadores de futebol: posição oficial ou estrutura contínua?

**Projeto Final — Aprendizado Não-Supervisionado (2026.2)**

> **Integrante:** _Sérgio Capistrano de Miranda Monte Neto_

Este repositório investiga, com métodos de aprendizado não supervisionado, se os jogadores das cinco grandes ligas europeias se agrupam pelas posições oficiais ou por funções táticas reveladas pelas estatísticas de desempenho.

---

## Sumário

- [Problema e pergunta](#problema-e-pergunta)
- [Dataset](#dataset)
- [Representação e pré-processamento](#representação-e-pré-processamento)
- [Métodos comparados](#métodos-comparados)
- [Resultados principais](#resultados-principais)
- [Limitações](#limitações)
- [Como executar](#como-executar)
- [Estrutura do repositório](#estrutura-do-repositório)

---

## Problema e pergunta

No futebol, cada jogador recebe uma posição oficial (defensor, meio-campista, atacante), mas dentro de uma mesma posição existem funções muito diferentes: um zagueiro e um lateral são "defensores", um centroavante e um ponta são "atacantes". A pergunta do projeto é se os dados de desempenho refletem as posições oficiais ou outra organização.

**Pergunta principal**

> Os jogadores das 5 grandes ligas europeias (temporada 2022/23) se agrupam pelas macro-posições oficiais (DF/MF/FW) ou os dados de desempenho mostram uma estrutura mais contínua e híbrida? Que subfunções aparecem dentro de cada posição, e quais jogadores fogem do padrão da posição declarada?

**Subperguntas**

1. Os dados formam grupos bem definidos? Quantos, e com que qualidade?
2. Quanto os grupos coincidem com a posição oficial?
3. As posições oficiais se dividem em subfunções táticas?
4. Os jogadores com posição híbrida ficam entre os grupos?
5. Quais jogadores são atípicos ou ambíguos?
6. A conclusão resiste à semente, aos hiperparâmetros, ao filtro de minutos e à liga?

---

## Dataset

| Item | Descrição |
|---|---|
| **Arquivo** | `data/2022-2023 Football Player Stats.csv` (1,3 MB) |
| **Origem** | [2022-2023 Football Player Stats, no Kaggle](https://www.kaggle.com/datasets/vivovinco/20222023-football-player-stats). Os dados são originalmente do [FBref](https://fbref.com). |
| **Atualização / download** | _4 anos atrás_ / _01/12/2026_ |
| **Cobertura** | Premier League, La Liga, Serie A, Bundesliga e Ligue 1, temporada 2022/23 (**recorte parcial**: até 20 a 23 rodadas, conforme a liga) |
| **Amostras** | 2.689 linhas (um jogador em um time), 98 times |
| **Atributos** | 124 colunas: 8 de identificação, 4 de tempo de jogo e 112 estatísticas numéricas (finalização, passes, criação, defesa, toques por terço do campo, conduções, duelos). 111 das 112 já vêm como taxa por 90 minutos. |
| **Rótulos** | Posição oficial (`Pos`): `DF`, `MF`, `FW`, `GK` e combinações (`MFFW`, `DFMF` etc.), com 25% de posições híbridas. Não há posições detalhadas (lateral, volante, ponta). |
| **Formato** | CSV com separador `;` e codificação `latin-1` |

**Uso dos rótulos:** a posição oficial **não entra no ajuste de nenhum método**. Ela só é usada para colorir gráficos exploratórios (sempre indicado) e na avaliação externa (Parte 7 do notebook).

---

## Representação e pré-processamento

1. **Exclusão dos goleiros** (164), cujo perfil é completamente diferente.
2. **Filtro de 900 minutos jogados**, para evitar taxas instáveis de quem jogou pouco. A amostra final tem **997 jogadores de linha** (778 de posição pura e 219 híbridos).
3. **25 atributos em 7 blocos táticos:**

| Bloco | Atributos |
|---|---|
| Finalização | gols/90, finalizações, distância média das finalizações |
| Construção | passes tentados, precisão de passe, passes progressivos, passes longos |
| Criação | assistências, passes-chave, passes para a área, cruzamentos |
| Condução e drible | conduções progressivas, conduções para a área, dribles tentados |
| Defesa | desarmes, interceptações, bloqueios, cortes, duelos aéreos ganhos, recuperações |
| Contato | faltas cometidas e sofridas |
| Posição em campo | proporção dos toques no terço defensivo, no terço de ataque e na área adversária |

4. **Tratamentos:** gols convertidos em taxa por 90 minutos; distância de finalização igual a 0 (jogador sem finalizações) tratada como ausente e preenchida com a mediana; colunas repetidas e redundantes descartadas.
5. **Padronização** (média 0, desvio 1).
6. **Redução de dimensionalidade:** PCA com **7 componentes** (80% da variância), a representação mais fiel ao espaço original (trustworthiness 0,985). t-SNE e UMAP foram usados só para visualização.

---

## Métodos comparados

Todos os algoritmos foram aplicados à mesma representação (PCA com 7 componentes).

| Família | Método | Escolha de hiperparâmetros |
|---|---|---|
| Centroides | K-means | k de 2 a 10: inércia, silhouette, Davies-Bouldin, Calinski-Harabasz |
| Probabilística | Gaussian Mixture Model | k de 1 a 10, covariância completa e diagonal: BIC e AIC |
| Hierárquica | Ward | dendrograma e métricas internas |
| Densidade | DBSCAN | gráfico de k-distância e grade de `eps` × `min_samples`, avaliada com DBCV |

- **Métricas internas:** silhouette, Davies-Bouldin, Calinski-Harabasz e DBCV (função `validity_index` do pacote `hdbscan`, segundo Moulavi et al., 2014).
- **Avaliação externa:** ARI, NMI, homogeneidade e completude em relação à posição oficial, com um classificador supervisionado só como referência.
- **Sensibilidade:** 20 sementes, variação de k, grade fina do DBSCAN, PCA com 5 componentes, 25 atributos sem PCA, remoção do bloco "Posição em campo", filtros de 450, 675, 900 e 1.125 minutos, e clustering separado por liga.

---

## Resultados principais

### 1. Não há grupos naturalmente separados: a estrutura é contínua

- O melhor silhouette é **0,33** (K-means com k=2), e o da partição principal (k=4) é **0,26**, o que indica estrutura fraca.
- O BIC do GMM escolhe **k=4** (em 10 de 10 sementes).
- O DBSCAN não encontra grupos separados por regiões vazias: DBCV negativo ou perto de zero (máximo de 0,18), e em **61 de 90 combinações** de `eps` e `min_samples` ele forma um único grupo.
- O resultado se mantém em todas as variações da análise de sensibilidade.

### 2. Os perfis encontrados são funcionais, não posicionais

O K-means com k=4 encontra quatro perfis com leitura tática clara:

| Perfil | n | O que o distingue | Exemplos (mais próximos do centro) |
|---|---|---|---|
| **Zagueiros** | 252 | 49% dos toques no terço defensivo, cortes, duelos aéreos, passes longos | Lucas Perrin, Jhon Lucumí, José María Giménez |
| **Construção e marcação** | 425 | desarmes, recuperações, passes progressivos | Marc Roca, Ridle Baku, Saša Lukić |
| **Criação e condução de bola** | 184 | conduções, dribles, cruzamentos, passes-chave | Jonathan Bamba, Daniel Podence, Eberechi Eze |
| **Centroavantes** | 136 | toques na área, gols, finalizações; pouca participação no jogo | Tammy Abraham, Gaëtan Laborde, Dominic Solanke |

Com k=6 aparecem subfunções: **zagueiros, volantes, alas cruzadores, meias intermediários, pontas dribladores e centroavantes**.

### 3. Os perfis cortam as posições oficiais

- Concordância moderada com a posição: **ARI 0,34** e **NMI 0,44** (K-means, k=4).
- Mas a posição está nos dados: um classificador supervisionado acerta **95,5%** das posições puras. As posições ocupam regiões contíguas de um contínuo, e os métodos não supervisionados o cortam por funções.
- **DF** se divide entre zagueiros (60%) e um perfil de construção compartilhado com os meias (38%), onde estão os laterais.
- **FW** se divide entre centroavantes (73%) e jogadores de criação e condução de bola (27%).
- Os **zagueiros** são o perfil mais distinto: 94% são DF, aparecem como uma ilha no t-SNE e no UMAP e quase não têm ruído no DBSCAN (3%).

### 4. Casos de fronteira

- **Híbridos:** os híbridos oficiais ficam mais nas fronteiras entre perfis, mas **104 jogadores com posição pura também são ambíguos** (híbridos funcionais).
- **Atípicos:** os jogadores mais isolados são as estrelas da temporada, como Messi, Vinícius Júnior, Neymar, De Bruyne, Mbappé e Haaland.
- **Fora do padrão da posição** (4% da amostra): sobretudo laterais e alas ofensivos com perfil de criação e condução de bola, como João Cancelo, Alphonso Davies, Theo Hernández, Achraf Hakimi e Federico Dimarco.
- **Robustez:** os quatro perfis se mantêm mesmo sem os atributos de posição em campo (ARI 0,88 com a partição original), ou seja, vêm das ações dos jogadores.

### Conclusão

As posições oficiais descrevem bem onde o jogador costuma estar, mas não o que ele faz. Os dados formam um contínuo dos zagueiros aos centroavantes, e os perfis que surgem dele são funcionais: o zagueiro se separa do lateral, o lateral se aproxima do meia, e o atacante se divide entre quem joga na área e quem joga pelo lado.

---

## Limitações

- **Recorte parcial da temporada** (20 a 23 rodadas).
- **Rótulo grosseiro:** só DF, MF e FW, sem posições detalhadas.
- **Cruzamentos incluem escanteios** na fonte (correlação de 0,82 com cobranças de escanteio), o que mistura alas e cobradores de bola parada.
- **Efeito do estilo do time** não controlado.
- **Dados agregados** por temporada, sem contexto espacial ou temporal.
- **Uma única temporada.**

Detalhes e trabalhos futuros estão na Parte 9 do notebook.

---

## Como executar

O notebook encontra os dados sozinho: usa o CSV da pasta `data/` (ou da pasta atual) se ele existir e, se não existir, baixa o dataset do Kaggle com o `kagglehub`.

### No Google Colab (recomendado)

1. Abra o notebook no Colab: [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sergiocapistrano/perfis-jogadores-futebol/blob/main/AMNS_Projeto_Futebol_22_23(1).ipynb) (ou **Arquivo → Abrir notebook → GitHub** e cole a URL deste repositório).
2. Execute **Ambiente de execução → Executar tudo**. As células de instalação do `umap-learn` e do `hdbscan` rodam no caminho; se o Colab pedir para reiniciar a sessão, reinicie e execute tudo de novo.
3. A execução completa leva alguns minutos, sobretudo as células da análise de sensibilidade (Parte 6).

### Localmente

Requer Python 3.10 ou superior.

```bash
git clone _[URL do repositório]_
cd _[nome do repositório]_
python -m venv .venv
source .venv/bin/activate        # no Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

As linhas `!pip install` do notebook funcionam no Colab; localmente, as dependências já vêm do `requirements.txt`.

**Dependências** (`requirements.txt`):

```
numpy
pandas
scipy
scikit-learn
matplotlib
seaborn
umap-learn
hdbscan
kagglehub
notebook
```

Os resultados são reprodutíveis com a semente fixa (`SEED = 42`); pequenas diferenças podem aparecer entre versões das bibliotecas, principalmente na ordem dos grupos e no t-SNE.

---

## Estrutura do repositório

```
.
├── README.md
├── requirements.txt
├── AMNS_Projeto_Futebol_22_23.ipynb     # notebook completo (relatório técnico executável)
├── slides.pdf                           # slides da apresentação
└── data/
    ├── 2022-2023 Football Player Stats.csv   # dados brutos (Kaggle / FBref)
    └── players_analytic_2022_23.csv          # tabela analítica gerada na Parte 2
```

### Organização do notebook

| Parte | Conteúdo |
|---|---|
| 0 | Configuração (semente, parâmetros, localização dos dados) |
| 1 | Dados: origem, colunas, rótulos, cobertura e qualidade |
| 2 | Pré-processamento: filtros, atributos, rótulos separados e escala |
| 3 | Análise exploratória: distribuições, correlações, perfis por posição e PCA inicial |
| 4 | Redução de dimensionalidade: PCA, UMAP e t-SNE |
| 5 | Clustering: K-means, GMM, Ward e DBSCAN |
| 6 | Sensibilidade: sementes, hiperparâmetros, representação, minutos e liga |
| 7 | Avaliação externa com a posição oficial |
| 8 | Interpretação dos perfis, ambíguos, ruído e jogadores fora do padrão |
| 9 | Conclusões, limitações e trabalhos futuros |
