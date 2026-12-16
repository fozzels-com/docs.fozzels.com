---
id: '103000400446'
title: '4.5.1. Guia do Usuário: Fluxo de Imagem Automatizado'
sidebar_position: 14
slug: /content-creation-flows/user-guide-automated-image-flow
description: >-
  Crie imagens de produto com IA para muitos produtos de uma só vez. Configure
  um Image Flow em seis etapas, teste em produtos reais, inicie o Flow e revise
  cada imagem antes de ela ir para a sua loja.
---

O **Image Flow** cria imagens de produto com IA para muitos produtos de uma só vez. Você configura um Flow uma única vez e testa o Flow em alguns produtos reais. Depois, o Fozzels processa a sua seleção completa. Os produtos novos que atenderem às suas condições mais tarde também entram.

Você configura um novo Image Flow em um assistente com seis etapas:

1. **Loja**: integração, site e visualização da loja
2. **Que tipo de imagem?**: tipo de imagem, modelo de IA e fundo
3. **Produtos**: seleção, presets e fotos do produto
4. **Enriquecer a imagem**: estilo, mais imagens, regras e prompt
5. **Testar**: teste o Flow em produtos reais
6. **Lançar**: revise e lance o Flow

O painel à esquerda mostra todas as etapas. Assim, você sempre sabe onde está e o que vem depois.

:::note
Nada vai para a sua loja sem a sua aprovação. Cada imagem espera primeiro o seu OK.
:::

## Etapa 1. Loja

Vá para **Fluxos de Imagem** e clique em **Novo fluxo de Imagem**. O assistente abre.

Na primeira etapa, você escolhe para onde vão as imagens. Tudo o que você configurar depois vale para essa combinação.

1. Selecione a **Integração**: a sua loja ou o seu PIM.
2. Selecione o **Site**. Este campo fica disponível depois que você seleciona uma integração.
3. Selecione a **Visualização da loja** (idioma). Este campo fica disponível depois que você seleciona um site.

![Etapa 1, Loja: os campos Integração, Site e Visualização da loja](/img/kb/content-creation-flows/user-guide-automated-image-flow/01-store.jpg)

Uma barra de confirmação mostra a sua seleção e o número de produtos dessa visualização da loja. Por exemplo: *Fozzels test website › Netherlands › fr · 16 produtos*.

![Etapa 1, Loja: a barra de confirmação com a visualização da loja selecionada e o número de produtos](/img/kb/content-creation-flows/user-guide-automated-image-flow/02-store-selected.jpg)

Clique em **Próximo: que tipo de imagem?** para continuar. O botão só fica ativo quando você já selecionou a integração, o site e a visualização da loja.

:::note
A sua loja não está na lista? Conecte a loja primeiro em **Integrações** e abra o assistente de novo.
:::

## Etapa 2. Que tipo de imagem?

Nesta etapa, você decide o que o Fozzels cria: o tipo de imagem, o modelo de IA, o tamanho e o fundo. No topo, você vê a visualização da loja da etapa 1 e o número de produtos dela.

:::tip
Use um perfil da marca para economizar tempo. Clique em **Carregar perfil da marca** para preencher o modelo, o tamanho, o fundo, os presets, o estilo e as regras com um perfil salvo. Clique em **Salvar como perfil da marca** para guardar as configurações atuais para os seus próximos Flows.
:::

### Escolha o tipo de imagem

Cada cartão mostra um exemplo de antes e depois. A sua escolha define quais blocos você vê na etapa 4 e qual tamanho o Fozzels sugere.

- **Trocar o fundo**: o produto continua igual. Só o fundo muda.
- **Packshot**: uma imagem limpa do produto, bem de frente, em um fundo liso.
- **Lifestyle ou clima**: o produto em um cenário que combina com a sua marca.
- **Packshot para modelo de IA**: de um flat lay, ghost mannequin ou packshot para um modelo que veste o produto.
- **Detalhe ou close**: aproximado no tecido, no fecho, no logo ou no acabamento.
- **Variante de cor**: a mesma imagem em outra cor dos atributos do seu produto.
- **Redes sociais ou banner**: uma imagem vertical ou larga com espaço para texto.
- **Outro**: descreva você mesmo o que quer ou use uma foto de exemplo na etapa 4.

![Etapa 2: os cartões com os tipos de imagem](/img/kb/content-creation-flows/user-guide-automated-image-flow/03-kinds-of-image.jpg)

### Escolha o modelo de IA

O modelo define o nível de detalhe, a precisão das cores e o preço por imagem. O Fozzels já selecionou a opção recomendada. Você pode trocar o modelo depois, sem configurar o seu Flow de novo.

- **Rápido e acessível**: bom para fundos e packshots em grandes volumes.
- **Padrão** (recomendado): confiável para imagens de lifestyle e de clima. Mantém logos e etiquetas intactos.
- **Qualidade máxima**: para imagens de destaque, provador virtual e close-ups em que cada detalhe conta. Até 4K.
- **Sua escolha**: selecione você mesmo um provedor (OpenAI, xAI, Alibaba Cloud ou Google Gemini) e um dos modelos dele.

Cada cartão mostra o modelo, a qualidade e a velocidade, o preço e quantas imagens de referência o modelo aceita.

![Etapa 2: os cartões dos modelos de IA e a lista de provedores](/img/kb/content-creation-flows/user-guide-automated-image-flow/04-ai-model.jpg)

### Escolha o tamanho

Em **Onde você vai usar a imagem?**, selecione **Página do produto**, **Página do produto, retrato**, **Redes sociais**, **Banner** ou **Outro**. O Fozzels então define uma proporção e uma resolução adequadas.

Você também pode selecionar esses valores:

- **Proporção**: formatos quadrados, horizontais ou verticais, como 1:1, 4:3, 16:9 ou 3:4.
- **Resolução**: por exemplo, 1K ou 2K.

Os formatos e as resoluções disponíveis dependem do modelo de IA. A **Pré-visualização** à direita mostra o formato, a resolução em pixels e o tamanho estimado do arquivo.

