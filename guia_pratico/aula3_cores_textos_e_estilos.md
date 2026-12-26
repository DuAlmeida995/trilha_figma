# Aula 3: Cores, Textos e Estilos

Voltar ao [Guia Prático](README.md)

Nessa aula a gente decide a cara do BandEACH uma vez só, salva, e nunca mais digita um código hexadecimal na vida. (Mentira, vai digitar sim, mas bem menos.)

## Escolhendo as cores

Um jeito bom de fugir da paleta genérica azul com roxo é roubar as cores de alguma coisa que existe. O nosso tema é bandejão, então as cores saíram da bandeja:

![paleta do BandEACH: Tomate, Mostarda, Azulejo, Feijão, Prato e Alface](assets/cores.png)

| Nome | Hex | Onde usar |
|---|---|---|
| Tomate | `#D23B20` | topo, botões, o que é para clicar |
| Mostarda | `#FFC23C` | o que está selecionado e as estrelas |
| Azulejo | `#DCE9F2` | fundo das telas |
| Feijão | `#2B1B17` | textos |
| Prato | `#FFFFFF` | cards |
| Alface | `#2F8F5B` | boas notícias |

E algumas de apoio, que aparecem pouco:

| Nome | Hex | Onde usar |
|---|---|---|
| Tomate Escuro | `#B42E16` | dias não selecionados |
| Cinza | `#6E5F5A` | textos secundários |
| Verde Claro / Verde Escuro | `#DDF0E3` / `#1F6B42` | fundo e texto da etiqueta Vegetariano |
| Amarelo Claro / Amarelo Escuro | `#FFEBC2` / `#6B4300` | fundo e texto da etiqueta de alergia |

Duas coisas que ajudam em qualquer projeto:

- **O preto não é preto.** O Feijão é um marrom bem escuro. Texto `#000000` em cima de fundo colorido costuma ficar com cara de coisa colada depois.
- **A cor mais forte é a que menos aparece.** Se tudo é vermelho, nada é importante.

## Dá para ler?

Antes de se apaixonar por uma combinação, teste o contraste. Quanto maior o número, mais fácil de ler:

![três botões com contraste 1,61, 10,25 e 4,79](assets/contraste.png)

A régua que quase todo mundo usa (a WCAG, no nível AA) pede no mínimo **4,5** para texto normal e **3** para texto grande. Branco no mostarda dá 1,61, ou seja, some. Por isso o dia selecionado do nosso app tem texto Feijão, e não branco.

Você não precisa calcular nada: clique na cor de um texto e o seletor de cor do Figma mostra a taxa de contraste em relação ao fundo.

## Escolhendo as fontes

Duas fontes bastam. A gente usa a **Bowlby One**, gordinha e com cara de placa de restaurante, só nos títulos, e a **Archivo** em todo o resto. As duas são do Google Fonts, então já estão no Figma sem instalar nada: é só digitar o nome no campo da fonte.

![os seis estilos de texto do projeto com fonte, tamanho e altura de linha](assets/tipografia.png)

| Estilo | Fonte | Tamanho | Line height |
|---|---|---|---|
| `Título / Grande` | Bowlby One | 28 | 32 |
| `Título / Médio` | Bowlby One | 18 | 24 |
| `Texto / Corpo` | Archivo Regular | 16 | 24 |
| `Texto / Nome` | Archivo Bold | 16 | 20 |
| `Texto / Botão` | Archivo Bold | 18 | 24 |
| `Texto / Legenda` | Archivo SemiBold | 13 | 16 |

Seis estilos para o app inteiro. Se você se pegar usando tamanho 17, pergunte com carinho por que não 16 ou 18.

## Salvando tudo como estilo

O conceito está explicado em [Styles](../glossario_conceitos/styles.md). Na prática:

**Para cada cor:**
1. Na página `Componentes`, desenhe um quadrado e pinte com a cor.
2. Com ele selecionado, clique nos quatro pontinhos ao lado de **Fill**.
3. Clique no `+` e dê o nome `Cor / Tomate`, `Cor / Mostarda`, etc.

**Para cada texto:**
1. Escreva uma palavra qualquer (`T`) e ajuste fonte, tamanho e altura de linha.
2. Clique nos quatro pontinhos em **Typography**, depois no `+`.
3. Nomeie igual à tabela.

A barra no nome não é enfeite: o Figma cria uma pastinha para cada pedaço antes dela, e a lista fica agrupada sozinha.

Se quiser ver todos os estilos do arquivo, clique no fundo do canvas, sem nada selecionado. Eles aparecem no painel direito:

![painel de estilos do Figma](../glossario_conceitos/assets/styles1.png)

### Agora aplique

Volte na bandeja da aula passada e na tela `Cardápio` e troque as cores soltas pelos estilos (quatro pontinhos de novo, só que agora escolhendo da lista). O fundo da tela, por exemplo, vira `Cor / Azulejo`.

Quer ver a mágica? Edite o `Cor / Azulejo` para um rosa horroroso e olhe a tela mudar. Depois desfaça, por favor.

> **E esse tal de Variables que aparece em cima de Styles?** É o primo mais programador dos estilos. Uma variável guarda um valor puro (cor, número, texto, booleano) e pode ter **modos**, tipo claro e escuro, trocando tudo de uma vez. Para o BandEACH os estilos dão conta, mas se um dia alguém te pedir dark mode, é ali que você vai olhar.

---
**Próximo passo:** respire fundo e tome uma aguinha gelada, porque agora vem um dos recursos mais importante da trilha inteira. Siga para a [Aula 4: Auto Layout](aula4_auto_layout.md).
