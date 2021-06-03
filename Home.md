# Telemeapp

O aplicativo da telemetria do Solares tem o objetivo de exibir em tempo real - durante as corridas do Desafio Solar Brasil - as informações coletadas pelo circuito de telemetria do barco Poente. Essa exibição será feita por meio de gráficos em função do tempo, do valor instantâneo atual e pela posição do barco num mapa.
Além disso o app também busca auxiliar na estratégia de prova com a contagem dos tempos das voltas da corrida e com estimativas de tempo restante de corrida, velocidade média, etc.


# Projeto Software para Telemetria do Poente

Autores: Estevão Nunes, Giselle Pereira, Guilherme Goes
Revisores: João Agricio e Mariana Lima


Projeto Solares


## Justificativa
O projeto e execução do software para telemetria e gerenciamento energético se justifica pela necessidade enxergada pela equipe de ter fácil acesso aos dados da embarcação de forma organizada, ordenada e filtrada. Tendo como base também os objetivos do Solares, enxerga-se neste projeto relevante chance de capacitação dos membros em um tema muito importante para as áreas da computação que é o desenvolvimento de softwares analíticos. 
Restrições
Será desenvolvido apenas pela subárea de telemetria e gerenciamento energético, da equipe barcos de competição do Solares.
É necessário a entrega de um MVP antes do Desafio Solar Brasil (DSB) 2021 (Fevereiro)


