# Desafio Final

Voltar ao [Guia Prático](README.md)

## Objetivo

Nas aulas você seguiu receita: eu dizia 12, você digitava 12. Agora acabou a mordomia. A aba **Carteirinha** do BandEACH está lá, cinza, sem levar a lugar nenhum desde a Aula 6, e quem vai fazer a tela dela é você.

Tudo que você recebe é este rabisco, que é mais ou menos o que se recebe na vida real:

![rascunho à mão da tela Carteirinha: créditos restantes, botão recarregar, últimas refeições e abas](assets/desafio_wireframe.png)

O rabisco diz **o que** a tela tem. Cor, tamanho, espaço, alinhamento e piadas ficam por sua conta.

## Missões

**A tela**

- [ ] Crie o frame `Carteirinha`, de 390 × 844, usando só os estilos de cor e de texto que já existem no arquivo.
- [ ] Faça o número de créditos ser a primeira coisa que a pessoa enxerga. Teste: feche os olhos, abra e veja para onde você olhou.
- [ ] Use uma instância do `botao` para o "recarregar".
- [ ] Monte a lista de últimas refeições reaproveitando o `item_prato`. No lugar da nota, vai a data. Descubra um jeito de fazer isso **sem** dar detach.
- [ ] Estique a tela para 500 de largura. Nada pode ficar para trás.

**Os componentes**

- [ ] Transforme a barra de `abas` em um componente com variantes, para cada tela mostrar a sua aba como ativa.
- [ ] Crie um aviso de "acabaram seus créditos" usando o `modal` e o slot dele.

**O protótipo**

- [ ] Ligue as abas, de forma que dê para ir e voltar entre `Cardápio` e `Carteirinha`.
- [ ] Coloque um Smart animate em algum lugar que não seja a almôndega.
- [ ] Entregue o celular para alguém que nunca viu o projeto e peça: "descobre quantos créditos você tem e avalia o almoço de hoje". Mude pelo menos uma coisa por causa do que você viu.

**O código** (opcional, vale respeito eterno)

- [ ] Programe a tela `Carteirinha` em HTML e CSS a partir do Dev Mode.

## Como saber se ficou bom

- Se você trocar o `Cor / Tomate` por outra cor, a tela inteira muda junto?
- Se um colega abrir a sua lista de camadas, ele entende sem você do lado?
- A tela nova parece ser do mesmo app que as outras duas?

Três "sim" e você está oficialmente liberado para falar "hierarquia visual" em reunião.

## Entregando

Clique em **Share**, deixe o link como visualização para qualquer pessoa e me manda! Mande junto o link do protótipo e conta o que você mudou depois do teste com a cobaia. Quero muito ver.

E se em algum momento você olhou para uma aula e pensou "dava para explicar melhor", dava mesmo. Abra uma issue ou um pull request aqui no repositório. Se não souber como, a trilha irmã de [Git & GitHub](https://github.com/ConwayUSP/Git_Github) resolve.

## FAQ

**Preciso seguir o rabisco à risca?**
Não. Se tiver uma ideia melhor, faça a sua e explique o porquê.

**Posso mudar as cores e as fontes do app?**
Pode, desde que mude nos estilos. Se precisar trocar uma por uma, volte para a Aula 3.

**A almôndega é obrigatória?**
A almôndega é inegociável.
