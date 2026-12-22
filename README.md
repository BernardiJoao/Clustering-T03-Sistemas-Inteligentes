# Agrupamento de Vítimas para Priorização de Resgate (T03)

Agrupamento de 410 vítimas em um mapa de acidente com **K-Means**, considerando a posição de cada uma e sua probabilidade de sobrevivência. Os grupos servem de base para distribuir o trabalho entre cinco socorristas. Projeto desenvolvido para a disciplina de Sistemas Inteligentes (UTFPR).

## Como funciona

1. O classificador (T01) prevê a triagem (`tri`) e o regressor (T02) prevê a probabilidade de sobrevivência (`sobr`) de cada vítima.
2. A posição (`x_rel`, `y_rel`) e o `sobr` são normalizados com Min-Max.
3. O K-Means (K = 7, `n_init=50`, semente 42) forma os grupos.
4. O script salva a lista de vítimas de cada grupo e gera os gráficos.

A triagem não entra no agrupamento. Ela é usada nos gráficos e na ordem de resgate proposta.

## Análises realizadas

### Agrupamento apenas por posição (x, y)

Com K de 2 a 12, o método do cotovelo aponta **K = 4**, e a maior silhueta ocorre em **K = 5** (0,479).

### K-Means com (x, y, sobr)

| K     | SSE   | Silhueta  |
|-------|-------|-----------|
| 5     | 36,66 | 0,335     |
| **7** | 24,51 | **0,366** |
| 10    | 18,00 | 0,360     |

K = 7 foi escolhido por ter a maior silhueta entre as três parametrizações. K = 8 obteve um valor quase igual (0,369), com um grupo a mais.

### Comparação com DBSCAN

O DBSCAN deixou de 29% a 45% das vítimas como ruído e formou de 17 a 35 grupos pequenos. Como todas as vítimas precisam pertencer a um grupo, o K-Means foi adotado.

## Resultado

| Grupo | Vítimas | Perfil |
|:-----:|:-------:|--------|
| 1     | 69      | Grave  |
| 2     | 58      | Leve   |
| 3     | 51      | Leve   |
| 4     | 43      | Grave  |
| 5     | 78      | Leve   |
| 6     | 62      | Leve   |
| 7     | 49      | Grave  |

Os grupos graves contêm apenas vítimas vermelhas e pretas (`sobr` médio de 0,32 a 0,34). Nos leves, predominam verdes e amarelas (`sobr` médio de 0,80 a 0,83).

Nas predições usadas, o classificador acertou 401 das 410 vítimas (97,8%), e o MSE do `sobr` foi de 0,002.

## Estratégia de resgate proposta

- Os socorristas 3, 4 e 5 atendem apenas maiores de 12 anos e começam pelos adultos dos grupos 1, 4 e 7.
- Os socorristas 1 e 2 atendem todas as idades e começam pelas crianças desses grupos.
- Quem termina segue para outro grupo ainda não atendido.
- Dentro de cada grupo, a ordem é vermelho, amarelo, verde e preto, com desempate pelo vizinho mais próximo.

Essa estratégia está descrita no relatório e não é executada pelo script.

O [relatório completo](Relatorio%20do%20Clustering%20%28T03%29.pdf) traz os gráficos e a discussão dos resultados.

## Estrutura

```
.
├── clustering.py                      # Predição, agrupamento e gráficos
├── clusters/                          # IDs das vítimas de cada grupo
├── requirements.txt                   # Dependências
└── Relatorio do Clustering (T03).pdf  # Relatório
```

## Como executar

É necessário ter o Python 3 instalado.

Coloque na pasta do projeto os arquivos abaixo, que **não estão incluídos** no repositório:

| Arquivo               | Origem                               |
|-----------------------|--------------------------------------|
| `map.csv`             | Mapa do ambiente, com as vítimas     |
| `melhor_cart.joblib`  | Árvore de decisão treinada no T01    |
| `regressor_rn.joblib` | Rede neural de regressão do T02 (`melhor_rn.joblib` renomeado) |

Depois, execute:

```bash
git clone https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git
cd NOME_DO_REPOSITORIO
pip install -r requirements.txt
python clustering.py
```

### Saídas

- `clusters/cluster_1.txt` a `cluster_7.txt` e `clusters_saida.zip`
- `map_preditos.csv`, o mapa com `tri` e `sobr` preenchidos
- Gráficos em PNG (SSE e silhueta, nuvem de pontos e grupos no mapa)

Feche as janelas dos gráficos para a execução continuar.

## Autor

- João Vitor Bernardi
