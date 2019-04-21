# O que é o SysGen ?

O SysGen é um gerador de sistemas feito em [FormDin](https://github.com/bjverde/formDin) gerando sistemas em [FormDin](https://github.com/bjverde/formDin) e/ou API Rest com Slim. Gera o sistema partindo de uma banco de dados relacional (SGBD).

**Escreve menos, faça mais. Mas "Falar é fácil. Me mostre o código"!** 

# Com quais bancos de dados o SysGen funciona ??

* SQLlite
* MySQL
* MariaDB
* SQL Server
* PostgresSql

# Como o SysGen funciona?

Na versão v1.4.0 ou superior você escolhe o tipo de sistema que deseja gerar:

* FormDin =  É um sistema Web padrão usando HTML + JS + CSS, tudo é feito utilizando o  [FormDin FrameWork](https://github.com/bjverde/formDin). Tem todas as operações de um CRUD com uma tela para cada tabela ou view.

* REST = Criar todo backend REST usando Slim FrameWork. Nesse modo não tem tela é apenas API REST com JSON. Tem todas as operações de um CRUD com as URL para cada tabela ou view.

* FormDin + REST = a combinação dos dois modos.

Depois vc informa o SGBD, usuário e senha. O SysGen lê os meta-dados do banco informado. Gerando o CRUD tela ou API REST. 

![Esquema do SysGen](https://raw.githubusercontent.com/bjverde/sysgen/master/images/2-code-gen-database-first.png)

# O que o SysGen Gera ??

um banco de dados e gera uma tela crud para cada uma das tabelas montando o esqueleto do sistema. O código gerado é de fácil manutenção e modificação utilizando o como framework [FormDin](https://github.com/bjverde/formDin) para o novo sistema.

* Reconhece o tipo de campo do banco é cria o campo equivalente no formDin
* obrigatoriedade ou não
* chaves estrangeiras já traz como select field
* todos os campos podem ser utilizados como parâmetro de busca

Veja o tutorial [Do Zero até Rodar](https://github.com/bjverde/sysgen/wiki/Do-Zero-at%C3%A9-Rodar) que irá te ajudar com o sysGen

[![SysGen](http://img.youtube.com/vi/GdPEt5H6l_Q/0.jpg)](http://www.youtube.com/watch?v=GdPEt5H6l_Q "SysGen vídeo no Youtube")

# O código gerado utiliza ORM (Eloquent, Doctrine) ?

**NÃO !!!** o SysGen não faz uso de ORM ! Todo código gerado é via SQL normal.

## Ferramentas semelhantes
* https://www.scriptcase.com.br/
* https://phpgrid.com/php-crud/
* http://phreeze.com/
* http://www.hkvstore.com/phpmaker/
* https://github.com/nette/php-generator
* https://www.grocerycrud.com/
* https://www.keycdn.com/blog/php-code-generator/
* https://labs.sogeti.com/top-10-post-code-generation-can-simple-pragmatic/
* http://www.telosys.org/index.html





# Sumário 

1. [Do Zero até Rodar](https://github.com/bjverde/sysgen/wiki/Do-Zero-at%C3%A9-Rodar)
1. [Aprendendo formDin em etapas](https://github.com/bjverde/formDin/wiki#aprendendo-formdin-em-etapas)