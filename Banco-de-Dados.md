### Estudo e Implementação da Leitura do banco de dados pelo aplicativo Electron-React com sqlite3
Guilherme Goes Zanetti
Projeto Solares, Ufes
Janeiro, 2021

## 1 - Justificativa
Com o objetivo de desenvolver um programa que possa auxiliar na compreensão e análise da telemetria do poente (um barco movido a energia solar), foi necessário encontrar uma maneira de armazenar os dados recebidos, em tempo real, e acessá-los para que estes fossem exibidos em uma interface com o usuário (o software da telemetria). Para tal, decidiu-se utilizar uma estrutura de banco de dados.
A tecnologia do banco de dados, definida previamente, foi o sqlite3. Trata-se de uma biblioteca ideal para utilizações locais, sem necessidade de servidores. Então o desafio foi encontrar uma maneira de fazer a leitura desse banco de dados.

##  2 - IpcMain e IpcRenderer
Para a utilização do sqlite3 com o react e o Electron, foi verificada a necessidade de fazer uma separação entre o processo de renderização e o processo de busca de dados, para não haver um conflito entre o Electron e a biblioteca do sqlite3. Para isso, utilizou-se os módulos IpcMain e IpcRenderer, já contidos no Electron. Estes módulos permitem a emissão, recepção e resposta de mensagens assíncronas entre diferentes processos.
Dentro da pasta src (abreviação comum para source files - arquivos fonte), foi criada uma pasta para o gerenciamento dessas mensagens e do banco de dados em si. A arquivo main vai esperar uma mensagem do renderer e, assim que receber a mensagem, vai ler o banco de dados e retornar um objeto com as informações como resposta.
	
