# O que é o SysGen ?

O SysGen é um gerador de sistemas feito em [FormDin](https://github.com/bjverde/formDin) gerando sistemas em [FormDin](https://github.com/bjverde/formDin) e/ou API Rest com Slim.

**Escreve menos, faça mais. Mas "Falar é fácil. Me mostre o código"!** 

# Como o SysGen funciona?

O gerador de sistemas lê um banco de dados e gera uma tela crud para cada uma das tabelas montando o esqueleto do sistema. O código gerado é de fácil manutenção e modificação utilizando o como framework [FormDin](https://github.com/bjverde/formDin) para o novo sistema.

* Reconhece o tipo de campo do banco é cria o campo equivalente no formDin
* obrigatoriedade ou não
* chaves estrangeiras já traz como select field
* todos os campos podem ser utilizados como parâmetro de busca

Veja o tutorial [Do Zero até Rodar](https://github.com/bjverde/sysgen/wiki/Do-Zero-at%C3%A9-Rodar) que irá te ajudar com o sysGen

![Esquema do SysGen](https://raw.githubusercontent.com/bjverde/sysgen/master/images/2-code-gen-database-first.png)


[![SysGen](http://img.youtube.com/vi/GdPEt5H6l_Q/0.jpg)](http://www.youtube.com/watch?v=GdPEt5H6l_Q "SysGen vídeo no Youtube")

## Funciona com o bancos
* SQLlite
* MySQL
* SQL Server
* PostGres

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