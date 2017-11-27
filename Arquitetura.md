### Estilo Arquitetural

Para o trabalho foi ut

<p align = "justify"> O padrão arquitetural mais comum é o padrão em camadas, <i>layared pattern</i> ou como é conhecido também por padrão n-camadas;

Componentes com a arquitetura em camadas são organizadas em camadas horizontais, com cada camada atuando um papel específico na aplicação (por exemplo: lógica do negócio ou lógica de apresentação). Embora a arquitetura não especifique o número e os tipos de camadas que devem existir no padrão, várias camadas consiste o padrão quatro camadas: Apresentação, negócio, persistência e banco de dados. Que em muitos casos, a camada de negócios e persistências são combinadas em uma camada.

<img src="https://www.safaribooksonline.com/library/view/software-architecture-patterns/9781491971437/assets/sapr_0102.png">

Estimula a organização da arquitetura do sistema em um conjunto de camadas coesas com fraco acoplamento entre elas.
 Cada camada possui um propósito bem definido.
 A camada superior conhece apenas a camada imediatamente inferior (que fornece seus serviços através de uma interface)

Cada camada é formada por um conjunto de classes com um determinado propósito.



### Model View Controller

Separar dados ou lógica de negócios (Model) da interface do usuário (View) e do fluxo da aplicação (Control)
A idéia é permitir que uma mesma lógica de negócios possa ser acessada e visualizada através de várias interfaces.
Na arquitetura MVC, a lógica de negócios (chamaremos de Modelo) não sabe de quantas nem quais interfaces com o usuário estão exibindo seu estado.


<img src="https://raw.githubusercontent.com/wiki/LaTaxeEstLeVol/TaxeFacile/imgs/mvc.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/LaTaxeEstLeVol/TaxeFacile/imgs/mvc.png)


### Referência 

http://www.dsc.ufcg.edu.br/~jacques/cursos/map/html/arqu/mvc/mvc.htm

https://www.safaribooksonline.com/library/view/software-architecture-patterns/9781491971437/ch01.html