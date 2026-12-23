# datacamp-mental-health-project
datacamp project - basic SQL
Neste projeto, utilizei SQL para analisar a saúde mental de estudantes internacionais. Neste projeto, utilizei SQL para analisar a saúde mental de estudantes internacionais.
Meu objetivo foi entender a relação entre o tempo de permanência no exterior e os níveis de depressão, conexão social e estresse cultural.
Filtrei os dados dos estudantes internacionais e calculei as médias de cada indicador por tempo de permanência.
O projeto me ajudou a praticar consultas SQL e a interpretar resultados de uma análise de dados.

Os resultados mostraram que a maioria dos estudantes internacionais permaneceu no país por um a três anos. Entre os grupos com mais participantes, os estudantes que permaneceram por três anos tiveram a maior pontuação média de depressão (average_phq), enquanto aqueles que permaneceram por quatro anos tiveram a maior pontuação média de estresse aculturativo (average_as). A conexão social (average_scs) apresentou pouca variação entre os grupos maiores.

Os resultados não são conclusivos porque o número de estudantes (count_int) que permaneceram por mais de quatro anos (stay) foi relativamente pequeno.

Utilizei as informações pedidas e fornecidas pelo Datacamp.

VARIÁVEIS DA TABELA:
inter_dom: diz se o estudante é internacional ou doméstico. Filtrei com WHERE inter_dom = 'Inter'.
stay: há quantos anos o estudante internacional está no país -> necessária para formar grupos.
todep: pontuação total de depressão de cada estudante, medida pelo PHQ-9.
tosc: pontuação total de conexão social de cada estudante.
toas: pontuação total de estresse aculturativo de cada estudante.

VARIÁVEIS USADAS:

stay (Tempo de permanência em anos)

count_int (Número de estudantes internacionais)

average_phq (Pontuação média de depressão (PHQ-9)

average_scs (Pontuação média de conexão social (SCS))

average_as (Pontuação média de estresse aculturativo (ASISS)

