## O que é Compliance?
Compliance, ou Coformidade, são um conjunto de regras e padrões adotados de acordo com espeficicações, politicas ou até mesmo leis e normas.
No contexto do presente trabalho  compliance será abordado dentro do escopo necessário para contornar os problemas encontrados.

## Estratégias de Compliance
Abaixo são listadas estrategias que pode ser adotadas para previnir que os problemas encontrado sejam altamente danosos mesmo que não sejam contornados.

### 1. Execução de código arbitrário
A aplicação possui uma vulnerabilidade que permite ao invasor execute codigos abritários no servidor web em qual o serivćo web eh executado, fazendo com que o atacante possa ter acesso ao shell do servidor e a partir desses ponto executar qualquer operação, incluso escalar provilégios e interferir em demais processos. Potencialmente alterando credenciais, senhas, certificados e demais arquivos de sistema, podendo até mesmo encriptar e inutilizar o servidor e seus serviços.

Uma importante estratégia de compliance afim de mitigar qualquer execucao de codigo arbritario com potencial escalação de privilẽgios é executar o serviço web, ou o interpretador PHP no caso, dentro de sua própria conta no sistema operacional, permitindo acesso somente aos recursos necessários para a execução do código e suas funcionalidades, impedindo assim que mesmo que o invasor ganhe acesso ao shell do servidor ainda assim tenha recursos limitados a executar qualquer código arbritario a partir desse ponto. Montando assim um sandbox em torno da aplicação.

Continuando com a estratégia de mitigação seria aliar a solução anterior, limitar a conta de execução da aplicação, com a solução rodando dentro de um container, unix chroot ou jail, limitando assim ainda mais o potencial risco que a aplicação pode causar, pois de dentro de um container os risco de se danificar o sistema operacional hospedeiro reduzem ao ponto de que perde-se o container mas não perde-se a aplicação.

### 2. SQL Injection
A aplicação possui uma vulnerabilidade que permite ao invasor a execução de código arbitrário no banco de dados ao qual o serviço web se conecta para o tratamento de dados, inclusão, edição, atualização e removação.

Essa falha potencialmente pode impactar a integridade dos dados salvos no sistema, comprometimento do sistema de banco de dados, outros bancos de dados que possam estar compartilhando o mesmo servidor de banco de dados e até mesmo a execução de código arbitrário no servidor de banco de dados como por exemplo acesso ao shell e esalação de privilégios idem ao intem anterior desde documento porem no próprio servidor de banco de dados.

Sua mitigação pode ser feita em duas etapadas separadas afim de cobrir o mãximo de cenários possíveis:
1. As mesmas práticas utilizadas na execução de código arbitário pode ser utilizado para contornar o acesso ao shell e escalonamento de privilégios, como executar o serviço do sistema de banco de dados numa conta de acesso limitado no sistema operacional garantindo acesso somente aos recursos necessários para a sua execução
1. Rodar o sistema de banco de dado em um container adiciona uma camada a mais de mitigação.
1. Para previnir que a execução de queries arbitrárias no banco de dados que impactem outras aplicações ali conectadas a conta utilizada pela nossa aplicação deve ser configurada a modo de somente ter os privilégios necessarios para a sua operação, se limitando apenas ao que o modelo de dados explicita.
1. Por fim, e o mais importante nesse cenário, a utilização de mais seguros de se gerar uma query ao banco de dados, o próprio módulo de SQL do PHP permite um uso mais seguro de se passar variáveis ao conector do banco de dados sem a necessidade de se concatenar variáveis.

## ISO
