# Static Code Analisys

O código foi analisado de forma estática pelo[SonarQube](https://www.sonarqube.org/) e foi detectada 1 (uma) vulnerabilidade de nível médio da categoria Code Injection (RCE). 
O relatório apresentado pela ferramenta (captura de tela abaixo) foi bastante detalhado, apresentando as informações:
* apresentar a linha em que o erro se encontrava
* qual o risco e CVEs relacionados (CVE-2017-9807 e CVE-2017-9802)
* algumas perguntas que devem ser feitas a si mesmo para identificar se a vulnerabilidade realmente é uma vulnerabilidade (Ex: eu realmente preciso executar esse código de forma dinâmica?)
* práticas recomendadas para corrigir a vulnerabilidade

![SonarQube CVE](https://github.com/mesaque/fiap-welcome-to-cloud-fase-2/raw/master/pictures/sonar-cve.png)

A ferramenta é bastante robusta, nos proporcionando meios de atribuir o acompanhamento da vulnerabilidade para outra pessoa, adicionar comentários e manipular o status de cada vulnerabilidade.

# Dynamic Analisys

Efetuamos uma análise dinâmica rápida com a ferramenta [Nikto2](https://cirt.net/Nikto2) a fim de verificar a existência de alguma vulnerabilidade além do RCE encontrado pelo Sonar e do SqlInjection encontrado analisando o código visualmente. O relatório foi interessante pois nos mostrou que existe também uma vulnerabilidade de XSS no arquivo index.php. Abaixo segue o log da ferramenta.

```
➜ nikto -h "http://localhost:8080" | tee nikto.txt
- Nikto v2.1.6
---------------------------------------------------------------------------
+ Target IP:          127.0.0.1
+ Target Hostname:    localhost
+ Target Port:        8080
+ Start Time:         2021-03-28 19:05:59 (GMT-3)
---------------------------------------------------------------------------
+ Server: Apache/2.4.38 (Debian)
+ Retrieved x-powered-by header: PHP/7.4.3
+ The anti-clickjacking X-Frame-Options header is not present.
+ The X-XSS-Protection header is not defined. This header can hint to the user agent to protect against some forms of XSS
+ The X-Content-Type-Options header is not set. This could allow the user agent to render the content of the site in a different fashion to the MIME type.
+ Cookie PHPSESSID created without the httponly flag
+ No CGI Directories found (use '-C all' to force check all possible dirs)
+ Apache/2.4.38 appears to be outdated (current is at least Apache/2.4.43). Apache 2.2.34 is the EOL for the 2.x branch.
+ Web Server returns a valid response with junk HTTP methods, this may cause false positives.
+ /index.php?action=storenew&username=<script>alert('Vulnerable')</script>: SunShop is vulnerable to Cross Site Scripting (XSS) in the signup page. CA-200-02.
+ OSVDB-3233: /icons/README: Apache default file found.
+ /login.php: Admin login page/section found.
+ OSVDB-3092: /.git/index: Git Index file may contain directory listing information.
+ /.git/HEAD: Git HEAD file found. Full repo details may be present.
+ /.git/config: Git config file found. Infos about repo details may be present.
+ /.gitignore: .gitignore file found. It is possible to grasp the directory structure.
+ /.env: .env file found. The .env file may contain credentials.
+ 7843 requests: 0 error(s) and 15 item(s) reported on remote host
+ End Time:           2021-03-28 19:07:18 (GMT-3) (79 seconds)
---------------------------------------------------------------------------
+ 1 host(s) tested```