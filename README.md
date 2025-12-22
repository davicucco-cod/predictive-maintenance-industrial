# Industrial Predictive Maintenance System

## Sobre o Projeto
Este projeto simula um cenário de **Indústria 4.0**, onde dados de sensores IoT (Temperatura, Vibração e Rotação) são utilizados para prever falhas em maquinário pesado antes que elas ocorram.

O objetivo foi desenvolver um modelo de Machine Learning capaz de classificar o status da máquina e gerar alertas automáticos para a equipe de manutenção, reduzindo o *downtime* (tempo de parada) não planejado.

## Resultados Alcançados
* **Acurácia do Modelo:** 99%
* **Precisão (Classe de Falha):** 100% (Zero falsos positivos)
* **Principal Insight:** A análise de *Feature Importance* revelou que a **Rotação (RPM)** é o indicador mais crítico para prever a quebra, superando a vibração e temperatura neste cenário específico.

## Tecnologias Utilizadas
* **Python** (Linguagem principal)
* **Pandas & Scikit-learn** (Manipulação de dados e Modelagem)
* **Random Forest Classifier** (Algoritmo de Classificação)
* **Joblib** (Deploy/Serialização do modelo)
* **Excel Integration** (Exportação de relatórios gerenciais)

## Estrutura dos Arquivos
* `notebook.ipynb`: O código completo com a análise exploratória, treino e validação.
* `Relatorio_Manutencao.xlsx`: Exemplo de saída do sistema para gestores.
* `modelo.pkl`: O modelo treinado pronto para uso em produção.

---
*Desenvolvido por Davi Duarte Cucco como projeto prático de Data Science | [LinkedIn]([www.linkedin.com/in/davi-duarte-cucco-8b272a238](https://www.linkedin.com/in/davi-duarte-cucco-8b272a238/?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=ios_app))*
