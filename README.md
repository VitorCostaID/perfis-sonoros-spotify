# Além do Gênero: Identificação de Perfis Sonoros no Spotify

Projeto final de Aprendizado Não-Supervisionado (2026.2).

## O problema

A música costuma ser organizada por gênero, uma classificação que reflete tanto cultura e contexto quanto som. Este projeto agrupa músicas somente por suas características sonoras.

**Pergunta:** quais perfis sonoros existem quando se ignora o gênero, e eles coincidem com a classificação tradicional?

## Dataset

O projeto utiliza o [Spotify Tracks Dataset, de Maharshi Pandya, no Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset/versions/1?resource=download).

| | |
|---|---|
| Linhas no arquivo original | 114.000 |
| Músicas após a limpeza | 89.584 |
| Atributos usados | 9, todos numéricos |
| Atributos | `danceability`, `energy`, `valence`, `acousticness`, `instrumentalness`, `speechiness`, `liveness`, `loudness`, `tempo` |
| Rótulos | gênero (`track_genre`), com 114 valores |

A preparação remove linhas duplicadas, consolida as repetições de uma mesma faixa em vários gêneros, descarta faixas com `tempo` igual a zero e padroniza os atributos com `StandardScaler`.

O gênero **não entra no ajuste** de nenhum método. Ele só é usado depois, para avaliar e interpretar os grupos.

## Métodos

| Etapa | Métodos |
|---|---|
| Pré-processamento | Seleção de atributos e padronização |
| Clustering | K-Means (centroides) e DBSCAN (densidade), sobre os mesmos atributos |
| Redução de dimensionalidade | PCA, usado para visualizar e interpretar |
| Avaliação interna | Silhouette, Davies-Bouldin e DBCV |
| Avaliação externa | ARI e NMI em relação ao gênero |

## Resultados principais

### Comparação entre os métodos

| | K-Means | DBSCAN |
|---|---|---|
| Parâmetros | K = 7 | `eps` = 1,0 e `min_samples` = 18 |
| Grupos | 7 | 3, mais ruído (9,0% das músicas) |
| Métricas internas | Silhouette 0,199 e Davies-Bouldin 1,384 | DBCV 0,504 ± 0,017 |
| NMI com o gênero | 0,186 | 0,029 |
| ARI com o gênero | 0,022 | 0,000 |

- **Sementes:** com `n_init=10`, o K-Means chega praticamente à mesma solução em todas as sementes testadas. Com uma única inicialização, algumas param em soluções piores.
- **DBSCAN:** cerca de 90% das músicas caem em um único grupo. O DBCV reflete a separação entre esse grande grupo e os pequenos, e não a descoberta de muitos perfis.
- **Concordância entre os dois:** baixa (ARI 0,040).
- **PCA:** o primeiro componente (31,9% da variância) separa músicas acústicas das intensas. Os três primeiros somam 61,8%.

### Os sete perfis do K-Means

| Perfil | Músicas | O que o define |
|---|---|---|
| Dançantes e alto-astral | 30,7% | dançabilidade e positividade altas |
| Intensas e aceleradas | 22,5% | muita energia, volume alto, cerca de 140 BPM |
| Acústicas e tranquilas | 20,2% | acústicas e com pouca energia |
| Instrumentais com energia | 11,3% | quase sem voz e agitadas |
| Instrumentais calmas | 7,2% | sem voz, acústicas e muito baixas |
| Com cara de ao vivo | 6,9% | alta chance de gravação com plateia |
| Dominadas pela fala | 1,2% | muita fala, principalmente comédia |

![Centroides dos grupos do K-Means](figures/kmeans_centroides.png)

### Resposta à pergunta

Foram identificados sete perfis sonoros, que são **regiões de um contínuo**, e não grupos bem separados. As exceções são duas pequenas ilhas encontradas pelo DBSCAN: fala ao vivo (477 músicas, quase tudo stand-up) e sons da natureza para dormir (27 músicas).

Os perfis **coincidem pouco com os gêneros**. Alguns estilos se concentram em um só perfil, como minimal techno (86%), reggaeton e metalcore (85%). Outros, como MPB e música eletrônica, se espalham por vários.

### Músicas atípicas

As músicas que o DBSCAN marcou como ruído são, em média, mais faladas, instrumentais, com cara de ao vivo e mais baixas. Entre elas há desde comédia até sucessos populares com uma combinação pouco comum de atributos.

## Limitações

- Os atributos são estimativas do Spotify e não captam letra, melodia ou época.
- O dataset tem uma quantidade parecida de faixas por gênero, então o tamanho dos grupos não representa o que as pessoas ouvem.
- Os rótulos de gênero misturam som, país, idioma e ocasião de uso.
- A Silhouette baixa indica fronteiras pouco nítidas entre os grupos.
- O DBCV foi calculado em amostras, e o DBSCAN usa um único raio para todo o espaço.
- O gráfico em 2D do PCA mostra menos da metade da variância.

## Apresentação

[Slides do projeto](slides/Apresentacao_Perfis_Sonoros_Spotify.pdf)

## Como executar

Requer Python 3.11 ou 3.12.

1. Baixe o dataset pelo link acima e salve o arquivo como `data/raw/dataset.csv`.
2. Crie o ambiente e instale as dependências:

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   jupyter notebook notebooks/
   ```

3. Execute `projeto_final.ipynb` de cima para baixo. Ele reúne o relatório completo (a primeira execução leva cerca de 35 minutos).

Os notebooks por etapa também podem ser executados separadamente, nesta ordem:

| Notebook | O que faz |
|---|---|
| `01_preparacao.ipynb` | limpa e padroniza os dados |
| `02_kmeans.ipynb` | testa valores de K e sementes |
| `03_dbscan.ipynb` | testa `eps` e `min_samples` (cerca de 35 minutos na primeira vez) |
| `04_pca_visualizacoes.ipynb` | aplica o PCA e compara os agrupamentos |
| `05_interpretacao.ipynb` | interpreta os grupos, compara com os gêneros e examina o ruído |

Os arquivos intermediários são gerados em `data/processed/` e não são versionados.

## Estrutura

```
data/raw/        dataset original
data/processed/  dados padronizados e rótulos dos agrupamentos
notebooks/       relatório completo (projeto_final) e um notebook por etapa
figures/         gráficos exportados
slides/          apresentação em PDF
docs/            divisão de tarefas
```

## Equipe

- Lucas Medeiros: dataset e preparação
- Davi Horácio: K-Means
- Maria Santos: DBSCAN
- Luísa Cavalcante: PCA e visualizações
- Vitor Costa: interpretação e documentação

Detalhes em [docs/TAREFAS.md](docs/TAREFAS.md).
