## Fontes

A YGOFabrica alguns arquivos de fontes para gerar as imagens das cartas. No entanto, as fontes oficiais podem não ser gratuitas, e por isso não podem ser publicadas aqui. Se você já estiver no servidor do Discord do EDOPro, procure por uma mensagem fixada no canal `#card-scripting-101` que contém o link para download do arquivo `ygofab-fonts.zip`, que contém as fontes necessárias.

Baixe esse arquivo, extraia onde quiser, e lembre-se da pasta `fonts` que foi extraída.

## Instalando uma release pré-compilada

Se você baixou uma [release pré-compilada](https://github.com/piface314/ygo-fabrica/releases), extraia onde quiser, e mova aquela pasta `fonts` para a pasta da YGOFabrica que você acabou de extrair. Agora você já vai ver a pasta `fonts` no mesmo diretório que outros arquivos como `install`, `install.cmd`, `make.lua`, etc.

No Linux, execute o script `install` com sudo, e ele vai instalar a YGOFabrica na pasta `/usr/local/ygofab`. No Windows, execute o script `install.cmd`, e ele vai instalar o programa na pasta `%LOCALAPPDATA%\YGOFarica`. Se não surgir nenhum erro, está pronto!

Em ambos os casos, você pode dizer ao instalador o local do seu EDOPro, para que a YGOFabrica já fique configurada corretamente para encontrar o jogo. Faça assim, de acordo com seu sistema (Linux/Windows, respectivamente):

    $ sudo ./install /caminho/para/pasta/do/edopro
    > install.cmd C:\caminho\para\pasta\do\edopro

No entanto, não é necessário fazer isso agora: você pode [[configurar|Configurações]] mais tarde.

## Instalando a partir do código-fonte

Depois de [[compilar|Compilar]] a YGOFabrica, você já tem uma pasta com os arquivos do programa. Mova a pasta `fonts` para dentro dessa pasta. Abra um terminal nessa pasta e execute os seguintes comandos, com ou sem seus argumentos opcionais:

    $ luajit make.lua fonts
    $ luajit make.lua config [caminho-edopro]
    $ luajit make.lua install [caminho-instalação]

> Nota: no Linux, use `sudo` no último comando.

`caminho-edopro` é o caminho para a pasta do jogo EDOPro, para que a YGOFabrica saiba para onde sincronizar os projetos. Se esse argumento não for dado, você pode [[configurá-lo|Configurações]] mais tarde.

`caminho-instalação` é onde a YGOFabrica vai ser instalada. Se esse argumento não for dado, ela será instalada em `/usr/local/ygofab` no Linux, ou em `%LOCALAPPDATA%\YGOFarica` no Windows.

Se não surgir nenhum erro, está pronto!