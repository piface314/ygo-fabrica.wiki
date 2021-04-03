Como visto na página anterior, usando TOML, podemos definir cartas de um jeito que a YGOFabrica entende. Esse foi o exemplo de carta que foi dado:

```toml
[[card]]
id = 102345678
name = "Fabrick Operário"
type = "monster effect pendulum"
```
Vamos entender o que está acontecendo aqui. É importante dizer que estamos definindo uma carta (`card`), porque podemos definir outros tipos de dados, como contadores e _archetypes_, mas vamos ver isso nas próximas páginas. Então, a primeira coisa que você deve fazer para definir uma carta é informar que as próximas linhas pertencem a uma carta específica. No exemplo dado, escolhemos deliberadamente não dar a essa carta um nome identificador. Se você se lembrar das regras do TOML para definir chaves, você sabe que escrever `[[card]]` denota uma `card` dentre várias outras. Você poderia, ao invés disso, dar a ela uma chave com nome:

```toml
[card.operario]
id = 102345678
name = "Fabrick Operário"
type = "monster effect pendulum"
```
atualmente não há motivos para fazer isso. Numa versão futura da YGOFabrica, essa chave nomeada pode ser útil em funcionalidades que estão por vir. Por enquanto, vamos usar apenas `[[card]]` sempre que quisermos definir uma nova carta. Então, se quisermos adicionr mais um monstro aqui, o arquivo ficaria assim:

```toml
[[card]]
id = 102345678
name = "Fabrick Operário"
type = "monster effect pendulum"

[[card]]
id = 102345679
name = "Fabrick Designer"
type = "monster effect pendulum"
```
Isso não os representa totalmente, no entanto. Ainda temos que definir seu ATK, DEF, nível, atributo, etc. Vamos fazer isso agora, e usando efeitos 100% não balanceados. Os pares chave-valor são bem intuitivos, e perceba que a ordem aqui não faz diferença nenhuma:
```toml
[[card]]
id = 102345678
name = "Fabrick Operário"
attribute = "earth"
race = "warrior"
type = "monster effect pendulum"
atk = 1200
def = 600
level = 3
pendulum-scale = 8
pendulum-effect = '''
Se este card for destruído: Destrua todos os monstros que seu oponente controla.'''
effect = '''
Uma vez por turno: Você pode comprar 1 card.'''

[[card]]
id = 102345679
name = "Fabrick Designer"
type = "monster effect pendulum"
attribute = "dark"
race = "spellcaster"
level = 5
pendulum-scale = 1
atk = 1200
def = 2400
pendulum-effect = '''
Se este card for destruído: Destrua todos as Magias e Armadilhas que seu oponente controla.'''
effect = '''
Uma vez por turno: Você pode Invocar por Invocação-Especial 1 monstro do seu Cemitério.'''
```
Lembre-se que TOML aceita diferentes formas de denotar strings. Quase sempre, usar `""` ou `''` para isso vai funcionar. Nos efeitos, que podem ser separados em múltiplas linhas, é recomandado usar `''''''`, pois todos os caracteres dentro desses "apóstrofos triplos" serão interpretados de forma literal, te dando liberdade de sair digitando o que quiser.

Enfim, parece quase pronto agora. Se você rodar `ygofab make` após salvar o arquivo, no entanto, e conferir o arquivo `.cdb`, você verá que a coluna `setcode` está com valor `0`. Mas nós queremos que essas cartas sejam membros do _archetype_ "Fabrick". Bem, poderíamos escolher um valor de setcode pro _archetype_ e simplesmente adicionar a linha a seguir:
```toml
setcode = 0xf00
```
mas ao fazer isso, você teria que escrever esse mesmo código numérico aleatório em todas as cartas. Isso não é muito significativo, tampouco prático, e se algum dia você precisar mudar esse código, você teria que editar o valor em todas as cartas. Para lidar com isso, confira a próxima página.

## Dados das cartas
Esta é uma descrição de todos os possíveis pares chave-valor que podem aparecer num `card`. Quase sempre nem todos serão utilizados.