### Escolha o fundo

Ative **Qual fundo?** para dar a mesma cor de fundo a todas as imagens.

- Selecione uma cor padrão, como Branco puro, Cinza claro ou Creme, ou selecione um fundo transparente.
- Para usar a sua própria cor, clique no seletor de cores.
- Para adicionar uma sombra suave, marque **Manter uma sombra suave embaixo do produto**.

Quando o fundo está desativado, o tipo de imagem e a cena que você escolhe depois definem o fundo.

![Etapa 2: tamanho, fundo e nome do Flow](/img/kb/content-creation-flows/user-guide-automated-image-flow/05-size-background-and-flow-name.jpg)

### Dê um nome ao seu Flow

O Fozzels sugere um nome com base nas suas escolhas, por exemplo *My Packshot · Main Website · en_US*. Mude para um nome que você reconheça na sua visão geral. Para voltar ao nome sugerido, clique em **Restaurar sugestão**.

Clique em **Próximo: escolha os produtos** para continuar. Clique em **Voltar** para voltar à etapa 1.

## Etapa 3. Produtos

Nesta etapa, você escolhe quais produtos recebem imagens novas, quais presets a IA usa e com quais fotos do produto ela trabalha.

### Para quais produtos?

Se você não adicionar condições, o Flow inclui todos os produtos da visualização da loja. Adicione condições para diminuir a seleção. Por exemplo, selecione uma categoria, uma marca, uma lista de SKUs ou só produtos com um campo vazio.

- **Adicionar condição**: escolha um campo, um operador (por exemplo, *é um de*) e um valor.
- **Adicionar grupo de condições**: combine várias condições em um grupo.
- **Conjunto de filtros**: use um conjunto de condições salvo.
- **Todas as condições / Qualquer condição**: inclua um produto se ele atender a todas as condições ou a pelo menos uma delas.

Abaixo das condições, você vê quantos produtos atendem a elas. Por exemplo: *Um produto participa se atender a todas as condições. 1 produto atende*.

![Etapa 3: as condições e o bloco Ver produtos](/img/kb/content-creation-flows/user-guide-automated-image-flow/06-conditions-and-browse-products.jpg)

### Ver produtos (opcional)

**Ver produtos** mostra os produtos que atendem às suas condições. Aqui você pode fazer o seguinte:

- **Buscar** um produto pelo nome.
- **Marcar produtos** para deixar esses produtos de fora ou para usar só os produtos marcados.
- **Selecionar outra foto original para um produto.**

Para selecionar outra foto original:

1. Clique na foto do produto. A janela **Selecionar imagem** mostra todas as fotos desse produto.
2. Selecione as fotos que a IA deve usar.
3. Clique em **Salvar**.

A janela também mostra quantas fotos por produto o modelo de IA aceita. Por exemplo: *O modelo do fluxo aceita até 5 fotos por produto junto com os presets*. Esse limite depende do modelo de IA que você escolheu na etapa 2.

![A janela Selecionar imagem com todas as fotos de um produto](/img/kb/content-creation-flows/user-guide-automated-image-flow/07-select-image-per-product.png)

:::tip
Selecione fotos por produto quando só alguns produtos precisam de outra foto. Para muitos produtos de uma só vez, use **Quais fotos do produto a IA usa?** abaixo.
:::

### Cena e modelo (dos seus presets)

Os presets mantêm as suas imagens consistentes em todos os produtos. Clique em **Adicionar preset** e escolha o tipo de preset:

- **Modelo**: uma pessoa que veste ou segura o produto.
- **Cena**: um cenário ou um fundo.
- **Produto**: outro produto para mostrar ao lado do seu.
- **Imagem**: uma imagem da sua biblioteca de mídia, por exemplo o seu logo.
- **Mídia gerada**: uma imagem que você já criou com o Fozzels.

![O menu Adicionar preset com os tipos de preset](/img/kb/content-creation-flows/user-guide-automated-image-flow/08-add-preset.png)

Selecione um preset salvo na sua biblioteca ou crie um novo:

1. Digite um **Nome**.
2. Selecione o **Tipo**: o que a imagem mostra, por exemplo um modelo, um fundo ou uma foto do produto.
3. Envie o arquivo em **Mídia**.
4. Clique em **Salvar**.

![A janela Nova imagem com os campos Nome, Tipo e Mídia](/img/kb/content-creation-flows/user-guide-automated-image-flow/09-new-image-preset.png)

### Quais fotos do produto a IA usa?

A IA sempre usa a **foto principal**. Para dar mais detalhes à IA, adicione mais fotos da galeria do produto. Clique em **Foto 2**, **Foto 3** e assim por diante. Uma foto selecionada tem uma marca azul. Clique na foto de novo para tirar a foto da seleção.

A sua escolha vale para **todos os produtos do Flow**. Abaixo de cada posição, você vê quantos produtos têm uma foto ali, por exemplo *1 de 1 têm esta*. Se um produto não tem foto nessa posição, o Fozzels usa as outras fotos selecionadas dele.

![As fotos do produto que a IA usa, com as fotos 2, 5 e 6 selecionadas](/img/kb/content-creation-flows/user-guide-automated-image-flow/10-product-photos-the-ai-uses.png)

**Exemplo:** o seu Flow tem 100 produtos, e todas as galerias têm a mesma ordem. A foto 2 é sempre a vista de frente, a foto 3 é a vista de costas e a foto 4 é um close-up. Selecione essas posições uma única vez, e a IA usa as mesmas vistas para os 100 produtos.

:::note
Cada modelo de IA tem o seu próprio número máximo de fotos por produto. Os seus presets contam para esse máximo. Se um produto tem fotos selecionadas demais, o Fozzels mostra um aviso e deixa as últimas de fora.
:::

Clique em **Próximo: enriquecer a imagem** para continuar.

## Etapa 4. Enriquecer a imagem

