# 🎃 Classificação de Sementes de Abóbora com Aprendizado de Máquina

> Reprodução e extensão do estudo de Koklu et al. (2021) utilizando Regressão Logística, Floresta Aleatória e seleção de variáveis por Stepwise.

---

## 📋 Visão Geral do Projeto

### Contexto e Problema Abordado

A Turquia produz cerca de **365 mil toneladas** de abóbora por ano. Entre as diversas variedades cultivadas, destacam-se as cultivares **Ürgüp Sivrisi** e **Çerçevelik**, amplamente utilizadas na confeitaria. A classificação correta dessas variedades é um elo importante na identificação de recursos de germoplasma, podendo melhorar a pureza das variedades e aumentar o rendimento das colheitas.

As técnicas tradicionais de inspeção manual são trabalhosas, consomem muito tempo e estão sujeitas a erros humanos. Visualmente, as duas variedades são difíceis de distinguir a olho nu, o que torna a classificação automatizada uma solução relevante.

### Objetivo Principal

Reproduzir duas técnicas de aprendizado de máquina (Regressão Logística e Floresta Aleatória) para a classificação de sementes de abóbora com base em características morfológicas, conforme o estudo original de Koklu et al. (2021), e adicionalmente aplicar o método **Stepwise** à Regressão Logística para redução de dimensionalidade, comparando os resultados obtidos.

---

## 🗂️ Metodologia

### Descrição dos Dados

O conjunto de dados contém características morfológicas extraídas de fotografias de sementes de abóbora, obtidas por meio de um dispositivo de aquisição de imagem desenvolvido especificamente para o estudo original. O dispositivo consiste em uma câmera com mecanismo de iluminação posicionada sobre uma caixa fechada para impedir a entrada de luz externa.

| Atributo         | Valor                          |
|------------------|-------------------------------|
| Total de amostras | 2.500                         |
| Classe 0 (Çerçevelik) | 1.300 amostras           |
| Classe 1 (Ürgüp Sivrisi) | 1.200 amostras        |
| Número de features | 12 características morfológicas |
| Linguagem        | Python 3.11                   |

As **12 características morfológicas** extraídas por pixel das imagens são:

1. Área
2. Perímetro
3. Comprimento do Eixo Maior
4. Comprimento do Eixo Menor
5. Área Convexa
6. Diâmetro Equivalente
7. Excentricidade
8. Solidez
9. Extensão
10. Circularidade
11. Razão de Aspecto
12. Compacidade

### Pré-processamento

- Os dados foram divididos em **70% treino** e **30% teste**.
- Valores fora dos limites do boxplot foram mantidos no conjunto de dados, pois foram considerados representações morfológicas legítimas das sementes — sua remoção poderia comprometer a acurácia dos modelos.
- Foi calculada a **correlação de Pearson** entre as variáveis, identificando forte multicolinearidade entre algumas features.

### Justificativas das Escolhas Metodológicas

- A **Regressão Logística** foi escolhida por ser um método amplamente utilizado, interpretável e adequado para problemas de classificação binária.
- A **Floresta Aleatória** foi escolhida por sua robustez, capacidade de lidar com multicolinearidade e por geralmente superar métodos baseados em árvore única.
- O método **Stepwise** foi aplicado para reduzir a dimensionalidade e mitigar o problema de multicolinearidade identificado na análise de correlação.

---

## 🤖 Modelos Utilizados

### 1. Regressão Logística (RL)

A Regressão Logística assume uma relação linear entre a variável dependente e as variáveis independentes. A variável dependente é restringida ao intervalo [0, 1] por uma função logística, representando a probabilidade de pertencer a uma classe:

$$p(x) = \frac{1}{1 + e^{-(\beta_0 + \beta_1 x_1 + \beta_2 x_2 + \ldots + \beta_t x_t)}}$$

- **Entrada:** 12 características morfológicas
- **Saída:** Probabilidade de pertencer à classe Ürgüp Sivrisi ou Çerçevelik

### 2. Regressão Logística com Stepwise (RL + Stepwise)

O método Stepwise realiza seleção automática de variáveis, adicionando ou removendo features iterativamente com base no valor-p (limiar de 5%). O processo finaliza quando nenhuma variável restante é estatisticamente significativa.

**Variáveis selecionadas pelo Stepwise:**

| Iteração | Variável Adicionada |
|----------|---------------------|
| 1ª       | Excentricidade      |
| 2ª       | Compacidade         |
| 3ª       | Solidez             |
| 4ª       | Razão de Aspecto    |

O modelo final utilizou apenas **4 das 12 variáveis originais**.

### 3. Floresta Aleatória (RF — Random Forest)

A Floresta Aleatória é um método de aprendizado em conjunto (*ensemble*) que constrói múltiplas árvores de decisão descorrelacionadas durante o treinamento. Cada árvore é treinada com um subconjunto aleatório de variáveis e amostras (técnica *bootstrap*). A predição final é determinada pela maioria dos votos entre todas as árvores.

**Vantagens:**
- Reduz a variância geral do modelo
- Restringe o overfitting
- Geralmente supera árvores de decisão individuais

---

## 📊 Resultados

### Métricas de Avaliação

