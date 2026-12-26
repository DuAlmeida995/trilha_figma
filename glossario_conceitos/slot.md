# `Slot`

Voltar ao [Glossário de Conceitos](README.md)

## O que é?

Um **Slot** é um espaço livre dentro de um Componente.
É como uma caixinha que o Componente Mestre deixa aberta: em cada Instância, você coloca lá dentro o que quiser (texto, imagem, outros componentes), sem quebrar o vínculo com o Mestre.

Para desenvolvedores, é o `children` do React.

Exemplo:

O mesmo componente `modal`, com o slot vazio e depois com dois conteúdos diferentes.

![](../guia_pratico/assets/slot_modal.png)

## Como funciona?

**No Componente Mestre:**

1. Crie um Frame dentro do componente, no lugar onde o conteúdo vai mudar. De preferência com Auto Layout, para o conteúdo se organizar sozinho.
2. Clique nele com o botão direito e escolha **Convert to slot** (`Ctrl + Shift + S` no Windows, `Cmd + Shift + S` no Mac).
3. Dê um nome claro para o slot, tipo `miolo`.

**Na Instância:**

Coloque o que quiser dentro do slot. O resto continua seguindo o Mestre: se você mudar a cor do Modal lá, todas as instâncias mudam junto, e cada uma mantém o seu miolo.

**Vale saber:**

- O slot só existe dentro de um componente, e o componente inteiro não pode ser um slot. Tem que ser uma camada de dentro.
- Dá para indicar **preferred instances**, que são os componentes sugeridos para aquele slot. É só uma sugestão, ninguém fica impedido de colocar outra coisa.

## Por que usar?

O Slot evita a Não-Muito-Legal-Mas-Bem-Conhecida **"Explosão de Variantes"**.

Imagine que você tem um Modal (aquela janelinha de pop-up). O cabeçalho e o rodapé são sempre iguais, mas o conteúdo do meio muda muito. Sem slots, você teria que criar uma variante `Modal / Com Formulário`, outra `Modal / Com Imagem`, outra `Modal / Com Aviso`.

Com um Slot, você cria apenas **um** componente de Modal, e quem for desenhar a tela coloca no meio o que precisar.

## E o jeito antigo?

Os slots nativos chegaram em 2026. Antes disso, o pessoal improvisava, e você ainda vai encontrar isso em projetos mais velhos:

1. Criava um componente genérico chamado `Slot` ou `Placeholder`, geralmente um quadrado tracejado.
2. Colocava uma Instância dele dentro do Componente Mestre.
3. Criava uma propriedade do tipo **Instance swap** apontando para ela.
4. Na tela final, trocava o quadrado tracejado por outro componente.

Funciona, mas só dá para trocar por **um componente pronto**. Se o conteúdo era único daquela tela, você tinha que criar um componente só para ele. No slot nativo, você joga as camadas direto lá dentro.

O Instance swap continua ótimo para trocar uma peça por outra do mesmo tipo, como o ícone de um botão.

## Palavras chaves

`slot`, `convert to slot`, `placeholder`, `instance swap`, `children`
