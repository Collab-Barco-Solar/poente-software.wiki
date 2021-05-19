# Relatório Context e Gerenciador de Provas do Telemeapp
Guilherme Goes Zanetti, Giselle Pereira

Projeto Solares, Ufes

Maio, 2021

## Justificativa
Além de exibir os dados coletados pelo circuito de telemetria no barco, o aplicativo também tem como objetivo auxiliar na estratégia da equipe por meio de um contador de voltas, cronômetro e algumas estimativas como tempo restante de corrida e velocidade média. Para realizar essas funções, foi desenvolvido o Gerenciador de Provas, uma seção do aplicativo que vai englobar essas funcionalidades.

##  Context API
Os primeiros componentes a serem implementados foram o botão de Iniciar juntamente com os inputs (distância total e número de voltas totais) para que fosse possível inicializar os campos do cabeçalho referentes ao tempo e a quantidade de voltas. Como esses componentes estão em escopos diferentes do programa, contou-se com o auxílio da Context API do React para o envio de dados entre diferentes componentes ou componentes pertencentes em diferentes níveis do programa onde não se era possível passar simplesmente uma props ou se tornava muito trabalhoso.
Os Contextos foram definidos no arquivo contexto-geral.js (figura 1) e importados no arquivo mais externo “App.js” (figura 2) onde conseguimos englobar vários níveis de componentes independente deles se encontrarem no body, footer ou header. 

![](https://lh6.googleusercontent.com/pc9res_x9IAMB6oUgHknlMxP6AHBCAgh9KkEkXvMj8o_NZ-t27v_7jYvu-SOxi-TVHKCxWElf5Nt_-tf7UttVLqv8Fr0DkdIcJ9Voa6VrqcB4ey-0bfYqSXxvbTvYxzghAkYTmTd)

Figura 1: contexto-geral.js

![](https://lh3.googleusercontent.com/HteAYtOm7R1HC-Ua3l1XZwxL19hPV3X0ij3sCnh7Z7ZzpIfpaHIocPAhzJhhMqFK_KDENOahAF_jwhaL-oCQD54j9vDso7elN7LBAv3W)

Figura 2: App.js

Explicando sucintamente o funcionamento do contexto, criamos um “modelo” para o contexto, contendo todas as informações armazenadas nele, e então atribuímos valores para ele - neste caso, o state do App.js. Desta maneira, sempre que o state do App.js for atualizado, o valor dentro do contexto (que pode ser acessado por outros componentes) também será atualizado.
O contrário não é verdade, ou seja, se o contexto for atualizado diretamente, o state não será alterado e essa alteração não poderá ser enxergada por outros componentes. Por isso, um método de se alterar esses valores de um componente mais interno é passando a referência para métodos que fazem essa alteração lá no App.js (como a alteraTempoVoltas).

Para se utilizar o contexto, deve-se primeiro importá-lo e declarar no jsx (dentro do return) que se utilizará esse contexto com um .Consumer , dando um nome para ele - no exemplo abaixo, contextoGeral. Com isso, pode-se acessar os valores e funções do contexto com um simples ponto “.” , como um objeto comum.

![](https://lh5.googleusercontent.com/ehyA_BGvtiD-0sN5DXdVbS-ehV42OtRONTG9WedniaGudTSFyEaARoSgW0VgNI4tscbSOusw61JG9iU_-rZ0vfd3ZbsI5wko212HAXrmbDYzSRWyW7C3avvFDg7WE49U8KGrP6hZ)

## Cronômetro 
Para a contagem do tempo e afins foi usada a biblioteca javascript easytimer.js. Com ela, um objeto Timer é criado no arquivo principal do programa - App.js - e compartilhado com os outros componentes via contexto, como explicado anteriormente.
Quando o usuário pressiona o botão Iniciar, o timer é iniciado com o método reset(). Além disso, remove-se o listener do Timer, caso ele já tenha sido iniciado antes, e cria um novo listener.
``` js	
            timer.removeEventListener('secondsUpdated', this.eventHandlerSeconds);
 
            //Zerar e iniciar cronômetro
            timer.reset();
 
            //Atualiza o timer visto pelos outros componentes
            this.setState(state => ({
                timer: timer,
            }));
 
            timer.addEventListener('secondsUpdated', this.eventHandlerSeconds); 
```
Este listener vai ser chamado assincronamente todo segundo e vai ser utilizado para contar a duração da volta atual, que será explicado com mais detalhes mais a frente.
Além dessa utilização, o Timer também é passado para o componente de cronômetro, que exibe o valor do Timer, por meio do context api.
``` js
render() {
        return (
            <div>
                <ContextoGeral.Consumer> 
                    {contextoGeral => (
                    <div className="tempo">{contextoGeral.timer.getTimeValues().hours ? ('00'+contextoGeral.timer.getTimeValues().hours).slice(-2) : "00"}:{
                                            contextoGeral.timer.getTimeValues().minutes ? ('00'+contextoGeral.timer.getTimeValues().minutes).slice(-2) : "00"}:{
                                            contextoGeral.timer.getTimeValues().seconds ? ('00'+contextoGeral.timer.getTimeValues().seconds).slice(-2) : "00"}</div> )}
                </ContextoGeral.Consumer> 
            </div>
        );
};
```


## Mais uma Volta - Criando componentes dinamicamente

Um desafio que foi encontrado no desenvolvimento do gerenciador de provas foi a exibição dos tempos de cada volta assim que a volta acabasse. O princípio é que os componentes exibindo o tempo da volta seriam criados dinamicamente, dependendo da quantidade de voltas já concluídas.

![](https://lh6.googleusercontent.com/DJ2Pwt-l-O8frY4avkkx8tiWm0LmKai1AqGzzAJ9WBGWpfI8f2sHQg-NEXFzqaA4QEcVETiX8UpaSdh_zCh7rE99fVygQBv7jiKmxtQ_c8__CTvY2SAwvLGb-38i_Dws1mmbqTEz)

![](https://lh5.googleusercontent.com/yoEVa2kaAy9NKSGQ0t19cPdgabdt4ZqQXEkrB_3Tyr966Ri1Gb5Is20qZflAeqJWbGKRey1xpLwASwYE5ah63vEoTg1---48_60HfJIkJmhjrVuejT1vO_Jw3mAglinx4ATzpuYH)

Para isso, foi criado um vetor que salva o tempo de cada volta. A última posição deste vetor é atualizada todo segundo com o listener já mencionado, somando 1 segundo ao tempo. Assim, quando o botão mais uma volta é pressionado, é necessário apenas criar mais uma posição no vetor (dando um push com 0) que o tempo total da volta anterior estará salvo e o tempo da nova volta começará a ser contado.
Para exibir esses tempos, é feito um map do vetor, retornando um componente simples para cada posição, já associado ao item, que é o conteúdo da posição específica.

![](https://lh6.googleusercontent.com/YJKia-n2edCtF3fh9m7Br8XbDdHrhhmdOTl3W5LcNwhdzA-WIuDRkUCo8sqe6FD-uuT5IOpgS2SVP7EfGdvNfOn_OYl-ovJmSumPiLc-afylmDSRpTFMdUySvx1MqiK-3bU-uxTq)


## Referências

Context API
<https://pt-br.reactjs.org/docs/context.html>

EasyTimer.js
<https://albert-gonzalez.github.io/easytimer.js/>



