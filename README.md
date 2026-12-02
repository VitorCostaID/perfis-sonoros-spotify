# Além do Gênero: Identificação de Perfis Sonoros no Spotify

Projeto final de Aprendizado Não-Supervisionado (2026.2).

## Problema

O projeto busca identificar grupos de músicas com características sonoras semelhantes, independentemente dos gêneros musicais.

**Pergunta:** quais perfis sonoros existem quando se ignora o gênero, e eles coincidem com a classificação tradicional?

## Dataset

## Dataset

Utilizamos o [Spotify Tracks Dataset, de Maharshi Pandya, no Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset/versions/1?resource=download). O CSV original não é incluído no GitHub devido ao tamanho.

### Baixar e preparar os dados

1. Baixe o dataset pelo link acima e extraia o arquivo `dataset.csv`.
2. Coloque o arquivo na pasta `data/raw/` do repositório. O caminho deve ficar assim:

   ```text
   data/raw/dataset.csv
3. Instale as dependências conforme a seção Como executar.
4. Abra o notebook notebooks/01_preparacao.ipynb e execute todas as células, de cima para baixo.
O notebook verifica os dados, seleciona os atributos sonoros e aplica StandardScaler. Ao final, gera:
- data/processed/spotify_padronizado.csv: atributos sonoros padronizados, usados nas etapas de clustering.
- data/processed/spotify_preparado.csv: identificadores e gênero das faixas para consulta e interpretação posterior. O gênero não é usado no treinamento dos algoritmos.
Cada pessoa que executar o projeto precisa baixar o CSV do Kaggle e colocá-lo em data/raw/ antes de rodar o notebook.

## Métodos

| Etapa | Métodos |
|---|---|
| Pré-processamento | Seleção de atributos e padronização |
| Clustering | K-Means e DBSCAN |
| Redução de dimensionalidade | PCA |
| Métricas | Silhouette, Davies-Bouldin e DBCV |

## Como executar

Requer Python 3.11 ou 3.12. Os notebooks leem o arquivo CSV do dataset em `data/raw/`.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter notebook notebooks/
```

## Estrutura

```
data/raw/        dataset original (não versionado)
data/processed/  dados padronizados e rótulos dos agrupamentos
notebooks/       um notebook por etapa (01 a 05) e o projeto_final
src/             funções compartilhadas
figures/         gráficos exportados
docs/            divisão de tarefas
```

## Equipe

- Lucas Medeiros: dataset e preparação
- Davi Horácio: K-Means
- Maria Santos: DBSCAN
- Luísa Cavalcante: PCA e visualizações
- Vitor Costa: interpretação e documentação

Detalhes em [docs/TAREFAS.md](docs/TAREFAS.md).