## Requisitos
### Entrada:
####  Gerenciador de prova:
* Distância total da prova
* Número de voltas
* Botão para iniciar
* Botão para “passar” a volta (apertar sempre que o barco completar uma volta)
* Botão para Parar e salvar dados de prova
* Botão para resetar contagens		
### Saída:
#### Gerenciador de prova: 
* Tempo corrido de prova
* Número restante de voltas
* Tempo das voltas passadas (Volta 1 - 00:27:30 // Volta 2 - 0:21:02 // ...)
* Tempo estimado para finalizar a volta atual
* Tempo estimado para finalizar corrida
* Velocidade média de prova
* Velocidade instantânea
* Armazenamento das  informações de cada volta (Tempo de início e final, velocidade média e tempo de volta)
#### Exibição da telemetria
Identificação do estado dos botões
* Dead Man’s Switch
* Botão ON-OFF motor
* Botão de ré

Exibição de Gráficos e Informações Instantâneas: Gráficos, normalmente com um dos eixos sendo o tempo. Informações instantâneas sempre a mostra.
* Corrente Motor / tempo
* Corrente na saída da bateria auxiliar (Sensor de efeito Hall)
* Tensão nos módulos fotovoltaicos
* Velocidade 
* Tensão de Banco de baterias
* Tensão na bateria auxiliar
* Posição do potenciômetro
* Corrente na saída do MPPT



## Funcionalidades Extras (Não essenciais)
Mapa
Implementação de mapa para visualização de posição, velocidade e deslocamento da embarcação.


## Descrição da interação com o Usuário
O usuário abrirá o programa. Se o microcontrolador receptor não estiver conectado ou se o programa não identificar mudança no banco de dados (sem entrada serial), ele mostrará um aviso “Não está sendo recebido novos dados”. Se o banco de dados já estiver com informações, o programa mostrará os dados passados, com o último recebimento de dados sendo considerado a informação “atual”.

A partir do momento em que é detectada a entrada serial de dados (detectado indiretamente pelo software de exibição, por meio do banco de dados), o programa passa a atualizar as informações exibidas. Os dados exibidos são aqueles armazenados no banco de dados, que podem ou não estar sendo atualizados pelo script (pode-se ver informações de uma prova passada ao se substituir o banco de dados padrão, por exemplo).

Para iniciar o funcionamento do Gerenciador de prova (contador de voltas e cronômetro), o usuário deve inserir o número de voltas e o comprimento total da prova e apertar o botão iniciar ao início da prova. Variáveis como número de voltas e comprimento total devem ser alteráveis após início da prova. Para se iniciar o cronômetro, é necessário já ter inserido as informações de voltas e distância.

Durante uma corrida, com tudo funcionando, o usuário poderá ver as informações do barco por meio de gráficos e valores instantâneos, dependendo da informação. Ele também poderá acompanhar as informações sobre o progresso da corrida, como velocidade média, tempos de voltas passadas e estimativas de tempo para o fim da volta e da corrida.

A ideia inicial é que seja possível selecionar como as informações serão exibidas a cada momento. 

## Descrição das funcionalidades por prioridade
As prioridades adotadas neste documento são classificadas como baixa, média e alta. Os níveis são simples a fim de não trazer grande complexidade ao documento. Sendo assim, segue a classificação das funcionalidades e suas justificativas.
### Alta prioridade
* Corrente drenada pelo motor [valores instantâneos]:
_Em caso de ausência de gráfico, os valores instantâneos mostrados não devem ser do tipo “único valor” e sem série de valores. A média também deve ser informada_

Trata-se de uma informação de crucial importância para análise do consumo energético do barco e conhecimento de possíveis problemas durante a prova.
* Tensão no banco de baterias [valores instantâneos]:
_Em caso de ausência de gráfico, os valores instantâneos mostrados não devem ser do tipo “único valor” e sem série de valores. A média também deve ser informada_

Outra grandeza crucial para que se entenda a situação da embarcação quanto ao armazenamento de energia e autonomia.

* Corrente na saída do MPPT:
_Grandeza crucial para que se saiba a energia gerada._

### Média prioridade
* Armazenamento dos dados de prova

Importante para análise pós prova e elaboração de estratégias.

* Tensão nos módulo fotovoltaicos

Importante para que se tenha dados de geração, funcionamento dos módulos e, em consequência, funcionamento do MPPT.

* Tempo de prova:

Para que se tenha controle sobre um fator crucial da competição e, para possibilidade de melhor análise energética.

* Velocidade (instantânea e média):

Grandeza importante para que se tenha controle sobre desempenho da embarcação e possibilidades de estratégias durante a prova.

* Botões para controle de prova (iniciar, pausar, resetar, passar volta)

Importante para controle da equipe de estratégia.

* Tempo de voltas:

Importante para controle e conferência das ações da equipe organizadora bem como para análise de desempenho da embarcação e possibilidade de diferentes estratégias.

* Identificação de estado dos botões:

Importante para que se saiba o estado dos acionamentos da embarcação sem a necessidade de entrar em contato com o piloto. Importante medida de segurança.

* Posição do potenciômetro:

Em conjunto com a informação da velocidade do barco é possível saber sobre o desempenho da embarcação e possíveis estratégias, além de permitir melhor monitoramento das ações do piloto.

* Utilização de gráficos para disposição de curvas importantes:

Funcionalidade que facilita a análise dos dados e tomada de decisões.

* Disposição de dados do GPS da embarcação

Importante para a segurança da embarcação e do piloto além do controle de prova e estratégia.

### Baixa prioridade
* Distância total da prova
* Número de voltas
* Número restante de voltas
* Tensão na bateria auxiliar
* Corrente de saída da bateria auxiliar
* Implementação do mapa


## Descrição da Aquisição dos Dados (Back-end)
O back-end contará com um banco de dados (SQL) que será atualizado com um script a cada vez que obtivéssemos novos dados por meio da porta serial. Os dados serão organizados em uma tabela, com cada linha sendo um pacote recebido pela porta serial (LoRa) e cada coluna sendo uma das informações. 
O software de exibição irá conferir essa tabela constantemente, atualizando os dados exibidos ao usuário assim que for percebido uma alteração no banco de dados (adição de nova linha).

## Tecnologias escolhidas
As funcionalidades descritas aqui serão performadas por três grandes partes separadas.
O banco de dados em SQLite: O SGBD (Sistema de Gerenciamento de Banco de Dados) escolhido foi o SQLite. O principal motivo foi a ampla utilização e comunidade participativa, junto com a maior facilidade de guardar e recuperar dados de arquivos locais, sem a necessidade de criação de um server (como no mySQL, por exemplo). Outro ponto aparentemente positivo é a possibilidade de dois processos abrirem o banco de dados simultaneamente, o que é um requisito para o nosso sistema. É importante ressaltar que a documentação não é muito clara a respeito da possibilidade de ler o banco enquanto outro processo está escrevendo nele, então deve-se prestar atenção nesse possível problema.

Script em python para leitura serial e alteração do banco de dados: O script terá a responsabilidade de ler a entrada serial do computador e atualizar o banco de dados SQLite com as informações novas. Não seria necessário que o Software de exibição esteja aberto para o script funcionar. O script também deve salvar o banco de dados ao final de sua execução, para ser possível revisar as informações futuramente.

Software de exibição desenvolvido para Electron, com react.


## Cronograma

Tarefas:
* Criar Script do Banco de Dados 
* Criação do Wireframe (Esqueleto do Design)
* Estruturação básica do layout
* Criação do componente de gráfico com dados de banco de dados
* Criação dos componentes de exibição de valores instantâneos das medidas
* Criação dos componentes de estado dos botões
* Alterar gráfico sendo exibido
* Criação do cronômetro
* Criação do contador de voltas
