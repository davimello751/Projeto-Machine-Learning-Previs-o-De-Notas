# Projeto de Machine Learning — Previsão do Desempenho Acadêmico

Projeto acadêmico de comparação de modelos de aprendizado de máquina para estimar notas e analisar estratégias de identificação de registros com possível risco acadêmico.

**Trabalho relacionado ao artigo aceito no IV Seminário Internacional de Educação, Tecnologia e Desenvolvimento Humano (SIETDH 2026), GT 2 — Tecnologia, Inteligência Artificial e Sociedade.**

## Objetivos

- Estimar a nota final (`exam_score`) a partir de atributos acadêmicos e de engajamento.
- Comparar modelos de regressão: Rede Neural Artificial, Random Forest e XGBoost.
- Investigar estratégias de classificação de risco usando o limite de nota real inferior a 70 pontos.
- Comparar o uso de SMOTE, Random Undersampling e um limiar exploratório de previsão.

## Base de dados

O notebook utiliza `student_dataset_10000_rows.csv`, com 10.000 registros. São utilizados como atributos de entrada `study_hours`, `attendance`, `sleep_hours`, `internet_usage`, `assignments_completed` e `previous_score`. A variável-alvo da regressão é `exam_score`.

A coluna `placement_status` não é utilizada como entrada, pois representa uma classificação derivada da nota final e poderia causar vazamento de informação. A documentação disponível não permite identificar de forma completa a publicação ou o responsável original pela base. Portanto, os resultados devem ser interpretados como experimentos realizados nesse conjunto de dados, sem generalização automática para uma população estudantil real.

## Metodologia implementada no notebook

- Divisão dos dados: 70% treinamento, 20% teste e 10% validação (`random_state=42`).
- Padronização com `StandardScaler`, ajustado somente no conjunto de treinamento.
- Rede Neural de regressão com duas camadas ocultas (32 e 16 neurônios), ativação ReLU, saída linear, Adam e 40 épocas.
- Random Forest com `random_state=42`.
- XGBoost com 100 estimadores, `learning_rate=0.1` e `random_state=42`.
- Avaliação da regressão por RMSE no conjunto de teste.
- Classificação de risco definida por nota real inferior a 70.
- Experimentos adicionais com redes neurais de classificação treinadas com SMOTE e Random Undersampling aplicados somente ao conjunto de treinamento.
- Análise exploratória com limiar de previsão de 68 pontos, mantendo 70 como limite para a classificação real.

## Resultados registrados no artigo

### Regressão — RMSE

| Modelo | RMSE |
|---|---:|
| Rede Neural Artificial | 7,66 |
| XGBoost | 7,97 |
| Random Forest | 8,08 |

### Classificação de risco

As métricas foram calculadas sobre os 2.000 registros do conjunto de teste, considerando como risco acadêmico as notas reais inferiores a 70 pontos.

**Matrizes de confusão**

| Estratégia | VP | FN | FP | VN |
|---|---:|---:|---:|---:|
| Rede Neural (70) | 202 | 132 | 57 | 1.609 |
| Random Forest (70) | 193 | 141 | 58 | 1.608 |
| XGBoost (70) | 198 | 136 | 65 | 1.601 |
| Rede Neural + SMOTE | 288 | 46 | 239 | 1.427 |
| Rede Neural + Undersampling | 286 | 48 | 260 | 1.406 |
| Rede Neural (68) | 176 | 158 | 43 | 1.623 |

**Métricas de classificação**

| Estratégia | Acurácia | Precisão | Sensibilidade | F1-score |
|---|---:|---:|---:|---:|
| Rede Neural (70) | 90,55% | 77,99% | 60,48% | 68,13% |
| Random Forest (70) | 90,05% | 76,89% | 57,78% | 65,98% |
| XGBoost (70) | 89,95% | 75,29% | 59,28% | 66,33% |
| Rede Neural + SMOTE | 85,75% | 54,65% | 86,23% | 66,90% |
| Rede Neural + Undersampling | 84,60% | 52,38% | 85,63% | 65,00% |
| Rede Neural (68) | 89,95% | 80,37% | 52,69% | 63,65% |

*VP: verdadeiros positivos; FN: falsos negativos; FP: falsos positivos; VN: verdadeiros negativos.*

Os resultados mostram o compromisso entre sensibilidade e precisão: SMOTE e Undersampling identificaram mais registros de risco, mas também produziram mais falsos positivos. O limiar exploratório de 68 reduziu falsos positivos, mas também reduziu a sensibilidade.

## Limitações importantes

- Foi utilizada uma única divisão dos dados, sem validação cruzada.
- O limiar exploratório de 68 foi escolhido após comparação com 65 no próprio conjunto de teste. Por isso, seus resultados não constituem uma avaliação independente de um limiar previamente calibrado.
- A origem bibliográfica da base não está documentada de forma suficiente.
- A base é estática e não demonstra, por si só, que intervenções pedagógicas específicas reduziriam reprovação ou evasão.
- As previsões devem ser tratadas como indicadores de apoio à triagem, nunca como decisões definitivas sobre estudantes.

## Como executar

1. Abra `Trabalho_Machine_Learning.ipynb` no Google Colab.
2. Disponibilize o arquivo `student_dataset_10000_rows.csv` no ambiente do Colab.
3. Execute as células na ordem apresentada.

O notebook instala `livelossplot` durante a execução. As demais bibliotecas utilizadas incluem TensorFlow, pandas, NumPy, scikit-learn, Matplotlib, XGBoost e imbalanced-learn.

## Arquivos

- `Trabalho_Machine_Learning.ipynb` — notebook atualizado a partir da versão exportada do Google Colab.
- `README.md` — documentação do projeto e dos resultados descritos no artigo.

## Autoria

Davi Vinícius dos Santos Mello — Graduando em Análise e Desenvolvimento de Sistemas, UNINASSAU.

Orientador: Emanoel Guilherme Barros.
