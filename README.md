# Desafio 03 · Festival Ilha do Som — Limpeza da base de Vendas

Este repositório reúne o nome dos integrantes, os notebooks, planilhas e análises desenvolvidos pelo squad para o **Desafio 03: Festival Ilha do Som**, cruzando os relatos do público com as vendas por setor e faixa horária para identificar o ponto crítico e propor recomendações operacionais.

## Nome dos integrantes
- EDUARDA DA SILVA SEREJO
- CARLA HELAINE MONTEIRO VIEIRA
- LYSIA CATARINA SILVA CUNHA
- ANTÔNIO JOSÉ LOBATO NOGUEIRA
- RITA DE CÁSSIA DE JESUS PINHEIRO

## Links do projeto e entrega

- **Planilha do squad (Google Sheets):** https://docs.google.com/spreadsheets/d/1OoFkGOaQnJBbGS02MeeB2MTEBs6JjMa8MH6d1PkPPPY/edit?usp=sharing
- **Notebook de limpeza de dados (Colab):** https://docs.google.com/spreadsheets/d/1OoFkGOaQnJBbGS02MeeB2MTEBs6JjMa8MH6d1PkPPPY/edit?usp=sharing
- **Notebook de cruzamento, mapas de calor e ponto crítico:** (Colab) https://colab.research.google.com/drive/1tEMBtn5BpzDH0dAQN9xC-Q8pqf6VEtw-?usp=sharing

## Arquivos do repositório

- `Desafio_03_Limpeza_de_dados.ipynb`: limpeza e padronização da base bruta de vendas (`local`, `faixa`, `estoque_zerado`, remoção de duplicadas e conversão de `valor_numero`), com conferência frente aos valores de referência da aba `LEIA-ME`.
- `Cruzamento_de_dados_e_mapas_de_calor.ipynb`: cruzamento entre vendas e relatos por setor e faixa horária, geração de mapas de calor, análise de correlação e identificação do ponto crítico com variação de vendas.
- `Dados brutos – Desafio 03 (Festival Ilha do Som).xlsx`: base original fornecida para o desafio.
- `Dados limpos _ planilha de venda.xlsx`: base de vendas tratada e padronizada.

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

O arquivo `vendas_limpo.csv`, com as mesmas colunas da base original, já padronizadas, mais a coluna `valor_numero`. Valores ausentes em `qtd_vendas` (7 linhas) foram mantidos como estão, porque essa coluna não é usada no cruzamento.

## Ponto crítico e recomendações

A partir da consolidação por setor (`local`) e faixa horária (`faixa`), o diagnóstico do ponto crítico apontou:

- **Ponto crítico:** Praça de Alimentação (`20h - 22h`)
- **Motivo principal:** Estoque
- **Relatos de problema:** 10
- **Variação de vendas (frente à faixa anterior):** -18.5%

### Recomendações (registradas na aba `Resumo` da planilha do squad)

1. Reforçar o estoque e a reposição antes das 20h na Praça de Alimentação para evitar que os itens acabem no horário de pico.
2. Revisar a estabilidade dos meios de pagamento e o atendimento entre 20h e 22h para reduzir transações recusadas e a queda nas vendas.
3. Ampliar o apoio operacional e a equipe no pico para agilizar o serviço e melhorar a avaliação do público.
