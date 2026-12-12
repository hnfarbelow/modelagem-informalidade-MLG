# Modelagem da Taxa de Informalidade nos Municípios Brasileiros via MLG

Análise inferencial dos determinantes socioeconômicos e geográficos da informalidade nos **5.570 municípios brasileiros**, utilizando dados do **Censo Demográfico de 2022 (IBGE/SIDRA)**.

**Autor:** Henrique Nardi Farbelow — ICMC-USP (SME0823)

## Resumo do Estudo

* **Dados:** Tabelas 9515, 10062, 10261 e 10280 do SIDRA/IBGE ($N = 5.570$), relacionando a taxa municipal de informalidade a anos médios de estudo, renda média mensal, idade mediana e total de ocupados.
* **Modelagem:** Comparação entre especificações Binomial, Quase-Binomial e Beta (com precisão constante e variável), seguida pelo controle da dependência espacial via *dummies* de macrorregião e **GAM Espacial** (`mgcv::betar()`, estimado via REML com $K = 50$).
* **Principais Resultados:**
  * A regressão Beta com precisão variável superou as alternativas paramétricas, mas apresentou autocorrelação espacial nos resíduos ($I = 0{,}3904$).
  * O GAM Espacial reduziu o índice $I$ de Moran residual em 26,6% ($I = 0{,}2867$) e obteve menor erro (MAE e RMSE) na validação cruzada aleatória ($10$-*folds*) e por estado ($27$-*folds*).
  * Após o controle espacial, maior escolaridade ($-18{,}6\%$ na chance por ano) e maior renda ($-12{,}1\%$ a cada R\$ 1.000) seguem reduzindo a informalidade, enquanto a idade mediana inverte de sinal ($-0{,}7\% \rightarrow +2{,}5\%$), indicando confundimento espacial.

## Estrutura e Reprodutibilidade

* **Python (`sidrapy`, `pandas`):** Notebook de extração, filtragem e consolidação da base `.csv` via API do SIDRA.
* **R (`mgcv`, `spdep`):** Códigos para ajuste dos modelos, testes espaciais ($I$ de Moran e LISA), diagnóstico de resíduos, VIF e validação cruzada.
