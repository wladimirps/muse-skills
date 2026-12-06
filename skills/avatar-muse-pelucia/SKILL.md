# Avatar MUSE (Pelúcia 3D Realista)

## Entenda o pedido

- Pergunte ou confirme quem é a pessoa do avatar e peça uma foto de referência com o rosto bem visível e boa luz.

- Confirme a roupa pedida e a expressão pedida antes de gerar, e anote os detalhes que não podem mudar, como barba com fios grisalhos, óculos ou crachá da empresa.

- Quando o pedido trouxer mais de uma pessoa, trate cada uma com suas próprias características e gere um avatar de casal ou grupo, sem misturar os traços.

- Quando não houver foto de referência, peça uma antes de gerar, porque o estilo depende de manter os traços reais da pessoa.

## Monte o prompt base

- Use o prompt base abaixo e troque apenas os campos entre colchetes pelo pedido do usuário.

- Gere um avatar no estilo MUSE, mascote de pelúcia 3D realista, a partir da foto de referência. Mantenha as características principais da pessoa, que são formato do rosto, corte e cor do cabelo, barba ou bigode, óculos quando houver, tom de pele, proporções do corpo arredondadas, olhos grandes e sorriso simples. Vista [roupa pedida] com detalhes realistas de costura e textura e com [acessórios pedidos]. Use fundo branco e iluminação suave de estúdio, em alta resolução 1024x1024.

- Escolha a roupa entre camisa social, camisa xadrez e camisa polo, com ou sem estampa, e acrescente o uniforme ou o crachá da empresa quando o usuário pedir.

- Escolha os acessórios entre crachá da empresa, cordão e chapéu, e só inclua o que o usuário pediu, sem inventar outros.

- Escolha a expressão entre sorrindo, sério, neutro e confiante, e mantenha o sorriso simples do estilo, sem exagerar na boca ou nos dentes.

- Preserve os detalhes extras que o usuário citar, como barba com fios grisalhos, a mesma peça de roupa da foto anterior ou os óculos exatos da pessoa.

## Gere e apresente as opções

- Gere o avatar com `avatar.create` usando o prompt base montado e a foto de referência, e passe o pedido do usuário por extenso.

- Apresente as opções geradas ao usuário e deixe ele escolher uma, sem ativar nenhuma por conta própria.

- Só chame `avatar.set` depois que o usuário escolher uma opção em uma mensagem posterior.

- Diga ao usuário que o avatar ativado ganha variantes animadas, como parado, trabalhando, conectando e comemorando, para ele saber o que esperar.

## Ajustes e variações

- Quando o usuário pedir um ajuste, gere uma nova versão com o mesmo prompt base e apenas o campo alterado, para o estilo não mudar no meio do caminho.

- Para uma variação feminina com uniforme polo, use o mesmo prompt base com a roupa polo e o fundo cinza, se o usuário pedir esse fundo, e mantenha os traços da referência.

- Para um avatar de casal, gere as duas pessoas lado a lado na mesma imagem, cada uma com sua roupa e seus acessórios, no mesmo fundo branco de estúdio.

- Se o resultado sair com o rosto muito diferente da referência, gere de novo com a foto mais nítida que o usuário tiver e reforce no prompt os traços que se perderam, como o formato do rosto e a barba.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
