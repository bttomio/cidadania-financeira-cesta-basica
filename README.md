# Cidadania Financeira — Cesta Básica

Painel em R/Shiny que acompanha, mês a mês, o valor da cesta básica de alimentos (metodologia DIEESE, Região 3 — Santa Catarina) em várias cidades, a partir de coletas de preços feitas em mercados locais.

O projeto tem duas partes:

| Arquivo | O que faz |
|---|---|
| `dados.R` | Lê as planilhas de coleta de preços (uma pasta por cidade), calcula o valor da cesta básica, o preço médio e a variação percentual de cada produto, e salva tudo em `.xlsx`/`.rds`. |
| `app.R` | Painel Shiny que lê os arquivos `.rds` gerados por `dados.R` e exibe tabelas, gráficos e downloads. |

> Este repositório traz o **código**. As planilhas de coleta (`data/`) e os resultados consolidados (`CT.rds`, `VAR_PROD.rds`, `PRECOS.rds`, `*.xlsx`) **não são versionados** (veja `.gitignore`) — cada cidade/instituição gera os seus a partir da própria coleta.

## Estrutura do repositório

```
.
├── dados.R              # processa as planilhas e gera CT/VAR_PROD/PRECOS
├── app.R                # painel Shiny
├── data/                # (não versionado) planilhas de coleta, uma subpasta por cidade
│   ├── Blumenau/
│   ├── Gaspar/
│   └── ...
├── www/
│   └── logo.jpg          # logo exibida no painel
├── CT.rds, VAR_PROD.rds, PRECOS.rds   # (gerados por dados.R, não versionados)
└── README.md
```

## Como funciona o cálculo

Para cada cidade, mês e produto:

1. Reúne o preço coletado em cada mercado pesquisado.
2. Se houver 3 ou mais mercados e a diferença entre o maior e o menor preço for grande (acima de 30%), **descarta o maior e o menor valor** antes de tirar a média (reduz o efeito de erros pontuais de coleta).
3. Multiplica o preço médio de cada produto pela quantidade padrão da cesta (ex.: 3 kg de arroz, 4,5 kg de feijão) para obter o gasto com aquele item.
4. Soma o gasto de todos os produtos = **valor da cesta básica** da cidade naquele mês.

O script também calcula a variação percentual mês a mês da cesta e de cada produto individualmente.

## Pré-requisitos

- **R** ≥ 4.1 (testado em 4.3)
- Pacotes usados por `dados.R`:
  `dplyr`, `readxl`, `tidyr`, `stringr`, `purrr`, `writexl`
- Pacotes adicionais usados por `app.R`:
  `shiny`, `DT`, `ggplot2`, `shinydashboard`, `ggrepel`, `scales`, `lubridate`, `bslib`, `stringi`

Instale tudo de uma vez:

```r
install.packages(c(
  "dplyr", "readxl", "tidyr", "stringr", "purrr", "writexl",
  "shiny", "DT", "ggplot2", "shinydashboard", "ggrepel",
  "scales", "lubridate", "bslib", "stringi"
))
```

## Como rodar localmente

1. Coloque as planilhas de coleta em `data/<NomeDaCidade>/*.xlsx` (uma subpasta por cidade — veja o formato esperado abaixo).
2. Gere os dados consolidados:
   ```r
   source("dados.R")
   ```
   Isso cria `CT.xlsx`, `VAR_PROD.xlsx`, `PRECOS.xlsx` e as versões `.rds` equivalentes na raiz do projeto.
3. Rode o painel:
   ```r
   shiny::runApp("app.R")
   ```

## Formato esperado das planilhas de entrada

Cada arquivo `.xlsx` dentro de `data/<Cidade>/` deve corresponder a **um mercado, em um mês**, com uma linha por produto pesquisado. O script identifica as informações pelas colunas:

- **Coluna 1** (cabeçalho `MERCADO`): nome do produto (ex.: "Arroz tipo 1").
- **Coluna 2** (cabeçalho = nome do mercado pesquisado, ex.: "Komprão"): usada apenas para identificar o mercado — o conteúdo da coluna em si não é lido.
- **Coluna 5** (cabeçalho no formato `"Mês / Ano"`, ex.: `"Setembro / 2026"`): de onde o script extrai o mês e o ano da coleta.
- **Coluna 9** (sem cabeçalho): preço médio coletado para aquele produto naquele mercado.
- Colunas 3, 4, 6, 7 e 8 são ignoradas.

Se você está adaptando o projeto para uma nova cidade/instituição e não tem esse template, entre em contato com a equipe do projeto (veja seção Contato) para obter um modelo de planilha.

## Como adicionar uma nova cidade

1. Crie a pasta `data/<NomeDaPasta>/` com as planilhas `.xlsx` da cidade, no formato acima.
2. Abra `dados.R` e adicione uma linha ao vetor `cidades`, no início do script:
   ```r
   cidades <- c(
     Blumenau = "Blumenau",
     ...
     NovaPasta = "Nome de Exibição da Nova Cidade"
   )
   ```
3. Rode `source("dados.R")` novamente. Nenhuma outra alteração é necessária — o mesmo pipeline (leitura, cálculo da cesta, variações, preços) roda automaticamente para todas as cidades listadas.

Se a pasta de uma cidade não existir ou estiver vazia, o script **avisa e pula** essa cidade em vez de travar o processamento das demais — então você pode ir adicionando cidades aos poucos.

## Como adaptar para outra instituição/projeto

No topo de `app.R` há um bloco **Configuração do projeto** com variáveis como `PROJETO_NOME`, `INSTITUICAO_NOME`, `CONTATO_EMAIL`, `LOGO_PATH` e os links de mídia. Edite apenas essas variáveis para reutilizar o painel com a identidade de outro projeto — não é necessário mexer no restante do código.

A lista de estudantes/colaboradores (aba "Equipe") fica no vetor `ESTUDANTES_COLABORADORES`, logo abaixo do bloco de configuração.

## Publicando o painel

Depois de gerar os dados localmente, você pode publicar o painel em um serviço de hospedagem Shiny, por exemplo o [shinyapps.io](https://www.shinyapps.io/) (gratuito para uso básico) ou um Posit/RStudio Connect próprio. De modo geral, o fluxo é:

```r
install.packages("rsconnect")
rsconnect::setAccountInfo(name = "SEU_USUARIO", token = "...", secret = "...")
rsconnect::deployApp(appDir = ".")
```

Lembre-se de enviar junto os arquivos `CT.rds`, `VAR_PROD.rds`, `PRECOS.rds` e a pasta `www/` — o serviço de hospedagem não roda `dados.R` automaticamente, então gere os `.rds` antes de publicar (ou publique-os separadamente e agende a atualização por fora, por exemplo com uma tarefa agendada que rode `dados.R` e reenvie os `.rds`).

## Licença

Defina aqui a licença do projeto (ex.: MIT). Veja o passo a passo de publicação para instruções de como adicionar um arquivo `LICENSE`.

## Equipe

Projeto de extensão **Cidadania Financeira**, da Universidade Regional de Blumenau (FURB). Veja a lista completa de colaboradores(as) na aba "Equipe" do painel.

## Contato

`bttomio@furb.br`
