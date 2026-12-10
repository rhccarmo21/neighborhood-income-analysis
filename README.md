# Neighborhood Income Analysis

## Project overview

Spatial distribution of neighborhood income.

## Research or development question

Where are income disparities concentrated within urban areas?

## Objectives and proposed methodology

Compare census-based income measures using consistent spatial units and population weights.

## Data and evidence

Source versions, access conditions, variable definitions and provenance must be recorded before analytical claims are made.

## Repository structure

The local laboratory baseline reserves `data/`, `src/`, `notebooks/`, `scripts/`, `tests/`, `docs/` and `reports/`. Existing project-specific directories may coexist. Empty directories may not appear in Git.

## Reproducibility and limitations

Execution instructions, dependencies, data availability and validation results require confirmation against the selected code revision. No new results or verified execution are claimed by this documentation update.

## Project status

Documented project scope — implementation and reproducibility not independently verified in this editorial pass.

## Licensing

Consult the applicable repository license and third-party data terms; this README grants no additional rights.

---

## Historical project documentation

The following material reproduces the previously published README in its original language. It records historical project descriptions, methods, reported results and execution instructions, not a new validation. Where it conflicts with the current overview, the discrepancy remains open for project-level review. Historical claims, links, commands and dependencies have not been independently verified.


# 🏙️ Análise de Renda por Bairro

