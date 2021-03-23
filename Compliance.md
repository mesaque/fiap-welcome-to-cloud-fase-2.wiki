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

## Normas de segurança
As seguinte normas de segurança são envolvidas ou impactadas na correção ou mitigação dos itens citados previamente:

### LGPD
A Lei Geral de PRoteção a Dados, LEI Nº 13.709, DE 14 DE AGOSTO DE 2018, determina como os dados de pessoas ou identificaveis devem ser tratados por empresas e suas punições legais, os itens a seguir são os diretamente relacionados a ela:

* Art 2°, Inciso 1°, o respeito à privacidade;
* Art 5°, Inciso 1°, dado pessoal: informação relacionada a pessoa natural identificada ou identificável;
* Art 5°, Inciso 1°, banco de dados: conjunto estruturado de dados pessoais, estabelecido em um ou em vários locais, em suporte eletrônico ou físico;
* Art 6°, Inciso 7°, segurança: utilização de medidas técnicas e administrativas aptas a proteger os dados pessoais de acessos não autorizados e de situações acidentais ou ilícitas de destruição, perda, alteração, comunicação ou difusão;
* CAPÍTULO VII - DA SEGURANÇA E DAS BOAS PRÁTICAS, Seção II - Das Boas Práticas e da Governança

O CAPÍTULO VIII DA FISCALIZAÇÃO, Seção I Das Sanções Administrativas, Art. 52. Os agentes de tratamento de dados, em razão das infrações cometidas às normas previstas nesta Lei, ficam sujeitos às seguintes sanções administrativas aplicáveis pela autoridade nacional, lê-se:

* _II - multa simples, de até 2% (dois por cento) do faturamento da pessoa jurídica de direito privado, grupo ou conglomerado no Brasil no seu último exercício, excluídos os tributos, limitada, no total, a R$ 50.000.000,00 (cinquenta milhões de reais) por infração;_
* _III - multa diária, observado o limite total a que se refere o inciso II;_

Assi como demais sanções quanto ao funcionamento do sistema de informação, podendo contrair multas e suspensão na execução dos serviços.



### ISO 27001
A norma ISO 27001 trata dos métodos de tomadas de decisão com o intuito de tornar o processo de segurança auditáveis e auditados, sendo as clásulas a seguir que diretamente se relacionam com os itens supra citados:

* Information security policy (clause 5.2), listando as politicas de seguraça
* Information risk assessment process (clause 6.1.2), listando os processos de avaliaçãp de riscos
* Information risk treatment process (clause 6.1.3), listando os processos de tratamento de riscos

Auxilinado assim no processo de identificar uma falha, valida-la, corrigi-la e aplica-la em sistemas de informação.

