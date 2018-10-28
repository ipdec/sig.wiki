**O que é necessário**

* JDK 8
* Spring Tools Suit (STS) 2.0.4 (Release não testado com versões superiores)
* Postgres Server 9.6 (precisa ser 9.6 por enquanto)
* pgAdmin (versão mais nova)

**O banco de dados**
Não temos o FLYWAY configurado, então para montar o ambiente será necessário restaurar o backup da base, do arquivo
[https://github.com/ipdec/sig/blob/master/docs/core/db/coredb.backup](https://github.com/ipdec/sig/blob/master/docs/core/db/coredb.backup)

O modelo ER está disponível abaixo: 
![](https://github.com/ipdec/sig/blob/master/docs/core/db/coredbER.jpg)

O Projeto da API utiliza o JPAMODELGEN, para criação das classes de Consulta.
Atentar para o PATH do repositório MAVEN que quase sempre vai ser diferente.
![](https://github.com/ipdec/sig/blob/develop/docs/wiki/jpamodelgen.png)