[![Licença MIT](https://img.shields.io/badge/Licença-MIT-green)](https://pt.wikipedia.org/wiki/Licen%C3%A7a_MIT)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/downloads/)
[![GeoPandas](https://img.shields.io/badge/GeoPandas-Geospatial_analysis-blue)](https://geopandas.org/)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/seu-usuario/neighborhood-income-analysis)

## 📌 Sumário
1. [Visão Geral](#-visão-geral)
2. [Indicadores Calculados](#-indicadores-calculados)
3. [Fontes de Dados](#-fontes-de-dados)
4. [Instalação](#-instalação)
5. [Como Usar](#-como-usar)
6. [Exemplos](#-exemplos)
7. [Estrutura do Projeto](#-estrutura-do-projeto)
8. [Contribuição](#-contribuição)
9. [Licença](#-licença)
10. [Contato](#-contato)

---

## 🌐 Visão Geral

Plataforma de análise georreferenciada que mapeia:

- 💰 **Distribuição espacial de renda**
- 📉 **Desigualdades intraurbanas**
- 🏘️ **Correlação com infraestrutura local**
- 📅 **Evolução temporal (2010-2022)**

**Aplicações:**
- Formulação de políticas públicas
- Identificação de áreas prioritárias
- Estudos de mobilidade urbana
- Monitoramento de desigualdades

---

## 📊 Indicadores Calculados

### Métricas Principais
| Indicador | Fórmula | Interpretação |
|-----------|---------|---------------|
| Renda Média | `Σrenda/n` | Poder econômico médio |
| Índice de Gini | `1 - Σ(Pi)^2` | Desigualdade (0-1) |
| Razão 90/10 | `P90/P10` | Disparidade extrema |
| Renda per Capita | `Renda total/População` | Bem-estar relativo |

```python
from income_analysis import calculate_metrics

metrics = calculate_metrics(
    df,
    income_col='renda',
    geo_col='bairro'
)
```

---

## 📂 Fontes de Dados

| Fonte | Dados | Escala | Acesso |
|-------|-------|--------|--------|
| IBGE (Censo) | Renda domiciliar | Setor censitário | FTP |
| DataPoa | Cadastro fiscal | Bairro | API |
| PNUD | IDH Municipal | Bairro | CSV |
| OpenStreetMap | Infraestrutura | Rua | Shapefile |

**Estrutura Básica:**
```python
import geopandas as gpd

gdf = gpd.read_file('bairros.shp')
gdf['renda_media'] = [3500, 1200, 4800]  # Exemplo
```

---

## ⚙️ Instalação

### Requisitos
- Python 3.9+
- 8GB RAM (16GB recomendado)
- 5GB espaço em disco

### Via pip
```bash
pip install neighborhood-income
```

### Modo Desenvolvimento
```bash
git clone https://github.com/seu-usuario/neighborhood-income-analysis.git
cd neighborhood-income-analysis
pip install -e ".[geo]"
```

---

## 🚀 Como Usar

### 1. Mapa Interativo
```bash
streamlit run app/map_dashboard.py
```

### 2. Análise Programática
```python
from income_analysis import SpatialAnalysis

sa = SpatialAnalysis('cidade_sp')
results = sa.run_analysis(
    metrics=['gini', 'renda_media'],
    year=2022
)
```

### 3. Linha de Comando
```bash
income-map --cidade "São Paulo" --tema desigualdade --output mapa.html
```

---

## 🏘️ Exemplos Práticos

### Caso 1: Desigualdade em SP
```python
from income_viz import plot_heatmap

plot_heatmap(
    city='São Paulo',
    variable='gini',
    year=2022,
    save_as='desigualdade_sp.png'
)
```
**Saída:**
![Mapa de Desigualdade](https://exemplo.com/mapa-gini-sp.png)

### Caso 2: Correlação com Transporte
```python
corr_matrix = calculate_correlation(
    income_data,
    transport_data,
    method='spearman'
)
```

---

## 🗂 Estrutura do Projeto

```
neighborhood-income-analysis/
├── data/
│   ├── raw/              # Shapefiles e microdados
│   └── processed/        # Dados tratados
├── notebooks/
│   ├── exploratory/      # Análises iniciais
├── income_analysis/
│   ├── core/             # Cálculos estatísticos
│   ├── geo/              # Funções geoespaciais
│   └── viz/              # Visualização
├── requirements.txt
└── README.md
```

---

## 🤝 Contribuição

1. **Sugira Novas Métricas** via [issues](https://github.com/seu-usuario/neighborhood-income-analysis/issues)
2. **Padrões de Código**:
   ```python
   def calculate_gini(income_series: pd.Series) -> float:
       """Calcula índice de Gini para uma distribuição de renda
       
       Args:
           income_series: Série com valores de renda
           
       Returns:
           Índice de Gini (0-1)
       """
       return gini_index
   ```
3. **Fluxo Recomendado**:
   ```bash
   git checkout -b feature/nova-visualizacao
   git commit -m "Adiciona mapa de calor 3D"
   git push origin feature/nova-visualizacao
   ```

---

## 📜 Licença

```text
Copyright 2023 Análise de Renda por Bairro

Permissão é concedida, gratuitamente...
```

---

## 📧 Contato

**Equipe de Análise Urbana**  
[analise.urbana@renda.org.br](mailto:analise.urbana@renda.org.br)  

**Parcerias Institucionais**  
[parcerias@renda.org.br](mailto:parcerias@renda.org.br)  

**Acesso ao Mapa Interativo**  
[![Portal](https://img.shields.io/badge/Visualize_os_Dados-Mapa_Interativo-blue)](https://mapa.renda.org.br)

---

💡 **Para Gestores Públicos:**  
Baixe nosso modelo de relatório técnico:  
[📘 Modelo para Políticas Públicas](docs/modelo_relatorio.docx)

> **Nota Metodológica:** Todos os valores em reais constantes (ajustados pela inflação).
```

### Destaques:
1. **Precisão Geográfica**: Dados em nível de setor censitário
2. **Contexto Local**: Correlação com infraestrutura e serviços
3. **Visualização Clara**: Mapas temáticos prontos para relatórios
4. **Reprodutibilidade**: Scripts para atualização automática
5. **Privacidade**: Dados agregados para preservar sigilo

### Para Implementação:
1. Baixe os shapefiles oficiais do IBGE
2. Personalize os thresholds para sua cidade
3. Adicione camadas de contexto local (escolas, hospitais)
4. Integre com sistemas de BI da prefeitura
