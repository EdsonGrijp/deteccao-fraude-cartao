# Detecção de Fraude em Cartão de Crédito

## O problema e o desbalanceamento
Este projeto usa uma base de dados real com mais de 284 mil transações de cartão de crédito. O grande desafio é o desbalanceamento extremo: 99,82% das transações são normais e apenas 0,17% são fraudes. Por isso, a acurácia não serve como métrica principal. Um modelo que responde "não é fraude" para tudo teria 99,8% de acurácia, mas não detectaria nenhuma fraude. O foco da avaliação foi transferido para o Recall, a Precisão e o F1-Score da classe de fraude.

## Preparação dos Dados
- Carregamento direto da URL original usando Pandas.
- Tradução das colunas principais (`Time`, `Amount`, `Class`) para o português (`Tempo`, `Valor`, `Classe`).
- Criação da variável `Valor_log` com `np.log1p` para reduzir a assimetria dos valores.
- Divisão em treino (70%) e teste (30%) usando `stratify=y` para manter a proporção de fraudes.
- Padronização com `StandardScaler` (fit apenas no treino para evitar vazamento de dados).

## Comparação de Modelos
Usamos `class_weight='balanced'` para dar peso à classe minoritária.
- **Regressão Logística:** Recall de 87,16%, mas precisão de apenas 6,48% (gerou quase 2.000 falsos positivos).
- **Random Forest:** Excelente equilíbrio. Com limiar de 0.5, obteve precisão de 97,22% e Recall de 70,95%.

## Limiar de Decisão
Ao baixar o limiar de decisão de 0.5 para **0.3**, o modelo ficou mais sensível. O Recall subiu para **77,70%** (pegando mais fraudes reais), mantendo uma precisão altíssima de **95,04%** e um F1-Score de **85,50%**.

## O que o SHAP mostrou
A análise com SHAP revelou que as variáveis anonimizadas **V14, V12, V4 e V10** são as que mais pesam na decisão do modelo. O gráfico mostra como valores altos ou baixos dessas features empurram a decisão para "Fraude".

## Como executar
O notebook carrega os dados diretamente pela URL, não sendo necessário baixar o arquivo CSV (que passa do limite do GitHub).