O Fozzels agora sabe que tipo de imagem você quer e quais fotos do produto usar. Nesta etapa, você monta o seu prompt com blocos. Você diz para a IA o que ela deve manter, como a imagem fica e se você quer mais imagens na mesma execução.

Cada bloco tem um botão para ativar e desativar. Ative um bloco para adicionar o bloco ao prompt. Desative para deixar o bloco de fora. Todos os blocos são opcionais.

### O que precisa estar certo

O produto em si sempre vem da foto original. Aqui você escolhe o que mais a IA precisa acertar.

#### Atributos que a imagem precisa seguir

A IA recebe estes campos do produto como fatos. Assim, a cor, o material e o caimento correspondem ao que você vende. Cada produto tem os seus próprios valores.

- O Fozzels sugere campos para este Flow, por exemplo **Product Name**, **Categories** ou **Pattern**.
- Para remover um campo que não é relevante para a imagem, clique em **×**. Um prompt só com campos relevantes é mais claro para a IA.
- Para adicionar outros campos do produto, clique em **Adicionar campos**.
- A porcentagem em cada campo mostra quantos dos produtos selecionados têm um valor nesse campo.
- A linha colorida mostra o mesmo: azul é preenchido, amarelo é preenchido em parte e cinza é vazio. O Fozzels ignora um campo vazio para esse produto.

#### Detalhes que precisam ser iguais

Marque os detalhes que a IA deve copiar exatamente da foto original: a mesma forma, o mesmo lugar, o mesmo tamanho e o mesmo texto. As sugestões são **Logotipo**, **Etiqueta**, **Estampa ou padrão**, **Zíper e botões** e **Costuras e pespontos**.

![Etapa 4: os blocos de O que precisa estar certo, com atributos e detalhes](/img/kb/content-creation-flows/user-guide-automated-image-flow/11-what-must-be-right.jpg)

Para adicionar um detalhe que não está na lista:

1. Clique em **Adicionar** abaixo das sugestões.
2. Descreva o detalhe, por exemplo *bordado no peito*.
3. Clique em **Adicionar**.

![A janela Adicione seu próprio detalhe](/img/kb/content-creation-flows/user-guide-automated-image-flow/12-add-your-own-detail.png)

### Como a imagem fica

Estes blocos definem o estilo e a composição. O Fozzels lembra o que você define aqui para os seus próximos Flows.

#### Estilo da sua marca

Este bloco define a luz, as cores e o clima. Escolha um estilo pronto: **Quente e natural**, **Limpo e luminoso**, **Escuro e marcante**, **Pastel suave** ou **Editorial**. Você também pode descrever o estilo com as suas palavras, por exemplo *luz suave da manhã, verdes discretos*. Defina o estilo uma única vez, e os seus próximos Flows começam com ele.

#### Posição e espaço ao redor do produto

Este bloco define onde o produto fica na imagem. Sem este bloco, a IA decide.

- **Centralizado, com espaço ao redor**
- **Preenche o quadro**
- **À esquerda, espaço à direita para texto**
- **Hero: ângulo baixo, grande**

Ative **Espaço exato ao redor do produto** para dar a mesma margem de todos os lados a cada imagem:

- **5%**: pouco espaço branco. O produto preenche a imagem. Bom para produtos pequenos.
- **10%**: uma margem equilibrada. Bom para a maioria das lojas.
- **15%**: mais ar ao redor do produto. Bom para produtos com muitos detalhes.
- **20%**: muito espaço branco. Bom para lojas de lifestyle e para produtos com formatos muito diferentes.

**Por que isso importa:** a IA faz cada imagem um pouco diferente. O Fozzels mede cada imagem depois. Assim, a vista de frente, a vista de costas e todos os produtos têm o mesmo tamanho na sua loja.

:::note
- O Fozzels cobra o espaço exato como um redimensionamento.
- O espaço exato só funciona com uma cor de fundo lisa da etapa 2. Um fundo em degradê não tem uma cor única para medir.
:::

![Os blocos de Como a imagem fica, com estilo da marca, posição e espaço exato](/img/kb/content-creation-flows/user-guide-automated-image-flow/13-what-the-image-looks-like.jpg)

### Mais imagens na mesma execução

Por padrão, um Flow cria **uma imagem por produto**. Com estes blocos, ele cria mais: outros ângulos ou poses e outros fundos.

:::warning
Confira o número de imagens antes de continuar. Cada ângulo, pose ou cena extra é uma **imagem separada**, e o Fozzels cobra cada uma. **Não é uma colagem** de várias vistas em uma só imagem. Você também revisa e aprova cada imagem separadamente.
:::

#### Ângulos e poses

Mostre o mesmo produto em mais ângulos, ou o mesmo modelo com a mesma roupa em mais poses:

- **Frente**: a imagem base
- **Costas**: funciona também sem uma foto de costas
- **Lateral**: perfil, esquerda ou direita
- **Três quartos**: frente e lateral ao mesmo tempo
- **De cima**: vista de cima, mostra a forma
- **Detalhe em close**: logo, fechamento, tecido
- **Aberto ou desdobrado**: quando possível
- **Posto na horizontal**: flat lay sobre uma superfície
- **Andando**: um modelo em movimento
- **Sentado**: um modelo sentado

**A ordem das imagens é fixa.** O Fozzels cria as imagens e coloca as imagens na sua loja na ordem dos blocos, de Frente a Sentado. A ordem em que você marca os blocos não importa. O primeiro bloco marcado na lista é a imagem base. Cada outro bloco marcado é uma imagem extra no mesmo estilo. Os seus próprios ângulos e poses vêm depois desses blocos.

![Os blocos de Ângulos e poses](/img/kb/content-creation-flows/user-guide-automated-image-flow/14-angles-and-poses.png)

:::note
Se nenhuma foto original mostra as costas, a IA deduz as costas a partir da frente e dos dados do produto. Confira essas imagens com atenção no teste.
:::

Para adicionar o seu próprio ângulo ou a sua própria pose:

