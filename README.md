<h1 align="center">Óbito cardiovascular fora do serviço de saúde no Nordeste brasileiro</h1>

<p align="right">Pablo<br>Rodrigo</p>

Classificação de óbitos cardiovasculares do SIM/DataSUS (Nordeste) em ocorridos dentro ou fora do serviço de saúde.

## Compreensão do Problema

Morrer de uma doença cardiovascular em casa, na rua ou em outro local, sem chegar a um serviço de saúde, é um indicador indireto de falta de acesso ao atendimento. Nos dados do SIM para o Nordeste (2015–2019 e 2022–2024), 37,6% dos 782.515 óbitos cardiovasculares ocorreram fora do serviço de saúde, com proporção maior entre residentes do interior (39,6%) do que das capitais (29,2%).

O objetivo do projeto é identificar os fatores individuais e territoriais associados a esse desfecho, por meio de uma classificação binária supervisionada: para cada óbito cardiovascular (CID-10 I00–I99), a variável-alvo `fora_servico` indica se ele ocorreu fora do serviço de saúde (1) ou em hospital ou outro estabelecimento (0).

## Trabalhos Relacionados

1. ABREU, Sterffeson L. L. de; ABREU, Joana D’Arc M. F. de; BRANCO, Maria dos Remédios F. C.; SANTOS, Alcione M. dos. Óbitos Intra e Extra-Hospitalares por Infarto Agudo do Miocárdio nas Capitais Brasileiras. Arquivos Brasileiros de Cardiologia, v. 117, n. 2, p. 319-326, 2021.
2. MOREIRA, Humberto G.; BARRETO, Thiago C. Out-of-Hospital Excess Mortality From Cardiovascular Diseases During the COVID-19 Pandemic in Brazil. Cureus, v. 18, n. 5, 2026.
3. SILVA, Geovanna A.; SANTOS, Carlos H.; LEÃO-CORDEIRO, Jacqueline A. B.; SILVA, Antonio M. T. C. Temporal trends and regional disparities in mortality from acute myocardial infarction in Brazil: a time series study, 2015-2024. Epidemiologia e Serviços de Saúde, v. 35, 2026.
4. BARRIO, João V.; CABRAL, Rafael S. B.; SILVA, Sonia R. M. R.; VICTOR, Audêncio; AJALLA, Maria E. A.; SANTOS-PINTO, Cláudia D. B. et al. Cardiovascular disease mortality in a Central-West Brazilian capital: a spatial, temporal, and ecological analysis. PLoS One, v. 21, n. 9, 2026.
5. DUTRA, Amanda C.; SILVA, Lincoln L.; BORBA, Isadora M.; SANTOS, Amanda G. A.; MARQUEZONI, Diogo P.; BELTRAME, Matheus H. A. et al. Analysis of the Predictors of Mortality from Ischemic Heart Diseases in the Southern Region of Brazil: A Geographic Machine-Learning-Based Study. Global Heart, v. 19, n. 1, 2024.

## Entendimento dos Dados

Os dados são públicos e obtidos diretamente das fontes oficiais: declarações de óbito do SIM, habilitações dos estabelecimentos do CNES (ambos pelo FTP do DataSUS) e população e cadastro de municípios do IBGE. A ingestão foi adaptada do projeto [RodrigoVelez/mpti-cd_202601-projeto](https://github.com/RodrigoVelez/mpti-cd_202601-projeto) e organizada em arquitetura medalhão (Bronze, Prata e Ouro).

O dataset final (camada Ouro) tem 782.515 óbitos cardiovasculares de residentes do Nordeste e 24 atributos: características do falecido, grupo da causa, características do município de residência (porte, proporção de idosos, oferta de alta complexidade cardiovascular), campos ligados ao local do óbito e a variável-alvo. A análise completa (sumário, tabela de features, amostra, estatísticas descritivas, visualizações e qualidade dos dados) está em [`notebooks/etapa1.ipynb`](notebooks/etapa1.ipynb).

## Tecnologias

- Python 3.13.13
- uv 0.11.7
- pandas 2.3.3, numpy 2.5.5, pyarrow 26.0.1, pyreaddbc 2.0.4, dbfread 2.0.7, scikit-learn 1.9.1, matplotlib 3.11.2, seaborn 0.13.2

## Checklist

### Etapa 1 — Especificação (30/11)

- [X] Compreensão do problema
- [X] Trabalhos relacionados
- [X] Entendimento dos dados


### Etapa 2 — Entrega final (01/02)

- [ ] Preparação dos dados
- [ ] Modelagem
- [ ] Avaliação e resultados
- [ ] Implementação e código-fonte: repositório no GitHub, README, `requirements.txt` e pipeline completo
- [ ] Artigo científico
