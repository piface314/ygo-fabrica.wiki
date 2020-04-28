Devido ao fato da YGOFabrica ser escrita em Lua - uma linguagem de script -, seu código não precisa ser compilado separadamente para cada plataforma. No entanto, um interpretador de Lua adequado (especificamente o LuaJIT) precisa ser instalado, e há algumas dependências que precisam ser compiladas. Então, este guia é voltado ao preparo de um ambiente para essas dependências, que também serão usadas futuramente para executar a própria YGOFabrica.

Além disso, é necessário ressaltar que uma das principais funcionalidades desta ferramenta - a geração automática de  imagens de cartas -, depende de uma biblioteca, libvips, que **funciona apenas em sistemas 64-bit**. Logo, apesar de ser _possível_ rodar a YGOFabrica mesmo num sistema 32-bit, tentar usar essa funcionalidade vai causar um erro. Por esses motivos, ao longo de todo o guia, vamos assumir que você está utilizando um sistema 64-bit.

Em linhas gerais, você vai precisar dos seguintes softwares instalados na sua máquina:
- [LuaJIT](http://luajit.org/download.html)
- [LuaRocks](https://github.com/luarocks/luarocks/wiki/Download)
- [zlib](https://www.zlib.net/)
- [libvips](https://github.com/libvips/libvips)

Após o LuaJIT, o LuaRocks e o vips estarem disponíveis no seu `PATH`, você deve baixar o código fonte da última [release](https://github.com/piface314/ygo-fabrica/releases), extrair, abrir seu terminal na pasta extraída, e executar:
```
$ luajit make.lua build
```

Para instruções de compilação detalhadas, vá em um dos links abaixo, de acordo com a sua plataforma:
- [[Linux|Compilação no Linux]]
- [[Windows|Compilação no Windows]]