1. Clique em **Adicione seu próprio ângulo ou pose**.
2. Digite um **Nome**: um texto curto para o bloco, com até 60 caracteres.
3. Digite uma **Descrição para a IA**, com até 200 caracteres. Descreva a pose, o ângulo da câmera e o cenário. Por exemplo: *o modelo encostado em uma parede, olhando por cima do ombro*.
4. Clique em **Adicionar**.

O seu próprio ângulo adiciona mais uma imagem por produto.

![A janela Adicione seu próprio ângulo ou pose](/img/kb/content-creation-flows/user-guide-automated-image-flow/15-add-your-own-angle-or-pose.png)

#### Cenas extras

Este bloco cria a mesma imagem de novo em outro fundo. Cada fundo que você seleciona é uma imagem extra.

- **Estúdio branco**: limpo, para páginas de produto
- **Estúdio cinza**: neutro, contraste mais suave
- **Lifestyle · sala de estar**: aconchegante, interior acolhedor

Em **Aplicar a**, escolha **Só a primeira imagem** ou **Todos os ângulos e poses**. A segunda opção multiplica o número de imagens. Por exemplo, 3 ângulos em 2 cenas extras dão 6 imagens extras por produto, ou seja, 9 imagens no total.

![O bloco Cenas extras e o bloco Regras](/img/kb/content-creation-flows/user-guide-automated-image-flow/16-extra-scenes-and-rules.jpg)

:::note
Um Flow cria no máximo **10 imagens por produto**. Se você selecionar mais ângulos e cenas, o Fozzels pede que você selecione menos.
:::

### Regras

O Fozzels confere cada imagem com estas regras antes de a imagem ir para a sua loja.

As **regras padrão do Fozzels** estão ativas em todo Flow novo:

- Produto, logo e etiquetas exatamente como na foto original
- Sem texto, marca d'água ou logo extra
- Sem produtos ou pessoas extras, a menos que sejam pedidos
- Cor e material seguem os dados do produto
- O produto inteiro na imagem
- Realista: sem mãos distorcidas ou partes flutuando

Se uma regra não combina com as suas imagens, desmarque a regra. Para adicionar uma regra, clique em **Adicione sua própria regra** e digite a regra, por exemplo *sempre mostre o produto de frente*.

### Imagens por produto

No fim da etapa, você vê todas as imagens que o Flow cria para cada produto. Por exemplo, **Por produto, este fluxo cria 4 imagens**: Frente, Costas, Lateral e Detalhe em close.

O Fozzels cria cada imagem separadamente. Você aprova cada imagem separadamente, e ela recebe o seu próprio lugar na loja. O texto ao lado de cada imagem mostra o lugar dela na galeria do produto. Os lugares vêm das suas configurações na etapa 6 e da sua visualização da loja.

![A lista de imagens que o Flow cria por produto, com o lugar de cada uma na galeria](/img/kb/content-creation-flows/user-guide-automated-image-flow/17-images-per-product.png)

### Seu prompt

Todos os blocos que você define se juntam no editor **Prompt**. Cada bloco é uma parte separada com o seu próprio nome, por exemplo **Fundo**, **Estilo da marca**, **Composição e enquadramento**, **Ângulos e poses** e **Regras de imagem**. Para mudar as configurações de um bloco, clique no ícone de engrenagem. Para remover um bloco, clique em **×**.

Abaixo dos blocos, você pode adicionar o seu próprio texto com instruções extras para a IA. O Fozzels preenche as palavras entre chaves duplas para cada produto.

Perto do editor, você encontra:

- **Atributos**: todos os campos de produto da sua loja. Ordene os campos (por exemplo, por *Mais preenchidos*) ou faça uma busca, e adicione os campos de que você precisa.
- **Snippets**: trechos de prompt salvos que você pode usar de novo.
- **Pré-visualização**: o prompt com os dados de um produto real.
- **Modelos**: clique em **Salvar como modelo** para guardar este prompt para outros Flows. Clique em **Carregar** para começar com um prompt salvo.

#### Escreva você mesmo ou peça ao Assistente de IA

Você pode escrever o prompt: digite as suas próprias instruções, adicione atributos e insira os seus snippets. Assim, você controla cada palavra.

Você também pode pedir ao **Assistente de IA**. Ele sabe o que você configurou nas etapas anteriores: o Flow, os blocos do seu prompt, as regras, os ângulos e o fundo. O texto que ele escreve combina com as suas configurações. Um pedido curto com as suas palavras é suficiente, por exemplo:

> *Preciso de um prompt geral para um packshot de calças jeans, sem modelo. Leve em conta as poses e as regras que já estão no prompt.*

O assistente mantém os seus blocos como estão e escreve o texto que vem depois deles. Em seguida, escolha um destes botões:

- **Adicionar**: adicione o texto no fim do seu prompt.
- **No cursor**: insira o texto na posição do cursor.
- **Substituir tudo**: substitua o seu prompt inteiro pelo texto.
- **Copiar**: copie o texto para a área de transferência.

Em **Notes**, o assistente explica o que levou em conta, por exemplo as suas regras.

![O editor de prompt com o Assistente de IA](/img/kb/content-creation-flows/user-guide-automated-image-flow/18-prompt-editor-with-ai-assistant.jpg)

:::tip
Leia o prompt antes de continuar. Você vê o resultado na próxima etapa, quando testa o prompt em produtos reais.
:::

Clique em **Próximo: testar com produtos reais** para continuar.

## Etapa 5. Testar

Antes de lançar, teste o seu Flow em produtos reais da sua seleção. Para cada produto, você vê a foto original ao lado das novas imagens, uma para cada ângulo ou cena. Assim, você conhece o resultado antes de o Flow processar o seu catálogo inteiro.

### Escolha os produtos de teste

Em **Produtos de teste**, você vê os produtos para testar. Os produtos que você já testou aparecem primeiro. Para adicionar outro produto, pesquise na sua seleção por nome ou SKU. Você pode testar até **10 produtos**.

