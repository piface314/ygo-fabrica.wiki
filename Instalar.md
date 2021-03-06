## Fontes

A YGOFabrica alguns arquivos de fontes para gerar as imagens das cartas. No entanto, as fontes oficiais podem não ser gratuitas, e por isso não podem ser publicadas aqui. Se você já estiver no servidor do Discord do EDOPro, procure por uma mensagem fixada no canal `#card-scripting-101` que contém o link para download do arquivo `ygofab-fonts.zip`, que contém as fontes necessárias.

Baixe esse arquivo, extraia onde quiser, e lembre-se da pasta `fonts` que foi extraída.

## Instalando de uma release pré-compilada

Baixe uma [release pré-compilada](https://github.com/piface314/ygo-fabrica/releases) de acordo com seu sistema operacional (`.zip` é para Windows, `.tar.gz` para o Linux), extraia onde quiser, e mova aquela pasta `fonts` para a pasta da YGOFabrica que você acabou de extrair. Agora você já vai ver a pasta `fonts` no mesmo diretório que outros arquivos como `install`, `install.cmd`, `make.lua`, etc.

No Linux, certifique-se de que você tem o [LuaJIT](http://luajit.org/install.html) e o [libvips](https://github.com/libvips/libvips#install) instalados e acessíveis no seu PATH como `luajit` e `vips`, respectivamente. Isso pode ser feito com facilidade através do seu gerenciador de pacotes de preferência, por exemplo, usando o `apt`: `$ sudo apt install luajit libvips libvips-dev libvips-tools`. Se eles não estiverem no seu gerenciador de pacotes, dê uma conferida nas instruções de instalação de cada um nos links anteriores. Depois disso, execute o script `./install`, ele vai instalar a YGOFabrica em `~/.local/ygofab`.

On Windows, run the `install.cmd` script (you can just double click it), and it will install the program to `%LOCALAPPDATA%\YGOFarica`. If no errors show up, it's done!

No Windows, execute o script `install.cmd` (você pode apenas dar dois cliques), e ele vai instalar o programa na pasta `%LOCALAPPDATA%\YGOFarica`. Se não surgir nenhum erro, está pronto!

Em ambos os casos, você pode dizer ao instalador o local do seu EDOPro, para que a YGOFabrica já fique configurada corretamente para encontrar o jogo. Faça assim, de acordo com seu sistema (Linux/Windows, respectivamente):

    $ ./install /caminho/para/pasta/do/edopro
    > install.cmd C:\caminho\para\pasta\do\edopro

No entanto, não é necessário fazer isso agora: você pode [[configurar|Configurações]] mais tarde.

## Instalando a partir do código-fonte

Depois de [[compilar|Compilar]] a YGOFabrica, você já tem uma pasta com os arquivos do programa. Mova a pasta `fonts` para dentro dessa pasta. Abra um terminal nessa pasta e execute os seguintes comandos, com ou sem seus argumentos opcionais:

    $ luajit make.lua install [caminho-instalação] --locale pt
    $ luajit make.lua config [caminho-edopro] --locale pt

`caminho-instalação` é onde a YGOFabrica vai ser instalada. Se esse argumento não for dado, ela será instalada em `~/.local/ygofab` no Linux, ou em `%LOCALAPPDATA%\YGOFarica` no Windows.

`caminho-edopro` é o caminho para a pasta do jogo EDOPro, para que a YGOFabrica saiba para onde sincronizar os projetos. Se esse argumento não for dado, você pode [[configurá-lo|Configurações]] mais tarde.

Se não surgir nenhum erro, está pronto!