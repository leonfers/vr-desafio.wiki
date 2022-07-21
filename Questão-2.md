### Pergunta
2. Descreva quais são as principais limitações ao se adotar servidores de aplicação em uma arquitetura orientada a microsserviços. 

### Resposta
Para que faça sentido a escolha de microserviços na arquitetura da aplicação, será necessário o uso de múltiplos servidores de aplicação (Um para cada serviço), tendo em vista que se todos os serviços rodarem na mesma instância o comportamento seria similar ao de um monolito.
Como as aplicações rodam em mútiplos servidores, nada pode ser compartilhado entre elas, requerindo que as aplicações sejam stateless.
Outro problema que vem do fato de ter que usar multiplos servidores de aplicações é o tamanho destes, que por terem muitos recursos, pensam bastante além de demorarem na inicialização. Alguns servidores possuem versões menores, ou embeded para serem utilizados, o que mitiga um parte destes problemas.




