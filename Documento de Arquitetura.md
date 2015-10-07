## Finalidade

Este documento apresenta uma visão geral da arquitetura do software, ou seja, o modo como este é implementado. Por meio de diferentes tipos de visões que se propõem a demonstrar aspectos da arquitetura.

## Escopo

Neste documento pretende-se mostrar os principais aspectos da arquitetura do sistema web denominado Busine.me. A arquitetura será demonstrada através de um conjunto de visões, que juntas pretendem demonstrar os principais aspectos técnicos da arquitetura, desde de o desenho até a implementação. Será destacada em cada parte o motivo da criação de cada visão e qual a sua influência para o sistema como um todo, buscando sempre alta coesão e baixo acoplamento.

### Model-View-Controller(MVC)

O padrão escolhido para a arquitetura foi o MVC (model, view ,controller), padrão que permite que o usuário interaja apenas com camada view reservando todo o código para o desenvolvedor. O MVC é uma arquitetura, ou padrão de projeto, que permite dividir o sistema em camadas permitindo a resolução de problemas futuros independente de sua complexidade.


### Visão Lógica


####Diagrama de Colaboração

[[images/colaboracao.png]]