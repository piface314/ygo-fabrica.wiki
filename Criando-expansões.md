Você já sabe como configurar seu ambiente, você criou uma pasta para o seu projeto com `ygofab new`, agora vamos por a mão na massa! Pode esquecer aquela coisa toda de ficar abrindo bancos de dados SQLite nós vamos ver como criar aqueles arquivos `.cdb` sem tem que lidar com esses programas de visualização e edição de SQLite, nem ter que memorizar códigos numéricos dos tipos das cartas, categorias, etc. Vamos usar TOML para descrever cada carta, de forma textual.

Primeiramente, certifique-se que uma `expansion` está configurada no seu projeto. Vamos supor que esse projeto seja sobre refazer o _archetype_ já existente "Mago". Isso poderia então ter sido feito com `$ ygofab new mago`, depois, no seu `config.toml`, você escreveria:
```toml
[expansion.mago]
default = true
recipe = []
```
Pra transformar isso num `.cdb`, temos que especificar quais arquivos serão usados para tal. Comecemos com um arquivo só, chamado `mago.toml`, colocado na pasta raiz do projeto. Escreva o caminho do arquivo na `recipe` da `expansion` (lembrando que "recipe" significa "receita", como se ela informasse a "receita" de como criar o `.cdb`):
```toml
[expansion.mago]
default = true
recipe = ['mago.toml']
```
<img src="https://raw.githubusercontent.com/piface314/ygo-fabrica/master/docs/logo-simple.png" align="right" width="80px">

> <br>
> 💡 Dica: use um bom editor de texto para escrever todos seus arquivos TOML e scripts Lua, para que seu fluxo de trabalho fique unificado. Como dito [[aqui|Uso]], recomendo o VS Code ou o Atom.
> <br>
> <br>

Agora crie esse arquivo `mago.toml` com seu editor de texto e digite:
```toml
[[card]]
id = 102345678
name = "Mago Observador do Tempo"
type = "monster effect pendulum"
```
Não se preocupe com os detalhes, eles serão explicados na próxima página. Por enquanto, apenas salve o arquivo e use esse novo comando:
***
<img src="https://raw.githubusercontent.com/piface314/ygo-fabrica/master/docs/logo-simple.png" align="left" width="80px">

    $ ygofab make [<expansion> | --all] [--overwrite | -ow]

Cria um banco de dados a partir de uma lista de arquivos `.toml` descrevendo cartas. Também cria um `strings.conf` e modelos de script, se necessário.
***
Como a `expansion` chamada `mago` está configurada como padrão, basta executar:

    $ ygofab make

Ao fazer isso, você verá um novo arquivo em `expansions/mago.cdb`. Você poderia abrí-lo com um visualizador de SQLite, mas vamos ver a carta aparecer diretamente no jogo. Há um comando para [[sincronizar|Sincronizando com o jogo]] o projeto com o jogo. Certifique-se que você tem um [[gamedir|Configurações#gamedir]] configurado, depois execute:

    $ ygofab sync

Abra o EDOPro, pesquise por "Mago Observador do Tempo" no menu de decks, você verá sua carta lá, sem a maioria do seu conteúdo relevante como ATK, DEF, nível, efeito, etc. Mas ela está lá, e na próxima página você entenderá os detalhes de como descrever uma carta por completo, e aprender outras funcionalidades legais para te ajudar nisso.

Além do `.cdb`, você pode ver que na pasta `script` do seu projeto, um arquivo `c102345678.lua` foi criado também. O `ygofab make` cria um modelo de script para cada carta, desde que esse script já não exista e que a carta em questão não seja um Monstro Normal. Se a carta for uma Magia ou Armadilha, esse modelo inicial também vem com um efeito de "ativação" genérico. Por hora, não definimos nenhum contador ou _archetype_, mas se tivéssemos feito isso, o comando também teria criado o arquivo `expansions/mago-strings.conf`.

Note que se você rodar esse comando sem nenhum argumento como foi feito agora, ele criará um `.cdb` para todas as `expansion`s padrões. Se você especificar uma `expansions`, apenas aquela será usada. E se a flag `--all` for usada, todas as `expansion`s são usadas. Por fim, a flag `--overwrite`, ou `-ow` para ser breve, serve para sobrescrever o banco de dados como um todo, ao invés de apenas adicionar/alterar dados. Mas por quê? Suponha que você retirou uma carta dos seu texto. Ela ainda vai constar no `.cdb`, mas você não quer ela lá mais. Use `-ow` e a YGOFabrica vai deletar essas cartas que não estão mais especificadas.

Guarde essa sequência de passos: adicionar um arquivo na `recipe` se preciso, colocar os dados nesses arquivos, rodar `ygofab make`, rodar `ygofab sync`, e depois ver as cartas no jogo. Agora vamos ver os detalhes de como [[criar cartas|Criando cartas]].