:::note
- **Um teste custa tokens.** Quando o Fozzels sabe o preço, ele mostra o preço, por exemplo *Testar um produto custa cerca de €0,32*.
- **Você fica com as imagens de teste.** O Fozzels adiciona cada imagem de teste à lista de lotes do Flow. Você pode aprovar a imagem e usar na sua loja. Assim, você não paga duas vezes pelo mesmo produto.
:::

![Etapa 5: a lista de produtos de teste](/img/kb/content-creation-flows/user-guide-automated-image-flow/19-test-products.jpg)

### Faça o teste

- Para testar um produto, clique em **Testar** ao lado dele.
- Para testar todos os produtos da lista, clique em **Testar todos**.
- Para remover um produto da lista, clique em **×**.

Enquanto o Fozzels cria as imagens, cada bloco mostra *Criando imagem…*. Cada bloco tem o nome do ângulo ou da pose, por exemplo **Frente**, **Costas**, **Lateral** e **Detalhe em close**. A ordem é a mesma da etapa 4.

Um contador no topo da janela mostra o seu progresso, por exemplo *1 de 1 testados*.

![Etapa 5: o Fozzels cria as imagens de teste](/img/kb/content-creation-flows/user-guide-automated-image-flow/20-creating-images.jpg)

### Confira os resultados

Quando as imagens estiverem prontas, compare cada uma com a foto original.

![Os resultados do teste: a foto original ao lado das novas imagens](/img/kb/content-creation-flows/user-guide-automated-image-flow/21-test-results.jpg)

Abaixo de cada imagem, você encontra três botões:

- **Criar de novo** (seta circular): crie esta imagem de novo.
- **Aprovar** (✓): a imagem está boa.
- **Rejeitar** (✗): a imagem não está boa.

![Os botões Criar de novo, Aprovar e Rejeitar abaixo de uma imagem](/img/kb/content-creation-flows/user-guide-automated-image-flow/23-test-image-buttons.png)

Para criar uma imagem de novo:

1. Clique na seta circular abaixo da imagem.
2. Descreva o que deve mudar, por exemplo *menos sombra, o logo maior, uma luz mais quente*. Para usar o Flow como está agora, deixe o campo vazio.
3. Clique em **Criar de novo**.

O Fozzels adiciona a sua observação só ao prompt desta imagem.

![A janela Criar esta imagem de novo](/img/kb/content-creation-flows/user-guide-automated-image-flow/22-create-this-image-again.png)

Para testar o produto inteiro de novo, clique em **De novo**. Para ocultar as imagens dele, clique em **Recolher**.

:::tip
Uma observação é uma forma rápida de melhorar uma imagem. Se a mesma observação ajuda em várias imagens, adicione a observação ao prompt na etapa 4. Assim, ela vale para todos os produtos.
:::

### Veja uma imagem em detalhe

Clique em uma imagem para abrir a visualização grande. No topo, você vê o ângulo e o produto, por exemplo *Frente · 5-pocket wide leg jeans | Cellma · 1 de 4*.

- **Só a imagem / Ao lado da foto original**: veja a nova imagem sozinha ou ao lado da foto original. Depois de criar uma imagem de novo, você também pode comparar a imagem com a versão anterior.
- **Setas e miniaturas**: vá para as outras imagens deste produto.
- **Aprovar / Rejeitar**: decida aqui sobre a imagem.
- **O que deve mudar? (opcional)** e **Criar de novo**: diga para a IA o que mudar e crie a imagem de novo.
- **Prompt de [ângulo]**: o prompt exato que a IA recebeu para esta imagem, com os dados do produto preenchidos. Para mudar o prompt de todos os produtos, vá para a etapa 4.

![A visualização grande de uma imagem com os botões e o prompt](/img/kb/content-creation-flows/user-guide-automated-image-flow/24-image-viewer.jpg)

:::tip
Uma imagem ficou diferente do que você esperava? Leia primeiro o prompt dela. Você vê exatamente quais instruções a IA recebeu.
:::

### Depois do teste

Na parte de baixo, você vê um resumo, por exemplo *1 de 1 produtos testados*.

- **Você gostou das imagens?** Aprove as imagens que você quer na sua loja ou continue para o lançamento. As imagens que você não aprovou aguardam na revisão do Flow.
- **Você não gostou das imagens?** Volte para o **passo 4**, mude o prompt e teste de novo.

Clique em **Próximo: lançar** para continuar. Para lançar sem teste, clique em **Pular o teste**. Recomendamos que você teste alguns produtos antes, principalmente se você cria muitas imagens por produto.

## Etapa 6. Lançar

A última etapa mostra o que o seu Flow vai fazer. Confira tudo, decida como o Flow funciona e lance o Flow. Você pode mudar todas as configurações depois.

### Resumo

O **Resumo** mostra as suas escolhas das etapas anteriores:

- O nome do Flow e a loja
- O tipo de imagem e o número de imagens por produto
- As fotos originais e os produtos
- Os blocos e o modelo de IA
- O número de imagens que você testou

Para mudar algo, clique em **alterar** ao lado da linha. Você vai direto para essa etapa. Para ver as suas imagens de teste de novo, clique em **ver** ao lado de *Teste*.

![Etapa 6: o Resumo e o bloco O que vai acontecer](/img/kb/content-creation-flows/user-guide-automated-image-flow/25-summary-and-what-will-happen.jpg)

### O que vai acontecer

À direita, o Fozzels explica o que acontece depois do lançamento, por exemplo:

1. A partir da próxima execução, o Fozzels processa 1 produto por dia, até que todos os produtos estejam prontos.
2. Cada imagem espera a sua aprovação na página do fluxo, com a foto de origem ao lado da nova.
3. As imagens aprovadas vão para a galeria, depois das suas próprias fotos.

Abaixo disso, você vê uma **estimativa** do custo: o número de imagens e o preço esperado. Se você testou o Flow, o preço por imagem vem do custo das suas imagens de teste. O Fozzels mostra separadamente os custos extras, como o espaço exato ao redor do produto.

### Como o fluxo funciona

#### Quantos produtos por dia?

