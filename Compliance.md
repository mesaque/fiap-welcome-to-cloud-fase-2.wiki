## O que é Compliance?
Compliance, ou Coformidade, são um conjunto de regras e padrões adotados de acordo com espeficicações, politicas ou até mesmo leis e normas.
No contexto do presente trabalho  compliance será abordado dentro do escopo necessário para contornar os problemas encontrados.

## Estratégias de Compliance
Abaixo são listadas estrategias que pode ser adotadas para previnir que os problemas encontrado sejam altamente danosos mesmo que não sejam contornados.

### 1. Execução de código arbitrário
A aplicação possui uma vulnerabilidade que permite ao invasor execute codigos abritários no servidor web em qual o serivćo web eh executado, fazendo com que o atacante possa ter acesso ao shell do servidor e a partir desses ponto executar qualquer operação, incluso escalar provilégios e interferir em demais processos. Potencialmente alterando credenciais, senhas, certificados e demais arquivos de sistema, podendo até mesmo encriptar e inutilizar o servidor e seus serviços.

Uma importante estratégia de compliance afim de mitigar qualquer execucao de codigo arbritario com potencial escalação de privilẽgios é executar o serviço web, ou o interpretador PHP no caso, dentro de sua própria conta no sistema operacional, permitindo acesso somente aos recursos necessários para a execução do código e suas funcionalidades, impedindo assim que mesmo que o invasor ganhe acesso ao shell do servidor ainda assim tenha recursos limitados a executar qualquer código arbritario a partir desse ponto. Montando assim um sandbox em torno da aplicação.

Continuando com a estratégia de mitigação seria aliar a solução anterior, limitar a conta de execução da aplicação, com uma solução rodando dentro de um container, unix chroot ou jail, limitando assim ainda mais o potencial risco que a aplicação pode causar, 

### 2. SQL Injection

## ISO
