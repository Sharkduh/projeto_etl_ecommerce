# ETL de E-commerce com Python e Pandas

Projeto de portfólio em análise e engenharia de dados que implementa um pipeline ETL para vendas, clientes e produtos de e-commerce. O fluxo lê arquivos CSV, padroniza e enriquece os registros, junta as tabelas e grava uma base processada para análise.

> **Base de exemplo:** os arquivos em `data/raw/` são uma massa pequena de demonstração, com inconsistências intencionais para exercitar limpeza e padronização.

## Problema

Dados comerciais vindos de arquivos separados podem conter datas e números em formatos inconsistentes, valores ausentes, categorias divergentes e chaves sem correspondência. Antes de calcular indicadores, é necessário tratar essas questões e unir vendas, produtos e clientes de forma consistente.

## Solução

1. **Extração:** `src/extract.py` lê `vendas.csv`, `clientes.csv` e `produtos.csv` de `data/raw/`.
2. **Transformação:** `src/transform.py` converte datas e valores, trata nulos e registros inválidos, padroniza nomes, cidades, estados e categorias, faz os merges por produto e cliente e calcula campos como valor total, custo, margem e componentes da data.
3. **Resumos:** a transformação também prepara agregações por categoria, clientes e mês/ano para inspeção no console.
4. **Carga:** `src/load.py` executa o pipeline completo e grava `data/processed/ecommerce_dados_processados.csv`.

## Tecnologias

- Python
- Pandas
- NumPy
- CSV

## Estrutura do repositório

```text
projeto_etl_ecommerce/
├── data/
│   ├── raw/
│   │   ├── clientes.csv
│   │   ├── produtos.csv
│   │   └── vendas.csv
│   └── processed/
│       └── ecommerce_dados_processados.csv
└── src/
    ├── extract.py    # leitura dos CSVs brutos
    ├── transform.py  # limpeza, padronização, merges e cálculos
    └── load.py       # execução do pipeline e gravação do CSV final
```

## Como executar

```bash
git clone https://github.com/Sharkduh/projeto_etl_ecommerce.git
cd projeto_etl_ecommerce
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install pandas numpy
python src/load.py
```

O comando deve ser executado a partir da raiz do repositório, pois os caminhos de entrada e saída são relativos a `data/raw` e `data/processed`.

## Saída

Após a execução, o arquivo `data/processed/ecommerce_dados_processados.csv` contém a base unificada e tratada. O console também exibe resumos gerados durante a transformação.

## Aprendizados

- Separação de um ETL em módulos de extração, transformação e carga.
- Tratamento de datas, números, nulos e inconsistências textuais com Pandas.
- Junção de tabelas fato e dimensão por chaves de produto e cliente.
- Criação de campos derivados para análise temporal e financeira.
- Geração de agregações simples para conferência dos dados transformados.

## Autor

Eduardo dos Santos Miranda — [LinkedIn](https://www.linkedin.com/in/eduardodossantosmiranda/) · [GitHub](https://github.com/Sharkduh)
