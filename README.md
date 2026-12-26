# NLP_DH — Pré-processamento de Texto com Regex para Análise de Sentimentos

Atividade prática de **Processamento de Linguagem Natural (PLN)** aplicada a **Humanidades Digitais** (PPGIHD / UFRRJ, 2019), demonstrando etapas de limpeza e normalização textual com expressões regulares (*Regex*) em português sobre um conjunto de tweets (`Tweets_Mg.csv`).

## Pipeline do notebook (`Regex_for_Sentiment_Analysis.ipynb`)

1. **Leitura dos dados:** carregamento de `Tweets_Mg.csv` com `pandas` e exportação da coluna de textos para `tweets.txt`.
2. **Remoção de links e menções:** eliminação de URLs (`http://` / `https://`), menções (`@usuario`) e caracteres residuais.
3. **Remoção de emojis e caracteres não imprimíveis:** filtragem por faixas Unicode e caracteres de controle.
4. **Normalização de espaços:** remoção de espaços redundantes, iniciais e finais.
5. **Normalização de risos:** mapeamento de variações comuns em português (`rsrs`, `haha`, `lol`, `kkk`) para o token `RISOS`.
6. **Filtragem de palavras de baixo calão:** substituição de termos específicos pelo token `PALAVRAO`.

## Estrutura do repositório

| Arquivo | Descrição |
|---|---|
| `Regex_for_Sentiment_Analysis.ipynb` | Notebook Jupyter com o passo a passo de pré-processamento via `re` |
| `Tweets_Mg.csv` | Conjunto de dados de tweets em português utilizado na atividade |
| `tweets.txt` | Textos extraídos da coluna `Text` do CSV |
| `LICENSE` | Licença GPL v3 |

## Requisitos e execução

```bash
pip install pandas numpy jupyter
jupyter notebook Regex_for_Sentiment_Analysis.ipynb
```