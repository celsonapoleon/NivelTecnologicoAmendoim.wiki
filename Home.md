Welcome to the NivelTecnologicoAmendoim wiki!

# Fuzzy Inference System for Technological Level Assessment in Peanut Production

[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![MatLab](https://img.shields.io/badge/Tech-MatLab-blue)
![Fuzzy Logic](https://img.shields.io/badge/Concept-Fuzzy_Logic-brightgreen)

## Overview

This repository contains a **Fuzzy Inference System (FIS)** application developed in **MatLab**. The main objective of this tool is to identify a **Technological Level Index (TLI)** adopted by rural producers in peanut production. By analyzing data from different aspects of production, the system uses fuzzy logic to provide a comprehensive assessment of the technological level implemented.

## Context and Motivation

The development of this FIS arose from a scientific research project dedicated to identifying the indicators and the technological level index of peanut producers located in the interior of the **State of São Paulo**, the main peanut producing and exporting region in Brazil. The research involved data collection through questionnaires applied to **25 producers** in the region of Tupã and surrounding areas.

The structured questionnaire contained **62 questions**, organized into **eight thematic groups**: Demographics; Soil and Climate; Planting; Inputs; Machinery; Equipment; Harvesting and Storage; and Management and Marketing. From these, **five groups** were selected as the basis for defining the technological indicators and estimating the innovation indices:

* **Self-Propelled Sprayer** (Machinery)
* **Equipment**
* **Inputs**
* **Storage** (Harvesting and Storage)
* **Management** (Management and Marketing)

The research also involved statistical analyses, including **simple linear regression** and **Ordinary Least Squares (OLS) estimation**, according to the following formulas:

$\qquad i. \quad y_i = \beta_0 + \beta_1 x_i + \epsilon_i$

$\qquad ii. \quad \hat{y} = \hat{\beta}_0 + \hat{\beta}_1 x$

$\qquad iii. \quad \hat{\beta}_1 = \frac{\sum_{i=1}^{n}(x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^{n}(x_i - \bar{x})^2} \quad or \quad \hat{\beta}_1 = \frac{Cov(x,y)}{Var(x)}$

$\qquad iv. \quad let \quad S_{xx} = \sum_{i=1}^{n}(x_i - \bar{x})^2$

$\qquad v. \quad \hat{\beta}_0 = \bar{y} - \hat{\beta}_1 \bar{x}$

$\qquad vi. \quad SSR = \sum_{i=1}^{n}(\hat{y}_i - \bar{y})^2$

(DOANE; SEWARD, 2014; MALMIR et al., 2017; SICHE et al., 2007)

The application of this FIS aims to provide a practical and intuitive tool, based on the results of this research, so that researchers, extension agents, and producers themselves can assess the level of technology adoption in peanut production.

## Main Features

* **Graphical Interface in MatLab:** A user interface developed in the MatLab environment to facilitate data input and visualization of the technological level index results.
* **Fuzzification of Input Variables:** The input data for the five indicators are converted into fuzzy linguistic variables using **trapezoidal Membership Functions (MFs)**:
    1.  **Self-Propelled Sprayer:** Low (MF1), High (MF2) - Domain: $[a_1, b_1]$
        * Low (MF1): `trapmf([-0.82 -0.18 0.4 0.6])`
        * High (MF2): `trapmf([0.4 0.6 1.1 1.9])`
    2.  **Equipment:** Low (MF1), Medium (MF2), High (MF3) - Domain: $[a_2, b_2]$
        * Low (MF1): `trapmf([-0.375 -0.04167 0.04167 0.4])`
        * Medium (MF2): `trapmf([0.3 0.4 0.6 0.7])`
        * High (MF3): `trapmf([0.5862 0.6662 1.609 9.068])`
    3.  **Inputs:** Low (MF1), Medium (MF2), High (MF3) - Domain: $[a_3, b_3]$
        * Low (MF1): `trapmf([-0.3 -0.04 0.294973544973545 0.398])`
        * Medium (MF2): `trapmf([0.3 0.398 0.599 0.69973544973545])`
        * High (MF3): `trapmf([0.604 0.7 1.04 1.38])`
    4.  **Storage:** Simple (MF1), Medium (MF2), Better (MF3), Optimal (MF4) - Domain: $[a_4, b_4]$
        * Simple (MF1): `trapmf([-0.3 -0.0333 0.2 0.3])`
        * Medium (MF2): `trapmf([0.2 0.3 0.4 0.6])`
        * Better (MF3): `trapmf([0.4 0.6 0.7 0.8])`
        * Optimal (MF4): `trapmf([0.7 0.8 1.033 1.3])`
    5.  **Management:** Low (MF1), Medium (MF2), High (MF3) - Domain: $[a_5, b_5]$
        * Low (MF1): `trapmf([-0.3 -0.0417 0.3 0.4])`
        * Medium (MF2): `trapmf([0.3 0.4 0.6 0.7])`
        * High (MF3): `trapmf([0.6 0.7 1.042 1.375])`
* **Fuzzy Rule Base:** Implements a base of **216 inference rules** ("IF-THEN") that relate the fuzzified input variables to the output variable. The rules were defined based on the characteristics of the input variables and the metrics structured for the assessment of the technological level.
* **Output Variable:** The **Technological Level** is defined by five linguistic terms with trapezoidal membership functions:
    * Very Low (MF1): `trapmf([-0.225 -0.025 0.1 0.2])`
    * Low (MF2): `trapmf([0.1 0.25 0.3 0.4])`
    * Medium (MF3): `trapmf([0.3 0.4 0.6 0.8])`
    * High (MF4): `trapmf([0.5 0.7 0.85 0.9])`
    * Very High (MF5): `trapmf([0.8 0.9 1.025 1.225])`
* **Fuzzy Inference (Mamdani):** The system uses the Mamdani linguistic inference method to aggregate the outputs of the fuzzy rules.
* **Defuzzification (Cent

# Sistema de Inferência Fuzzy para Avaliação do Nível Tecnológico na Produção de Amendoim

[![Licença](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![MatLab](https://img.shields.io/badge/Tech-MatLab-blue)
![Fuzzy Logic](https://img.shields.io/badge/Concept-Fuzzy_Logic-brightgreen)

## Visão Geral

Este repositório contém uma aplicação de **Sistema de Inferência Fuzzy (SIF)** desenvolvida em **MatLab**. O objetivo principal desta ferramenta é identificar um **Índice de Nível Tecnológico (INT)** adotado por produtores rurais na produção de amendoim. Ao analisar dados de diferentes aspectos da produção, o sistema utiliza a lógica fuzzy para fornecer uma avaliação abrangente do nível tecnológico implementado.

## Contexto e Motivação

O desenvolvimento deste SIF surgiu no contexto de uma pesquisa científica dedicada à identificação dos indicadores e do índice de nível tecnológico dos produtores de amendoim localizados no interior do **Estado de São Paulo**, a principal região produtora e exportadora de amendoim do Brasil. A pesquisa envolveu a coleta de dados através de questionários aplicados a **25 produtores** da região de Tupã e arredores.

O questionário estruturado continha **62 questões**, organizadas em **oito grupos temáticos**: Demográficos; Solo e Clima; Plantio; Insumos; Máquinas; Equipamentos; Colheita e Armazenagem; e Gestão e Comercialização. Destes, **cinco grupos** foram selecionados como base para a definição dos indicadores tecnológicos e a estimação dos índices de inovação:

* **Pulverizador Automotriz** (Máquinas)
* **Equipamentos**
* **Insumos**
* **Armazenagem** (Colheita e Armazenagem)
* **Gestão** (Gestão e Comercialização)

A pesquisa também envolveu análises estatísticas, incluindo **regressão linear simples** e **estimação por Mínimos Quadrados Ordinários (MQO)**, conforme as seguintes fórmulas:

$\qquad i. \quad y_i = \beta_0 + \beta_1 x_i + \epsilon_i$

$\qquad ii. \quad \hat{y} = \hat{\beta}_0 + \hat{\beta}_1 x$

$\qquad iii. \quad \hat{\beta}_1 = \frac{\sum_{i=1}^{n}(x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^{n}(x_i - \bar{x})^2} \quad ou \quad \hat{\beta}_1 = \frac{Cov(x,y)}{Var(x)}$

$\qquad iv. \quad seja \quad S_{xx} = \sum_{i=1}^{n}(x_i - \bar{x})^2$

$\qquad v. \quad \hat{\beta}_0 = \bar{y} - \hat{\beta}_1 \bar{x}$

$\qquad vi. \quad SQReg = \sum_{i=1}^{n}(\hat{y}_i - \bar{y})^2$

(DOANE; SEWARD, 2014; MALMIR et al., 2017; SICHE et al., 2007)

A aplicação deste SIF visa fornecer uma ferramenta prática e intuitiva, baseada nos resultados desta pesquisa, para que pesquisadores, extensionistas e produtores possam avaliar o nível de adoção de tecnologias na produção de amendoim.

## Funcionalidades Principais

* **Interface Gráfica em MatLab:** Uma interface de usuário desenvolvida no ambiente MatLab para facilitar a entrada de dados e a visualização dos resultados do índice de nível tecnológico.
* **Fuzzificação das Variáveis de Entrada:** Os dados de entrada para os cinco indicadores são convertidos em variáveis linguísticas fuzzy utilizando **Funções de Pertinência (MF) trapezoidais**:
    1.  **Pulverizador Automotriz:** Baixo (MF1), Alto (MF2) - Domínio: $[a_1, b_1]$
        * Baixo (MF1): `trapmf([-0.82 -0.18 0.4 0.6])`
        * Alto (MF2): `trapmf([0.4 0.6 1.1 1.9])`
    2.  **Equipamentos:** Baixo (MF1), Médio (MF2), Alto (MF3) - Domínio: $[a_2, b_2]$
        * Baixo (MF1): `trapmf([-0.375 -0.04167 0.04167 0.4])`
        * Médio (MF2): `trapmf([0.3 0.4 0.6 0.7])`
        * Alto (MF3): `trapmf([0.5862 0.6662 1.609 9.068])`
    3.  **Insumos:** Baixo (MF1), Médio (MF2), Alto (MF3) - Domínio: $[a_3, b_3]$
        * Baixo (MF1): `trapmf([-0.3 -0.04 0.294973544973545 0.398])`
        * Médio (MF2): `trapmf([0.3 0.398 0.599 0.69973544973545])`
        * Alto (MF3): `trapmf([0.604 0.7 1.04 1.38])`
    4.  **Armazenagem:** Simples (MF1), Médio (MF2), Melhor (MF3), Ótimo (MF4) - Domínio: $[a_4, b_4]$
        * Simples (MF1): `trapmf([-0.3 -0.0333 0.2 0.3])`
        * Médio (MF2): `trapmf([0.2 0.3 0.4 0.6])`
        * Melhor (MF3): `trapmf([0.4 0.6 0.7 0.8])`
        * Ótimo (MF4): `trapmf([0.7 0.8 1.033 1.3])`
    5.  **Gestão:** Baixo (MF1), Médio (MF2), Alto (MF3) - Domínio: $[a_5, b_5]$
        * Baixo (MF1): `trapmf([-0.3 -0.0417 0.3 0.4])`
        * Médio (MF2): `trapmf([0.3 0.4 0.6 0.7])`
        * Alto (MF3): `trapmf([0.6 0.7 1.042 1.375])`
* **Base de Regras Fuzzy:** Implementa uma base de **216 regras de inferência** ("SE-ENTÃO") que relacionam as variáveis de entrada fuzzificadas com a variável de saída. As regras foram definidas com base nas características das variáveis de entrada e nas métricas estruturadas para a avaliação do nível tecnológico.
* **Variável de Saída:** O **Nível Tecnológico** é definido por cinco termos linguísticos com funções de pertinência trapezoidais:
    * Muito Baixo (MF1): `trapmf([-0.225 -0.025 0.1 0.2])`
    * Baixo (MF2): `trapmf([0.1 0.25 0.3 0.4])`
    * Médio (MF3): `trapmf([0.3 0.4 0.6 0.8])`
    * Alto (MF4): `trapmf([0.5 0.7 0.85 0.9])`
    * Muito Alto (MF5): `trapmf([0.8 0.9 1.025 1.225])`
* **Inferência Fuzzy (Mamdani):** O sistema utiliza o método de inferência linguística de Mamdani para agregar as saídas das regras fuzzy.
* **Defuzzificação (Centroide):** O método do centroide é empregado para converter o conjunto fuzzy de saída em um valor numérico representativo do Índice de Nível Tecnológico. Este valor é apresentado em percentual, facilitando a interpretação do nível de adoção de tecnologia.
* **Arquitetura ANFIS/FIS:** O sistema foi estruturado no software MatLab utilizando a arquitetura ANFIS (Adaptive Neuro-Fuzzy Inference System) / FIS (Fuzzy Inference System).

## Como Usar

1.  **Pré-requisitos:** Certifique-se de ter o **MatLab** instalado em seu sistema.
2.  **Download:** Clone ou faça o download deste repositório.
3.  **Abrir no MatLab:** Navegue até a pasta do repositório no MatLab e abra o arquivo principal da aplicação (geralmente com extensão `.m` ou `.fig`, dependendo se possui interface gráfica).
4.  **Entrada de Dados:** Utilize a interface gráfica (se disponível) para inserir os valores correspondentes aos cinco indicadores de entrada para o produtor que deseja avaliar.
5.  **Executar:** Execute a aplicação para obter o Índice de Nível Tecnológico (INT) como um valor percentual.
6.  **Interpretação:** O valor de saída representa o nível tecnológico do produtor, variando de "Muito Baixo" a "Muito Alto", conforme definido pelas funções de pertinência da variável de saída.

## Contribuição

Contribuições são bem-vindas! Se você tiver sugestões de melhorias, identificou algum problema ou deseja adicionar novas funcionalidades, sinta-se à vontade para abrir uma issue ou enviar um pull request.

## Licença

Este projeto está licenciado sob a licença **MIT**. Consulte o arquivo `LICENSE` para obter mais detalhes.

## Informações de Contato

[Prof. Celso Napoleon/[São Paulo State University (UNESP)](https://www.tupa.unesp.br/)]
[celso.silva@unesp.br] [celsonapoleon@gmail.com]
[[Celso Napoleon](https://www.linkedin.com/in/celsonapoleon/)]

## Referências

* DOANE, D. P.; SEWARD, L. E. *Applied Statistics in Business and Economics*. 8th ed. McGraw-Hill Education, 2014.
* MALMIR, M.; ZAREI, M.; GHORBANI, M. A. Developing a model for evaluating the technological innovation capability of agricultural SMEs in Iran. *Journal of Agricultural Science and Technology*, v. 19, n. 1, p. 173-186, 2017. ([Link para o artigo, se disponível])
* SICHE, R.; AGUILAR, M. A.; GONZÁLEZ, J. L. An indicator of sustainable development based on fuzzy logic. *Ecological Economics*, v. 60, n. 1, p. 155-166, 2007. 

