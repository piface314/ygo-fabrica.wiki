Para ilustrar todas as funcionalidades e configurações juntas, segue aqui um exemplo completo de duas `expansion`s sendo definidas em múltiplos arquivos, mostrando também o conteúdo do `config.toml` deste projeto hipotético.

Perceba que nesse contexto foi útil dar um identificador a cara `card`, `counter` e `set`. Isto é porque buscamos definí-los parcialmente em arquivos diferentes. Mas também há um exemplo de cartas "exclusivas" em cada expansão, apenas para mostrar que você pode combinar ambas as estratégias.

---

### `config.toml`
```toml
[expansion.fabrick-en]
recipe = ['fabrick-vals.toml', 'fabrick-en.toml']
locale = 'en'

[expansion.fabrick-pt]
recipe = ['fabrick-vals.toml', 'fabrick-pt.toml']
locale = 'pt'
```
---
### `fabrick-vals.toml`
```toml
[macro]
_SETN = "FABK-$1$2"

[counter.production]
code = 0x12f

[set.guardian]
code = 0x52

[set.fabrick]
name = "Fabrick"
code = 0xf00

[card.worker]
id = 102345678
setnumber = "${SETN|001}"
ot = "custom"
set = "fabrick"
attribute = "earth"
race = "warrior"
type = "monster effect pendulum"
atk = 1200
def = 600
level = 3
pendulum-scale = 8

[card.designer]
id = 102345679
setnumber = "${SETN|002}"
ot = "custom"
set = "fabrick"
type = "monster effect pendulum"
attribute = "dark"
race = "spellcaster"
level = 5
pendulum-scale = 1
atk = 1200
def = 2400

[card.gworker]
id = 102345680
setnumber = "${SETN|003}"
ot = "custom"
set = "fabrick guardian"
type = "monster effect link"
attribute = "fire"
race = "warrior"
link-rating = 3
link-arrows = "top bottom-right bottom-left"
atk = 2400

[card.gdesigner]
id = 102345681
setnumber = "${SETN|004}"
ot = "custom"
set = "fabrick guardian"
type = "monster effect xyz"
attribute = "light"
race = "spellcaster"
rank = 3
atk = 2000
def = 1000

[card.test]
id = 102345682
setnumber = "${SETN|005}"
ot = "custom"
set = "fabrick"
type = "spell continuous"

[card.token]
id = 102345683
setnumber = "${SETN|006}"
ot = "custom"
set = "fabrick"
type = "monster normal token"
attribute = "earth"
race = "rock"
level = 1
atk = 0
def = 1000
```
---
### `fabrick-en.toml`
```toml
[macro]
MULTI-HOPT = '''You can only use 1 "$1" effect per turn, and only once that turn'''
SINGLE-HOPT = '''You can only use this effect of "$1" once per turn'''
COMMON = '''If you control another "Fabrick" monster, $1'''
SETN = "${_SETN|EN|$1}"

[counter.production]
name = "Production Counter"

[set.guardian]
name = "Guardian"

[card.worker]
name = "Fabrick Worker"
setnumber = "${SETN|001}"
pendulum-effect = '''
If a "Fabrick" monster(s) is destroyed: You can Special Summon this card from your Pendulum Zone. ${SINGLE-HOPT|Fabrick Worker}.'''
effect = '''
${COMMON|this card gains 800 ATK}.'''

[card.designer]
name = "Fabrick Designer"
setnumber = "${SETN|002}"
pendulum-effect = '''
If a "Fabrick" monster(s) is destroyed: You can Special Summon this card from your Pendulum Zone. ${SINGLE-HOPT|Fabrick Designer}.'''
effect = '''
${COMMON|this card cannot be attacked}.'''

[card.gworker]
name = "Guardian Fabrick Worker"
setnumber = "${SETN|003}"
effect = '''
2+ "Fabrick" monsters
${COMMON|this card gains 500 ATK}. If this card points to an opponent's monster (Quick Effect): You can activate this effect; "Fabrick" monsters this card points to gain ATK equal to that monster ATK until the end of this turn. If this card is destroyed: You can add 1 face-up "Fabrick" Pendulum Monster from your Extra Deck to your hand. ${MULTI-HOPT|Guardian Fabrick Worker}'''

[card.gdesigner]
name = "Guardian Fabrick Designer"
setnumber = "${SETN|004}"
effect = '''
2 Level 3 "Fabrick" monsters
${COMMON|this card gains 500 ATK}. You can detach 1 Xyz Material from this card; "Fabrick" monsters you control cannot be destroyed by battle this turn. ${SINGLE-HOPT|Guardian Fabrick Designer}.'''

[card.test]
name = "Fabrick Test"
setnumber = "${SETN|005}"
effect = '''
Each time a "Fabrick" monster(s) is Special Summoned, place 1 Production Counter on this card (max. 5). Once per turn: You can remove 1 Production Card from this card and activate 1 of the following effects.
● Target 1 card your opponent controls; destroy it.
● Special Summon 1 "Fabrick Token" (Rock/EARTH/Level 1/ATK 0/DEF 1000).'''

[card.token]
name = "Fabrick Token"
setnumber = "${SETN|006}"
effect = '''Special Summoned with the effect of "Fabrick Test".'''

[[card]]
id = 102345684
name = "Fabrick Engineer"
setnumber = "${SETN|007}"
ot = "custom"
set = "fabrick"
type = "monster effect"
attribute = "earth"
race = "warrior"
level = 6
atk = 2500
def = 1500
effect = '''
${COMMON|this card cannot be targeted by card effects}. You can target 1 "Fabrick" monster you control; this card gains ATK equal to that monster's ATK. ${SINGLE-HOPT|Fabrick Engineer}.'''
```
---
### `fabrick-pt.toml`
```toml
[macro]
MULTI-HOPT = '''Você só pode usar 1 efeito de "$1" por turno e apenas uma vez por turno'''
SINGLE-HOPT = '''Você só pode usar este efeito de "$1" uma vez por turno'''
COMMON = '''Se você controlar outro monstro "Fabrick", $1'''
SETN = "${_SETN|PT|$1}"

[counter.production]
name = "Marcador de Produção"

[set.guardian]
name = "Guardião"

[card.worker]
name = "Fabrick Operário"
pendulum-effect = '''
Se um monstro(s) "Fabrick" for destruído: você pode Invocar este card por Invocação-Especial da sua Zona de Pêndulo. ${SINGLE-HOPT|Fabrick Operário}.'''
effect = '''
${COMMON|este card ganha 800 ATK}.'''

[card.designer]
name = "Fabrick Designer"
pendulum-effect = '''
Se um monstro(s) "Fabrick" for destruído: você pode Invocar este card por Invocação-Especial da sua Zona de Pêndulo. ${SINGLE-HOPT|Fabrick Designer}.'''
effect = '''
${COMMON|este card não pode ser atacado}.'''

[card.gworker]
name = "Fabrick Guardião Operário"
effect = '''
2+ monstros "Fabrick"
${COMMON|este card ganha 500 ATK}. Se este card apontar para um monstro do oponente (Efeito Rápido): você pode ativar este efeito; monstros "Fabrick" para os quais este monstro apontar ganham ATK igual ao ATK daquele monstro até o fim deste turno. Se este card for destruído: você pode adicionar 1 Monstro Pêndulo "Fabrick" com a face para cima do seu Deck Adicional à sua mão. ${MULTI-HOPT|Fabrick Guardião Operário}'''

[card.gdesigner]
name = "Fabrick Guardião Designer"
effect = '''
2 monstros "Fabrick" de Nível 3
${COMMON|este card ganha 500 ATK}. Você pode desassociar 1 Matéria Xyz deste card; monstros "Fabrick" que você controla não podem ser destruídos por batalha neste turno. ${SINGLE-HOPT|Guardian Fabrick Designer}.'''

[card.test]
name = "Teste Fabrick"
effect = '''
Quando um ou mais monstros "Fabrick" forem Invocados por Invocação-Especial, coloque 1 Marcador de Produção neste card (máx. 5). Uma vez por turno: Você pode remover um 1 Marcador de Produção deste card e ativar 1 dos efeitos a seguir.
● Escolha 1 card do seu oponente; destrua-o.
● Invoque por Invocação-Especial 1 "Ficha Fabrick" (Rocha/TERRA/Nível 1/ATK 0/DEF 1000).'''

[card.token]
name = "Ficha Fabrick"
effect = '''Invocado por Invocação-Especial pelo efeito de "Teste Fabrick".'''

[[card]]
id = 102345685
name = "Fabrick Soldador"
setnumber = "${SETN|007}"
ot = "custom"
set = "fabrick"
type = "monster effect"
attribute = "fire"
race = "spellcaster"
level = 6
atk = 2500
def = 1500
effect = '''
${COMMON|este card não pode ser destruído em batalha ou por efeitos de card}. Você pode escolher 1 monstro com a face para cima que seu oponente controla; o ATK dele se torna metade do seu ATK atual e, se isso acontecer, este card ganha esse valor de ATK perdido até o fim do turno. ${SINGLE-HOPT|Fabrick Soldador}.'''
```