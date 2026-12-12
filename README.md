# Detecção de fraude em cartão de crédito

Projeto do desafio da DIO: achar fraude em transações reais de cartão. O notebook é o [deteccao_fraude.ipynb](deteccao_fraude.ipynb).

## O problema

Só 0.167% das transações são fraude. Um código que devolve "não é fraude" pra tudo tem 99.83% de acurácia e não serve pra nada. Por isso olho a classe 1: recall (quantas fraudes achei), precisão (quantos alertas eram fraude mesmo), F1 e PR-AUC.

## Preparação dos dados

- A base é lida direto do link do TensorFlow. O CSV não vai pro repositório porque passa do limite do GitHub.
- Removi 1081 linhas repetidas antes de separar os conjuntos.
- `log1p` no valor, hora do dia no lugar de `Time` e uma contagem de transações nos últimos 60 segundos.
- Treino, validação e teste (60/20/20) com `stratify`, e `StandardScaler` dentro do `Pipeline`.

## Comparação dos modelos

Validação, limiar 0,5:

|                                      |   recall |   precisão |    F1 |   PR-AUC |
|:-------------------------------------|---------:|-----------:|------:|---------:|
| Regressão logística (balanced)       |    0.872 |      0.051 | 0.097 |    0.695 |
| Logística (grid)                     |    0.872 |      0.054 | 0.102 |    0.668 |
| Undersampling + logística            |    0.851 |      0.045 | 0.085 |    0.606 |
| Undersampling + Random Forest        |    0.84  |      0.064 | 0.119 |    0.684 |
| XGBoost (grid)                       |    0.819 |      0.185 | 0.301 |    0.708 |
| SMOTE (oversampling) + logística     |    0.798 |      0.357 | 0.493 |    0.688 |
| HistGradientBoosting                 |    0.798 |      0.434 | 0.562 |    0.697 |
| Random Forest (grid)                 |    0.777 |      0.768 | 0.772 |    0.719 |
| SMOTE (oversampling) + Random Forest |    0.777 |      0.912 | 0.839 |    0.793 |
| XGBoost                              |    0.755 |      0.91  | 0.826 |    0.794 |
| Random Forest (balanced)             |    0.723 |      0.895 | 0.8   |    0.775 |
| Regressão logística                  |    0.532 |      0.847 | 0.654 |    0.699 |

Os cinco modelos iniciais com limiar 0,3:

|                                |   recall |   precisão |    F1 |   PR-AUC |
|:-------------------------------|---------:|-----------:|------:|---------:|
| Regressão logística (balanced) |    0.894 |      0.027 | 0.052 |    0.695 |
| HistGradientBoosting           |    0.809 |      0.255 | 0.388 |    0.697 |
| Random Forest (balanced)       |    0.777 |      0.88  | 0.825 |    0.775 |
| XGBoost                        |    0.755 |      0.845 | 0.798 |    0.794 |
| Regressão logística            |    0.617 |      0.841 | 0.712 |    0.699 |

### Undersampling ou oversampling?

Recall médio: undersampling 0.846 (precisão 0.055) e SMOTE 0.787 (precisão 0.635). Recall alto com precisão baixa quer dizer muito cliente honesto sendo barrado, então os dois números precisam ser lidos juntos.

### GridSearchCV (escolha pelo recall)

- Logística (grid): `{'C': 0.01}`
- XGBoost (grid): `{'learning_rate': 0.03, 'max_depth': 3.0, 'scale_pos_weight': 598.419}`
- Random Forest (grid): `{'max_depth': 6.0, 'min_samples_leaf': 10.0}`

## Limiar escolhido

Fiquei com **XGBoost** (maior PR-AUC na validação) e limiar **0.65** (maior F2 na validação).

No teste, que não entrou em nenhuma escolha:

|             |   recall |   precisão |    F1 |
|:------------|---------:|-----------:|------:|
| limiar 0.30 |    0.832 |      0.919 | 0.873 |
| limiar 0.50 |    0.821 |      0.929 | 0.872 |
| limiar 0.65 |    0.811 |      0.951 | 0.875 |

Com o limiar 0.65 o modelo pegou 77 de 95 fraudes e deu 4 alarmes falsos.

## O que o SHAP mostrou

As variáveis que mais pesaram: V14, V4, V12, V10, V3. Na fraude mais evidente do teste, o que mais empurrou a decisão foi V14, V12, V10.

Como V1 a V28 passaram por PCA, sei quais colunas pesam, mas não o que cada uma representa. Num banco de verdade essa explicação precisaria das variáveis originais.

## O que fiz diferente da Expert

- Separei um conjunto de validação pra escolher o limiar, em vez de decidir olhando o teste.
- Escolhi o limiar por F2 e comparei com 0,3 e 0,5.
- Tirei duplicadas e criei a contagem de transações no último minuto.
- Testei undersampling, SMOTE e HistGradientBoosting.
- Levei o Random Forest pro Pipeline e pro GridSearchCV.

## Como rodar

Abra o notebook no Google Colab e use *Ambiente de execução > Executar tudo*.

