<h1 align="center">Óbito cardiovascular fora do serviço de saúde no Nordeste brasileiro</h1>

<p align="right">Pablo Gomes de Miranda<br>Rodrigo de Queiroz Gonçalves Velez</p>

Classificação de óbitos cardiovasculares do SIM/DataSUS (Nordeste) em ocorridos dentro ou fora do serviço de saúde.

## Compreensão do Problema

Morrer de uma doença cardiovascular em casa, na rua ou em outro local, sem chegar a um serviço de saúde, é um indicador indireto de falta de acesso ao atendimento. Nos dados do SIM para o Nordeste (2015–2019 e 2022–2024), 37,6% dos 782.515 óbitos cardiovasculares ocorreram fora do serviço de saúde, com proporção maior entre residentes do interior (39,6%) do que das capitais (29,2%).

O objetivo do projeto é identificar os fatores individuais e territoriais associados a esse desfecho, por meio de uma classificação binária supervisionada: para cada óbito cardiovascular (CID-10 I00–I99), a variável-alvo `fora_servico` indica se ele ocorreu fora do serviço de saúde (1) ou em hospital ou outro estabelecimento (0).

## Trabalhos Relacionados

1. ABREU, Sterffeson L. L. de; ABREU, Joana D’Arc M. F. de; BRANCO, Maria dos Remédios F. C.; SANTOS, Alcione M. dos. Óbitos intra e extra-hospitalares por infarto agudo do miocárdio nas capitais brasileiras. **Arquivos Brasileiros de Cardiologia**, v. 117, n. 2, p. 319-326, 2021. DOI: 10.36660/abc.20200043.
   - Problema: comparar os óbitos por infarto agudo do miocárdio ocorridos dentro e fora do hospital nas capitais brasileiras, quanto à evolução no tempo, ao perfil sociodemográfico e à relação com indicadores de desenvolvimento do município.
   - Metodologia: estudo ecológico com os óbitos por infarto (CID-10 I21) registrados no SIM nas 27 capitais, de 2007 a 2016, separados em intra e extra-hospitalares. O perfil dos dois grupos (sexo, faixa etária, escolaridade, estado civil e cor da pele) foi comparado com o teste qui-quadrado. A contagem anual de óbitos de cada capital foi relacionada ao IDHM, ao índice de Gini, à expectativa de anos de estudo e à região (Sul/Sudeste) por regressão binomial negativa para dados em painel, com efeitos fixos.
   - Contribuições: dos 189.634 óbitos por infarto, 41,7% ocorreram fora do hospital, e a taxa extra-hospitalar cresceu no período. Fora do hospital houve proporcionalmente mais homens, pessoas com 80 anos ou mais e não casados. Morar no Sul ou no Sudeste elevou os óbitos extra-hospitalares (IRR = 2,84), e uma expectativa de anos de estudo maior os reduziu (IRR = 0,86). Os autores recomendam estudar o interior do país, onde o tratamento do infarto é mais precário.
   - Diferencial do nosso projeto: o estudo analisa só o infarto, só as capitais (escolhidas porque todas têm tratamento avançado) e usa dados agregados por capital. Nós trabalhamos com cada óbito, incluímos todas as causas cardiovasculares e o interior do Nordeste, a lacuna que os autores apontam, e acrescentamos a oferta de alta complexidade cardiovascular do CNES. No lugar da regressão estatística, treinamos modelos de classificação e usamos a importância das features para identificar os fatores associados ao desfecho.

2. MOREIRA, Humberto G.; BARRETO, Thiago C. Out-of-hospital excess mortality from cardiovascular diseases during the COVID-19 pandemic in Brazil. **Cureus**, v. 18, n. 5, e108136, 2026. DOI: 10.7759/cureus.108136.
   - Problema: medir quanto aumentaram os óbitos fora do serviço de saúde no Brasil durante a pandemia de Covid-19, em especial os cardiovasculares.
   - Metodologia: série temporal ecológica com todos os óbitos do SIM ocorridos em domicílio ou via pública no Brasil, de 2015 a 2021, agregados por país e por macrorregião. Os autores calcularam taxas brutas e taxas de mortalidade cardiovascular ajustadas por idade e sexo (padronização direta pela população do Censo 2022) e compararam, de forma descritiva, 2015–2019 com 2020–2021.
   - Contribuições: a taxa de óbitos fora do serviço de saúde subiu 18,8% na pandemia, de 151,6 para 180,2 por 100 mil habitantes. A taxa cardiovascular ajustada vinha caindo (53,43 por 100 mil em 2015 e 47,16 em 2019) e subiu para 54,53 em 2021. As doenças do aparelho circulatório foram a principal causa dos óbitos fora do serviço (29,8% em 2021), e o Nordeste teve a maior taxa de óbitos fora do serviço entre as regiões, considerando todas as causas (232 por 100 mil).
   - Diferencial do nosso projeto: o estudo descreve taxas agregadas e considera fora do serviço apenas o domicílio e a via pública. Nós usamos dados individuais, com recorte no Nordeste, e incluímos também os locais "outros" e aldeia indígena. Os próprios autores indicam a necessidade de estudos com dados individuais. O artigo ainda sustenta uma escolha do nosso recorte: como a pandemia alterou o padrão dos óbitos fora do serviço, deixamos 2020 e 2021 de fora.

## Entendimento dos Dados

Os dados são públicos e obtidos diretamente das fontes oficiais: declarações de óbito do SIM, habilitações dos estabelecimentos do CNES (ambos pelo FTP do DataSUS) e população e cadastro de municípios do IBGE. A ingestão foi adaptada do projeto [RodrigoVelez/mpti-cd_202601-projeto](https://github.com/RodrigoVelez/mpti-cd_202601-projeto) e organizada em arquitetura medalhão (Bronze, Prata e Ouro).

O dataset final (camada Ouro) tem 782.515 óbitos cardiovasculares de residentes do Nordeste e 24 atributos: características do falecido, grupo da causa, características do município de residência (porte, proporção de idosos, oferta de alta complexidade cardiovascular), campos ligados ao local do óbito e a variável-alvo. A análise completa (sumário, tabela de features, amostra, estatísticas descritivas, visualizações, proporção de óbitos fora do serviço por categoria, qualidade dos dados, balanceamento de classes e evolução no tempo) está em [`notebooks/etapa1.ipynb`](notebooks/etapa1.ipynb).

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
