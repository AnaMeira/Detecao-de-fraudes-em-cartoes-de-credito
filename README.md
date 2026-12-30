# Deteção de fraudes em cartões de crédito

## 📝 Respostas do Projeto e Análise de Desempenho

### 1. O Problema e a Avaliação de Modelos Desbalanceados
* **Descrição do Problema:** O principal desafio deste conjunto de dados é o desbalanceamento extremo de classes, onde apenas ~0,17% das transações são fraudes. Sem intervenção, qualquer modelo tende a classificar quase 100% das transações como legítimas para inflar artificialmente a métrica de acurácia global.
* **Impacto na Avaliação:** Em cenários ultra-desbalanceados como este, a **Acurácia se torna uma métrica enganosa e inútil** (um modelo que chuta sempre 'não-fraude' alcançaria mais de 99,8% de acurácia). Por essa razão, a avaliação do projeto foca estritamente nas métricas de **Precision (Precisão)**, **Recall (Revogação/Sensibilidade)** e **F1-Score** da classe minoritária (Classe 1 - Fraude), além da análise visual da **Curva Precision-Recall** em detrimento da curva ROC.

### 2. Preparação de Dados e Estratégias de Balanceamento
Durante o desenvolvimento, exploramos três abordagens clássicas para mitigar o desbalanceamento:
* **Undersampling:** Redução manual da classe majoritária (`df_under`), equilibrando o número de amostras.
* **Oversampling (SMOTE):** Geração de amostras sintéticas da classe minoritária (`X_res`, `y_res`).
* **Ajuste de Pesos Algorítmicos:** Atribuição de penalidades proporcionalmente maiores para erros na classe minoritária (usando `class_weight="balanced"` no Random Forest e parametrizações de peso no XGBoost/LightGBM).
* **Abordagem Adotada:** O modelo final do projeto utilizou a técnica de **pesos na função de perda**, pois ela reequilibra o aprendizado do algoritmo sem distorcer o banco de dados original (evitando descartar dados legítimos ou gerar ruídos artificiais).

### 3. Comparação de Desempenho dos Modelos (Classe de Fraude)

| Modelo | Precision (Classe 1) | Recall (Classe 1) | F1-Score (Classe 1) |
| :--- | :---: | :---: | :---: |
| **Logistic Regression** | 0.87 | 0.66 | 0.75 |
| **Random Forest** | 0.84 | 0.76 | 0.79 |
| **XGBoost Classifier** | 0.94 | 0.78 | 0.85 |

* **Análise:** Considerando que o objetivo de negócio é detectar o maior número de fraudes realistas (**Recall** elevado) reduzindo falsos bloqueios de clientes (**Precision** alta), o **XGBoost Classifier** se destacou como o melhor modelo inicial. Ele apresentou o maior equilíbrio e o maior F1-Score (0.85) entre as três abordagens.

### 4. Importância de Variáveis (SHAP) e Ajuste de Threshold
* **Análise SHAP:** A análise de explicabilidade com SHAP identificou que as colunas **V4 e V14** possuem o maior peso médio e impacto direto na decisão de classificação de fraudes do algoritmo, seguidas de perto por V12 e V10.
* **Ajuste de Limiar (Threshold):** Um experimento prático de alteração de threshold para `0.3` na Regressão Logística provou que é possível aumentar manualmente o Recall de fraude (de 0.66 para 0.71), demonstrando como o ajuste do limiar de decisão permite flexibilizar a sensibilidade do modelo de acordo com a necessidade do negócio.

### 5. Customização Realizada (Diferencial) e Conclusão
* **A Mudança Implementada:** Foi desenvolvido um classificador **LightGBM** acoplado a um algoritmo de busca automática do melhor Threshold de Decisão (otimizando matematicamente o F1-Score) e com aplicação de pesos proporcionais à distribuição de treino (`scale_pos_weight = 578`).
* **Análise Crítica:** Devido ao peso extremamente desbalanceado, o LightGBM gerou probabilidades muito concentradas próximas a 1.0, o que determinou um threshold matemático ótimo de `1.0`. Embora o modelo tenha capturado 80% das fraudes (Recall de 0.80), a sua **Precisão despencou drasticamente para 0.07**.
* **Impacto Prático:** Na prática, uma precisão de 0.07 inviabilizaria o uso do modelo em produção. A cada 100 alertas gerados, 93 seriam falsos positivos (alarmes falsos bloqueando transações de clientes normais), sobrecarregando a equipe de segurança e arruinando a experiência do usuário.
* **Conclusão Final:** Levando em consideração as restrições operacionais e a necessidade de equilíbrio métrico, o **XGBoost Classifier** se consolidou como o melhor modelo final do projeto, entregando alta performance (F1-Score: 0.85) de forma sustentável para aplicação em produção.
