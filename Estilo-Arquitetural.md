<p align="justify"> O estilo arquitetural é como foi montada a arquitetura do projeto, bem como os padrões de projetos utilizados na elaboração do mesmo. </p>

<p align="justify"> O estilo arquitetural escolhido foi o padrão MVC(model-view-controller) que é explicado na parte da ([arquitetura](https://github.com/LaTaxeEstLeVol/TaxeFacile/wiki/Arquitetura))</p>

([arquitetura](https://github.com/LaTaxeEstLeVol/TaxeFacile/wiki/Arquitetura))

<p align="justify"> Os padrões de projeto encontrados na elaboração do projeto <i>TaxeFacile</i> foram sobretudo o <i>Template Method</i> e o <i>Strategy</i>.

## 1.0 Strategy

<p align="justify"> Os impostos : "PIS", "COFINS", "CSLL", e "IRPJ" foram os impostos que foram encontrados com este padrão, pois esses impostos possuem estratégias diferentes na realização do cálculo dos impostos, por tanto o <i>Strategy</i> foi o que mais se adaptou ao contexto inserido.</p>

<p align="justify"> Abaixo é mostrado um exemplo de como foi montado no diagrama de classe. </p>

<img src="https://raw.githubusercontent.com/wiki/LaTaxeEstLeVol/TaxeFacile/imgs/pisEcofins.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/LaTaxeEstLeVol/TaxeFacile/imgs/pisEcofins.png)

## 2.0 Template Method

<p align="justify"> Os impostos : "FGTS" e "ICMS" foram os impostos que melhor se adaptam para o padrão de projeto <i>Template Method</i>, pois esse padrão de projeto possui a ideia de serem realizados passos para se alcançar um resultado, e como ambos impostos precisam seguir alguns passos antes do resultado final, o <i>Template Method</i> foi o escolhido nesse contexto.</p>

<p align="justify"> Abaixo é mostrado como esse padrão de projeto foi montado no diagrama de classe.</p>

<img src="https://raw.githubusercontent.com/wiki/LaTaxeEstLeVol/TaxeFacile/imgs/fgtsEicms.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/LaTaxeEstLeVol/TaxeFacile/imgs/fgtsEicms.png)