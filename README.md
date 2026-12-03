_Previous commits cant be retrieved since it was made at fist on google colab ._+

Análise de Crédito: Previsão de Inadimplência no Cartão de Crédito

📌 Sobre o Projeto

Este projeto tem como objetivo desenvolver e avaliar modelos de Machine Learning capazes de prever se um cliente de cartão de crédito ficará inadimplente no mês seguinte (default). A solução busca apoiar decisões de negócio, equilibrando o risco de conceder crédito a maus pagadores (falsos negativos) com a perda de receita ao negar crédito a bons clientes (falsos positivos).

O projeto foi desenvolvido como parte da disciplina TT002 (Projeto Prático) na Faculdade de Tecnologia da UNICAMP.

Equipe: Cicero Eduardo Campos Leite dos Santos, Guilherme Gali Rocha e Vitor Carneiro Borela.

⚙️ Abordagem e Metodologia

O projeto foi estruturado em um ciclo de desenvolvimento analítico completo, focado na comparação de performance e impacto de negócio entre diferentes classificadores.

1. Dados e Pré-processamento

Utilizamos o dataset UCI Credit Card Default (30.000 registros, 25 variáveis originais). O pipeline de dados incluiu:

Limpeza: Remoção de duplicatas e identificadores irrelevantes, além do agrupamento de categorias não documentadas nas variáveis demográficas.

Feature Engineering: Criação de novas variáveis para capturar o comportamento de pagamento, como:

MESES_ATRASO (total de meses em atraso)

ATRASO_MAX (pico de atraso do cliente)

UTILIZACAO (razão entre fatura e limite de crédito)

PROP_PAGA (proporção da fatura efetivamente paga)

Transformação: Aplicação de One-Hot Encoding para variáveis categóricas e particionamento dos dados com amostragem estratificada (80% treino / 20% teste).

Escalonamento: Normalização via StandardScaler (ajustado exclusivamente nos dados de treino para evitar data leakage), aplicado aos modelos sensíveis a distância.

2. Modelagem

Foram treinados, avaliados e otimizados 5 modelos de classificação, além de um modelo baseline (chute da classe majoritária) para estabelecer a métrica mínima aceitável. Os modelos avaliados foram:

Regressão Logística: Modelo interpretável que superou o baseline com boa identificação inicial de risco.

K-Nearest Neighbors (KNN): Penalizado pela alta dimensionalidade após o encoding, exigindo redução de features.

Árvore de Decisão: Alcançou o maior Recall do grupo (0.677), focando na identificação agressiva de inadimplentes.

Random Forest: Ensemble robusto (300 árvores) otimizado que demonstrou excelente capacidade de separar bons e maus pagadores (AUC 0.776), mitigando o overfitting.

Gradient Boosting (HistGradientBoosting): Obteve a melhor performance global em ordenação de risco (AUC 0.778), utilizando parada antecipada (early stopping) para máxima eficiência.

3. Técnicas de Otimização (Fine-Tuning)

Tratamento de Desbalanceamento: Uso do hiperparâmetro class_weight='balanced' em modelos compatíveis para penalizar erros na classe minoritária (inadimplentes).

Seleção de Hiperparâmetros: Implementação de GridSearchCV com Validação Cruzada (StratifiedKFold de 5 partições) iterando apenas sobre os dados de treino.

Feature Selection: Aplicação de SelectKBest (função ANOVA f_classif) para isolar as 10 variáveis preditoras mais importantes, reduzindo a dimensionalidade e o ruído em modelos específicos.

📊 Avaliação e Impacto de Negócio

A acurácia global provou-se uma métrica enganosa devido ao desbalanceamento natural da base (77,9% dos clientes pagam em dia). Portanto, a avaliação priorizou Recall, AUC-ROC e F1-Score.

Simulação Financeira (Profit Curve)

Para traduzir as métricas de Machine Learning em impacto real, desenvolvemos uma simulação de negócio (Expected Value) baseada em premissas hipotéticas de margem de lucro e perda por calote:

Cenário 0 (Aprovação Cega): Prejuízo estimado de R$ -9,4 Milhões.

Cenário 1 (Heurística de Negócio): Ajuste manual de limiares baseado no limite de crédito, reduzindo o prejuízo para R$ -1,8 Milhões.

Cenário 2 (Profit Curve - Ponto Ótimo): Otimização matemática do limiar de decisão (Threshold) do modelo. Ao calibrar o corte de decisão para 56%, o modelo maximizou a rentabilidade, convertendo o prejuízo em um lucro projetado de R$ 32,7 Milhões.

💡 Conclusões

Enquanto a Árvore de Decisão apresentou a detecção mais agressiva de calotes (maior Recall), os modelos de Ensemble (Random Forest e Gradient Boosting) provaram ser os melhores em ordenar os clientes por risco de crédito (maior AUC). A análise de Profit Curve comprovou que a aplicação de IA, aliada ao ajuste fino do limiar de decisão, é capaz de transformar uma operação deficitária em um negócio altamente lucrativo.

🛠️ Tecnologias Utilizadas

Linguagem: Python

Manipulação e Análise de Dados: Pandas, NumPy

Visualização: Matplotlib, Seaborn

Machine Learning: Scikit-Learn

Ambiente: Google Colab

🚀 Como Executar o Projeto

Clone o repositório:

git clone https://github.com/neobaobr/analise_de_credito.git


Abra o notebook .ipynb em seu ambiente local (Jupyter) ou na nuvem (Google Colab).

O script está configurado para buscar automaticamente o arquivo UCI_Credit_Card.csv no diretório local ou baixá-lo diretamente da fonte oficial.

Execute todas as células (Run All) sequencialmente.
