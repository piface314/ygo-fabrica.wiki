Então, você está com seu projeto indo muito bem, obrigado, e você quer vê-lo em ação, ver como ele aparece no jogo, testar os scripts, etc. É nesse momento que o comando a seguir entra em cena:
***
<img src="https://raw.githubusercontent.com/piface314/ygo-fabrica/master/docs/logo-simple.png" align="left" width="80px">

    $ ygofab sync [-g <gamedir> | -Gall] [-e <expansion>] [-p <picset>] [--no-string] [--verbose]

Coloca os arquivos do projeto num `.zip` e o copia para uma pasta de jogo, mesclando também o `strings.conf` associado à `expansions` com o arquivo `expansions/strings.conf` dentro da pasta do jogo.

***

Assim como outros comandos, se um `gamedir, ou uma `expansions ou um `picset` não for definido, valores padrões (_default_) serão selecionados. Veja que apenas o `gamedir` pode ter sua versão `all` especificada, ou seja, você pode escolher sincronizar seu projeto com todos os seus `gamedir`s (ou todos os `gamedir` padrões, se as flags `-g` e `-Gall` forem omitidas), mas a `expansion` e o `picset` devem ser apenas um, respectivamente.

Se `--no-string` for especificado, o arquivo `strings.conf` não será sincronizado. Se `--verbose` for especificado, uma saída mais detalhada será exibida a medida que os arquivos são colocados no `.zip`.

E é basicamente isso. Depois de executar esse comando, você verá suas cartas no menu de edição de deck e poderá usá-las como quiser.