Escolha **10**, **25** ou **50 por dia**, ou digite o seu próprio número. O Fozzels mostra de quantos dias precisa para todos os produtos do Flow. Ele adiciona automaticamente os produtos novos que atendem às suas condições.

:::tip
Escolha um número que você consegue revisar. Cada produto recebe todas as imagens do Flow. Com 4 imagens por produto e 25 produtos por dia, você recebe 100 imagens novas para revisar por dia.
:::

#### Quem aprova as imagens?

Cada imagem espera o seu OK na página do Flow antes de ir para a sua loja.

### Configurações avançadas

Abra **Configurações avançadas (nome do arquivo, tamanho, funções, visibilidade, destinos)** para ter mais controle. O Fozzels já definiu essas configurações. Por isso, você só precisa delas para necessidades especiais.

#### Nome do arquivo para as imagens enviadas e baixadas

Defina o nome do arquivo sem a extensão. O padrão é `{name}_{generation_id}`:

- `{name}`: o nome do produto.
- `{generation_id}`: o ID da imagem no Fozzels.
- O código de um atributo, por exemplo `{color}`. Selecione um atributo em **Adicionar um atributo ao nome do arquivo** para inserir o código.

Você pode usar letras, números, espaços, `_` e `-`. O Fozzels muda o nome para letras minúsculas e troca os espaços por `-`.

:::note
O nome de uma imagem que vai para a sua loja sempre termina em `_{generation_id}`, porque é assim que o Fozzels reconhece as próprias imagens. Nos downloads em ZIP, o Fozzels usa o nome como está. Arquivos com o mesmo nome recebem `_01`, `_02` e assim por diante.
:::

#### Destinos

Destinos são os lugares para onde vão as imagens aprovadas: a sua loja, outras lojas suas, servidores FTP ou vários deles juntos. A sua loja da etapa 1 já vem ativada. Para adicionar outro destino, clique em **Adicionar destino**.

![As Configurações avançadas com o nome do arquivo, os destinos e a posição da imagem](/img/kb/content-creation-flows/user-guide-automated-image-flow/26-advanced-settings.png)

:::note
Nem todas as plataformas aceitam todas as opções abaixo. O Fozzels mostra só as opções que a sua plataforma aceita.
:::

#### Posição da imagem na loja

Esta é a posição das imagens na galeria do produto. Um número menor aparece antes: **1** é a primeira imagem (a imagem de destaque). O padrão, **101**, coloca as imagens depois das imagens que a sua própria loja gerencia.

Esta opção funciona para **Magento 2, Shopify, WooCommerce, VTEX, KatanaPIM e NextChapter**.

- No **Shopify**, você escolhe um lugar: primeiro, de 2 a 10, ou último. O Shopify tem uma única galeria por produto. Por isso, você não pode definir a posição por variante.
- Em outras plataformas, a plataforma decide onde coloca as imagens novas.

#### Funções da imagem na loja

Escolha quais funções as imagens recebem na sua loja, por exemplo **Base**, **Thumbnail**, **Small** ou **Swatch**. Esta opção funciona só para **Magento 2**.

#### Mais opções

- **Ocultar as imagens enviadas na página do produto**: o Fozzels adiciona as imagens ao produto, mas os seus clientes não veem as imagens. *Só Magento 2.*
- **Salvar também as imagens como padrão para todas as visualizações de loja**: o Fozzels salva as imagens para o produto inteiro, não só para a visualização da loja deste Flow. *Só Magento 2.*
- **Substituir a imagem de origem em vez de adicionar uma nova**: a nova imagem ocupa o lugar da foto original. O Fozzels então **exclui a foto original da sua loja**. *Magento 2 e NextChapter.* Veja os detalhes abaixo.
- **Processar o produto novamente quando a imagem de origem mudar**: quando a foto original muda na sua loja, o Fozzels cria imagens novas para esse produto. *Magento 2 e NextChapter.*

![A posição da imagem, as funções da imagem e as outras opções](/img/kb/content-creation-flows/user-guide-automated-image-flow/27-position-roles-and-options.png)

#### Substituir a imagem de origem

Com **Substituir a imagem de origem em vez de adicionar uma nova**, a nova imagem ocupa o lugar da foto original:

- No **Magento 2**, ela recebe a mesma posição, o mesmo rótulo, as mesmas funções e a mesma visibilidade da foto original.
- No **NextChapter**, ela recebe a mesma posição e os textos ALT de todos os idiomas.

Você só pode usar esta opção quando está claro qual foto a nova imagem substitui. O Flow deve usar **só a foto principal** como origem e criar **uma imagem por produto**. Em todos os outros casos, o Fozzels adiciona as imagens novas.

:::warning
Faça uma cópia das suas fotos originais antes de usar esta opção. O Fozzels exclui da sua loja a foto original substituída.
:::

#### Rótulo de IA no arquivo

Cada imagem gerada recebe um rótulo "gerado por IA" nos metadados, como exige o AI Act da UE.

- **Automático (recomendado)**: o Fozzels seleciona *Foto real editada com IA* quando criou a imagem a partir de uma foto (produto, modelo ou cena). Nos outros casos, ele seleciona *Criado por IA*.
- **Criado por IA** ou **Foto real editada com IA**: o Fozzels sempre usa esse rótulo.

![A lista Rótulo de IA no arquivo com as opções](/img/kb/content-creation-flows/user-guide-automated-image-flow/28-ai-label-in-the-file.png)

#### Tamanho e formato da imagem

Ative esta opção para dar uma largura e uma altura exatas a cada imagem gerada. Você também pode mudar o formato e a qualidade. O Fozzels cobra isso por imagem e mostra o preço ao lado do título. Ele guarda a imagem original.

1. Selecione uma **Configuração salva** ou clique em **Nova configuração**.
2. Digite um nome para a configuração.
3. Digite a **Largura** e a **Altura** em pixels. Para mudar só o formato, marque **Manter o tamanho original**.
4. Para preencher o tamanho inteiro e cortar as bordas que sobram, marque **Cortar para preencher**. Sem essa opção, a imagem inteira cabe dentro do tamanho.
5. Selecione o **Formato** (por exemplo, JPEG) e a **Qualidade** em %.
6. Clique em **Salvar configuração**.

