Tendo criado suas `expansion`s e convertido-as corretamente para um `.cdb`, você pode agora querer adicionar as imagens de suas cartas. Normalmente, o que você teria que fazer seria criar a arte de cada carta, depois editar ela pra dentro de um template de carta, pra que ela se torne de fato uma carta Yu-Gi-Oh!. Com a YGOFabrica, no entanto, você pode pular o trabalho da segunda parte.

Quando você executou `ygofab new` para criar um projeto, algumas pastas foram criadas, dentre elas `artwork` e `pics`. `artwork` é a pasta onde você deve colocar os arquivos das _artes_  das cartas, ou seja, suas ilustrações. De forma bem semelhante à pasta `pics` _do jogo_, você deve colocar no nome de cada arquivo o id da carta correspondente. A pasta `pics` _do projeto_, no entando, tem uma pequena diferença: ela contém subpastas, cada uma referente a um [[picset|Configurações#picset]] diferente, e essas subpastas vão conter as imagens completas das cartas. Ao rodar o comando abaixo, ele pega suas arte da pasta `artwork`, pega os dados das cartas no `.cdb` da `expansion`, e cria as imagens correspondentes, colocando-as em uma subpasta em `pics`. A imagem a seguir ilustra esse processo.

<p align="center"><img src="https://raw.githubusercontent.com/piface314/ygo-fabrica/master/docs/compose.png" alt="Como ygofab compose funciona" width="800px"></p>

***
<img src="https://raw.githubusercontent.com/piface314/ygo-fabrica/master/docs/logo-simple.png" align="left" width="80px">

    $ ygofab compose [-e <expansion> | -Eall] [-p <picset> | -Pall] [--verbose]
Lê arquivo(s) `.cdb` de `expansion`(s) configurada(s) e imagens na pasta `artwork`, e gera imagens de cartas de acordo com `picset`(s) configurado(s).

***
A flag `-e` especifica qual `expansion` deve ser usada, ou se deve ser todas elas, se `-Eall` for usada. A flag `-p` especifica qual `picset` deve ser usado, ou se deve ser todos, se `-Pall` for usada. Em ambos os casos, se nenhuma flag for usada, valores padrões serão usados. Se você especificar a flag `--verbose`, você verá uma saída detalhada de como as imagens estão sendo geradas, mostrando suas camadas.

Na próxima página consta uma explicação detalhada de todos os possíveis parâmetros que podem ser usados num `picset`. Mas, um ponto importante aqui é que ambos `expansion` e `picset` podem conter um `locale` (localização). Esse `locale` é usado pelo `ygofab compose` apenas para decidir em qual idioma ele deve criar os elementos textuais das imagens, não afeta o idioma da interface do programa. Se `locale` for definido em ambos, o `picset.locale` tem prioridade.

Atualmente, o `ygofab compose` oferece todos os tipos de carta do formato padrão de Yu-Gi-Oh! (ou seja, ainda não há suporte para Skill Cards ou Rush Duel). Mas ele oferece também _combinações de tipos_ que ainda não estão disponíveis, como Ritual/Pêndulo e Link/Pêndulo, que são tecnicamente possíveis. (Fiz o melhor que pude pra encaixar as Flechas Link com o formato dos Monstros Pêndulo.)

<img src="https://raw.githubusercontent.com/piface314/ygo-fabrica/master/docs/logo-simple.png" align="right" width="80px">

> <br>
> 💡 Trivia: inicialmente a ideia da YGOFabrica como um todo era pra ser apenas esta funcionalidade. Somente depois é que ela expandiu pra se tornar um gerenciador de projetos, com esta funcionalidade sendo implementada no chamado "módulo Composer".
> <br>
> <br>

## `ygopic`

Esta funcionalidade é um pouco diferente das outras, pois pode operar fora de um projeto. Pode ocorrer o caso de você não querer criar um projeto em si, mas atualizar cartas já existentes com uma arte nova ou de melhor qualidade. É aí que se encaixa o comando `ygopic`, que é uma generalização do `ygofab compose`.

***
<img src="https://raw.githubusercontent.com/piface314/ygo-fabrica/master/docs/logo-simple.png" align="left" width="80px">

    $ ygopic ygopic <modo> <pasta-artes> <database> <pasta-saída> [-v | --version] [--verbose] [--help] [opções]
Lê um arquivo de `database` de cartas e imagens na `pasta-artes`, e gera imagens de carta de acordo com o `modo` e as `opções` definidas, colocando-as na `pasta-saída`.

***

`--verbose` tem o mesmo efeito que em `ygofab compose`, `--help` mostra uma mensagem explicando cada opção. Novamente, uma lista completa de todas as opções e seus significados é mostrada na próxima página, já que elas são as mesmas que as configurações do `picset`. Veja que a configurção `mode`, obrigatória no `picset`, é um parâmetro obrigatório nesse comando.