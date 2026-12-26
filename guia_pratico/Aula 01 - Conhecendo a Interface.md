# Aula 1: Conhecendo a Interface

Voltar ao [Guia Prático](../guia_pratico)

Na aula passada criamos um arquivo com um nome maravilhoso e ficamos olhando para o nada. Agora é hora da gente descobrir o que é cada pedaço desse nadico de nada.

Fique com o Figma aberto do lado enquanto lê, se alguma coisa estiver um pouco diferente da imagem, não se assuste: o Figma adora mudar botão de lugar de tempos em tempos kkkkkkk

## O mapa da tela

![interface do Figma com cinco regiões destacadas: páginas e camadas, canvas, propriedades, ferramentas e play/share](assets/interface_mapa.png)

1. **Páginas e camadas.** Tudo que existe no seu arquivo aparece nessa lista. A gente fala dela com calma no conceito de [Layer](../glossario_conceitos/layer.md).
2. **Canvas.** A área de trabalho. Ela é praticamente infinita, então pode espalhar rascunho, print de referência ~~e tentativa frustrada à vontade~~.
3. **Propriedades.** O painel que mais muda. Sem nada selecionado ele fala da página. Com um retângulo selecionado, fala do retângulo. Se um botão sumiu daqui, quase sempre é porque selecionamos outra coisa sem querer.
4. **Ferramentas.** Onde você pega as formas, o texto e a seta de seleção.
5. **Play e Share.** O play roda o [protótipo](../glossario_conceitos/prototype.md), e o Share convida seus eachamigos para mexer junto no arquivo.

## A barra de ferramentas

![barra de ferramentas do Figma com o nome e o atalho de cada ferramenta](assets/interface_toolbar.png)

Os atalhos são de uma letra só, então vale a pena decorar pelo menos `V`, `F`, `R`, `O` e `T`. Se você se perder em alguma ferramenta estranha, aperte `V` para voltar para a setinha. Ou `Esc` até passar.

As três opções da direita mudam o modo do editor inteiro. A gente vai mexer mais no **Design**, porém falaremos do [**Dev Mode**](../glossario_conceitos/dev_mode.md) na [Aula 8](<Aula 08 - Do Figma Para o Código.md>).

> No Mac, onde estiver escrito `Ctrl` leia `Cmd`, e onde estiver `Alt` leia `Option`.

## Andando pelo canvas

Essa parte é mais aprender fazendo do que lendo, então mãos à obra! Desenhe uns três retângulos aleatórios com `R` e teste:

| Quero... | Faço... |
|---|---|
| empurrar a tela | segurar `Espaço` e arrastar |
| dar zoom | `Ctrl` + rolagem do mouse |
| ver tudo de uma vez | `Shift + 1` |
| focar no que está selecionado | `Shift + 2` |
| entrar em um [frame](../glossario_conceitos/frame.md) ou [grupo](../glossario_conceitos/group.md) | clique duplo nele |
| selecionar direto uma camada lá do fundo | `Ctrl` + clique |
| voltar do filho para o pai | `Shift + Enter` |
| duplicar arrastando | `Alt` + arrastar |

Destaque pro `Shift + 1`. Uma hora você, eu, ou até mesmo o Robert Pattinson vamos dar um zoom errado e achar que perdemos o projeto inteiro. Não perdemos ~~ainda~~, aperte `Shift + 1` e respire.

O resto dos atalhos mora no [Guia de Atalhos](../guia_atalhos_ferramentas/README.md).

## Preparando o arquivo do projeto

Apague os retângulos de teste e vamos deixar a nossa casinha arrumada:

1. Renomeie o arquivo para `BandEACH` (adeus, `algumNomeMuitoLegalToSemIdeias...`, você foi importante, estará para sempre nos nossos corações e jamais será esquecido).
2. No painel da esquerda, clique no `+` ao lado de **Pages** até ter três páginas.
3. Dê dois cliques no nome de cada uma e chame de:
   - `Telas`, onde fica o app de verdade;
   - `Componentes`, onde ficam as [peças reutilizáveis](../glossario_conceitos/components.md) (Aula 5);
   - `Rascunho`, onde vale tudo e podemos brincar a vontade.

Separar assim parece frescura com três telas, porém é boa prática, pois conforme aumentamos os números de telas (por exemplo com trinta) é o que impede alguém de apagar o botão mestre achando que era lixo.

## Antes de seguir

Confira se você consegue, sem olhar para cima:

- [ ] criar um retângulo e um círculo usando só o teclado e o mouse;
- [ ] se perder no canvas de propósito e voltar;
- [ ] duplicar uma forma sem usar `Ctrl + C`.

---
**Próximo passo:** hora de desenhamos alguma coisa. Siga para a [Aula 2: Frames e Formas](<Aula 02 - Frames e Formas.md>).
