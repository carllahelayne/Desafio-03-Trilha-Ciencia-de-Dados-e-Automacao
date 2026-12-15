# Desafio 03 · Festival Ilha do Som — Limpeza da base de Vendas

Este repositório contém o script que faz a limpeza da base de **vendas por horário** enviada pela produtora do festival. A base limpa é a entrada do cruzamento com os relatos do público e dos mapas de calor.

## O que o script faz

O arquivo `limpar_vendas.py` lê a base bruta de vendas e aplica, nesta ordem:

1. **Padroniza o nome do setor.** Remove espaços sobrando e unifica as variações:
   `bar central` → `Bar Central`, `Bar Principal` → `Bar Palco Principal`, `Praca de Alimentacao` → `Praça de Alimentação`.
2. **Padroniza a faixa horária** para o formato `16h - 18h`: `20:00-22:00` → `20h - 22h`, e assim por diante.
3. **Padroniza `estoque_zerado`** para `Sim` / `Não` (a base tinha `SIM` e `NÃO`).
4. **Remove linhas repetidas.** A remoção acontece depois da padronização, porque só então linhas escritas de forma diferente ficam idênticas. Saem 6 linhas.
5. **Converte o valor em número.** Cria a coluna `valor_numero`: `"R$ 1.239,64"` vira `1239.64`.
6. **Confere os números** com os valores de referência da planilha do squad (aba LEIA-ME).

Se algum setor ou faixa não for reconhecido, o script para com um erro, em vez de deixar o nome errado passar sem aviso.

## Números de conferência

| Item | Esperado |
|---|---|
| Linhas após a limpeza (sem cabeçalho) | 128 |
| Setores diferentes | 4 |
| Faixas horárias diferentes | 4 |
| Soma de `valor_numero` | R$ 225.993,47 |
| Soma de `transacoes_recusadas` | 339 |

O script imprime `[OK]` ou `[ERRO]` para cada um.

## Como usar

Requisito: Python 3 e pandas (`pip install pandas`).

**1. Com o arquivo local.** Baixe a aba Vendas do Google Sheets em Arquivo > Fazer download > CSV, salve como `vendas.csv` na mesma pasta do script e rode:

```
python limpar_vendas.py
```

**2. Direto do GitHub.** Passe o link do arquivo no repositório. Pode ser o link normal da página (`.../blob/...`) ou o link `raw`; o script converte sozinho:

```
python limpar_vendas.py https://github.com/USUARIO/REPO/blob/main/dados/vendas.csv
```

Também dá para colar o link na variável `FONTE`, no topo do script. Se o repositório for **privado**, o download direto não funciona: clone o repositório (`git clone`) e use o arquivo local.

**3. Arquivo Excel.** Se o caminho terminar em `.xlsx`, o script lê a aba `Vendas`.

## Saída

O arquivo `vendas_limpo.csv`, com as mesmas colunas da base original, já padronizadas, mais a coluna `valor_numero`. Valores ausentes em `qtd_vendas` (7 linhas) foram mantidos como estão, porque essa coluna não é usada no cruzamento e não se deve inventar dado.

## Próximos passos do desafio

Com `vendas_limpo.csv` pronto, o squad segue para: criar a faixa horária nos relatos, resumir as duas bases por setor e faixa, cruzar, fazer os mapas de calor e calcular a variação das vendas.
