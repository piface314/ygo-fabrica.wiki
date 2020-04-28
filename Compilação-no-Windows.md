_Este guia ainda está incompleto._

Para compilar a YGOFabrica para Windows, siga esses passos:

1. Instale o Visual Studio Developer Command Prompt x64.
    - Baixe e instale o [Visual Studio Community](https://visualstudio.microsoft.com/pt-br/free-developer-offers/). 
    - Ao longo deste guia, o Visual Studio Developer Command Prompt x64 será chamado apenas de terminal do VS por simplicidade.
2. Instale o LuaJIT.
    - [Baixe](http://luajit.org/download.html) a versão estável mais recente, ou a versão de desenvolvimento mais recente.
    - Como explicado [aqui](http://luajit.org/install.html), extraia o arquivo baixado onde quiser.
    - Abra o terminal do VS na pasta extraída.
    - Execute `cd src` e depois `msvcbuild`.
    - ...
    - Adicione o `luajit.exe` ao seu `PATH`.
3. Instale o LuaRocks.
    - Baixe a última [release do LuaRocks](http://luarocks.github.io/luarocks/releases/), escolhendo o pacote que se encaixe nesse padrão: `luarocks-x.y.z-windows-64.zip`, tal que `x.y.z` é o número da última versão.
    - Extraia onde quiser, e abra o terminal do VS na pasta extraída.
    - ...
    - Adicione o `luarocks.exe` ao seu `PATH`.
4. Instale o zlib. [Guia](https://stackoverflow.com/questions/60140305/how-to-install-lua-zlib-with-luarocks-on-windows).
5. Baixe o código-fonte da YGOFabrica na última [release](https://github.com/piface314/ygo-fabrica/releases).
6. Extraia onde quiser e abra o terminal do VS na pasta extraída.
7. Execute:
```
> luajit make.lua build
```
8. Se nenhum erro tiver ocorrido em algum dos passos, tudo certo! Agora, você deve prosseguir para as [[instruções de instalação|Instalação no Windows]].