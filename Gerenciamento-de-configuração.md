# Política de branch

A política de <i>branches</i> terá como base a <b>master-slave</b>, onde se tem uma branch escolhida como mestre (master), e as outras são ditas escravas dessa branch.

Quando uma modificação tiver que ser feita, o desenvolvedor vai criar uma branch NOMEDABRANCH a partir da master com o nome da issue de tal modificação. Por exemplo: 
```
issue93
``` 
Para o trabalho que envolve vários nomes de impostos, cada imposto deverá ter sua respectiva branch com o nome do imposto com o acréscimo de Tax. Por exemplo:
```
inssTax
```

A master deverá ser estar atualizada ao fim das modificações de outras branches, desde que esteja estável.

# Política de commits

Os commits devem ser feitos utilizando a língua inglesa com mensagens claras e objetivas. As mensagens devem estar no passado, visto que "foi realizado tal ação".