A tabela a seguir mostra o nome de cada chave, o(s) tipo(s) de valor esperado(s) (separados por vírgula, se mais de um for permitido), e a tabela/coluna do `.cdb` para as quais esse valor é transformado.
| Chave | Tipo do valor | Transforma em | Significado |
| ----- | ------------- | ------------- | ----------- |
| `id` | Numérico | `id` (todas as tabelas) | ID da carta. |
| `ot` | StringCombinada | `datas.ot` | Categoria de limite (OCG, TCG, Anime, Custom, etc.) |
| `alias` | Numérico | `datas.alias` | Sinônimo dessa carta, como no caso de artes alternativas |
| `setcode` | Numérico | `datas.setcode` | Código de _archetype_ |
| `set` | StringCombinada* | `datas.setcode` | Código(s) de _archetype_ |
| `type` | StringCombinada | `datas.type` | Tipo de carta (Monstro, Magia, Armadilha, etc.) |
| `atk` | NuméricoI | `datas.atk` | ATK de monstro |
| `def` | NuméricoI | `datas.def` | DEF de monstro |
| `link-arrows` | StringCombinada | `datas.def` | Setas/Links dos Monstros Link |
| `level` | Numérico | `datas.level` | Nível de monstro |
| `rank` | Numérico | `datas.level` | Rank dos Monstros Xyz |
| `pendulum-scale` | Numérico, Numérico[] | `datas.level` | Escalas de Pêndulo dos Monstros Pêndulo |
| `pendulum-scales` | Numérico, Numérico[] | `datas.level` | (Mesma coisa que o anterior, por conveniência) |
| `link-rating` | Numérico | `datas.level` | Valor Link dos Monstros Link |
| `race` | StringCombinada | `datas.race` | Tipo do Monstro (Guerreiro, Mago,  etc.) |
| `attribute` | StringCombinada | `datas.attribute` | Atributo do monstro |
| `category` | StringCombinada | `datas.category` | Categoria de efeito, para busca no menu do deck |
| `name` | Texto | `texts.name` | Nome da carta |
| `effect` | Texto | `texts.desc` | Efeito da carta, genericamente |
| `flavor-text` | Texto | `texts.desc` | Texto de história dos Monstros Normais |
| `pendulum-effect` | Texto | `texts.desc` | Efeito de Pêndulo dos Monstros Pêndulo |
| `strings` | Texto[] | `texts.str1`, ..., `texts.str16` | Strings in-game para os efeitos |
| `holo` | Booleano | `custom.holo` | Se a carta deve conter o selo/holograma ou não |
| `setnumber` | Texto | `custom.setnumber` | Número da carta (ex.: ABCD-PT012) |
| `year` | Numérico | `custom.year` | Parte do aviso de copyright (ano) |
| `author` | Texto | `custom.author` | Parte do aviso de copyright (autor) |

### Valores
Isso é o que cada um desses "tipos esperados de valores" significam:
- Numérico: diretamente um número (ex.: `123`, `0xdead`), ou uma string que possa ser convertida em número (ex:. `"112"`, `"0xdead"`).
- NuméricoI: o mesmo que o anterior, mas também aceita uma string com um ponto de **i**nterrogação - `"?"`. Por isso ATK e DEF são NuméricoI.
- StringCombinada: uma string composta de palavras predefinidas, separadas por espaços, cujo significado combinada faz sentido. Ex.: "monster type effect xyz pendulum", no contexto de tipo de carta, representa um Mosntro de Efeito Xyz Pêndulo. A ordem não importa e não há distinção entre letras e maiúsculas/minúsculas. Em contextos em que essas são palavras compostas (como em `race`, com Besta-Guerreira (Beast-Warrior) ou Besta Alada (Winged Beast)), você pode usar hífens ou _underlines_, ou simplesmente digitar essas palavras juntas (ex.: `"beast-warrior winged_beast"` ou `"beastwarrior winged-beast"`, fica a seu critério). Além disso, você pode especificar o código númerico diretamente, se quiser (* exceto no campo `set`).
- Texto: uma string qualquer, sem significado especial.
- Booleano: apenas um valor booleano (`true` ou `false`).
- Tipos com []: uma lista de valores daquele tipo. Ex.: em `pendulum-scale`, nada te impede de definir valores diferentes para cada lado das Escalas, use `pendulum-scale = [1, 8]`.

#### Valores das StringCombinadas
As palavras aceitas nos campos de StringCombinadas são predefinidas. Em `attribute`, `race`, `type`, `link-arrows`, `ot` e `category`, confira o arquivo [`codes.lua`](https://github.com/piface314/ygo-fabrica/blob/master/lib/codes.lua), e você verá cada um dos possíveis valores. Por se tratarem de identificadores, eles não são traduzidos, você deve especificá-los em inglês mesmo. Quanto ao `set`, isso vai depender dos `set`s (_archetypes_) que você definir. Mais informação sobre isso se encontra na próxima página.

### Tabela `custom`
Você deve ter percebido que há quatro colunas adicionais numa tabela chamada `custom`. Essa tabela serve unicamente para customizar mais suas [[imagens de carta geradas|Gerando imagens de cartas]] com `ygofab compose` ou `ygopic`. Ela não afeta o jogo de forma alguma.