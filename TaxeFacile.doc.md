1. [FGTS](https://github.com/LaTaxeEstLeVol/TaxeFacile/wiki/TaxeFacile.doc#1-fgts)    
2. [PIS](https://github.com/LaTaxeEstLeVol/TaxeFacile/wiki/TaxeFacile.doc#2-pis)     
3. [COFINS](https://github.com/LaTaxeEstLeVol/TaxeFacile/wiki/TaxeFacile.doc#3-cofins)     
4. [CSLL](https://github.com/LaTaxeEstLeVol/TaxeFacile/wiki/TaxeFacile.doc#4-csll)    
5. [ICMS](https://github.com/LaTaxeEstLeVol/TaxeFacile/wiki/TaxeFacile.doc#5-icms)    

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

### 2.1 PIS

```java

public abstract class PIS extends Tax { 

	private double monthlyIncome = 0.0;
	private double accreditedPurchase = 0.0;
	private String typeRegiment = "";

		@Override
	public double calcule(Tax tax) {

		PIS pis = (PIS) tax;

		if (typeRegimentPIS(pis)) {
			return new PISProfitRealStrategy().calculePIS(pis);
		} else {
			return new PISProfitPresumedStrategy().calculePIS(pis);
		}

	}

	private boolean typeRegimentPIS(PIS pis) {

		if (pis.typeRegiment.equals("Lucro Real")) {
			return true;
		} else {
			return false;
		}
	}

	public abstract double calculePIS(PIS pis);

}
```

### 2.2 PISProfitRealStrategy

```java

public class PISProfitRealStrategy extends PIS {

	@Override
	public double calculePIS(PIS pis) {

		double aliquot = (double) 1.65 / 100;
		pis.setAliquot(aliquot);

		return partialPIS(pis) - totalCredit(pis);
	}

	public double partialPIS(PIS pis) {

		return pis.getMonthlyIncome() * pis.getAliquot();
	}

	public double totalCredit(PIS pis) {

		return pis.getAccreditedPurchase() * pis.getAliquot();
	}

}
```

### 2.3 PISProfitPresumedStrategy

```java

public class PISProfitPresumedStrategy extends PIS {

	@Override
	public double calculePIS(PIS pis) {
		double aliquot = (double) 0.65 / 100;
		pis.setAliquot(aliquot);

		return pis.getMonthlyIncome() * pis.getAliquot();
	}
}
```

### 2.4 Como chamar o PIS(separadamente)

```java
import controller.PISProfitPresumedStrategy;
import model.PIS;

	PIS pis = new PISProfitPresumedStrategy();
	pis.setMonthlyIncome(10000);
	pis.calculePIS(pis);
	System.out.println("O valor do imposto é " + pis.calculePIS(pis) + "." );

	PIS pis2 = new PISProfitRealStrategy();
	pis2.setMonthlyIncome(30000);
	pis2.setAccreditedPurchase(12000);
	pis2.calculePIS(pis2);
	System.out.println("O valor é " + pis2.calculePIS(pis2) + ".");
```

## 3. COFINS

### 3.1 COFINS


```java
public abstract class COFINS extends Tax {

	private double monthlyIncome = 0.0;
	private double accreditedPurchase = 0.0;
	private String typeRegiment = "";

	@Override
	public double calcule(Tax tax) {

		COFINS cofins = (COFINS) tax;

		if (typeRegimentCOFINS(cofins) == true) {
			return new COFINSProfitRealStrategy().calculeCOFINS(cofins);
		} else {
			return new COFINSProfitPresumedStrategy().calculeCOFINS(cofins);
		}
	}

	private boolean typeRegimentCOFINS(COFINS cofins) {

		if (cofins.typeRegiment.equals("Lucro Real")) {
			return true;
		} else {
			return false;
		}
	}

	public abstract double calculeCOFINS(COFINS cofins);
}
```

### 3.1 COFINSProfitRealStrategy

```java
public class COFINSProfitRealStrategy extends COFINS {

	@Override
	public double calculeCOFINS(COFINS cofins) {
		
		double aliquot = (double) 7.6/100;
		cofins.setAliquot(aliquot);
		
		return partialCofins(cofins) - totalCredit(cofins);
	}
	
	public double partialCofins(COFINS cofins) {
				
		return cofins.getMonthlyIncome() * cofins.getAliquot(); 
	}
	
	public double totalCredit(COFINS cofins) {
		
		return cofins.getAccreditedPurchase() * cofins.getAliquot();
	}
}

```

### 3.2 COFINSProfitPresumedStrategy

```java
public class COFINSProfitPresumedStrategy extends COFINS {

	@Override
	public double calculeCOFINS(COFINS cofins) {
		
		double aliquot = (double) 3.0/100;
		cofins.setAliquot(aliquot);
		
		return cofins.getMonthlyIncome() * cofins.getAliquot();
	}
}
```

### 3.3 Como chamar o COFINS(Separadamente)

```java

	PIS pis = new PISProfitPresumedStrategy();
	pis.setMonthlyIncome(10000);
	pis.calculePIS(pis);
	System.out.println("O valor do imposto é " + pis.calculePIS(pis) + "." );

	PIS pis2 = new PISProfitRealStrategy();
	pis2.setMonthlyIncome(30000);
	pis2.setAccreditedPurchase(12000);
	pis2.calculePIS(pis2);
	System.out.println("O valor é " + pis2.calculePIS(pis2) + ".");

```

## 4. CSLL

### 4.1. CSLL

```java
public abstract class CSLL extends Tax {

	private String typeRegiment = "";
	private double firstTrimester = 0.0;
	private double secondTrimester = 0.0;
	private double thirdTrimester = 0.0;
	private double fourthTrimester = 0.0;

	@Override
	public double calcule(Tax tax) {
		
		CSLL csll = (CSLL) tax;
		
		if (typeRegiment(csll) == true) {
			return new CSLLProfitRealStrategy().calculeCSLL(csll);
		} else {
			return new CSLLProfixPresumedStrategy().calculeCSLL(csll);
		}
	}

	private boolean typeRegiment(CSLL csll) {
		
		if (csll.getTypeRegiment().equals("Lucro Real")) {
			return true;
		} else {
			return false;
		}
	}
	
	public abstract double calculeFirstTrimester(CSLL csll);
	public abstract double calculeSecondTrimester(CSLL csll);
	public abstract double calculeThirdTrimester(CSLL csll);
	public abstract double calculeFourthTrimester(CSLL csll);
	public abstract double calculeCSLL(CSLL csll);
}

```

### 4.2. CSLLProfitRealStrategy

```java
public class CSLLProfitRealStrategy extends CSLL {
	
	@Override
	public double calculeCSLL(CSLL csll) {
		
		double aliquot = 9.0/100.0;
		csll.setAliquot(aliquot);
		
		double result = 0;
		double first = calculeFirstTrimester(csll);
		double second = calculeSecondTrimester(csll);
		double third = calculeThirdTrimester(csll);
		double fourth = calculeFourthTrimester(csll);
		
		result = first + second + third + fourth;
		return result;
	}

	@Override
	public double calculeFirstTrimester(CSLL csll) {

		return csll.getFirstTrimester() * csll.getAliquot();
	}

	@Override
	public double calculeSecondTrimester(CSLL csll) {

		return csll.getSecondTrimester() * csll.getAliquot();
	}

	@Override
	public double calculeThirdTrimester(CSLL csll) {

		return csll.getThirdTrimester() * csll.getAliquot();
	}

	@Override
	public double calculeFourthTrimester(CSLL csll) {

		return csll.getFourthTrimester() * csll.getAliquot();
	}
}

```

### 4.3 CSLLProfitPresumedStrategy

```java
public class CSLLProfixPresumedStrategy extends CSLL{

	@Override
	public double calculeCSLL(CSLL csll) {
		
		double aliquot = 2.88/100.0;
		csll.setAliquot(aliquot);
		
		double result = 0;
		double first = calculeFirstTrimester(csll);
		double second = calculeSecondTrimester(csll);
		double third = calculeThirdTrimester(csll);
		double fourth = calculeFourthTrimester(csll);
		
		result = first + second + third + fourth;
		return result;
	}
	
	@Override
	public double calculeFirstTrimester(CSLL csll) {

		return csll.getFirstTrimester() * csll.getAliquot();
	}

	@Override
	public double calculeSecondTrimester(CSLL csll) {
		
		return csll.getSecondTrimester() * csll.getAliquot();
	}

	@Override
	public double calculeThirdTrimester(CSLL csll) {

		return csll.getThirdTrimester() * csll.getAliquot();
	}

	@Override
	public double calculeFourthTrimester(CSLL csll) {

		return csll.getFourthTrimester() * csll.getAliquot();
	}
}
```

### 4.4 Como usar o CSLL(Separadamente)

```java

	CSLL csll = new CSLLProfitRealStrategy();
	csll.setFirstTrimester(5000);
	csll.setSecondTrimester(5000);
	csll.setThirdTrimester(10000);
	csll.setFourthTrimester(10000);
	System.out.println("CSLL: " + csll.calculeCSLL(csll));

	CSLL csll1 = new CSLLProfitPresumedStrategy();
	csll1.setFirstTrimester(5000);
	csll1.setSecondTrimester(5000);
	csll1.setThirdTrimester(10000);
	csll1.setFourthTrimester(10000);
	System.out.println("CSLL presumido: " + csll1.calculeCSLL(csll1));
```

## 5. ICMS

### 5.1 TemplateICMS

```java
public abstract class TemplateICMS extends Tax{

	private double productValue = 0.0;
	private String stateOrigin = "";
	private String stateDestiny = "";
	
	protected ICMSDao icmsDao = new ICMSDao();

	@Override
	public double calcule(Tax tax) {
		TemplateICMS icms = (TemplateICMS) tax;
		
		if(icmsDao.getAliquotOrigin((ICMS) icms) == true) {
			
			return calculeOrigin(icms);
		} else {
			
			return calculeDestiny(icms);
		}
	}
	
	public abstract double calculeOrigin(TemplateICMS icms);
	public abstract double calculeDestiny(TemplateICMS icms);
}
```

### 5.2 ICMS

```java
public class ICMS extends TemplateICMS {

	@Override
	public double calculeOrigin(TemplateICMS icms) {

		double value = 0.0;

		value = icms.getProductValue() * icms.getAliquot();

		return value;
	}

	@Override
	public double calculeDestiny(TemplateICMS icms) {

		double value = 0.0;

		if (icmsDao.getAliquotDestiny((ICMS) icms) == true) {

			value = icms.getProductValue() * icms.getAliquot();
		}
		return value;
	}
}
```

### 5.3 Como usar o ICMS
```java
import controller.ICMS;
import model.TemplateICMS;

	TemplateICMS icms = new ICMS();
	icms.setStateDestiny("DF");
	icms.setStateOrigin("DF");
	icms.setProductValue(1000);
	System.out.println("Valor do ICMS de destino: " + icms.calcule(icms) + ".");
```