A **Prévia do redimensionamento** mostra o resultado: tamanho, escala, corte e formato. Para mudar uma configuração salva, clique em **Editar**. O Fozzels mostra se outros Flows usam a configuração.

:::note
O JPEG não tem transparência. Por isso, as áreas transparentes ficam brancas.
:::

![O bloco Tamanho e formato da imagem com uma configuração salva](/img/kb/content-creation-flows/user-guide-automated-image-flow/29-image-size-and-format.png)

![A janela Nova configuração com tamanho, formato e qualidade](/img/kb/content-creation-flows/user-guide-automated-image-flow/30-new-size-setting.png)

### Lance o seu Flow

Quando tudo estiver certo, clique em **Lançar fluxo**. O Fozzels começa na próxima execução. Você encontra as imagens na página do Flow quando elas estiverem prontas para revisar.

Se você ainda não terminou, clique em **Salvar como rascunho**. Para continuar depois, abra a página do Flow e clique em **Continuar configuração**.

## A página do Flow

Depois do lançamento, você vai para a página do Flow. Aqui você acompanha o progresso, revisa as imagens novas e muda as configurações.

### No topo

- O **nome do fluxo** e o status dele, por exemplo **Ativo**. Para mudar o nome, clique no lápis.
- Um resumo curto: loja, tipo de imagem, número de imagens por produto e modelo de IA.
- **Executar agora**: inicie o Flow agora. Você não precisa esperar a próxima execução.
- **Testar**: teste o Flow em produtos de novo, como na etapa 5.

Abaixo disso, você vê três cartões:

- **Para fazer agora**: quantas imagens esperam a sua aprovação, por exemplo *4 imagens aguardam a sua aprovação*. Elas só vão para a sua loja depois do seu OK. Clique em **Revisar imagens** para começar.
- **Próxima execução**: quando o Flow roda de novo (por exemplo, *Amanhã*) e quantos produtos ele processa por dia.
- **Criadas até agora**: o número de imagens e de produtos que estão prontos.

A barra **Progresso** mostra quantas imagens estão aprovadas, aguardam aprovação, foram rejeitadas ou não foram criadas, e quantas ainda falta criar.

![A página do Flow com os três cartões, a barra Progresso e a aba Configurações](/img/kb/content-creation-flows/user-guide-automated-image-flow/31-flow-page.jpg)

### Aba Imagens: revise as suas imagens

Aqui você decide quais imagens vão para a sua loja. Use os filtros **Aguardando você**, **Aprovadas** e **Todas**.

Cada cartão mostra o produto, o SKU e o ângulo (por exemplo, *000001 · Detalhe em close*). Ele também mostra o status (por exemplo, **Para revisar**), a foto original e a nova imagem. Abaixo de cada imagem, você encontra:

- **Aprovar**: a imagem vai para a sua loja, para o lugar que você definiu no Flow.
- **Criar de novo**: crie a imagem de novo. Você pode adicionar uma observação sobre o que deve mudar.
- **Rejeitar**: a imagem não vai para a sua loja.
- **Ver ampliada**: abra a imagem em tamanho grande, ao lado da foto original e com o prompt dela.

![A aba Imagens com imagens que aguardam revisão](/img/kb/content-creation-flows/user-guide-automated-image-flow/32-images-tab.jpg)

:::note
As imagens aprovadas vão para a sua loja automaticamente. Para remover uma imagem que já está na sua loja, remova a imagem na própria loja. Se você rejeitar a imagem no Fozzels, ela continua na sua loja.
:::

### Aba Configurações: confira e mude o Flow

A aba **Configurações** mostra tudo o que o Flow faz, na mesma ordem do assistente. Para editar uma seção, clique em **Alterar** ao lado dela.

- **Mais imagens na mesma execução** mostra as imagens por produto e o lugar delas na galeria. Se você definir uma posição na etapa 6, as imagens ocupam os próximos lugares em sequência. Por exemplo, com a posição 7, quatro imagens vão para os lugares 7, 8, 9 e 10.
- **O que a IA lê** mostra o prompt completo que o Fozzels envia para cada produto: todos os blocos e o seu próprio texto. Em **Depois, para cada imagem**, você vê a instrução extra para cada ângulo.

À direita, você vê:

- **Status**: ative ou desative o Flow. Quando o Flow está desativado, ele não cria nada.
- **Progresso** e a **estimativa** do custo.
- **Modelo de IA**: o modelo, o uso e o tamanho da imagem. Para usar outro modelo, clique em **Alterar**.
- Como o Flow funciona: os produtos por dia, o nome do arquivo e se o Flow roda de novo quando a foto original muda.
- **Para onde vão as imagens**: o lugar na sua loja, as funções da imagem, o tamanho e o formato, e o rótulo de IA.

![A aba Configurações com as seções do Flow](/img/kb/content-creation-flows/user-guide-automated-image-flow/33-settings-tab.jpg)

![A seção O que a IA lê com o prompt completo](/img/kb/content-creation-flows/user-guide-automated-image-flow/34-what-the-ai-reads.jpg)

### Aba Histórico

A aba **Histórico** mostra cada execução do Flow. Para cada execução, você vê quantas imagens o Fozzels criou, quantas você aprovou e rejeitou, e se a execução terminou.

## Mídias criadas (lista de lotes)

Clique em **Mídias criadas** na página do Flow para abrir a lista de lotes. Ela mostra todas as imagens do Flow em um só lugar, com o status de cada uma.

### Status das suas imagens

Quatro cartões no topo mostram quantas imagens têm cada status:

- **Para revisar**: você precisa revisar estas imagens.
- **Aprovadas**: prontas, mas ainda não estão na sua loja.
- **Na loja**: publicadas na sua loja.
- **Com falha**: precisam da sua atenção.

