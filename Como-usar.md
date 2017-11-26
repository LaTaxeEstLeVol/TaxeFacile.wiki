### Contextualizando 

<p align = "justify"> A biblioteca foi feita em java, com a utilização da IDE Eclipse. Possui cálculos de impostos voltados para Micro e Pequenas empresas. E sua utilização facilita tais cálculos, apenas com as chamadas dos métodos e as atribuições das variáveis necessárias. Este tutorial está baseado no uso da IDE Eclipse. </p>

Impostos calculados:

- [x] FGTS
- [x] PIS
- [x] COFINS
- [x] CSLL
- [x] ICMS

#### Ferramentas

Ter instalado:

* Eclipse (versão utilizada: Oxygen)

Para a utilização de alguns <i>impostos</i> será necessário ter instalado:

* Mysql


### Como usar?

<p align = "justify">  Para a utilização da biblioteca é necessário adicionar o <b>.jar </b> <i>taxefacile</i> em <i>Referenced Libraries</i>. Para isso siga

```Referenced Libraries > Build Path > Configure Build Path```

<img src="https://raw.githubusercontent.com/wiki/LaTaxeEstLeVol/TaxeFacile/imgs/t2.png">

Seguindo, selecione o botão  ```Add External JARs...``` , localize o arquivo e clique em ```Apply and Close```

<img src="https://raw.githubusercontent.com/wiki/LaTaxeEstLeVol/TaxeFacile/imgs/t3.png">

### Como usar no código

Para chamar os métodos, basta instanciar o tipo do imposto, importar os pacotes, <i>settar</i> as variáveis e chamar o método que calcula o imposto. Segue o exemplo do cálculo do PIS com sabe no Lucro Presumido:

```java
import controller.PISProfitPresumedStrategy;
import model.PIS;

	PIS pis = new PISProfitPresumedStrategy();
	pis.setMonthlyIncome(10000);
	pis.calculePIS(pis);
	System.out.println("O valor do imposto é " + pis.calculePIS(pis) + "." );

``` 

Para o uso dos métodos do <b>ICMS</b> será necessário adicionar no `JRE System Library` 

* mysql-connector-java-5.1.38-bin.jar ([link](https://downloads.mysql.com/archives/c-j/))
* Criar um banco de dados com as seguintes informações localizado no arquivo: dao/ConnectionSQL.java    
  * serverName = "localhost"     
  * mydatabase = "TaxeFacile"    
  * username = "root"    
  * password = "bgatahkei"    
* Conectar-se ao banco

```java
import controller.ICMS;
import model.TemplateICMS;

	TemplateICMS icms = new ICMS();
	icms.setStateDestiny("DF");
	icms.setStateOrigin("DF");
	icms.setProductValue(1000);
	System.out.println("Valor do ICMS de destino: " + icms.calculeDestiny(icms) + ".");
``` 


