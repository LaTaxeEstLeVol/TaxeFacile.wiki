1. [FGTS]()    
2. [PIS]()    
  2.1. [Não acumulado]()    
  2.2. [Acumulado]()  
3. [COFINS]()    
  3.1. [Não acumulado]()    
  3.2. [Acumulado]()    
4. [CSLL]()    
5. [ICMS]()    

## 1. PIS

### 1.1 Lucro Presumido

```java
import controller.PISProfitPresumedStrategy;
import model.PIS;

	PIS pis = new PISProfitPresumedStrategy();
	pis.setMonthlyIncome(10000);
	pis.calculePIS(pis);
	System.out.println("O valor do imposto é " + pis.calculePIS(pis) + "." );

```

### 1.2 Lucro Real

```java
import controller.PISProfitRealStrategy;
import model.PIS;

	PIS pis2 = new PISProfitRealStrategy();
	pis2.setMonthlyIncome(30000);
	pis2.setAccreditedPurchase(12000);
	pis2.calculePIS(pis2);
	System.out.println("O valor é " + pis2.calculePIS(pis2) + ".");

```

## 1. COFINS

### 1.1 Lucro Presumido

```java
import controller.COFINSProfitPresumedStrategy;
import model.COFINS;

	COFINS cofins = new COFINSProfitPresumedStrategy();
	cofins.setMonthlyIncome(10000);
	System.out.println("Valor: " + cofins.calculeCOFINS(cofins));

```

### 1.2 Lucro Real

```java
import controller.COFINSProfitRealStrategy;
import model.COFINS;

	COFINS cofins = new COFINSProfitRealStrategy();
	cofins.setMonthlyIncome(10000);
	cofins2.setAccreditedPurchase(5000);
	System.out.println("Valor: " + cofins.calculeCOFINS(cofins));

```

## 3. 