Em **Lista de conclusões de Imagem**, você pode filtrar as imagens por status: **Todas**, **Para revisar**, **Aprovadas**, **Na loja**, **Com falha** ou **Gerando**. Cada imagem tem um ponto colorido que indica o status. A legenda abaixo da lista explica as cores.

Você pode ver a lista de três formas: **Revisar**, **Produtos** e **Galeria**.

### Visualização Produtos

Esta visualização tem uma linha por produto e uma coluna para cada imagem do Flow, por exemplo *Frente*, *Costas*, *Lateral* e *Detalhe em close*. Você também vê:

- O nome do produto e o SKU. Para abrir o produto na sua loja, clique na seta ao lado do SKU.
- O provedor de IA.
- **Revisão**: quantas imagens do produto estão aprovadas e quantas ainda aguardam, por exemplo *0/4 aprovadas · 4 para revisar*.
- **Executado em**: quando o Fozzels criou as imagens.
- **Sincronizado em**: quantas imagens estão na sua loja, por exemplo *0 de 4*.
- O botão **Revisar**: revise as imagens desse produto.

Use os filtros acima das colunas para pesquisar por nome, SKU ou data. Use **Ações** para fazer algo com vários produtos selecionados de uma só vez. Use **Visibilidade de colunas** para ocultar colunas.

![Mídias criadas: a visualização Produtos](/img/kb/content-creation-flows/user-guide-automated-image-flow/35-created-media-products-view.jpg)

### Visualização Galeria

Esta visualização mostra todas as imagens como cartões, com o produto, o ângulo e o status.

![Mídias criadas: a visualização Galeria](/img/kb/content-creation-flows/user-guide-automated-image-flow/36-created-media-gallery-view.jpg)

O ícone de nuvem mostra para onde o Fozzels enviou uma imagem. O número no ícone mostra quantos destinos têm a imagem, por exemplo *1* ou *0/1*. Passe o mouse sobre o ícone para ver o destino e o status da entrega:

- *Entregue*, com a data e a hora.
- *Aguardando*, quando a imagem sai na próxima execução agendada.

![Uma imagem que o Fozzels entregou à loja](/img/kb/content-creation-flows/user-guide-automated-image-flow/37-delivered-to-the-shop.png)

![Uma imagem que aguarda a próxima execução agendada](/img/kb/content-creation-flows/user-guide-automated-image-flow/38-waiting-for-the-next-run.png)

### Visualização Revisar

Esta é a forma mais rápida de revisar. Você vê um produto por vez, imagem por imagem.

- À esquerda, a **Fila de revisão** mostra os produtos com o progresso, por exemplo *0/4*.
- No meio, você vê a nova imagem com o status, o ângulo e o fundo, por exemplo *Frente · Fundo original*.
- À direita, **Original** mostra as fotos originais que a IA usou.
- Para passar pelas imagens do produto, use as setas (**Imagem 1 de 4**) ou as miniaturas na parte de baixo.

![A visualização Revisar com a nova imagem, as fotos originais e os botões](/img/kb/content-creation-flows/user-guide-automated-image-flow/39-review-view.jpg)

Para cada imagem, você vê:

- **Versões**: as etapas pelas quais a imagem passou, por exemplo *Original → Espaço uniforme ao redor do produto → Marcada como gerada por IA*.
- **Destinos**: para onde a imagem vai e o status dela, por exemplo *aguardando*.
- **Posição**, **Funções** e **Ocultar na página do produto**: mude o lugar na galeria, as funções da imagem e a visibilidade só desta imagem. **Funções** e **Ocultar na página do produto** estão disponíveis para Magento 2.

Depois, decida:

- **Aprovar**: a imagem vai para a sua loja. Para aprovar todas as outras imagens do produto que ainda aguardam, clique em **Aprovar as restantes**.
- **Rejeitar**: a imagem não vai para a sua loja. Você também pode rejeitar uma imagem aprovada, se ela ainda não está na sua loja.
- **Gerar novamente**: crie de novo uma imagem rejeitada. Veja a próxima seção.

![Imagens aprovadas na visualização Revisar](/img/kb/content-creation-flows/user-guide-automated-image-flow/40-approved-images.png)

![Uma imagem rejeitada com o botão Gerar novamente](/img/kb/content-creation-flows/user-guide-automated-image-flow/41-rejected-image-regenerate.png)

Quando você terminar de revisar tudo, aparece *Não há mais nada para revisar neste lote*. Para ver a lista completa de novo, clique em **Mostrar todos os produtos**.

![A mensagem Não há mais nada para revisar neste lote](/img/kb/content-creation-flows/user-guide-automated-image-flow/42-nothing-left-to-review.jpg)

:::note
O Fozzels envia as imagens aprovadas para a sua loja na próxima execução agendada, em cerca de 10 minutos. Até lá, o status é *Aprovada* e o ícone de nuvem mostra *0/1*. Depois da entrega, o status muda para *Na loja*.
:::

### Gere uma imagem novamente com outras configurações

Na lista de lotes, **Gerar novamente** faz mais do que *Criar de novo* no teste. Você pode mudar todas as configurações só para esta imagem. Uma janela abre com estas etapas:

1. **Qual modelo de IA?**
2. **Qual fundo?**
3. **Cena e modelo**
4. **Quais fotos do produto a IA usa?**
5. **Seu prompt**

A janela começa com as configurações que o Fozzels usou da última vez para a imagem. Mude o que você precisa, por exemplo o modelo de IA, as fotos originais, os presets ou o prompt. Depois, clique em **Criar de novo**.

:::note
As suas mudanças valem só para esta imagem. O Flow mantém as próprias configurações. Se você quer a mudança para todos os produtos, mude também nas configurações do Flow.
:::

![Gerar novamente: a etapa do modelo de IA](/img/kb/content-creation-flows/user-guide-automated-image-flow/43-regenerate-ai-model.jpg)

![Gerar novamente: as fotos do produto e o prompt](/img/kb/content-creation-flows/user-guide-automated-image-flow/44-regenerate-photos-and-prompt.jpg)
