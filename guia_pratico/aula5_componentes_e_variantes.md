# Aula 5: Componentes e Variantes

Voltar ao [Guia Prático](README.md)

Na aula passada você fez as peças. Nessa, a gente transforma elas em peças de Lego. Para quem está fazendo POO: um [Componente](../glossario_conceitos/components.md) é a classe, uma [Instância](../glossario_conceitos/instace.md) é o objeto. É só isso, e o Figma nem te obriga a escrever getter! (ba dum tss)

## Do botão ao componente

Selecione o `botao` e aperte `Ctrl + Alt + K`. O contorno fica roxo e o ícone na lista de camadas vira os quatro losangos.

Agora copie e cole ele algumas vezes. Cada cópia é uma instância. Mude o texto de uma, depois volte no original e troque a cor:

![ao mudar a cor do componente mestre, as três instâncias mudam e mantêm seus textos](assets/componente_instancias.png)

A cor mudou em todas, mas os textos continuaram diferentes. Isso porque o texto que você mudou na instância virou um **override**, e o Figma respeita. (Desfaça a cor, o botão é Tomate.)

## Variantes: o mesmo botão, só que diferente

Algumas peças têm estados: o dia selecionado e o não selecionado, a estrela cheia e a vazia. Em vez de um componente para cada, fazemos [variantes](../glossario_conceitos/variant.md):

![component sets de dia, estrela e botao com suas variantes](assets/variantes.png)

Vamos fazer a do `dia`, que você montou no fim da aula passada:

1. Selecione e transforme em componente (`Ctrl + Alt + K`).
2. No painel direito, em **Properties**, clique no `+` e escolha **Variant**. Aparece a caixa roxa tracejada com uma cópia dentro.
3. Na cópia, troque o fundo para Mostarda e os textos para Feijão.
4. Selecione a caixa roxa inteira. A propriedade se chama `Property 1`, que não diz nada. Renomeie para `ativo`.
5. Clique em cada variante e dê os valores `false` e `true`.

> Usar `true` e `false` tem uma vantagem: o Figma entende que é um booleano e mostra uma chavinha de liga e desliga em vez de um menu.

Repita para os outros dois:

- **`estrela`**, propriedade `cheia`: a `false` é `#E4DEDB` e a `true` é Mostarda. Faça com 46 de tamanho, **Ratio** em 48% e corner radius 2,5. A estrela que o Figma desenha por padrão é magrela e pontuda, e isso deixa ela gordinha e arredondada.
- **`botao`**, propriedade `tipo`: `principal` é o que você já tem, e `texto` é ele sem fundo e com a letra em Feijão. Vai ser o nosso "Agora não".

## Propriedades: um item para o cardápio inteiro

Você não quer uma variante para "almôndega" e outra para "arroz e feijão". Para o que muda **de conteúdo**, existem as outras propriedades:

![item do cardápio com as propriedades foto, nome, mostrar tag e nota](assets/propriedades_item.png)

Transforme o `item_prato` em componente. Depois:

**`nome` e `nota` (Text).** Selecione o texto do nome dentro do componente. No painel direito, na seção do texto, clique no ícone de criar propriedade (o losango com uma setinha) e chame de `nome`. Repita com a nota.

**`mostrar tag` (Boolean).** Selecione a `tag`. Em **Appearance**, perto do olhinho, clique no mesmo ícone de propriedade. Chame de `mostrar tag`.

**`foto` (Instance swap).** Aqui precisa de um passo antes: cada foto tem que ser um componente. Faça um frame de 56 × 56 para cada comida, com um fundo clarinho, e transforme em componente com os nomes `foto/almondega`, `foto/pvt`, `foto/arroz_feijao`, `foto/salada` e `foto/laranja`. Troque a foto que está dentro do `item_prato` por uma instância de uma delas, selecione essa instância e crie a propriedade ao lado do nome do componente no painel.

Falta um detalhe: nem todo prato é vegetariano, mas todo prato tem alguma coisa embaixo do nome ("Prato principal", "Sobremesa"). Adicione um texto `Texto / Legenda` em Cinza dentro do `meio`, com as propriedades `legenda` (Text) e `mostrar legenda` (Boolean). Num item você liga a legenda, no outro liga a tag.

Agora teste: arraste uma instância para o canvas e monte a "Laranja, Sobremesa, 4,2" sem clicar dentro do card nenhuma vez, só pelo painel. Se conseguiu, seu componente está bem feito.

**Então, variante ou propriedade?** Se muda o *jeito* (cor, tamanho, estado), é variante. Se muda o *conteúdo* (texto, imagem, mostrar ou não), é propriedade.

## Slots: quando o miolo pode ser qualquer coisa

O nosso pop-up de avaliação tem título, botões e um miolo. Amanhã alguém vai querer o mesmo pop-up com outro miolo. Para isso serve o [Slot](../glossario_conceitos/slot.md):

![componente modal com um slot vazio e duas instâncias com conteúdos diferentes](assets/slot_modal.png)

Monte o componente `modal`:

| `modal` | |
|---|---|
| Flow | vertical |
| Gap | 20 |
| Padding | 24 |
| W | Fixed, 342 |
| Corner radius | 24 |
| Fill | `Cor / Prato` |

Dentro dele, de cima para baixo e todos com W em Fill:

- `cabecalho`: um texto `Título / Grande` e um `Texto / Legenda` em Cinza, vertical, gap 4, centralizado. Crie propriedades de texto para os dois e um boolean `mostrar legenda`.
- `miolo`: um frame vazio, com Auto Layout vertical. Como ele está vazio, vai sumir de tão pequeno. Na setinha do **H**, escolha **Add min height** e coloque 46.
- `botoes`: um `botao` principal e um `botao` do tipo `texto`, vertical, gap 4. No segundo, crie o boolean `mostrar segundo botão`.

Com o componente criado, clique com o botão direito no `miolo` e escolha **Convert to slot** (ou `Ctrl + Shift + S`). A partir daí, em qualquer instância do modal, você pode jogar coisas lá dentro sem quebrar o vínculo com o mestre. É o `children` do React.

> Os slots nativos são novidade de 2026. Se você encontrar um projeto mais antigo, vai ver o mesmo resultado feito com um componente quadradinho tracejado e Instance swap, que é a técnica explicada no glossário. As duas funcionam.

## Arrumação da página Componentes

Sua página `Componentes` agora deve ter: `botao`, `dia`, `estrela`, `item_prato`, `modal`, `fila`, `tag` e as `foto/...`. Alinhe tudo, deixe espaço entre eles e, se quiser caprichar, coloque um título em cima de cada grupo.

Isso aí que você acabou de fazer tem nome chique: **design system**. Pequenininho, mas é um. ~~Já pode colocar no LinkedIn.~~

---
**Próximo passo:** temos todas as peças, bora montar. Siga para a [Aula 6: Montando as Telas](aula6_montando_as_telas.md).
