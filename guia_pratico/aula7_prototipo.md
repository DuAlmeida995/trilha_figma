# Aula 7: Dando Vida, o Protótipo

Voltar ao [Guia Prático](README.md)

![as três telas ligadas por linhas azuis: almôndega para Prato, botão avaliar para Avaliação](assets/fluxo.png)

Troque a aba **Design** por **Prototype** no painel direito e bora.

## Primeiro, a rolagem

A tela `Cardápio` tem mais conteúdo do que cabe, lembra?

1. Selecione o frame `Cardápio`. Em **Scroll behavior**, coloque **Overflow** em **Vertical**.
2. Selecione as `abas`. No mesmo lugar, coloque **Position** em **Fixed**.

Sem o segundo passo, a barra de abas sobe junto com a lista e some, o que derrota um pouco o propósito dela.

## As ligações

Selecione o elemento da primeira coluna, puxe a bolinha azul que aparece na borda até o destino e configure:

| De | Gatilho | Ação | Para | Animação |
|---|---|---|---|---|
| `almondega`, no Cardápio | On tap | Navigate to | `Prato` | Smart animate, Ease out, 500 ms |
| `voltar`, no Prato | On tap | Back | | |
| `botao`, no Prato | On tap | Open overlay | `Avaliação` | Move in, de baixo para cima, 300 ms |
| `Enviar avaliação` | On tap | Navigate to | `Cardápio` | Dissolve, 300 ms |
| `Agora não` | On tap | Close overlay | | |

(O `On tap` pode aparecer como `On click`. É a mesma coisa, um é dedo e o outro é mouse.)

Se quiser caprichar, ligue também o primeiro item da lista ao `Prato`. Muita gente vai clicar nele e não na almôndega.

### O overlay

O `Open overlay` coloca um frame por cima do outro, sem sair da tela. Ao escolher ele, aparecem opções extras:

- **Position:** Centered;
- **Close when clicking outside:** ligado, porque todo mundo tenta fechar pop-up clicando fora;
- **Add background behind overlay:** ligado, preto a 55%.

## O truque da almôndega

Dê play e toque na almôndega. Se tudo deu certo, ela sai da bandeja, cresce e pousa no prato. Se não deu, continue lendo.

![a mesma camada almondega em duas telas, com o Figma preenchendo o movimento entre elas](assets/smart_animate.png)

O nome disso é **Smart animate**. O Figma compara as duas telas, procura camadas que sejam "a mesma coisa" e anima a diferença entre elas (posição, tamanho, rotação, opacidade e cor). O que não tem par só aparece ou desaparece aos poucos.

E como ele sabe que é a mesma coisa? Por dois critérios:

1. **O nome é igual.** `almondega` e `Almondega 2` são duas desconhecidas.
2. **O lugar na hierarquia é igual.** Se de um lado ela está dentro de `bandeja` e do outro está solta na tela, não casa.

É por isso que na aula passada a almôndega fugiu da bandeja. Nas duas telas ela é filha direta do frame. Se a sua só está dando um fade sem graça, é um desses dois.

> Com a aba Prototype aberta, passe o mouse sobre a camada: o Figma destaca o par dela na outra tela. Se nada acender, ele não encontrou.

O Smart animate **não** funciona junto com `Open overlay`. Por isso o pop-up usa um `Move in` comum.

## Estrelas que acendem

Até aqui as estrelas do pop-up são só enfeite. Vamos usar um componente interativo, que é uma variante que troca para outra sozinha.

1. Na página `Componentes`, pegue as cinco `estrela` com gap Auto e transforme em um componente `avaliacao`.
2. Crie variantes até ter seis, com a propriedade `nota` valendo `0`, `1`, `2`, `3`, `4` e `5`. Em cada uma, ligue a quantidade certa de estrelas cheias.
3. Na aba **Prototype**, vá na variante `nota = 0`. Puxe a bolinha da **primeira estrela** até a variante `nota = 1`, a da segunda até `nota = 2` e assim por diante.
4. Em todas, a ação é **Change to** e o gatilho é On tap. Ela só aparece entre variantes do mesmo componente.
5. Volte na tela `Avaliação` e troque as estrelas soltas por uma instância do `avaliacao` com `nota = 0`.

Fazendo só isso, a pessoa consegue dar uma nota, mas não mudar de ideia. Para permitir, repita as ligações saindo das outras variantes também. São 25 fiozinhos no total e a tela vira literalmente um prato de macarrão, mas funciona.

## Dando play

1. Selecione o `Cardápio` e, em **Flow starting point**, clique no `+`. Isso diz ao Figma onde o protótipo começa.
2. Clique no play lá em cima (ou `Shift + Espaço` para ver uma prévia sem sair do editor).

Compare com o meu:

![protótipo do BandEACH em uso](assets/prototipo.gif)

**No celular:** instale o aplicativo do Figma, entre com a mesma conta e abra o arquivo por lá. É outra experiência. Botão que parecia enorme no monitor fica minúsculo no dedão, e é melhor descobrir isso agora do que depois de programar.

**Para mandar para alguém:** no modo de apresentação, clique em **Share prototype** e copie o link. A pessoa não precisa saber usar o Figma.

## Teste com um humano

Falta a parte que quase todo mundo pula. Entregue o celular para alguém que nunca viu o projeto, fale só "avalia a almôndega de hoje" e **fique quieto**. Não aponte, não explique, não faça careta.

Onde a pessoa hesitar ou clicar errado, a culpa é do layout, não dela. Anote, arrume e chame outra pessoa.

---
**Próximo passo:** agora que está decidido como o app funciona, dá para começar a programar. Siga para a [Aula 8: Do Figma para o Código](aula8_do_figma_para_o_codigo.md).
