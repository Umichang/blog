---
lang: pt-BR
description: "O que você precisa conferir antes de lançar um port? Os casos de Tekken 6, GG Aleste 3 e Alundra mostram o que está em jogo, dos arquivos distribuídos aos projetos que ainda não vieram a público."
category: law-ip-fanworks
difficulty: yellow
---

# Quando a IA acelera os ports não autorizados: poder fazer rápido justifica lançar?

[日本語](unauthorized-ports-ai-speed-is-not-permission.md) ｜ [English](unauthorized-ports-ai-speed-is-not-permission-en.md) ｜ Português (Brasil)

> Esta versão em português do Brasil foi traduzida do original em japonês com o DeepL, revisada com o ChatGPT Work e comparada com o original pelo Claude. Ela não foi revisada por um falante nativo de português; correções são bem-vindas. O texto se baseia na versão em japonês revisada em 1º de janeiro de 2027, e as informações são dessa data. Este blog apresenta principalmente práticas de trabalho e estudos de caso para game planners.

## Introdução

Um jogo que você jogava anos atrás agora roda no seu PC. E aquele amigo que se sentava ao seu lado para disputar uma partida com você? Agora dá para jogar com ele à distância. Só de ouvir a novidade, já dá vontade de tentar aquele golpe que você não usa há tanto tempo. Também impressiona a habilidade de quem conseguiu reproduzir os mesmos movimentos e a mesma sensação ao jogar numa máquina que funciona de um jeito tão diferente do console original.

Em japonês, a expressão *katte ishoku* designa um port feito sem a permissão de quem detém os direitos. Por conveniência, usamos aqui **port não autorizado** tanto para a adaptação de um jogo existente a outra plataforma quanto para a recriação do jogo nessa plataforma sem essa permissão. Fazer um port e produzir um remake são trabalhos diferentes. O que nos interessa aqui são os conflitos que podem surgir com os titulares dos direitos na hora do lançamento.

As opções de quem está envolvido mudam entre o momento em que o criador mostra um vídeo e aquele em que qualquer pessoa já pode jogar. Imagine uma equipe que trabalha em um port ainda não anunciado. Que conversas começam quando ela descobre que os fãs lançaram uma versão própria?

Para quem joga e para quem trabalha como *game planner*, profissional que, no desenvolvimento de jogos no Japão, elabora propostas e define especificações, ficam três perguntas. Com base no que se sabia em 1º de janeiro de 2027, este artigo procura respondê-las. **Poder fazer um port rapidamente justifica lançá-lo? Basta não distribuir o jogo em si? O que esse port pode interromper nos bastidores?**

***

## O que mudou entre o outono de 2026 no hemisfério norte e o fim do ano?

