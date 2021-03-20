Como já mencionado, a YGOFabrica é uma ferramenta de linha de comandos. Portanto, para usá-la, o terminal (prompt de comandos, `cmd.exe`, or qualquer coisa do tipo) será seu melhor amigo. Além disso, ela foi projetada para ser o mais textual quanto possível, de forma que seu fluxo de trabalho para criar cartas possa ser unificado: tudo que você precisa é de um terminal e de um editor de texto. Idealmente, você não teria que abrir nenhum programa de SQLite para editar suas cartas, nem softwares de edição de imagem para montar suas cartas, nem seu gerenciador de arquivos pra copiar os dados do seu projeto para a pasta do jogo. Um _setup_ recomendado é usar o VS Code com boas extensões para as linguagens Lua e TOML, junto com uma [extensão de autocomplete](https://marketplace.visualstudio.com/items?itemName=piface314.autocomplete-ygoproapi) para a API de script do EDOPro.

Para atingir esses objetivos, a YGOFabrica provê um conjunto de comandos que vão cumprir essas tarefas. Cada comando é descrito em páginas separadas, que podem ser encontradas na barra lateral. O restante dessa página possui um guia de como usar uma interface de linha de comandos, e algumas convenções sobre como ler esta Wiki. Se você já souber usar o terminal, pule para [Convenções](#Convenções).

## Usando uma interface de linha de comandos

Para aqueles que não estão familiarizados com uma interface de linha de comandos, eis uma breve introdução que deve cobrir todos os pontos básicos que você precisa saber. Por motivos de simplicidade, vamos chamar o terminal do Linux ou o prompt de comandos do Windows (`cmd.exe`) apenas de _terminal_.

Primeiramente, uma ação comum a ser feita é abrir o terminal numa pasta específica. Um usuário Linux provavelmente já está acostumado com isso, basta clicar com o botão direito numa pasta, e clicar em `Abrir no terminal`. No Windows, um truque rápido pra isso é abrir uma pasta no Windows Explorer como você faria normalmente, depois digitar `cmd` na barra de endereço e por fim apertar `Enter`.

Depois de aberto, há três coisas na sua nova janela do terminal: o diretório atual, um caractere especial, e um cursor piscando. No Linux, esse caractere especial é um cifrão (`$`), e no Windows, um sinal de "maior que" (`>`). O que estiver **antes** desse caractere é a pasta em que você se encontra (no Linux, seu nome de usuário também aparece), e qualquer coisa que vier **depois** do caractere é o comando que você está digitando. Ex.: se você abrir o terminal na sua pasta pessoal de documentos, seu terminal vai estar mais ou menos assim:

| Linux                                   | Windows                                       |
|-----------------------------------------|-----------------------------------------------|
|<code>nome@pc:~/Documentos$ &nbsp;</code>|<code>C:\Users\SeuNome\Documents> &nbsp;</code>|

> Independente de qual sistema operacional estiver sendo usado, os comandos são indicados apenas por um cifrão (`$`). No entanto, o cifrão **não** é digitado como parte do comando.

Se você precisar mudar a pasta atual, use o comando `cd`, que significa `change directory` - _mudar diretório_. Exemplos:

Mudar para uma pasta específica:
```
$ cd C:\Users\SeuNome\AppData
```

Mudar para uma subpasta (uma pasta dentro do diretório atual) chamada `projetos`:
```
$ cd projetos
```

Mudar para a pasta acima da atual (`..` sempre significa _pasta acima_):
```
$ cd ..
```

Essa também é uma tarefa muito corriqueira, por exemplo, quando você [[cria um novo projeto|Criando um projeto]] com a YGOFabrica, uma nova pasta é criada no diretório atual com um nome à sua escolha, e você deve acessar essa pasta no terminal usando `cd`. É importante saber em qual pasta você se encontra, porque os caminhos (ou seja, os nomes das pastas, como `C:\Users\SeuNome\Documentos` ou `/home/seunome/`) que você digita e os comandos que você executa geralmente funcionam de forma relativa ao diretório atual, como mostrado nos últimos dois exemplos.

Outras duas funcionalidades que podem ajudar muito: preenchimento e navegação no histórico. Sempre que você está digitando um caminho, você pode apertar `Tab` e o terminal vai tentar preencher o restante do nome da pasta para você. Além disso, se você quiser reutilizar um comando, use as setas para cima e para baixo para navegar no histórico de comandos. Ambas vão te poupar de digitar muita coisa. Mas, infelizmente, o Windows não salva seu histórico depois que se fecha o terminal.

Isso deve ser suficiente por hora, mas se você estiver interessado, aqui tem um outro [guia](https://github.com/adaptlearning/adapt_authoring/wiki/Just-Enough-Command-Line-for-Installing) útil.
> Observação: a página está em inglês pois não foi encontrado algo tão bem resumido e comparativo como esse documento.

## Convenções

Neste guia de uso, quando parte de um comando estiver envolvida em sinais de "maior que" e "menor que", `<assim>`, significa que isso deve ser substituído por algum valor (sem os `<>`), do contrário o comando não vai funcionar. E quando parte do comando estiver envolvida em colchetes, `[assim]`, significa que essa parte é opcional. Se algumas partes estiverem separadas por um `|`, significa que são mutuamente excludentes, ou seja, você deve escolher qual delas escrever. Veja os exemplos.

Para criar um novo projeto da YGOFabrica:

    $ ygofab new <nome-do-projeto>

Se você digitar o caminho de uma pasta, o diretório atual é mudado para essa pasta, mas se você não digitar nada, nada muda:

    $ cd [<caminho-para-pasta>]

Para conferir informações ou a versão da YGOFabrica:

    $ ygofab [-v | --version]