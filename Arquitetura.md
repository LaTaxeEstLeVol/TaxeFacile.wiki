### Introdução

<p align = "justify">Para o trabalho foi utilizado o n-camadas, e o MVC foi utilizado neste repositório para testar visualmente o funcionamento correto dos cálculos. </p>

<p align="justify"> O estilo arquitetural é como foi montada a arquitetura do projeto, bem como os padrões de projetos utilizados na elaboração do mesmo. </p>

<p align="justify"> Os padrões de projeto encontrados na elaboração do projeto <i>TaxeFacile</i> foram sobretudo o <i>Template Method</i> e o <i>Strategy</i>.

### Estilo Arquitetural

<p align = "justify"> O padrão arquitetural mais comum é o padrão em camadas, <i>layared pattern</i> ou como é conhecido também por padrão n-camadas; </p>

<p align = "justify"> Componentes com a arquitetura em camadas são organizadas em camadas horizontais, com cada camada atuando um papel específico na aplicação (por exemplo: lógica do negócio ou lógica de apresentação). Embora a arquitetura não especifique o número e os tipos de camadas que devem existir no padrão, várias camadas consiste o padrão quatro camadas: Apresentação, negócio, persistência e banco de dados. Que em muitos casos, a camada de negócios e persistências são combinadas em uma camada.</p>

<img src="https://www.safaribooksonline.com/library/view/software-architecture-patterns/9781491971437/assets/sapr_0102.png">

<p align = "justify"> Estimula a organização da arquitetura do sistema em um conjunto de camadas coesas com fraco acoplamento entre elas. </p>

* Cada camada possui um propósito bem definido.
* A camada superior conhece apenas a camada imediatamente inferior (que fornece seus serviços através de uma interface)
* Cada camada é formada por um conjunto de classes com um determinado propósito.


### Model View Controller

<p align = "justify"> Separar dados ou lógica de negócios (Model) da interface do usuário (View) e do fluxo da aplicação (Control). A ideia é permitir que uma mesma lógica de negócios possa ser acessada e visualizada através de várias interfaces. Na arquitetura MVC, a lógica de negócios (chamaremos de Modelo) não sabe de quantas nem quais interfaces com o usuário estão exibindo seu estado.

<img src="https://raw.githubusercontent.com/wiki/LaTaxeEstLeVol/TaxeFacile/imgs/mvc.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/LaTaxeEstLeVol/TaxeFacile/imgs/mvc.png)

### Arquitetura da biblioteca

<p align = "justify"> Como dito anteriormente o projeto foi feito com os conceitos de arquitetura n-camadas, e o repositório atual foi realizado no padrão MVC juntamente com as camadas <i>dao</i> e <i>persistência</i>. Entretanto, só foi utilizada a camada <b>view</b> para testar visualmente os cálculos.


### Referência 

http://www.dsc.ufcg.edu.br/~jacques/cursos/map/html/arqu/mvc/mvc.htm

https://www.safaribooksonline.com/library/view/software-architecture-patterns/9781491971437/ch01.html