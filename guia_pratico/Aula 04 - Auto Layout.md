# Aula 4: Auto Layout

Voltar ao [Guia Prático](../guia_pratico)

Se você só puder aprender uma coisa dessa trilha, que seja essa. E se você já sofreu com Flexbox, tenho uma boa notícia: você já sabe [Auto Layout](../glossario_conceitos/auto_layout.md), só não sabe onde ficam os botões.

## O problema

Alguém pede para trocar o texto de um botão. O que acontece? (gifs abaixo, por favor dê play neles kkkkkk)

![botão sem auto layout deixando o texto vazar e botão com auto layout crescendo junto](assets/botao_cresce.gif)

Sem Auto Layout, você arruma o retângulo na mão. Uma vez, tudo bem. Em 40 botões, você já quer trancar o curso.

## Fazendo o botão

1. Na página `Componentes`, escreva `Avaliar prato` com o estilo `Texto / Botão`, na cor Prato (branco).
2. Com o texto selecionado, aperte `Shift + A`.

Pronto, o texto ganhou um [frame](../glossario_conceitos/frame.md) em volta. Agora ajuste no painel da direita:

| Propriedade | Valor |
|---|---|
| Nome da camada | `botao` |
| Padding horizontal / vertical | 24 / 16 |
| Alignment | centro |
| Corner radius | 14 |
| Fill | `Cor / Tomate` |

Edite o texto e veja o botão ir junto. Guarde ele aí.

## Padding, gap e a confusão clássica

![item do cardápio com o padding marcado em azul e o gap marcado em rosa](assets/auto_layout_anatomia.png)

**Padding** é o espaço entre a borda e o conteúdo. **Gap** é o espaço entre um item e o próximo. São exatamente o `padding` e o `gap` do CSS, com o mesmo nome e tudo.

O gap também é o motivo de listas serem tão gostosas de editar: (gif abaixo dê play please)

![ao apagar um item da lista, os de baixo sobem sozinhos](assets/lista_gap.gif)

## Hug, Fill e Fixed

Essa parte dá uma dor de cabeça. Cada elemento tem uma regra para a largura e outra para a altura:

![botões com Hug, Fill e Fixed dentro de um mesmo card](assets/redimensionar.png)

- **Hug contents:** eu tenho o tamanho do que está dentro de mim.
- **Fill container:** eu ocupo o espaço que sobrar no meu pai.
- **Fixed:** eu tenho 140 e não quero papo.

Para lembrar: Hug olha para **dentro**, Fill olha para **fora**.

Duas regras que resolvem quase toda dúvida:

1. O Fill só aparece se o pai também tiver Auto Layout. Não achou a opção? Olhe para o pai.
2. Se o pai é Hug e o filho é Fill, os dois ficam se perguntando "que tamanho você tem?" eternamente. O Figma resolve isso mudando um deles para Fixed sozinho, e é por isso que às vezes uma configuração "troca do nada".

Você muda isso nos campos **W** e **H** do painel, na setinha ao lado do número.

## O item do cardápio

Agora o exercício de verdade: o card que aparece na lista da tela inicial. Ele é um Auto Layout dentro de outro, dentro de outro.

![três etapas do item do cardápio, cada uma envolvendo a anterior com auto layout](assets/item_passos.png)

**1. Nome e etiqueta**

Primeiro a etiqueta: escreva `Vegetariano` com `Texto / Legenda` em Verde Escuro, `Shift + A`, padding 8 na horizontal e 2 na vertical, raio 6, fundo Verde Claro. Chame de `tag`.

Depois escreva `PVT à bolonhesa` com `Texto / Nome`, coloque em cima da `tag`, selecione os dois e `Shift + A`:

| `meio` | |
|---|---|
| Flow | vertical |
| Gap | 4 |
| Alignment | esquerda |

**2. Foto e nota**

- `foto`: um frame de 56 × 56, raio 12, Clip content ligado, fundo Verde Claro, com o `pvt` do kit dentro (reduza com `K`).
- `nota`: uma estrela de 16 (está junto com o retângulo na barra de ferramentas, clique na setinha) na cor Mostarda e o texto `3,1` em `Texto / Nome`. Selecione os dois, `Shift + A`, horizontal, gap 4.

**3. Juntando**

Selecione `foto`, `meio` e `nota` e aperte `Shift + A`:

| `item_prato` | |
|---|---|
| Flow | horizontal |
| Gap | 12 |
| Padding | 8 em volta, 16 na direita |
| Alignment | centro na vertical |
| W | Fixed, 342 |
| H | Hug (vai dar 72) |
| Corner radius | 16 |
| Fill | `Cor / Prato` |

Vai ficar tudo espremido na esquerda. Falta o pulo do gato: selecione o `meio` e mude o **W** para **Fill container**. Ele engole a sobra e empurra a nota para a direita, para sempre, não importa o tamanho do nome.

> Para colocar um padding diferente de cada lado, clique no iconezinho ao lado dos campos de padding. Ele abre os quatro.

## Praticando mais um pouco

Com o que você já sabe, faça estes dois e deixe na página `Componentes`. Os dois vão ser usados logo mais:

**O chip de fila**, aquele "Fila suave" do topo: um círculo de 10 na cor Alface e um texto `Texto / Legenda`. Horizontal, gap 8, padding 14 na direita, 12 na esquerda e 8 em cima e embaixo, raio 99, fundo Prato.

**O dia da semana:** `QUA` em `Texto / Legenda` e `16` em `Título / Médio`, os dois em Prato. Vertical, gap 2, centralizado, raio 12, fundo Tomate Escuro, altura Fixed 60 e largura Fixed 62.


---
**Próximo passo:** você fez um item de cardápio lindo (eba :D). Precisamos de cinco (poxa :( ). Siga para a [Aula 5: Componentes e Variantes](<Aula 05 - Componentes e Variantes.md>) antes de apertar `Ctrl + D`.
