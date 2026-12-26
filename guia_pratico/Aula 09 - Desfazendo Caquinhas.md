# Aula 9: Desfazendo Caquinhas

Voltar ao [Guia Prático](../guia_pratico)

Lá estava você, arrastando frames com a elegância de um bailarino, até que... a tela inteira virou uma tirinha de 3 pixels de largura e a almôndega foi parar em outra dimensão.

Calma. Quase tudo tem volta. Aqui estão as caquinhas mais comuns e como sair delas.

## SOCORRO! Quero voltar no tempo!!!

Se foi agora há pouco, `Ctrl + Z` até passar a vergonha.

Se foi ontem, clique na setinha ao lado do nome do arquivo e abra **Show version history**. O Figma salva versões sozinho, e você pode olhar uma antiga e restaurar. Ele também deixa você **criar uma versão com nome** antes de fazer uma mudança arriscada. É o `git commit` do designer, use sem moderação.

## SOCORRO! Meu elemento sumiu!!!

Procure ele na lista de [camadas](../glossario_conceitos/layer.md) da esquerda e verifique, nessa ordem:

1. O **olhinho** está fechado? Abra.
2. Ele está **atrás** de outra coisa? Aperte `]` para trazer para frente.
3. Ele saiu da borda de um [frame](../glossario_conceitos/frame.md) com **Clip content**? Selecione e olhe o X e o Y. Se estiver em -4000, digite 0.
4. Nem na lista está? Então foi apagado. Volte uma casa, para o item de cima.

## SOCORRO! Não consigo arrastar o elemento para onde eu quero!!!

Ele está dentro de um [Auto Layout](../glossario_conceitos/auto_layout.md), e lá dentro quem manda na posição é o Auto Layout. Você tem três saídas:

- mudar a **ordem** dele com as setas do teclado;
- ajustar gap, padding e alinhamento **do pai**;
- se ele realmente precisa ficar solto (tipo uma bolinha de notificação no canto do ícone), clicar em **Ignore auto layout**, um iconezinho na seção Position.

## SOCORRO! Não aparece a opção Fill container!!!

O pai não tem Auto Layout. Selecione o frame que está em volta e aperte `Shift + A`.

## SOCORRO! Aumentei o desenho e ele ficou todo deformado!!!

Desfaça e aperte `K` antes de aumentar. A setinha normal (`V`) muda o tamanho da caixa. A ferramenta Scale (`K`) aumenta tudo junto: raio, contorno, sombra e tamanho da fonte.

## SOCORRO! Mudei o componente mestre e uma instância não mudou!!!

Alguém mexeu naquela propriedade direto na [instância](../glossario_conceitos/instance.md), e ela virou um override. Selecione a instância, abra o menu de três pontinhos no topo do painel direito e escolha a opção de **reset**.

Se mesmo assim não mudar, veja o ícone dela na lista de camadas. Se não for um losango, ela foi desvinculada (*detach*) e virou um frame comum. Aí só trocando por uma instância nova.

## SOCORRO! Não consigo apagar uma coisa de dentro da instância!!!

Não pode mesmo, a estrutura vem do mestre. Você pode **esconder** a camada (`Ctrl + Shift + H`). Se está fazendo isso o tempo todo, o recado é que falta uma propriedade Boolean ou um [slot](../glossario_conceitos/slot.md) no [componente](../glossario_conceitos/components.md). Volte na [Aula 5](<Aula 05 - Componentes e Variantes.md>).

Existe também o `Ctrl + Alt + B`, que desvincula a instância. Ele resolve em dois segundos e te cobra com juros no dia em que o mestre mudar.

## SOCORRO! O Smart animate só dá um fade sem graça!!!

O Figma não reconheceu que as duas camadas são a mesma. Confira se o nome é **exatamente** igual e se elas estão no **mesmo nível** da hierarquia nas duas telas. A explicação completa está na [Aula 7](<Aula 07 - Protótipo.md>).

## SOCORRO! A posição Fixed está cinza e não me deixa clicar!!!

Três suspeitos:

- a tela ainda não tem **Overflow: Vertical**;
- o elemento não está **direto** dentro da tela, e sim dentro de outro frame;
- a própria tela tem Auto Layout, e aí o elemento obedece ao fluxo dela. Marque **Ignore auto layout** nele e tente de novo.

## SOCORRO! O Dev Mode está pedindo dinheiro!!!

Se você já foi aprovado no Education, provavelmente o arquivo está no lugar errado. O benefício vale para o **time** que você passou para o plano Education, e não para qualquer arquivo da conta.

1. Na tela inicial do Figma, veja se o seu time está com o plano Education. Se aparecer como gratuito, clique nele e faça o upgrade escolhendo **Education** (não cobra nada).
2. Mova o arquivo para dentro desse time.

Vale lembrar que a verificação de estudante vence depois de um ano. Se parou de funcionar do nada, é só refazer.

## SOCORRO! Abri o arquivo e as fontes estão todas estranhas!!!

Quem criou usou uma fonte que você não tem. O Figma avisa com um ícone de **A?** e deixa você escolher uma substituta. Para não causar isso nos outros, prefira fontes do Google Fonts, que já vêm no Figma para todo mundo.

## SOCORRO! Está tudo certo, mas está feio!!!

Acontece com todo mundo. Antes de jogar fora, tente nessa ordem:

1. **Alinhe.** Escolha uma margem e faça tudo encostar nela.
2. **Dê espaço.** Dobre o padding que estiver te incomodando.
3. **Tire coisa.** Uma cor a menos, um tamanho de fonte a menos.
4. **Aumente a diferença.** Se o título e o texto são quase do mesmo tamanho, nenhum dos dois manda.
5. **Durma.** Amanhã você olha e acha o problema em cinco segundos.

---
**Próximo passo:** você já sabe fazer e já sabe consertar. Falta fazer sozinho. Siga para o [Desafio Final](<Aula10 - Desafio Final.md>).