Em 15 de outubro de 2026, Lewis Parker, do site americano de jogos Kotaku, relatou que o uso de IA para portar jogos para navegadores e outras plataformas se espalhava rapidamente. Os pedidos de remoção se sucediam no GitHub, plataforma de compartilhamento de código. Em entrevista ao site, Luke Dicken, ex-responsável pela área de IA da Take-Two Interactive, ressaltou que desenvolvedores e distribuidoras precisavam levar essa mudança a sério. [[1](#ref-1)][[2](#ref-2)]

Um dos exemplos da reportagem foi *Slay the Spire 2*. A desenvolvedora Mega Crit pediu a remoção do material com base no Digital Millennium Copyright Act (DMCA), lei americana de direitos autorais no ambiente digital. A empresa alegou que o material incluía, entre outros itens, código-fonte que ela nunca havia divulgado. O GitHub processou a notificação de 6 de outubro de 2026 no dia seguinte, 7 de outubro. [[1](#ref-1)][[3](#ref-3)]

Naquele mesmo mês, quem se dedicava a analisar jogos perdeu um ponto de encontro. O trabalho de converter um programa compilado de volta em código mais fácil de ler se chama descompilação. Desde 2024, o site decomp.dev permitia que os participantes compartilhassem o progresso desse trabalho jogo a jogo. [[4](#ref-4)]

Ao anunciar o encerramento do site, a equipe reconheceu que, com instruções adequadas e uma pessoa para conferir os resultados, a IA podia acelerar muito a análise. O que havia se desfeito, explicou, era a comunidade que se formava em torno do trabalho coletivo de descompilação. [[4](#ref-4)]

Para quem espera o projeto ficar pronto, deve ser uma alegria ver o trabalho avançar de uma vez. Para outros, talvez parte da graça estivesse em retomar um trecho difícil que alguém havia começado a decifrar e avançar aos poucos. O tempo que se ganha para chegar mais cedo ao dia de jogar também é tempo a menos para trabalhar em conjunto.

Tratamos de outro caso, o de uma versão de desenvolvimento que vazou, em [Por que a versão vazada de GTA6 foi parar no PC?](gta6-leaked-build-unofficial-pc-port-countermeasures.md) (em japonês).

Alguns episódios ocorridos até o fim do ano ajudam a pensar na decisão de lançar um port mesmo sem sabermos se houve uso de IA. Comecemos por um caso em que cabia a cada jogador fornecer os dados do jogo.

***

## Basta não distribuir o jogo em si?

*Tekken6 Native Online*, um port não oficial de *Tekken 6* para PC, fazia a versão de Xbox 360 rodar diretamente no Windows e acrescentava salas online e partidas ranqueadas. Ekspym e yuzinator criaram o projeto a partir de *Tekken 6 Recomp*, de outro desenvolvedor. Cabia a cada jogador fornecer os dados do jogo. [[5](#ref-5)]

Um termo que aparece com frequência nesses projetos é *recompilação*. É o processo de converter novamente o código de um programa para que ele rode na plataforma de destino. A ideia era distribuir apenas o que a equipe do port havia preparado para quem já tinha o jogo original. Foi justamente o conteúdo desse pacote que entrou em discussão.

Em 4 de dezembro de 2026 (horário do Japão), após receberem uma notificação da Bandai Namco Entertainment, os desenvolvedores anunciaram a retirada do port. O GitHub publicou um documento que complementa a primeira notificação, de 23 de outubro de 2026. A tabela resume **as alegações da titular dos direitos** nesse documento. Não se trata de uma decisão judicial. [[5](#ref-5)][[6](#ref-6)]

| O que o pacote conteria, segundo a notificação | O que a empresa alegou |
| --- | --- |
| Imagens de emblemas de classificação | Havia mais de 80 imagens de emblemas que representam as classificações do jogo. |
| Programas de renderização | Um arquivo continha programas usados para gerar as imagens na tela na versão de Xbox 360. |
| Ferramenta para descriptografar o executável | A ferramenta permitia remover a criptografia do arquivo executável do jogo. |
| Código que alterava o programa após a conversão | O código substituía parte da lógica do jogo convertido e também chamava diretamente funções do jogo original. |

A notificação também mencionava a seção 1201 da lei americana de direitos autorais, que trata de atos que contornam mecanismos tecnológicos de proteção de obras. O GitHub tomou medidas que abrangeram uma rede de 46 repositórios, espaços onde se armazenam código e outros arquivos. Antes disso, avisou parte ou a totalidade dos responsáveis pelos repositórios de que poderiam fazer correções. [[6](#ref-6)]

Quem joga reconhece até o pequeno emblema que indica o nível de habilidade nas partidas. Se você distribui essa imagem junto com o programa que faz o port funcionar, precisa saber de onde ela veio. Mesmo sabendo quem fornece os dados do jogo, ainda há duas perguntas a fazer. Qual é a origem de cada item do pacote? O que as ferramentas fazem?

### RimWorld definiu os limites de antemão

A Ludeon Studios, desenvolvedora de *RimWorld*, pediu a remoção de um repositório que disponibilizava código descompilado. Um detalhe chama a atenção. Na própria notificação, a empresa citou o trecho dos termos de uso em que explica em que condições permite a descompilação. [[7](#ref-7)]

Em resumo, você pode descompilar o jogo para aprender ou criar mods, modificações que mudam a experiência de jogar. O que você extrai nesse processo não pode ser distribuído separadamente. O GitHub considerou insuficientes as informações sobre a alegação de que as proteções tecnológicas haviam sido contornadas e processou a notificação com base na alegação de violação de direitos autorais. [[7](#ref-7)]

Se você quer entender como o jogo funciona, pode consultar os limites da análise antes de começar. Ao compartilhar um mod de sua autoria, pode conferir se incluiu algum material extraído do original. Quando o titular dos direitos explica em detalhes o que permite, ajuda os fãs a descobrir o que podem criar.

***

## O que esse port pode interromper?

Como seria jogar *GG Aleste 3* no Mega Drive? Uma equipe de fãs portou para esse console o jogo feito para Game Gear que a M2 incluiu em *Aleste Collection*. Em setembro de 2026, quando um vídeo do port veio a público, Naoki Horii (堀井直樹), presidente da M2, se manifestou. Mais tarde, o vídeo passou a ser privado. [[8](#ref-8)]

Em resposta à WarpZone, veículo brasileiro especializado em jogos que noticiou o port, Horii revelou que a M2 já discutia internamente novas possibilidades para o jogo. Pediu ajuda para interromper o trabalho que seguia sem autorização. [[9](#ref-9)]

<blockquote class="twitter-tweet" data-dnt="true"><p lang="ja" dir="ltr">私はそのゲームを作ったエムツーの代表で、このゲームの権利者です。我々はこのゲームの新たな展開ができないか？と楽しい雑談やしんどい議論を進めていました。 ファンメイドが世にでると、そういう展開は不可能になります。許可無く進めるのを止めてほしいので手伝ってくれませんか？</p>&mdash; ほりい なおき (@hor11) <a href="https://x.com/hor11/status/2100107088664162369">2026年9月16日</a></blockquote>

“Eu dirijo a M2, empresa que fez esse jogo, e sou o titular dos direitos sobre ele. Estávamos conversando sobre o que mais poderíamos fazer com o jogo. Tivemos tanto conversas descontraídas e divertidas quanto discussões difíceis. Se uma versão feita por fãs vier a público, essas possibilidades deixam de existir. Quero que parem de levar o projeto adiante sem autorização. Vocês poderiam me ajudar?”

No mesmo dia, Horii também disse que buscaria um meio-termo. [[10](#ref-10)]

<blockquote class="twitter-tweet" data-dnt="true"><p lang="ja" dir="ltr">極めて困難な話だと思いますが落とし所はさがします。</p>&mdash; ほりい なおき (@hor11) <a href="https://x.com/hor11/status/2100186876875526512">2026年9月16日</a></blockquote>
<script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>

“Acho que vai ser extremamente difícil, mas vou procurar um meio-termo.”

Em uma atualização de 17 de setembro de 2026, a WarpZone esclareceu que a preocupação da M2 era com a distribuição do port sem permissão, tanto gratuita quanto paga. A empresa distinguia a tentativa de portar o jogo da decisão de distribuir o resultado. Tampouco houve confirmação de que o grupo pretendesse vender o port. [[11](#ref-11)]

Horii disse que seria muito difícil encontrar um meio-termo e que, mesmo se tudo desse certo, isso poderia levar anos. Até o momento, não houve anúncio de acordo. Mesmo depois que o vídeo saiu de vista, ainda havia questões que os envolvidos precisavam discutir e decidir em conjunto. [[11](#ref-11)]

### Um projeto que terminou antes de vir a público

Em 24 de novembro de 2026, Ichiro Mihara (三原一郎), vice-presidente executivo da Arika, deixou claro que não estava rejeitando a recompilação em si nem os emuladores, programas que reproduzem o funcionamento de outro aparelho. Ele distinguiu o que a tecnologia permite fazer do que os direitos sobre a obra permitem fazer. [[12](#ref-12)]

Em outra publicação no mesmo dia, explicou que, em um port oficial, a equipe verifica um a um os direitos sobre os componentes de software e os programas intermediários de terceiros, conhecidos como middleware, incorporados ao jogo. Mihara também relatou uma experiência com *Druaga Online*, de cujo desenvolvimento a Arika participou. Segundo ele, um port não autorizado levou ao cancelamento de um lançamento oficial. Ele observou que, quando isso acontece, quem aguardava a versão oficial também perde a oportunidade de jogar. Mihara contestava a ideia de que basta ver que um jogo não está à venda no momento para concluir que ninguém teve prejuízo. Ele não detalhou quando isso ocorreu, em que consistia o port nem como se chegou ao cancelamento. [[13](#ref-13)]

Horii manifestou uma preocupação com planos futuros. Mihara relatou um cancelamento que viveu de perto. Juntos, os dois relatos mostram o quanto escapa a quem olha apenas se o jogo está à venda hoje.

Imagine que você esteja planejando um port de um jogo antigo. Você pergunta se pode reutilizar a trilha sonora, procura quem conhece o ambiente de desenvolvimento da época e estima quanto tempo levará para fazer um protótipo. Enquanto essas conversas acontecem, os fãs podem pesquisar à vontade sem encontrar um anúncio. Às vezes, é justamente nessa fase, antes de qualquer anúncio, que a equipe trabalha para saber se o projeto é viável.

Também discutimos o que preservar e o que mudar em uma recriação oficial no artigo sobre [o design de remasterizações e remakes](game-remaster-remake-design-philosophy.md) (em japonês). Para quem está de fora, é difícil até contar quantos projetos estão nessa fase de avaliação.

### A oportunidade de lançar uma demo e ouvir os jogadores

Em entrevista publicada pelo Game*Spark em 30 de dezembro de 2026, Horii contou que havia pensado em mostrar os jogos enquanto ainda estavam sendo feitos e deixar as pessoas experimentá-los ao longo do processo. Agora que alguém pode usar IA para analisar uma demo publicada na internet, disse ele, já não dá para falar nisso com tanta leveza. [[14](#ref-14)]

Se os jogadores puderem testar uma fase que ainda passa por ajustes, você poderá perguntar onde eles se perderam e quais inimigos mais chamaram a atenção enquanto ainda dá tempo de refazer partes da fase. Quando a equipe decide não divulgar a demo, os fãs perdem a oportunidade de jogar mais cedo e os criadores perdem a chance de ouvir essas impressões.

***

## Para além dos projetos de fãs: Alundra quase foi colocado à venda

Em 19 de dezembro de 2026, apareceu na Steam uma página de *Alundra* com lançamento previsto para 30 de dezembro. A princípio, “Matrix Software” figurava como desenvolvedora e distribuidora. Depois, o nome nos dois campos mudou para “Kaeru Interactive”. [[15](#ref-15)][[16](#ref-16)]

A Matrix desenvolveu *Alundra*, lançado em 1997 pela Sony Computer Entertainment, atual Sony Interactive Entertainment (SIE). [[15](#ref-15)] Quem jogou o original e viu “Matrix Software” na loja poderia muito bem ter entendido que o estúdio da época havia produzido a versão para PC.

Em 21 de dezembro de 2026, a Matrix anunciou que não tinha nenhuma participação nessa versão para a Steam e comunicou o caso à SIE. [[15](#ref-15)]

No dia 22, a Kaeru Interactive negou que tivesse a intenção de se passar pela Matrix. Argumentou que a Sony não era dona do jogo, alegando, entre outros motivos, que os registros da marca nos Estados Unidos e na Europa haviam expirado. No dia 23, anunciou o adiamento do lançamento por tempo indeterminado e disse que cancelaria o projeto e retiraria a página do ar se a Sony assim desejasse. [[16](#ref-16)][[17](#ref-17)]

Vale separar o que os jogadores viram na loja do que as partes disseram sobre a titularidade dos direitos. Os argumentos da Kaeru sobre a marca não permitem concluir se havia autorização para lançar o jogo usando o código e as imagens da obra original. Não foi possível confirmar uma posição oficial da SIE.

Em resposta publicada pelo Game*Spark em 29 de dezembro de 2026, a Matrix disse considerar muito grave fazer um port sem autorização da empresa titular dos direitos. Contou também que recebeu muitas perguntas de fãs e parceiros comerciais. A Matrix explicou que não entrou em contato direto com a Valve, responsável pela Steam, porque os direitos sobre o jogo pertenciam à SIE. [[16](#ref-16)]

Para o game planner, vale guardar um detalhe. A empresa que recebe as primeiras perguntas por ter o nome na página da loja pode ser diferente daquela que responde como titular dos direitos. A desenvolvedora pode dizer se fez aquela versão. Para saber quem recebeu autorização para vendê-la e em quais regiões, é preciso consultar a empresa que administra os direitos.

Quem opera a loja também tem responsabilidades antes do lançamento. O nome da desenvolvedora ajuda o jogador a reconhecer um relançamento oficial. Como a loja confere esse nome? A quem pode recorrer a empresa cujo nome foi usado? O que a página deve mostrar enquanto o caso está em análise? Assim que aparece uma data de lançamento, já há quem faça planos com base nela.

***

## Projetos de fãs e lançamentos oficiais já entravam em conflito antes da IA

Em maio de 2020, depois que o arquivo de instalação de uma versão não oficial de *Super Mario 64* para PC começou a circular, a Nintendo of America pediu ao Google a remoção do material com base no DMCA. Segundo a reportagem, a descompilação do programa original havia sido concluída no ano anterior. [[18](#ref-18)]

Em agosto de 2016, fãs lançaram gratuitamente *AM2R*, um remake de *Metroid II*, e encerraram a distribuição a pedido da Nintendo. A empresa agradeceu o entusiasmo dos fãs e explicou que precisava proteger sua propriedade intelectual. [[19](#ref-19)][[20](#ref-20)] No ano seguinte, veio o anúncio de *Metroid: Samus Returns*, remake oficial do mesmo jogo. [[21](#ref-21)]

Às vezes, a empresa já procura outra maneira de trazer de volta o jogo que os fãs querem tanto voltar a jogar. Na época do lançamento de *AM2R*, dificilmente os fãs poderiam saber o que seria anunciado no ano seguinte. Só a ordem dos acontecimentos não permite deduzir o motivo específico do pedido de retirada.

Veja o que veio a público em cinco casos de ports e remakes e como as empresas reagiram. Na tabela, “Sem relatos” significa que as reportagens consultadas não mencionaram o uso de IA.

| Quando | Jogo | O que aconteceu | Uso de IA | Resposta da titular dos direitos ou da desenvolvedora |
| --- | --- | --- | --- | --- |
| Agosto de 2016 | AM2R | Fãs lançaram um remake gratuito e não oficial de *Metroid II*. | Sem relatos | A Nintendo pediu a retirada e a distribuição foi encerrada. |
| Maio de 2020 | Super Mario 64 | Circularam arquivos de uma versão não oficial para PC. | Sem relatos | A Nintendo of America pediu a remoção ao Google. |
| Setembro de 2026 | GG Aleste 3 | Um vídeo do port para Mega Drive veio a público e depois passou a ser privado. | Sem relatos | O presidente da M2 manifestou preocupação com a distribuição sem autorização e disse que buscaria um meio-termo. |
| Outubro a dezembro de 2026 | Tekken 6 | Os criadores retiraram do ar o port não oficial para PC que exigia que o jogador fornecesse os dados do jogo. | Sem relatos | A Bandai Namco Entertainment enviou uma notificação com a lista do que alegava estar no pacote. |
| Dezembro de 2026 | Alundra | Após o anúncio na Steam, o lançamento foi adiado por tempo indeterminado. | Há suspeitas, mas sem confirmação | A Matrix negou envolvimento e comunicou o caso à SIE. |

***

## Analisar, modificar e distribuir são etapas distintas

Esta seção apresenta uma visão geral da **legislação japonesa de direitos autorais**. As notificações com base no DMCA seguem outro conjunto de regras, o da legislação dos Estados Unidos. Aqui não avaliamos a legalidade de cada caso.

Você investiga como funciona um jogo de que gosta. Faz alterações para que ele rode em outro aparelho. Depois, sente vontade de deixar outros fãs jogarem também. Para quem cria, tudo isso pode parecer uma experiência contínua. Ao longo do caminho, porém, mudam tanto a forma de usar a obra quanto as pessoas que recebem o resultado.

### Analisar

Na questão 12 de seu documento de orientação, a Agência de Assuntos Culturais do Japão aborda a engenharia reversa, ou seja, o estudo de um programa pronto para entender como ele funciona. O uso para pesquisa e análise pode se enquadrar no artigo 30-4 da Lei de Direitos Autorais do Japão quando não há intenção de usar as funções do programa para se divertir ou tirar proveito delas. A regra se aplica apenas na medida necessária para essa finalidade e exclui os casos em que o uso prejudica indevidamente os interesses do titular dos direitos autorais. Confira também os termos de uso. [[22](#ref-22)]

### Modificar

Com o que aprendeu, você cria uma versão que dá para jogar. Agora vale rever quais elementos da expressão original você aproveitou, como código, imagens e músicas, e com que finalidade criou a nova versão. O que se permite para fins de pesquisa não se estende automaticamente ao produto pronto para jogar. [[22](#ref-22)]

Ao abordar o caso de *Tekken 6*, a AUTOMATON WEST explicou que tornar o jogo jogável em outra plataforma sem autorização poderia configurar uma violação dos **direitos de tradução e adaptação**, que dizem respeito à transformação da obra original. [[5](#ref-5)]

### Distribuir

Ao oferecer a versão pronta para download, entram em discussão o **direito de reprodução**, relativo à criação de cópias, e o **direito de transmissão ao público**, relativo ao envio da obra ao público pela internet ou por outros meios. [[22](#ref-22)] Como ilustra a notificação sobre *Tekken 6*, mesmo quando é o jogador quem fornece os dados do jogo, é preciso conferir o que vai nos arquivos distribuídos.

![Na análise, importam a finalidade e os limites do uso. Na modificação, a expressão original e a finalidade da versão pronta. Na distribuição, o jogo fica disponível para outras pessoas. Poder analisar um jogo não significa, por si só, poder lançá-lo.](image/unauthorized-ports-analysis-creation-distribution-pt-br.webp)

Para saber como manter os jogos acessíveis às próximas gerações, veja [o debate sobre a preservação de jogos](game-preservation-playable-archives-and-live-service-limits.md) (em japonês). Tratamos dos direitos autorais sobre o próprio material gerado por IA em [IA generativa e direitos autorais na indústria de jogos](generative-ai-copyright-game-industry-guide.md) (em japonês).

***

## O peso das medidas de proteção recai sobre desenvolvedores e jogadores

Ao iniciar um jogo que comprou, você pode passar por uma verificação da sua autorização de uso. O conjunto de tecnologias que controla o uso e a cópia de programas se chama DRM, sigla em inglês para gestão de direitos digitais. Dicken alertou que sistemas de DRM mais invasivos no aparelho do usuário e medidas adotadas por plataformas inteiras poderiam prejudicar os consumidores. Segundo Emilio Coppola, diretor executivo do Godot Engine, muitos desenvolvedores também receiam que copiem seus jogos se oferecerem acesso antecipado, modalidade em que o público joga durante o desenvolvimento. [[2](#ref-2)]

Há outras situações em que a equipe precisa decidir o que divulgar. Em outubro de 2026, reportagens relataram que desenvolvedores no Japão e em outros países receberam e-mails de extorsão. Os remetentes exigiam dinheiro ou bens sob a ameaça de lançar um clone antes da estreia do jogo original. Alguns e-mails traziam vídeos aparentemente gerados por IA a partir de cenas já divulgadas. Conseguir produzir um vídeo é uma coisa. Ter um jogo pronto para vender é outra. [[23](#ref-23)][[24](#ref-24)]

Mesmo que a ameaça seja um blefe, quem recebe o e-mail precisa apurar os fatos e discutir se deve divulgar o próximo vídeo na data prevista. Enquanto isso, o tempo passa tanto para quem espera a demo quanto para quem quer fazer ajustes com base nas reações dos jogadores.

***

## Quatro medidas que o game planner pode preparar

### 1. Divulgue a política de ports e preservação e indique um canal de contato

Se alguém conseguiu fazer um jogo antigo rodar em outro aparelho e quer mostrar o resultado, com quem pode conversar? Ofereça um canal para informar o título do jogo, o aparelho de destino e o que a pessoa quer divulgar, seja um vídeo ou um executável. Mesmo antes de anunciar um projeto, você pode explicar que tipo de consulta a equipe aceita e como trata a divulgação enquanto a conversa está em andamento.

### 2. Separe análise, modificação e distribuição nas diretrizes para fãs

Como no caso de *RimWorld*, apresente lado a lado as permissões para aprender e criar mods e as restrições à distribuição do código extraído. Se as condições variarem para vídeos, imagens e programas, dê exemplos de cada caso. Ao definir a redação com a equipe jurídica, consulte também [como elaborar diretrizes para atividades de fãs](game-streaming-fan-creation-guideline-design.md) (em japonês).

### 3. Defina o que mostrar em demos e vídeos de desenvolvimento

Se você quer manter o diálogo com os jogadores durante o desenvolvimento, como Horii cogitou fazer, comece pelo que deseja saber. Para avaliar a sensação de jogar com aqueles controles, as pessoas precisam experimentar o jogo. Para dizer se é fácil ler as informações na tela, pode bastar um vídeo que mostre o andamento do projeto. Combine com a equipe o que incluir na demo, quando lançá-la e quem responderá às perguntas depois.

### 4. Combine os primeiros passos diante de um e-mail de extorsão ou de uma página de loja sem autorização

Não atenda às exigências do e-mail nem abra os anexos. [[23](#ref-23)] Guarde a mensagem original e a data e a hora de recebimento. No caso da loja, registre o endereço da página, os nomes exibidos e a data e a hora em que você os viu. Encaminhe essas informações ao responsável na empresa e à equipe jurídica. Como aconteceu com *Alundra*, os nomes nos créditos podem mudar. Se a empresa detém os direitos, identifique de antemão o canal de denúncias da loja. Se foi contratada para desenvolver o jogo, procure saber quem cuida dos direitos na contratante. Defina também quem vai responder aos fãs e parceiros comerciais sobre a participação da empresa.

***

## Conclusão

Poder fazer um port rapidamente justifica lançá-lo? A rapidez muda o tempo que você leva para terminar o trabalho. Para saber o que pode lançar, confira os direitos sobre o material usado e as condições da autorização.

Basta não distribuir o jogo em si? Até um pequeno emblema de classificação deixa uma pergunta em aberto. O que você está entregando e quem criou esse material?

O que esse port pode interromper nos bastidores? Talvez um port oficial ainda não anunciado. Talvez a iniciativa de deixar o público experimentar o próximo jogo enquanto ele ainda está em desenvolvimento.

Você quer voltar a jogar um título de anos atrás, agora no aparelho que usa hoje. A IA pode ajudar a realizar esse desejo ao acelerar também o trabalho de relançamento e preservação com a autorização dos titulares dos direitos. Se conseguimos fazer o jogo rodar mais cedo, podemos aproveitar o tempo que ganhamos antes do lançamento para conversar sobre o que conferir e com quem, para que seja possível continuar jogando no futuro.

***

## References

<a id="ref-1"></a>1. [AI Vibe-Coding Just Hit The Video Game Industry Like An Avalanche][1] — Lewis Parker, Kotaku (15 de outubro de 2026, em inglês).

[1]: https://kotaku.com/ai-vibe-coding-just-hit-the-video-game-industry-like-an-avalanche-2000746366

<a id="ref-2"></a>2. [AIによるゲームの“勝手移植”に『開発者・パブリッシャーは真剣に向き合う必要がある』ロックスター親会社テイクツー元AI責任者が指摘―国内では『鉄拳6』勝手移植に批判の声も][2] — 松本鹿介, Game*Spark (19 de outubro de 2026, em japonês). Apresenta a entrevista do Kotaku.

[2]: https://www.gamespark.jp/article/2026/10/19/173796.html

<a id="ref-3"></a>3. [2026-10-06-slay-the-spire.md][3] — Mega Crit, GitHub (6 de outubro de 2026, em inglês). Notificação resumida no texto.

[3]: https://github.com/github/dmca/blob/master/2026/10/2026-10-06-slay-the-spire.md

<a id="ref-4"></a>4. [Video Game Decomp Hub Closes Due To AI: ‘The Community Aspect Of Decompilation Has Been Broken’][4] — Zack Kotzer, Kotaku (18 de outubro de 2026, em inglês).

[4]: https://kotaku.com/video-game-decomp-hub-closes-due-to-ai-the-community-aspect-of-decompilation-has-been-broken-2000747302

<a id="ref-5"></a>5. [Tekken 6 unofficial PC port taken down following request from Bandai Namco Entertainment. Creators “not taking any chances”][5] — Carlos "Zoto" Zotomayor, AUTOMATON WEST (4 de dezembro de 2026, em inglês). Para a data no horário do Japão, veja também [物議を醸した『鉄拳6』の非公式PC移植版、バンダイナムコからの求めに応じ消滅。『リスクを冒したくない』として“撤退宣言”](https://automaton-media.com/articles/newsjp/20261204-482713/) — Kosuke Takenaka, AUTOMATON (4 de dezembro de 2026, em japonês).

[5]: https://automaton-media.com/en/news/tekken-6-unofficial-pc-port-taken-down-following-request-from-bandai-namco-entertainment-creators-not-taking-any-chances/

<a id="ref-6"></a>6. [2026-12-03-bandai-namco-2.md][6] — Bandai Namco Entertainment, GitHub (3 de dezembro de 2026, em inglês). Notificação resumida no texto.

[6]: https://github.com/github/dmca/blob/master/2026/12/2026-12-03-bandai-namco-2.md

<a id="ref-7"></a>7. [2026-10-12-rimworldgame.md][7] — Ludeon Studios, GitHub (12 de outubro de 2026, em inglês). Notificação resumida no texto.

[7]: https://github.com/github/dmca/blob/master/2026/10/2026-10-12-rimworldgame.md

<a id="ref-8"></a>8. [GG Aleste 3 Mega Drive Fan Port Video Removed Following Social Media Intervention From M2 Rep][8] — Kris Moyse, Time Extension (15 de setembro de 2026, em inglês). Atualizado em 16 de setembro de 2026. Informa que o vídeo passou a ser privado e que a equipe do port ainda não havia se manifestado.

[8]: https://www.timeextension.com/news/2026/09/gg-aleste-3-mega-drive-fan-port-video-removed-following-social-media-intervention-from-m2-rep

<a id="ref-9"></a>9. [私はそのゲームを作ったエムツーの代表で、このゲームの権利者です。][9] — Naoki Horii (堀井直樹), X (16 de setembro de 2026, horário do Japão, em japonês). Tradução da publicação incorporada feita por este blog diretamente do japonês.

[9]: https://x.com/hor11/status/2100107088664162369

<a id="ref-10"></a>10. [極めて困難な話だと思いますが落とし所はさがします。][10] — Naoki Horii (堀井直樹), X (16 de setembro de 2026, horário do Japão, em japonês). Tradução da publicação incorporada feita por este blog diretamente do japonês.

[10]: https://x.com/hor11/status/2100186876875526512

<a id="ref-11"></a>11. [GG Aleste 3 no Mega Drive, dono dos direitos pede que port de fãs não seja distribuído sem autorização][11] — Cleber Marques, WarpZone (16 de setembro de 2026, em português). A matéria da WarpZone está disponível em português. O texto acima resume a atualização de 17 de setembro de 2026.

[11]: https://warpzone.me/gg-aleste-3-no-mega-drive-dono-dos-direitos-pede-ajuda-da-warpzone-para-parar-port-feito-por-fas/

<a id="ref-12"></a>12. [Publicação no X][12] — Ichiro Mihara (三原一郎), X (24 de novembro de 2026, 17h09, horário do Japão, em japonês).

[12]: https://x.com/miharasan/status/2125139640139268247

<a id="ref-13"></a>13. [Publicação no X][13] — Ichiro Mihara (三原一郎), X (24 de novembro de 2026, 19h02, horário do Japão, em japonês).

[13]: https://x.com/miharasan/status/2125168056901243258

<a id="ref-14"></a>14. [『アレスタブランチ』『フィーバロン学園』『もののけ忍法帖』はどうなってる？ エムツー堀井直樹氏に直撃【インタビュー後編】][14] — G.Suzuki, Game*Spark (30 de dezembro de 2026, em japonês).

[14]: https://www.gamespark.jp/article/2026/12/30/176633.html

<a id="ref-15"></a>15. [Original Alundra devs threaten to take action over illegitimate PC port; Store page publishers say they will cancel the release if Sony requests it][15] — Akira Sada, AUTOMATON WEST (23 de dezembro de 2026, em inglês).

[15]: https://automaton-media.com/en/news/original-alundra-devs-threaten-to-take-action-over-illegitimate-pc-port-store-page-publishers-say-they-will-cancel-the-release-if-sony-requests-it/

<a id="ref-16"></a>16. [Steam無断移植版『アランドラ』は『非常に遺憾』―開発元マトリックスが回答、ファンや取引先の問い合わせも多数][16] — Game*Spark (29 de dezembro de 2026, em japonês).

[16]: https://www.gamespark.jp/article/2026/12/29/176606.html

<a id="ref-17"></a>17. [無許可移植が疑われるSteam版『アランドラ』配信が無期延期へ。『ソニー様がご希望であれば、プロジェクトを中止しページを直ちに取り下げます』…ちょっと上から目線？][17] — ずんこ。, Game*Spark (23 de dezembro de 2026, em japonês). Edição de 重田雄一.

[17]: https://www.gamespark.jp/article/2026/12/23/176446.html

<a id="ref-18"></a>18. [任天堂が“PC版『スーパーマリオ64』”に対し削除要請。8K解像度とレイトレ対応の無断移植配布『マリオ64』][18] — Taijiro Yamanaka, AUTOMATON (9 de maio de 2020, em japonês).

[18]: https://automaton-media.com/articles/newsjp/20200509-123780/

<a id="ref-19"></a>19. [非公式『メトロイド2』リメイクが公開中止へ。任天堂のIP戦略を悩ませる“熱烈すぎる”ファンメイド][19] — Ayuo Kawase, AUTOMATON (12 de agosto de 2016, em japonês). Reproduz a resposta da Nintendo ao Polygon.

[19]: https://automaton-media.com/articles/newsjp/metroid2-unofficial-remake-was-taken-down-by-nintendo/

<a id="ref-20"></a>20. [Nintendo issues DMCA notice against that really good Metroid II fan remake][20] — Andy Chalk, PC Gamer (9 de agosto de 2016, em inglês).

[20]: https://www.pcgamer.com/nintendo-issues-dmca-notice-against-that-really-good-metroid-ii-fan-remake

<a id="ref-21"></a>21. [『メトロイド2』をフルリメイクする『メトロイド サムスリターンズ』3DS向けに発表。懐かしの横スクロールに][21] — Ayuo Kawase, AUTOMATON (14 de junho de 2017, em japonês).

[21]: https://automaton-media.com/articles/newsjp/20170614-48786/

<a id="ref-22"></a>22. [デジタル化・ネットワーク化の進展に対応した柔軟な権利制限規定に関する基本的な考え方][22] — Divisão de Direitos Autorais, Agência de Assuntos Culturais do Japão (24 de outubro de 2019, em japonês). Ver as questões 5 a 9 e 12 e a explicação do artigo 30-4.

[22]: https://www.bunka.go.jp/seisaku/chosakuken/hokaisei/h30_hokaisei/pdf/r1406693_17.pdf

<a id="ref-23"></a>23. [『クローンゲームを先に発売されたくなければ3万円払え』との“ゲーム開発者脅迫メール”が相次ぐ。たぶんハッタリ。だけど悪質][23] — Hiroyuki Furukawa, AUTOMATON (2 de outubro de 2026, em japonês).

[23]: https://automaton-media.com/articles/newsjp/20261002-471454/

<a id="ref-24"></a>24. [『200ドル相当を払わなければクローンゲームを先に公開する』―日本のインディーSRPG開発者にもAI模倣作を先に出すとちらつかせる脅迫メールが届く…][24] — 稲川ゆき, Game*Spark (19 de outubro de 2026, em japonês).

[24]: https://www.gamespark.jp/article/2026/10/19/173774.html

----

Este blog é produzido com o apoio de quatro IAs: Perplexity, Claude, ChatGPT e Meta Muse. Exceto pelas imagens citadas, este documento é disponibilizado sob a licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br).
