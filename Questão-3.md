### Pergunta
3. Atualmente, diversas aplicações escritas em Java estão deixando de serem desenvolvidas para rodarem em servidores (JBoss, Tomcat), adotando ferramentas que disponibilizam um servidor embutido na própria ferramenta. Quais são os principais desafios ao se tomar uma decisão dessas? Justifique sua resposta.

### Resposta
As configurações de servidor de aplicação passam a ser individuais, sendo necessário para cada aplicação configurar logs, monitoramento e segurança e atualizações.
Não é possível compartilhar recursos entre aplicações, tendo que modificar a aplicação para que ela se torne stateless.
E sempre que for atualizar a aplicação deve se levar em conta que será necessário o restart do servidor, independete da mudança.

