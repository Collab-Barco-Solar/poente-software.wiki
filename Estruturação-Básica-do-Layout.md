# Estruturação Básica do Layout

Estevão Nunes e Giselle Pereira.
Projeto Solares, Ufes.
Fevereiro, 2021.


## 1 - Introdução:
Este relatório visa mostrar as etapas da tarefa  de estruturação básica do Layout que consistiu na primeira versão de implementação do Front-End baseado no Design desenvolvido pela equipe (Link: Wireframe) para a interface gráfica do software da telemetria, que compreendeu 3 frentes de implementação: a divisão dos containers, exibição de informações genéricas com os campos devidamente alocados e a estilização.

Tendo anteriormente definido as ferramentas no Projeto de Software (Projeto de Software Telemetria) partiu-se para o estudo destas. Tinha-se tido um contato com as ferramentas escolhidas através do desafio trainee, com exceção da biblioteca React. A ambientação para utilizar o software está melhor descrita no Readme do aplicativo.

A grande área do software fora subdivido em 3 (body,  header e footer)

![](https://lh6.googleusercontent.com/fuRo0NcC4GkBanc_scWT1Xtf-50pGRDl7j3pu6tKEmwYh7MkL6ri4VCbVqV5IxJO8DEFSfFASYZW24m4JcLnK6ZQJHc-gWQE8d0EoUBVwIwuDP-7ePcSot8srzFjhzRlHVuupEL9)


## 2- Implementação 
### 2.1 - Algumas propriedades de um elemento:
Nesse ponto vamos entender melhor algumas propriedades mais básicas que as tags html possuem, para ficar de maneira mais geral vamos pensar apenas em uma. Podemos dar vários estilos a essa div, gostaria de chamar atenção a alguns.

![](https://lh5.googleusercontent.com/75bpfNhlixxUvHlE6IDI8wsY8cjjSv3IP1pngYV-O5010XjGw97R7t9ZCeDizoWJihXWunk0EJxVoCU04VMWD7_bCy5HU5EVpGDrf_swiggck32snAuyGjatljkb6iTc1UrwZVUV)

**Padding**: A propriedade padding define uma distância entre o conteúdo de um elemento e suas bordas. É um atalho que evita definir uma distância para cada lado separadamente (padding-top, padding-right, padding-bottom, padding-left)

**Border**: A propriedade margin do CSS define a área de margem nos quatro lados do elemento. É uma abreviação que define todas as margens individuais de uma só vez: margin-top, margin-right, margin-bottom, e margin-left.

**Color**: Essa propriedade nos permite alterar a cor de cada componente e alguns detalhes tal como borda.

**Margin**: A propriedade margin do CSS define a área de margem nos quatro lados do elemento. É uma abreviação que define todas as margens individuais de uma só vez: margin-top, margin-right, margin-bottom, e margin-left.

**Background-color**: A propriedade CSS background-color define a cor de fundo de um elemento.

**Width**: A propriedade CSS width determina a largura da área de conteúdo de um elemento. A área de conteúdo fica dentro do preenchimento, da borda, e da margem de um elemento.

**Height**: A propriedade height do CSS determina a altura da área do conteúdo de um elemento.


### 2.2 - Unidades de medidas: 
A seguir entenderemos melhor como funcionam algumas das unidades de medidas que utilizamos para estilizar uma página web, de maneira mais geral elas se resumem em duas, a unidade de medida absoluta e a unidade de medida relativa.

**Unidade de medida absoluta**:
Essas são as unidades chamadas de “unidades naturais”, pois são medidas que não estão referenciadas a qualquer outra unidade, ou seja, não dependem de um valor de referência, são unidades físicas como o píxel, centímetro, metro.

Essas medidas são fixas e não mudam de acordo com as especificações do dispositivo. Esse tipo de medida é indicada para quando conhecemos perfeitamente as características físicas e as configurações das mídias onde serão exibidos nossos projetos.

**Unidade de medida relativa**: 
Essas são as unidades que estão referenciadas a uma outra unidade, segue os principais exemplos.

**Porcentagem**: 
Em primeiro lugar analisaremos a “%” que apesar de não ser considerada uma unidade de medida podemos dispor dela para criar layouts mais fluídos e responsivos, podemos por exemplo definir um elemento “PAI” com width de 100px e a partir disso definir que seus elementos “FILHOS” terão width de 50% e os seus elementos “NETOS” também terão width de 50%, isso implica que os elementos filhos terão 50px de largura e os elementos netos terão 25px de largura. 

Interessante pensar que quando definimos um elemento que não esteja dentro de nenhum outro, por padrão no css ele já será setado como width 100% (largura máxima do browser em que está sendo executado) entretanto analisaremos o vh (viewport height) e o vw (viewport width) que são alternativas mais viáveis quando se deseja referir-se a toda a tela do dispositivo em questão. Viewport nada mais é que a área visível de uma página web para o seu usuário, essa viewport pode variar de acordo com o dispositivo, sendo menor em celulares e maior em desktops, facilitando dessa forma criar um layout mais acessível e que independe do dispositivo em que está sendo renderizado.

**Vw(viewport width)**: 
Essa unidade se relaciona diretamente com a largura da viewport, onde 1vw representa 1% do tamanho da largura dessa área visível. A diferença entre vw e a % é que a porcentagem se refere ao elemento do contexto local, já o vw é relativo ao tamanho total da largura da viewport do usuário.

**Vh(viewport height)**: 
Essa unidade funciona da mesma forma que o vw, porém dessa vez, a referência será a altura e não a largura.

**Em**: 
Essa unidade também nos auxiliará a criar layouts mais responsivos, assim como a % o em é relativo a outro valor, sendo este o font-size de seu elemento “PAI”, podemos por exemplo definir um elemento “PAI” com o font-size de 10px e um elemento “FILHO” com o font-size de 2em, isto implica que o font-size do elemento “FILHO” será de 20px, segue a mesma lógica para outros cálculos.

**Rem**: 
Essa unidade relativa é referente ao elemento root de nossa aplicação, no nosso caso sabemos que a tag <html> é o elemento raiz de todos os documentos html e normalmente os browsers especificam o tamanho default da fonte do elemento root (raiz) sendo 16px. Desta forma segue os cálculos de que 1rem = 16px, 2rem = 32px. 



### 2.3 - Html e sua estilização padrão:

![](https://lh6.googleusercontent.com/e33HC8c5FYbiGWUy6_wH4enNBPWJB4ev6maZRGDOByATmkMAu1jeL1bBVTmZfFnjhyGyaNvF4DjnW46sPST6uq9skn9FxsmUVuRhXkuvnmyrtI2h9S5muDuWXzMwtiulGnljaKy9)

Quando criamos nossos elementos HTML podemos os referenciar de duas formas, a primeira forma é dando uma classe ao elemento criado e a segunda forma é dando um ID a esse elemento, de maneira geral o que diferencia essas formas de referência é que quando damos um ID a um elemento, este é único e sua estilização não poderá ser compartilhada com outros elementos, já quando damos uma classe a um elemento podemos referenciar vários outros com a mesma classe re-aproveitando, desta forma, a estilização definida à classe.

![](https://lh3.googleusercontent.com/9ozup39URb0Li-9AXthR6Jv4oX28jR0oG8AJRMav1jWpEXiXGffuk1r-MU1cbcDQXxEiRKHhmyqM3H4cF4YcZaMaRDXne2m-z2qH2ce0TJpRm5wZ5eInwWz5fWoe9s72gMe-ZgV0)

Quando criamos nossos elementos por padrão o html definirá um abaixo do outro, isto se torna um problema quando queremos criar layout onde as informações ficam dispostas de forma paralela. Para que possamos implementar o layout já proposto na tarefa de “Esqueleto do Sistema de Telemetria" (Esqueleto do sistema de telemetria em 04. Barcos | Trello), vamos lançar mão de tecnologias já dispostas no CSS3 como o FlexBox e Grid Layout.

### 2.4 - FlexBox:
A partir de agora veremos o comportamento dos elementos que recebem a propriedade de display: flex, de maneira mais geral temos dois comportamentos, o comportamento do elemento “PAI” este é onde será contido os demais elementos, e o comportamento dos elementos “FILHOS” este é o elemento que estará contido dentro do elemento “PAI”.



Display flex na classe “PAI”: 

![](https://lh5.googleusercontent.com/tsXpz3TGBS5pzPpRXL4zfOfEMcX_pEaoxkpvtsRexf6KFGLIV0ePM8aG2QhrDxMULW2Bl4m-IT_1x0zu40BPvlNUEW8J8cXeFR_JUNrIiak5g_eUrnbkY886iBwQ9RyuSE7wFZoo)

Quando escrevemos que o elemento pai terá um display: flex, já podemos notar algumas mudanças por exemplo ao invés dos elementos estarem dispostos um embaixo do outro, agora os elementos estarão dispostos um ao lado do outro, isso se dá pois por padrão a propriedade “flex-direction” já estará setada como “row”.  Podemos acessar algumas propriedades que são destinadas a este elemento pai, sendo elas: flex-direction, flex-wrap, justify-content, align-items, align-content.

**Flex-direction**: Define a direção dos flex itens. Por padrão ele é row (linha), por isso quando o display: flex; é adicionado, os elementos ficam em linha, um do lado do outro.

![](https://lh6.googleusercontent.com/Q1KzI9o29Pz5Gj64bucn_-xcfx6xh1srycGt5khe25fwoYyfD2t3Ndozmk4cElwhHS5rqjpdszjnguKGHocBArcIrjOa4F6hRCJ_pjhdlURMcCaHDTCGNB8v8rZHkkVopytASZdh)

* flex-direction: row/row-reverse/column/column-reverse

**Flex-wrap**: 	Define se os itens devem quebrar ou não a linha. Por padrão eles não quebram linhas, isso faz com que os flex itens sejam compactados além do limite do conteúdo.

![](https://lh4.googleusercontent.com/1B1Y8S8ILY3B54U_0Y0hEoZYv7E424PDU_eERnVwulJsKL03CfBNYvRgLLpttxDvrchS0tn_zb8NNL2oqDHSi4ug8SGbU9uLaTvyEnw1dTtoAmfOgj5DA-kQtzwnJSSpWjy8nfyh)


* flex-wrap: nowrap; // Valor padrão, não permite a quebra de linha.

* flex-wrap: wrap; // Quebra a linha assim que um dos flex itens não puder mais ser compactado.

* flex-wrap: wrap-reverse; // Quebra a linha assim que um dos flex itens não puder mais ser compactado. A quebra é na direção contrária, ou seja para a linha acima.

**Justify-content**: Alinha os itens flex no container de acordo com a direção. A propriedade só funciona se os itens atuais não ocuparem todo o container. 

![](https://lh6.googleusercontent.com/nwya-TzCZwux-ZhBjliIYTIguyaeOc1N50X_HvZEuiY5E505BVqoexvv3h-Buif9NfbfHLnlbQQTh9Qxp4Nam9E9m1Xp3Ipfay-FTqBw)

**Align-items**: Alinha os itens flex no container de acordo com a direção. A propriedade só funciona se os itens atuais não ocuparem todo o container.

![](https://lh5.googleusercontent.com/TYElhGuuX6kQxT2vASydaD0TX4fhtSDBMQjYTKZwVt0xUA70fnU784h5aKOMetayqGfvSC65KPB59AUBtDNCrMFQGAe_iIx4mxF5SCW2-Sd-dmakjNwiTu-cMPwd5Oe4vZQ6eb3D)


**Align-content**: Essa propriedade alinha as linhas do container em relação ao eixo vertical. A propriedade só funciona se existir mais de uma linha de flex-itens. Para isso o flex-wrap precisa ser wrap.

![](https://lh3.googleusercontent.com/XxwKHuW0PcfMi8UkWuIW26zK_cx79jMhN6vhnm3J3hNPD---7mUdSqBVbb3cWHUkaOe5mEMImvuk6EAiu9fHgjqo1yxWXN_T3x5nYP8R05sOn8OOm_Goji-yGNPmn4TTu8YkySX9)

### Display flex na classe “FILHO”:

**Flex-grow**: Define a habilidade de um flex item crescer. Por padrão o valor é zero, assim os flex itens ocupam um tamanho máximo relacionado ao conteúdo interno deles ou ao width definido.

![](https://lh4.googleusercontent.com/aRhRglQWUJi23G83QcoF69aOJMPPL23-UA8nk3QjjVfRrCdEWWotrxLVnPC5GqT7P8zFRbPtycqExVVBGt0pXWwmbH0lg4oJ0c7zvV3q6Xrb_Uc-pjb0fjaHRmfVrONpF5_S7ryf)

**Flex-basis**: Indica o tamanho inicial do flex item antes da distribuição do espaço restante.

* flex-basis: auto; // Esse é o padrão, ele faz com que a largura da base seja igual a do item. Se o item não tiver tamanho especificado, o tamanho será de acordo com o conteúdo.

* flex-basis: unidade; // Pode ser em %, em, px e etc.

* flex-basis: 0; // Se o grow for igual ou maior que 1, ele irá tentar manter todos os elementos com a mesma largura, independente do conteúdo (por isso 0 é o valor mais comum do flex-basis).

**Flex-shrink**: Define a capacidade de redução de tamanho do item.

* flex-shrink: 1; // Valor padrão, permite que os itens tenham os seus tamanhos (seja esse tamanho definido a partir de width ou flex-basis) reduzidos para caber no container.

* flex-shrink: 0; // Não permite a diminuição dos itens, assim um item com flex-basis: 300px; nunca diminuirá menos do que 300px, mesmo que o conteúdo não ocupe todo esse espaço.

* flex-shrink: número; // Um item com shrink: 3 diminuirá 3 vezes mais que um item com 1.





**Flex**: Atalho para as propriedades flex-grow, flex-shrink e flex-basis.

* flex: 1; // Define flex-grow: 1; flex-shrink: 1; e flex-basis: 0; (em alguns browsers define como 0%, pois estes ignoram valores sem unidades, porém a função de 0 e 0% é a mesma.)

* flex: 0 1 auto; // Esse é o padrão, se você não definir nenhum valor de flex ou para as outras propriedades separadas, o normal será flex-grow: 0, flex-shrink: 1 e flex-basis: auto.

* flex: 2; // Define exatamente da mesma forma que o flex: 1; porém neste caso o flex-grow será de 2, o flex-shrink continuará 1 e o flex-basis 0.

* flex: 3 2 300px; // flex-grow: 3, flex-shrink: 2 e flex-basis: 300px

**Order**: Modifica a ordem dos flex itens. Sempre do menor para o maior, assim order: 1, aparece na frente de order: 5.

![](https://lh5.googleusercontent.com/fLgAg2hyPDjxt2mNzVGUVK4PH-YDXWjdTR1a4W1zX5o_feSBtBY3-cLNaFiR3zeBii1f4tZ-maCXrCDKBL69_3kQfZuGkCcpJAp-ZDbx)



**Align-self**: O align-self serve para definirmos o alinhamento específico de um único flex item dentro do nosso container. 

![](https://lh3.googleusercontent.com/_ZFIFjcghbGD302r9NkN_c3YyKGHSb1GmMUzP2PQAw50NCeJjHazGsVKBwu40-ZbiGG8ZkiKdHLIVm_dnVMsuBnKuKWXcojhIWARHDXPx_eFDGuWqFFSQ3m0IMqirX97o9-zsj71)


### 2.5- Grid layout:
O universo do Grid Layout é ainda maior que o do flexbox, porém não é nosso objetivo aqui tratar os detalhes que o envolvem, iremos explorar de forma mais geral no que tange a criar colunas usando o modelo de grid. Voltaremos ao exemplo onde temos um elemento “PAI” contido por outros três elementos “FILHOS”, quando informamos que nosso elemento “PAI” terá um display grid, isso nos possibilita a acessar a propriedade “grid-template-columns” que poderá receber por exemplo 1fr 1fr 1fr, dessa forma criando três colunas de tamanhos iguais dentro do elemento “PAI”.

A unidade FR: Nas propriedades de grid podem ser utilizadas quaisquer unidades de medida. Para nos ajudar a criar layouts flexíveis utilizando o grid, foi criada uma unidade nova. A unidade fr que representa uma fração do espaço disponível no container do grid.

![](https://lh6.googleusercontent.com/Ajfufva6J7e-DnA4gVlXi-W4ad5SqnmeTmP0c6v5WyxND2xpXsn99XCv6IMo18gafDodbwvQbLQI3OcX7n8Qx6KFGQJeAnnGO0HaAKAMRMJqxs7DsdJpXNEemjvLIOeYx0yIWvZI)


## Referências:
Guia de Unidades no CSS | Alura Cursos Online
https://css-tricks.com/snippets/css/a-guide-to-flexbox/
https://origamid.com/projetos/flexbox-guia-completo/
https://www.origamid.com/projetos/css-grid-layout-guia-completo/
https://developer.mozilla.org/pt-BR/docs/Web/CSS
https://developer.mozilla.org/pt-BR/docs/Web/CSS/CSS_Grid_Layout/Basic_Concepts_of_Grid_Layout
