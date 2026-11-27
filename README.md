# Data Science

Projetos de ciência de dados em Python. O principal, e por enquanto o único, investiga o que explica o preço das casas à venda em São Paulo, cruzando anúncios imobiliários com o Censo do IBGE. Este README apresenta a pergunta e os resultados, explica de onde sai cada número e mostra como rodar a análise de novo.

## Índice

- [O que explica o preço dos imóveis à venda em São Paulo?](#o-que-explica-o-preço-dos-imóveis-à-venda-em-são-paulo)
  - [Principais resultados](#principais-resultados)
  - [Como a análise foi feita](#como-a-análise-foi-feita)
  - [Comparação de modelos](#comparação-de-modelos)
  - [O que mais pesa no preço](#o-que-mais-pesa-no-preço)
  - [Limitações](#limitações)
  - [Técnicas e bases de dados](#técnicas-e-bases-de-dados)
- [Como o projeto começou](#como-o-projeto-começou)
- [Como executar](#como-executar)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Licença](#licença)

## O que explica o preço dos imóveis à venda em São Paulo?

**[Notebook completo](imoveis-sp/analise_precos_imoveis_sp.ipynb)**, com o código, as tabelas e os gráficos.

O projeto começou na Imersão Dados da Alura (veja [como o projeto começou](#como-o-projeto-começou)). No curso, anúncios de casas à venda em São Paulo foram limpos e geolocalizados. Cada anúncio foi localizado no seu setor censitário, a menor área para a qual o IBGE divulga os dados do Censo, e recebeu os dados desse setor. Um deles é a renda média mensal dos responsáveis pelos domicílios, que chamo aqui de **renda do setor**. O curso terminou numa regressão linear do preço pela metragem que explicava só 13% da variação dos preços (R² de 0,13). Aqui eu retomo essa base para responder à pergunta com mais cuidado: reviso a qualidade dos dados, faço um mapa de preços por distrito, comparo modelos com validação cruzada e meço o que mais pesa no preço.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="imoveis-sp/img/mapa_preco_m2_distrito_escuro.png">
  <img alt="Mapa de São Paulo por distrito, colorido pela mediana do preço anunciado por m². Os distritos mais caros, de R$ 6.500 a R$ 15.000 por m², ficam no centro-oeste e no centro-sul (Jardim Paulista, Pinheiros, Moema, Itaim Bibi). Os mais baratos ficam na zona leste (São Mateus, R$ 2.857 por m²). Boa parte das zonas norte, leste e do extremo sul aparece em cinza, por ter menos de 10 anúncios." src="imoveis-sp/img/mapa_preco_m2_distrito_claro.png">
</picture>

O mapa pinta cada distrito pela mediana do preço por m² dos anúncios que caem nele. As cinco faixas de cor têm o mesmo número de distritos. Distritos com menos de 10 anúncios ficam em cinza, porque a mediana de tão poucos imóveis não é confiável. Com essa regra, 56 dos 96 distritos da cidade ganham cor.

Fonte: seção 4 do notebook. Os 4.048 anúncios que sobram depois da limpeza (veja [Como a análise foi feita](#como-a-análise-foi-feita)) são agrupados pelo distrito do seu setor censitário, usando a malha de setores do IBGE. O valor de cada distrito é a mediana de preço anunciado ÷ metragem.

### Principais resultados

- **A qualidade dos dados pesava mais do que a escolha do modelo.** A base tinha 2.489 anúncios repetidos em 1.235 grupos: mesma rua, bairro, quartos, banheiros, vagas e preço. Em 97% desses grupos, a metragem de uma cópia para a outra muda exatamente 5 m². A base também tinha um sítio de 37.000 m², que é a área de um terreno rural e não de uma casa. Só esse sítio derrubava o R² do modelo do curso de 0,42 para 0,13. As duas medidas usam a mesma divisão de treino e teste da aula 05, com 25% dos anúncios para teste e semente 54 (seções 2.1 e 5 do notebook).
- **O m² do distrito mais caro custa 5,25 vezes o do mais barato.** A mediana do preço por m² vai de R$ 2.857 em São Mateus, na zona leste, a R$ 15.000 no Jardim Paulista. A razão é R$ 15.000 ÷ R$ 2.857,14 = 5,25, entre os 56 distritos com 10 ou mais anúncios (seção 4 do notebook).
- **Em metade dos imóveis, o melhor modelo erra menos de 20,4% do preço.** É um modelo de árvores de decisão (gradient boosting) que usa latitude e longitude, além de metragem, quartos, banheiros, vagas e renda do setor. A regressão do curso, avaliada da mesma forma, erra menos de 37,6% em metade dos imóveis. Os dois valores vêm da validação cruzada descrita em [Comparação de modelos](#comparação-de-modelos).
- **Metragem, localização e renda do setor são o que mais pesa nas previsões.** Embaralhar a metragem piora o erro do melhor modelo em 21,7 pontos percentuais, a localização em 14,7 e a renda do setor em 7,5. Quartos, banheiros e vagas ficam abaixo de 2 pontos: acrescentam pouco quando as outras três já estão no modelo. O método está em [O que mais pesa no preço](#o-que-mais-pesa-no-preço).

### Como a análise foi feita

```mermaid
flowchart TD
    A["Anúncios (Kaggle)"] --> D[Aulas 01 a 04 do curso]
    B[Endereços com latitude e longitude] --> D
    C["Censo 2010 do IBGE: setores e renda"] --> D
    D --> E["dados_vendas_censo.csv: 5.605 anúncios"]
    E --> F["Limpeza da aula 05: 5.303"]
    F --> G["Sem o sítio de 37.000 m²: 5.302"]
    G --> H["Sem duplicatas: 4.048"]
    F --> L[Reta do curso com e sem o sítio]
    G --> L
    H --> I[Mapa por distrito]
    H --> J[Validação cruzada de 5 modelos]
    H --> K[Importância por permutação]
```

Leia o diagrama de cima para baixo. As três bases do topo foram cruzadas nas aulas do curso e viraram uma tabela só. Cada caixa do meio é um filtro, com o número de anúncios que sobra depois dele. As caixas de baixo são as análises: a reta do curso compara a base antes e depois de tirar o sítio, e as outras três usam a base final.

Os filtros, na ordem em que são aplicados:

| Etapa | O que sai | Anúncios que ficam |
| --- | --- | --- |
| Base cruzada do curso ([dados_vendas_censo.csv](Imersão%20ALURA/05/dados_vendas_censo.csv)) | nada | 5.605 |
| Limpeza da aula 05 | linhas com valores em falta e preços acima de R$ 30 milhões ou abaixo de R$ 100 mil | 5.303 |
| Sem o sítio | o único anúncio com mais de 5.000 m² (37.000 m² por R$ 2,9 milhões, ou R$ 78 por m²) | 5.302 |
| Sem duplicatas | as cópias de cada grupo repetido, ficando só a primeira | 4.048 |

Fonte: seção 2 do notebook, que conta as linhas depois de cada filtro.

A última etapa bate com a contagem de duplicatas: os 2.489 anúncios repetidos formam 1.235 grupos, então saem 2.489 − 1.235 = 1.254 cópias, e 5.302 − 1.254 = 4.048. Tirar as cópias importa para a avaliação. Se uma cópia fica no treino e a outra no teste, o modelo "acerta" um imóvel que já viu, e o erro medido fica menor do que o real.

### Comparação de modelos

Comparei cinco modelos, do mais simples ao mais completo, na base de 4.048 anúncios. Todos passam pela mesma validação cruzada em 5 partes (`KFold(5, shuffle=True, random_state=54)`): cada anúncio fica 4 vezes no treino e 1 vez no teste, e cada métrica é a média das 5 rodadas. Dois modelos aprendem o logaritmo do preço, a regressão em log e o modelo de árvores. Neles, a previsão volta para reais antes do cálculo das métricas:

- **Erro percentual mediano** = mediana de |previsto − real| ÷ real. Em metade dos imóveis, o erro fica abaixo desse percentual. É a métrica principal porque é fácil de interpretar e os imóveis de dezenas de milhões não a dominam.
- **Erro médio absoluto** = média de |previsto − real|, em reais.
- **R²** = quanto da variação do preço o modelo explica (1 = tudo, 0 = o mesmo que prever a média).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="imoveis-sp/img/comparacao_modelos_escuro.png">
  <img alt="Barras horizontais com o erro percentual mediano de cada modelo na validação cruzada: referência (prevê sempre a média) 76,9%, R² 0,00; regressão do curso só com a metragem 37,6%, R² 0,50; regressão com 5 variáveis 37,0%, R² 0,51; regressão em log 27,7%, R² 0,46; árvores com localização 20,4%, R² 0,73." src="imoveis-sp/img/comparacao_modelos_claro.png">
</picture>

O gráfico mostra o erro percentual mediano e o R² de cada modelo. A tabela repete esses valores e acrescenta o erro médio absoluto.

| Modelo | Erro percentual mediano | Erro médio absoluto | R² |
| --- | --- | --- | --- |
| Referência: prevê sempre a média | 76,9% | R$ 1,98 mi | 0,00 |
| Curso: regressão linear só com a metragem | 37,6% | R$ 1,20 mi | 0,50 |
| Regressão com metragem, quartos, banheiros, vagas e renda do setor | 37,0% | R$ 1,18 mi | 0,51 |
| A mesma regressão, com log no preço, na metragem e na renda | 27,7% | R$ 1,08 mi | 0,46 |
| **Árvores (gradient boosting): as mesmas 5 variáveis + latitude e longitude** | **20,4%** | **R$ 0,76 mi** | **0,73** |

Fonte: seção 6 do notebook. São as métricas da função `cross_validate`, do scikit-learn, com a média das 5 partes.

No notebook, cada métrica também traz o desvio-padrão entre as 5 partes. No melhor modelo, o erro é de 20,4% ± 1,0 e o R², de 0,73 ± 0,03. Na regressão do curso, o erro é de 37,6% ± 1,8, então a diferença entre os dois modelos fica bem acima da variação entre as partes.

Para medir o efeito das duplicatas, repeti a validação cruzada do melhor modelo na base que ainda as tinha (5.302 anúncios). O erro cairia para 18,4% e o R² subiria para 0,79, uma melhora que não existe de verdade (seção 6.1 do notebook).

### O que mais pesa no preço

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="imoveis-sp/img/importancia_variaveis_escuro.png">
  <img alt="Barras horizontais com quanto o erro percentual mediano do melhor modelo piora ao embaralhar cada variável: metragem +21,7 pontos percentuais, localização +14,7, renda do setor +7,5, vagas +1,8, banheiros +1,5, quartos +0,5." src="imoveis-sp/img/importancia_variaveis_claro.png">
</picture>

O gráfico mostra a importância por permutação de cada variável no melhor modelo. Treinei o modelo com 75% dos anúncios e, nos 25% restantes, embaralhei uma variável de cada vez. Se o modelo depende de uma variável, o erro sobe quando ela perde a relação com o preço. Cada barra é o aumento médio do erro percentual mediano em 20 embaralhamentos, em pontos percentuais. Latitude e longitude são embaralhadas juntas, como uma variável só (a localização).

Antes de embaralhar, o modelo erra 22,0% nessa divisão. O valor é diferente dos 20,4% da validação cruzada porque vem de uma única divisão de treino e teste, e não da média de cinco partes.

Fonte: seção 7 do notebook, com a divisão de treino e teste feita pela mesma semente (54) da aula 05.

### Limitações

- **Preço de anúncio, não de venda.** O valor negociado costuma ser menor, e a diferença pode variar por região.
- **Censo de 2010.** Os dados do IBGE descrevem os setores mais de uma década antes dos anúncios.
- **Geolocalização pelo nome da rua.** Na aula 04, cada anúncio recebeu as coordenadas de uma rua com o mesmo nome, sem conferir o bairro, e ruas homônimas levaram alguns anúncios ao distrito errado. No distrito de São Rafael, no extremo leste, há anúncios cuja coluna `Bairro` diz Mooca ou Jardim Petrópolis, a dezenas de quilômetros dali (seção 4.1 do notebook).
- **Amostra concentrada.** Os 10 distritos com mais anúncios, todos nas zonas sul e oeste, somam 51% da base (seção 4 do notebook). Boa parte das zonas leste e norte e do extremo sul tem menos de 10 anúncios por distrito.
- **Informações que faltam.** Os anúncios não dizem a idade do imóvel, o estado de conservação, o padrão de acabamento nem se a metragem é de área construída ou de terreno. Provavelmente é aí que está boa parte dos cerca de 20% de erro que sobram.

### Técnicas e bases de dados

**Técnicas:** pandas, GeoPandas (leitura filtrada de shapefile, `dissolve`, reprojeção para SIRGAS 2000 / UTM 23S, mapa coroplético), scikit-learn (`cross_validate`, `KFold`, `TransformedTargetRegressor`, `ColumnTransformer`, `HistGradientBoostingRegressor`, métrica própria com `make_scorer`, importância por permutação) e Matplotlib.

**Bases de dados:**

- Anúncios: [House Price Data of São Paulo (Kaggle)](https://www.kaggle.com/datasets/kaggleshashankk/house-price-data-of-sao-paulo).
- Censo Demográfico 2010 do IBGE: dados agregados por setor censitário e malha de setores de SP.
- A base cruzada que saiu do curso é a [dados_vendas_censo.csv](Imersão%20ALURA/05/dados_vendas_censo.csv), e a malha de setores está em [sp_setores_consitarios/](Imersão%20ALURA/04/sp_setores_consitarios/).

## Como o projeto começou

A base foi construída ao longo das cinco aulas da [Imersão Dados da Alura](Imersão%20ALURA/). Os scripts das aulas são exportações do Google Colab e ficam no repositório como registro do curso, sem alterações.

| Aula | Tema | O que foi feito | Técnicas e bibliotecas |
| --- | --- | --- | --- |
| [01](Imersão%20ALURA/01/pandas_01.py) | Primeiros passos com pandas | Leitura da base de anúncios, filtros por bairro, médias e contagens, gráfico dos bairros com mais anúncios | `pandas`: `read_csv`, máscaras booleanas, `value_counts`, `plot.bar` |
| [02](Imersão%20ALURA/02/02.py) | Limpeza e distribuição de preços | O texto do preço (`"R$ 7.000.000"`) é separado em moeda, valor e tipo de anúncio; os aluguéis são descartados; o valor vira número; distribuição dos preços em histograma | `str.split(expand=True)`, `astype`, `describe`, `seaborn.histplot` |
| [03](Imersão%20ALURA/03/03.py) | Preço por m² e comparação entre bairros | Cálculo do valor do m², agrupamento por bairro e comparação dos 10 bairros com mais anúncios | `groupby`, `query`, `seaborn.barplot`, `boxplot` |
| [04](Imersão%20ALURA/04/04.py) | Dados geoespaciais e Censo IBGE | Os endereços dos anúncios ganham latitude e longitude; cada imóvel é localizado no seu setor censitário (ponto dentro de polígono); os dados socioeconômicos do Censo são acrescentados | `merge`, regex com `str.extract`, `geopandas`, `shapely` (`Point`, `Polygon`) |
| [05](Imersão%20ALURA/05/05.py) | Correlação e machine learning | Remoção de outliers de preço, mapa de calor das correlações entre as variáveis e regressão linear do preço em função da metragem | `numpy`, `seaborn.heatmap`, `scikit-learn` (`LinearRegression`, `train_test_split`, `mean_absolute_error`) |

Cada aula tem também um arquivo `.txt` com links de referência do curso (documentação, artigos e dicionário de dados do IBGE).

## Como executar

O notebook está salvo com todas as saídas, então dá para lê-lo direto no GitHub, sem instalar nada. Para executá-lo de novo, você precisa de Python 3 (testado com o 3.14) e das bibliotecas do [requirements.txt](requirements.txt), que traz as versões testadas em comentário.

1. Na raiz do repositório, instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

2. Ainda na raiz, execute o notebook. O comando roda todas as células e grava as novas saídas no próprio arquivo:

   ```bash
   python -m jupyter nbconvert --to notebook --execute --inplace imoveis-sp/analise_precos_imoveis_sp.ipynb
   ```

   No computador em que foi testada, a execução levou cerca de 40 segundos e terminou com uma linha que começa com `[NbConvertApp] Writing` e cita o arquivo do notebook. No Windows, podem aparecer no meio da saída avisos do `zmq` e do `IPKernelApp`; eles não indicam erro.

O notebook lê os dados das pastas do curso por caminhos relativos à pasta `imoveis-sp/`. O `nbconvert`, o Jupyter e o VS Code já iniciam o notebook nessa pasta, então não é preciso mudar de diretório. Se aparecer o erro `Execute o notebook a partir da pasta imoveis-sp/`, o notebook foi iniciado em outra pasta.

**Como verificar se deu certo:** os gráficos em [imoveis-sp/img/](imoveis-sp/img/) são gerados de novo, cada um em versão clara e escura. Todos os sorteios usam a semente 54, então os números saem iguais aos deste README. Na tabela da seção 6 do notebook, por exemplo, a linha "Árvores + localização" deve mostrar `20,4% ± 1,0` de erro percentual mediano e `0,73 ± 0,03` de R².

Os scripts das aulas não rodam sem ajustes:

- As aulas 04 e 05 leem arquivos de um caminho do Google Drive (`/content/drive/MyDrive/...`). As aulas 01 a 03 baixam a base de anúncios de um link do GitHub Gist e precisam só de internet.
- A aula 04 tem uma linha `!pip install geopandas`, que só funciona no Colab, e depende de `enderecos.csv` e `dados_geo.csv`, que não estão no repositório. O link da pasta com esses arquivos está em [materiais.txt](Imersão%20ALURA/04/materiais.txt).
- O código foi escrito para o pandas 1.x. No pandas 2 ou mais novo, `groupby().mean()` (aula 03) e `.corr()` (aula 05) precisam de `numeric_only=True`.
- Como eram células de notebook, as expressões soltas não imprimem nada quando o script roda com `python`.

## Estrutura do repositório

```text
data-science/
├── imoveis-sp/                       # o projeto
│   ├── analise_precos_imoveis_sp.ipynb
│   └── img/                          # gráficos usados neste README (tema claro e escuro)
├── Imersão ALURA/                    # Imersão Dados da Alura (registro do curso)
│   ├── 01/ … 05/                     # uma pasta por aula: script .py, dados e links de referência
│   ├── 04/sp_setores_consitarios/    # malha de setores censitários, usada no mapa
│   ├── 05/dados_vendas_censo.csv     # base cruzada, entrada do notebook
│   └── .idea/                        # configuração do projeto no PyCharm
├── requirements.txt
├── LICENSE
└── README.md
```

## Licença

[MIT](LICENSE)
