<h1 align="center">Óbito cardiovascular fora do serviço de saúde no Nordeste brasileiro</h1>

<p align="right">Pablo Gomes de Miranda<br>Rodrigo de Queiroz Gonçalves Velez</p>

Classificação de óbitos cardiovasculares do SIM/DataSUS (Nordeste) em ocorridos dentro ou fora do serviço de saúde.

## Compreensão do Problema

Morrer de uma doença cardiovascular em casa, na rua ou em outro local, sem chegar a um serviço de saúde, é um indicador indireto de falta de acesso ao atendimento. Nos dados do SIM para o Nordeste (2015–2019 e 2022–2024), 37,6% dos 782.515 óbitos cardiovasculares ocorreram fora do serviço de saúde, com proporção maior entre residentes do interior (39,6%) do que das capitais (29,2%).

O objetivo do projeto é identificar os fatores individuais e territoriais associados a esse desfecho, por meio de uma classificação binária supervisionada: para cada óbito cardiovascular (CID-10 I00–I99), a variável-alvo `fora_servico` indica se ele ocorreu fora do serviço de saúde (1) ou em hospital ou outro estabelecimento (0).

## Trabalhos Relacionados

1. ABREU, Sterffeson L. L. de; ABREU, Joana D’Arc M. F. de; BRANCO, Maria dos Remédios F. C.; SANTOS, Alcione M. dos. Óbitos Intra e Extra-Hospitalares por Infarto Agudo do Miocárdio nas Capitais Brasileiras. Arquivos Brasileiros de Cardiologia, v. 117, n. 2, p. 319-326, 2021.
2. MOREIRA, Humberto G.; BARRETO, Thiago C. Out-of-Hospital Excess Mortality From Cardiovascular Diseases During the COVID-19 Pandemic in Brazil. Cureus, v. 18, n. 5, 2026.

## Entendimento dos Dados

Os dados são públicos e obtidos diretamente das fontes oficiais: declarações de óbito do SIM, habilitações dos estabelecimentos do CNES (ambos pelo FTP do DataSUS) e população e cadastro de municípios do IBGE. A ingestão foi adaptada do projeto [RodrigoVelez/mpti-cd_202601-projeto](https://github.com/RodrigoVelez/mpti-cd_202601-projeto) e organizada em arquitetura medalhão (Bronze, Prata e Ouro).

O dataset final (camada Ouro) tem 782.515 óbitos cardiovasculares de residentes do Nordeste e 24 atributos: características do falecido, grupo da causa, características do município de residência (porte, proporção de idosos, oferta de alta complexidade cardiovascular), campos ligados ao local do óbito e a variável-alvo. A análise completa (sumário, tabela de features, amostra, estatísticas descritivas, visualizações e qualidade dos dados) está em [`notebooks/etapa1.ipynb`](notebooks/etapa1.ipynb).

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
