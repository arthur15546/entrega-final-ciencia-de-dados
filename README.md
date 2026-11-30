# Trabalho Final - Ciência de Dados

**Projeto:** Inteligência de Receita para os Hotéis de Port Alder  
**Autor:** Arthur Maciel de Oliveira  

Este projeto realiza uma análise completa dos dados sintéticos de 14 hotéis de Port Alder. O trabalho cobre exploração dos dados, análise estatística, modelagem e consultas em banco de dados, visualização, construção de painel web, diário de campo e relatório executivo.

Os dados são sintéticos e representam o período de 2027 e 2028. Os resultados não devem ser generalizados para hotéis reais ou outros mercados.

## Estrutura do projeto

```text
dados/                   Arquivos JSONL originais
notebooks/               Notebooks das Etapas 1 a 4
banco/                   Banco SQLite, diagrama ER e banco Mongita
dashboard/               Painel gerencial em Streamlit
diario_de_campo/         Diário de Campo e prompts utilizados
relatorio_executivo/     Relatório executivo em Markdown e PDF
apresentacao/            Slides ou apresentação do projeto
README.md                Este guia de execução e navegação
```

## Como abrir cada parte

### Dados

Os dados originais estão na pasta `dados/`, em formato JSONL. Cada arquivo contém uma linha por registro:

- `hotels.jsonl`: cadastro dos hotéis.
- `room_types.jsonl`: tipos de quarto.
- `daily_market.jsonl`: desempenho diário.
- `weekly_performance.jsonl`: desempenho semanal.
- `rate_decisions.jsonl`: decisões de preço semanais.
- `reviews.jsonl`: avaliações dos hóspedes.
- `review_scenarios.jsonl`: cenários associados às avaliações.

### Notebooks

Os notebooks já foram executados e possuem resultados visíveis:

| Notebook | Conteúdo |
|---|---|
| [01_exploracao.ipynb](notebooks/01_exploracao.ipynb) | Leitura, inspeção, tipos, granularidade, ausências e relações entre tabelas |
| [02_estatistica.ipynb](notebooks/02_estatistica.ipynb) | Medidas, frequências, sazonalidade, correlações e projeção |
| [03_banco_de_dados.ipynb](notebooks/03_banco_de_dados.ipynb) | Normalização, SQLite, Mongita, integridade e consultas SQL |
| [04_visualizacao.ipynb](notebooks/04_visualizacao.ipynb) | Gráficos analíticos, quadrantes, Sankey e nuvens de palavras |

Para revisar os notebooks no VS Code ou no Jupyter:

```bash
code notebooks/
```

Também é possível abrir o arquivo diretamente em JupyterLab:

```bash
jupyter lab
```

### Banco de dados

O banco relacional principal é `banco/hotel.db`. Ele pode ser aberto no DB Browser for SQLite ou consultado pelo Python.

O diagrama Entidade-Relacionamento está em `banco/Diagrama Entidade-Relacionamento.svg`.

O diretório `banco/hotel_mongita.db/` contém a cópia documental das avaliações criada com Mongita.

Exemplo de consulta no terminal:

```bash
sqlite3 banco/hotel.db "SELECT hotel_id, name, tier FROM HOTEL;"
```

### Painel

O painel foi desenvolvido em Streamlit e consome os arquivos CSV resumidos da pasta `dashboard/data/`.

Na raiz do projeto, crie e ative um ambiente virtual:

```bash
python -m venv .venv
source .venv/bin/activate
```

Instale as dependências:

```bash
python -m pip install -r dashboard/requirements.txt
```

Atualize os dados resumidos, quando necessário:

```bash
python dashboard/prepare_data.py
```

Execute o painel:

```bash
streamlit run dashboard/app.py
```

Abra no navegador o endereço exibido pelo terminal, normalmente `http://localhost:8501`.

### Diário de Campo

O registro das interações relevantes com IA está em `diario_de_campo/diario_de_campo.md`.

Os prompts completos usados nas etapas estatística, de banco de dados e de visualização estão na mesma pasta.

### Relatório executivo

O relatório em formato editável está em `relatorio_executivo/relatorio_executivo.md`.

A versão pronta para entrega está em `relatorio_executivo/relatorio_executivo.pdf`.

### Apresentação

Os arquivos da apresentação devem ser colocados na pasta `apresentacao/`.

Formato recomendado:

- 2 a 3 slides em PDF ou PPTX; ou
- apresentação equivalente em 3 a 5 minutos.

## Ferramentas utilizadas

- **Python 3**
- **Pandas** para leitura e transformação dos dados JSONL
- **NumPy** para operações numéricas
- **Matplotlib e Seaborn** para gráficos
- **Plotly** para gráficos interativos
- **Jupyter Notebook** para os notebooks analisados
- **SQLite** para o banco relacional
- **Mongita** para armazenamento documental complementar
- **Streamlit** para o painel web
- **Inteligência Artificial generativa** como apoio à geração, revisão e organização do projeto

## Principais decisões do projeto

- Métricas observacionais e associações não foram interpretadas como relações causais.
- Médias de hotel foram priorizadas na comparação entre tiers para evitar que hotéis com maior volume dominassem o resultado.
- O banco SQLite é a fonte relacional principal, com chaves primárias, estrangeiras e restrições de integridade.
- Mongita guarda uma representação documental das avaliações como recurso opcional e complementar.
- O painel usa dados mensais e agregados por hotel, oferecendo detalhes suficientes sem carregar os arquivos brutos no navegador.
- Os gráficos foram acompanhados de unidades, títulos informativos e explicações sobre o que o leitor deve concluir.

## Reprodutibilidade

No terminal, a partir da raiz do projeto:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r dashboard/requirements.txt
python dashboard/prepare_data.py
streamlit run dashboard/app.py
```

Os quatro notebooks podem ser executados em ordem, da pasta `notebooks/`:

```text
01_exploracao.ipynb
02_estatistica.ipynb
03_banco_de_dados.ipynb
04_visualizacao.ipynb
```
