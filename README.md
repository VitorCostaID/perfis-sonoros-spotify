# Além do Gênero: Identificação de Perfis Sonoros no Spotify

Projeto final de Aprendizado Não-Supervisionado (2026.2).

## Problema

O projeto busca identificar grupos de músicas com características sonoras semelhantes, independentemente dos gêneros musicais.

**Pergunta:** quais perfis sonoros existem quando se ignora o gênero, e eles coincidem com a classificação tradicional?

## Dataset

`A definir`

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
