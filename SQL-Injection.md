### SQL Injection

### **index.php**



**Superfície de ataque : parâmetros - username**

![Request](https://github.com/mesaque/fiap-welcome-to-cloud-fase-2/blob/master/pictures/index.php-request-username.png)

Interceptação com ferramenta Burp

![Intercept](https://github.com/mesaque/fiap-welcome-to-cloud-fase-2/blob/master/pictures/index.php-request-username-intercept.png)


*tirica'or '1=1*


Listando todo o banco de dados:

![Result](https://github.com/mesaque/fiap-welcome-to-cloud-fase-2/blob/master/pictures/index.php-request-username-final-result.png)


Resumo: Na verdade nem precisamos ter um usuário válido pois o 1=1 retornará todo o banco.

---

**Superfície de ataque : parâmetros - id**

Interceptação com ferramenta Burp

![Intercept](https://github.com/mesaque/fiap-welcome-to-cloud-fase-2/blob/master/pictures/index.php-request-id-intercept.png)

Listando todo o banco de dados:

![Result](https://github.com/mesaque/fiap-welcome-to-cloud-fase-2/blob/master/pictures/index.php-request-id-final-result.png)


