# Aula 6: Montando as Telas

Voltar ao [Guia Prático](../guia_pratico)

Hora de juntar tudo. Se as aulas 4 e 5 foram a parte chata de separar as peças do Lego por cor, essa é a parte de montar a nossa construção.

## Tela 1: Cardápio

Volte para a página `Telas`, naquele frame `Cardápio` de 390 × 844 que está te esperando desde a Aula 2. O plano é esse:

![tela Cardápio com as partes topo, dias, corpo, almondega, lista e abas identificadas](assets/cardapio_montagem.png)

E a lista de camadas, no fim, vai ficar assim:

```
Cardápio               390 × 844, Clip content ligado
├── abas               presa embaixo
├── almondega          solta, por cima de tudo
└── conteudo           auto layout vertical, gap 0
    ├── topo
    │   ├── linha_titulo
    │   └── dias
    ├── azulejos
    └── corpo
        ├── linha_secao
        ├── bandeja
        └── lista
```

Repare que o `Cardápio` em si **não** tem [Auto Layout](../glossario_conceitos/auto_layout.md). É de propósito: a barra de baixo e a almôndega precisam ficar livres.

### O topo

1. Escreva `BandEACH` com `Título / Grande` em Prato e coloque do lado uma [instância](../glossario_conceitos/instance.md) da `fila`. Selecione os dois, `Shift + A`, horizontal, e no campo de **Gap** escolha **Auto**. Ele joga um para cada ponta. Chame de `linha_titulo`.
2. Coloque cinco instâncias do `dia` lado a lado, `Shift + A`, gap 8. Chame de `dias`, troque os textos (SEG 14, TER 15, QUA 16, QUI 17, SEX 18) e ligue o `ativo` no QUA.
3. Selecione as duas linhas e `Shift + A`:

| `topo` | |
|---|---|
| Flow | vertical |
| Gap | 20 |
| Padding | 52 em cima, 24 dos lados, 20 embaixo |
| W | Fixed, 390 |
| Fill | `Cor / Tomate` |

4. Mude o **W** para Fill em: `linha_titulo`, `dias` e em cada um dos cinco `dia`.

O 52 lá em cima é para o relógio e a bateria do celular não ficarem em cima do seu título.

### O corpo

1. `linha_secao`: o texto `Hoje na bandeja` (`Título / Médio`) e o botãozinho Almoço/Jantar, com gap Auto. O botãozinho são dois textos `Texto / Legenda`, cada um com padding 14 e 6 e raio 99, dentro de um Auto Layout com padding 4, raio 99 e fundo Prato. O ativo tem fundo Feijão e texto Prato.
2. Traga a `bandeja` da página `Rascunho`.
3. `lista`: cinco instâncias do `item_prato`, vertical, gap 8. Preencha:

| nome | embaixo | nota |
|---|---|---|
| Almôndega ao sugo | Prato principal | 3,8 |
| PVT à bolonhesa | *tag Vegetariano* | 3,1 |
| Arroz e feijão | Todo santo dia | 4,6 |
| Alface e tomate | Salada | 3,4 |
| Laranja | Sobremesa | 4,2 |

4. Selecione os três e `Shift + A`:

| `corpo` | |
|---|---|
| Flow | vertical |
| Gap | 16 |
| Padding | 20 em cima, 24 dos lados, **100** embaixo |
| Alignment | centro |
| Fill | nenhum, o Azulejo já é da tela |

`linha_secao` e `lista` ficam com W em Fill, e os itens da lista também. A bandeja fica Fixed, porque ninguém quer uma bandeja esticada.

O 100 embaixo é para o último item não ficar escondido atrás da barra de abas quando a pessoa rolar até o fim.

### Juntando

Coloque `topo`, `azulejos` (tem no [kit](assets/kit)) e `corpo` em sequência, `Shift + A`, vertical, gap **0**. Esse é o `conteudo`, com W Fixed em 390. Agora que eles têm um pai, mude o **W** do `topo` e do `corpo` para Fill. Depois ponha o `conteudo` dentro do frame `Cardápio`, em X 0 e Y 0.

Ele vai ter uns 1070 de altura, mais que os 844 da tela. **Está certo.** O que sobra é justamente o que a pessoa vai rolar. Só confira se o **Clip content** do `Cardápio` está ligado, senão o resto fica pendurado para fora.

### A almôndega fujona

Agora uma coisa que parece errada: na lista de camadas, tire o grupo `almondega` de dentro da `bandeja` e arraste para ficar direto dentro do `Cardápio`, acima do `conteudo`. Depois coloque no lugar visualmente, em **X 209, Y 420**.

Para quem olha, nada mudou. Para o Figma, a almôndega agora é filha da tela, e não da bandeja. O motivo está na próxima aula e é um truque bem legal hehehe

### As abas

