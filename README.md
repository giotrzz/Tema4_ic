# Relatório automatizado de focos de calor

Notebook Jupyter que gera, de forma **automática e parametrizável**, um relatório descritivo sobre focos de calor de um **estado** ou **município** brasileiro em um período escolhido. Projeto desenvolvido para o processo seletivo de Iniciação Científica (EMA 4: geração de relatórios automatizados e parametrizados para usuário final e tomada de decisão).

Os dados brutos do INPE têm milhares de registros e dezenas de campos. O notebook filtra, agrupa e interpreta esses dados e entrega um texto de fácil leitura, com gráficos.

## O que o relatório mostra

| Seção | Conteúdo |
|---|---|
| **Resumo** | Total de focos, média por dia, dias com foco, dia mais intenso e variação em relação ao período anterior de mesma duração |
| **Onde** | **Estado:** em quantos municípios houve focos, os 5 com mais focos e o bioma principal. **Município:** posição no ranking do estado e % dos focos do estado |
| **Condições e intensidade** | Potência radiativa do fogo (FRP), risco de fogo do INPE e dias sem chuva |
| **Quando** | Horário local com mais detecções |
| **Gráficos** | Focos por dia, ranking de municípios (estado) ou focos por hora (município), focos por bioma e mapa de pontos |

Os textos são gerados a partir dos números: o relatório muda sozinho quando a região ou o período mudam (por exemplo, "aumento" ou "queda" em relação ao período anterior). Se não houver focos, o relatório avisa.

## Dados

Os dados vêm do portal do INPE: https://data.inpe.br/queimadas/ (menu de download de dados, **focos mensais do Brasil**).

1. Baixe os CSVs dos meses que quiser analisar (ex.: `focos_mensal_br_202601.csv`).
2. Coloque todos em uma pasta `dados/`. Os nomes dos arquivos devem começar com `focos_`.

> Os CSVs não estão neste repositório por causa do tamanho.

## Como executar

### No Google Colab (recomendado)

1. Abra [colab.research.google.com](https://colab.research.google.com) e envie o `relatorio_focos.ipynb` (*Arquivo → Fazer upload de notebook*).
2. Coloque os CSVs no Google Drive, numa pasta (ex.: `ema4_dados`), e adicione uma célula no topo com:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   ```
3. Na primeira célula (parâmetros), ajuste o caminho:
   ```python
   PASTA_DADOS = "/content/drive/MyDrive/ema4_dados"
   ```
4. Execute tudo (*Ambiente de execução → Executar tudo*).

### No computador

```bash
pip install jupyterlab pandas numpy matplotlib
jupyter lab
```

Abra o `relatorio_focos.ipynb`, deixe os CSVs em `dados/` (ao lado do notebook) e use *Run → Run All Cells*.

Requisitos: Python 3.12 ou superior e as bibliotecas `pandas`, `numpy` e `matplotlib`.

## Como usar (parâmetros)

Só a **primeira célula** precisa ser editada:

```python
REGIAO      = "São Paulo"      # estado, município ou "Município/UF"
TIPO        = "auto"           # "auto", "estado" ou "municipio"
DATA_INICIO = "2026-01-01"
DATA_FIM    = "2026-01-31"
SATELITES   = "todos"          # "todos" ou "referencia" (AQUA_M-T)
PASTA_DADOS = "dados"
```

Exemplos de `REGIAO`:

| Valor | Resultado |
|---|---|
| `"São Paulo"` ou `"SP"` | Estado de São Paulo |
| `"São José dos Campos"` | Município de São José dos Campos |
| `"São Paulo/SP"` | **Cidade** de São Paulo (use `Município/UF` quando o nome também for de um estado ou de vários municípios) |
| `"Bom Jesus/RS"` | Município de Bom Jesus, no Rio Grande do Sul |

Não é preciso usar acentos nem se preocupar com maiúsculas.

### Demonstração com duas regiões

O mesmo notebook, sem alterar o código, pode ser executado para outra região trocando apenas `REGIAO` (e, se quiser, as datas). Exemplos:

- Estado: `REGIAO = "Pará"`
- Município: `REGIAO = "São José dos Campos"`

## Decisões e cuidados com os dados

- **Valores ausentes:** o INPE usa `-999` quando não há valor (dias sem chuva, risco de fogo). Esses valores são tratados como ausentes.
- **Datas em GMT:** o período é filtrado pela data GMT, igual ao portal do INPE. O horário local só é usado na análise de hora do dia, e é uma aproximação por estado.
- **Vários satélites:** o mesmo fogo pode ser detectado por mais de um satélite. Por isso o relatório informa também o total do satélite de referência do INPE (AQUA_M-T), usado em séries históricas.
- **Municípios sem focos:** o CSV só lista municípios com pelo menos um foco. Um município sem focos no período não aparece nos dados.
- **Horário de detecção:** reflete as passagens dos satélites, não necessariamente o momento em que o fogo começou.
- **Comparação com período anterior:** só é calculada se os CSVs carregados cobrirem esse período.

## Limitações e próximos passos

- Cruzamento com dados de qualidade do ar (SISAM/INPE) **não está incluído** nesta versão.
- Usar a lista oficial de municípios do IBGE para diferenciar "município sem focos" de "nome digitado errado".
- Esconder estatísticas pouco informativas em municípios com poucos focos.

## Estrutura do repositório

```
.
├── relatorio_focos.ipynb   # notebook com o gerador de relatório
├── README.md
└── dados/                  # CSVs do INPE (não versionados)
```

## Autoria

[Giovana Tarozo] · [Fatec-Desenvolvimento de software multiplataforma] · [Contato ou link do vídeo de demonstração]

Fonte dos dados: INPE, Programa Queimadas.
