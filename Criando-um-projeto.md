O primeiro conceito que você vai conhecer na YGOFabrica é o de _projetos_. Um projeto é simplesmente uma pasta com uma estrutura específica que a YGOFabrica e usa em seus vários comandos. Como essa ferramenta é voltada para criadores de cartas personalizadas, você pode organizar em diferentes projetos cada conjunto de suas cartas que sejam relacionadas.

No entanto, você não precisa criar essa estrutura na mão; a YGOFabrica possui um comando para isso, que é o `ygofab new`:
***
<img src="https://raw.githubusercontent.com/piface314/ygo-fabrica/master/docs/logo-simple.png" align="left" width="80px">

```
$ ygofab new <nome-do-projeto>
```
Cria uma estrutura de pasta de projeto sob `<nome-do-projeto>`
***

Após rodar esse comando, uma nova pasta é criada sob o diretório atual, com o nome que você forneceu em `<nome-do-projeto>`, e, sob essa pasta, os seguintes arquivos e pastas serão criados, sendo esta a _estrutura de projeto_ mencionada previamente:

- `<nome-do-projeto>/artwork`
- `<nome-do-projeto>/expansions`
- `<nome-do-projeto>/expansions/<nome-do-projeto>.cdb`
- `<nome-do-projeto>/pics`
- `<nome-do-projeto>/script`
- `<nome-do-projeto>/config.toml`

Agora, você deve dar um `cd` dentro do seu projeto para usar os outros comandos, já que eles só funcionam quando você está numa pasta de projeto:
```
$ cd <nome-do-projeto>
```