# Aula 8: Do Figma para o Código

Voltar ao [Guia Prático](../guia_pratico)

Uma hora alguém vai ter que programar isso, e em projeto da EACH esse alguém costuma ser você mesmokkkkkkkk. Nessa aula a gente pega o `item_prato` e transforma em HTML e CSS.

Aperte `Shift + D` para entrar no [Dev Mode](../glossario_conceitos/dev_mode.md).

> Está sem a conta Education? O Dev Mode é pago, mas dá para acompanhar pelo modo Design: as medidas aparecem com `Alt`, as propriedades ficam no painel direito e a exportação funciona igual.

## Medindo as coisas

Clique em um elemento e passe o mouse nos vizinhos. As distâncias aparecem na hora:

![item do cardápio com as distâncias de 8 e 12 pixels marcadas em volta da foto](assets/medidas.png)

Mas repare que, como a gente usou [Auto Layout](../glossario_conceitos/auto_layout.md), você nem precisa medir. Está tudo escrito no painel: gap 12, padding 8 e 16. É por isso que todo dev que recebe um Figma sem Auto Layout chora um pouquinho.

## O dicionário

Quase tudo que você configurou nas aulas anteriores tem tradução direta:

| No Figma | No CSS |
|---|---|
| Auto Layout horizontal | `display: flex` |
| Auto Layout vertical | `display: flex; flex-direction: column` |
| Gap | `gap` |
| Gap Auto | `justify-content: space-between` |
| Padding | `padding` |
| Fill container, na direção do fluxo | `flex: 1` |
| Fill container, na outra direção | `align-self: stretch` |
| Hug contents | não escrever `width` nem `height` |
| Fixed | `width: 342px` |
| Corner radius | `border-radius` |
| Drop shadow Y 6, blur 0 | `box-shadow: 0 6px 0 #93A7B5` |
| Inner shadow | `box-shadow: inset ...` |
| Clip content | `overflow: hidden` |
| [Estilo](../glossario_conceitos/styles.md) de cor | variável, tipo `var(--cor-tomate)` |
| [Componente](../glossario_conceitos/components.md) | componente do seu framework |
| [Variante](../glossario_conceitos/variant.md) e propriedade | props |

## Escrevendo o item

O painel do Dev Mode gera um trecho de código para o que estiver selecionado. Ele é ótimo para copiar valores, mas ainda precisa de um cérebro humano: o Figma não sabe que aquilo é um `article`, nem quais classes você usa no projeto.

O HTML segue a lista de [camadas](../glossario_conceitos/layer.md):

```html
<article class="item-prato">
  <img class="foto" src="pvt.svg" alt="">
  <div class="meio">
    <h3 class="nome">PVT à bolonhesa</h3>
    <span class="tag">Vegetariano</span>
  </div>
  <span class="nota"><img src="estrela.svg" alt="Nota"> 3,1</span>
</article>
```

E o CSS segue as tabelas da [Aula 4](<Aula 04 - Auto Layout.md>):

```css
:root {
  --cor-feijao: #2B1B17;
  --cor-prato: #FFFFFF;
}

* { box-sizing: border-box; }

.item-prato {
  display: flex;
  align-items: center;
  gap: 12px;
  width: 342px;
  padding: 8px 16px 8px 8px;
  border-radius: 16px;
  background: var(--cor-prato);
  color: var(--cor-feijao);
}

.foto {
  width: 56px;
  height: 56px;
  border-radius: 12px;
}

.meio {
  flex: 1; /* olha o Fill container aqui */
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
}

.nome {
  margin: 0;
  font: 700 16px/20px Archivo, sans-serif;
}

.tag {
  padding: 2px 8px;
  border-radius: 6px;
  background: #DDF0E3;
  color: #1F6B42;
  font: 600 13px/16px Archivo, sans-serif;
}

.nota {
  display: flex;
  align-items: center;
  gap: 4px;
  font: 700 16px/20px Archivo, sans-serif;
}
```

Para a fonte funcionar no navegador, pegue o link da **Archivo** no [Google Fonts](https://fonts.google.com/specimen/Archivo) e coloque no `<head>`.

Resultado:

![à esquerda o desenho do item, à direita o mesmo item renderizado pelo navegador, idênticos](assets/figma_vs_navegador.png)

Compare as camadas do Figma com as tags do HTML. É a mesma árvore, com os mesmos nomes, quem organiza bem o arquivo já poupa muito dor de cabeça.

## Exportando os desenhos

Selecione a camada, vá em **Export** no painel direito e clique no `+`:

| O que é | Formato | Por quê |
|---|---|---|
| ícone, logo, ilustração chapada (nossas comidas) | **SVG** | é vetor, não perde qualidade em tamanho nenhum e pesa pouco |
| foto | **JPG** | pesa menos que PNG |
| imagem com transparência que não dá em vetor | **PNG** em 2x | o 2x é para não ficar borrada em tela de celular |

O nome do arquivo exportado é o nome da camada. Mais um motivo para não deixar `Group 47` por aí, a não ser que você goste de `<img src="Group 47.svg">`.

## Se outra pessoa for programar

- Marque as telas prontas como **Ready for dev**. Quem está programando para de perguntar "essa já é a final?".
- Mostre os estados que não aparecem na tela bonita: e se a lista vier vazia? E se o nome do prato tiver duas linhas? E se a internet cair no meio?
- Mande o link do [protótipo](../glossario_conceitos/prototype.md) junto. Nenhuma tela parada explica que a almôndega voa.

---
**Próximo passo:** em algum momento dessa trilha alguma coisa deu errado aí, tenho certeza ~~aqui deu bastante~~. Siga para a [Aula 9: Desfazendo Caquinhas](<Aula 09 - Desfazendo Caquinhas.md>).
