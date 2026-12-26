# Aula 2: Frames e Formas

Voltar ao [Guia Prático](../guia_pratico)

Tela em branco dá medo porque ela não diz por onde começar. O truque é não começar pela tela, e sim por uma coisa pequena e concreta. No nosso caso: uma bandeja de bandejão.

Ao final dessa aula você vai ter isso aqui, feito por você:

![quatro etapas da bandeja: frame vazio, compartimentos com 12 de espaçamento, sombras e comida](assets/bandeja_passos.png)

## Primeiro, a tela

Tudo no Figma mora dentro de um [Frame](../glossario_conceitos/frame.md). Na página `Telas`:

1. Aperte `F`. O painel da direita mostra uma lista de tamanhos prontos de celular, tablet, etc.
2. Escolha um celular com **390 × 844**. Se não achar nenhum com essa medida (os modelos mudam conforme a Apple lança coisa), desenhe um frame qualquer e digite `390` no **W** e `844` no **H**.
3. Dois cliques no nome dele e renomeie para `Cardápio`.
4. Em **Fill**, troque o branco por `#DCE9F2`.

Reserve. A gente volta nela na [Aula 6](<Aula 06 - Montando as Telas.md>).

> Por que 390 × 844 e não o tamanho real da tela do celular, que tem muito mais pixels? Porque o Figma trabalha com pixels lógicos, os mesmos do CSS. O celular multiplica por 2 ou 3 na hora de mostrar.

## A bandeja

Agora vá para a página `Rascunho`, aperte `F` e desenhe um frame com estas propriedades:

| Propriedade | Valor |
|---|---|
| Nome | `bandeja` |
| W × H | 342 × 276 |
| Corner radius | 28 |
| Fill | `#EDF3F6` |

Por que 342? A tela tem 390 e a gente quer 24 de margem de cada lado: 390 - 24 - 24 = 342. Quase todo número de layout sai de uma continha boba dessas.

### Os compartimentos

São cinco retângulos (`R`) dentro da bandeja, todos com raio `18` e cor `#CFDBE3`. Dá para digitar direto o X e o Y de cada um no painel, já que eles contam a partir do canto do frame pai:

| Nome | X | Y | W | H |
|---|---|---|---|---|
| `salada` | 12 | 12 | 98 | 96 |
| `laranja` | 122 | 12 | 98 | 96 |
| `suco` | 232 | 12 | 98 | 96 |
| `arroz_feijao` | 12 | 120 | 153 | 144 |
| `almondega` | 177 | 120 | 153 | 144 |

Mas não precisa ser assim. Faça o primeiro, duplique com `Alt` + arrastar e deixe as linhas vermelhas de alinhamento te guiarem. Para conferir, selecione um compartimento, segure `Alt` e passe o mouse no vizinho: o Figma mostra a distância. Se deu 12 em tudo, está certo.

Esse 12 repetido em todo canto não é coincidência. Espaço igual é metade do caminho para uma coisa parecer bem feita.

### As sombras

É aqui que cinco retângulos viram uma bandeja. No painel da direita, em **Effects**, clique no `+`:

- **Na bandeja:** `Drop shadow`, X 0, Y 6, Blur **0**, cor `#93A7B5` a 100%.
- **Nos cinco compartimentos** (selecione todos com `Shift` + clique e aplique de uma vez): `Inner shadow`, X 0, Y 4, Blur **0**, cor `#B4C4CF` a 100%.

O segredo é o blur zerado. Com blur, a sombra fica com cara de efeito padrão de PowerPoint. Sem blur, ela parece a espessura da bandeja.

## A comida

![passo a passo do arroz com quatro círculos unidos e da almôndega com círculos sobrepostos](assets/comida_passos.png)

### Arroz

1. Desenhe quatro círculos (`O`, segurando `Shift` para não virar um ovo) mais ou menos de 50 a 60 de tamanho, um em cima do outro, até parecer uma nuvem.
2. Selecione os quatro e aplique **Union selection**. Pelo atalho é `Ctrl + Alt + U`, e pelo painel fica no ícone de quadradinhos sobrepostos que aparece no topo quando tem mais de uma coisa selecionada.
3. Cor `#FFFAEC`, e um `Drop shadow` Y 3, blur 0, cor `#E3D7BC`.
4. Os grãos são retângulos de 3 × 9 com raio 1,5 e cor `#E8DCC1`. Faça um, duplique uns trinta e gire cada um para um lado. É terapêutico.

### Almôndega

Três formas: um círculo marrom de 28 (`#7A4027`), outro de 21 mais claro (`#985636`) puxado para cima e para a esquerda, e uma elipse pequena (`#BC7A55`) de brilho. Junte as três com `Ctrl + G`, duplique até ter quatro e jogue em cima de um molho, que é feito igual ao arroz só que vermelho (`#C42F17`).

Repare que é sempre a mesma receita: forma escura, forma clara deslocada, brilhinho. Serve para almôndega, para botão e para planeta.

### As operações booleanas

O `Union` que a gente usou tem três irmãos. Se você já fez teoria dos conjuntos, parabéns, finalmente serviu pra algo! :D

![union, subtract, intersect e exclude aplicados em dois círculos](assets/booleanas.png)

O resultado continua editável: dois cliques e você consegue mexer nos círculos originais lá dentro.

### Não quero desenhar salada

~~Poxa :(~~ Justo. Baixe os arquivos da pasta [assets/kit](assets/kit) (abra o arquivo no GitHub e clique no botão de download) e arraste os `.svg` para dentro do Figma. Eles chegam como vetores editáveis, já no tamanho certo da bandeja: `arroz`, `feijao`, `almondega`, `salada`, `laranja`, `suco` e um `pvt` para os vegetarianos.

Mas se der tente o arroz na mão! É uma boa de praticar e pegar o jeito das formas ;)

## Arrumando as camadas

Olhe para o painel da esquerda. Se tiver `Ellipse 47`, `Ellipse 48` e `Rectangle 112`, está na hora:

1. Junte cada comida em um [grupo](../glossario_conceitos/group.md) (`Ctrl + G`) com nome de gente: `arroz`, `feijao`, `almondega`...
2. Arraste cada comida para cima do seu compartimento. Ela tem que entrar **dentro** do frame `bandeja` na lista de [camadas](../glossario_conceitos/layer.md).
3. Para centralizar, selecione a comida e o compartimento e use os botões de alinhamento no topo do painel direito (`Alt + H` e `Alt + V`).

O nome da camada `almondega` vai importar **muito** na Aula 7. Guarde essa informação...

> Precisou aumentar ou diminuir uma comida? Use a tecla `K` (Scale) antes de arrastar o canto. Com a setinha normal, só a caixa muda e o raio, a sombra e o contorno ficam do tamanho antigo.

---
**Próximo passo:** a bandeja está linda, mas os códigos de cor estão espalhados por aí. Siga para a [Aula 3: Cores, Textos e Estilos](<Aula 03 - Cores Textos e Estilos.md>).
