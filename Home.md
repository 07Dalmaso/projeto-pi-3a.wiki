Como instalar o ambiente:

[1-Baixar o VS Code](https://code.visualstudio.com/download)

[2-Baixar o Git](https://git-scm.com/download/win)

Após baixar abra no terminal como o caminho onde está o seu Git 

![image](https://user-images.githubusercontent.com/79981704/227525810-e6ce44b1-0c98-4fd4-85a7-1b1bedc69008.png)


Sua Identidade
A primeira coisa que você deve fazer ao instalar Git é configurar seu nome de usuário e endereço de e-mail. Isto é importante porque cada commit usa esta informação, e ela é carimbada de forma imutável nos commits que você começa a criar:

     $ git config --global user.name "Fulano de Tal"



     $ git config --global user.email fulanodetal@exemplo.br

Reiterando, você precisará fazer isso somente uma vez se tiver usado a opção --global, porque então o Git usará esta informação para qualquer coisa que você fizer naquele sistema. Se você quiser substituir essa informação com nome diferente para um projeto específico, você pode rodar o comando sem a opção --global dentro daquele projeto.

Muitas ferramentas GUI o ajudarão com isso quando forem usadas pela primeira vez.



Seu Editor
Agora que a sua identidade está configurada, você pode escolher o editor de texto padrão que será chamado quando Git precisar que você entre uma mensagem. Se não for configurado, o Git usará o editor padrão, que normalmente é o Vim. Se você quiser usar um editor de texto diferente, como o Emacs, você pode fazer o seguinte:

    $ git config --global core.editor emacs


3- Crie uma pasta com o nome gestaoPessoal no seu disco local.

Abra sua pasta no vs.



4- Após baixar o git e abrir a psata no vs Code, faça a clonagem da master(default).

Vá até o repositório [Vá até o repositório , e copie o caminho igual a imagem a baixo :](https://github.com/07Dalmaso/GestaoPessoal/Code)

![image](https://user-images.githubusercontent.com/79981704/227517786-9a9f54df-8eee-4190-839d-1368bf670573.png)


5- Depois de copiar a Path, no seu terminal use o comado :

     git clone ....(insira o que copiou).

