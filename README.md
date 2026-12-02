<div align="center">

# Crimes Violentos contra o Patrimônio em Pernambuco

**Agrupamento territorial e classificação de estados de risco com aprendizado de máquina**

PPGIA · Universidade Federal Rural de Pernambuco

[**▶ Acessar dashboard**](https://adam-cvp-pernambuco.onrender.com/)　·　[**📓 Abrir notebook no Colab**](https://colab.research.google.com/github/jamescavalcanti/adam-cvp-pernambuco/blob/main/ADAM_CVP_Pernambuco.ipynb)

<br>

| 2014–2025 | 185 | 26.640 | 834.398 |
|:---:|:---:|:---:|:---:|
| Período | Territórios | Observações | Ocorrências |

*SDS-PE · IBGE*

</div>

## Resultados

| Agrupamento | Classificação | Explicabilidade |
|:---:|:---:|:---:|
| **4 perfis** | **53,67% F1 macro** | **SHAP** |
| K-Means | Random Forest B · teste temporal | Importância dos atributos |

## Versão final da disciplina — 02/12/2026

O artigo final preserva os resultados do Random Forest B (treino: F1 macro 58,03%; teste retrospectivo 2023–2025: 53,67%; persistência: 47,96%).

- [Resultados complementares de K-Means](data/avaliacao_k_clustering_complementar.csv): correspondem à Tabela 1 do artigo, com silhuetas individuais negativas. A [exploração inicial](data/avaliacao_k_clustering.csv) permanece preservada; não combinar os dois protocolos. K=4 é uma escolha descritiva.
- A avaliação da validação de 2021–2022 empregou limites de classe calculados no desenvolvimento até 2022; o teste também foi consultado em análises anteriores. Os escores não constituem validação prospectiva cega.
- O artigo inclui uma reexecução complementar da especificação A, apresentada separadamente das métricas originais, e uma ablação retrospectiva anual do XGBoost (F1 macro agregado: sem perfis 53,68%; rótulo K=4 53,42%; distâncias 53,37%). Esses resultados não substituem o Random Forest B explicado por SHAP.
- Das 26.640 combinações território-mês, 5.368 (20,15%) não tinham linha original; o preenchimento com zero é hipótese operacional.
- O painel lê resultados exportados, não retreina classificadores. A atualização das curvas não modifica o notebook científico nem equivale à reprodução integral do experimento.

## Materiais da pesquisa

📓 [**Notebook científico**](ADAM_CVP_Pernambuco.ipynb) — metodologia, experimentos e gráficos

📊 [**Bases e resultados**](data/) — dados agregados e malha territorial

🖥️ [**Aplicação Dash**](app.py) · [Interface](assets/) · [Testes](tests/)

📄 [**Auditoria científica**](AUDITORIA_REPRODUTIBILIDADE.md) · [Histórico de atualizações](NOTAS_ATUALIZACAO.md)

<details>
<summary>Execução local e detalhes técnicos</summary>

Python 3.11 ou superior:

```bash
pip install -r requirements.txt
python app.py
```

Acesse http://127.0.0.1:8050. Testes: `python -m tests.smoke`.

A malha territorial pode ser atualizada com `prepare_map.py`.

</details>

<details>
<summary>Limitações científicas</summary>

K=4 é uma escolha interpretativa, não o máximo da silhueta. O painel apresenta resultados retrospectivos, não previsões em tempo real. Os filtros não recalculam modelos. As classes são analíticas, não classificações oficiais. Ausência de registro não comprova ausência de crime. SHAP não estabelece causalidade. A reprodução integral dos experimentos tem limitações descritas na auditoria.

</details>

---

<div align="center">

Python · Plotly Dash · Pandas · Scikit-learn

</div>
