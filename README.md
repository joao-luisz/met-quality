# met-quality

Pipeline de qualidade de dados para estações meteorológicas: valida leituras de sensores, calcula um score de qualidade por estação e gera uma fila de manutenção priorizada para a equipe de campo.

## Visão geral

Dados de estações meteorológicas alimentam análises e decisões operacionais, mas falhas de sensor, lacunas de transmissão e valores implausíveis podem passar despercebidos em planilhas e relatórios. O **met-quality** automatiza essa conferência: cada leitura passa por um conjunto de checks, os problemas são consolidados por estação e o resultado vira uma lista acionável do que inspecionar primeiro.

## Base analisada

- **13.104 leituras** de estações meteorológicas processadas na análise local que deu origem a este projeto.
- Variáveis típicas de estação: vento, temperatura, umidade, pressão e precipitação, com registro temporal por leitura.

## Checks de qualidade

Cada leitura é avaliada por regras automatizadas, entre elas:

- **Completude** — campos obrigatórios ausentes ou vazios;
- **Duplicidades** — registros repetidos para a mesma estação e instante;
- **Faixas físicas plausíveis** — valores fora dos limites esperados para cada variável;
- **Saltos abruptos** — variações incompatíveis entre leituras consecutivas;
- **Sensor travado** — sequências longas de valores idênticos;
- **Consistência temporal** — lacunas e irregularidades na cadência de coleta.

## Score por estação

Os resultados dos checks são agregados em um **score de qualidade por estação**, que resume a confiabilidade dos dados de cada ponto de coleta. Estações com mais ocorrências — e ocorrências mais severas — recebem score menor, o que permite comparar a rede inteira em uma única visão e acompanhar a evolução ao longo do tempo.

## Fila de manutenção

A partir do score e da severidade dos problemas detectados, o projeto gera uma **fila de manutenção priorizada**: as estações que mais comprometem a qualidade dos dados aparecem primeiro, com o motivo da sinalização (por exemplo, sensor travado ou lacunas recorrentes). Assim, a equipe de campo planeja visitas pelo impacto nos dados, e não apenas pela ordem de chegada das reclamações.

## Saídas

- Relatório de ocorrências por check e por estação;
- Ranking de estações pelo score de qualidade;
- Fila de manutenção priorizada, pronta para virar ordem de serviço.

## Tecnologias

- Python para o pipeline de validação e agregação;
- SQL para consulta e consolidação das leituras;
- Git e GitHub para versionamento e documentação.

## Estado do projeto

Projeto desenvolvido e validado localmente sobre a base de 13.104 leituras. Este repositório documenta a metodologia — checks, score e priorização de manutenção — e serve como referência pública do trabalho.

## Autor

João Luis — dados e tecnologia, Fortaleza/CE.
