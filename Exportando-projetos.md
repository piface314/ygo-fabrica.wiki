Agora suponha que você terminou seu projeto e quer compartilhá-lo com a comunidade! Bem, você poderia apenas rodar o `ygofab sync`, copiar aquele `.zip` gerado e enviá-lo por aí, mas é mais prático usar o comando a seguir ao invés disso:

***
<img src="https://raw.githubusercontent.com/piface314/ygo-fabrica/master/docs/logo-simple.png" align="left" width="80px">

    $ ygofab export [-e <expansion> | -Eall] [-p <picset> |-Pall] [-o <output-pattern>] [--verbose]

Exporta os arquivos do projeto para um `.zip` adequado para ser colocado numa pasta `expansions` de uma instalação do EDOPro.

***

Aqui, `expansion`s e `picset`s podem ambos ser especificados como `all`, permitindo que todos sejam exportados. Esse comando é na verdade uma generalização do `ygofab sync`, pois te permite especificar um padrão arbitrário de saída, ou seja, você pode escolher onde esse `.zip` será colocado, e com que nome. Por padrão, se a flag `-o` for omitida, o padrão de saída será `./@e-@p.zip`. Mas pera aí, o que esse `@e` e `@p` significa? Esses identificadores são substituídos pelo nome da `expansion` e do `picset`, respectivamente. Segue alguns exemplos:

- Ao rodar `ygofab export -e blue-eyes -p hd`, você terá um arquivo `blue-eyes-hd.zip` na pasta do se projeto.
- Se você tiver as `expansion`s `blue-eyes-en` e `blue-eyes-pt` configuradas como padrão, e os `picset`s `anime` e `regular` como padrão, ao rodar `ygofab export`, você terá 4 arquivos na pasta do projeto: `blue-eyes-en-anime.zip`, `blue-eyes-pt-anime.zip`, `blue-eyes-en-regular.zip`, `blue-eyes-en-regular.zip`.
- Ao rodar `ygofab export -p anime -o /home/username/Desktop/@e.zip` você terá 2 `.zip`s na pasta `/home/username/Desktop/`: `blue-eyes-en.zip` e `blue-eyes-pt.zip`.

> Nota: antes da v2.0, a flag `-o` era capaz de especificar apenas uma **pasta** de saída, e não um **padrão** de saída.

Por fim, se `--verbose` for especificado, uma saída mais detalhada será mostrada.