Se você está perdido e precisa de alguém que pegue na sua mão e te mostre o caminho está no lugar certo.

## o SysGen precisa do FormDin para funcionar !!
1. Instale um servidor php. No windows recomendo o WAMP 3.1.3 ou superior. Se precisa de informações detalhadas recomendo o tutorial ["Aprendendo formDin em etapas, o capitulo Instalado e Configurando o Ambiente de Desenvolvimento"](https://github.com/bjverde/formDin/wiki/Instalado-e-Configurando-o-Ambiente-de-Desenvolvimento)
1. procure utilizar PHP 7.3.x, o formDin funciona com PHP 7.3.x, 7.2.x, 7.0.x. **Atenção com PHP 5.6.X**, depois da versão 4.7.0 do FormDin não existe mais o compromisso em manter a compatibilidade.
1. Baixe o formDin na url https://github.com/bjverde/formDin
1. Siga o que está na imagem
![Download do formDin](https://raw.githubusercontent.com/bjverde/sysgen/master/ajuda/sysgen01.png)
1. Agora é hora de Baixar o SysGen na url https://github.com/bjverde/sysgen
1. Faça como no formDin. Clone or Download, depois Downlaod ZIP
![Download do SysGen](https://raw.githubusercontent.com/bjverde/sysgen/master/ajuda/sysgen02.png)
1. Descompacte o formDin dentro do WWW do servidor PHP
1. **Descompacte o SysGen dentro da mesma pasta que está o formDin. DEVE ficar como na imagem abaixo. NO LINUX o dono das pastas deve ser o servidor web.**
![SysGen e ForDin](https://raw.githubusercontent.com/bjverde/sysgen/master/ajuda/sysgen11.png)
![SysGen e ForDin 02](https://raw.githubusercontent.com/bjverde/sysgen/master/ajuda/sysgen10.png)

## Acesso o SysGen e gerando o esqueleto de novos sistemas !

As imagens desse tutorial são referentes a versão 1.6.1 do SysGen e podem ser um pouco diferentes da ultima versão. Porém a ideia principalmente não foi alterada. A imagem abaixo é um link para um vídeo de apresentação do SysGen, são 10 minutos. Mostrando tudo que tem nessa parte do tutorial.

[![SysGen](http://img.youtube.com/vi/GdPEt5H6l_Q/0.jpg)](http://www.youtube.com/watch?v=GdPEt5H6l_Q "SysGen vídeo no Youtube")

1. Suba o servidor web com PHP
1. Se você fez tudo corretamente quando acessar a url http://localhost/formDin/sysgen/ vai aparecer
![SysGen e ForDin](https://raw.githubusercontent.com/bjverde/sysgen/master/ajuda/sysgen03.png)
1. Todos os exemplos desse tutorial utiliza o MySQL, e os scripts estão na pasta [modelo_banco_exemplos](https://github.com/bjverde/formDin/tree/master/modelo_banco_exemplos) que vem junto com o formDin. Execute o scripts SQL no MySQL na ordem: [script_criacao_banco.sql](https://github.com/bjverde/formDin/blob/master/modelo_banco_exemplos/script_criacao_banco.sql), [script_inclusao_dados.sql](https://github.com/bjverde/formDin/blob/master/modelo_banco_exemplos/script_inclusao_dados.sql) e [script_usuario_banco.sql](https://github.com/bjverde/formDin/blob/master/modelo_banco_exemplos/script_usuario_banco.sql)
1. Informe os dados. Antes de gerar a estrutura clique em testar a conexão. Depois é só seguir o que está na tela 
![SysGen e ForDin](https://raw.githubusercontent.com/bjverde/sysgen/master/ajuda/sysgen04.png)
![SysGen e ForDin](https://raw.githubusercontent.com/bjverde/sysgen/master/ajuda/sysgen05.png)
1. **Selecione o tipo campo para a chave estrangeira**
![SysGen e ForDin](https://raw.githubusercontent.com/bjverde/sysgen/master/ajuda/sysgen06.png)
![SysGen e ForDin](https://raw.githubusercontent.com/bjverde/sysgen/master/ajuda/sysgen07.png)
![SysGen e ForDin](https://raw.githubusercontent.com/bjverde/sysgen/master/ajuda/sysgen08.png)

## Está vivo !!! Vendo o resultado da tela !!!
1. Se você fez tudo ao acessar a url http://localhost/formDin/test
1. Recomendo acessar o item acesso_menu 
1. Repare nos diversos tipos de campos gerados, se são obrigatórios ou não.
![SysGen e ForDin](https://raw.githubusercontent.com/bjverde/sysgen/master/ajuda/sysgen09.png)


## Está vivo !!! Vendo o resultado da API REST !!!
1. Se você fez tudo ao acessar a url http://localhost/formDin/test/api
1. Repare nos endpoints gerados e cada uma das operações
![SysGen e ForDin](https://raw.githubusercontent.com/bjverde/sysgen/master/ajuda/sysgen12.png)


**Se ainda não conhece o formDin recomendo a leitura da tutorial ["Aprendendo formDin em etapas"](https://github.com/bjverde/formDin/wiki#aprendendo-formdin-em-etapas)**