Um frame de 390 × 76, fundo Prato, Auto Layout horizontal, gap 8, padding 10 em cima e 24 dos lados. Dentro, duas abas em Fill, cada uma vertical, gap 4, centralizada, com o ícone do [kit](assets/kit) e um `Texto / Legenda`. A `Cardápio` em Tomate e a `Carteirinha` em Cinza.

Arraste para dentro do frame `Cardápio`, no topo da lista de camadas, e posicione em X 0, Y 768.

## Constraints: e se a tela for maior?

O `conteudo` e as `abas` estão dentro de um frame sem Auto Layout, então quem manda neles são as [Constraints](../glossario_conceitos/constraints.md). Configure:

| Camada | Horizontal | Vertical |
|---|---|---|
| `conteudo` | Left and right | Top |
| `abas` | Left and right | Bottom |
| `almondega` | Center | Top |

E agora o teste mais satisfatório do Figma. Selecione o frame `Cardápio` e puxe a borda direita: (gif abaixo por favor dê play)

![tela esticando: sem constraints o conteúdo fica parado à esquerda, com constraints tudo acompanha](assets/constraints.gif)

Se a sua ficou igual à da esquerda, tem algum W que você esqueceu em Fixed no caminho. Vá descendo do `conteudo` para dentro até achar o culpado. (No gif a faixa de azulejos é mais comprida que a tela e está cortada com Clip content, por isso ela não acaba.)

Depois volte para 390, `Ctrl + Z` resolve.

> Quer mudar o tamanho de um frame **sem** que as constraints mexam em tudo? Segure `Ctrl` enquanto arrasta a borda.

## Tela 2: Prato

Outro frame de 390 × 844 do lado do primeiro, com fundo Mostarda e nome `Prato`.

![tela Prato com fundo, prato, almondega, folha, informações e botão identificados](assets/prato_montagem.png)

**A parte de cima**

| Camada | O que é | X | Y | Tamanho |
|---|---|---|---|---|
| `prato_fora` | círculo Prato, drop shadow Y 6, blur 0, `#E3A21C` | 59 | 78 | 272 |
| `prato_dentro` | círculo `#EDF3F6` | 89 | 108 | 212 |
| `almondega` | cópia da que está no `Cardápio` | 93 | 128 | W 207 |
| `voltar` | círculo Prato com uma setinha feita na caneta (`P`) | 24 | 52 | 44 |

A `almondega` é copiar da outra tela, colar com o frame `Prato` selecionado, apertar `K` e aumentar até a largura dar 207. **Não mude o nome dela** e deixe ela direto dentro de `Prato`, igual está no `Cardápio`.

**A folha branca**

Um frame de 390 × 456 em X 0, Y 388, fundo Prato, com raio 32 só nos dois cantos de cima (o iconezinho ao lado do campo de raio abre os quatro cantos). Auto Layout vertical, gap 16, padding 28 em cima, 24 dos lados e 24 embaixo. Constraints: Left and right, Bottom.

Dentro dela vão duas coisas: um Auto Layout `info` e uma instância do `botao`, as duas com W em Fill. Dentro do `info` (vertical, gap 16):

- duas `tag`, lado a lado, gap 8, com as cores Amarelo Claro e Amarelo Escuro: `Contém glúten` e `Contém ovo`;
- `Almôndega ao sugo` em `Título / Grande`;
- cinco `estrela` de 20 (use o `K`), quatro cheias, e do lado `3,8 · 214 avaliações` em `Texto / Legenda`;
- a descrição em `Texto / Corpo`, com W em Fill para quebrar a linha;
- três caixinhas lado a lado, gap 8, todas em Fill, fundo Azulejo, padding 12 e raio 12.

Para o botão ficar sempre no pé da folha, coloque o **H** do `info` em Fill. Ele ocupa o que sobra e empurra o botão para baixo. É o mesmo truque do `meio` no item do cardápio, só que em pé.

## Tela 3: Avaliação

Essa é rápida, porque o trabalho já foi feito. Fora das outras telas:

1. Arraste uma instância do `modal`.
2. Título `E aí, como tava?`, legenda `Almôndega ao sugo, almoço de quarta`.
3. Dentro do [slot](../glossario_conceitos/slot.md), coloque cinco `estrela` vazias em um Auto Layout horizontal com gap Auto e W em Fill.
4. Primeiro botão: `Enviar avaliação`. Ligue o segundo e escreva `Agora não`.
5. Com a instância selecionada, `Ctrl + Alt + G` para colocar ela dentro de um frame. Tire o Fill desse frame e chame de `Avaliação`.

Olhe as três telas lado a lado (`Shift + 1`). Lembra da tela em branco? Pois é.

---
**Próximo passo:** está tudo lindo e completamente parado. Siga para a [Aula 7: Dando Vida](<Aula 07 - Protótipo.md>).
