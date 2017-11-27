1. [FGTS]()    
2. [PIS]()    
  2.1. [Não acumulado]()    
  2.2. [Acumulado]()  
3. [COFINS]()    
  3.1. [Não acumulado]()    
  3.2. [Acumulado]()    
4. [CSLL]()    
5. [ICMS]()    

## 1. FGTS

### 1.1 TemplateFGTS
```java

public abstract class TemplateFGTS extends Tax {

	private double grossSalary = 0.0;
	private int monthsWorked = 0;
	private double fgtsAccumulated = 0.0;
	private double monthlyDepositedAmount = 0.0;

	@Override
	public double calcule(Tax tax) {
		
		TemplateFGTS fgts = (TemplateFGTS) tax;
		calculeDepositedAmount(fgts);
		return calculeFgtsAccumulated(fgts);
	}
	
	public abstract double calculeFgtsAccumulated(TemplateFGTS fgts);
	public abstract double calculeDepositedAmount(TemplateFGTS fgts);
}
```
### 1.2 FGTS

```java

public class FGTS extends TemplateFGTS {

	@Override
	public double calculeDepositedAmount(TemplateFGTS fgts) {
		
		double aliquot = 8.0/100.0;
		fgts.setAliquot(aliquot);
		return fgts.getGrossSalary() * fgts.getAliquot();
	}
	
	@Override
	public double calculeFgtsAccumulated(TemplateFGTS fgts) {
		
		return calculeDepositedAmount(fgts) * fgts.getMonthsWorked();
	}
}
```

### 1.3 Como chamar o FGTS

```java

	TemplateFGTS fgts = new FGTS();
	fgts.setGrossSalary(10000);
	fgts.calculeFgtsAccumulated(fgts);
	fgts.setMonthlyDepositedAmount(10);
	System.out.println("FGTS: " + fgts.calcule(fgts));

```



## 2. PIS

### 2.1 Lucro Presumido

```java
import controller.PISProfitPresumedStrategy;
import model.PIS;

	PIS pis = new PISProfitPresumedStrategy();
	pis.setMonthlyIncome(10000);
	pis.calculePIS(pis);
	System.out.println("O valor do imposto é " + pis.calculePIS(pis) + "." );

```

### 2.2 Lucro Real

```java
import controller.PISProfitRealStrategy;
import model.PIS;

	PIS pis2 = new PISProfitRealStrategy();
	pis2.setMonthlyIncome(30000);
	pis2.setAccreditedPurchase(12000);
	pis2.calculePIS(pis2);
	System.out.println("O valor é " + pis2.calculePIS(pis2) + ".");

```

## 3. COFINS

### 3.1 Lucro Presumido

```java
import controller.COFINSProfitPresumedStrategy;
import model.COFINS;

	COFINS cofins = new COFINSProfitPresumedStrategy();
	cofins.setMonthlyIncome(10000);
	System.out.println("Valor: " + cofins.calculeCOFINS(cofins));

```

### 3.2 Lucro Real

```java
import controller.COFINSProfitRealStrategy;
import model.COFINS;

	COFINS cofins = new COFINSProfitRealStrategy();
	cofins.setMonthlyIncome(10000);
	cofins2.setAccreditedPurchase(5000);
	System.out.println("Valor: " + cofins.calculeCOFINS(cofins));

```

## 4. CSLL

### 4.1. Lucro Real

```java
import controller.CSLLProfitRealStrategy;
import model.CSLL;

	CSLL csll = new CSLLProfitRealStrategy();
	csll.setFirstTrimester(5000);
	csll.setSecondTrimester(5000);
	csll.setThirdTrimester(10000);
	csll.setFourthTrimester(10000);
	System.out.println("CSLL: " + csll.calculeCSLL(csll));

```

### 4.2. Lucro Presumido

```java
import controller.CSLLProfitPresumedStrategy;
import model.CSLL;

	CSLL csll1 = new CSLLProfitPresumedStrategy();
	csll1.setFirstTrimester(5000);
	csll1.setSecondTrimester(5000);
	csll1.setThirdTrimester(10000);
	csll1.setFourthTrimester(10000);
	System.out.println("CSLL presumido: " + csll1.calculeCSLL(csll1));

```

## 5. ICMS

```java
import controller.ICMS;
import model.TemplateICMS;

	TemplateICMS icms = new ICMS();
	icms.setStateDestiny("DF");
	icms.setStateOrigin("DF");
	icms.setProductValue(1000);
	System.out.println("Valor do ICMS de destino: " + icms.calcule(icms) + ".");
```