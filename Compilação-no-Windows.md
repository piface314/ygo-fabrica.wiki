Para compilar a YGOFabrica para Windows, siga esses passos:

1. Instale o Visual Studio Developer Command Prompt x64.
    - Baixe e instale o [Visual Studio Community](https://visualstudio.microsoft.com/pt-br/free-developer-offers/). 
    - Ao longo deste guia, o Visual Studio Developer Command Prompt x64 será chamado apenas de terminal do VS por simplicidade. Além disso, sempre execute o terminal do VS como administrador para evitar problemas de permissão de escrita.
2. Instale o LuaJIT.
    - [Baixe](http://luajit.org/download.html) a versão estável mais recente, ou a versão de desenvolvimento mais recente.
    - Como explicado [aqui](http://luajit.org/install.html), extraia o arquivo baixado onde quiser.
    - Abra o terminal do VS na pasta extraída.
    - Escolha um local apropriado para colocar o LuaJIT, como por exemplo `C:\Program Files\LuaJIT`. Esse caminho vai ser utilizado em outros passos
    - Execute os comandos a seguir, e depois adicione `C:\Program Files\LuaJIT` (ou seja qual for o local escolhido) ao seu `PATH`.
```
> cd src
> msvcbuild
> xcopy . "C:\Program Files\LuaJIT" /s/h/e/k/c/y/i
```
3. Instale o LuaRocks.
    - Baixe a última [release do LuaRocks](http://luarocks.github.io/luarocks/releases/), escolhendo a opção que diz "legacy Windows package, includes Lua 5.1", essa coincide com o padrão: `luarocks-x.y.z-win32.zip`, onde `x.y.z` é o número da última versão.
    - Extraia onde quiser, e abra o terminal do VS na pasta extraída.
    - Execute o comando a seguir, usando o caminho escolhido para o LuaJIT.
```
> install.bat /INC "C:\Program Files\LuaJIT" /LIB "C:\Program Files\LuaJIT" /BIN "C:\Program Files\LuaJIT" /LV "5.1"
```
3.
    - O LuaRocks vai exibir alguns valores que deveriam ser adicionados a suas variáveis de ambiente. No entanto, você só precisa colocar _todos_ os valores caso você queira uma instalação totalmente funcional do LuaRocks. Para os fins da YGOFabrica apenas, basta adicionar `C:\Program Files (x86)\LuaRocks` ao seu `PATH`.
4. Instale o zlib.
    - Baixe a última versão do [zlib](https://www.zlib.net/). Quando este guia foi escrito, [zlib 1.2.11](https://www.zlib.net/zlib1211.zip) era a última versão.
    - Extraia o arquivo baixado onde quiser.
    - Abra o terminal do VS na pasta extraída.
    - Crie uma subpasta chamada `build`, e entre nela com `cd`.
    - Execute os seguintes comandos (note que `C:\external` será criada como uma pasta contendo o resultado da biblioteca compilada):
```
> cmake .. -DCMAKE_INSTALL_PREFIX=C:\external
> msbuild /p:Configuration=Release INSTALL.vcxproj
> copy "C:\external\lib\zlibstatic.lib" "C:\external\zlib.lib"
```
5. Instale o libvips.
    - Baixe a última [release do libvips](https://github.com/libvips/libvips/releases/), escolhendo o pacote que coincide com o padrão: `vips-dev-w64-web-x.y.z.zip`, onde `x.y.z` é o número da última versão.
    - Extraia o arquivo baixado onde quiser. Você pode extrair para `C:\Program Files\vips`, assim como os programas instalados anteriormente, mas a escolha é arbitrária, você quem decide.
    - Adicione a subpasta `bin` ao seu `PATH`. Por exemplo, se você extraiu o conteúdo do arquivo baixado para `C:\Program Files\vips`, você tem que adicionar `C:\Program Files\vips\bin` ao seu `PATH`.
6. Baixe o código-fonte da YGOFabrica na última [release](https://github.com/piface314/ygo-fabrica/releases).
7. Extraia onde quiser e abra o terminal do VS na pasta extraída.
8. Execute:
```
> luajit make.lua build
```
9. Se nenhum erro tiver ocorrido em algum dos passos, tudo certo! Agora, você deve prosseguir para as [[instruções de instalação|Instalação no Windows]].