![](https://lh6.googleusercontent.com/WaherGo4eSKQslGa49QNqFFimiAfBvihxAaNL-TsDDxj1h5VSfr8WM3mHfRpytTgLTtQH1t29ycynNIj1GVnIivbPqb30kc3X_cW2ObdyYwlATUxL_VrAaTQKF23RU3cWPdpwj8B)

Para o main ser executado, é necessário importar ele no arquivo electron.js, assim como mostrado abaixo:

![](https://lh6.googleusercontent.com/2dy5nLOnOPQL5UsVsp_GYYp1QTuMJsilIiQLoEvXZCArhznxk_JFtwCuzKRZgCBIhIITkKr-cxQXycdaYsDwMJKJValPzD2yfkxWaqFjBcqfVzqj9KXUGLZ9oj8yXyIKpqgvlaJj)
	

A imagem a seguir mostra o código do main.js. É importado o módulo ipcMain e do sqlite3 (que antes precisa ser instalado com “npm install sqlite3”). O main espera pela ‘asynchronous-message’, então realiza o comando - em formato de string - passado em arg e responde um possível erro ou um vetor com as informações buscadas no banco de dados.

![](https://lh5.googleusercontent.com/bc1kN8znl9oGI10cs7MiYzVa3u7u1Kc28bQdQ-tbfnXLeEJ1-QobtsFMwHMYnkYrZF4zK0pn1GNBGhdnpMz968kHFeYGQ7OvKYL_P8CGSQurQbmV33cLbzLhCNciUqpa55gbeQ-M)


Essa ‘asynchronous-message’ é enviada por uma função definida no renderer.js - como mostrado a seguir. Essa função é exportada para poder ser utilizada por algum componente do react, fazendo a conexão entre a interface e o banco de dados. A send envia uma mensagem contendo o comando de sqlite a ser executado - a famosa ‘asynchronous-message’ - e cria um listener que vai esperar por uma resposta e retorná-la para o cliente (o componente que chamou a função).

![](https://lh3.googleusercontent.com/W4CRqPvLyYazPKiMrxv241GA19nYuGh2MGkC-hMNmsYWJpbLWdn49nRHZlhlPGN9CKSORPR1LWjBvBiYEJBakuuG2445es127DPFowmzKayT35YOx5SmRsZOLIZiH9BNswkDeblq)


## 3 - Sqlite3
A utilização direta do sqlite3 é feita apenas pelo arquivo main.js do message-control. Na inicialização do programa, o banco de dados é aberto como read-only, ficando pronto para ser lido.
A leitura ocorre quando a função ouvinte percebe a mensagem ‘asynchronous-message’. Assim que isso ocorre, ela realiza o comando database.all, que executa uma query do sqlite passado pela string sql_command. Ou seja, vai executar um comando do sqlite que seja passado através de uma string. 
Se o comando retornar alguma informação, como o comando utilizado, essa informação será armazenada no vetor ‘rows’, com cada linha retornada sendo uma posição do vetor.
O comando utilizado para retornar a última linha é ‘SELECT * FROM Dados WHERE ID = (SELECT MAX(ID) FROM Dados);’. O SELECT é um comando que retorna a informação buscada. Nesse caso ele buscará todos (*) da tabela Dados que tem o ID (um campo de identificação da linha) igual ao maior ID da tabela. Ou seja, a última linha da tabela.

## 4 - Component Did Mount
Beleza, mas como fazer a chamada da função send de dentro de um componente de forma regular? Para a utilização no programa para a telemetria, é necessário que as informações atualizem regularmente, tornando as informações exibidas mais de acordo com a realidade. Para isso, utilizamos a função do ciclo de vida do react ComponentDidMount() para iniciar um timer que vai ler o banco de dados a cada intervalo de tempo.
Primeiramente, no componente que exibe as informações instantâneas, criamos uma variável para o timer e outra para o state - que vai guardar as informações lidas do banco de dados.

![](https://lh3.googleusercontent.com/kdoLQJhjmRaUyoMy7g1PFKZMi9t3y16tyWSDINLYhTiryENefl_LlpPogV4kSyw4drxCcBbKnaYqX_I-pRPU-io4mfYYbA-vOUVZQVhcpOJa67BkRLUnNbac5qB1vyswM2emorAJ)

Então, foi criada uma função que chama a send e salva as informações no state.

![](https://lh4.googleusercontent.com/b4g7w6mTkkx5faA6FWvfQ2mFQcK7qUs_KSST_IbIIicZYnFX6QKanMjNSusIOUfqDnN8ZzRzOaky28B5LZ1WR_ZxbfgDD1vigh3BDUvkT4Zz8ETAzfz2T7Mrm6yCZ3m-YqDfMQ76)

Para a chamada regular do fetchData, foi usado o ComponentDidMount, que é uma função chamada assim que o componente é criado pelo browser (ou pelo Electron).

![](https://lh4.googleusercontent.com/lWlEwqMX3cFeecqZJGw9zpnBLDS86LD0j7UqxdKcoQmwS1GpMv_whOlxZHeW0szo5XJQdG-YLCzKY7wX5IPF6Z_Nmp7HQGL-lsUeuCvOMu8cYxx9QVgO2W2vOIdT9cX_U88yhf1q)

Assim, a cada intervalo de 2 segundos - que foi definido no código acima - a função send é chamada e os dados são atualizados com a leitura mais recente do banco de dados.

## 5 - Referências
Criação de timer para a leitura periódica. <https://blog.logrocket.com/patterns-for-data-fetching-in-react-981ced7e5c56/>

Utilização do ipcMain e ipcRenderer e do sqlite3. <https://fmacedoo.medium.com/standalone-application-with-electron-react-and-sqlite-stack-9536a8b5a7b9>

Documentação ipcMain.
<https://www.electronjs.org/docs/api/ipc-main>

Documentação ipcRenderer.
<https://www.electronjs.org/docs/api/ipc-renderer>

Ciclos de vida do react e utilização de Sate. <https://pt-br.reactjs.org/docs/state-and-lifecycle.html>

Utilização da biblioteca sqlite3 para js.
<https://www.sqlitetutorial.net/sqlite-nodejs/query/>

Código do programa desenvolvido.
<https://github.com/Collab-Barco-Solar/poente-software>

