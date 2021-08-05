# Motivação:
Durante as provas do DSB, eventualmente o barco pode sofrer algum defeito que force a sua parada momentânea, como um disjuntor ativar, algum problema na direção ou outro problema que impossibilite a continuação da prova sem manutenção. Nestes casos, para evitar que percamos as previsões de tempo restante de volta e de corrida - importantes para a estratégia - é necessário que exista um botão que indique ao telemeapp que o barco está parado, ou seja, não está progredindo na prova. Deste modo, essas estimativas podem ser exibidas corretamente, ainda permitindo que sejam utilizadas para a estratégia.

# Requisitos
Ao apertar o barco parado, manter exibindo as estimativas do instante anterior à parada (pausadas)
A todo momento, as informações do banco de dados vão continuar a ser exibidas normalmente
Ao pressionar o botão barco parado mais uma vez, as estimativas devem voltar a ser calculadas, considerando o tempo que o barco ficou parado, ou seja, elas têm que considerar que o barco não progrediu na volta durante o tempo de barco parado.