| Classe | Métrica   | RL   | RL Stepwise | RF       |
|--------|-----------|------|-------------|----------|
| 0      | Precision | 0.86 | 0.84        | **0.89** |
|        | Recall    | **0.91** | 0.88    | 0.89     |
|        | F1-Score  | 0.88 | 0.86        | **0.89** |
| 1      | Precision | **0.89** | 0.86    | 0.88     |
|        | Recall    | 0.84 | 0.82        | **0.88** |
|        | F1-Score  | 0.86 | 0.84        | **0.88** |

**Acurácia geral:**
- Floresta Aleatória: **88%**
- Regressão Logística: **87%**
- RL com Stepwise: **85%**

### Interpretação dos Resultados

- A **Floresta Aleatória** apresentou o melhor desempenho geral, com acurácia de 88% e métricas de precision, recall e F1-Score ligeiramente superiores.
- A **Regressão Logística** completa (87%) superou a versão com Stepwise (85%), indicando que a redução de dimensionalidade teve um custo marginal de desempenho.
- As variáveis com maior poder discriminativo identificadas no histograma foram: **Compactação, Razão de Aspecto, Circularidade, Excentricidade e Comprimento do Eixo Principal**.
- O problema de **multicolinearidade** não foi completamente solucionado pelo Stepwise, possivelmente porque todas as variáveis derivam da morfologia das sementes e são intrinsecamente correlacionadas.

---

## 🔍 Conclusões

### Insights Principais

- Características morfológicas extraídas de imagens são suficientes para classificar as duas variedades de sementes de abóbora com acurácia superior a 85%.
- A Floresta Aleatória é o modelo mais adequado para este problema, apresentando melhor equilíbrio entre precision e recall.
- O método Stepwise reduz o modelo de 12 para 4 variáveis com perda mínima de desempenho (2 pontos percentuais), o que pode ser vantajoso em cenários com restrição computacional.

### Limitações do Estudo

- A multicolinearidade entre as variáveis morfológicas não foi completamente resolvida, pois todas derivam da mesma fonte (morfologia das sementes).
- O estudo se limita a duas variedades de sementes de abóbora.
- Não foram exploradas técnicas de aumento de dados ou validação cruzada.

### Possíveis Melhorias Futuras

- Adição de novas variáveis como **textura** e **cor** das sementes para aumentar a acurácia.
- Utilização de métodos mais avançados como **visão computacional** e redes neurais convolucionais (CNN).
- Aplicação de técnicas de validação cruzada (k-fold) para avaliação mais robusta.
- Exploração de outros algoritmos como SVM, XGBoost ou redes neurais.
- Extensão para classificação de outras variedades de sementes.

---

## ▶️ Como Reproduzir

### Pré-requisitos

- Python 3.11+
- Jupyter Notebook ou Google Colab

### Dependências

Instale as dependências necessárias:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

| Biblioteca    | Uso                                      |
|---------------|------------------------------------------|
| `pandas`      | Manipulação e análise de dados           |
| `numpy`       | Operações numéricas                      |
| `matplotlib`  | Visualizações (boxplot, histograma)      |
| `seaborn`     | Visualizações (heatmap de correlação)    |
| `scikit-learn`| Modelos de ML e métricas de avaliação    |
| `scipy`       | Testes estatísticos (Stepwise)           |

### Passo a Passo

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/Antonioufrrj/Pumpkin_Seeds.git
   cd Pumpkin_Seeds
   ```

2. **Obtenha o dataset:**
   - O dataset original está disponível no estudo de Koklu et al. (2021) ou pode ser obtido no [UCI Machine Learning Repository](https://archive.ics.uci.edu/).

3. **Execute o notebook:**
   ```bash
   jupyter notebook sementes.ipynb
   ```
   Ou abra diretamente no [Google Colab](https://colab.research.google.com/).

4. **Siga a ordem das células:**
   - Carregamento e exploração dos dados
   - Análise exploratória (boxplot, histograma, correlação de Pearson)
   - Seleção de variáveis por Stepwise
   - Treinamento dos modelos (RL, RL + Stepwise, RF)
   - Avaliação e comparação dos resultados (matrizes de confusão, métricas)

---

## 📚 Referência

Este projeto reproduz e estende o seguinte estudo:

> Koklu, M., Sarigil, S., Ozbek, O.: **The use of machine learning methods in classification of pumpkin seeds (Cucurbita pepo L.)**. *Genetic Resources and Crop Evolution*, **68**(7), 2713–2726 (2021).

---

## 📄 Licença

Este projeto está disponível para uso livre, cópia e distribuição, desde que a fonte seja devidamente citada:

```
Antonio Carlos da Silva. Classificação de Sementes de Abóbora utilizando Aprendizado de Máquina.
DEMAT, UFRRJ, Seropédica, RJ, Brasil. 2024.
Baseado em: Koklu et al. (2021), Genetic Resources and Crop Evolution, 68(7), 2713–2726.
```

> ⚠️ Este projeto é de caráter acadêmico. Qualquer uso deve citar tanto este repositório quanto o artigo original de Koklu et al. (2021).

---

*Desenvolvido por [Antonio Carlos da Silva](https://github.com/Antonioufrrj) — DEMAT, UFRRJ, Seropédica, RJ, Brasil.*
