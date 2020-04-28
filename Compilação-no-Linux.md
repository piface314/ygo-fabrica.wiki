Para compilar a YGOFabrica para Linux, siga esses passos:

1. Instale o LuaJIT.
    - [Baixe](http://luajit.org/download.html) a versão estável mais recente, ou a versão de desenvolvimento mais recente.
    - Como explicado [aqui](http://luajit.org/install.html), extraia o arquivo baixado onde quiser, abra o terminal na pasta extraída, e execute:
```
$ make && sudo make install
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
3. Instale a zlib. Isso pode ser feito [manualmente](https://www.zlib.net/), mas provavelmente você consegue encontrá-la no próprio gerenciador da sua distribuição Linux. Por exemplo, usando o `apt`:
```
$ sudo apt install zlib1g zlib1g-dev
```
4. Instale o libvips. (Esta é uma versão resumida dessas [instruções](https://github.com/libvips/libvips#building-libvips-from-a-source-tarball))
    - Baixe a última [release do libvips](https://github.com/libvips/libvips/releases), escolhendo o pacote `.tar.gz`.
    - Extraia onde quiser, e abra o terminal na pasta extaída.
    - Execute:
```
$ ./configure && make && sudo make install
```
5. Baixe o código-fonte da YGOFabrica na última [release](https://github.com/piface314/ygo-fabrica/releases).
6. Extraia onde quiser e abra o terminal na pasta extraída.
7. Execute:
```
$ luajit make.lua build
```
8. Se nenhum erro tiver ocorrido em algum dos passos, tudo certo! Agora, você deve prosseguir para as [[instruções de instalação|Instalação no Linux]].