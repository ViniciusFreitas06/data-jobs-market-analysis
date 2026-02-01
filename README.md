# 📊 Análise de Skills Técnicas em Vagas de Emprego

## 📌 Objetivo do Projeto

Este projeto tem como objetivo analisar **quais habilidades técnicas são mais mencionadas em descrições de vagas de emprego**, com foco em áreas relacionadas a **Dados, BI, Machine Learning e Cloud**.

A ideia é entender:
- Quais skills aparecem com mais frequência nas vagas
- Quantas vagas mencionam pelo menos uma habilidade técnica
- O quão explícitas são as exigências técnicas nas descrições analisadas

---

## 📂 Base de Dados

Os dados utilizados consistem em descrições de vagas previamente coletadas e tratadas, armazenadas no arquivo:

data/processed/jobs_processed.csv


Principais colunas utilizadas:
- `title`: título da vaga  
- `description`: descrição textual da vaga  

---

## 🛠️ Tecnologias Utilizadas

- Python  
- Pandas  
- Matplotlib  
- Jupyter Notebook  

---

## 🧠 Metodologia

1. Definição de um conjunto de skills técnicas relevantes para a área de dados:
   - Python
   - SQL
   - Excel
   - Power BI
   - Tableau
   - Pandas
   - NumPy
   - Estatística
   - Machine Learning
   - Cloud (AWS, Azure, GCP)

2. Busca por palavras-chave nas descrições das vagas utilizando correspondência de texto (`str.contains`).

3. Criação de:
   - Um ranking de frequência das skills
   - Colunas booleanas indicando a presença ou ausência de cada skill
   - Uma flag indicando se a vaga possui **ao menos uma skill técnica**

---

## 📈 Principais Análises

### 🔹 Frequência de Skills Técnicas

Foi gerado um ranking mostrando quantas vezes cada habilidade técnica aparece nas descrições das vagas.

Os resultados foram salvos em:

data/analytics/skills_frequency.csv


Esse ranking permite identificar quais habilidades são mais frequentemente citadas no conjunto de vagas analisado.

---

### 🔹 Vagas com Skills Técnicas vs. Vagas Genéricas

As vagas foram classificadas em dois grupos:
- Vagas que mencionam pelo menos uma skill técnica
- Vagas que não mencionam nenhuma skill técnica explícita

Essa análise ajuda a entender o nível de detalhamento técnico das descrições.

---

### 🔹 Análise por Vaga

Também foi possível identificar, para cada vaga individualmente:
- Quais skills técnicas são mencionadas
- Quais vagas possuem perfil mais técnico

Exemplo de análise:
- Título da vaga
- Colunas booleanas indicando presença de cada skill

---

## 📊 Visualização

Foi utilizado um gráfico de barras para representar a frequência das skills técnicas nas vagas analisadas, facilitando a interpretação visual dos resultados.

---

## 🔍 Principais Insights

- A maioria das vagas analisadas não menciona explicitamente habilidades técnicas.
- Algumas skills aparecem com mais frequência, enquanto outras tecnologias comuns na área de dados são pouco citadas.
- Isso pode indicar descrições de vagas mais genéricas ou uma base de dados ainda limitada.

---

## 🚀 Possíveis Próximos Passos

- Ampliar a coleta de vagas para obter resultados mais representativos
- Analisar skills combinando **título + descrição**
- Agrupar habilidades por categorias (Dados, BI, ML, Cloud)
- Aplicar análise de texto mais avançada (TF-IDF, NLP)
- Criar dashboards interativos no Power BI

---

## 📌 Conclusão

Mesmo com uma base de dados reduzida, o projeto demonstra uma abordagem prática de **análise exploratória de dados aplicada ao mercado de trabalho**, utilizando Python e Pandas para extrair insights relevantes a partir de dados textuais.
