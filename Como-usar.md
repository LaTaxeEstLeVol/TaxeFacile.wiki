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
  * username = "" (nesse campo fica o username que você configurou na sua máquina)    
  * password = "" (nesse campo fica o password que você configurou na sua máquina)   
* Conectar-se ao banco

* Abaixo fica um exemplo de como pode ser utilizado o ICMS no contexto em que desejar aplicar.

```java
import controller.ICMS;
import model.TemplateICMS;

	TemplateICMS icms = new ICMS();
	icms.setStateDestiny("DF");
	icms.setStateOrigin("DF");
	icms.setProductValue(1000);
	System.out.println("Valor do ICMS de destino: " + icms.calcule(icms) + ".");
``` 

* A parte da biblioteca que involve o ICMS possui os seguintes scripts para serem utilizados no banco da sua aplicação.

<b>Script da criação do banco</b>

CREATE DATABASE IF NOT EXISTS TaxeFacile;
Use TaxeFacile;

CREATE TABLE IF NOT EXISTS ICMS (
	idICMS INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
	stateOrigin VARCHAR(18) NOT NULL,
	aliquot DOUBLE NOT NULL,
	stateDestiny VARCHAR(18) NOT NULL
);

<b>Script da inserção dos dados no banco</b>

Use TaxeFacile;

INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('AC',0.17,'AC');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('AL',0.18,'AL');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('AM',0.18,'AM');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('AP',0.18,'AM');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('BA',0.18,'BA');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('CE',0.18,'CE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('DF',0.18,'DF');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('ES',0.17,'ES');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('GO',0.17,'GO');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MA',0.18,'MA');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MT',0.17,'MT');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MS',0.17,'MS');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.18,'MG');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PA',0.17,'PA');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PB',0.18,'PB');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.18,'PR');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PE',0.18,'PE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PI',0.18,'PI');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RN',0.18,'RN');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.18,'RS');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.20,'RJ');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RO',0.175,'RO');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RR',0.17,'RR');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SC',0.17,'SC');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SP',0.18,'SP');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SE',0.18,'SE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('TO',0.18,'TO');

INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'AC');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'AL');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'AM');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'AP');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'BA');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'CE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'DF');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'ES');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'GO');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'MA');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'MT');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'MS');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'PA');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'PB');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'PE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'PI');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'RN');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'RO');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'RR');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'SE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('MG',0.07,'TO');

INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'AC');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'AL');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'AM');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'AP');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'BA');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'CE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'DF');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'GO');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'MA');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'MT');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'MS');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'PA');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'PB');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'PE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'RN');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'RO');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'RR');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'SE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('PR',0.07,'TO');

INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'AC');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'AL');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'AM');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'AP');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'BA');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'CE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'DF');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'GO');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'MT');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'MS');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'PA');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'PB');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'PE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'PI');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'RN');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'RO');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'RR');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'SE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RS',0.07,'TO');

INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.07,'AC');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.07,'AL');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.07,'AM');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.07,'AP');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.07,'BA');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.07,'CE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.07,'DF');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.07,'GO');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.07,'MT');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.07,'MS');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.07,'PA');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.07,'PB');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.07,'PE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.07,'PI');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.07,'RN');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.07,'SE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('RJ',0.07,'TO');

INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SC',0.07,'AC');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SC',0.07,'AL');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SC',0.07,'AM');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SC',0.07,'AP');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SC',0.07,'BA');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SC',0.07,'CE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SC',0.07,'DF');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SC',0.07,'GO');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SC',0.07,'MT');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SC',0.07,'PA');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SC',0.07,'PB');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SC',0.07,'PE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SC',0.07,'PI');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SC',0.07,'RN');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SC',0.07,'SE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SC',0.07,'TO');

INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SP',0.07,'AC');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SP',0.07,'AL');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SP',0.07,'AM');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SP',0.07,'AP');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SP',0.07,'BA');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SP',0.07,'CE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SP',0.07,'GO');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SP',0.07,'MT');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SP',0.07,'PA');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SP',0.07,'PB');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SP',0.07,'PE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SP',0.07,'PI');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SP',0.07,'RN');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SP',0.07,'SE');
INSERT INTO ICMS (stateOrigin,aliquot,stateDestiny) VALUES ('SP',0.07,'TO');