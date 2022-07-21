### Pergunta
1. Recebemos um código desenvolvido por terceiros de um sistema que possui alto volume de lógica de negócio e apresenta as seguintes características:
* O sistema recebe requisições REST, está dividido em camadas e possui classes de domínio;
* O controller recebe a requisição e está com toda lógica de negócio. Monta e repassa o domínio para a aplicação;
* A aplicação tem a responsabilidade de repassar o objeto pronto para o repositório;
* O repositório apenas persiste os objetos mapeados do hibernate através de spring data;
* O domínio apenas faz o mapeamento para o BD;
* Nenhum teste unitário foi escrito.
* O sistema está escrito em java para rodar como spring boot.

Apresente observações/problemas sobre essa solução.
Comente qual(is) a(s) sua(s) estratégia(s) para melhorar este sistema em termos de qualidade e manutenção. Justifique suas decisões.

### Resolução

Para melhorar a manutenibilidade do código as minhas sugestões seriam as seguintes:

1. Antes de fazer as devidas refatorações, criar testes de integração (Não foi explicado se possui) para garantir a funcionalidade dos endpoints REST da aplicação.

2. Mover a lógica de negócios para as classes de domíno da aplicação, para facilitar o reuso em outros controlers/endpoints, assim como facilitar a escrita de testes.

3. Criar testes unitários para validar a funcionalidade das classes de domínio que foram criadas.

4. Remover toda e qualquer referência de banco de dados ou persistência das classe de domínio da aplicação, migrando tudo para uma camada de persistência (Que contém as entidades e repositórios) e utlizando DTOs para transferir os dados.

5. Os repositório ficam responsáveis por persistir as entidades a partir dos DTOs enviados pelas classes de domínio, assim como consultas destas entidades.

6. As próprias entidades ficam responsáveis por se construir a partir de um método build.

7. Criar testes unitários para validar a funcionalidades dos repositórios e entidades.

Fazendo estas modificações o sistema ficará mais simples de manter e modificações poderão ser feitas com mais confiança, tendo em vista as garantias que os testes trazem.







