Para compilar a YGOFabrica para Linux, siga esses passos:

1. Instale o LuaJIT. Isso pode ser feito [manualmente](http://luajit.org/install.html), mas provavelmente você consegue encontrá-lo no próprio gerenciador da sua distribuição Linux. Por exemplo, usando o `apt`:
```
$ sudo apt install luajit
```
2. Instale o LuaRocks. (Esta é uma versão resumida dessas [instruções](https://github.com/luarocks/luarocks/wiki/Installation-instructions-for-Unix))
    - Baixe a última [release do LuaRocks](http://luarocks.github.io/luarocks/releases/), escolhendo o pacote `.tar.gz`.
    - Extraia onde quiser, e abra o terminal na pasta extaída.
    - Execute os seguintes comandos:
```
$ ./configure --lua-version=5.1
$ make
$ sudo make install
```
3. Instale o zlib. Isso pode ser feito [manualmente](https://www.zlib.net/), mas provavelmente você consegue encontrá-lo no próprio gerenciador da sua distribuição Linux. Por exemplo, usando o `apt`:
```
$ sudo apt install zlib1g zlib1g-dev
```
4. Instale o libvips. Isso pode ser feito [manualmente](https://github.com/libvips/libvips#building-libvips-from-a-source-tarball), mas provavelmente você consegue encontrá-lo no próprio gerenciador da sua distribuição Linux. Por exemplo, usando o `apt`:
```
$ sudo apt install libvips libvips-dev libvips-tools
```
5. Baixe o código-fonte da YGOFabrica na última [release](https://github.com/piface314/ygo-fabrica/releases).
6. Extraia onde quiser e abra o terminal na pasta extraída.
7. Execute:
```
$ luajit make.lua build -d
```
8. Se nenhum erro tiver ocorrido em algum dos passos, tudo certo! Agora, você deve prosseguir para as [[instruções de instalação|Instalar]].